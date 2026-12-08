---
title: "주석은 언제 쓰고 언제 지워야 할까: 코드로 '무엇(What)'을 말하고, 주석으로 '왜(Why)'를 남기기"
date: 2026-12-08T20:30:00+09:00
draft: false
summary: "로버트 C. 마틴의 '나쁜 코드에 주석을 달지 말고 새로 짜라'는 원칙을 바탕으로, 리팩토링 과정에서 주석이 거짓 정보(Stale Comment)로 변질되는 이유와 코드로 '무엇(What)'을 표현하고 주석으로 '왜(Why)'를 남기는 기준을 백엔드 코드 예시로 정리합니다."
categories: ["Backend"]
tags: ["Clean Code", "Refactoring", "Readability", "Comments", "Java", "Backend"]
---

> "나쁜 코드에 주석을 달지 마라. 새로 짜라."
> — 로버트 C. 마틴(Robert C. Martin), 《Clean Code》

코드를 작성하다 보면 복잡한 로직 위에 친절하게 주석을 달아 두고 싶은 유혹이 든다. 하지만 돌이켜 보면 **변수명과 메서드명이 명확하고 구조가 잘 잡힌 코드일수록 주석이 없거나 간결해도 막힘없이 읽힌다.** 반대로 긴 주석 없이는 도저히 이해할 수 없는 코드라면, 주석이 부족한 게 아니라 코드 자체를 다시 정리해야 한다는 신호에 가깝다.

이 글에서는 왜 주석이 유지보수 과정에서 오히려 독이 되기 쉬운지, 그리고 어떤 주석은 코드로 대체하고 어떤 주석은 남겨야 하는지 백엔드 코드 예시와 함께 정리한다.

---

## 1. 주석이 독이 되는 순간: 코드는 바뀌고 주석은 남는다

소프트웨어 개발에서는 새 코드를 한 번 작성하는 시간보다 **기존 레거시 코드를 수정하고 리팩토링하는 시간**이 훨씬 길다. 문제는 코드와 주석의 생명주기가 따로 논다는 점이다.

- 컴파일러와 테스트 코드는 코드의 오류는 잡아주지만, **코드와 어긋난 주석은 경고조차 하지 않는다.**
- 급하게 버그를 고치거나 정책을 변경할 때, 코드는 수정되지만 그 위에 달려 있던 주석은 옛날 로직 그대로 방치되는 경우가 부지기수다.

```java
// VIP 등급 회원에게만 배송비를 면제한다.
public boolean isFreeShipping(Order order, Member member) {
    return member.isVip() || order.getTotalAmount() >= 30_000;
}
```

위 코드처럼 정책이 바뀌어 `30,000원 이상 무료 배송` 조건이 추가되었지만 주석은 이전 내용 그대로 남아 있다면, 코드를 읽는 동료는 잘못된 전제로 로직을 이해하거나 주석을 불신한 채 코드를 처음부터 다시 검증해야 한다. **오래되어 거짓말을 하는 주석(Stale Comment)은 아예 주석이 없는 것보다 훨씬 해롭다.**

---

## 2. '무엇(What)'을 설명하는 주석은 코드로 대체하라

코드가 <strong>무엇을 하고 있는지(What)</strong>를 한국어 문장으로 번역해 달아 놓은 주석은 대부분 제거 대상이다. 주석으로 설명하려던 의도를 변수명과 메서드명으로 끌어올리면, 주석 없이도 코드 자체가 문서 역할을 하게 된다.

### 리팩토링 전: 주석에 기대는 코드

```java
// 탈퇴하거나 정지되지 않았고, 만 19세 이상이며 최근 30일 내 결제 이력이 있는 회원인지 확인
if (user.getStatus() != 3 && user.getStatus() != 4
        && user.getAge() >= 19
        && user.getLastOrderedAt() != null
        && user.getLastOrderedAt().isAfter(now.minusDays(30))) {
    couponService.issueEventCoupon(user);
}
```

이 코드는 주석을 읽지 않으면 `status` 값 `3`과 `4`가 무엇을 의미하는지, 이 조건 전체가 어떤 비즈니스 판단을 내리는지 한눈에 파악하기 어렵다.

### 리팩토링 후: 메서드 이름이 스스로 말하는 코드

```java
if (user.isEligibleForEventCoupon(now)) {
    couponService.issueEventCoupon(user);
}
```

