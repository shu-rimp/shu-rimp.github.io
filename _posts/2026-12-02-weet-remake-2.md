---
title: "[weet 리메이크 #2] 롤백되지 않는 트랜잭션과 클라이언트를 믿은 결제"
author: shurimp
date: 2026-12-02 09:10:00 +0900
categories: ["Project", "Weet"]
tags: [weet, 리메이크, 결제, transactional, 트랜잭션 롤백, checked exception, runtimeexception, spring, mybatis, 결제 금액 검증, 결제 위변조, 토스페이먼츠, 아임포트, authenticationprincipal, spring security]
# 이미지 삽입 시 아래 줄 주석 제거
image: 
   path: posts/12-1.png
   alt: weet remake
---

> 2022년 결제 코드에서 찾은 허점 8개 중 1~4번을 다룹니다. 실패를 문자열로 돌려주던 코드, checked 예외, 그리고 다시 확인하다 알게 된 "`@Transactional`이 아예 동작하지 않았다"는 사실까지, 트랜잭션이 왜 롤백되지 않았는지 정리했습니다. 이어서 결제 금액과 회원 id를 클라이언트가 보낸 값 그대로 믿던 코드를 서버가 정하고 검증하는 구조로 바꾼 과정을 원본 코드와 비교합니다.

## 주요 키워드

- `@Transactional` 롤백 조건: 정상 반환, checked 예외, `RuntimeException`
- 트랜잭션 매니저가 없는 레거시 Spring XML 설정
- 엔티티의 `check()`/`require()`로 도메인 규칙 검사
- 결제 금액 위변조, 서버에서 금액 계산
- 아임포트 사후 검증 vs 토스페이먼츠 승인 전 검증
- `@AuthenticationPrincipal`, 남의 주문은 404

---

## 다시 보는 원본 결제 코드

1편에서 본 원본의 결제 저장 메서드입니다. 이번 글은 이 코드 하나에서 시작합니다.

```java
// PayServiceImpl.java (2022)
@Override
@Transactional
public String savePayment(Payment payment, String classId, String userId, String couponId)
        throws ServiceException {
    // ... dto 세팅
    try {
        if(this.payMapper.insertPayInfo(dto) != 1)                     return "FAIL:01";
        if(this.payMapper.insertClassListener(classId, userId) != 1)   return "FAIL:02";
        if(this.couponMapper.updateCouponUsage(couponId, userId) != 1) return "FAIL:03";

        return "SUCCESS";
    } catch(UncategorizedSQLException e) {
        throw e;
    } catch(Exception e) {
        throw new ServiceException(e);
    }
}
```

결제 정보 저장, 수강생 등록, 쿠폰 사용 처리는 셋 다 되거나 셋 다 안 돼야 합니다. 그래서 `@Transactional`을 붙였고, 당시에는 이것으로 묶인다고 생각했습니다.

---

## 허점 1: 실패를 문자열로 돌려주면 트랜잭션은 성공으로 끝난다

`@Transactional`은 메서드가 **예외를 던지고 끝날 때만** 롤백합니다. 메서드가 값을 반환하면 그게 `"FAIL:02"`든 `"SUCCESS"`든 정상 종료이므로 커밋합니다.

| 단계 | 결과 | 트랜잭션 |
|---|---|---|
| `insertPayInfo` | 1행 INSERT 성공 | 진행 |
| `insertClassListener` | 0행 (등록 실패) | `return "FAIL:02"` |
| 메서드 종료 | 정상 반환 | **커밋** |

결과적으로 **결제 기록은 남았는데 수강 등록은 안 된** 상태가 됩니다. 돈은 냈는데 수업은 못 듣는 회원이 생기는 것입니다. 화면에는 "처리 중 오류가 발생하였습니다"가 뜨고, 그 뒤에 결제를 취소하거나 정리하는 코드는 없었습니다.

## 허점 2: checked 예외로는 롤백되지 않는다

