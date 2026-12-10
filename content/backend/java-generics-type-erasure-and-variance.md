---
title: "자바 제네릭과 타입 소거의 탄생 배경, 그리고 불공변·공변·반공변(PECS) 원리"
date: 2026-12-10T20:35:00+09:00
draft: false
summary: "Java 5 제네릭의 탄생 배경과 하위 호환성을 위한 타입 소거(Type Erasure) 동작 원리, 그리고 헷갈리기 쉬운 변성(불공변·공변·반공변)과 와일드카드(? extends T, ? super T) 및 PECS 원칙을 직관적인 예시와 코드로 풀어 정리합니다."
categories: ["Backend"]
tags: ["Java", "Generics", "Type Erasure", "Variance", "PECS", "Wildcard", "Backend"]
---

<strong>제네릭(Generics)</strong>은 클래스나 메서드에서 사용할 데이터 타입을 미리 고정하지 않고, **실제로 사용할 때 외부에서 타입을 지정하는 문법**이다.

제네릭을 단순히 `List<String>`처럼 타입을 적는 문법으로만 알고 있으면, 정작 라이브러리 코드를 읽거나 공통 유틸 메서드를 설계할 때 마주치는 <strong>타입 소거(Type Erasure)</strong>와 <strong>와일드카드(`? extends T`, `? super T`)</strong>에서 막히기 쉽다. 이 글에서는 제네릭이 왜 탄생했는지부터 타입 소거의 동작 방식, 그리고 가장 헷갈리기 쉬운 <strong>불공변·공변·반공변(PECS)</strong>까지 순서대로 풀어 정리한다.

---

## 1. 제네릭의 탄생 배경

Java 5 이전에는 `List` 같은 컬렉션이 모든 종류의 객체를 담기 위해 최상위 타입인 `Object`를 사용했다.

```java
// Java 5 이전 (Raw Type)
List list = new ArrayList();
list.add("hello");
list.add(123); // 실수로 숫자가 들어가도 컴파일러가 막지 못함

String str = (String) list.get(1); // 실행(런타임) 시점에 ClassCastException 발생
```

이 방식에는 두 가지 명확한 문제점이 있었다.

1. **번거로운 형변환**: 요소를 꺼낼 때마다 `(String)`처럼 매번 강제 형변환을 해야 해서 코드가 지저분해진다.
2. **런타임 장애 위험**: 엉뚱한 타입이 섞여 들어가도 개발 시점에는 알 수 없고, 실제 서버가 실행된 뒤에야 `ClassCastException`이 터진다.

이를 해결하기 위해 도입된 것이 <strong>제네릭(`List<String>`)</strong>이다. 컴파일 시점에 *"이 리스트에는 오직 `String`만 들어갈 수 있다"*고 선언해 두면, `list.add(123)`을 작성하는 순간 컴파일러가 즉시 에러를 잡아 주고, 값을 꺼낼 때도 별도의 형변환이 필요 없어진다.

---

## 2. 타입 소거(Type Erasure): 왜 컴파일 후 타입을 지울까?

Java 5에 제네릭을 도입할 때 Java 설계 팀이 가장 크게 고민한 지점은 <strong>"이미 전 세계에 배포되어 돌아가는 Java 1.4 이전 코드와 기존 JVM을 깨뜨리지 않고 호환시키는 것"</strong>이었다.

만약 JVM 자체를 뜯어고쳐 `List<String>`과 `List<Integer>`를 런타임에 완전히 다른 클래스로 만들었다면, 기존 라이브러리들은 전부 새로 컴파일해야 했을 것이다. 그래서 Java 팀은 <strong>하위 호환성(Backward Compatibility)</strong>을 지키기 위해 **타입 소거(Type Erasure)** 방식을 선택했다.

### 컴파일러가 실제로 하는 3가지 일

1. **타입 검사**: 개발자가 작성한 코드에서 `List<String>`에 `Integer`를 넣는 등 잘못된 타입 사용이 없는지 컴파일 시점에 철저히 검사한다.
2. **타입 지우기(소거)**: 검사를 통과하면 `.class` 바이트코드를 생성할 때 `<String>` 같은 제네릭 타입 정보를 지워 버리고 `Object`(또는 `<T extends Number>`처럼 상한이 지정되어 있으면 `Number`)로 치환한다.
3. **캐스팅 자동 삽입**: 개발자가 생략했던 `(String)` 형변환 코드를 컴파일러가 바이트코드에 대신 삽입한다.

```java
// 개발자가 작성한 코드
List<String> list = new ArrayList<>();
list.add("hello");
String s = list.get(0);

// 컴파일 후 바이트코드가 실제로 동작하는 형태 (타입 소거)
List list = new ArrayList();
list.add("hello");
String s = (String) list.get(0); // 컴파일러가 자동으로 캐스팅 삽입
```

