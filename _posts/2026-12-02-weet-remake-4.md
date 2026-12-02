---
title: "[weet 리메이크 #4] 결제 승인을 트랜잭션 3개로 나눈 이유와 복구 스케줄러, 환불"
author: shurimp
date: 2026-12-02 09:30:00 +0900
categories: ["Project", "Weet"]
tags: [weet, 리메이크, 결제, 토스페이먼츠, 결제 승인, 외부 api 트랜잭션, 트랜잭션 분리, 타임아웃, 복구 스케줄러, 결제 복구, 환불, 결제 취소, 상태 머신, sealed class, fake 객체, 테스트 더블]
# 이미지 삽입 시 아래 줄 주석 제거
image: 
   path: posts/12-1.png
   alt: weet remake
---

> 시리즈 마지막 편입니다. 2022년 원본에서 `return null`로 비어 있던 환불(허점 8번)을 구현하면서, 결제 승인과 환불에 공통으로 생기는 문제를 정리했습니다. 외부 결제 API를 트랜잭션 안에서 부르면 왜 안 되는지, 토스 승인을 트랜잭션 3개로 나눈 구조, 그리고 타임아웃으로 **결제 결과를 모를 때** 복구 스케줄러가 토스에 조회해서 마무리하는 방식을 원본과 비교하며 다룹니다.

## 주요 키워드

- 외부 API 호출과 DB 트랜잭션 분리
- 결제 승인 3단계: 선점 트랜잭션 → 토스 승인 → 결과 저장 트랜잭션
- 성공, 실패, 알 수 없음: Kotlin `sealed class`로 결과 표현
- 타임아웃 시 `CONFIRMING`/`REFUNDING`으로 남기고 복구 스케줄러가 조회로 확정
- 주문 만료 스케줄러, 결제창 닫기 취소
- 토스페이먼츠 결제 취소(환불), 환불 정책
- `FakeTossPaymentsClient`로 실패·타임아웃 테스트

---

## 허점 8: 환불 API가 `return null`이었다

원본의 환불은 두 개의 빈 메서드였습니다.

```java
// PayController.java (2022)

// 환불 요청(사용자 요청)
@PostMapping("/refund/req")
public String refundRequest() {
    log.trace("refundRequest() invoked.");
    return "redirect:/mypage/pay/detail";
}

// 환불(관리자 요청)
@ResponseBody
@PostMapping("/refund/{ imp_uid }")
public IamportResponse<Payment> cancelPaymentByImpUid(
    @PathVariable(value = "imp_uid") String imp_uid,
    CancelData cancelData) throws ControllerException {
    log.trace("cancelPaymentByImpUid({}, {}) invoked.", imp_uid, cancelData);
    return null;
}
```

사용자 요청은 마이페이지로 돌려보내기만 하고, 관리자 환불은 `null`을 반환합니다. 시간이 부족해서 비워 둔 채로 프로젝트가 끝났습니다.

환불을 구현하려고 보니, 단순히 "결제사 취소 API를 부르고 DB를 갱신한다"로 끝나지 않았습니다. 결제 승인과 똑같은 질문이 생겼습니다. **외부 API를 부르는 동안 트랜잭션을 어떻게 할 것인가**, 그리고 **응답이 오지 않으면 어떻게 할 것인가**입니다. 그래서 이번 글은 승인부터 이야기합니다.

---

## 외부 API를 트랜잭션 안에서 부르면 생기는 일

가장 단순한 결제 승인은 이렇게 생겼을 겁니다.

```kotlin
@Transactional
fun confirm(memberId: Long, orderNo: String, amount: Int) {
    val order = ordersRepository.findByOrderNoForUpdate(orderNo)  // 주문 행 잠금
    // 소유자, 금액, 상태 확인
    val result = tossPaymentsClient.confirm(paymentKey, orderNo, amount) // 최대 30초
    // 결과 저장
}
```

