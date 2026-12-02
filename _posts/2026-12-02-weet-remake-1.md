---
title: "[weet 리메이크 #1] 4년 전 결제 코드를 다시 읽고 허점 8개를 찾았습니다"
author: shurimp
date: 2026-12-02 09:00:00 +0900
categories: ["Project", "Weet"]
tags: [weet, 리메이크, 결제, 결제 시스템, 토스페이먼츠, 아임포트, spring boot, kotlin, jpa, mybatis, 트랜잭션, 동시성, testcontainers, 코드 리뷰, 리팩토링]
# 이미지 삽입 시 아래 줄 주석 제거
image: 
   path: posts/12-1.png
   alt: weet remake
---

> 2022년 팀 프로젝트에서 제가 맡았던 PT 클래스 결제 코드를 4년 만에 다시 읽었습니다. 데모에서는 문제없이 돌아가던 코드였는데, 다시 보니 반쯤 저장된 채 커밋되는 트랜잭션, 클라이언트가 보낸 금액을 그대로 믿는 검증, 정원 초과 판매 같은 허점이 8개 보였습니다. 이 시리즈는 그 결제 모듈을 Kotlin + Spring Boot 4 + 토스페이먼츠로 다시 설계하면서, 원본 코드와 새 코드를 나란히 놓고 비교한 기록입니다.

## 주요 키워드

- 결제 시스템 리메이크, 4년 전 코드 다시 읽기
- Spring 5 + MyBatis + JSP → Kotlin + Spring Boot 4 + JPA
- 아임포트 사후 검증 vs 토스페이먼츠 서버 승인
- `@Transactional`과 checked 예외 롤백
- 결제 금액 위변조, 정원 초과, 쿠폰 재사용, 중복 결제
- 단정문 없는 테스트 vs Testcontainers 통합·동시성 테스트

---

## weet는 어떤 프로젝트였나

