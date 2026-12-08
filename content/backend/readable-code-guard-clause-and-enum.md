---
title: "읽기 좋은 코드의 기술: 중첩 if-else 화살표 제거(Guard Clause)와 매직 넘버 상수화·행위 있는 Enum"
date: 2026-12-08T20:40:00+09:00
draft: false
summary: "인간의 작업 기억 한계를 고려해 중첩 if-else 화살표 코드를 평탄화하는 보호 구문(Guard Clause), 매직 넘버와 다중 분기문을 제거하는 행위 있는 Java Enum, 인지 복잡도와 OCP 관점의 이점, 그리고 주석을 쓰는 올바른 기준까지 정리합니다."
categories: ["Backend"]
tags: ["Clean Code", "Refactoring", "Guard Clause", "Enum", "OCP", "Java", "Backend"]
---

개발자는 코드를 새로 **작성하는 시간**보다 기존 코드를 **읽고 해독하는 시간**에 훨씬 더 많은 에너지를 쓴다.

인간의 단기 작업 기억(Working Memory)은 한 번에 3~4가지 조건 이상이 중첩되면 급격히 과부하가 걸려 버그를 만들기 쉽다. 결국 좋은 코드는 컴퓨터가 아닌 **사람의 뇌가 읽기 편하도록 복잡도를 평탄화한 코드**다.

이 글에서는 코드의 가독성을 끌어올리는 대표적인 두 가지 기법인 <strong>보호 구문(Guard Clause)</strong>과 **행위 있는 Java `Enum`**, 그리고 이와 함께 자주 고민하게 되는 **코드 주석에 대한 기준**까지 순서대로 정리한다.

---

## 1. 중첩 `if-else` 화살표 제거: 보호 구문(Guard Clause)

`if` 안에 `if` 안에 `else`가 여러 단계로 파고드는 형태를 흔히 <strong>화살표 모양 코드(Arrow Anti-Pattern)</strong>라고 부른다. 중첩이 깊어질수록 코드를 읽는 개발자는 *"A가 참이고, B도 참이고, C는 거짓인 상태에서..."*라는 전제를 머릿속에 계속 쌓아 두어야 한다.

이를 없애는 가장 효과적인 기법이 <strong>보호 구문(Guard Clause / Early Return)</strong>이다.

- **보호 구문(Guard Clause)**: 함수의 맨 앞에서 <strong>예외 상황이나 비정상 조건을 먼저 검사해 즉시 종료(`return` 또는 `throw`)</strong>시켜 버리는 코딩 기법이다.
- 본론(정상 로직)에 들어가기 전에 걸러낼 조건을 미리 쳐내기 때문에, 위에서 걸러진 조건은 **기억에서 지우고** 아래로 내려갈 수 있다.

### 개선 전: 3단계로 중첩된 화살표 코드

```java
public void processPayment(Order order) {
    if (order != null) {
        if (order.isPaid()) {
            if (order.getAmount() > 0) {
                // 실제 핵심 로직 (3단계나 들어와야 보임)
                paymentGateway.execute(order);
            } else {
                throw new IllegalArgumentException("결제 금액은 0보다 커야 합니다.");
            }
        } else {
            throw new IllegalStateException("결제 완료 상태가 아닙니다.");
        }
    } else {
        throw new IllegalArgumentException("주문 정보가 없습니다.");
    }
}
```

### 개선 후: 보호 구문(Guard Clause) 적용

```java
public void processPayment(Order order) {
    if (order == null) {
        throw new IllegalArgumentException("주문 정보가 없습니다.");
    }
    if (!order.isPaid()) {
        throw new IllegalStateException("결제 완료 상태가 아닙니다.");
    }
    if (order.getAmount() <= 0) {
        throw new IllegalArgumentException("결제 금액은 0보다 커야 합니다.");
    }

    // 위 3가지 관문을 통과했으므로, 아래에서는 정상 상태임이 100% 보장됨
    paymentGateway.execute(order);
}
```

위에서부터 예외 조건을 하나씩 소거하고 나면 작업 기억의 부담이 확 줄어들며, **"이 함수가 정상적으로 수행하려는 핵심 작업"**(`paymentGateway.execute(order)`)이 맨 아래에 깔끔하게 드러난다.

---

## 2. 매직 넘버 제거와 분기문 없애기: 행위 있는 Java `Enum`

가독성을 해치는 또 다른 주범은 **매직 넘버(Magic Number)와 하드코딩된 리터럴**이다. 코드 안에 아무런 설명 없이 박혀 있는 숫자나 문자열(`1`, `0.8`, `0.9`, `"VIP"` 등)은 작성한 개발자 본인조차 시간이 지나면 왜 이 값이 들어갔는지 헷갈리게 만든다.

Java의 <strong>`Enum`</strong>을 활용하면 단순 상수화를 넘어 분기문 자체를 없앨 수 있다.

- Java의 `Enum`은 단순한 상수 목록이 아니라, **상태(필드)와 행위(메서드)를 함께 가질 수 있는 완전한 클래스**다.
- 관련 상수와 계산 정책을 `Enum` 안으로 묶어 위임하면, 서비스 코드에 흩어져 있던 `if-else`나 `switch` 분기문 자체를 지워버릴 수 있다.

