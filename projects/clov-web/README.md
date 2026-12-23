[프로젝트 목록](../../README.md#프로젝트에서-고민한-질문들)　/　04　CLOV 프론트엔드 · React와 배포

# 초대 버튼을 누르면 언제 서버에 신청이 갈까?

> 초대 코드 입력란이 작고 눈에 띄지 않는다는 피드백을 받았습니다. 처음 들어온 사람에게 ‘방 만들기’와 ‘초대 코드로 입장’을 나란히 보여 주고, 코드를 확인한 뒤 직접 신청하도록 기존 화면을 연결했습니다.

**내가 맡은 변경**　팀에서 [방 목록과 모바일 화면 PR #344](https://github.com/Pickeslog/clov-web/pull/344)와 [웹 컨테이너 배포 PR #161](https://github.com/Pickeslog/clov-web/pull/161)을 작성하고 병합했습니다. 두 변경 모두 Claude가 공동 작성자로 기록돼 있습니다. 가입 신청 화면과 API는 기존 코드를 재사용했습니다.

## 같은 화면 전환처럼 보이는 세 순간

| 사용자가 한 일 | 브라우저에서 일어나는 일 | 가입 신청은? |
|---|---|---|
| 빈 방 목록에서 ‘초대 코드로 입장’ 클릭 | `/join`으로 이동 | 아직 보내지 않음 |
| 코드 입력 또는 초대 링크 열기 | 입력값을 React 상태에 보관 | 아직 보내지 않음 |
| ‘가입 신청하기’ 클릭 | 공백을 검사하고 코드를 정리해 POST 요청 | 성공하면 승인 대기 |

목록 위쪽의 **입력란 옆 ‘입장’ 버튼**은 코드가 이미 있으므로 해당 화면에서 바로 신청할 수 있습니다. 버튼 이름만 보고 시점을 단정하지 않고 [목록의 처리 함수](https://github.com/Pickeslog/clov-web/blob/90a919a23fc1d39db767a971607459cb44da2487/src/pages/rooms/RoomList/RoomList.jsx#L176-L191)와 [전용 화면의 제출 함수](https://github.com/Pickeslog/clov-web/blob/90a919a23fc1d39db767a971607459cb44da2487/src/pages/rooms/JoinRoom/JoinRoom.jsx#L13-L40)를 구분합니다.

## 코드에서 화면과 요청을 구분하는 두 줄

```jsx
onChange={(event) => setInviteCode(event.target.value)}
```

입력할 때마다 화면이 기억하는 값이 바뀝니다. 아래 함수는 제출할 때 실행하며, 여기서 서버에 보낼 데이터를 만듭니다.

```jsx
mutationFn: () => requestJoin({ inviteCode: inviteCode.trim().toUpperCase() }),
```

두 줄은 같은 `JoinRoom.jsx`에서 각각 가져왔습니다. 입력과 전송을 분리해 두면 코드를 고치는 동안 신청이 생기지 않습니다.

## 질문으로 돌아보기

<details>
<summary><strong>1. 코드 입력칸만 키우면 되지 않았나요?</strong></summary>

방이 하나도 없는 사람에게 가장 큰 글씨로 방 만들기를 안내하고 있었습니다. 친구가 코드를 보냈다면 먼저 필요한 건 코드를 쓸 곳입니다. 기존 전용 화면으로 가는 버튼을 방 만들기 옆에 두고, 정렬과 편집은 사용할 방이 생긴 뒤에 보이게 했습니다.

**즐겨찾기에 방이 하나도 없으면 똑같은 화면이 나오나요?**

조회가 성공한 뒤 원본 목록이 비었는지 먼저 봅니다. 실제 방은 있는데 필터를 거친 목록만 비었다면 즐겨찾기 안내를 보여 줍니다. 로딩 중에도 신규 사용자로 잘못 판단하지 않도록 구분합니다.

[원본 목록과 필터 결과](https://github.com/Pickeslog/clov-web/blob/90a919a23fc1d39db767a971607459cb44da2487/src/pages/rooms/RoomList/RoomList.jsx#L146-L166) · [화면 분기](https://github.com/Pickeslog/clov-web/blob/90a919a23fc1d39db767a971607459cb44da2487/src/pages/rooms/RoomList/RoomList.jsx#L325-L362)

</details>

<details>
<summary><strong>2. 브라우저에서 POST가 나가는 순간을 어떻게 확인할 수 있나요?</strong></summary>

개발자 도구의 Network에서 `invites/accept`를 찾습니다. 빈 목록의 버튼을 눌렀을 때와 입력 후 제출할 때를 나눠 봅니다. 페이지 이동으로 다른 요청이 생길 수 있으니 가입 신청의 메서드와 경로를 함께 봅니다.

**왜 API 코드에는 /api/v1이 보이지 않나요?**

`requestJoin`은 `/invites/accept`를 호출합니다. 공통 클라이언트의 기본 주소에 `/api/v1`이 포함되면 두 경로가 합쳐집니다. 배포 환경 변수로 주소를 바꿀 수 있어 실제 요청 URL도 같이 확인합니다.

[공통 클라이언트](https://github.com/Pickeslog/clov-web/blob/90a919a23fc1d39db767a971607459cb44da2487/src/api/client.js#L1-L10) · [API 함수](https://github.com/Pickeslog/clov-web/blob/90a919a23fc1d39db767a971607459cb44da2487/src/api/invite.js#L3-L10) · [서버의 신청과 승인](../clov-api/README.md)

</details>

<details>
<summary><strong>3. 공유 링크를 열면 바로 신청하면 더 편하지 않나요?</strong></summary>

링크를 미리 보거나 잘못 눌렀을 때도 가입 신청이 남을 수 있습니다. 기존 화면은 링크의 코드를 입력칸에만 채웁니다. 제출하면 앞뒤 공백을 없애고 대문자로 맞춰 보냅니다.

**빈 값이나 연속 클릭은요?**

공백뿐이면 안내를 띄우고 제출 함수 호출을 멈춥니다. 요청 중에는 버튼을 비활성화합니다. 다른 창에서도 요청할 수 있으므로 이 처리만으로 서버 중복 방지까지 보장할 수는 없습니다.

[링크 입력과 제출](https://github.com/Pickeslog/clov-web/blob/90a919a23fc1d39db767a971607459cb44da2487/src/pages/rooms/JoinRoom/JoinRoom.jsx#L11-L40) · [요청 중 버튼 상태](https://github.com/Pickeslog/clov-web/blob/90a919a23fc1d39db767a971607459cb44da2487/src/pages/rooms/JoinRoom/JoinRoom.jsx#L69-L79)

</details>

<details>
<summary><strong>4. 화면 안에서는 열리는 /login이 새로고침하면 왜 404였나요?</strong></summary>

앱이 이미 열려 있으면 React 라우터가 화면을 바꿉니다. 주소를 직접 열면 먼저 웹 서버에 `/login` 문서를 요청합니다. 컨테이너의 Nginx가 그 이름의 파일을 찾지 못해서 React가 실행되기 전에 404가 났습니다.

**모든 404에 index.html을 돌려주면 되나요?**

없는 자바스크립트 파일에 HTML을 보내면 파일 누락이 200에 가려집니다. `/assets/`는 따로 처리하고 나머지 경로에서는 파일과 디렉터리를 찾지 못하면 `index.html`을 반환하도록 했습니다. 이 구성에서 API와 OAuth 프록시는 앞단이 맡습니다.

[컨테이너 Nginx](https://github.com/Pickeslog/clov-web/blob/552b0ce73888810d340b5315e1559885c5cd7b33/nginx.conf#L1-L32) · [이미지에 설정 복사](https://github.com/Pickeslog/clov-web/blob/552b0ce73888810d340b5315e1559885c5cd7b33/Dockerfile#L14-L18) · [React 라우터](https://github.com/Pickeslog/clov-web/blob/552b0ce73888810d340b5315e1559885c5cd7b33/src/router.jsx#L14-L26)

</details>

## 검증 범위

목록 PR에는 375px 화면의 방 0개·5개와 즐겨찾기 0건을 구분한 검증이 남아 있습니다. 배포 PR에서는 웹 컨테이너를 다시 빌드해 `/login`이 404에서 200으로 바뀌고 `/assets/nope.js`는 404로 남은 것을 확인했습니다. HTML 200만으로 로그인 성공이나 API 작동까지 알 수는 없습니다. 두 PR은 서로 다른 시점의 기록입니다.

---

[프로젝트 목록](../../README.md#프로젝트에서-고민한-질문들)　·　[다음 글 → 플랜두씨 다이어리](../plando-see/README.md)
