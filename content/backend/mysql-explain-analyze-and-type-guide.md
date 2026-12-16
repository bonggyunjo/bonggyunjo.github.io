---
title: "MySQL 실행 계획(EXPLAIN, EXPLAIN ANALYZE) 분석: type(const, ref, range, index, ALL) 판별법"
date: 2026-12-16T20:10:00+09:00
draft: false
summary: "MySQL 옵티마이저의 실행 계획을 읽는 EXPLAIN 핵심 컬럼 구조부터 쿼리 성능의 척도인 type(const, eq_ref, ref, range, index, ALL) 판별법, Extra 위험 신호(Using filesort, Using temporary), 그리고 MySQL 8.0 EXPLAIN ANALYZE 실측 분석 흐름까지 정리합니다."
categories: ["Backend"]
tags: ["Database", "MySQL", "EXPLAIN", "EXPLAIN ANALYZE", "Query Tuning", "Index", "Optimizer", "Backend"]
---

SQL은 *"어떤 조건의 데이터가 필요하다"*고 결과만 기술하는 <strong>선언적 언어(Declarative Language)</strong>다. 실제로 디스크나 메모리 버퍼 풀에서 어떤 인덱스를 타고 어떤 순서로 테이블을 읽을지는 MySQL 내부의 <strong>옵티마이저(Optimizer)</strong>가 결정한다.

따라서 슬로우 쿼리를 개선하려면 옵티마이저가 선택한 실행 경로를 읽고 어디서 병목이 터지는지 짚어낼 수 있어야 한다. 먼저 네 가지 핵심 용어를 짚고 시작하자.

- **옵티마이저(Optimizer)**: 테이블 통계 정보를 바탕으로 여러 실행 경로 중 예상 비용(`cost`)이 가장 적은 방법을 선택하는 MySQL 엔진 구성 요소
- **실행 계획(Execution Plan)**: 옵티마이저가 최종 선택한 데이터 접근 순서와 방식
- **`EXPLAIN`**: 쿼리를 실제로 실행하지 않고 옵티마이저가 세운 <strong>예측 실행 계획(청사진)</strong>을 확인하는 명령어
- **`EXPLAIN ANALYZE`**: MySQL 8.0부터 도입된 도구로, 쿼리를 **실제로 실행**해 각 단계의 실측 소요 시간과 처리 행 수까지 측정해 보여 주는 명령어

> **전제: 인덱스를 탄다고 무조건 빠른 것은 아니다**
> 인덱스는 정렬된 탐색 자료구조(B+Tree)이지만, 보조 인덱스 리프 노드에서 실제 데이터 페이지를 건건이 찾아가는 과정은 <strong>랜덤 I/O(Random I/O)</strong>를 동반한다. 읽어야 할 데이터가 너무 많다면 차라리 테이블 전체를 순차적으로 읽는 편이 더 저렴할 수 있으며, 옵티마이저는 늘 이 비용을 계산해 실행 계획을 결정한다. (B+Tree 구조는 [B+Tree 인덱스와 복합 인덱스 구조](/backend/b-plus-tree-and-composite-index/) 참고)

---

## 1. `EXPLAIN` 출력 결과와 핵심 컬럼 읽는 법

다음과 같은 `users` 테이블과 `status` 단일 인덱스가 있다고 가정해 보자.

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    status VARCHAR(20),
    age INT
);

