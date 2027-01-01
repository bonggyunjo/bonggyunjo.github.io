---
title: "인덱스를 제대로 활용하지 못하게 만드는 SQL 쿼리 패턴 5가지와 SARGable 원리"
date: 2027-01-01T13:00:00+09:00
draft: false
summary: "MySQL InnoDB B+Tree 인덱스가 원본 값 기준으로 정렬되어 있다는 원리에서 출발해, SARGable 조건의 의미와 인덱스를 무력화하는 5가지 SQL 안티 패턴(함수 적용, 수식 연산, 묵시적 형변환, 부정형 조건, LIKE 선행 와일드카드), 그리고 EXPLAIN 점검 방법까지 정리합니다."
categories: ["CS"]
tags: ["Database", "MySQL", "Index", "B+Tree", "SARGable", "Query Tuning", "EXPLAIN", "CS"]
---

인덱스를 걸어 두었는데도 쿼리가 기대만큼 빠르지 않다면, 대부분 인덱스 자체의 문제가 아니라 **인덱스가 작동할 수 없는 형태로 SQL 조건절을 작성했기 때문**이다.

이 글에서는 MySQL의 `B+Tree` 인덱스가 데이터를 어떻게 찾는지 간단히 짚은 뒤, **인덱스를 제대로 활용하지 못하게 만드는 대표적인 5가지 SQL 쿼리 패턴과 개선 방법**, 그리고 마지막으로 `EXPLAIN` 점검 흐름까지 순서대로 정리한다.

---

## 1. 인덱스는 왜 빠르며, 무엇을 기준으로 정렬되어 있을까?

<strong>인덱스(Index)</strong>는 책 뒤편의 색인처럼, 테이블의 데이터를 빠르게 찾을 수 있도록 **별도의 자료구조를 만들어 검색 범위를 줄여 주는 기능**이다.

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    email VARCHAR(255)
);
```

위 테이블에 데이터가 100만 건 들어 있다고 가정하고 이메일로 사용자를 찾는다고 해 보자.

```sql
SELECT *
FROM users
WHERE email = 'user100@example.com';
```

- **인덱스가 없을 때 (`Full Table Scan`)**: 찾는 데이터가 테이블 맨 뒤에 있다면 앞의 레코드를 전부 훑어야 하므로 탐색 비용과 범위가 그대로 커진다.
- **인덱스가 있을 때**: 별도로 정렬된 인덱스 자료구조를 통해 탐색 범위를 단숨에 좁혀 원하는 레코드를 찾아낸다.

```sql
CREATE INDEX idx_users_email
ON users(email);
```

### MySQL InnoDB의 기본 인덱스: `B+Tree`

MySQL의 InnoDB 스토리지 엔진에서 일반적인 인덱스는 <strong>B+Tree 자료구조</strong>를 사용한다. (구조적 원리는 [B+Tree 인덱스의 구조적 원리와 복합 인덱스(Composite Index) 설계 기준](/backend/b-plus-tree-and-composite-index/) 참고)

1. 데이터가 **정렬된 상태**로 관리된다.
2. 루트 노드에서 리프 노드까지 여러 단계를 거쳐 빠르게 범위를 좁힌다.
3. 리프 노드끼리 서로 연결되어 있어 범위 검색(`>=`, `<`, `BETWEEN`)에도 유리하다.

여기서 오늘 주제를 이해하는 핵심 전제는 단 하나다. <strong>B+Tree 인덱스는 컬럼의 "원본 값"을 기준으로 정렬되어 있다.</strong>

---

## 2. 핵심 개념: `SARGable` 조건이란?

<strong>SARGable(Search ARGument ABLE)</strong>은 쉽게 말해 **옵티마이저가 인덱스를 활용해 검색 범위를 효율적으로 좁힐 수 있는 조건**을 뜻한다.

```sql
-- 인덱스 활용에 유리 (SARGable)
SELECT *
FROM users
WHERE age = 30;