토스 승인 API는 카드사까지 다녀오기 때문에 응답이 늦을 수 있고, 리메이크는 읽기 타임아웃을 30초로 잡았습니다. 이 코드는 그 30초 동안 세 가지를 붙잡고 있습니다.

| 붙잡는 것 | 문제 |
|---|---|
| DB 커넥션 | 커넥션 풀(Spring Boot 기본 10개)이 토스 응답을 기다리는 요청으로 차면, 결제와 상관없는 클래스 조회까지 커넥션을 못 얻고 멈춤 |
| 주문 행 락 | 그 주문의 취소, 만료 처리가 30초 동안 대기 |
| 트랜잭션 | 토스는 승인했는데 그 뒤 DB 저장에서 예외가 나면 **롤백**. 돈은 나갔는데 우리 DB에는 결제 기록이 없음 |

마지막이 가장 위험합니다. DB 트랜잭션은 롤백할 수 있지만 토스에서 일어난 승인은 롤백되지 않습니다. 외부 API 호출은 트랜잭션이 보장하는 "전부 아니면 전무" 범위 밖에 있습니다.

원본은 어땠을까요. 원본은 2편에서 본 것처럼 트랜잭션 자체가 동작하지 않았고, 아임포트 조회도 컨트롤러에서 했기 때문에 이 문제가 드러나지 않았습니다. 대신 저장 도중 실패하면 반쯤 저장된 채로 남았습니다.

---

## 결제 승인을 3단계로 나누기

리메이크는 승인을 트랜잭션 2개와 그 사이의 외부 호출로 나눴습니다.

```
1단계 (트랜잭션)  주문 행 잠금 → 본인 주문? 금액 일치? PENDING이고 기한 전?
                  → CONFIRMING으로 바꾸고 커밋 (락, 커넥션 반납)
2단계 (트랜잭션 밖) 토스 승인 API 호출
3단계 (트랜잭션)  주문 행 다시 잠금 → 아직 CONFIRMING인지 확인
                  → 성공: 결제·예약 저장, 쿠폰 USED, 주문 PAID
                  → 거절: 자리·쿠폰 반납, 주문 FAILED
```

```kotlin
// PaymentConfirmService.kt (트랜잭션 없음: 단계들을 순서대로 부르기만 함)
fun confirm(memberId: Long, paymentKey: String, orderNo: String, amount: Int): ConfirmPaymentResult {
    val target = paymentTxService.startConfirm(memberId, orderNo, amount)   // 1단계
    val result = tossPaymentsClient.confirm(paymentKey, orderNo, amount)    // 2단계

    return when (result) {                                                  // 3단계
        is TossConfirmResult.Success -> {
            try {
                paymentTxService.completeSuccess(target, result)
                ConfirmPaymentResult.PAID
            } catch (e: Exception) {
                log.error("payment approved but failed to save: orderNo={}, paymentKey={}", orderNo, result.paymentKey, e)
                ConfirmPaymentResult.CONFIRMING
            }
        }
        is TossConfirmResult.Failure -> {
            paymentTxService.completeFailure(target, result.message)
            throw PaymentFailedException(result.code, result.message)
        }
        is TossConfirmResult.Unknown -> {
            log.warn("toss confirm result unknown: orderNo={}", orderNo, result.cause)
            ConfirmPaymentResult.CONFIRMING
        }
    }
}
```

트랜잭션이 걸린 메서드는 별도의 빈(`PaymentTxService`)에 두었습니다. 같은 클래스 안에서 `@Transactional` 메서드를 부르면 프록시를 거치지 않아 트랜잭션이 적용되지 않기 때문입니다.

`CONFIRMING`은 "지금 토스에 승인을 요청하는 중"이라는 표시입니다. 1단계에서 이 상태를 **커밋**해 두기 때문에, 토스 응답을 기다리는 동안 락은 풀려 있어도 다른 요청이 같은 주문을 다시 승인하거나 만료시킬 수 없습니다(둘 다 `PENDING`일 때만 가능합니다).

