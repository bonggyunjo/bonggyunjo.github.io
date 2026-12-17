---
title: "Java 예외(Exception)의 밑바닥 비용(fillInStackTrace)과 예외 처리 3대 원칙"
date: 2026-12-17T20:30:00+09:00
draft: false
summary: "Java Throwable 계층 구조부터 new Exception()과 throw가 일반 if 분기보다 수백 배 무거운 두 가지 JVM 내부 원인(fillInStackTrace 네이티브 스택 순회, Exception Table 기반 Stack Unwinding), 그리고 예외 삼키기 방지·제어 흐름 분리·단일 경계 중앙 처리라는 3대 예외 처리 원칙까지 정리합니다."
categories: ["Backend"]
tags: ["Java", "JVM", "Exception", "fillInStackTrace", "Stack Unwinding", "Spring", "Clean Code", "Backend"]
---

예외(Exception) 처리를 다룰 때 끝까지 흔들리지 않아야 할 세 가지 핵심 원칙이 있다.

1. **예외는 발생 원인을 보존하고, 조용히 삼키지 않는다.**
2. **예외는 정상적인 조건 분기를 대신하는 도구가 아니다.**
3. **실제로 복구하거나 의미 있게 변환할 수 있는 경계에서 예외를 처리하고 로그를 한 번만 남긴다.**

왜 이런 원칙이 나왔는지 납득하려면, 먼저 JVM 밑바닥에서 예외 객체 하나가 만들어지고 던져질 때 어떤 비용이 발생하는지부터 살펴보아야 한다.

---

## 1. 예외란 무엇이며, Java 예외 계층은 어떻게 나뉠까?

<strong>예외(Exception)</strong>란 프로그램 실행 도중 정상적인 흐름을 이어갈 수 없는 문제가 발생했을 때, **현재 실행 흐름을 즉시 중단하고 별도의 예외 처리 경로로 이동시키는 메커니즘**이다.

Java의 모든 에러와 예외는 최상위 클래스인 <strong>`Throwable`</strong>을 상속하며 크게 세 갈래로 나뉜다.

![Java 예외 계층 구조 (Throwable Hierarchy)](/images/java-exception-hierarchy-ko.jpg)

- **`Error`**: `OutOfMemoryError`, `StackOverflowError`처럼 JVM이나 시스템 레벨의 심각한 비정상 상태다. 애플리케이션 코드에서 `catch`해 복구할 수 있는 대상이 아니다.
- **`Checked Exception` (검사 예외)**: `RuntimeException`을 제외한 `Exception`의 하위 클래스(`IOException`, `SQLException` 등)로, 컴파일러가 `try-catch`나 `throws` 선언을 강제한다.
- **`Unchecked Exception` (비검사 예외)**: `RuntimeException`과 그 하위 클래스(`NullPointerException`, `IllegalArgumentException` 등)로, 컴파일 강제는 없지만 런타임에 발생하며 Spring `@Transactional`의 기본 롤백 대상이 된다.

---

## 2. 왜 `new Exception()`은 일반 `if` 문보다 수백 배 무거울까?

흔히 "`try-catch` 블록을 감싸면 코드가 느려진다"고 오해하곤 한다. 하지만 현대 JVM에서는 **예외가 터지지 않는 평상시에 `try` 블록에 진입하는 비용은 거의 `0`에 가깝다.**

진짜 무거운 비용은 `try`를 감쌀 때가 아니라, **예외 객체를 생성(`new`)하고 던지는(`throw`) 순간** 두 단계에 걸쳐 발생한다.

![왜 예외 생성과 전파는 일반 if 분기보다 수백 배 무거울까](/images/java-exception-cost-internals-ko.jpg)

아래 두 코드를 비교해 보자.

```java
// 1. 일반 조건 분기 (단순 비교 후 즉시 반환)
if (userId == null) {
    return;
}

// 2. 예외 생성 및 발생
if (userId == null) {
    throw new RuntimeException("사용자 ID가 없습니다.");
}
```

