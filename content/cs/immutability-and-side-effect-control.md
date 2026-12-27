---
title: "불변성(Immutability)과 부수 효과 통제: 왜 값을 바꾸지 말아야 버그가 사라지는가"
date: 2026-12-27T18:35:00+09:00
draft: false
summary: "부수 효과(Side Effect)와 Java 참조 공유(Aliasing)·무분별한 @Setter가 유발하는 구조적 버그부터, 불변 객체의 국소적 추론과 JMM final 초기화 안전성, 방어적 복사를 통한 깊은 불변성 5원칙, 그리고 GC 성능 오해와 JPA @Entity 도메인 메서드 경계 전략까지 정리합니다."
categories: ["CS"]
tags: ["Java", "Immutability", "Side Effect", "Concurrency", "JMM", "Defensive Copy", "Clean Code", "CS"]
---

객체를 설계하는 방식은 내부 상태의 변경 허용 여부에 따라 크게 두 가지로 나뉜다.

- **불변 객체(Immutable Object)**: 생성 시점에 내부 상태가 확정된 뒤, 소멸할 때까지 그 상태가 절대 바뀌지 않도록 설계된 객체
- **가변 객체(Mutable Object)**: 생성된 이후에도 메서드 호출 등을 통해 내부 필드 값을 직접 바꿀 수 있는 객체

"왜 값을 바꾸지 못하게 막는 것만으로 수많은 버그가 사라질까?"를 이해하려면, 먼저 <strong>부수 효과(Side Effect)</strong>와 Java 특유의 <strong>참조 공유(Aliasing)</strong>가 코드 속에서 어떻게 예상치 못한 사고를 일으키는지부터 살펴보아야 한다.

---

## 1. 문제의 출발점: 부수 효과와 참조 공유(Aliasing)

### 1) 의도치 않은 부수 효과(Side Effect)

<strong>부수 효과(Side Effect)</strong>란 함수나 메서드가 입력값을 받아 결과값을 반환(`return`)하는 것 외에, **함수 바깥 세계의 상태를 바꾸는 모든 행위**를 뜻한다.

- 파라미터로 전달받은 객체의 내부 필드를 몰래 수정하는 행위
- 외부 컬렉션이나 `static` 전역 상태를 변경하는 행위
- DB 쓰기, 파일 기록, 외부 네트워크 호출 등

물론 DB에 데이터를 저장하거나 로그를 남기는 것처럼 프로그램이 현실 세계와 상호작용하려면 부수 효과는 반드시 필요하다. 진짜 문제는 **핵심 계산이나 비즈니스 로직 한가운데에서 호출자 모르게 일어나는 상태 변경**이다.

### 2) Java에서 가변 객체가 특히 위험한 이유: 참조 공유(Aliasing)

Java에서 객체 타입 변수는 데이터 본체가 아니라 <strong>Heap 메모리에 놓인 객체의 주소(참조값)</strong>를 들고 있다. 객체를 다른 변수에 대입하거나 메서드 인자로 넘기면 객체가 복사되는 것이 아니라 참조 주소만 복사되므로, 여러 코드가 **동일한 객체 하나를 동시에 가리키는 참조 공유(Aliasing)** 상태가 된다.

![참조 공유(Aliasing) 비교: 가변 객체의 상태 오염 vs 불변 객체의 새 인스턴스 반환](/images/immutability-aliasing-vs-immutable-ko.jpg)

```java
public void applyDiscount(Product product) {
    product.setPrice(5000); // 전달받은 원본 객체의 상태를 직접 변경
}
```

```java
Product original = new Product(10000);

Product cartItem = original;     // 장바구니 화면이 참조
Product orderSummary = original; // 결제 요약 화면도 같은 객체를 참조

applyDiscount(cartItem);

System.out.println(orderSummary.getPrice()); // 10000이 아니라 5000 출력
```

개발자는 `cartItem` 쪽 가격만 바꿨다고 생각하기 쉽지만, Heap 메모리 위에서는 `cartItem`과 `orderSummary`가 똑같은 `Product` 인스턴스를 가리키고 있으므로 `orderSummary`의 가격까지 함께 바뀌어 버린다. 코드 규모가 커질수록 "도대체 어느 메서드가 이 객체 값을 바꿔 놓았는가?"를 추적하는 비용이 기하급수적으로 커진다.

### 3) 무분별한 `@Setter`가 부르는 4가지 구조적 버그