예외가 나는 경우는 어떨까요. `catch(Exception e)`에서 `ServiceException`으로 감싸서 던지는데, 이 예외는 `Exception`을 상속한 **checked 예외**였습니다.

```java
public class ServiceException extends Exception { ... }
```

Spring의 기본 롤백 규칙은 이렇습니다.

| 메서드가 끝나는 방식 | 기본 동작 |
|---|---|
| 정상 반환 (`return "FAIL:02"` 포함) | 커밋 |
| `RuntimeException`, `Error` | 롤백 |
| checked 예외 (`Exception`을 상속) | **커밋** |

checked 예외는 "호출한 쪽이 처리할 수 있는 예상된 상황"이라고 보기 때문에, 따로 `rollbackFor`를 지정하지 않으면 그때까지 실행한 SQL을 커밋합니다. 원본에서 롤백이 됐을 만한 경로는 `UncategorizedSQLException`(런타임 예외)을 그대로 다시 던지는 한 줄뿐이었습니다.

### 더 근본적인 문제: `@Transactional`이 아예 꺼져 있었다

여기까지가 README에 정리해 두었던 내용입니다. 그런데 글을 쓰면서 원본 설정 파일을 다시 열어 보니, 위 두 가지는 "트랜잭션이 동작했다면" 생겼을 문제였습니다.

원본은 Spring Boot가 아니라 XML로 설정한 Spring 5 프로젝트였습니다. `root-context.xml`에는 데이터소스, MyBatis `SqlSessionFactoryBean`, 매퍼 스캔이 있었지만 이 두 가지가 없었습니다.

```xml
<!-- 원본 root-context.xml에 없던 설정 -->
<bean id="transactionManager"
      class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
    <property name="dataSource" ref="pooledDataSource"/>
</bean>
<tx:annotation-driven transaction-manager="transactionManager"/>
```

트랜잭션 매니저도 없고 `@Transactional`을 처리하라는 설정(`<tx:annotation-driven/>`)도 없으면, `@Transactional`은 아무 일도 하지 않는 주석과 같습니다. Spring Boot라면 자동 설정이 두 가지를 다 만들어 주지만, XML 설정에서는 직접 등록해야 합니다.

그러면 MyBatis는 Spring 트랜잭션 없이 SQL마다 세션을 열고 **문장 하나가 끝날 때마다 커밋**합니다. 즉 원본의 `savePayment`는

- `"FAIL:02"`를 반환하든,
- checked 예외를 던지든,
- 런타임 예외를 던지든,

**앞에서 실행한 INSERT가 이미 커밋된 상태**였습니다. 프로젝트 전체에서 `@Transactional`이 붙은 메서드는 9개였는데, 그중 어느 것도 실제로 묶여 있지 않았습니다.

당시에는 이것을 알 방법이 없었습니다. 실패 상황을 만들어 보는 테스트가 없었기 때문입니다. 정상 흐름에서는 트랜잭션이 있든 없든 결과가 같습니다.

> 이번에 얻은 교훈은 "롤백된다"를 코드로 확인해야 한다는 것입니다. `@Transactional`을 붙였다는 사실이 롤백을 보장하지 않습니다. 실패를 일부러 일으키고 DB에 아무것도 남지 않았는지 확인하는 테스트가 있어야 합니다.

### 리메이크: 실패는 예외로, 규칙은 엔티티에

리메이크는 Spring Boot라 트랜잭션 설정은 자동으로 들어옵니다. 그 위에서 두 가지 규칙을 정했습니다.

**1. 실패는 반드시 예외로 던진다.** 비즈니스 예외는 모두 `RuntimeException`을 상속합니다.

```kotlin
abstract class BusinessException(
    message: String,
) : RuntimeException(message)

class NotFoundException(message: String) : BusinessException(message)
class AmountMismatchException(message: String) : BusinessException(message)
// ...
```

