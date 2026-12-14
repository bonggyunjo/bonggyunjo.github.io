---
title: "ApplicationEventPublisher와 @TransactionalEventListener(AFTER_COMMIT)를 통한 트랜잭션 분리"
date: 2026-12-14T20:05:00+09:00
draft: false
summary: "하나의 @Transactional에 외부 API 호출과 부가 로직을 묶었을 때 발생하는 결합도·커넥션 점유·정합성 문제를 짚어보고, ApplicationEventPublisher, @TransactionalEventListener(AFTER_COMMIT), @Async·REQUIRES_NEW, 그리고 Transactional Outbox 패턴으로 이어지는 단계별 해결 구조를 정리합니다."
categories: ["Backend"]
tags: ["Spring", "Transaction", "ApplicationEventPublisher", "TransactionalEventListener", "Async", "Outbox Pattern", "Backend"]
---

Spring 환경에서 주문·결제 같은 핵심 비즈니스 로직과 알림 발송·포인트 적립·통계 기록 같은 부가 로직을 깔끔하게 분리하려면, 다음 세 가지 도구의 역할을 먼저 명확히 구분해 두어야 한다.

1. **`ApplicationEventPublisher`**: 객체(서비스) 간 직접 의존성을 끊어 코드 결합도를 낮추는 역할
2. **`@TransactionalEventListener(AFTER_COMMIT)`**: 핵심 DB 트랜잭션이 성공적으로 커밋된 이후에만 리스너가 실행되도록 보장하는 역할 (**트랜잭션 분리**)
3. **`@Async`**: 리스너를 별도 스레드에서 실행해 호출자(클라이언트)의 응답 대기 시간을 줄이는 역할 (**스레드 분리**)

이 세 가지는 흔히 함께 쓰이지만 해결하는 문제가 각각 다르다. 왜 하나의 트랜잭션에 모든 로직을 넣으면 위험한지부터 시작해, 단계별로 어떤 문제를 해결하고 마지막에 어떤 한계(`Transactional Outbox` 패턴)까지 고려해야 하는지 순서대로 정리한다.

---

## 1. 문제의 출발점: 하나의 트랜잭션에 모두 넣으면 생기는 일

쇼핑몰에서 고객이 주문을 완료했을 때 다음 작업들이 이어서 실행되어야 한다고 가정해 보자.

- 주문 정보를 DB에 저장
- 고객에게 카카오 알림톡 발송 (외부 API 호출)
- 구매 포인트 적립
- 주문 통계 기록

이를 가장 단순하게 한 메서드와 하나의 `@Transactional` 안에 작성하면 다음과 같은 형태가 된다.

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;
    private final NotificationClient notificationClient;
    private final PointService pointService;
    private final StatisticsService statisticsService;

    @Transactional
    public void createOrder(OrderRequest request) {
        Order order = orderRepository.save(request.toEntity());

        notificationClient.sendKakao(order);
        pointService.addPoint(order);
        statisticsService.record(order);
    }
}
```

언뜻 직관적으로 보이지만, 이 구조에는 세 가지 심각한 문제가 숨어 있다.

1. **코드 결합도가 급격히 높아진다**
   `OrderService`가 알림·포인트·통계 컴포넌트를 모두 직접 의존한다. 관리자 슬랙 알림이나 쿠폰 발급 같은 부가 요구사항이 추가될 때마다 핵심 도메인인 `OrderService` 코드가 계속 비대해지고 수정에 취약해진다.
2. **DB 커넥션을 불필요하게 오래 점유한다**
   주문 DB 저장은 `0.01초` 만에 끝났더라도 외부 알림톡 API 응답에 `3초`가 걸리면, 아직 `@Transactional` 메서드가 끝나지 않았으므로 **DB 커넥션(HikariCP)을 `3초` 내내 물고 있게 된다.** 주문 트래픽이 몰리는 순간 커넥션 풀이 순식간에 고갈되어 서버 전체가 멈출 수 있다.
3. **데이터 정합성이 깨진다**
   외부 알림톡 서버의 일시 장애로 예외가 발생하면 **정상적으로 저장된 주문까지 통째로 롤백**된다. 반대로 알림톡 발송은 성공했는데 그 뒤의 `pointService`나 `statisticsService`에서 예외가 터져 트랜잭션이 롤백되면, **주문은 취소되었는데 고객에게는 "주문이 완료되었습니다"라는 알림톡이 발송되는 사고**가 벌어진다.

---

## 2. 1단계: `ApplicationEventPublisher`로 코드 결합 끊기

Spring은 단일 애플리케이션(JVM) 내부에서 발행-구독(Pub/Sub) 구조를 손쉽게 구현할 수 있도록 `ApplicationEventPublisher`를 기본 제공한다.

- **이벤트(Event)**: *"주문이 생성되었다(`OrderCreatedEvent`)"*처럼 과거에 어떤 일이 발생했다는 사실을 담는 객체다.
- **`ApplicationEventPublisher`**: 이벤트를 발행해 관심 있는 리스너들에게 전파하는 역할이다.

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;
    private final ApplicationEventPublisher eventPublisher;

    @Transactional
    public void createOrder(OrderRequest req) {
        Order order = orderRepository.save(req.toEntity());
        eventPublisher.publishEvent(new OrderCreatedEvent(order.getId()));
    }
}
```

