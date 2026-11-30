---
title: "JPA 영속성 전이(CascadeType.ALL)와 고아 객체 제거(orphanRemoval = true)의 생명주기 관리 차이"
date: 2026-11-30T21:25:00+09:00
draft: false
summary: "부모 엔티티의 상태 변화를 전파하는 CascadeType.ALL과 참조가 끊어진 자식 엔티티를 삭제하는 orphanRemoval = true의 동작 차이, 컬렉션에서 자식을 제거했을 때 실제 DB 쿼리 비교, 단일 소유자 원칙 등 주의사항, 그리고 두 옵션을 함께 써서 Aggregate Root 생명주기를 관리하는 방법을 정리합니다."
categories: ["Backend"]
tags: ["JPA", "Hibernate", "CascadeType", "orphanRemoval", "DDD", "Aggregate Root", "Spring Data JPA", "Backend"]
---

## 1. 두 개념의 핵심 정의

JPA에서 자식 엔티티의 생명주기를 부모 엔티티와 함께 묶어 관리할 때 가장 자주 쓰이는 옵션이 <strong>`CascadeType.ALL`</strong>과 <strong>`orphanRemoval = true`</strong>다.

- **`CascadeType.ALL` (영속성 전이)**: **부모 엔티티의 영속성 상태 변화(저장, 수정, 삭제 등)를 자식 엔티티에게 그대로 전파**하는 기능
- **`orphanRemoval = true` (고아 객체 제거)**: **부모와의 연관관계(참조)가 끊어진 자식 엔티티를 DB에서 자동으로 삭제**하는 기능

두 옵션 모두 *"부모가 삭제될 때 자식도 함께 삭제된다"*는 공통점이 있어 자주 헷갈리지만, **컬렉션에서 자식을 제거했을 때의 동작**과 **생명주기 제어 범위**에서 결정적인 차이가 있다.

---

## 2. 영속성 전이(`CascadeType`)와 고아 객체 제거(`orphanRemoval`)

### 1) 영속성 전이 (`CascadeType`)

부모 엔티티를 저장(`persist`)하거나 삭제(`remove`)할 때 연관된 자식 엔티티에도 동일한 영속성 작업이 함께 전파된다. 주요 옵션은 다음과 같다.

- `ALL`: 아래 모든 영속성 상태 변화를 전파
- `PERSIST`: 저장 시 전파
- `REMOVE`: 삭제 시 전파
- `MERGE`: 병합(수정) 시 전파
- `REFRESH`: DB에서 다시 읽어올 때 전파
- `DETACH`: 준영속 상태로 만들 때 전파

연관된 엔티티가 단일 부모에 종속된 생명주기를 가질 때 사용하는 것이 안전하며, 다른 엔티티에서도 함께 참조되는 경우에는 신중하게 적용해야 한다.

### 2) 고아 객체 제거 (`orphanRemoval = true`)

JPA에서 부모 엔티티와 연관관계가 끊어진 자식 엔티티를 <strong>고아 객체(Orphan)</strong>라고 부르며, 이를 자동으로 삭제해 주는 기능이 `orphanRemoval = true`다. 부모 엔티티의 컬렉션(예: `List`)에서 특정 자식 엔티티를 제거하면, JPA가 이를 감지해 해당 자식을 데이터베이스에서 자동으로 `DELETE`한다.

---

## 3. `CascadeType.REMOVE` vs `orphanRemoval = true` 핵심 차이

두 기능 모두 **부모 엔티티를 삭제할 때** 자식을 함께 지운다는 점은 같지만, **부모는 유지된 채 컬렉션에서 자식과의 연결만 끊었을 때**의 동작이 완전히 다르다.

| 구분 | `CascadeType.REMOVE` | `orphanRemoval = true` |
| :--- | :--- | :--- |
| **부모 엔티티 삭제 시** | 자식 엔티티 함께 삭제 | 자식 엔티티 함께 삭제 |
| **컬렉션에서 자식 제거 시** | 연관관계만 끊어짐 (DB에 데이터 잔존) | **고아 객체로 간주하여 DB에서 자동 삭제** |

### 컬렉션에서 `.remove(file1)`을 실행했을 때 DB에서 벌어지는 일

게시글(`Post`)의 첨부파일 리스트에서 `attachments.remove(file1)`을 호출한 상황을 비교해 보자.