두 코드 모두 `userId == null`을 검사하지만, 두 번째 코드는 JVM 내부에서 훨씬 무거운 작업을 연쇄적으로 일으킨다.

### 비용 1: 객체 생성 시점의 `fillInStackTrace()` 네이티브 스택 순회

`new RuntimeException("잘못된 요청입니다.")`가 실행되면 내부적으로 부모 생성자인 `Throwable()`까지 올라가 <strong>`fillInStackTrace()`</strong>라는 네이티브(`native`) 메서드를 호출한다.

먼저 <strong>스택 트레이스(Stack Trace)</strong>가 어떻게 만들어지는지 아래 호출 구조를 보자.

```java
public class OrderService {

    public void order() {
        payment();
    }

    public void payment() {
        validate();
    }

    public void validate() {
        throw new RuntimeException("결제 검증 실패");
    }
}
```

`main() → order() → payment() → validate()` 순서로 콜 스택이 쌓인 상태에서 예외가 생성되면, 우리가 로그에서 늘 보던 다음과 같은 기록이 남는다.

```text
java.lang.RuntimeException: 결제 검증 실패
    at OrderService.validate(OrderService.java:12)
    at OrderService.payment(OrderService.java:8)
    at OrderService.order(OrderService.java:4)
    at Main.main(Main.java:5)
```

이 호출 경로 스냅샷을 예외 객체 안에 채워 넣는 작업이 바로 <strong>`fillInStackTrace()`</strong>다. JVM은 현재 스레드의 콜 스택 꼭대기부터 바닥까지 모든 스택 프레임을 하나씩 순회하며 클래스명, 메서드명, 소스 파일 줄 번호 메타데이터를 수집한다. 콜 스택이 깊은 Spring 웹 애플리케이션(필터, 인터셉터, AOP 프록시 등 수십 단계)일수록 이 스냅샷 캡처 비용이 급격히 커진다.

### 비용 2: 예외 전파 시점의 `Exception Table` 탐색과 스택 풀기(Stack Unwinding)

그렇다면 평상시 `try` 블록은 왜 빠르고, `throw`가 터질 때만 느려질까?

컴파일러는 메서드를 바이트코드로 컴파일할 때 *"몇 번 줄부터 몇 번 줄 사이에서 어떤 타입의 예외가 나면 몇 번 줄(`catch`)로 점프하라"*는 표(**`Exception Table`**)를 메서드 메타데이터 영역에 따로 적어 둔다.

- **정상 실행 시**: JVM은 이 `Exception Table`을 아예 쳐다보지도 않고 일반 코드와 똑같이 위에서 아래로 쭉 실행한다. 평상시 `try` 진입 비용이 거의 없는 이유가 바로 이것이다.
- **예외(`throw`) 발생 시**:
  1. 현재 메서드의 `Exception Table`을 뒤져 해당 예외를 잡을 `catch` 블록이 있는지 확인한다.
  2. 일치하는 `catch`가 없으면 현재 메서드의 스택 프레임을 강제로 제거(Pop)하고 자신을 호출한 상위 메서드로 거슬러 올라간다. 이를 <strong>스택 풀기(Stack Unwinding)</strong>라고 한다.
  3. 처리할 `catch`를 찾거나 스레드 최하단에 도달할 때까지 이 과정을 반복하며, 정상적인 실행 경로가 깨지면서 CPU의 명령어 파이프라인과 분기 예측 효율도 함께 무너진다.

결론적으로 **`try-catch` 문법 자체가 무거운 것이 아니라, 예외 객체를 찍어내고(`fillInStackTrace`) 콜 스택을 거슬러 올라가는(`Stack Unwinding`) 과정이 무거운 것**이다.

---

## 3. 예외 처리 3대 원칙

이 내부 동작 원리와 유지보수 관점을 합치면 백엔드 애플리케이션에서 지켜야 할 예외 처리 3대 원칙이 명확해진다.

### 원칙 1: 예외를 삼키지 말고(No Swallowing), 원인(`cause`)을 보존하라