```java
@Component
@RequiredArgsConstructor
public class NotificationEventListener {

    private final NotificationClient notificationClient;

    @EventListener
    public void handle(OrderCreatedEvent event) {
        notificationClient.sendKakao(event.orderId());
    }
}
```

이제 `OrderService`는 알림톡의 존재 자체를 몰라도 되므로 **코드 결합도 문제**는 깔끔하게 해결되었다.

### 기본 `@EventListener`의 한계: 여전히 동기·동일 트랜잭션이다

많은 개발자가 `publishEvent()`를 쓰면 자동으로 비동기나 별도 트랜잭션으로 돈다고 오해하곤 한다. 하지만 **기본 `@EventListener`는 `publishEvent()`를 호출한 즉시 같은 스레드, 같은 트랜잭션 안에서 동기적으로 실행된다.**

따라서 알림톡을 발송한 직후 `OrderService`의 남은 로직에서 예외가 터져 롤백되면, <strong>"존재하지 않는 주문의 완료 알림"</strong>이 나가는 정합성 문제와 외부 API 대기 시간 동안 DB 커넥션을 점유하는 문제는 여전히 그대로 남아 있다.

---

## 3. 2단계: `@TransactionalEventListener(AFTER_COMMIT)`로 실행 시점 분리

이 정합성 문제를 해결해 주는 도구가 <strong>`@TransactionalEventListener`</strong>다.

이 어노테이션은 Spring의 `TransactionSynchronizationManager`에 콜백을 등록해 두었다가, **이벤트를 발행한 쪽(`OrderService`)의 트랜잭션이 특정 상태에 도달했을 때만 리스너를 실행**한다.

| `TransactionPhase` 옵션 | 실행 시점 | 주요 용도 |
| --- | --- | --- |
| **`AFTER_COMMIT` (기본값)** | 트랜잭션이 **성공적으로 커밋된 직후** | 알림 발송, 외부 API 연동, 후속 부가 작업 전반 |
| `BEFORE_COMMIT` | 트랜잭션이 커밋되기 직전 | 커밋 직전 추가 검증이나 동일 트랜잭션 내 데이터 보정 |
| `AFTER_ROLLBACK` | 트랜잭션이 **롤백된 직후** | 실패 이력 기록, 장애 알림, 보상 처리 |
| `AFTER_COMPLETION` | 커밋·롤백 여부와 무관하게 **트랜잭션 종료 직후** | 리소스 해제 및 정리 (`finally` 블록과 유사) |

`AFTER_COMMIT`을 적용하면 동작 흐름이 다음과 같이 바뀐다.

1. `OrderService`가 `publishEvent()`를 호출해도 리스너를 즉시 실행하지 않고 보류한다.
2. `OrderService`의 주문 트랜잭션이 **DB에 안전하게 커밋(Commit)된 직후** 비로소 리스너가 실행된다.
3. 만약 주문 도중 예외가 발생해 **롤백(Rollback)되면 리스너는 아예 실행되지 않는다.**

덕분에 취소된 주문에 알림톡이 발송되거나, 알림톡 장애 때문에 주문 트랜잭션이 롤백되는 문제를 막을 수 있다.

---

## 4. `AFTER_COMMIT` 사용 시 반드시 챙겨야 할 3가지 주의점

`@TransactionalEventListener(AFTER_COMMIT)`만 붙였다고 모든 문제가 끝나는 것은 아니다. 운영 환경에서 가장 자주 마주치는 세 가지 함정을 함께 해결해야 패턴이 완성된다.

![Spring 이벤트 리스너 방식별 트랜잭션 및 스레드 흐름 비교](/images/spring-event-tx-lifecycle-ko.jpg)

### 1) 트랜잭션 분리 ≠ 스레드 분리 (`@Async`로 응답 지연 해소)

`@TransactionalEventListener(AFTER_COMMIT)`는 실행 시점을 커밋 이후로 미룰 뿐, **기본적으로 원래 요청을 처리하던 같은 스레드에서 동기적으로 실행된다.** 즉, 주문 DB 커밋이 끝났더라도 알림톡 API가 `3초` 걸리면 사용자는 여전히 응답을 받기까지 `3초`를 기다려야 한다.