3단계는 주문 행을 다시 잠근 뒤 **상태를 한 번 더 확인**합니다. 뒤에서 볼 복구 스케줄러가 먼저 처리했을 수 있기 때문입니다.

```kotlin
// PaymentTxService.kt
@Transactional
fun completeSuccess(target: ConfirmTarget, result: TossConfirmResult.Success) {
    // 락 순서: 쿠폰 -> 주문
    target.memberCouponId?.let { memberCouponRepository.findByIdForUpdate(it) }
    val order = ordersRepository.findByIdForUpdate(target.orderId)!!

    if (order.state != OrdersState.CONFIRMING) return // 복구 작업이 먼저 처리한 경우

    order.pay() // 쿠폰 USED + 주문 PAID
    paymentRepository.save(Payment(order = order, paymentKey = result.paymentKey, amount = result.totalAmount, ...))
    reservationRepository.save(Reservation(order = order))
}
```

이 구조가 실제로 락을 풀어 두는지 테스트로 확인합니다. 가짜 토스 클라이언트가 응답을 붙잡고 있는 동안, 다른 커넥션에서 주문이 `CONFIRMING`으로 보이는지, 그리고 `FOR UPDATE NOWAIT`로 주문 행을 바로 잠글 수 있는지 봅니다. 행이 잠겨 있으면 `NOWAIT`는 기다리지 않고 즉시 예외를 던집니다.

```kotlin
@Test
fun `토스 응답을 기다리는 동안 CONFIRMING은 커밋되어 있고 주문 행은 잠겨 있지 않다`() {
    val o = Ordered(withCoupon = false)
    val tossEntered = CountDownLatch(1)
    val releaseToss = CountDownLatch(1)
    toss.next = { key, no, amount ->
        tossEntered.countDown()
        releaseToss.await(10, TimeUnit.SECONDS)   // 토스가 응답하지 않는 상황
        FakeTossPaymentsClient.approve(key, no, amount)
    }

    val confirming = CompletableFuture.supplyAsync { o.confirm() }
    try {
        tossEntered.await(5, TimeUnit.SECONDS)

        // 1단계가 토스 호출 전에 커밋됐다면 다른 커넥션에서도 CONFIRMING으로 보인다
        assertEquals(OrdersState.CONFIRMING, orderState(o.order.orderNo))

        // 주문 행 락이 풀려 있어야 한다 (잠겨 있으면 NOWAIT가 즉시 예외를 던짐)
        jdbcTemplate.queryForList("select id from orders where order_no = ? for update nowait", o.order.orderNo)
    } finally {
        releaseToss.countDown()
    }
    // ...
}
```

---

## 결과는 성공, 실패, 그리고 "모름"

외부 API의 결과를 성공과 실패 두 가지로만 나누면 중요한 경우를 놓칩니다. 요청은 보냈는데 **응답을 못 받은** 경우입니다. 읽기 타임아웃, 토스 서버의 5xx 응답, 네트워크 끊김이 그렇습니다. 이때 토스 쪽에서는 승인이 됐을 수도 있고 안 됐을 수도 있습니다.

그래서 토스 클라이언트의 결과를 세 가지로 나눈 `sealed class`로 만들었습니다.

```kotlin
sealed class TossConfirmResult {
    /** 승인 */
    data class Success(val paymentKey: String, val totalAmount: Int, val method: String?,
                       val approvedAt: Instant, val status: String) : TossConfirmResult()
    /** 실패 */
    data class Failure(val code: String, val message: String) : TossConfirmResult()
    /** 알 수 없음(타임아웃, 서버 에러, 네트워크 오류 등) */
    data class Unknown(val cause: Throwable) : TossConfirmResult()
}
```

HTTP 클라이언트는 토스가 4xx로 **명확히 거절한 경우**만 `Failure`로, 나머지 예외는 모두 `Unknown`으로 바꿉니다.