CREATE INDEX idx_users_status ON users(status);
```

조회 쿼리 앞에 `EXPLAIN`을 붙여 실행하면 접근하는 테이블 단위로 한 줄씩 실행 계획이 출력된다.

```sql
EXPLAIN
SELECT *
FROM users
WHERE status = 'ACTIVE';
```

| id | select_type | table | type | possible_keys | key | rows | filtered | Extra |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | SIMPLE | users | ref | idx_users_status | idx_users_status | 500 | 100.00 | Using index condition |

각 컬럼이 의미하는 바와 핵심 확인 포인트는 다음과 같다.

| 컬럼명 | 의미 | 핵심 확인 포인트 |
| --- | --- | --- |
| `id` | 실행 단계 번호 | 숫자가 같으면 위에서 아래 순서로 조인 실행, 숫자가 클수록 먼저 실행되는 서브쿼리·파생 단위 |
| `select_type` | `SELECT` 유형 | `SIMPLE`(단순 쿼리), `PRIMARY`(외부 쿼리), `SUBQUERY`, `DERIVED`(FROM 절 인라인 뷰) 등 |
| `table` | 대상 테이블명 | `<derived2>`처럼 표시되면 `id = 2` 단계에서 만들어진 임시 파생 테이블을 의미 |
| **`type`** | **접근 방식 (가장 중요)** | 원하는 행을 어떤 방식으로 찾는지 나타냄 (`const`, `ref`, `range`, `index`, `ALL` 등) |
| `possible_keys` | 후보 인덱스 목록 | 후보는 있는데 `key`가 `NULL`이라면 조건절 가공이나 손익분기점 초과 여부 점검 필요 |
| **`key`** | **실제 선택된 인덱스** | `NULL`이면 인덱스를 전혀 사용하지 못했다는 신호 |
| `rows` | 예상 스캔 행 수 | 통계 정보 기반 추정치이며 작을수록 유리함 |
| `filtered` | 조건 필터링 생존 비율(%) | 엔진에서 읽은 `rows` 중 `WHERE` 조건에 남는 비율. 극단적으로 낮다면 복합 인덱스 순서 재검토 필요 ([인덱스 Seek vs Filter 차이](/backend/composite-index-hierarchical-sorting-and-seek-vs-filter/) 참고) |
| **`Extra`** | **추가 동작 힌트** | `Using index`(긍정 신호) vs `Using filesort`, `Using temporary`(튜닝 신호) |

---

## 2. 쿼리 성능의 척도: `type` 컬럼 판별법

`EXPLAIN`에서 가장 먼저 눈이 가야 할 곳은 **`type`** 컬럼이다. 성능이 우수한 순서부터 나열하면 다음과 같다.

```text
system → const → eq_ref → ref → range  |  → index → ALL
        [양호 구간: 인덱스 탐색 활용]       |  [위험 구간: 풀 스캔]