빈 `catch` 블록으로 예외를 무시하거나, 에러 로그 한 줄만 대충 찍고 정상인 것처럼 `null`이나 `false`를 반환하는 코드를 <strong>예외 삼키기(Exception Swallowing)</strong>라고 부른다. 운영 환경에서 가장 원인을 추적하기 힘든 장애 패턴이다.

```java
// 나쁜 예 1: 예외를 삼켜 버려 @Transactional 롤백이 무력화됨
@Transactional
public void completeOrder(Order order) {
    orderRepository.save(order);
    try {
        inventoryService.decrease(order.getItems());
    } catch (Exception e) {
        log.warn("재고 차감 실패"); // 예외를 삼키고 다시 던지지 않음
    }
}

// 나쁜 예 2: 새 예외로 감싸면서 원본 예외(e)를 누락해 근본 원인 Stack Trace 소실
catch (SQLException e) {
    throw new OrderProcessException("주문 처리 중 오류 발생");
}
```

- **뒤늦은 엉뚱한 장애**: 실제 문제가 터진 지점은 묻히고, 한참 뒤 `null`을 전달받은 전혀 엉뚱한 코드에서 `NullPointerException`이 터져 디버깅 시간을 빼앗는다.
- **트랜잭션 정합성 붕괴**: Spring의 `@Transactional`은 메서드 밖으로 예외가 빠져나와야 AOP 프록시가 이를 감지해 롤백한다. 서비스 내부에서 `catch`로 예외를 삼켜 버리면 프록시는 정상 종료로 판단해 **재고는 차감되지 않았는데 주문만 저장되는 불완전한 데이터를 DB에 그대로 커밋**해 버린다. (프록시 동작 구조는 [Spring AOP와 프록시 동작 원리](/backend/spring-aop-and-proxy-mechanism/) 참고)
- **원인(`cause`) 보존**: 하위 계층 예외를 도메인 예외로 감싸 다시 던질 때는 반드시 `throw new OrderProcessException("주문 처리 실패", e);`처럼 **원본 예외 `e`를 생성자의 `cause` 인자로 함께 넘겨야** 최초 발생 지점의 `Caused by:` 스택 트레이스가 보존된다.

### 원칙 2: 예외는 '예외적인 상황'에만 쓰고, 정상 제어 흐름에 쓰지 마라

앞에서 살펴보았듯 `new Exception()`과 `throw`는 일반 `if` 분기보다 수백 배 무겁다. 충분히 조건문으로 검사할 수 있는 일상적인 분기를 `try-catch`로 처리하면 성능과 가독성이 동시에 망가진다.

- **사전 입력값·상태 검증**: 예외를 던졌다가 바로 옆에서 잡아 분기하지 말고, 함수 입구의 `if` 조건문(**보호 구문, Guard Clause**)으로 먼저 걸러낸다. ([읽기 좋은 코드의 기술: 보호 구문과 행위 있는 Enum](/backend/readable-code-guard-clause-and-enum/) 참고)
- **예상 가능한 빈 결과**: 조회 결과가 없을 가능성이 자연스러운 비즈니스 흐름이라면 예외 대신 `Optional<T>`이나 빈 컬렉션, 명시적인 상태 응답 객체를 활용한다.

### 원칙 3: 복구·변환 가능한 경계에서만 잡고, 로그는 딱 한 번만 남겨라

흔히 <strong>"일찍 던지고, 늦게 잡아라(Throw Early, Catch Late)"</strong>라고 요약되는 원칙이다.

- `Repository`나 `Service` 계층은 예외가 발생했을 때 클라이언트에게 HTTP 상태 코드(`400`, `404`, `409`, `500`)와 에러 응답 JSON을 어떻게 내려줄지 결정하는 곳이 아니다. 스스로 복구(재시도, 대체값 반환 등)할 수 없는 예외라면 어설프게 잡지 말고 상위 경계로 그대로 전파하는 편이 깔끔하다.
- Spring 웹 애플리케이션에서는 최상단 진입 경계인 <strong>`@RestControllerAdvice` + `@ExceptionHandler`</strong>에서 예외를 한 번에 모아 규격화된 HTTP 에러 응답으로 변환하고, **에러 로그 역시 이 경계에서 딱 한 번만** 기록한다.

