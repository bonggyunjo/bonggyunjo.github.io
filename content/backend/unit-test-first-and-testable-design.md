---
title: "단위 테스트(Unit Test): 왜 '테스트하기 쉬운 코드'가 곧 '좋은 설계의 코드'인가"
date: 2026-12-21T20:25:00+09:00
draft: false
summary: "회귀 테스트 안전망으로서의 단위 테스트 본질과 테스트 피라미드, 좋은 단위 테스트의 FIRST 5원칙, 테스트하기 어려운 코드가 곧 SOLID 위반 신호인 이유, 테스트 대역(Test Double) 4가지 구분, 그리고 통합 테스트와의 역할 분담 및 커버리지 착각까지 정리합니다."
categories: ["Backend"]
tags: ["Testing", "Unit Test", "FIRST", "TDD", "SOLID", "Test Double", "Clean Code", "Backend"]
---

<strong>단위 테스트(Unit Test)</strong>란 함수·메서드·클래스 같은 가장 작은 코드 단위를 외부 의존성(DB, 네트워크, 파일시스템 등)으로부터 격리해, 의도한 대로 동작하는지 자동으로 검증하는 테스트를 말한다.

흔히 단위 테스트를 *"기능을 다 만든 뒤에 버그가 없는지 확인하는 검사 절차"*로만 생각하기 쉽다. 하지만 단위 테스트의 더 깊은 가치는 **내 코드가 외부 환경에 지나치게 얽히지 않고 변경에 유연하게 설계되었는지 즉시 알려 주는 설계 피드백 도구**라는 데 있다.

단순 비즈니스 규칙 하나를 검증하려는데 스프링 컨테이너나 DB를 통째로 띄워야 한다면, 그것은 테스트 도구의 한계가 아니라 **비즈니스 로직과 외부 인프라가 서로 강하게 뒤엉켜 있다는 설계 신호**다. 이 글에서는 단위 테스트의 본질과 **FIRST 원칙**부터 시작해, 왜 테스트하기 쉬운 코드가 곧 좋은 설계로 이어지는지, 그리고 단위 테스트의 한계와 통합 테스트와의 균형까지 순서대로 정리한다.

---

## 1. 단위 테스트가 필요한 이유: 수동 검증의 한계와 회귀 테스트

기능이 5개뿐인 초기 프로젝트에서는 Postman으로 API를 직접 찔러 보며 눈으로 확인해도 큰 문제가 없다. 하지만 기능이 100개를 넘어가는 순간 상황이 달라진다.

- 코드 한 줄을 리팩토링할 때마다 기존 기능 99개가 여전히 멀쩡한지 사람이 일일이 수동으로 확인하는 데는 막대한 시간과 비용이 든다.
- 결국 *"건드렸다가 어디서 부작용이 터질지 모르니 그냥 두자"*는 두려움이 생기고, 그렇게 아무도 손대지 못하는 레거시 코드가 만들어진다.

이때 기존에 잘 동작하던 기능이 코드 수정 이후에도 망가지지 않았음을 확인하는 검증을 <strong>회귀 테스트(Regression Test)</strong>라고 한다. 단위 테스트의 본질은 **가장 저렴한 비용으로 가장 빠른 회귀 테스트 피드백 루프를 돌려, 언제든 안심하고 리팩토링할 수 있는 안전망을 구축하는 것**이다.

### 테스트 피라미드: 단위 · 통합 · E2E의 비중과 역할

| 구분 | 검증 범위 | 외부 의존성 / 환경 | 실행 속도 (1건 기준) | 비중 (피라미드) | Spring 환경 예시 |
| --- | --- | --- | --- | --- | --- |
| **단위 테스트 (Unit Test)** | 클래스 · 메서드 단일 로직 | **완전 격리** (순수 메모리 실행) | **매우 빠름** (수 ms) | **가장 많음 (기반)** | 순수 JUnit 5 + Test Double |
| **통합 테스트 (Integration)** | 여러 계층 · DB · 외부 연동 조립 | 실제 DB / 컨테이너 / Mock 서버 | 보통 (수백 ms ~ 수 초) | 중간 | `@DataJpaTest`, `@SpringBootTest`, Testcontainers |
| **E2E 테스트 (End-to-End)** | 사용자 시나리오 전체 흐름 | 배포 유사 환경 전체 기동 | 느림 (수 초 ~ 수십 초) | 가장 적음 (핵심만) | API / 브라우저 시나리오 자동화 |

