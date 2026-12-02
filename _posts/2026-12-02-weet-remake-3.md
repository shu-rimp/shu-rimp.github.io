---
title: "[weet 리메이크 #3] 정원 초과, 쿠폰 재사용, 중복 결제: 결제 동시성 문제"
author: shurimp
date: 2026-12-02 09:20:00 +0900
categories: ["Project", "Weet"]
tags: [weet, 리메이크, 결제, 동시성, 동시성 제어, 비관적 락, select for update, pessimistic lock, 부분 유니크 인덱스, partial unique index, postgresql, 데드락, 락 순서, countdownlatch, testcontainers, 중복 결제]
# 이미지 삽입 시 아래 줄 주석 제거
image: 
   path: posts/12-1.png
   alt: weet remake
---

> 2022년 결제 코드에서 찾은 허점 중 5~7번, 요청이 동시에 들어올 때만 드러나는 문제를 다룹니다. 이미 쓴 쿠폰을 다시 쓸 수 있었고, 정원을 확인하지 않고 수강생을 넣었고, 같은 결제 요청이 두 번 오면 두 번 저장됐습니다. 리메이크에서 `SELECT … FOR UPDATE` 비관적 락, 상태 전이, PostgreSQL 부분 유니크 인덱스로 이를 막고, `CountDownLatch`로 스레드를 동시에 출발시키는 테스트로 확인한 과정을 정리했습니다.

## 주요 키워드

- 동시성 문제: check-then-act 경쟁 조건
- 비관적 락 `SELECT … FOR UPDATE`, JPA `@Lock(PESSIMISTIC_WRITE)`
- 쿠폰 상태 전이 `UNUSED → RESERVED → USED`
- PostgreSQL 부분 유니크 인덱스(partial unique index)
- 락 순서 고정으로 데드락 피하기
- `CountDownLatch` 동시성 테스트, Testcontainers

---

## 동시성 문제는 왜 원본에서 보이지 않았나

원본은 발표 데모까지 문제없이 돌아갔습니다. 데모는 한 사람이 한 번씩 결제했기 때문입니다. 이번 글의 세 가지 허점은 모두 **두 요청이 거의 같은 순간에 들어올 때** 생깁니다.

- 같은 쿠폰으로 두 탭에서 동시에 결제
- 정원이 한 자리 남은 클래스를 두 사람이 동시에 결제
- 결제 버튼을 두 번 누르거나 네트워크가 요청을 재전송

이런 상황은 혼자 클릭해 봐서는 재현되지 않고, 테스트로 일부러 만들어야 보입니다.

---

## 허점 5: 이미 쓴 쿠폰을 다시 쓸 수 있었다

원본의 쿠폰함 조회는 미사용 쿠폰만 보여줬습니다.

```xml
<!-- CouponMapper.xml (2022): 내 쿠폰 목록 -->
WHERE c.coupon_id = t.coupon_id
  AND user_id = #{ userId }
  AND coupon_used = 'N'
```

그런데 이건 **화면에 보여주는 목록**일 뿐이었습니다. 결제가 끝나면 브라우저가 고른 `couponId`를 서버에 보내고, 서버는 그 쿠폰을 사용 처리하는 UPDATE를 실행합니다. 이 UPDATE에는 "아직 안 쓴 쿠폰일 때만"이라는 조건이 없었습니다.

```xml
<!-- CouponMapper.xml (2022): 쿠폰 사용 처리 -->
<update id="updateCouponUsage">
    UPDATE t_coupon_usage
    SET coupon_used = 'Y',
        coupon_apply_ts = current_date
    WHERE coupon_id = #{couponId}
      AND user_id = #{userId}
</update>
```

이미 `'Y'`인 쿠폰에 다시 실행해도 1행이 갱신되고, 서비스는 성공으로 판단합니다. 2편에서 본 것처럼 할인 금액은 브라우저가 계산했으니, 요청의 `couponId`만 예전에 쓴 쿠폰으로 바꾸면 할인을 몇 번이고 다시 받을 수 있었습니다. 화면을 조작하지 않아도 두 탭에서 같은 쿠폰을 골라 동시에 결제하면 두 결제 모두 할인이 들어갑니다.