#### 왜 로그를 계층마다 찍지 않고 한 번만 남겨야 할까?

`Repository`, `Service`, `Controller`마다 `catch`해서 `log.error()`를 찍고 다시 `throw`하면, 단 한 건의 요청 실패에도 **똑같은 수십 줄짜리 스택 트레이스가 로그 파일에 3~4번씩 중복 기록**된다. 로그 양만 폭증할 뿐 장애 원인을 파악하는 데는 아무 도움이 되지 않으며, 오히려 로그 수집 비용을 늘리고 다른 중요한 알람을 묻히게 만든다.

따라서 단순 전파 구간에서는 로그를 남기지 않고 최종 처리 경계에서만 남기되, 중간 계층에서 **재시도(Retry), 보상 처리, Fallback 전환**처럼 실제로 흐름을 바꾸는 의미 있는 복구를 수행한 경우에만 그 맥락과 결과를 기록한다.

### 올바른 도메인 예외 변환과 단일 경계 처리 예시

```java
// 1. Service 계층: 복구할 수 없는 예외는 원인(e)을 보존해 도메인 예외로 번역만 하고 위로 전파 (중복 에러 로그 생략)
@Service
@RequiredArgsConstructor
public class PaymentService {

    private final PgClient pgClient;

    public void pay(Order order) {
        if (order.getAmount() <= 0) {
            throw new InvalidOrderAmountException(order.getId(), order.getAmount());
        }

        try {
            pgClient.approve(order.getId(), order.getAmount());
        } catch (PgTimeoutException e) {
            // 원본 예외 e를 cause로 반드시 함께 전달
            throw new PaymentGatewayException("PG 승인 요청 타임아웃 (orderId=" + order.getId() + ")", e);
        }
    }
}
```

```java
// 2. 최상단 경계(@RestControllerAdvice): 규격화된 응답 변환 + 단일 지점 로깅
@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(InvalidOrderAmountException.class)
    public ResponseEntity<ErrorResponse> handleInvalidAmount(InvalidOrderAmountException e) {
        // 클라이언트 입력 오류(4xx)는 warn 레벨로 스택 트레이스 없이 핵심 맥락만 기록
        log.warn("잘못된 결제 금액 요청: {}", e.getMessage());
        return ResponseEntity.badRequest()
                .body(new ErrorResponse("INVALID_AMOUNT", e.getMessage()));
    }

    @ExceptionHandler(PaymentGatewayException.class)
    public ResponseEntity<ErrorResponse> handlePgError(PaymentGatewayException e) {
        // 서버·외부 연동 장애(5xx)는 최종 경계에서 딱 한 번 error 레벨과 전체 Stack Trace(cause 포함) 기록
        log.error("결제 게이트웨이 연동 장애 발생", e);
        return ResponseEntity.status(HttpStatus.BAD_GATEWAY)
                .body(new ErrorResponse("PG_ERROR", "일시적인 결제 지연이 발생했습니다."));
    }
}
```

---

## 4. 핵심 요약

| 구분 | 피해야 할 패턴 | 권장하는 원칙 |
| --- | --- | --- |
| **예외 비용과 분기** | 정상적인 비즈니스 조건 분기를 `throw` + `catch`로 처리 | 사전 조건은 `if`(보호 구문)·`Optional`로 처리하고, 예외는 진짜 비정상 상황에만 사용 |
| **예외 포착과 원인** | 빈 `catch`로 예외 삼키기, 재포장 시 원본 `cause` 누락 | 복구 불가 예외는 삼키지 않고 전파하며, 감싸서 던질 때 원본 예외 `e`를 반드시 전달 |
| **처리 위치와 로깅** | `Repository`·`Service`·`Controller`마다 중복 `log.error()` 출력 | `Throw Early, Catch Late` — `@RestControllerAdvice` 등 최종 경계에서 응답 변환과 로깅을 한 번만 수행 |