### 개선 전: 매직 넘버와 다중 `if-else` 분기

```java
public long calculateDiscountedPrice(String grade, long price) {
    if ("VIP".equals(grade)) {
        return (long) (price * 0.8); // 의미가 드러나지 않는 매직 넘버
    } else if ("GOLD".equals(grade)) {
        return (long) (price * 0.9);
    } else if ("BASIC".equals(grade)) {
        return price - 1000;
    }
    return price;
}
```

### 개선 후: 행위 있는 `Enum`으로 정책 캡슐화

```java
import java.util.function.Function;

public enum MemberGrade {
    VIP(price -> (long) (price * 0.8)),
    GOLD(price -> (long) (price * 0.9)),
    BASIC(price -> Math.max(0, price - 1000));

    private final Function<Long, Long> discountPolicy;

    MemberGrade(Function<Long, Long> discountPolicy) {
        this.discountPolicy = discountPolicy;
    }

    public long calculate(long price) {
        return discountPolicy.apply(price);
    }
}
```

### 호출하는 서비스 코드

```java
public long calculateDiscountedPrice(MemberGrade grade, long price) {
    return grade.calculate(price);
}
```

서비스 계층에서 `if-else` 분기가 완전히 사라졌고, 할인 정책의 책임이 `MemberGrade`라는 도메인 타입 안으로 응집되었다.

---

## 3. 보호 구문과 행위 있는 `Enum`을 사용하는 설계적 이유

두 기법은 단순히 코드가 예뻐 보이는 수준을 넘어, 소프트웨어 유지보수 관점에서 명확한 이점을 제공한다.

### 1) 인지 복잡도(Cognitive Complexity) 감소

정적 분석 도구(SonarQube 등)는 단순히 코드 라인 수만 세는 것이 아니라, `if` 문의 중첩 깊이와 분기 흐름을 점수화해 <strong>사람이 코드를 이해하는 데 드는 부담(인지 복잡도)</strong>을 측정한다. 보호 구문으로 중첩을 평탄화하고 `Enum`으로 조건 분기를 제거하면 인지 복잡도 자체가 낮아져 결함 가능성이 줄어든다.

### 2) 개방-폐쇄 원칙(OCP) 준수와 테스트 용이성

`Enum`에 계산 행위를 위임하면 새로운 회원 등급이나 할인 정책이 추가될 때 기존 서비스 로직을 전혀 수정하지 않고 `Enum`에 항목 한 줄만 추가하면 된다. 즉, <strong>확장에는 열려 있고 수정에는 닫혀 있는 OCP(Open-Closed Principle)</strong>를 자연스럽게 만족하며, 정책별 단위 테스트를 작성하기도 훨씬 수월해진다. (객체지향 5대 원칙에 대해서는 [객체지향 5대 원칙(SOLID) Java 예제로 정리](/cs/oop-solid-principles-with-java-examples/) 참고)

---

## 4. Q&A: 주석을 많이 달수록 친절하고 좋은 코드일까?

가독성 이야기를 하다 보면 *"그렇다면 주석을 꼼꼼하게 많이 달아 놓을수록 친절하고 좋은 코드 아닐까?"*라는 의문이 자연스럽게 따라온다.

이에 대한 대표적인 답은 로버트 C. 마틴(Robert C. Martin)의 유명한 조언으로 요약된다.

> **"나쁜 코드에 주석을 달지 말고, 주석이 필요 없도록 변수명과 메서드명을 명확히 지어 새로 짜라."**

실제로 좋은 변수명과 구조로 잘 작성된 코드일수록 주석이 없거나 간결해도 의도가 그대로 읽힌다. 반대로 레거시 유지보수와 리팩토링이 빈번한 개발 환경에서는 **코드는 계속 수정되지만, 그 위에 달린 주석은 이전 코드 그대로 방치되어 거짓 정보(Stale Comment)로 남는 경우**가 부지기수다.

따라서 주석은 다음 기준으로 쓰는 편이 좋다.

- **"무엇(What)을 하는가"**: 주석 대신 명확한 변수명·메서드명, 보호 구문, `Enum`으로 **코드 자체가 말하게 한다.**
- **"왜(Why) 이렇게 결정했는가"**: 코드만으로는 드러나지 않는 **비즈니스 정책적 배경이나 외부 제약·기술적 트레이드오프**를 기록할 때 주석이 가장 큰 가치를 발휘한다.

---

## 5. 핵심 요약

| 문제 패턴 | 개선 기법 | 기대 효과 |
| --- | --- | --- |
| 깊게 중첩된 `if-else` (화살표 코드) | **보호 구문 (Guard Clause)** | 예외 조건을 먼저 소거해 작업 기억 부담 및 인지 복잡도 감소 |
| 매직 넘버 + 다중 `if-else` / `switch` | **행위 있는 Java `Enum`** | 분기문 제거, 도메인 정책 응집, **OCP** 준수 및 테스트 용이성 향상 |
| 코드 동작(What)을 번역한 과도한 주석 | **명확한 네이밍 + Why 중심 주석** | 리팩토링 시 주석 불일치 방지, 결정의 맥락만 정확히 보존 |