`AND coupon_used = 'N'`을 붙이는 것만으로는 충분하지 않습니다. 원본은 **결제가 끝난 뒤에** 쿠폰을 사용 처리했기 때문에, UPDATE가 0행이 되어 `"FAIL:03"`이 나와도 할인된 금액은 이미 결제된 뒤입니다. 쿠폰은 결제 전에 잡아 둬야 합니다.

### 리메이크: 쿠폰도 상태를 갖는다

리메이크에서 회원이 받은 쿠폰(`MemberCoupon`)은 세 가지 상태를 오갑니다.

| 상태 | 언제 | 다음 상태 |
|---|---|---|
| `UNUSED` | 발급 직후, 또는 반납·환불로 돌아왔을 때 | 주문하면 `RESERVED` |
| `RESERVED` | 주문을 만들 때 선점 | 결제 성공 시 `USED`, 실패·만료 시 `UNUSED` |
| `USED` | 결제 승인 성공 | 환불 시 `UNUSED` |

```kotlin
// MemberCoupon.kt
fun reserve(today: LocalDate) {
    check(state == MemberCouponState.UNUSED) { "only unused coupon can be reserved: $state" }
    check(coupon.isUsable(today)) { "coupon is not usable on $today" }
    state = MemberCouponState.RESERVED
}

fun use() {
    check(state == MemberCouponState.RESERVED) { "only reserved coupon can be used: $state" }
    state = MemberCouponState.USED
    usedAt = Instant.now()
}

/** 주문 실패, 만료 시 선점 해제 */
fun release() {
    check(state == MemberCouponState.RESERVED) { "only reserved coupon can be released: $state" }
    state = MemberCouponState.UNUSED
}

/** 환불 */
fun restore() {
    check(state == MemberCouponState.USED) { "only used coupon can be restored: $state" }
    state = MemberCouponState.UNUSED
    usedAt = null
}
```

주문할 때 쿠폰 행을 `SELECT … FOR UPDATE`로 잠그고 `reserve()`를 부릅니다. 같은 쿠폰으로 두 주문이 동시에 들어오면 두 번째 요청은 첫 번째 트랜잭션이 끝날 때까지 기다렸다가 `RESERVED` 상태를 보고 `check()`에서 실패합니다.

```kotlin
interface MemberCouponRepository : JpaRepository<MemberCoupon, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select mc from MemberCoupon mc where mc.id = :id")
    fun findByIdForUpdate(id: Long): MemberCoupon?
}
```

여기에 DB 제약을 하나 더 겁니다. 발급 쿠폰 하나는 **진행 중이거나 결제된 주문 하나에만** 걸릴 수 있습니다.

```sql
CREATE UNIQUE INDEX uk_orders_active_coupon
    ON orders (member_coupon_id)
    WHERE member_coupon_id IS NOT NULL AND state IN ('PENDING', 'CONFIRMING', 'PAID', 'REFUNDING');
```

일반 `UNIQUE (member_coupon_id)`로 걸면 실패하거나 만료된 주문이 쿠폰을 영원히 붙잡습니다. 결제창을 닫아서 실패한 주문의 쿠폰은 다음 주문에 다시 쓸 수 있어야 합니다. 그래서 PostgreSQL의 **부분 유니크 인덱스**로 `FAILED`, `EXPIRED`, `REFUNDED` 주문은 빼고 검사합니다. 원본이 쓰던 Oracle에는 이 문법이 없어서(함수 기반 인덱스로 흉내는 낼 수 있습니다), DB를 PostgreSQL로 바꾼 이유 중 하나가 이것이었습니다.

테스트는 한 회원이 같은 쿠폰으로 서로 다른 클래스 5개를 동시에 주문합니다.

```kotlin
@Test
fun `같은 쿠폰으로 서로 다른 클래스를 동시에 주문하면 하나만 성공한다`() {
    val memberId = saveMember()
    val ptClassIds = (1..5).map { savePtClass() }
    val memberCouponId = amountCoupon(memberId)

    val results = runConcurrently(5) { i -> orderService.createOrder(memberId, ptClassIds[i], memberCouponId) }

    assertEquals(1, results.count { it.isSuccess })
    assertEquals(MemberCouponState.RESERVED, couponState(memberCouponId))
    assertEquals(1, ptClassIds.sumOf { reservedCount(it) })   // 실패한 4건은 자리도 잡지 않았다
}
```

