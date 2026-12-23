[프로젝트 목록](../../README.md#프로젝트에서-고민한-질문들)　/　05　플랜두씨 다이어리 · 인증과 권한

# 로그아웃했는데 토큰이 아직 유효하다면?

> 쿠키를 빼고 401을 받으면 로그인이 필요하다는 사실만 확인할 수 있습니다. 저는 로그아웃 직전까지 쓰던 쿠키를 다시 보낸 시험 기록을 비교했습니다. 같은 요청이 200에서 401로 바뀌었습니다.

**내가 확인한 범위**　인증 API와 화면, 세션 처리 구현, 자동 시험과 증거 수집에는 AI를 활용했습니다. 저는 운영 기록과 계산 결과, 테스트 결과를 대조했습니다. 아래 설명은 [역할 기록](https://github.com/myeongjundev/t07-plando-see-diary/blob/80301455b2463520dd010759a83c12139bb4b539/docs/T07-AUTH-GUIDE.md?plain=1#L114-L123)과 코드에 근거합니다.

## 요청 한 건의 세 가지 검사

| 질문 | 확인하는 곳 | 통과하지 못하면 |
|---|---|---|
| 발급한 토큰이 맞고 만료되지 않았나? | `auth/guards.py`에서 쿠키를 읽고 토큰 검증 | 인증 실패 |
| 로그아웃하지 않았고 세션 소유자가 맞나? | `services/sessions.py`에서 상태 조회 후 소유자 대조 | 인증 실패 |
| 이 계획이 내 것인가? | `services/ownership.py`에서 계획 ID와 소유자 조건을 함께 적용 | 다른 계정의 계획 조회는 404 |

첫 두 단계는 **누구인지 확인하는 인증**, 마지막은 **그 자료에 접근할 수 있는지 판단하는 인가**입니다.

## 질문으로 돌아보기

<details>
<summary><strong>1. JWT 서명이 맞는데 왜 DB까지 읽나요?</strong></summary>

로그아웃해도 이미 발급한 토큰의 만료 시각은 바뀌지 않습니다. 이 프로젝트는 토큰의 세션 ID로 PostgreSQL의 행을 읽습니다. 세션이 폐기됐거나 만료됐으면 거절하고, 토큰 사용자와 세션 소유자도 대조합니다.

**서버 세션 하나만 쓰면 더 간단하지 않나요?**

그 방법도 가능합니다. 이 과제에서는 짧은 수명의 접근 토큰 검증과 갱신 토큰 교체를 함께 학습했습니다. 로그아웃을 즉시 반영할 수 있지만 보호된 요청마다 세션을 조회하는 비용이 듭니다.

[검토한 대안](https://github.com/myeongjundev/t07-plando-see-diary/blob/80301455b2463520dd010759a83c12139bb4b539/docs/T07-AUTH-GUIDE.md?plain=1#L45-L57) · [인증 검사](https://github.com/myeongjundev/t07-plando-see-diary/blob/80301455b2463520dd010759a83c12139bb4b539/backend/app/auth/guards.py#L36-L53) · [세션 조회](https://github.com/myeongjundev/t07-plando-see-diary/blob/80301455b2463520dd010759a83c12139bb4b539/backend/app/services/sessions.py#L262-L284)

</details>

<details>
<summary><strong>2. 로그아웃 버튼을 눌렀을 때 서버에서는 무엇이 바뀌나요?</strong></summary>

로그아웃 API는 현재 세션을 찾고 폐기 시각과 사유를 저장한 뒤 브라우저 쿠키를 지우는 응답을 보냅니다. 서버에 폐기 기록이 남기 때문에 이전 쿠키를 다시 보내도 세션 검사에서 막힙니다.

**같은 세션을 두 번 폐기하면 처음 기록이 덮이나요?**

저장 쿼리는 세션 ID가 같고 폐기 시각이 비어 있을 때만 갱신합니다. 이미 폐기된 행이라면 갱신 대상이 없습니다. 이 조건과 HTTP 로그아웃 요청 두 번의 응답 코드는 구분해서 봅니다.

[로그아웃 API](https://github.com/myeongjundev/t07-plando-see-diary/blob/80301455b2463520dd010759a83c12139bb4b539/backend/app/api/auth.py#L256-L279) · [조건부 갱신](https://github.com/myeongjundev/t07-plando-see-diary/blob/80301455b2463520dd010759a83c12139bb4b539/backend/app/services/sessions.py#L299-L319)

</details>

<details>
<summary><strong>3. 401 한 번이면 왜 로그아웃 검증이 부족한가요?</strong></summary>

쿠키 없이 보낸 요청은 세션을 폐기하지 않았어도 거절됩니다. 비교 기록에서는 같은 주소의 `GET /api/auth/me`를 로그아웃 전에 먼저 호출해 200을 확인했습니다. 로그아웃 후 저장해 둔 쿠키를 복원해 다시 보내자 401을 받았습니다.

**그사이에 토큰이 만료됐을 수도 있지 않나요?**

시험 기록에 접근 토큰의 서명이 유효하고 만료 시간이 남았다고 적혀 있습니다. 이 조건을 고정해야 쿠키 누락이나 시간 만료와 세션 폐기를 구분할 수 있습니다.

[처음 놓친 조건](https://github.com/myeongjundev/t07-plando-see-diary/blob/80301455b2463520dd010759a83c12139bb4b539/docs/T07-AUTH-GUIDE.md?plain=1#L133-L136) · [전후 요청 비교](https://github.com/myeongjundev/t07-plando-see-diary/blob/80301455b2463520dd010759a83c12139bb4b539/docs/T07-EVIDENCE/03-logout-replay-blocked.md?plain=1#L52-L75)

</details>

<details>
<summary><strong>4. 다른 사람의 할 일 ID를 알면 내 계정에서도 열 수 있나요?</strong></summary>

계획 조회에는 로그인한 사용자의 ID가 조건으로 들어갑니다. 할 일은 상위 계획과 연결한 뒤 그 계획의 소유자를 확인합니다. 계정 두 개로 서로의 계획을 읽고 수정하거나 할 일을 삭제하는 시험에서 모두 404가 기록됐습니다.

**삭제 요청이 415로 끝나도 접근을 막은 것 아닌가요?**

415는 요청 형식에서 거절될 수 있습니다. 소유권 검사를 확인하려면 먼저 올바른 형식으로 보내야 합니다. 여기서는 JSON과 CSRF 헤더를 갖춘 요청으로 바꿔 다른 계정의 자료를 대상으로 다시 확인했습니다.

[소유자 조건](https://github.com/myeongjundev/t07-plando-see-diary/blob/80301455b2463520dd010759a83c12139bb4b539/backend/app/services/ownership.py#L49-L75) · [계정별 결과](https://github.com/myeongjundev/t07-plando-see-diary/blob/80301455b2463520dd010759a83c12139bb4b539/docs/T07-AUTH-GUIDE.md?plain=1#L98-L106) · [두 계정의 시험](https://github.com/myeongjundev/t07-plando-see-diary/blob/80301455b2463520dd010759a83c12139bb4b539/docs/T07-EVIDENCE/08-cross-user-access-blocked.md)

</details>

## 검증 범위

인증 응답은 합성 계정으로 진행한 로컬 시험 기록입니다. 운영 브라우저와 DB 경합 상황까지 검증한 결과로 확대하지 않았습니다. 비밀번호 재설정과 이메일 소유 확인도 남아 있습니다. [확인하지 못한 범위](https://github.com/myeongjundev/t07-plando-see-diary/blob/80301455b2463520dd010759a83c12139bb4b539/docs/T07-AUTH-GUIDE.md?plain=1#L125-L136)

---

[프로젝트 목록](../../README.md#프로젝트에서-고민한-질문들)　·　[다음 글 → ExplainSOC](../explainsoc/README.md)