```

일반적으로 **`range` 단계까지는 인덱스를 목적에 맞게 활용하는 양호한 상태**로 판단하며, **`index`와 `ALL`은 데이터가 쌓일수록 슬로우 쿼리와 장애로 직결되므로 우선 튜닝 대상**이 된다.

![MySQL EXPLAIN type 컬럼 접근 방식 성능 스펙트럼](/images/mysql-explain-type-spectrum-ko.jpg)

### 1) `system` 및 `const` (최상: 상수 수준 단건 조회)

- **발생 조건**: `Primary Key` 또는 `Unique Index`의 모든 컬럼을 동등 조건(`=`)으로 조회해 **결과가 최대 1건임이 보장**될 때 나타난다. (`system`은 테이블 전체 행이 0~1건뿐인 특수한 경우다.)
- **동작 원리**: 옵티마이저가 쿼리 최적화 단계에서 해당 행을 미리 읽어 <strong>상수(Constant)</strong>처럼 치환해 버리므로 탐색 비용이 사실상 거의 들지 않는다.

```sql
-- id가 PK이므로 최대 1건만 즉시 조회 -> type: const
SELECT * FROM users WHERE id = 100;
```

### 2) `eq_ref` (조인 시 최상: 1:1 단건 매칭)

- **발생 조건**: 여러 테이블을 조인할 때, 선행 테이블에서 읽은 값을 받아 **후행 테이블의 `PK` 또는 `Unique NOT NULL` 인덱스를 동등 조건(`=`)으로 연결**할 때 후행 테이블에 나타난다.
- **동작 원리**: 선행 행 1건당 후행 테이블에서 정확히 최대 1건만 찾아내므로, 조인 연산에서 나올 수 있는 가장 이상적인 접근 방식이다.

```sql
-- 후행 테이블 users의 type: eq_ref
SELECT o.id, u.name
FROM orders o
JOIN users u ON o.user_id = u.id;
```

### 3) `ref` (양호: 1:N 동등 조건 조회)

- **발생 조건**: 중복이 허용되는 **일반 보조 인덱스를 동등 조건(`=`)으로 조회**하거나, 복합 인덱스의 선두 컬럼 일부만 동등 조건으로 매칭할 때 발생한다.
- **동작 원리**: 인덱스 B+Tree를 타고 시작 지점을 찾은 뒤 일치하는 여러 건의 행을 연속해서 읽어 온다. 컬럼의 카디널리티(식별도)가 높을수록 매우 빠르게 동작한다.

```sql
-- idx_orders_status 일반 인덱스를 동등 조건으로 탐색 -> type: ref
SELECT * FROM orders WHERE status = 'PAID';
```

### 4) `range` (양호: 인덱스 범위 스캔)

- **발생 조건**: 인덱스를 활용해 **특정 구간의 데이터**를 읽을 때 나타난다. 주로 `<`, `>`, `<=`, `>=`, `BETWEEN`, `IN`, 전방 일치 `LIKE 'abc%'` 연산에서 발생한다.
- **주의할 점 (손익분기점)**: `range` 스캔은 인덱스 리프 노드를 따라가면서 건건이 실제 데이터 페이지(클러스터드 인덱스)를 랜덤 I/O로 찾아간다. 이 때문에 **조회 대상이 전체 테이블 행의 약 20~25%를 넘어가면**, 옵티마이저는 랜덤 I/O를 반복하는 것보다 테이블 전체를 순차 I/O(Sequential I/O)로 한 번에 읽는 편이 더 저렴하다고 판단해 스스로 `range`를 포기하고 `ALL`로 실행 계획을 바꾸기도 한다.

### 5) `index` (위험: 인덱스 풀 스캔)

- **발생 조건**: 인덱스를 사용하긴 하지만, **인덱스 트리의 처음부터 끝까지 리프 노드 전체를 다 훑는(Index Full Scan)** 방식이다.
- **왜 위험한가?**: 이름에 `index`가 들어 있어 인덱스를 잘 탄 것으로 착각하기 쉽지만 본질은 **풀 스캔**이다. 복합 인덱스의 선두 컬럼을 조건절에서 빼먹고 뒤쪽 컬럼으로만 검색하거나, 별도 조건 없이 인덱스 전체를 읽어야 할 때 주로 나타난다. 테이블 본체보다 인덱스 크기가 작아 `ALL`보다는 약간 나을 뿐, 데이터가 수백만 건으로 늘어나면 똑같이 심각한 지연을 일으킨다.

### 6) `ALL` (매우 위험: 테이블 풀 스캔)

- **발생 조건**: 활용할 수 있는 인덱스가 없거나 옵티마이저가 인덱스를 포기해, InnoDB 스토리지 엔진이 **테이블의 모든 데이터 페이지를 처음부터 끝까지 전수 조사**하는 방식이다.
- **대응 방향**: 데이터가 수백 건 이하인 작은 코드성 테이블이 아니라면, 적절한 인덱스를 추가하거나 인덱스를 무력화하는 조건절(`WHERE YEAR(created_at) = 2026` 같은 컬럼 가공, 문자열-숫자 묵시적 형변환, `%keyword` 후방 일치 등)을 반드시 수정해야 한다.

### `index` vs `ALL` 차이 요약

| 구분 | `index` (인덱스 풀 스캔) | `ALL` (테이블 풀 스캔) |
| --- | --- | --- |
| **읽는 대상** | 보조 인덱스 트리 전체 | 테이블 데이터 페이지(클러스터드 인덱스) 전체 |
| **스캔 방식** | 인덱스 처음부터 끝까지 전체 순회 | 테이블 처음부터 끝까지 전체 순회 |
| **상대적으로 유리할 때** | 쿼리에 필요한 모든 컬럼이 인덱스에 포함된 경우 | 조회 비율이 매우 높아 순차 테이블 읽기가 더 저렴한 경우 |
| **튜닝 필요성** | 대용량 테이블에서는 풀 스캔과 동일하게 위험 | 운영 대용량 쿼리에서 최우선 제거 대상 |

---

## 3. `Extra` 컬럼에서 반드시 확인해야 할 3가지 신호

`type`이 `ref`나 `range`로 양호하게 나왔더라도 안심하기는 이르다. **`Extra` 컬럼에 정렬이나 내부 임시 테이블 생성이 찍히면 쿼리 응답 시간이 급격히 느려지기 때문**이다.

### 1) `Using index` (긍정 신호: 커버링 인덱스)

- `SELECT`, `WHERE`, `ORDER BY`에 필요한 모든 컬럼이 선택한 인덱스 안에 이미 다 들어 있어, **실제 테이블 데이터 페이지에 전혀 접근하지 않고 인덱스만으로 결과를 즉시 반환**했다는 뜻이다.
- 랜덤 디스크 I/O가 완전히 제거되므로 조회 및 페이징 최적화에서 가장 강력한 기법이다. (상세 원리와 적용법은 [커버링 인덱스(Covering Index)와 JPA 프로젝션 최적화](/backend/covering-index-and-jpa-projection/) 참고)

### 2) `Using filesort` (위험 신호: 인덱스 미사용 별도 정렬)

- 이름에 `file`이 들어가지만 무조건 디스크 파일을 쓴다는 뜻은 아니고, **인덱스의 정렬 순서를 그대로 활용하지 못해 MySQL 엔진이 소트 버퍼(Sort Buffer)에서 별도 정렬 작업을 수행했다**는 신호다.
- 정렬 대상 건수가 많으면 메모리 버퍼를 넘쳐 디스크 병합 정렬까지 이어지므로, `WHERE` 조건과 `ORDER BY` 순서를 아우르는 복합 인덱스 설계를 검토해야 한다.

### 3) `Using temporary` (매우 위험: 내부 임시 테이블 생성)

- 중간 결과를 담아 두기 위해 MySQL 내부에 <strong>임시 테이블(Temporary Table)</strong>을 만들었다는 신호다.
- 인덱스를 활용하지 못하는 `GROUP BY`, `DISTINCT`, `UNION`, 혹은 조인 시 서로 다른 테이블 컬럼으로 그룹화와 정렬을 섞어 쓸 때 자주 발생한다.
- 처음에는 메모리에 임시 테이블을 만들지만, 결과 크기가 한도를 넘거나 `TEXT`/`BLOB` 같은 대용량 컬럼이 포함되면 디스크 기반 임시 테이블로 처리되어 큰 I/O와 CPU 부하를 유발한다.

---

## 4. `EXPLAIN` vs `EXPLAIN ANALYZE`: 예측과 실측의 간극 메우기

기존 `EXPLAIN`에는 한 가지 근본적인 한계가 있다. **쿼리를 실제로 실행해 보지 않고 샘플링된 테이블 통계 정보(`innodb_stats`)만으로 추측한 계획**이라는 점이다.

특정 상태값에 데이터가 몰려 있거나(Data Skew) 대량 변경 직후 통계가 갱신되지 않았다면, `EXPLAIN`에서는 `rows: 10`으로 예측했지만 실제로는 `50만 건`을 읽고 있는 일이 벌어질 수 있다. MySQL 8.0부터 도입된 <strong>`EXPLAIN ANALYZE`</strong>는 쿼리를 직접 실행해 단계별 예측치와 실측치를 나란히 보여 줌으로써 이 간극을 해결한다.

![EXPLAIN 예측 계획과 EXPLAIN ANALYZE 실측 분석 및 슬로우 쿼리 진단 흐름](/images/mysql-explain-vs-analyze-ko.jpg)

```sql
EXPLAIN ANALYZE
SELECT u.name, COUNT(o.id)
FROM users u
JOIN orders o ON u.id = o.user_id
WHERE u.status = 'ACTIVE'
GROUP BY u.id;
```

실행 결과는 안쪽(들여쓰기가 깊은 곳)부터 바깥쪽 순서로 읽는 트리 형태로 출력된다.

```text
-> Nested loop inner join
   (cost=450.2 rows=1200)
   (actual time=0.15..98.2 rows=45000 loops=1)

    -> Filter: (u.status = 'ACTIVE')
       (cost=120.0 rows=300)
       (actual time=0.08..12.4 rows=1500 loops=1)

        -> Table scan on u
           (cost=120.0 rows=3000)
           (actual time=0.05..8.1 rows=3000 loops=1)

    -> Index lookup on o using idx_user_id
       (cost=0.8 rows=4)
       (actual time=0.04..0.05 rows=30 loops=1500)