쿠폰 발급도 같은 방식입니다. `UNIQUE (member_id, coupon_id)`를 걸고 "같은 회원이 동시에 여러 번 요청해도 한 장만 발급된다"를 테스트로 확인합니다.

---

## 허점 6: 정원을 확인하지 않고 수강생을 넣었다

원본의 클래스에는 모집 정원(`classRecruitMaxNum`)과 현재 신청 인원(`currentRegCnt`)이 있었고, 화면에도 표시됐습니다. 하지만 결제가 끝나면 수강생 테이블에 그냥 INSERT했습니다.

```xml
<!-- PayMapper.xml (2022) -->
<insert id="insertClassListener">
    INSERT INTO t_class_listener (class_listener, class_id, user_id)
    VALUES (class_listener_seq.nextval, #{classId}, #{userId})
</insert>
```

정원이 10명인 클래스에 11번째, 20번째 결제가 와도 모두 등록됐습니다.

### 확인 코드를 넣어도 동시에 오면 뚫린다

"INSERT 전에 인원을 세서 비교하면 되지 않나" 싶지만, 확인과 저장 사이에 다른 요청이 끼어들면 소용이 없습니다. 정원 10명에 9명이 찬 상태에서 두 요청이 동시에 들어오면 이렇게 됩니다.

| 시점 | 요청 A | 요청 B |
|---|---|---|
| 1 | `SELECT count(*)` → 9 | |
| 2 | | `SELECT count(*)` → 9 |
| 3 | 9 < 10이므로 INSERT | |
| 4 | | 9 < 10이므로 INSERT |
| 결과 | 11명 | |

확인(check)하고 나서 행동(act)하는 사이에 상태가 바뀌는 **check-then-act** 경쟁 조건입니다. 일반 `SELECT`는 다른 트랜잭션을 막지 않기 때문에 두 요청이 같은 숫자를 봅니다.

### 리메이크: 클래스 행을 잠그고 자리를 센다

리메이크는 클래스에 `reserved_count`(잡힌 자리 수) 컬럼을 두고, 자리를 잡을 때 클래스 행을 `SELECT … FOR UPDATE`로 잠급니다.

```kotlin
// PtClassRepository.kt
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select p from PtClass p where p.id = :id")
fun findByIdForUpdate(id: Long): PtClass?

// PtClass.kt
fun reserve() {
    check(state == PtClassState.RECRUITING) { "only recruiting class can be reserved: $state" }
    check(reservedCount < capacity) { "class is full: $capacity" }
    reservedCount++
}

fun release() {
    check(reservedCount > 0) { "no one reserved: $reservedCount" }
    reservedCount--
}
```

같은 상황을 다시 보면 이렇게 바뀝니다.

| 시점 | 요청 A | 요청 B |
|---|---|---|
| 1 | `SELECT … FOR UPDATE` → 9, 행 잠금 | |
| 2 | | `SELECT … FOR UPDATE` → **A가 끝날 때까지 대기** |
| 3 | 9 < 10, 10으로 올리고 커밋 | |
| 4 | | 잠금 획득 → 10, `check()` 실패 → 롤백 |
| 결과 | 10명 | |

자리는 **결제가 끝났을 때가 아니라 주문을 만들 때** 잡습니다. 결제창에서 카드 정보를 입력하는 동안 다른 사람이 마지막 자리를 가져가면 안 되기 때문입니다. 대신 결제창만 열고 떠난 사람이 자리를 붙잡게 되는데, 이건 15분 뒤 만료 스케줄러가 풀어 줍니다(4편에서 다룹니다).

DB에는 최후의 방어선으로 CHECK 제약을 겁니다. 애플리케이션 코드에서 락을 빠뜨리는 실수를 해도 정원을 넘는 값은 저장되지 않습니다.

```sql
CONSTRAINT ck_pt_class_reserved CHECK (reserved_count BETWEEN 0 AND capacity)
```

### 동시성 테스트: 스레드를 같은 순간에 출발시키기

정원 10명인 클래스에 20명이 동시에 주문하는 테스트입니다.