```java
public boolean isEligibleForEventCoupon(LocalDateTime now) {
    return isActive() && isAdult() && hasOrderedWithinDays(30, now);
}

private boolean isActive() {
    return this.status == UserStatus.ACTIVE;
}

private boolean isAdult() {
    return this.age >= ADULT_AGE;
}

private boolean hasOrderedWithinDays(int days, LocalDateTime now) {
    return this.lastOrderedAt != null
            && this.lastOrderedAt.isAfter(now.minusDays(days));
}
```

매직 넘버를 Enum과 상수로 바꾸고 조건을 의미 있는 메서드로 추출하자 주석이 완전히 사라졌다. 앞으로 발급 기준이 바뀌더라도 코드만 수정하면 의도와 구현이 항상 일치한다.

---

## 3. 그렇다면 주석은 언제 가치가 있을까? — '왜(Why)'의 기록

주석을 무조건 쓰지 말자는 이야기가 아니다. 주석은 **코드만으로는 도저히 표현할 수 없는 맥락**, 즉 <strong>"왜(Why) 이런 비즈니스적·기술적 결정을 내렸는가"</strong>를 남길 때 가장 큰 가치를 발휘한다.

백엔드 코드에서는 다음과 같은 세 가지 경우에 주석이 특히 유용하다.

### 1) 외부 시스템·라이브러리의 제약이나 우회(Workaround)

```java
// 외부 PG사 승인 API가 타임아웃 시 중복 승인 방지를 위해 동일 idempotencyKey로 최대 2회까지만 재시도를 허용함
// 3회 이상 호출 시 PG 측에서 429 대신 400(Invalid Request)을 반환하는 제약이 있어 재시도 횟수를 2로 고정
private static final int MAX_PG_RETRY_COUNT = 2;
```

이런 배경이 적혀 있지 않으면, 나중에 다른 개발자가 "재시도가 너무 적네, 3회로 늘려야겠다"며 코드를 고쳤다가 예상치 못한 결제 장애를 만들 수 있다.

### 2) 동시성·성능을 위한 의도적 트레이드오프

```java
// 두 계좌 간 동시 이체 시 순환 대기(Deadlock)를 방지하기 위해
// 항상 accountId가 작은 계좌부터 X-Lock(FOR UPDATE)을 획득하도록 정렬한다.
List<Long> lockOrder = Stream.of(fromAccountId, toAccountId).sorted().toList();
```

정렬 로직 자체("무엇을 하는가")는 `sorted()`만 봐도 바로 알 수 있다. 하지만 <strong>"왜 굳이 정렬을 해서 락을 잡는가"</strong>라는 의도를 주석으로 남겨 두면, 누군가 불필요한 연산으로 오해해 정렬을 지우는 사고를 막을 수 있다.

### 3) 특수한 비즈니스 정책 및 규정

```java
// 전자상거래법상 청약철회 기간(7일) + 주말/공휴일 정산 지연 버퍼(2일)를 반영해
// 구매 확정 자동 전환 시점을 배송 완료 후 9일로 설정 (정책 문서: POLICY-2026-04)
private static final int AUTO_CONFIRM_DAYS = 9;
```

숫자 `9`가 단순한 임의 값이 아니라 법적 근거와 내부 정책에 따른 결정임을 명시해 두면, 이후 정책 변경 시 검토해야 할 기준점까지 자연스럽게 공유된다.

---

## 4. 한눈에 정리: 지워야 할 주석 vs 남겨야 할 주석

| 구분 | 지워야 할 주석 (What / 중복) | 남겨야 할 주석 (Why / 맥락) |
| --- | --- | --- |
| **핵심 내용** | 코드가 **무엇을 하는지** 그대로 풀어쓴 설명 | **왜** 이런 설계·정책·제약을 선택했는지 설명 |
| **대표 예시** | `// 사용자 나이가 19세 이상인지 확인` | `// PG사 API 제약으로 재시도를 2회로 제한` |
| **리팩토링 시** | 변수명·메서드명 추출로 대체하고 삭제 | 결정의 전제가 바뀔 때만 함께 갱신 |
| **방치 시 위험** | 코드와 어긋나 거짓 정보(Stale Comment)가 됨 | 없으면 후임자가 의도를 몰라 장애를 유발할 수 있음 |

결국 좋은 주석의 기준은 단순하다. **"무엇을 하는지"는 명확한 변수명과 메서드명이 말하게 하고, 주석은 코드만으로 드러나지 않는 "왜 이런 결정을 내렸는가"를 설명하는 데 집중하자.**