따라서 외부 API 호출처럼 느린 부가 작업에는 <strong>`@Async`</strong>를 함께 붙여 스레드까지 분리해야 한다.

```java
@Component
@RequiredArgsConstructor
public class NotificationEventListener {

    private final NotificationClient notificationClient;

    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handle(OrderCreatedEvent event) {
        notificationClient.sendKakao(event.orderId());
    }
}
```

이렇게 구성하면 메인 스레드는 주문 커밋 직후 사용자에게 즉시 응답을 반환하고, 알림톡 발송은 별도 비동기 스레드 풀에서 처리된다.

### 2) 리스너 내부에서 추가 DB 저장이 필요할 때 (`REQUIRES_NEW`)

만약 `@Async` 없이 동기 `AFTER_COMMIT` 리스너 안에서 포인트 적립이나 알림 발송 이력을 DB에 `INSERT`/`UPDATE`해야 한다면 특히 주의해야 한다.

`AFTER_COMMIT` 시점은 이미 발행자의 트랜잭션 커밋이 끝난 직후이지만, 같은 스레드의 트랜잭션 동기화 컨텍스트가 완전히 정리되기 전이라 일반 `@Transactional`(`Propagation.REQUIRED`)만 붙이면 기존(이미 커밋된) 트랜잭션에 참여하려다 **쓰기 쿼리가 실제 DB에 반영되지 않는 문제**가 발생한다.

이때는 반드시 <strong>`@Transactional(propagation = Propagation.REQUIRES_NEW)`</strong>를 명시해 완전히 새로운 물리 트랜잭션을 열어야 한다(또는 `@Async`로 스레드를 분리한 뒤 새 스레드에서 `@Transactional`을 시작한다). (`REQUIRED`와 `REQUIRES_NEW`의 동작 차이는 [Spring 트랜잭션 전파 속성(Propagation): REQUIRED vs REQUIRES_NEW](/backend/spring-transaction-propagation-required-vs-requires-new/) 참고)

### 3) 인메모리 이벤트 유실 한계와 `Transactional Outbox 패턴`

`ApplicationEventPublisher`는 어디까지나 **애플리케이션 메모리 내부**에서 동작하는 이벤트 메커니즘이다. Kafka나 RabbitMQ처럼 메시지를 디스크에 영속화해 두는 브로커가 아니다.

따라서 주문 DB 커밋은 성공했는데, `@Async` 리스너가 실행되려는 찰나에 **서버가 재배포·다운되거나 외부 시스템 장애가 길어지면 메모리 속 이벤트는 영구적으로 증발**한다. 업무 중요도에 따라 다음과 같이 전략을 나누어야 한다.

- **단순 알림·통계 로그**: 간헐적 유실이 치명적이지 않다면 실패 로그 기록과 재시도(`@Retryable`) 적용만으로 충분하다.
- **결제 후 포인트 적립·재고 차감 등 유실 불가 핵심 데이터**: Spring 인메모리 이벤트만으로는 정합성을 보장할 수 없다. 이때는 주문 데이터를 저장하는 <strong>같은 DB 트랜잭션 안에 `outbox` 이벤트 테이블에도 레코드를 함께 기록하는 `Transactional Outbox 패턴`</strong>을 적용하고, 이를 메시지 브로커(`Kafka` 등)로 발행해 최소 1회 이상 전달(At-least-once)과 멱등 소비를 보장하는 구조로 확장해야 한다.

---

## 5. 단계별 비교 및 핵심 요약

| 구성 방식 | 코드 결합 분리 | 롤백 시 정합성 | DB 커넥션·응답 속도 | 서버 다운 시 유실 방지 |
| --- | --- | --- | --- | --- |
| 단일 `@Transactional` 직접 호출 | X (강결합) | X (상호 오염) | 느림 (커넥션 장기 점유) | - |
| `@EventListener` 단독 | **O** | X (롤백 전 실행됨) | 느림 (동기 실행) | X |
| `AFTER_COMMIT` 단독 | **O** | **O (커밋 후 실행)** | 응답은 여전히 느림 (동일 스레드) | X |
| **`@Async` + `AFTER_COMMIT`** | **O** | **O** | **빠름 (스레드 분리)** | X (인메모리 한계) |
| **`Transactional Outbox` + 브로커** | **O** | **O** | **빠름** | **O (DB 영속화 보장)** |

한 문장으로 정리하면 다음과 같다. **도메인 간 코드 결합은 `ApplicationEventPublisher`로 풀고, 롤백 정합성은 `AFTER_COMMIT`으로 지키며, 빠른 응답 속도와 후속 DB 쓰기 분리는 `@Async`와 `REQUIRES_NEW`로 완성하되, 절대 유실되면 안 되는 핵심 데이터는 `Transactional Outbox 패턴 + 메시지 브로커`로 확장한다.**