Kotlin에는 checked 예외라는 구분이 없지만, Java의 `Exception`을 상속하면 Spring은 여전히 checked로 보고 롤백하지 않습니다. 그래서 `RuntimeException`을 상속하는 것으로 고정했습니다.

**2. 도메인 규칙은 엔티티가 검사한다.** 원본에서는 "정원이 남았는지", "쓸 수 있는 쿠폰인지" 같은 규칙이 SQL과 컨트롤러에 흩어져 있었습니다(그나마 대부분은 없었습니다). 리메이크는 상태를 바꾸는 메서드 안에서 Kotlin의 `check()`(상태가 틀림 → `IllegalStateException`)와 `require()`(값이 틀림 → `IllegalArgumentException`)로 검사합니다. 둘 다 런타임 예외라 트랜잭션이 롤백됩니다.

```kotlin
// Orders.kt
init {
    require(ORDER_NO_PATTERN.matches(orderNo)) { "orderNo must be 6~64 chars of [A-Za-z0-9_-]: $orderNo" }

    memberCoupon?.let {
        check(it.state == MemberCouponState.RESERVED) { "coupon must be reserved before ordering: ${it.state}" }
        require(it.member.id == member.id) { "coupon does not belong to the member" }
    }

    ptClass.reserve() // 정원이 찼으면 여기서 check() 실패
}

/** 결제 승인 요청 직전 */
fun confirm(now: Instant) {
    check(state == OrdersState.PENDING) { "only pending order can be confirmed: $state" }
    check(now.isBefore(expiresAt)) { "order already expired: $expiresAt" }

    changeState(OrdersState.CONFIRMING)
}
```

예외는 `@RestControllerAdvice`에서 한 번에 `{ code, message }` 응답으로 바꿉니다. `check()` 실패는 409, `require()` 실패는 400입니다.

```kotlin
@ExceptionHandler(IllegalStateException::class)
fun illegalState(e: IllegalStateException) = respond(HttpStatus.CONFLICT, "INVALID_STATE", e.message)

@ExceptionHandler(IllegalArgumentException::class)
fun illegalArgument(e: IllegalArgumentException) = respond(HttpStatus.BAD_REQUEST, "INVALID_REQUEST", e.message)
```

그리고 원본에 없던 **롤백 테스트**를 Testcontainers로 띄운 PostgreSQL에서 돌립니다. 주문은 쿠폰을 먼저 잡고(`RESERVED`) 그다음 정원 자리를 잡는데, 자리 잡기에서 실패하면 앞에서 잡은 쿠폰도 되돌아가야 합니다.

```kotlin
@Test
fun `정원이 차서 실패하면 선점했던 쿠폰도 되돌아간다`() {
    val ptClassId = savePtClass(capacity = 1)
    orderService.createOrder(saveMember(), ptClassId, null)   // 마지막 자리를 다른 회원이 가져감

    val memberId = saveMember()
    val memberCouponId = amountCoupon(memberId)

    assertFailsWith<IllegalStateException> { orderService.createOrder(memberId, ptClassId, memberCouponId) }
    assertEquals(MemberCouponState.UNUSED, couponState(memberCouponId)) // 쿠폰은 미사용으로 돌아옴
    assertEquals(1, reservedCount(ptClassId))                           // 자리는 그대로 1
    assertEquals(1, orderCount(ptClassId))                              // 실패한 주문은 남지 않음
}
```

원본의 테스트가 "실행해 보고 로그를 눈으로 확인"했다면, 이 테스트는 **실패한 뒤 DB에 무엇이 남았는지**를 단정문으로 확인합니다.

---

## 허점 3: 결제된 금액을 확인하지 않았다

원본에서 결제 금액은 어디서 정해졌을까요. 결제창을 여는 `payment.js`를 보면 **화면에 표시된 텍스트**를 읽어서 씁니다.