[weet](https://github.com/weeeeeeet/weet)는 2022년에 7명이 함께 만든 PT 매칭 플랫폼입니다. 트레이너가 PT 클래스를 열면 회원이 클래스를 골라 결제하고, 수강을 시작하면 대시보드에서 식단·운동 기록을 남기고 트레이너에게 피드백을 받는 서비스였습니다.

저는 그중 **클래스 결제와 쿠폰**을 맡았습니다. 결제창을 띄우고, 결제가 끝나면 결제 정보를 저장하고, 회원을 수강생으로 등록하고, 쓴 쿠폰을 사용 처리하는 부분입니다.

| 항목    | 2022 원본                                                |
| ------- | -------------------------------------------------------- |
| 기간    | 2022년 9월 ~ 10월                                        |
| 인원    | 7명                                                      |
| 스택    | Java 11, Spring 5.3 (XML 설정), MyBatis 3.5, JSP, Oracle |
| 결제    | 아임포트(현 포트원)                                      |
| 내 담당 | 클래스 결제, 쿠폰                                        |

> 원본 코드는 비교할 때 기준이 흔들리지 않도록 커밋 [`8d4509a`](https://github.com/weeeeeeet/weet/tree/8d4509ac7d2c8a2299b1f04f91a12b808693b0c4)(2022-10-07, 프로젝트 마지막 커밋)로 고정해서 인용합니다.

---

## 4년 전 결제 코드 다시 읽기

결제의 핵심은 두 메서드였습니다. 결제창에서 결제가 끝나면 브라우저가 `/pay/verify/{imp_uid}`를 부르고, 컨트롤러가 아임포트에 결제 정보를 조회한 뒤 상태가 `paid`면 서비스에 저장을 맡깁니다.

```java
// PayController.java (2022)
@ResponseBody
@PostMapping("/verify/{imp_uid}")
public APIResponse paymentByImpUid(
        @PathVariable(value = "imp_uid") String imp_uid,
        String classId,
        String userId,     // 요청 파라미터로 받은 회원 id
        String couponId
    ) throws IamportResponseException, IOException, ControllerException {

    APIResponse res = new APIResponse();
    String result = "";
    Payment payment = this.api.paymentByImpUid(imp_uid).getResponse(); // 검증처리

    try {
        switch(payment.getStatus()) {
            case "paid" :
                result = this.payService.savePayment(payment, classId, userId, couponId);
                break;
            case "failed" :
                result = "FAIL:04";
                break;
        }
        res.add("result", result);
        res.add("orderNum", payment.getMerchantUid());
    } catch (ServiceException e) {
        throw new ControllerException(e);
    }
    return res;
}
```

```java
// PayServiceImpl.java (2022)
@Override
@Transactional
public String savePayment(Payment payment, String classId, String userId, String couponId)
        throws ServiceException {

    PaymentDTO dto = new PaymentDTO();
    dto.setPayAmount(payment.getAmount().intValue());
    // ... 결제 정보 세팅

    try {
        // 실패한 메소드 종류에 따라 오류코드 반환
        if(this.payMapper.insertPayInfo(dto) != 1)                    return "FAIL:01";
        if(this.payMapper.insertClassListener(classId, userId) != 1)  return "FAIL:02";
        if(this.couponMapper.updateCouponUsage(couponId, userId) != 1) return "FAIL:03";

        return "SUCCESS";
    } catch(UncategorizedSQLException e) {
        throw e;
    } catch(Exception e) {
        throw new ServiceException(e);
    }
}
```

당시에는 "결제 → 저장 → 수강 등록 → 쿠폰 사용"이 순서대로 잘 돌아갔고 발표 데모에서도 문제가 없었습니다. 지금 다시 읽으면 이 20여 줄 안에 질문이 계속 생깁니다.

- `return "FAIL:02"`로 끝나면 `@Transactional`은 롤백할까? 결제 정보는 이미 INSERT됐는데
- `ServiceException`이 checked 예외라면, 예외가 나도 롤백될까?
- `status == "paid"`만 보고, 결제된 **금액**이 클래스 가격과 같은지는 어디서 확인할까?
- `userId`를 요청 파라미터로 받으면, 다른 사람의 id를 넣었을 때는?
- 정원이 다 찼는지는 누가 확인할까? 두 명이 동시에 마지막 자리를 결제하면?
- 같은 요청이 두 번 오면?

---

## 원본에서 찾은 허점 8개

질문을 하나씩 확인해 보니 실제로 뚫리는 곳이 8개였습니다. 링크는 모두 고정 커밋의 해당 줄로 걸었습니다.

| #   | 원본 코드                                                                                                                                                                                          | 결과                                                                        | 다룰 편 |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | ------- |
| 1   | [실패를 `return "FAIL:02"` 문자열로 처리](https://github.com/weeeeeeet/weet/blob/8d4509ac7d2c8a2299b1f04f91a12b808693b0c4/src/main/java/com/weet/app/pay/service/PayServiceImpl.java#L57-L63)      | 예외가 없으니 **반쯤 저장된 채 커밋** (결제 기록은 있는데 수강 등록은 없음) | #2      |
| 2   | [`ServiceException extends Exception`](https://github.com/weeeeeeet/weet/blob/8d4509ac7d2c8a2299b1f04f91a12b808693b0c4/src/main/java/com/weet/app/exception/ServiceException.java#L5)              | Spring은 기본적으로 **checked 예외에는 롤백하지 않음**                      | #2      |
| 3   | [`status == "paid"`만 확인](https://github.com/weeeeeeet/weet/blob/8d4509ac7d2c8a2299b1f04f91a12b808693b0c4/src/main/java/com/weet/app/pay/controller/PayController.java#L99-L101), 금액 검증 없음 | 브라우저에서 금액을 바꾸면 **100원에 수강 등록**                            | #2      |
| 4   | [`userId`를 요청 파라미터로 받음](https://github.com/weeeeeeet/weet/blob/8d4509ac7d2c8a2299b1f04f91a12b808693b0c4/src/main/java/com/weet/app/pay/controller/PayController.java#L86)                | 남의 계정으로 결제·수강 등록 가능                                           | #2      |
| 5   | [쿠폰 사용 UPDATE에 미사용 조건 없음](https://github.com/weeeeeeet/weet/blob/8d4509ac7d2c8a2299b1f04f91a12b808693b0c4/src/main/resources/com/weet/app/pay/mapper/CouponMapper.xml#L57-L65)         | 이미 쓴 쿠폰을 계속 재사용                                                  | #3      |
| 6   | [정원 확인 없이 수강생 INSERT](https://github.com/weeeeeeet/weet/blob/8d4509ac7d2c8a2299b1f04f91a12b808693b0c4/src/main/resources/com/weet/app/pay/mapper/PayMapper.xml#L43-L56)                   | 정원 초과 판매                                                              | #3      |
| 7   | [검증 흐름 전체에 중복 요청 방어 없음](https://github.com/weeeeeeet/weet/blob/8d4509ac7d2c8a2299b1f04f91a12b808693b0c4/src/main/java/com/weet/app/pay/controller/PayController.java#L82-L117)      | 요청이 두 번 오면 결제·수강 등록도 두 번                                    | #3      |
| 8   | [환불 API가 `return null`](https://github.com/weeeeeeet/weet/blob/8d4509ac7d2c8a2299b1f04f91a12b808693b0c4/src/main/java/com/weet/app/pay/controller/PayController.java#L129-L135)                 | 환불 미구현                                                                 | #4      |

1~4번은 "실패하면 되돌리고, 클라이언트가 보낸 값은 믿지 않는다"는 기본기의 문제이고, 5~7번은 요청이 동시에 들어올 때만 드러나는 문제입니다. 8번은 기능 자체가 비어 있었습니다.

### 하나 더: 코드에 들어 있던 API 시크릿

목록에는 넣지 않았지만, 아임포트 REST API 키와 시크릿이 컨트롤러 생성자에 문자열로 들어 있었습니다.

```java
public PayController() {
    this.api = new IamportClient("<REST API 키>", "<REST API 시크릿>"); // 실제 값이 그대로 커밋돼 있었음
}
```

공개 레포라 누구나 볼 수 있는 상태였습니다. 리메이크에서는 토스 키를 환경 변수로만 받고, 서버의 `.env`와 GitHub Secrets에만 둡니다.

---

## 테스트도 다시 봤습니다

원본에도 테스트 파일은 22개 있었습니다. 그중 결제·쿠폰 관련은 쿠폰 테스트 3개였고, 이렇게 생겼습니다.

```java
// CouponServiceTests.java (2022)
@Test
@Order(3)
@DisplayName("3. 내쿠폰 등록 테스트")
void 내쿠폰등록() throws ServiceException {
    String couponId = "WEETWITHINSTAGRAM";
    String userId = "user1";

    if(this.service.createMyCoupon(couponId, userId)) log.info("쿠폰등록완료");
    else log.info("쿠폰등록실패");
}
```

단정문(`assert`)이 없습니다. 쿠폰 등록이 실패해도 로그에 "쿠폰등록실패"가 찍힐 뿐 테스트는 통과합니다. 사실상 "실행해 보고 콘솔을 눈으로 확인하는 코드"였고, 결제(`PayService`)에는 테스트가 아예 없었습니다.

리메이크에서는 허점마다 그 허점을 막았다는 것을 보여주는 테스트를 먼저 정했습니다.

```kotlin
@Test
fun `정원 10명에 20명이 동시에 주문하면 정확히 10명만 성공한다`() { ... }

@Test
fun `금액을 바꿔서 승인하면 400이고 토스를 부르지 않는다`() { ... }

@Test
fun `같은 쿠폰으로 서로 다른 클래스를 동시에 주문하면 하나만 성공한다`() { ... }
```

테스트는 약 280개이고, 동시성 테스트는 H2가 아니라 Testcontainers로 띄운 실제 PostgreSQL에서 돌립니다. push할 때마다 GitHub Actions에서 전부 실행되고, 통과해야 배포됩니다.

---

## 기술 스택 비교: 2022 vs 2026

| 항목        | 2022 원본                      | 2026 리메이크                                     | 바꾼 이유                                                         |
| ----------- | ------------------------------ | ------------------------------------------------- | ----------------------------------------------------------------- |
| 언어        | Java 11                        | Kotlin 2.4 (JVM 21)                               |                                                                   |
| 프레임워크  | Spring 5.3 + XML 설정          | Spring Boot 4.2                                   |                                                                   |
| 데이터 접근 | MyBatis 3.5                    | Spring Data JPA + QueryDSL                        | 상태 전이 규칙을 엔티티에 모으기 위해                             |
| DB          | Oracle                         | PostgreSQL 17 + Flyway                            | 부분 유니크 인덱스로 "환불 뒤 재수강"을 DB 제약으로 표현          |
| 화면        | JSP                            | 정적 HTML + 바닐라 JS                             | Spring이 `static/`을 그대로 서빙, 같은 도메인이라 CORS 불필요     |
| 결제        | 아임포트                       | 토스페이먼츠                                      | 서버가 승인해야 결제가 끝나는 구조라 **승인 전에** 검증할 수 있음 |
| 인증        | `HttpSession`에 직접 저장      | Spring Security 세션                              |                                                                   |
| 테스트      | JUnit 5, 단정문 없는 로그 확인 | JUnit 5, Testcontainers, MockMvc                  |                                                                   |
| 배포        | -                              | docker compose, nginx, Cloudflare, GitHub Actions |                                                                   |

가장 큰 변화는 결제사입니다. 원본의 아임포트 연동은 **결제가 끝난 뒤** 서버가 결과를 조회해서 확인하는 흐름이었습니다. 검증에 실패하면 이미 빠져나간 돈을 다시 취소해야 합니다. 토스페이먼츠는 결제창 인증이 끝나도 **서버가 승인 API를 불러야** 결제가 확정됩니다. 그래서 금액이나 주문자가 맞지 않으면 승인을 부르지 않으면 되고, 돈은 처음부터 나가지 않습니다. 이 차이는 2편에서 자세히 다룹니다.

---

## 다시 만든 구조 한눈에 보기

```
com.shurimp.weet_remake
├── domain       엔티티와 상태 전이 규칙 (Orders, PtClass, MemberCoupon, Payment, Reservation)
├── repository   Spring Data JPA, 비관적 락 조회, QueryDSL 검색
├── service      주문 생성·취소, 만료 스케줄러, 쿠폰
├── payment      토스 클라이언트, 승인·환불 3단계, 복구 스케줄러
├── web          컨트롤러, 공통 예외 처리
├── auth         회원가입, 체험 회원
└── config       Security, QueryDSL, Clock, 스케줄링
```

원본은 결제가 "결제 정보 INSERT → 수강생 INSERT → 쿠폰 UPDATE" 세 줄이었습니다. 리메이크는 **주문**을 먼저 만들고, 주문이 상태를 따라 움직이게 했습니다.

```
PENDING ──승인 시작──▶ CONFIRMING ──승인 성공──▶ PAID ──환불 시작──▶ REFUNDING ──▶ REFUNDED
   │                      ├──승인 거절──▶ FAILED
   │                      └──결과 모름──▶ 복구 스케줄러가 토스에 조회해서 확정
   ├──결제창 닫음──▶ FAILED
   └──15분 경과──▶ EXPIRED
```

주문을 만들 때 서버가 DB에서 금액을 계산하고, 정원 한 자리와 쿠폰을 미리 잡아 둡니다. 결제 승인 요청이 오면 이 주문과 비교해서 맞을 때만 토스를 부릅니다. 원본에서 클라이언트가 들고 다니던 값(금액, 회원 id, 쿠폰)을 전부 서버의 주문이 갖게 된 셈입니다.

배포는 VM 한 대에서 docker compose로 앱과 PostgreSQL을 띄우고, 앞에 nginx와 Cloudflare를 두었습니다. `main`에 push하면 GitHub Actions가 테스트를 돌리고, 통과하면 SSH로 서버에 들어가 새 이미지로 교체합니다.

```
브라우저 ─HTTPS─▶ Cloudflare ─▶ nginx ─▶ app (127.0.0.1:18080) ─▶ PostgreSQL 17
                                        └────── docker compose ──────┘
```

---

## 직접 체험해 보기

[weet.shurimp.com](https://weet.shurimp.com)에서 **체험하기**를 누르면 방문자마다 새 체험 회원이 만들어집니다. 쿠폰을 받고 100원짜리 체험 클래스를 토스페이먼츠 테스트 결제로 주문한 뒤, 결제 내역에서 환불까지 해볼 수 있습니다. 코드는 [GitHub](https://github.com/shu-rimp/weet-remake)에 있습니다.

---

## 시리즈 구성

| 편     | 내용                                                       | 허점       |
| ------ | ---------------------------------------------------------- | ---------- |
| **#1** | 4년 전 결제 코드를 다시 읽고 허점 8개를 찾았습니다 (이 글) | 전체       |
| #2     | 롤백되지 않는 트랜잭션과 클라이언트를 믿은 결제            | 1, 2, 3, 4 |
| #3     | 정원 초과, 쿠폰 재사용, 중복 결제: 동시성                  | 5, 6, 7    |
| #4     | 결제 승인 3단계 트랜잭션과 복구 스케줄러, 환불             | 8          |

다음 편에서는 `return "FAIL:02"`가 왜 반쯤 저장된 데이터를 남기는지, 그리고 금액과 회원 id를 클라이언트에게서 받지 않도록 바꾼 과정을 다룹니다.