> **타입 소거 때문에 생기는 제약**
> 런타임에는 `T`나 `<String>` 정보가 이미 사라지고 없기 때문에, Java에서는 `new T()`로 제네릭 인스턴스를 직접 생성하거나 `obj instanceof List<String>`처럼 런타임 타입 검사를 할 수 없으며, `new List<String>[10]` 같은 제네릭 배열 생성도 금지된다.

---

## 3. 제네릭의 변성(Variance)과 불공변성(Invariance)

여기서부터 많은 개발자가 헷갈려 하는 개념이 등장한다. 용어가 낯설 뿐, 핵심 질문은 딱 하나다.

> **"`Integer`가 `Number`의 자식이라면, `List<Integer>`도 `List<Number>`의 자식일까?"**

<strong>변성(Variance)</strong>이란 이처럼 **타입 파라미터의 상속 관계(`Integer <: Number`)가 제네릭 컨테이너(`List<Integer>` vs `List<Number>`)의 상속 관계로 어떻게 이어지는지**를 결정하는 성질이다.

### 1) Java 제네릭은 기본적으로 '불공변(Invariance)'이다

결론부터 말하면 **아니다.** `Integer`는 `Number`의 하위 타입이지만, **`List<Integer>`와 `List<Number>` 사이에는 아무런 상속 관계도 성립하지 않는다.** 이를 <strong>불공변(Invariance)</strong>이라고 한다.

```java
List<Integer> ints = new ArrayList<>();
List<Number> nums = ints; // 컴파일 에러! (List<Integer>는 List<Number>가 아니다)
```

왜 Java는 상식적으로 될 것 같은 이 대입을 막아 두었을까? 만약 허용했다고 가정하고 아래 코드를 따라가 보면 이유가 단번에 이해된다.

```java
// 만약 제네릭이 공변(대입 허용)이었다고 가정해 보자
List<Integer> ints = new ArrayList<>();
ints.add(10);

List<Number> nums = ints; // (가정) 만약 이게 허용된다면?
nums.add(3.14);           // Double도 Number의 자식이므로 컴파일 통과! (힙 오염 발생)

Integer value = ints.get(1); // 실제 들어있는 건 3.14(Double) -> 런타임 ClassCastException!
```

상위 타입 참조(`List<Number>`)를 통해 전혀 다른 하위 타입(`Double`)이 `List<Integer>` 내부로 침투해 버리는 <strong>힙 오염(Heap Pollution)</strong>이 발생하고, 결국 런타임에 `ClassCastException`이 터지게 된다.

(실제로 Java의 **배열**은 공변을 허용해서 `Object[] arr = new String[1]; arr[0] = 123;`이 컴파일은 통과하고 런타임에 `ArrayStoreException`으로 터진다. 제네릭은 이 실수를 반복하지 않기 위해 아예 컴파일 단계에서 막아 버리는 **불공변**을 택한 것이다.)

### 2) 불공변성의 한계: API 유연성이 떨어진다

안전성은 챙겼지만, 반대로 너무 빡빡해서 불편한 상황이 생긴다. 예를 들어 숫자 리스트의 합계를 구하는 메서드를 만든다고 해 보자.

```java
public double sum(List<Number> numbers) {
    double total = 0;
    for (Number n : numbers) {
        total += n.doubleValue();
    }
    return total;
}

List<Integer> ints = List.of(1, 2, 3);
sum(ints); // 컴파일 에러! List<Integer>는 List<Number>에 넘길 수 없다.
```

`sum()` 메서드는 리스트에 새로운 값을 넣는 것도 아니고, 그저 숫자를 꺼내서 더하기만 할 뿐인데 불공변성 때문에 `List<Integer>`나 `List<Double>`을 넘길 수 없게 된다.

---

## 4. 와일드카드(`?`)로 푸는 공변·반공변과 PECS 원칙

이 불공변성의 제약을 안전하게 풀어 주기 위해 Java가 제공하는 문법이 <strong>한정적 와일드카드(`? extends T`, `? super T`)</strong>다. 핵심은 **"읽기만 할 것인가(공변), 쓰기만 할 것인가(반공변)"를 컴파일러에게 약속하는 것**이다.

![자바 제네릭의 변성과 PECS 원칙 비교](/images/java-generics-variance-pecs.jpg)

### 1) 상한 경계 와일드카드 (`? extends T`) — 공변 (꺼내기 전용)

`List<? extends Number>`는 <strong>"정확히 어떤 타입의 리스트인지는 모르지만, 최소한 `Number`이거나 그 자식(`Integer`, `Double` 등) 중 하나로 이루어진 리스트"</strong>를 뜻한다.

```java
public double sum(List<? extends Number> numbers) {
    double total = 0;
    for (Number n : numbers) { // 읽기(Read) 가능: 뭐가 들어있든 무조건 Number의 자식!
        total += n.doubleValue();
    }
    // numbers.add(10);        // 쓰기(Write) 컴파일 에러!
    return total;
}

sum(List.of(1, 2, 3));       // List<Integer> 전달 가능
sum(List.of(1.5, 2.5, 3.5)); // List<Double> 전달 가능
```