```kotlin
@Test
fun `정원 10명에 20명이 동시에 주문하면 정확히 10명만 성공한다`() {
    val ptClassId = savePtClass(capacity = 10)
    val memberIds = (1..20).map { saveMember() }

    val results = runConcurrently(20) { i -> orderService.createOrder(memberIds[i], ptClassId, null) }

    assertEquals(10, results.count { it.isSuccess })
    assertTrue(results.filter { it.isFailure }.all { it.exceptionOrNull() is IllegalStateException }) {
        "정원 초과가 아닌 실패가 섞여 있음: ${results.mapNotNull { it.exceptionOrNull() }.toSet()}"
    }
    assertEquals(10, reservedCount(ptClassId))
    assertEquals(10, orderCount(ptClassId))
}
```

성공 개수만 세지 않고, **실패한 10건이 모두 정원 초과 때문인지**도 확인합니다. 데드락이나 커넥션 부족처럼 엉뚱한 이유로 실패한 것까지 "10명 성공"으로 세면 테스트가 우연히 통과할 수 있기 때문입니다.

스레드를 동시에 출발시키는 도우미는 `CountDownLatch` 두 개로 만들었습니다.

```kotlin
private fun runConcurrently(n: Int, task: (Int) -> Unit): List<Result<Unit>> {
    val pool = Executors.newFixedThreadPool(n)
    val ready = CountDownLatch(n)   // 모든 스레드가 준비됐는지
    val start = CountDownLatch(1)   // 출발 신호
    try {
        val futures = (0 until n).map { i ->
            pool.submit<Result<Unit>> {
                ready.countDown()
                start.await()           // 출발 신호까지 대기
                runCatching { task(i) }
            }
        }
        ready.await()       // n개 스레드가 모두 출발선에 서면
        start.countDown()   // 한꺼번에 출발
        return futures.map { it.get(60, TimeUnit.SECONDS) }
    } finally {
        pool.shutdownNow()
    }
}
```

스레드를 그냥 순서대로 띄우면 앞 스레드가 끝난 뒤에 뒤 스레드가 시작되는 경우가 많아서 경쟁이 잘 일어나지 않습니다. 모든 스레드를 출발선에 세워 두고 신호 하나로 풀어야 실제로 겹칩니다.

두 가지를 더 신경 썼습니다.

- **테스트 클래스에 `@Transactional`을 걸지 않았습니다.** 테스트 전체를 트랜잭션 하나로 감싸면 다른 스레드가 테스트에서 만든 데이터를 볼 수 없고, 롤백 테스트도 의미가 없어집니다. 대신 테스트마다 `TRUNCATE`로 테이블을 비웁니다.
- **H2가 아니라 Testcontainers로 띄운 PostgreSQL에서 돌립니다.** 락이 어떻게 걸리고 언제 기다리는지는 DB마다 다르기 때문에, 운영과 같은 DB에서 확인해야 의미가 있습니다.

> 정원 동시성은 비관적 락 하나만 썼습니다. `UPDATE pt_class SET reserved_count = reserved_count + 1 WHERE id = ? AND reserved_count < capacity` 같은 조건부 UPDATE나 낙관적 락(`@Version`)도 가능한데, 처리량을 비교해 보지는 않았습니다. 인기 클래스에 주문이 몰리면 행 락에서 줄을 서게 되므로, 트래픽이 커지면 다시 따져 볼 부분입니다.

---

## 허점 7: 같은 요청이 두 번 오면 두 번 저장됐다

원본의 결제 검증 흐름(`/pay/verify/{imp_uid}`)에는 중복 요청을 막는 장치가 없었습니다. 결제 버튼을 두 번 누르거나 응답이 늦어 요청이 다시 가면, 두 요청 모두 아임포트 조회 결과 `paid`를 받고 `savePayment`를 실행합니다. 수강생 INSERT는 순번(`class_listener_seq.nextval`)으로 키를 만들기 때문에 두 번째 행도 그대로 들어가고, 쿠폰 UPDATE는 앞에서 본 것처럼 몇 번이든 성공합니다.

> 원본 레포에는 테이블 DDL이 없어서 결제 테이블에 유니크 제약이 있었는지는 확인하지 못했습니다. 다만 코드에는 같은 결제를 두 번 처리하지 않도록 확인하는 부분이 어디에도 없었습니다.

### 리메이크: 상태 전이 + 행 락 + 유니크 제약