---

## 2. 좋은 단위 테스트의 5대 기준: FIRST 원칙

단위 테스트가 든든한 안전망 역할을 하려면 다음 다섯 가지 성질(**FIRST**)을 만족해야 한다. 하나라도 무너지면 테스트 유지보수 비용이 급격히 커져 결국 테스트를 방치하게 된다.

![테스트 피라미드와 좋은 단위 테스트의 FIRST 5원칙](/images/test-pyramid-and-first-ko.jpg)

| 원칙 | 의미 | 핵심 기준 | 자주 깨지는 안티패턴 |
| --- | --- | --- | --- |
| **F — Fast** | 빠른 실행 | 수백 개를 돌려도 수 초 내에 끝나야 함 | 단순 도메인 계산에 `@SpringBootTest`로 전체 빈 기동, 실제 DB 연결, `Thread.sleep()` 사용 |
| **I — Independent** | 독립적 실행 | 실행 순서나 다른 테스트 결과에 영향받지 않아야 함 | `static` 변수·공유 컬렉션 미초기화, `createUserTest`가 먼저 돌아야 `updateUserTest`가 통과하는 구조 |
| **R — Repeatable** | 반복 가능성 | 자정이든 새벽이든, 로컬이든 CI 서버든 늘 같은 결과 | 로직 내부의 `LocalDateTime.now()`, `Math.random()`, 실제 외부 API 호출, 특정 로컬 경로(`C:\test\...`) 하드코딩 |
| **S — Self-Validating** | 자동 판정 | 성공/실패가 단언문으로 자동 판정되어야 함 | `assertThat` 없이 `System.out.println(result)`를 찍어 두고 개발자가 콘솔을 눈으로 읽어 확인 |
| **T — Timely** | 적시 작성 | 설계가 굳기 전인 구현 직전(TDD) 또는 직후에 작성 | 배포 직전에 몰아서 작성 (이미 강결합으로 굳어진 설계를 고치기 어려워짐) |

> **T(Timely)와 TDD(테스트 주도 개발)**
> 기능을 다 짜고 난 뒤에는 이미 결합도가 높은 구조로 코드가 굳어져 버려 설계를 되돌리기가 아까워진다. <strong>TDD(Test-Driven Development)</strong>는 이를 아예 뒤집어 <strong>`1) 실패하는 테스트 먼저 작성 → 2) 테스트를 통과할 최소한의 코드 작성 → 3) 구조 개선(리팩토링) → 4) 재검증`</strong>의 짧은 주기를 반복함으로써 코드가 비대해지기 전에 설계 결함을 즉시 드러낸다.

---

## 3. 본론: 왜 '테스트하기 쉬운 코드'가 곧 '좋은 설계의 코드'인가?

결제 기능을 만든다고 가정해 보자. 만약 할인과 결제 승인 로직을 검증하려고 할 때마다 **실제 인터넷 연결과 외부 PG사 서버가 살아 있어야 하고, 테스트를 돌릴 때마다 실제 결제 요청이 날아간다**면 어떨까?

그런 코드는 테스트하기가 극도로 고통스럽다. 그리고 그 원인을 따라가 보면 예외 없이 **클래스 내부에서 외부 결제 클라이언트를 직접 생성하거나 제어 불가능한 요소에 강하게 결합되어 있기 때문**이다.

핵심 연결고리는 <strong>"테스트 코드가 내 클래스의 첫 번째 클라이언트(사용자)"</strong>라는 점이다. 어떤 클래스를 테스트에서 단독으로 생성하고 실행하기 어렵다는 것은, 곧 다른 모듈에서도 그 클래스를 재사용하거나 부품을 갈아 끼우기 어렵다는 뜻이며 대부분 **SOLID 설계 원칙 위반**과 정확히 겹친다. (SOLID 원칙 상세는 [객체지향 5대 원칙(SOLID) Java 예제로 정리](/cs/oop-solid-principles-with-java-examples/) 참고)