- **왜 꺼내기(Read)는 안전한가?**: 넘어온 리스트가 `List<Integer>`든 `List<Double>`이든, 그 안에 든 요소는 100% `Number`의 하위 타입이므로 `Number` 변수로 안전하게 꺼낼 수 있다.
- **왜 넣기(Write)는 막는가?**: 컴파일러 입장에서 `numbers`의 실제 실체가 `List<Integer>`인지 `List<Double>`인지 알 수 없다. 만약 `List<Double>`인데 `add(10)`을 허용하면 힙 오염이 생기므로, `null`을 제외한 모든 `add()`를 컴파일 시점에 원천 차단한다.

### 2) 하한 경계 와일드카드 (`? super T`) — 반공변 (넣기 전용)

`List<? super Integer>`는 <strong>"`Integer`이거나 그 부모(`Number`, `Object`) 중 하나로 이루어진 리스트"</strong>를 뜻한다.

```java
public void addNumbers(List<? super Integer> list) {
    list.add(10); // 쓰기(Write) 가능: List<Integer>, List<Number>, List<Object> 어디든 Integer는 담을 수 있음!
    list.add(20);

    // Integer n = list.get(0); // 컴파일 에러! 실제 리스트가 List<Object>일 수도 있음
    Object obj = list.get(0);   // 읽기는 최상위 타입인 Object로만 가능
}

List<Integer> ints = new ArrayList<>();
List<Number> nums = new ArrayList<>();
List<Object> objs = new ArrayList<>();

addNumbers(ints); // 가능
addNumbers(nums); // 가능
addNumbers(objs); // 가능
```

- **왜 넣기(Write)는 안전한가?**: 실제로 넘어온 리스트가 `List<Integer>`, `List<Number>`, `List<Object>` 중 무엇이든 `Integer`는 그 모든 타입의 하위 타입이므로 안전하게 넣을 수 있다.
- **왜 꺼내기(Read)는 `Object`만 가능한가?**: 만약 넘어온 리스트가 `List<Object>`라면 안에 문자열이나 다른 객체가 섞여 있을 수도 있다. 따라서 컴파일러는 꺼낸 값이 `Integer`나 `Number`라고 보장할 수 없어 `Object` 타입으로만 읽기를 허용한다.

### 3) 헷갈릴 때 딱 한 줄로 기억하는 공식: PECS

《Effective Java》의 저자 조슈아 블로크(Joshua Bloch)는 언제 `extends`를 쓰고 언제 `super`를 써야 하는지 <strong>PECS (Producer-Extends, Consumer-Super)</strong>라는 공식으로 정리했다.

- **Producer (생산자) → `extends`**: 컬렉션이 나에게 데이터를 **꺼내 주는(Read)** 쪽이라면 `? extends T`를 쓴다.
- **Consumer (소비자) → `super`**: 컬렉션이 내가 건네는 데이터를 **받아 적는(Write)** 쪽이라면 `? super T`를 쓴다.
- **둘 다 필요할 때**: 데이터를 꺼내기도 하고 넣기도 해야 한다면 와일드카드를 쓰지 않고 그냥 불공변 `List<T>`를 쓴다.

실제 Java 표준 라이브러리의 `Collections.copy()` 메서드 시그니처가 PECS의 가장 교과서적인 예시다.

```java
public static <T> void copy(List<? super T> dest, List<? extends T> src) {
    for (int i = 0; i < src.size(); i++) {
        dest.set(i, src.get(i)); // src에서 꺼내서(Producer) -> dest에 넣는다(Consumer)
    }
}
```

- `src`는 데이터를 **꺼내 주는 생산자**이므로 `? extends T`
- `dest`는 데이터를 **받아 넣는 소비자**이므로 `? super T`

덕분에 `List<Integer>`(`src`)의 요소들을 `List<Number>`나 `List<Object>`(`dest`)로 복사하는 유연한 호출이 타입 안전성을 전혀 해치지 않고 가능해진다.

---

## 5. 한눈에 정리하는 변성 비교

| 구분 | 문법 예시 | 대입 가능한 타입 | 읽기 (Read) | 쓰기 (Write) | 핵심 역할 (PECS) |
| --- | --- | --- | --- | --- | --- |
| **불공변 (Invariance)** | `List<Number>` | 오직 `List<Number>`만 | `Number`로 가능 | 가능 | 읽기·쓰기 모두 필요할 때 |
| **공변 (Covariance)** | `List<? extends Number>` | `Number` 및 하위 타입 리스트 (`Integer`, `Double` 등) | **`Number`로 안전하게 가능** | **불가** (`null` 제외) | **Producer** (데이터 꺼내기) |
| **반공변 (Contravariance)** | `List<? super Integer>` | `Integer` 및 상위 타입 리스트 (`Number`, `Object`) | `Object`로만 가능 | **`Integer` 안전하게 가능** | **Consumer** (데이터 넣기) |