```javascript
// payment.js (2022)
// 쿠폰을 고르면 브라우저가 할인을 계산해서 화면에 표시
const discountAmount = originAmount * (Number(dcPct) * 0.01);
document.querySelector("#total-amount>p").innerText = (originAmount - discountAmount).toLocaleString() + "원";

// 결제창을 열 때는 화면의 금액 텍스트를 다시 숫자로 바꿔서 사용
const amount = parseInt($('#total-amount').text().substring(0, ...).replace(",", ""));

IMP.request_pay({
    merchant_uid: "order_" + new Date().getTime(), // 주문번호도 브라우저가 만듦
    amount: amount,
    // ...
}, function (rsp) {
    if (rsp.success) verifyAndSavePayInfo(rsp.imp_uid);
});
```

할인 계산도, 최종 금액도, 주문번호도 모두 브라우저가 정했습니다. 서버는 결제가 끝난 뒤 아임포트에 결제 정보를 조회해서 **상태만** 확인했습니다.

```java
Payment payment = this.api.paymentByImpUid(imp_uid).getResponse(); // 검증처리

switch(payment.getStatus()) {
    case "paid" :
        result = this.payService.savePayment(payment, classId, userId, couponId);
        break;
    // ...
}
```

개발자 도구에서 `#total-amount` 텍스트를 `100원`으로 바꾸고 결제하면, 100원이 결제되고 상태는 `paid`이므로 55만 원짜리 클래스에 수강 등록이 됩니다. 주석에는 "검증처리"라고 적혀 있지만 실제로는 조회만 하고 있었습니다.

근본 원인은 **결제 전에 서버에 주문이 없었다**는 것입니다. 비교할 "원래 금액"을 서버가 갖고 있지 않으니, 확인하고 싶어도 확인할 기준이 없었습니다.

### 리메이크: 금액은 서버가 정하고, 승인 전에 비교한다

리메이크는 결제창을 열기 **전에** 서버에서 주문을 먼저 만듭니다.

```
1. POST /api/orders {ptClassId, memberCouponId}
   → 서버가 DB의 클래스 가격과 쿠폰으로 금액 계산, 주문 저장 (PENDING)
   → 응답: orderNo, amount
2. 브라우저가 이 orderNo, amount로 토스 결제창을 연다
3. 결제창 인증이 끝나면 POST /api/payments/confirm {paymentKey, orderId, amount}
   → 서버가 저장해 둔 주문 금액과 비교, 같을 때만 토스 승인 API 호출
```

금액 계산은 `Orders` 엔티티가 생성될 때 합니다. 클라이언트에게서는 클래스 id와 쿠폰 id만 받습니다.

```kotlin
// Orders.kt
/** 정가: 주문 시점의 클래스 금액 */
val originalAmount: Int = ptClass.amount

/** 할인 금액: 주문 시점에 쿠폰으로 계산해 저장 */
val discountAmount: Int = memberCoupon?.coupon?.calculateDiscount(originalAmount) ?: 0

/** 최종 결제 금액 */
val totalAmount: Int = originalAmount - discountAmount
```

승인 요청이 오면 첫 번째 트랜잭션에서 주문 금액과 요청 금액을 비교하고, 다르면 **토스를 부르지 않고** 거부합니다.

```kotlin
// PaymentTxService.kt
@Transactional
fun startConfirm(memberId: Long, orderNo: String, amount: Int): ConfirmTarget {
    val order = ordersRepository.findByOrderNoForUpdate(orderNo)
        ?: throw NotFoundException("order not found: $orderNo")

    if (order.member.id != memberId) throw NotFoundException("order not found: $orderNo")

    // 결제 금액 위변조 방지
    if (order.totalAmount != amount) throw AmountMismatchException("amount mismatch: $amount != ${order.totalAmount}")

    order.confirm(Instant.now(clock)) // PENDING인지, 기한 전인지 확인
    return ConfirmTarget(order.id!!, order.ptClass.id!!, order.memberCoupon?.id)
}
```