모든 필드에 습관적으로 `@Setter`를 열어 둔 가변 객체는 단순히 값 추적이 어려운 수준을 넘어 다음과 같은 장애를 유발한다.

| 문제 유형 | 벌어지는 일 | 대표적인 버그 · 장애 사례 |
| --- | --- | --- |
| **유효성(불변식) 붕괴** | 생성자에서 검증을 통과해도 이후 `setXxx()`로 규칙이 깨짐 | 생성 시엔 양수였으나 중간에 `order.setAmount(-5000)` 호출, 종료일이 시작일보다 과거로 변경 |
| **반쯤 초기화된 객체** | 기본 생성자 호출 후 `setA()`, `setB()`를 나열하다 일부 누락 | 필수 필드가 `null`인 상태로 서비스 계층을 떠돌다 엉뚱한 지점에서 `NullPointerException` 발생 |
| **해시 컬렉션(`Map`/`Set`) 파손** | 키로 넣은 객체의 필드가 바뀌어 `hashCode()` 값이 변함 | `map.put(key, val)` 이후 키의 필드를 수정하면 해시 버킷 위치가 어긋나 `map.get(key)`가 `null`이 되고 삭제도 불가능해짐 |
| **실패 원자성 약화** | 여러 필드를 수정하던 도중 예외가 터지면 일부만 바뀐 채 남음 | 1~3번 필드 중 2번까지 `set`한 뒤 3번에서 예외 발생 시, 오염된 중간 상태의 객체가 그대로 남음 |

---

## 2. 불변 객체가 바꾸는 풍경: 새 객체 반환과 국소적 추론

반면 `String`, `Integer`, `BigDecimal`, `LocalDate`, `LocalDateTime` 같은 Java의 대표적인 **불변 객체**는 생성 시점에 모든 유효성 검증을 끝내고, 값을 변경해야 할 때는 원본을 고치는 대신 **변경된 값을 담은 새로운 객체를 반환**한다.

```java
BigDecimal originalPrice = new BigDecimal("10000");
BigDecimal discountedPrice = originalPrice.subtract(new BigDecimal("1000"));

System.out.println(originalPrice);   // 10000 (원본은 절대 변하지 않음)
System.out.println(discountedPrice); // 9000  (새 객체로 결과 반환)
```

이 단순한 차이가 코드 이해 난이도를 완전히 바꾼다.

1. 다른 메서드에 객체를 넘기거나 여러 변수가 함께 참조하더라도 원본 데이터가 오염될 걱정이 없다.
2. 해시값이 영원히 일정하므로 `HashMap`의 키나 `HashSet`의 원소로 안전하게 쓸 수 있다.
3. 작업 도중 예외가 발생해도 원본 객체는 온전한 상태를 그대로 유지한다(실패 원자성).

무엇보다 어떤 값이 중간에 몰래 바뀌지 않는다는 확신이 생기면, 버그를 찾거나 코드를 읽을 때 다른 파일 수십 개를 뒤질 필요 없이 **지금 눈앞에 있는 메서드 하나만 보고도 동작을 완벽히 예측**할 수 있다. 이처럼 이해해야 할 시선의 범위를 좁혀 주는 효과를 <strong>국소적 추론(Local Reasoning)</strong>이라고 부르며, 같은 입력에 늘 같은 출력을 돌려주고 부수 효과가 없는 <strong>순수 함수(Pure Function)</strong>를 지탱하는 핵심 기반이 된다.

---

## 3. 멀티스레드에서 락 없이 안전한 이유 (동시성과 JMM)

멀티스레드 환경에서 경쟁 상태(Race Condition)가 터지려면 두 가지 조건이 동시에 만족되어야 한다.

1. 여러 스레드가 **같은 객체를 공유**한다.
2. 그중 최소 하나 이상의 스레드가 그 객체의 <strong>상태를 수정(Write)</strong>한다.

불변 객체는 <strong>2번 조건(내부 상태 수정) 자체를 원천 제거</strong>한다. 읽기 작업끼리는 수백 개의 스레드가 동시에 접근해도 값이 깨지지 않으므로 `synchronized`나 별도의 락으로 줄을 세울 필요가 없다.

### 한 걸음 더: JVM 메모리 모델(JMM)의 `final` 안전 공개 보장