![왜 테스트하기 쉬운 코드가 곧 좋은 설계의 코드인가](/images/test-testability-good-design-ko.jpg)

| 테스트할 때 겪는 고통 | 실제 코드에서 벌어지는 일 | 위배된 설계 원칙 / 원인 | 설계 개선 방향 |
| --- | --- | --- | --- |
| **가짜 결제 모듈로 갈아 끼울 수 없다** | 내부에서 `new TossPaymentClient()` 직접 생성 | **DIP 위반** (구체 클래스 강결합) | `PaymentGateway` 인터페이스로 추상화 후 **생성자 주입** |
| **자정·만료 시점 경계 테스트가 안 된다** | 로직 한가운데 `LocalDateTime.now()` 직접 호출 | **숨은 비결정적 의존성** | `Clock` 또는 기준 시각(`now`)을 외부에서 주입 |
| **테스트 케이스가 수십 개로 폭발한다** | 한 메서드에 검증 + 할인 + DB + 알림 + 결제 혼재 | **SRP 위반** (비대한 단일 책임) | 순수 비즈니스 계산(도메인)과 외부 연동 조율(서비스) 분리 |
| **테스트끼리 서로 결과를 오염시킨다** | `static` 전역 상태나 공유 캐시를 직접 수정 | **전역 가변 상태 남발** | 불변 객체와 격리된 인스턴스 상태 중심으로 설계 |
| **스프링 없이는 객체 `new`조차 안 된다** | `@Autowired` 필드 주입 사용 | 캡슐화 및 테스트 용이성 저하 | **`final` 필드 + 생성자 주입**으로 순수 Java 생성 보장 ([생성자 주입 권장 이유](/backend/spring-bean-lifecycle-and-constructor-injection/) 참고) |

### 코드로 보는 차이: 강결합 설계 vs 테스트하기 쉬운 설계

```java
// 개선 전: 외부 PG 클라이언트와 현재 시각이 내부에 박혀 있어 격리 테스트가 불가능한 코드
public class OrderPaymentService {

    @Autowired
    private OrderRepository orderRepository; // 스프링 없이는 주입 불가

    public void pay(Order order) {
        // 시간 제어 불가 (자정 직전 이벤트 종료 경계 테스트 불가능)
        if (LocalDateTime.now().isAfter(order.getExpiredAt())) {
            throw new IllegalStateException("결제 유효 시간이 만료되었습니다.");
        }

        // 구체 클래스 직접 생성 (실제 외부 서버 호출 강제)
        TossPaymentClient pgClient = new TossPaymentClient();
        pgClient.approve(order.getId(), order.getAmount());

        order.markPaid();
        orderRepository.save(order);
    }
}
```

제어할 수 없는 외부 요소(PG 네트워크, DB, 현재 시각)를 인터페이스와 생성자 밖으로 밀어내면 코드가 다음과 같이 바뀐다.

```java
// 개선 후: 외부 의존성을 생성자로 주입받아 순수 Java만으로 수 ms 내에 검증 가능한 설계
public class OrderPaymentService {

    private final OrderRepository orderRepository;
    private final PaymentGateway paymentGateway;
    private final Clock clock;

    public OrderPaymentService(
            OrderRepository orderRepository,
            PaymentGateway paymentGateway,
            Clock clock
    ) {
        this.orderRepository = orderRepository;
        this.paymentGateway = paymentGateway;
        this.clock = clock;
    }

    public void pay(Order order) {
        LocalDateTime now = LocalDateTime.now(clock);
        order.validatePayableAt(now); // 만료 검증 책임을 도메인 객체로 분리

        paymentGateway.approve(order.getId(), order.getAmount());

        order.markPaid();
        orderRepository.save(order);
    }
}
```

이제 테스트에서는 스프링을 전혀 띄우지 않고도 `Clock.fixed(...)`로 원하는 시각을 정확히 고정하고, `PaymentGateway` 자리에 가짜 대역 객체를 넘겨 `new OrderPaymentService(...)` 한 줄로 모든 경계 조건을 즉시 검증할 수 있다. **테스트하기 쉽게 다듬었을 뿐인데 자연스럽게 SRP와 DIP를 지키는 유연한 아키텍처가 완성된 것이다.**

---