-- 인덱스 활용에 불리 (Non-SARGable)
SELECT *
FROM users
WHERE age + 1 = 31;
```

두 쿼리는 논리적으로 완전히 같은 사용자를 찾는다. 하지만 두 번째 쿼리는 인덱스 컬럼인 `age`에 `+ 1`이라는 연산을 씌웠다. B+Tree에는 `age`의 원본 값이 정렬되어 있을 뿐 `age + 1`의 결과는 정렬되어 있지 않기 때문에, 옵티마이저는 기존 인덱스 탐색으로 범위를 바로 좁히지 못한다.

결국 원칙은 단순하다. **인덱스가 걸린 컬럼은 원본 그대로 두고, 가공이나 계산은 비교 대상(우변)에 적용해야 한다.**

![B+Tree 원본 값 정렬과 SARGable 조건의 인덱스 탐색 차이](/images/sql-index-sargable-btree-ko.jpg)

---

## 3. 인덱스를 제대로 활용하지 못하게 만드는 5가지 SQL 패턴

### 1) 컬럼에 함수 적용하기

가장 흔하게 마주치는 인덱스 방해 패턴이다. `created_at` 컬럼에 인덱스가 걸려 있다고 가정해 보자.

```sql
CREATE INDEX idx_users_created_at
ON users(created_at);
```

특정 날짜에 가입한 사용자를 조회하려고 `WHERE` 절의 컬럼에 `DATE()` 함수를 감싸면 인덱스를 제대로 타지 못한다.

```sql
-- 피해야 할 패턴: 컬럼을 함수로 가공
SELECT *
FROM users
WHERE DATE(created_at) = '2027-01-01';

-- 개선 패턴: 원본 컬럼으로 범위 비교
SELECT *
FROM users
WHERE created_at >= '2027-01-01 00:00:00'
  AND created_at <  '2027-01-02 00:00:00';
```

개선된 쿼리는 `created_at` 원본 값을 그대로 비교하므로 B+Tree의 정렬된 구간만 읽는 `Index Range Scan`으로 빠르게 처리된다.

### 2) 컬럼에 수식 연산 적용하기

컬럼에 사칙연산 같은 수식을 직접 적용하는 것도 마찬가지다.

```sql
-- 피해야 할 패턴: 좌변 컬럼에 직접 연산
SELECT *
FROM users
WHERE age + 1 = 31;

-- 개선 패턴: 우변 비교 값을 계산해 원본 컬럼과 비교
SELECT *
FROM users
WHERE age = 30;
```

수식을 완전히 없애기 어렵다면 방정식을 정리하듯 연산을 우변으로 옮겨 인덱스 컬럼을 원본 상태로 남겨 두어야 한다.

### 3) 묵시적 형변환 (Implicit Type Conversion)

비교하는 양쪽의 자료형이 다르면 MySQL은 내부 규칙에 따라 자동으로 타입을 맞추는 **묵시적 형변환**을 수행한다. Java에서 `Integer.parseInt("100")`처럼 개발자가 직접 메서드를 호출하는 것은 명시적 형변환이지만, SQL에서 따옴표 없이 숫자와 문자열을 비교하면 DB 엔진이 몰래 변환을 끼워 넣는다.

```sql
CREATE TABLE members (
    id BIGINT PRIMARY KEY,
    phone_number VARCHAR(20)
);

CREATE INDEX idx_phone
ON members(phone_number);
```

`phone_number`는 `VARCHAR`인데 숫자 리터럴과 비교해 보자.

```sql
-- 피해야 할 패턴: 문자열 컬럼과 숫자 리터럴 비교 (묵시적 형변환 유발)
SELECT *
FROM members
WHERE phone_number = 01012345678;