```kotlin
// HttpTossPaymentsClient.kt
override fun confirm(paymentKey: String, orderNo: String, amount: Int): TossConfirmResult =
    try {
        val res = restClient.post()
            .uri("/v1/payments/confirm")
            .body(mapOf("paymentKey" to paymentKey, "orderId" to orderNo, "amount" to amount))
            .retrieve()
            .body<TossPaymentResponse>()!!
        res.toSuccess()
    } catch (e: HttpClientErrorException) {   // 4xx: 토스가 거절 (카드 한도 초과 등)
        val error = runCatching { e.getResponseBodyAs(TossErrorResponse::class.java) }.getOrNull()
        TossConfirmResult.Failure(error?.code ?: "UNKNOWN", error?.message ?: e.message.orEmpty())
    } catch (e: Exception) {                  // 타임아웃, 5xx, 네트워크 오류
        TossConfirmResult.Unknown(e)
    }
```

`Unknown`일 때 가장 쉬운 선택은 실패로 처리하는 것입니다. 하지만 실제로는 토스가 승인했는데 우리가 주문을 `FAILED`로 바꾸고 자리를 풀어 버리면, **돈은 나갔는데 수강 등록은 안 된** 상태가 됩니다. 원본의 허점 1번과 같은 결과입니다.

그래서 리메이크는 모를 때는 **아무것도 바꾸지 않습니다**. 주문을 `CONFIRMING`으로 둔 채 202 Accepted를 응답하고, 확정은 복구 스케줄러에게 맡깁니다. 토스는 승인했는데 우리 DB 저장(3단계)이 실패한 경우도 똑같이 500 대신 `CONFIRMING`을 응답합니다. 이 경우 돈이 나간 건 확실하므로 결제 기록을 반드시 다시 저장해야 합니다.

---

## 복구 스케줄러: 모르면 물어본다

토스는 주문번호(`orderId`)로 결제를 조회하는 API를 제공합니다. 복구 스케줄러는 1분마다 **2분 넘게 `CONFIRMING`에 머문 주문**을 찾아 토스에 결제 상태를 물어보고, 그 결과에 따라 승인이나 실패를 확정합니다.

```kotlin
// PaymentRecoveryScheduler.kt
@Scheduled(fixedDelay = 60_000)
fun recoverPayments() {
    val now = Instant.now(clock)
    for (target in paymentRecoveryService.findTargets(now, BATCH_SIZE)) {
        try {
            paymentRecoveryService.recover(target)
        } catch (e: Exception) {
            log.error("payment recovery failed: orderNo={}", target.orderNo, e) // 한 건이 실패해도 나머지는 계속
        }
    }
    // 환불 복구도 같은 방식 (뒤에서)
}
```

2분을 기다리는 이유는, 방금 `CONFIRMING`이 된 주문은 아직 원래 요청이 토스 응답을 기다리는 중일 수 있기 때문입니다(읽기 타임아웃 30초보다 넉넉하게 잡았습니다).

```kotlin
// PaymentRecoveryService.kt
fun recover(target: RecoveryTarget): RecoveryResult {
    val payment = when (val result = tossPaymentsClient.getPayment(target.orderNo)) {
        is TossLookupResult.Found -> result.payment
        TossLookupResult.NotFound -> return fail(target, "payment not found")
        is TossLookupResult.Unknown -> return RecoveryResult.SKIPPED   // 조회도 실패하면 다음 주기에
    }
    check(payment.orderId == target.orderNo) { "orderId mismatch: ${payment.orderId} != ${target.orderNo}" }

    return when (payment.status) {
        "DONE" -> {
            paymentTxService.completeSuccess(target.toConfirmTarget(), payment.toSuccess())
            RecoveryResult.PAID
        }
        "ABORTED", "EXPIRED", "CANCELED" ->
            fail(target, payment.failure?.message ?: "toss status: ${payment.status}")
        else -> RecoveryResult.SKIPPED // IN_PROGRESS: 토스가 EXPIRED로 바꿀 때까지 스킵
    }
}
```