여기서 결제사를 바꾼 이유가 드러납니다.

| | 아임포트 (원본 연동 방식) | 토스페이먼츠 (리메이크) |
|---|---|---|
| 결제가 확정되는 시점 | 결제창에서 인증이 끝나면 확정 | 서버가 **승인 API를 불러야** 확정 |
| 서버 검증 시점 | 결제가 끝난 **뒤** 조회해서 확인 | 승인을 부르기 **전** |
| 검증에 실패하면 | 이미 결제된 돈을 취소해야 함 | 승인을 안 부르면 끝. 돈이 나가지 않음 |

아임포트도 결제 후 조회한 금액을 비교하고 다르면 취소하는 식으로 막을 수 있습니다. 다만 그러려면 "일단 돈이 나간 뒤 되돌리는" 코드가 필요하고, 그 취소가 실패하면 또 다른 문제가 생깁니다. 토스는 승인 전에 막을 수 있어서 흐름이 단순해집니다.

마지막으로 DB에도 금액 규칙을 걸어 두었습니다. 애플리케이션 코드가 어떻게 바뀌든 금액이 맞지 않는 주문은 저장되지 않습니다.

```sql
CONSTRAINT ck_orders_amounts CHECK (original_amount >= 0
                                    AND discount_amount BETWEEN 0 AND original_amount
                                    AND total_amount = original_amount - discount_amount)
```

테스트는 금액을 바꿔서 승인했을 때 400이 나오는지, 그리고 **가짜 토스 클라이언트가 한 번도 호출되지 않았는지**를 확인합니다.

```kotlin
@Test
fun `금액을 바꿔서 승인하면 400이고 토스를 부르지 않는다`() {
    val me = signupAndLogin()
    val order = createOrder(me, savePtClass())   // 100,000원 클래스

    confirm(me, order["orderNo"].asString(), 100).andExpect {
        status { isBadRequest() }
        jsonPath("$.code") { value("AMOUNT_MISMATCH") }
    }
    assertEquals(0, toss.calls.get())
}
```

---

## 허점 4: 회원 id를 요청에서 받았다

원본의 결제 화면에는 로그인한 회원의 id가 hidden input으로 들어 있었고, 결제가 끝나면 이 값을 그대로 서버에 보냈습니다.

```html
<!-- payment.jsp (2022) -->
<input type="hidden" name="user-id" value="${__LOGIN__.userId}" />
```

```javascript
// payment.js (2022)
const params = { "classId": classId, "userId": userId, "couponId": couponId };
$.ajax({ type: "POST", url: "/pay/verify/" + imp_uid, data: params, ... });
```

```java
// PayController.java (2022)
public APIResponse paymentByImpUid(
        @PathVariable(value = "imp_uid") String imp_uid,
        String classId,
        String userId,   // 요청 파라미터를 그대로 사용
        String couponId) { ... }
```

서버는 이 `userId`가 지금 로그인한 사람인지 확인하지 않았습니다. 로그인 인터셉터도 `/user/loginPost`에만 걸려 있어서 `/pay/verify`는 로그인하지 않아도 호출할 수 있었습니다. `userId`를 다른 회원의 id로 바꿔 보내면 결제와 수강 등록이 그 회원 이름으로 들어가고, 쿠폰도 그 회원의 것이 사용 처리됩니다.

### 리메이크: 회원은 세션에서만 꺼낸다

리메이크의 컨트롤러는 회원 id를 요청에서 받지 않습니다. Spring Security가 세션에 저장한 로그인 정보를 `@AuthenticationPrincipal`로 꺼내 씁니다.

