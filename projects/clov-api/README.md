[프로젝트 목록](../../README.md#프로젝트에서-고민한-질문들)　/　03　CLOV 백엔드 · DB와 트랜잭션

# 초대 코드는 하나인데 가입 신청은 왜 두 건일까?

> 한 방에서 같이 쓸 코드와 사람마다 따로 처리할 신청은 저장 기준이 다릅니다. 코드를 다시 발급해도 한 행만 남기고, 두 사람이 같은 코드로 신청하면 두 건이 승인 대기 상태로 남도록 했습니다.

**내가 맡은 변경**　팀에서 [초대 코드 재발급 방식과 통합 테스트를 바꾼 PR #55](https://github.com/Pickeslog/clov-api/pull/55)를 작성하고 병합했습니다. [병합 커밋](https://github.com/Pickeslog/clov-api/commit/51665b8a8457de0608424923e5c08e9a02d97ee4)에는 Claude가 공동 작성자로 기록돼 있습니다. 아래 승인 처리와 동시성 제어는 같은 시점의 팀 코드를 읽고 정리한 내용입니다.

## 한 방에 두 친구가 들어오는 과정

| 순서 | 서버에서 하는 일 | DB에 남는 것 |
|---|---|---|
| 1. 방 멤버가 코드 발급 | 멤버 여부를 확인하고 코드와 만료 시각을 저장 | `room_invites` 한 행 |
| 2. 같은 방에서 재발급 | 같은 행의 코드와 유효 기간 등을 갱신 | 여전히 한 행 |
| 3. 두 친구가 새 코드로 각각 신청 | 코드 유효성을 확인하고 신청자별로 저장 | `room_join_requests` 두 행, 둘 다 `PENDING` |
| 4. 기존 멤버가 한 건 승인 | 신청 상태를 바꾸고 해당 사용자를 멤버로 등록하거나 복귀 처리 | 승인받은 친구만 참여 |

1~3단계는 [재발급과 복수 신청 테스트](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/test/java/com/korit/clovapi/domain/invite/InviteIntegrationTest.java#L215-L248)를 한 흐름으로 묶은 예입니다. 4단계는 [승인 메서드](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/main/java/com/korit/clovapi/domain/invite/service/InviteService.java#L125-L153)에서 확인한 동작입니다.

## DB에서 구분한 두 가지 중복

```text
friendship_rooms (방)
  ├─ room_invites        방마다 최대 한 행
  └─ room_join_requests  신청할 때마다 별도 행
```

`room_invites`에서 `room_id`의 고유 제약은 한 방에 코드 행이 여러 개 생기는 것을 막습니다. 같은 테이블의 `invite_code` 고유 제약은 서로 다른 방이 같은 코드 값을 가지는 것을 막습니다. 신청은 별도 테이블에 신청자와 상태를 기록하고, `invite_id`로 초대 행을 참조할 수 있습니다. 이 참조만으로는 재발급 전 코드 문자열을 복원할 수 없습니다.

## 요청 하나를 따라 읽는 순서

- **Controller**　[InviteController](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/main/java/com/korit/clovapi/domain/invite/controller/InviteController.java#L32-L64)는 URL과 입력을 받고 로그인한 사용자 ID를 넘깁니다. 발급 요청은 `POST /api/v1/rooms/{roomId}/invites`입니다.
- **Service**　[InviteService.create](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/main/java/com/korit/clovapi/domain/invite/service/InviteService.java#L50-L59)가 방 멤버인지 확인하고 코드와 만료 시각을 결정합니다.
- **Mapper**　[InviteMapper.xml](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/main/resources/mapper/invite/InviteMapper.xml#L17-L27)에 DB 저장 방식이 있습니다. 서비스가 저장 결과를 다시 읽어 반환하면 발급 요청에는 HTTP 201이 돌아갑니다.

## 질문으로 돌아보기

<details>
<summary><strong>1. Controller에 저장 로직까지 넣으면 더 간단하지 않나요?</strong></summary>

요청 형식이 바뀌는 일과 초대 규칙이 바뀌는 일은 따로 생깁니다. 예를 들어 만료 시간을 바꾸려면 서비스부터 보고, 같은 방에서 재발급할 때 SQL이 어떻게 동작하는지 보려면 매퍼를 엽니다. HTTP 입력 처리와 두 변경을 나눠서 볼 수 있습니다.

**Controller가 받는 사용자 ID를 요청 본문에서 가져오나요?**

이 코드에서는 인증 정보의 `principal`에서 꺼냅니다. 서비스는 그 ID로 요청한 방의 활성 멤버인지 다시 확인합니다. 로그인과 방별 권한 검사는 별개입니다.

[인증 정보 전달](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/main/java/com/korit/clovapi/domain/invite/controller/InviteController.java#L54-L64) · [멤버 확인](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/main/java/com/korit/clovapi/domain/invite/service/InviteService.java#L183-L187)

</details>

<details>
<summary><strong>2. 저장하기 전에 한 번 조회하면 되는데 왜 UNIQUE까지 걸었나요?</strong></summary>

처음 발급하는 요청 두 개가 거의 동시에 들어오면 둘 다 ‘아직 없다’고 읽을 수 있습니다. 방마다 최대 한 행이라는 규칙을 DB에도 두고, `INSERT ... ON DUPLICATE KEY UPDATE`로 처음엔 추가하고 같은 방이면 갱신합니다.

**그러면 동시에 두 번 발급해도 두 코드가 다 유효한가요?**

아닙니다. 한 행을 유지하는 것과 두 요청자가 받은 코드의 유효성을 보장하는 것은 다릅니다. 뒤에 저장된 값이 앞의 코드를 대체할 수 있습니다. 초대 코드 자체에도 고유 제약이 있어 코드 충돌도 따로 살펴야 합니다. 이 PR의 재발급 테스트는 순차 호출입니다.

[테스트 DB의 두 고유 제약](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/test/resources/schema.sql#L85-L120) · [코드 생성과 중복 조회](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/main/java/com/korit/clovapi/domain/invite/service/InviteService.java#L198-L208) · [재발급 시험](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/test/java/com/korit/clovapi/domain/invite/InviteIntegrationTest.java#L215-L229) · [MySQL 저장 규칙](https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/insert-on-duplicate.html)

</details>

<details>
<summary><strong>3. 기존 DB에 중복 행이 있는데 제약부터 추가해도 되나요?</strong></summary>

중복이 남아 있으면 고유 제약을 적용할 수 없습니다. PR에 포함된 데이터 마이그레이션 스크립트는 방마다 활성 코드를 우선하고 그중 ID가 가장 큰 행을 남깁니다. 삭제될 행을 가리키는 신청의 `invite_id`를 먼저 비우고, 중복을 정리한 뒤 제약을 추가합니다.

**그 과정에서 잃는 정보는 없나요?**

신청 자체는 남지만 삭제한 코드와의 연결은 사라집니다. 사용한 코드를 발급 시점별로 추적해야 한다면 별도 이력 테이블을 고려하겠습니다. 이 절차는 저장소에 있는 SQL을 설명한 것이며 운영 DB 실행 결과까지 확인한 것은 아닙니다.

[기존 행 정리와 제약 추가](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/db/manual-migrations/2026-07-23-invite-code-per-room.sql#L19-L56)

</details>

<details>
<summary><strong>4. API 이름이 accept인데 왜 바로 방에 들어가지 못하나요?</strong></summary>

`POST /api/v1/invites/accept`는 초대받은 사람이 신청하는 단계입니다. 서버는 코드 상태·만료·기존 가입 여부를 확인하고 신청을 한 건 저장합니다. 실제 멤버 등록은 기존 멤버가 신청을 승인할 때 일어납니다.

**한 사람이 코드를 사용하면 다음 사람은 어떻게 되나요?**

첫 신청에서 코드를 사용 완료로 바꾸지 않습니다. 두 신청자가 같은 코드를 쓴 시험에서 응답이 각각 `PENDING`이고 신청 두 행과 활성 코드 한 행이 남는지 검사합니다.

[신청 저장](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/main/java/com/korit/clovapi/domain/invite/service/InviteService.java#L79-L101) · [두 신청자의 결과](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/test/java/com/korit/clovapi/domain/invite/InviteIntegrationTest.java#L231-L248) · [화면에서 신청하는 순간](../clov-web/README.md)

</details>

<details>
<summary><strong>5. 승인 메서드에 왜 @Transactional이 있나요?</strong></summary>

승인 상태만 저장되고 멤버 등록이 실패하면 화면에는 승인됐는데 방에는 들어갈 수 없는 상태가 생깁니다. 여기서는 승인, 멤버 등록 또는 복귀, 알림 저장을 한 트랜잭션으로 묶습니다.

**중간에 오류가 나면 항상 되돌아가나요?**

스프링 기본 설정에서는 런타임 예외나 Error가 트랜잭션 메서드 밖으로 전파되면 롤백합니다. 이 코드의 `DomainException`은 `RuntimeException`을 상속합니다. 예외를 내부에서 처리하거나 별도 규칙이 있으면 달라질 수 있습니다. 멤버 등록 실패는 코드를 설명하기 위한 가정입니다.

[승인 처리](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/main/java/com/korit/clovapi/domain/invite/service/InviteService.java#L125-L153) · [예외 정의](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/main/java/com/korit/clovapi/global/exception/DomainException.java#L1-L10) · [Spring 롤백 기준](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html)

</details>

<details>
<summary><strong>6. 같은 신청의 승인 버튼을 두 번 누르면 어떻게 되나요?</strong></summary>

승인 SQL은 신청 ID, 대기 상태, 읽어 둔 버전이 모두 맞을 때만 상태를 바꾸고 버전을 올립니다. 이미 처리했거나 그 사이 버전이 바뀌어서 한 행을 갱신하지 못하면 서비스가 처리를 중단합니다.

```sql
WHERE id = #{joinRequestId} AND status = 'PENDING' AND version = #{version}
```

두 요청이 버전 0을 읽었다고 가정해 보겠습니다. 첫 요청이 승인을 확정하면 상태는 `ACCEPTED`, 버전은 1이 됩니다. 뒤의 요청은 위 조건을 만족하는 행이 0개라서 같은 승인을 반복하지 못합니다. 이처럼 읽어 둔 버전을 갱신 시점에 비교하는 방식을 낙관적 잠금이라고 합니다.

**재발급과 어떤 차이가 있나요?**

발급은 같은 방의 코드 행 수를 제한합니다. 승인은 기존 신청의 상태를 한 번만 바꾸는 문제입니다. 동일 신청에 두 승인 요청을 보낸 테스트는 200 한 건과 409 한 건을 기대합니다. 이 시험이 동시 재발급이나 모든 경합을 다루지는 않습니다.

[승인 조건](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/main/resources/mapper/invite/JoinRequestMapper.xml#L49-L54) · [동시 승인 테스트](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/test/java/com/korit/clovapi/domain/invite/InviteIntegrationTest.java#L151-L167)

</details>

## 검증 범위

PR에는 로컬 컴파일과 CI 통합 테스트가 구분돼 있습니다. [CI 설정](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/.github/workflows/ci.yml)과 테스트 코드를 근거로 설명했습니다. 다음에 확인할 항목은 같은 방에 대한 동시 재발급 시 각 응답과 DB의 마지막 코드가 어떻게 달라지는지입니다.

---

[프로젝트 목록](../../README.md#프로젝트에서-고민한-질문들)　·　[다음 글 → CLOV 프론트엔드](../clov-web/README.md)