| 토스 조회 결과 | 처리 |
|---|---|
| `DONE` (승인 완료) | 결제·예약 저장, 주문 `PAID` |
| `ABORTED`, `EXPIRED`, `CANCELED` | 자리·쿠폰 반납, 주문 `FAILED` |
| 결제 없음 | 승인 요청이 토스에 도착하지 않음 → `FAILED` |
| `IN_PROGRESS` 등 아직 바뀔 수 있는 상태 | 건드리지 않고 다음 주기 |
| 조회 자체가 실패 | 건드리지 않고 다음 주기 |
| 주문번호나 금액이 다름 | 예외를 던지고 `CONFIRMING`으로 둠 (사람이 확인할 대상) |

**확실한 상태일 때만** 확정하고, 애매하면 다음 주기를 기다리는 것이 원칙입니다. 금액 불일치는 `Payment` 엔티티가 생성될 때 `require(amount == order.totalAmount)`로 검사하므로, 토스가 다른 금액을 돌려주면 저장되지 않고 예외로 남습니다.

복구 스케줄러와 원래 요청이 동시에 3단계에 들어오는 경우도 있습니다. 앞에서 본 것처럼 3단계는 주문 행을 잠근 뒤 `CONFIRMING`인지 다시 확인하므로, 먼저 들어간 쪽만 반영되고 늦은 쪽은 아무것도 하지 않습니다. 이 경우도 테스트로 확인합니다.

- 대상 조회 후 원래 승인 요청이 먼저 끝났다면 복구는 결제를 다시 저장하지 않는다
- 복구가 실패 처리한 뒤 늦게 도착한 처리는 무시된다

---

## 결제창만 열고 떠난 주문: 만료 스케줄러

3편에서 정원 자리와 쿠폰은 결제 전, 주문을 만들 때 잡는다고 했습니다. 결제창만 열고 떠나면 그 자리와 쿠폰이 붙잡힌 채로 남습니다.

이 문제는 두 가지로 처리합니다.

- **결제창을 닫으면** 화면이 바로 주문 취소 API(`POST /api/orders/{orderNo}/cancel`)를 불러 `PENDING` 주문을 `FAILED`로 바꾸고 자리와 쿠폰을 반납합니다.
- **창을 닫지 않고 떠나면** 만료 스케줄러가 1분마다 `PENDING`이면서 15분이 지난 주문을 `EXPIRED`로 바꾸고 반납합니다(코드는 3편의 락 순서에서 봤습니다).

결제창 인증을 끝낸 직후에 주문이 만료되는 경우도 있습니다. 이때는 1단계의 `confirm()`이 기한을 확인하고 실패하므로 토스 승인을 부르지 않습니다. 돈은 나가지 않습니다.

---

## 환불: 승인과 같은 구조로

이제 원본에서 비어 있던 환불입니다. 토스 취소 API도 외부 호출이고, 응답을 못 받을 수 있습니다. 그래서 승인과 똑같이 3단계로 나눴습니다.

```
1단계 (트랜잭션)  주문·예약 잠금 → 본인 주문? 환불 가능한 예약? PAID인지?
                  → REFUNDING으로 바꾸고 커밋
2단계 (트랜잭션 밖) 토스 취소 API 호출
3단계 (트랜잭션)  성공: 결제 CANCELED, 예약 CANCELED(자리 반환), 쿠폰 복구, 주문 REFUNDED
                  거절: PAID로 되돌림
                  모름: REFUNDING으로 두고 복구 스케줄러가 조회
```