엄밀히 말하면 단순히 "Setter를 안 만들었다"는 것만으로 멀티스레드 안전성이 완성되지는 않는다. 현대 CPU와 컴파일러는 성능 최적화를 위해 명령어 실행 순서를 재배치(Reordering)할 수 있어서, 일반 필드로만 이루어진 객체는 생성자 초기화가 채 끝나기 전에 다른 스레드에게 기본값(`0`, `null`)이 노출될 위험이 미세하게 존재한다.

이를 막기 위해 Java 메모리 모델(JMM)은 **`final` 필드**에 특별한 <strong>초기화 안전성(Safe Publication)</strong>을 보장한다.

- 필드를 `final`로 선언하면 생성자가 정상 종료되는 시점에 쓰기 장벽(Memory Barrier)이 작동해, 별도의 `volatile`이나 락 없이도 다른 모든 스레드가 완전히 초기화된 값을 볼 수 있다.
- 단, 생성자가 끝나기 전에 `this` 참조를 외부 리스트나 리스너에 넘기는 <strong>`this` 유출(`this` escape)</strong>이 없어야 이 보장이 온전히 유지된다.

> **주의: 불변 객체만 쓰면 모든 동시성 문제가 사라질까?**
> **아니다.** "객체 내부의 불변성"과 "그 객체를 가리키는 참조 변수의 교체"는 별개다. 예를 들어 `BigDecimal` 자체는 불변이지만, 공유 필드에 대해 두 스레드가 동시에 `balance = balance.subtract(amount)`를 실행하면 **읽기 → 새 객체 생성 → 변수 대입** 사이에 다른 스레드가 끼어들어 갱신 분실이 발생할 수 있다. 따라서 공유 참조 변수 자체를 교체하는 지점에는 여전히 `AtomicReference`(CAS)나 DB 락 같은 원자적 제어가 필요하다.

---

## 4. 진짜 불변 객체를 만드는 5가지 규칙 (얕은 불변성의 함정)

흔히 겪는 착각 중 하나가 "모든 필드에 `final`을 붙이고 Setter를 없앴으니 완벽한 불변 객체다"라고 믿는 것이다. Java에서 `final`은 **변수가 다른 객체 주소로 재대입되는 것만 막을 뿐, 가리키고 있는 내부 객체의 내용물이 바뀌는 것까지 막아주지 못한다(얕은 불변성).**

필드 안에 `List`, `Map`, 배열, `Date` 같은 가변 객체가 들어 있다면 <strong>방어적 복사(Defensive Copy)</strong>까지 적용해야 진짜 불변 객체가 완성된다. 《Effective Java》에서 정리한 5가지 규칙은 다음과 같다.

1. **객체의 상태를 변경하는 메서드를 제공하지 않는다**: `setXxx()` 대신 새 인스턴스를 만들어 돌려주는 `withXxx()` 형태의 메서드를 제공한다.
2. **클래스를 확장할 수 없도록 막는다**: 하위 클래스가 메서드를 오버라이드해 가변 상태를 끼워 넣지 못하도록 `final class`로 선언하거나 정적 팩터리 메서드 + `private` 생성자를 사용한다.
3. **모든 필드를 `private final`로 선언한다**: 외부 직접 접근을 막고 JMM 초기화 안전성을 확보한다.
4. **생성자 실행 도중 `this` 참조가 외부로 유출되지 않게 한다.**
5. **내부의 가변 컴포넌트에 대한 배타적 접근을 보장한다 (방어적 복사)**: 외부에서 전달받은 컬렉션이나 배열 참조를 그대로 필드에 저장하지 않고 복사본을 만들어 저장하며, 조회(`getter`) 시에도 불변 뷰나 복사본을 반환한다.

![깊은 불변성(방어적 복사)과 백엔드 계층별 상태 변경 통제 전략](/images/immutability-defensive-copy-and-layers-ko.jpg)

```java
// Java record와 List.copyOf()를 활용한 깊은 불변 객체 예시
public record OrderSnapshot(Long orderId, List<String> itemNames) {

    public OrderSnapshot {
        // 외부에서 넘긴 원본 리스트가 이후 수정되어도 영향받지 않도록 방어적 복사 수행
        // 반환된 리스트 자체도 수정 불가(add/remove 호출 시 UnsupportedOperationException)
        itemNames = List.copyOf(itemNames);
    }
}
```

참고로 Java 16+의 `record`는 컴파일러가 자동으로 `final` 클래스와 `private final` 필드를 생성해 줄 뿐만 아니라, 일반 클래스와 달리 리플렉션 `Field.set()`을 통한 강제 필드 수정까지 런타임 수준에서 차단해 불변 계약을 훨씬 단단하게 지켜 준다.