```

위 결과에서 대조해 보아야 할 핵심 지표는 네 가지다.

| 항목 | 구분 | 의미 |
| --- | --- | --- |
| `cost` | 예측치 | 옵티마이저가 통계로 추정한 상대적 실행 비용 |
| 첫 번째 `rows` | 예측치 | 옵티마이저가 예상한 반환 행 수 (위 예시 조인 결과 `1200`건 예상) |
| `actual time=A..B` | **실측치** | `A`는 첫 번째 행을 반환하기까지 걸린 시간(ms), `B`는 마지막 행까지 완료한 총시간(ms) |
| 두 번째 `rows` / `loops` | **실측치** | 1회 실행당 실제 평균 반환 행 수와 **해당 단계가 반복 실행된 횟수(`loops`)** |

위 예시를 보면 후행 테이블 `orders`의 단건 인덱스 조회 자체는 `0.05ms`로 빨라 보이지만, 선행 단계에서 `1500`건이 넘어오면서 **`loops=1500`번 반복 실행**되어 실제 조인 결과는 예측(`1200`건)보다 훨씬 큰 `45000`건(`30 × 1500`)으로 불어나고 전체 시간이 `98.2ms`까지 늘어난 원인을 정확히 집어낼 수 있다.

> **`EXPLAIN ANALYZE` 사용 시 주의점**
> 단순 예측만 하는 `EXPLAIN`과 달리 `EXPLAIN ANALYZE`는 **쿼리를 실제로 끝까지 실행**하며 측정한다. 따라서 수십 초가 걸리는 무거운 쿼리를 운영 DB에서 그대로 실행하면 부하를 줄 수 있고, 지원되는 `UPDATE`나 `DELETE` 같은 데이터 변경 쿼리에 무심코 실행하면 실제 데이터가 수정·삭제되므로 반드시 검증 환경이나 트랜잭션 롤백 환경에서 실행해야 한다.

---

## 5. 요약: 슬로우 쿼리 진단 3단계 흐름

운영 환경에서 느린 쿼리를 튜닝할 때는 다음 세 단계 순서로 접근하면 가장 빠르고 정확하다.

1. **`EXPLAIN`으로 위험 신호 1차 필터링**: `type`에 `ALL`이나 `index`가 떠 있는지, `key`가 `NULL`인지, `Extra`에 `Using filesort`나 `Using temporary`가 찍혀 있는지 먼저 확인한다.
2. **인덱스 및 조건절 튜닝**: 조건절의 컬럼 가공을 제거하고, 카디널리티와 정렬·그룹화 순서를 고려해 복합 인덱스의 선두 컬럼 순서를 설계하거나 커버링 인덱스를 적용한다.
3. **`EXPLAIN ANALYZE`로 실측 검증**: 예측 `rows`만 믿고 끝내지 말고, 실제로 `actual time`과 조인 반복 횟수(`loops`)가 의도한 대로 줄어들었는지 최종 검증한다.