```kotlin
// RefundService.kt
fun refund(memberId: Long, orderNo: String, reason: String): RefundResult {
    val target = refundTxService.startRefund(memberId, orderNo, reason)

    return when (val result = tossPaymentsClient.cancel(target.paymentKey, reason)) {
        is TossCancelResult.Success -> try {
            refundTxService.completeRefund(target.orderId, target.ptClassId, target.memberCouponId, result.payment)
            RefundResult.REFUNDED
        } catch (e: Exception) {
            log.error("payment canceled but failed to save: orderNo={}", orderNo, e)
            RefundResult.REFUNDING
        }
        is TossCancelResult.Failure -> {
            refundTxService.revertRefund(target.orderId)   // REFUNDING → PAID
            throw RefundFailedException(result.code, result.message)
        }
        is TossCancelResult.Unknown -> {
            log.warn("toss cancel result unknown: orderNo={}", orderNo, result.cause)
            RefundResult.REFUNDING
        }
    }
}
```

환불 복구도 같은 스케줄러가 처리합니다. 2분 넘게 `REFUNDING`인 주문을 토스에 조회해서, `CANCELED`면 환불을 마무리하고, `DONE`이면 취소가 일어나지 않은 것이므로 `PAID`로 되돌립니다.

```kotlin
// PaymentRecoveryService.kt
return when (payment.status) {
    "CANCELED" -> {
        refundTxService.completeRefund(target.orderId, target.ptClassId, target.memberCouponId, payment)
        RecoveryResult.REFUNDED
    }
    "DONE" -> { // 취소가 안됨. 돈이 그대로이므로 PAID로 되돌림
        refundTxService.revertRefund(target.orderId)
        RecoveryResult.REVERTED
    }
    else -> RecoveryResult.SKIPPED
}
```

환불 정책은 전액 환불만 지원하고, 예약 엔티티가 환불할 수 있는지 판단합니다. 횟수제는 한 번도 수업을 듣지 않았을 때, 기간제는 시작일 전일 때만 가능합니다.

```kotlin
// Reservation.kt
fun checkRefundable(today: LocalDate) {
    check(state == ReservationState.ACTIVE) { "only active reservation can be refunded: $state" }
    totalCount?.let {
        check(remainingCount == it) { "used reservation cannot be refunded" }
    }
    startDate?.let {
        check(today.isBefore(it)) { "started reservation cannot be refunded: $it" }
    }
}
```

환불이 끝나면 예약을 `CANCELED`로 바꾸면서 정원 자리를 돌려주고, 썼던 쿠폰은 `USED → UNUSED`로 복구합니다. 3편의 부분 유니크 인덱스 덕분에 같은 클래스를 다시 수강할 수도 있습니다.

---

## 가짜 토스 클라이언트로 실패를 만들어 테스트하기

이 글에서 다룬 상황(거절, 타임아웃, 응답 지연, 승인 후 조회 결과)은 실제 토스 테스트 환경에서 원하는 대로 만들기 어렵습니다. 그래서 토스 호출을 인터페이스 뒤에 두었습니다.

```kotlin
interface TossPaymentsClient {
    fun confirm(paymentKey: String, orderNo: String, amount: Int): TossConfirmResult
    fun getPayment(orderNo: String): TossLookupResult
    fun cancel(paymentKey: String, reason: String): TossCancelResult
}
```

운영에서는 `HttpTossPaymentsClient`가, 테스트에서는 `FakeTossPaymentsClient`가 들어갑니다. 가짜 클라이언트는 다음 응답을 람다로 바꿀 수 있고, 몇 번 불렸는지 셉니다.

```kotlin
class FakeTossPaymentsClient : TossPaymentsClient {
    val calls = AtomicInteger()
    val lookups = AtomicInteger()
    val cancels = AtomicInteger()

    @Volatile
    var next: (paymentKey: String, orderNo: String, amount: Int) -> TossConfirmResult = ::approve

    /** 기본값은 예외: 조회 결과를 정하지 않은 테스트가 조용히 통과하지 않도록 */
    @Volatile
    var nextLookup: (orderNo: String) -> TossLookupResult = ::lookupNotSet

    override fun confirm(paymentKey: String, orderNo: String, amount: Int): TossConfirmResult {
        calls.incrementAndGet()
        return next(paymentKey, orderNo, amount)
    }
    // ...
}
```