## 4. 테스트 대역(Test Double)의 4가지 구분

외부 의존성을 대신해 주입하는 가짜 객체들을 통틀어 영화의 스턴트 대역에 빗대어 <strong>테스트 대역(Test Double)</strong>이라고 부른다. 흔히 전부 'Mock'이라고 뭉뚱그려 부르지만, 역할에 따라 네 가지로 명확히 구분된다.

| 종류 | 역할 | 활용 예시 |
| --- | --- | --- |
| **Dummy (더미)** | 파라미터 자리만 채울 뿐 실제로는 호출되지 않는 객체 | 생성자 인자 수는 맞춰야 하지만 해당 테스트에서는 쓰이지 않는 로거 객체 |
| **Stub (스텁)** | 호출되면 미리 준비해 둔 <strong>정해진 응답값(상태)</strong>만 그대로 돌려주는 객체 | `exchangeRateStub.getUsdRate()` 호출 시 항상 `1400`을 반환하도록 고정 |
| **Fake (페이크)** | 운영용으로는 못 쓰지만, `HashMap` 등으로 **실제 동작 로직을 단순하게 구현**한 객체 | 실제 RDB 대신 인메모리 `Map`에 저장·조회하는 `FakeOrderRepository` |
| **Mock (목)** | 특정 메서드가 <strong>몇 번, 어떤 인자로 호출되었는지(행위)</strong>를 기록하고 검증하는 객체 | 결제 완료 후 `notificationMock.send(...)`가 정확히 1회 호출되었는지 `verify()` |

---

## 5. 단위 테스트의 한계와 코드 커버리지의 착각

단위 테스트가 아무리 훌륭해도 만능은 아니다. 두 가지 현실적인 한계를 함께 인식해야 균형 잡힌 테스트 전략을 세울 수 있다.

### 1) 단위 테스트만으로는 '경계면의 버그'를 잡지 못한다

예를 들어 단위 테스트에서 가짜 리포지토리를 두고 `orderRepository.save(order)`가 호출되었음을 검증했다고 해 보자. 단위 테스트는 통과하겠지만, 실제 운영 DB에 붙었을 때 터질 수 있는 다음 문제들은 전혀 알 수 없다.

- 직접 작성한 SQL이나 QueryDSL·JPQL 문법 및 매핑 오류
- DB 제약조건 위반, 인덱스 미사용, 락 경합
- Spring `@Transactional` 프록시 동작 오류나 외부 API의 실제 JSON 응답 스펙 불일치

따라서 계층별로 역할을 명확히 나누어 조합해야 한다.
- **단위 테스트**: 할인 계산, 상태 전이, 유효성 검증 등 복잡하고 분기가 많은 **핵심 비즈니스 규칙**을 빠르고 촘촘하게 검증
- **통합 테스트**: JPA 매핑, 실제 DB 쿼리(`@DataJpaTest`, Testcontainers), Spring 트랜잭션 배선, 외부 API 직렬화 스펙(WireMock 등) 검증
- **E2E 테스트**: 회원가입·로그인부터 주문·결제 완료까지 절대 깨지면 안 되는 핵심 사용자 시나리오만 선별해 검증

### 2) 코드 커버리지(Code Coverage) 80%면 안심해도 될까?

**코드 커버리지**는 테스트를 실행했을 때 전체 프로덕션 코드 중 몇 퍼센트의 줄·분기가 실행되었는지를 나타내는 지표일 뿐, **"그 코드가 올바르게 검증되었다"는 보증서가 아니다.**

- 단언문(`assertThat`)이 부실하거나 아예 없어도 코드 줄만 지나가면 커버리지 숫자는 올라간다.
- 정상 케이스만 돌려 80%를 채웠더라도, 정작 장애가 터지는 경계값(`금액 == 0`, 쿠폰 만료 정각 `23:59:59`, 중복 요청 등)을 빠뜨리면 버그는 그대로 운영으로 새어 나간다.

따라서 단순 `getter/setter`나 설정 클래스로 커버리지 숫자를 채우는 데 집착하기보다, **변경이 잦고 틀렸을 때 비즈니스 피해가 큰 핵심 도메인 규칙과 경계값 분기**에 테스트 역량을 집중하는 편이 훨씬 효과적이다.