---

## 5. 성능 오해와 백엔드 계층별 현실적인 경계

### 1) "매번 `new`로 새 객체를 만들면 메모리와 GC가 버틸 수 있을까?"

이전 글([자바 가비지 컬렉션(GC)의 동작 원리](/cs/java-garbage-collection-reachability-and-generations/))의 **약한 세대 가설**에서 살펴보았듯, 잠깐 쓰이고 버려지는 단명 객체는 Young 영역(스레드별 전용 버퍼인 TLAB)에 락 없이 아주 빠르게 할당되고 Minor GC에서 저렴하게 정리된다. 따라서 일반적인 DTO, 값 객체(`Money`, `DateRange`), 이벤트 객체 수준에서는 객체 생성 비용보다 **참조 오염 버그와 락 대기 비용을 없애는 이득이 압도적으로 크다.**

다만 다음과 같은 특수 구간에서는 가변 버퍼를 쓰는 편이 합리적이다.

- 수만 번 반복되는 루프 안에서 문자열을 이어 붙일 때 (`String +` 반복 대신 가변 버퍼인 `StringBuilder` 사용)
- 초당 수십만 건이 몰리는 극단적 핫 패스나 수 MB 단위의 대용량 바이트 버퍼 처리 구간

### 2) "그럼 JPA `@Entity`도 무조건 불변으로 만들어야 할까?"

모든 객체를 무조건 불변으로 얼려야 하는 것은 아니다. 백엔드 애플리케이션에서는 **객체의 역할과 계층에 따라 변경 가능성의 수위를 다르게 통제**하는 것이 표준적인 전략이다.

특히 JPA `@Entity`는 지연 로딩 프록시 생성을 위해 `final` 클래스 사용에 제약이 따르고, 리플렉션 매핑을 위한 `protected` 기본 생성자가 필요하며, 핵심 메커니즘 자체가 영속성 컨텍스트의 <strong>변경 감지(Dirty Checking)</strong>를 전제로 동작하므로 엄격한 불변 객체로 만들기 어렵다. (변경 감지 동작 구조는 [JPA 엔티티 생명주기와 준영속 상태에서의 변경 감지 주의점](/backend/jpa-entity-lifecycle-and-detached-dirty-checking/) 참고)

| 객체 종류 | 권장 설계 방식 | 이유 |
| --- | --- | --- |
| **DTO / API 요청 · 응답** | **완전 불변** (`record` 등) | 계층 간 전달 도중 데이터가 변질되는 사고 원천 차단 |
| **값 객체 (VO: `Money` 등)** | **완전 불변** | 동등성 비교, 캐싱, 컬렉션 키 안전성 보장 |
| **이벤트 페이로드 / 설정 객체** | **완전 불변** | 여러 리스너 · 멀티스레드가 동시 참조해도 락 없이 안전 |
| **JPA `@Entity`** | **변경 지점 제한적 허용** | 무분별한 `@Setter`는 닫고, 의도가 명확한 도메인 메서드로만 상태 전이 통제 |

JPA 엔티티가 가변이어야 한다고 해서 모든 필드에 `@Setter`를 열어 둘 이유는 전혀 없다.

```java
@Entity
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String status;

    protected Order() {
    }

    // setStatus()를 여는 대신, 검증 규칙을 품은 도메인 메서드로만 상태 변경 허용
    public void cancel() {
        if ("COMPLETED".equals(this.status)) {
            throw new IllegalStateException("이미 완료된 주문은 취소할 수 없습니다.");
        }
        this.status = "CANCELED";
    }
}
```

이처럼 엔티티에서는 **변경 자체를 금지하는 대신 변경할 수 있는 통로를 명확한 도메인 메서드로 좁혀 통제**한다.

---

## 6. Q&A: Spring 서비스에서 `private final`로 의존성을 주입받는 이유도 불변성과 관련이 있을까?

Spring 백엔드 코드를 작성할 때 서비스 계층에서 다음과 같이 의존성 필드에 `final`을 붙여 생성자 주입을 사용하는 패턴을 늘 보게 된다.

```java
@Service
@RequiredArgsConstructor
public class UserService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
}
```

결론부터 말하면 **직접적으로 맞닿아 있다.** 앞서 살펴본 불변성과 JMM의 `final` 안전 공개 원칙이 스프링 싱글턴 빈(Bean) 설계에 그대로 적용된 결과다.