-- 개선 패턴: 컬럼 타입에 맞는 문자열 리터럴 사용
SELECT *
FROM members
WHERE phone_number = '01012345678';
```

MySQL은 문자열 컬럼과 숫자를 비교할 때 문자열을 숫자형으로 변환해 비교할 수 있다. 이 순간 인덱스 컬럼이 가공된 것과 같은 상태가 되어 B+Tree 탐색을 제대로 쓰지 못하고, 앞자리 `0`까지 의도와 다르게 취급될 수 있다. **비교 값은 항상 컬럼과 동일한 자료형으로 맞춰야 한다.**

### 4) 부정형 조건 사용하기 (`!=`, `<>`, `NOT IN`)

인덱스는 기본적으로 **특정 값이나 연속된 범위를 좁혀 찾는 데** 최적화되어 있다. 반면 부정형 조건은 "이 값만 빼고 나머지 전부"를 찾는 형태가 되기 쉽다.

```sql
-- 피해야 할 패턴: 전체의 대부분을 조회하는 부정형 조건
SELECT *
FROM users
WHERE status != 'WITHDRAWN';
```

예를 들어 전체 사용자 100만 명 중 `ACTIVE`가 90만 명이고 `WITHDRAWN`이 10만 명이라면, 인덱스로 90만 건을 하나씩 찾아 다시 테이블을 읽는 것보다 차라리 테이블 전체를 처음부터 끝까지 읽는 편(`Full Table Scan`)이 더 싸게 먹힌다. 옵티마이저 역시 이런 비용 판단에 따라 인덱스를 건너뛰곤 한다.

가능하면 **제외할 값 대신 필요한 상태를 긍정 조건으로 명확하게 지정**하는 편이 유리하다.

```sql
-- 개선 패턴: 조회할 대상 상태를 명시적으로 지정
SELECT *
FROM users
WHERE status IN ('ACTIVE', 'PENDING');
```

물론 조건이 전체 중 극소수만 걸러내지 않는 이상, `IN`으로 바꾸더라도 결과 건수 자체가 압도적으로 많다면 옵티마이저는 여전히 Full Table Scan을 선택할 수 있다.

### 5) `LIKE`의 선행 와일드카드

문자열 패턴 검색에서 `LIKE` 키워드를 쓸 때는 <strong><code>%</code>가 어디에 붙느냐</strong>가 결정적이다. 아래와 같은 상품명 데이터가 인덱스로 정렬되어 있다고 생각해 보자.

```text
Apple iPhone
Apple Watch
Google Pixel
Samsung Galaxy
```

B+Tree는 문자열의 **앞글자부터 사전순으로 정렬**되어 있다. 따라서 앞부분이 고정된 패턴은 정렬된 구간을 바로 찾을 수 있지만, 앞자리를 모르는 선행 와일드카드(`%`) 패턴은 어디서부터 일치할지 알 수 없어 범위 탐색을 못 한다.

```sql
-- 인덱스 활용 가능: 접두사 일치 (뒤쪽에만 %)
SELECT *
FROM products
WHERE product_name LIKE 'Apple%';

-- 인덱스 활용 불리: 선행 와일드카드 포함
SELECT *
FROM products
WHERE product_name LIKE '%Apple';

SELECT *
FROM products
WHERE product_name LIKE '%Apple%';
```

만약 서비스 요구사항상 상품명 중간 단어 검색(`%Apple%`)이 반드시 필요하다면, 일반 B+Tree 인덱스로 억지로 해결하려 하지 말고 아래 대안을 검토하는 것이 맞다.

- MySQL `FULLTEXT Index`
- Elasticsearch / OpenSearch 같은 전문 검색 엔진

![인덱스 활용을 막는 5가지 SQL 패턴 vs 개선 방법](/images/sql-index-bad-vs-good-patterns-ko.jpg)

---

## 4. `EXPLAIN`으로 실제 인덱스 사용 여부 확인하기

쿼리를 작성했다고 해서 내 예상대로 인덱스를 타는지 보장할 수는 없다. 실제로 어떤 실행 계획이 선택되는지는 <strong><code>EXPLAIN</code> 명령어로 직접 확인</strong>해야 한다.

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'user100@example.com';
```

출력되는 실행 계획에서 최소한 `type`(`ALL`처럼 Full Table Scan이 뜨는지 여부), `key`(실제로 선택된 인덱스), `rows`(예상 탐색 행 수)를 확인하면 개선 전후의 차이를 눈으로 바로 검증할 수 있다. (세부 판별 기준은 [MySQL 실행 계획(EXPLAIN, EXPLAIN ANALYZE) 분석: type(const, ref, range, index, ALL) 판별법](/backend/mysql-explain-analyze-and-type-guide/) 참고)

---

## 5. 한눈에 요약하기

| 안티 패턴 | 문제가 되는 쿼리 예시 | 개선 방향 |
| --- | --- | --- |
| **컬럼에 함수 적용** | `WHERE DATE(created_at) = '2027-01-01'` | 원본 컬럼 그대로 범위 조건(`>=`, `<`) 비교 |
| **컬럼에 수식 연산** | `WHERE age + 1 = 31` | 연산을 우변으로 넘겨 `WHERE age = 30` 형태로 작성 |
| **묵시적 형변환** | `WHERE phone_number = 01012345678` | 컬럼 자료형과 동일한 리터럴(`'01012345678'`) 사용 |
| **부정형 조건** | `WHERE status != 'WITHDRAWN'` | 필요한 상태를 `IN ('ACTIVE', 'PENDING')` 등으로 명시 |
| **`LIKE` 선행 `%`** | `WHERE product_name LIKE '%Apple%'` | 접두사 검색(`'Apple%'`) 또는 `FULLTEXT` · 검색 엔진 도입 |

결국 핵심은 <strong>"<code>B+Tree</code>는 컬럼의 원본 값을 앞자리부터 정렬해 둔 자료구조이므로, 인덱스 컬럼을 가공하지 말고 비교할 값과 타입을 그 정렬 기준에 맞춰 주자"</strong>는 한 줄로 요약된다.