```kotlin
/** 회원 id는 요청 본문에서 받지 않고 항상 로그인 세션에서 꺼낸다 */
@RestController
class OrderController(...) {

    @PostMapping("/api/orders")
    @ResponseStatus(HttpStatus.CREATED)
    fun create(
        @AuthenticationPrincipal me: LoginMember,
        @Valid @RequestBody request: CreateOrderRequest,
    ): CreateOrderResult = orderService.createOrder(me.id, request.ptClassId, request.memberCouponId)
}

data class CreateOrderRequest(
    val ptClassId: Long,
    val memberCouponId: Long? = null,   // memberId 필드 자체가 없음
)
```

요청 DTO에 `memberId` 필드가 아예 없으니, 누가 본문에 `memberId`를 넣어 보내도 무시됩니다.

승인할 때도 주문이 로그인한 회원의 것인지 확인합니다. 앞의 `startConfirm`에서 남의 주문이면 403이 아니라 **404**를 던집니다. 403으로 답하면 "그 주문번호가 존재한다"는 정보를 알려주게 되기 때문입니다.

```kotlin
// 남의 주문은 응답하지 않음
if (order.member.id != memberId) throw NotFoundException("order not found: $orderNo")
```

테스트는 두 가지입니다. 본문에 다른 회원의 id를 넣어도 주문은 로그인한 회원으로 만들어지는지, 그리고 남의 주문을 승인하려 하면 404이면서 토스를 부르지 않는지입니다.

```kotlin
@Test
fun `주문은 본문에 memberId를 넣어도 무시하고 로그인한 회원으로 만든다`() {
    val me = signupAndLogin()
    val other = signupAndLogin()

    val order = postJson(
        "/api/orders",
        json("ptClassId" to savePtClass(), "memberId" to other.memberId),
        me.session,
    ).andExpect { status { isCreated() } }.body()

    assertEquals(me.memberId, orderMemberId(order["orderNo"].asString()))
}

@Test
fun `남의 주문을 승인하려 하면 404이고 토스를 부르지 않는다`() {
    val owner = signupAndLogin()
    val order = createOrder(owner, savePtClass())

    confirm(signupAndLogin(), order["orderNo"].asString(), order["amount"].asInt()).andExpect {
        status { isNotFound() }
        jsonPath("$.code") { value("NOT_FOUND") }
    }
    assertEquals(0, toss.calls.get())
}
```

---

## 정리

| # | 원본 | 결과 | 리메이크 | 테스트 |
|---|---|---|---|---|
| 1 | 실패를 `return "FAIL:02"`로 처리 | 반쯤 저장된 채 커밋 | 실패는 모두 예외, 규칙은 엔티티의 `check()`/`require()` | 정원이 차서 실패하면 선점했던 쿠폰도 되돌아간다 |
| 2 | `ServiceException extends Exception` | checked 예외라 롤백 안 됨 | `BusinessException : RuntimeException` | 위와 같음 |
| - | 트랜잭션 매니저 설정 없음 | `@Transactional` 자체가 동작 안 함 | Spring Boot 자동 설정 + 롤백 테스트로 확인 | 위와 같음 |
| 3 | 화면 텍스트에서 금액을 읽고, 서버는 상태만 확인 | 100원에 수강 등록 | 결제 전에 서버가 주문과 금액을 만들고, 승인 전에 비교. DB `CHECK` | 금액을 바꿔서 승인하면 400이고 토스를 부르지 않는다 |
| 4 | `userId`를 요청 파라미터로 받음 | 남의 계정으로 결제 | `@AuthenticationPrincipal`, 남의 주문은 404 | memberId를 넣어도 무시, 남의 주문 승인은 404 |

네 가지 모두 "**서버가 직접 확인하지 않은 것을 믿었다**"는 점이 같습니다. `@Transactional`이 붙어 있으니 롤백될 거라고 믿었고, 화면에 보이는 금액이 맞을 거라고 믿었고, 화면이 보낸 회원 id가 본인일 거라고 믿었습니다.

다음 편에서는 요청이 **동시에** 들어올 때만 드러나는 허점 5~7번(쿠폰 재사용, 정원 초과, 중복 결제)을 다룹니다.