### 1) '반쯤 초기화된 객체'를 컴파일 시점에 원천 차단

Java에서 `final` 필드는 생성자가 끝날 때까지 반드시 값이 할당되어야만 컴파일이 통과된다. 과거의 필드 주입(`@Autowired private UserRepository ...`)은 기본 생성자로 빈 껍데기 객체를 먼저 만든 뒤 나중에 의존성을 끼워 넣는 가변 방식이라, 순수 단위 테스트에서 의존성 주입을 깜빡하면 런타임에 `NullPointerException`이 터졌다. 반면 `private final`과 생성자 주입을 쓰면 **필수 의존성이 모두 채워진 완전한 상태로만 객체가 태어나도록 강제**된다. (생성자 주입의 상세 동작은 [Spring Bean 생명주기와 생성자 주입을 권장하는 이유](/backend/spring-bean-lifecycle-and-constructor-injection/) 참고)

### 2) 수백 개 스레드가 공유하는 싱글턴 빈의 참조 불변성 보장

Spring의 `@Service`, `@Controller`, `@Repository` 빈은 기본적으로 컨테이너 안에 단 하나만 생성되어 <strong>수많은 HTTP 요청 스레드가 동시에 공유하는 싱글턴(Singleton)</strong>으로 동작한다.

의존성 필드를 `private final`로 잠가 두면 애플리케이션이 종료될 때까지 누군가 실수로 `userRepository` 참조를 다른 객체나 `null`로 갈아 끼우는 부수 효과가 절대 일어날 수 없다. 서비스 빈 자체가 가변 상태 필드를 갖지 않고 `final`로 고정된 의존성만 들고 있기 때문에, 수백 개의 요청 스레드가 별도의 락 없이 동시에 `UserService`의 메서드를 호출해도 안전하다.

### 3) JMM `final` 초기화 안전성(Safe Publication) 확보

3장에서 살펴본 것처럼 생성자 안에서 `final` 필드에 의존성 참조가 대입되고 생성자가 정상 종료되면, JMM 규칙에 의해 이후 어떤 요청 워커 스레드가 이 서비스 빈을 조회하더라도 완전히 초기화된 참조값을 볼 수 있음이 보장된다.

> **한 가지 구분할 점: 참조 고정 vs 내부 상태 불변**
> 4장의 '얕은 불변성'에서 다루었듯 `final`은 참조 변수가 다른 객체를 가리키지 못하게 막을 뿐이다. 만약 싱글턴 서비스 빈 안에 `private final Map<Long, User> cache = new HashMap<>();`처럼 **가변 컬렉션**을 필드로 두면, `final`이 붙어 있더라도 여러 요청 스레드가 동시에 `cache.put()`을 호출할 때 동시성 장애와 데이터 오염이 그대로 터진다. 따라서 스프링 서비스 빈에서는 **의존성 컴포넌트만 `private final`로 고정해 무상태(Stateless)를 유지하고, 요청마다 달라지는 데이터는 메서드 지역 변수와 불변 DTO(`record`)로 흘려보내는 것**이 불변성 설계의 완성이다.

---

## 7. 핵심 요약

> **불변성의 본질은 프로그램의 모든 데이터를 얼려 버리는 것이 아니라, 상태 변경이 꼭 필요한 경계(엔티티 도메인 메서드, `AtomicReference`, I/O 계층)만 좁게 가둬 두고 그 사이를 흐르는 데이터는 변하지 않게 만들어 머릿속으로 추적해야 할 복잡도를 줄이는 데 있다.**

코드에 적용할 때는 다음 세 가지 원칙만 기억해도 대부분의 상태 오염 버그를 막을 수 있다.

1. `Setter`로 반쯤 만든 객체를 채워 넣지 말고, <strong>생성자(또는 `record`) 시점에 검증을 마친 완전한 객체</strong>로 탄생시킨다 (Spring 빈의 `private final` 생성자 주입 포함).
2. 내부에 `List`, `Map`, 배열 같은 가변 필드를 품어야 한다면 `List.copyOf()` 등으로 **방어적 복사**를 수행해 얕은 불변성의 틈을 막는다.
3. JPA 엔티티처럼 상태 전이가 본질인 객체는 `@Setter`를 닫고 **비즈니스 의도와 검증 로직을 담은 도메인 메서드**로만 변경 지점을 통제한다.