리메이크에서 중복 요청은 세 겹으로 막습니다.

**1. 주문 상태 전이.** 승인은 주문이 `PENDING`일 때만 시작할 수 있습니다. 승인을 시작하면 바로 `CONFIRMING`으로 바꾸고 커밋합니다.

```kotlin
// Orders.kt
fun confirm(now: Instant) {
    check(state == OrdersState.PENDING) { "only pending order can be confirmed: $state" }
    check(now.isBefore(expiresAt)) { "order already expired: $expiresAt" }
    changeState(OrdersState.CONFIRMING)
}
```

**2. 주문 행 락.** 상태 확인과 변경 사이에 다른 요청이 끼어들지 못하도록 주문 행을 `FOR UPDATE`로 잠근 상태에서 확인합니다(`findByOrderNoForUpdate`). 같은 승인 요청이 동시에 두 번 오면 두 번째 요청은 첫 번째가 `CONFIRMING`을 커밋할 때까지 기다렸다가 `check()`에서 실패하고, **토스 승인 API는 한 번만 불립니다**.

```kotlin
@Test
fun `이미 결제된 주문을 다시 승인하면 토스를 다시 부르지 않는다`() {
    val o = Ordered()
    o.confirm()

    assertFailsWith<IllegalStateException> { o.confirm() }

    assertEquals(1, toss.calls.get())
    assertEquals(1, paymentCount(o.order.orderNo))
}
```

결제창을 닫아서 들어오는 취소 요청과 승인 요청이 경쟁하는 경우도 같은 원리입니다. 둘 다 주문 행을 잠그고 `PENDING`인지 확인하므로, 먼저 잠근 쪽만 반영됩니다. 이 테스트는 타이밍에 따라 결과가 달라지므로 10번 반복하면서 **어느 쪽이 이기든 일관된 상태로 끝나는지**를 확인합니다.

```kotlin
@Test
fun `취소와 승인이 동시에 와도 결제 완료나 취소 중 하나로만 끝난다`() {
    repeat(10) {
        val o = Ordered()
        val callsBefore = toss.calls.get()
        val start = CountDownLatch(1)

        val canceling = CompletableFuture.runAsync { start.await(); o.cancel() }
        val confirming = CompletableFuture.supplyAsync { start.await(); runCatching { o.confirm() } }
        start.countDown()
        canceling.get(10, TimeUnit.SECONDS)
        val confirmed = confirming.get(10, TimeUnit.SECONDS)

        when (orderState(o.order.orderNo)) {
            OrdersState.PAID -> {     // 승인이 이김: 쿠폰 사용, 자리 유지
                assertEquals(ConfirmPaymentResult.PAID, confirmed.getOrNull())
                assertEquals(MemberCouponState.USED, couponState(o.memberCouponId!!))
                assertEquals(1, reservedCount(o.ptClassId))
            }
            OrdersState.FAILED -> {   // 취소가 이김: 토스는 불리지 않고, 쿠폰과 자리가 풀림
                assertTrue(confirmed.exceptionOrNull() is IllegalStateException)
                assertEquals(callsBefore, toss.calls.get())
                assertEquals(MemberCouponState.UNUSED, couponState(o.memberCouponId!!))
                assertEquals(0, reservedCount(o.ptClassId))
            }
            else -> fail("예상하지 못한 상태: ${orderState(o.order.orderNo)}")
        }
    }
}
```

**3. DB 유니크 제약.** 애플리케이션 검사가 뚫려도 같은 결제가 두 번 저장되지 않도록 DB가 막습니다.

```sql
-- 결제: 주문 하나에 결제 하나, 토스 결제키도 하나
CONSTRAINT uk_payment_order       UNIQUE (order_id),
CONSTRAINT uk_payment_payment_key UNIQUE (payment_key),

-- 같은 회원이 같은 클래스를 동시에 주문하지 못하게 (진행 중인 주문끼리만)
CREATE UNIQUE INDEX uk_orders_in_progress
    ON orders (member_id, pt_class_id)
    WHERE state IN ('PENDING', 'CONFIRMING');

-- 중복 수강 방지: ACTIVE끼리만 막음 → 환불(CANCELED) 뒤 재수강은 허용
CREATE UNIQUE INDEX uk_reservation_active
    ON reservation (member_id, pt_class_id)
    WHERE state = 'ACTIVE';
```