1. **`CascadeType.ALL` / `REMOVE`만 있을 때**:
   - 자바의 `List`에서만 `file1`이 빠질 뿐, **DB에는 `DELETE` 쿼리가 나가지 않는다.**
   - DB 테이블에 해당 첨부파일 데이터(Row)는 그대로 남아 있다. (연관관계의 주인 쪽 외래키를 `null`로 바꾸더라도 `UPDATE ... SET post_id = null`만 실행되고 데이터 자체는 DB에 남는다.)
2. **`orphanRemoval = true`가 켜져 있을 때**:
   - 자바의 `List`에서 `file1`을 빼는 순간, JPA가 이를 *"부모와 연결이 끊어진 고아 객체"*로 판단한다.
   - 트랜잭션이 커밋될 때 **`DELETE FROM attachment WHERE id = ?`** 쿼리를 자동으로 날려 **DB의 데이터(Row) 자체를 완전히 삭제**한다.

결국 컬렉션에서 자식을 뺐을 때 **DB에 `DELETE` 쿼리가 나가느냐, 안 나가느냐**가 두 옵션의 결정적인 차이다.

---

## 4. `orphanRemoval = true` 사용 시 반드시 지킬 3가지 원칙

고아 객체 자동 삭제 기능은 편리하지만, 아무 곳에나 적용하면 의도치 않게 데이터가 증발하는 장애로 이어질 수 있어 아래 세 가지를 반드시 확인해야 한다.

1. **단일 소유자 원칙**: 자식 데이터가 오직 하나의 부모 엔티티에만 속해 있을 때만 사용해야 한다.
2. **데이터 유실 위험 경계**: A와 B 두 엔티티가 함께 공유하는 자식 데이터를 A가 연결을 끊었다고 DB에서 아예 지워버리면, B까지 참조하던 데이터를 잃게 된다.
3. **설정 위치 (`@OneToMany`, `@OneToOne`)**: 부모 엔티티의 연관관계 필드 위에 옵션을 선언해 사용한다.

```java
@Entity
public class Post {

    @OneToMany(mappedBy = "post", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Attachment> attachments = new ArrayList<>();
}
```

- **`@OneToMany`**: 부모 1개에 자식 여러 개가 달릴 때 (예: 게시글 1개 - 첨부파일 여러 개)
- **`@OneToOne`**: 부모 1개에 자식 1개만 달릴 때 (예: 회원 1명 - 프로필 사진 1개)

---

## 5. 왜 두 옵션을 함께 쓸까? (완전한 생명주기 관리)

일반적으로 JPA 엔티티는 `EntityManager.persist()`로 스스로 저장되고 `remove()`로 삭제된다. 하지만 **`CascadeType.ALL`과 `orphanRemoval = true`를 함께 설정하면, 자식 엔티티 전용 `Repository` 없이도 부모 엔티티를 통해 자식의 생성·수정·삭제 전 과정을 완벽하게 제어할 수 있다.** 이는 도메인 주도 설계(DDD)의 **Aggregate Root** 개념을 구현할 때 매우 유용하다.

게시글(`Post`, 부모)과 첨부파일(`Attachment`, 자식)을 예로 두 옵션의 역할을 비교하면 왜 함께 써야 하는지 한눈에 보인다.

| 시나리오 | `CascadeType.ALL` | `orphanRemoval = true` |
| :--- | :--- | :--- |
| **1. 생성**: 게시글에 첨부파일 추가 후 게시글 저장 | **O (자동 INSERT)** | X |
| **2. 전체 삭제**: 게시글 자체를 삭제할 때 첨부파일 삭제 | **O (자동 DELETE)** | **O (자동 DELETE)** |
| **3. 부분 삭제**: 게시글은 유지하고 첨부파일 1개만 리스트에서 제거 | X (DB에 잔존) | **O (자동 DELETE)** |

- **`CascadeType.ALL`만 쓰면**: 생성과 전체 삭제는 되지만, <strong>"게시글 수정 화면에서 첨부파일 하나만 쏙 빼고 저장"</strong>할 때 DB에서 파일 데이터가 지워지지 않고 찌꺼기로 남는다.
- **`orphanRemoval = true`만 쓰면**: 부분 삭제와 전체 삭제는 되지만, 처음에 게시글을 만들 때 첨부파일을 자동으로 저장(`PERSIST`)해 주지 못한다.

따라서 **단일 부모에 생명주기가 완전히 종속된 자식 엔티티**라면, 두 옵션을 함께 켜서 생성부터 부분 삭제, 전체 삭제까지 부모가 일관되게 책임지도록 설계하는 것이 정석이다.