테스트는 이렇게 상황을 만듭니다.

```kotlin
// 카드사 거절
toss.next = { _, _, _ -> TossConfirmResult.Failure("REJECT_CARD_COMPANY", "카드사에서 거절했습니다") }

// 응답을 못 받음
toss.next = { _, _, _ -> TossConfirmResult.Unknown(SocketTimeoutException("read timed out")) }

// 복구 스케줄러가 조회하면 지정한 상태(DONE, ABORTED 등)의 결제를 돌려줌
toss.nextLookup = { TossLookupResult.Found(FakeTossPaymentsClient.payment(it, status, amount, failure)) }

// 조회해도 결제가 없음
toss.nextLookup = { TossLookupResult.NotFound }
```

`calls` 카운터는 2편과 3편에서 본 "토스를 부르지 않는다"를 확인하는 데 쓰입니다. 금액이 다르거나, 남의 주문이거나, 이미 결제된 주문이면 토스 호출 횟수가 늘지 않아야 합니다.

조회 결과의 기본값을 "예외"로 둔 것도 의도한 것입니다. 기본값이 "결제 없음"이었다면, 조회 결과를 깜빡하고 정하지 않은 테스트가 우연히 "실패 처리" 경로를 타고 통과할 수 있습니다.

---

## 남은 한계

리메이크에서 의도적으로 하지 않았거나 아직 못한 것들입니다.

- **승인 API에 `Idempotency-Key` 헤더를 보내지 않습니다.** 중복 승인은 주문 행 락과 상태 전이로 막고 있지만, 토스 쪽 멱등성까지 쓰면 한 겹 더 안전해지고 타임아웃 뒤 바로 재시도하는 선택지도 생깁니다.
- **웹훅을 받지 않습니다.** 서버가 직접 승인하는 카드 결제만 다루므로 필수는 아니지만, 가상계좌처럼 입금이 나중에 일어나는 결제를 넣으려면 필요합니다.
- **스케줄러는 서버 1대를 가정합니다.** 여러 대로 늘리면 같은 주문을 여러 서버가 조회할 수 있습니다(반영은 행 락 때문에 한 번만 됩니다). 그때는 ShedLock 같은 분산 락이 필요합니다.
- **사람이 확인할 대상(금액 불일치 등)이 생겨도 알림은 로그뿐입니다.**
- 부분 환불, 트레이너의 클래스 등록·수정은 범위 밖입니다.

---

## 시리즈를 마치며

| 편 | 내용 | 허점 |
|---|---|---|
| [#1](/posts/weet-remake-1/) | 4년 전 결제 코드를 다시 읽고 허점 8개를 찾았습니다 | 전체 |
| [#2](/posts/weet-remake-2/) | 롤백되지 않는 트랜잭션과 클라이언트를 믿은 결제 | 1, 2, 3, 4 |
| [#3](/posts/weet-remake-3/) | 정원 초과, 쿠폰 재사용, 중복 결제: 결제 동시성 문제 | 5, 6, 7 |
| **#4** | 결제 승인을 트랜잭션 3개로 나눈 이유와 복구 스케줄러, 환불 (이 글) | 8 |

2022년의 결제 코드는 "결제가 성공하면 저장한다"는 한 갈래의 흐름이었습니다. 다시 만들면서 대부분의 시간은 그 반대편, 실패하면, 동시에 오면, 응답이 안 오면 어떻게 되는지를 정하는 데 썼습니다. 그리고 그렇게 정한 것을 테스트로 남겨 두니, 4년 전처럼 "돌아가니까 맞겠지"라고 믿을 필요가 없어졌습니다.

코드는 [GitHub](https://github.com/shu-rimp/weet-remake)에, 체험은 [weet.shurimp.com](https://weet.shurimp.com)에 있습니다.