여기서도 부분 유니크 인덱스가 쓰입니다. "같은 클래스를 두 번 수강할 수 없다"를 일반 유니크로 걸면 환불한 뒤 다시 수강하는 것도 막힙니다. `ACTIVE`인 수강끼리만 검사하면 중복 수강은 막고 재수강은 허용할 수 있습니다.

---

## 락 순서 고정: 데드락 피하기

락을 여러 개 잡으면 데드락을 신경 써야 합니다. 요청 A가 클래스 → 쿠폰 순서로, 요청 B가 쿠폰 → 클래스 순서로 잠그면, A는 쿠폰을 기다리고 B는 클래스를 기다리면서 둘 다 멈춥니다.

리메이크는 행을 잠그는 모든 곳에서 순서를 **클래스 → 쿠폰 → 주문 → 예약**으로 고정했습니다.

| 작업 | 잠그는 순서 |
|---|---|
| 주문 생성 | 클래스 → 쿠폰 |
| 결제창 닫기(취소) | 클래스 → 쿠폰 → 주문 |
| 승인 성공 저장 | 쿠폰 → 주문 |
| 승인 실패 저장 | 클래스 → 쿠폰 → 주문 |
| 만료 | 클래스 → 쿠폰 → 주문 |
| 환불 완료 | 클래스 → 쿠폰 → 주문 → 예약 |

모든 작업이 같은 순서로 잠그면, 앞의 락을 쥔 쪽이 항상 먼저 끝나므로 서로 기다리는 고리가 생기지 않습니다. 필요 없는 락은 건너뛰어도 순서만 지키면 됩니다(승인 성공은 자리를 이미 주문 때 잡았으므로 클래스를 잠그지 않습니다).

```kotlin
// OrderExpirationService.kt
fun expire(target: ExpirationTarget, now: Instant): Boolean {
    // 락 순서: 클래스 -> 쿠폰 -> 주문(주문 생성과 동일)
    ptClassRepository.findByIdForUpdate(target.ptClassId)
    target.memberCouponId?.let { memberCouponRepository.findByIdForUpdate(it) }
    val order = ordersRepository.findByIdForUpdate(target.orderId) ?: return false

    // 조회 후 결제가 시작된 경우
    if (order.state != OrdersState.PENDING) return false

    order.expire(now) // 쿠폰 release + 자리 release + 상태 EXPIRED
    return true
}
```

락을 다 잡은 뒤에 **상태를 다시 확인하는** 줄도 중요합니다. 만료 대상을 조회한 시점과 락을 잡은 시점 사이에 결제 승인이 시작됐을 수 있기 때문입니다.

---

## 정리

| # | 원본 | 결과 | 리메이크 | 테스트 |
|---|---|---|---|---|
| 5 | 쿠폰 사용 UPDATE에 미사용 조건 없음, 결제 뒤에 사용 처리 | 쓴 쿠폰 재사용 | 주문 때 행 락 + `RESERVED` 선점, 부분 유니크 인덱스 | 같은 쿠폰으로 동시에 주문하면 하나만 성공 |
| 6 | 정원 확인 없이 INSERT | 정원 초과 판매 | 클래스 행 `FOR UPDATE` + `reserved_count`, DB `CHECK` | 정원 10명에 20명 동시 주문 → 정확히 10명 |
| 7 | 중복 요청 방어 없음 | 수강 등록 두 번 | 주문 행 락 + `PENDING`일 때만 승인, 결제·수강 유니크 | 다시 승인해도 토스는 한 번, 취소·승인 경쟁 |

세 가지 모두 원인은 같습니다. 원본은 **확인하는 순간과 바꾸는 순간 사이에 다른 요청이 끼어들 수 있다**는 걸 고려하지 않았습니다. 리메이크는 그 사이를 행 락으로 묶고, 상태 전이로 "지금 이 작업을 해도 되는지"를 판단하고, DB 제약을 마지막 방어선으로 두었습니다.

다음 편에서는 마지막 허점 8번(`return null`이던 환불)과 함께, 토스 승인 API를 트랜잭션 밖으로 뺀 이유, 그리고 **결제 결과를 모를 때** 어떻게 마무리하는지를 다룹니다.
