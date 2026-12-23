![Myeongjun Kim · Network Engineering | 부산 광안대교의 케이블을 따라 이어지는 네트워크 노드](./assets/busan-network.svg)

## 김명준 · 부산 신입 네트워크 엔지니어 / 풀스택 개발자

패킷과 웹 응답을 대조해 장애 구간을 찾습니다. 네트워크 보안·인프라 운영에도 관심이 있습니다.<br>
CLOV에서는 4인 팀을 이끌며 React로 화면을, Java와 Spring Boot로 API를 개발했습니다.

**[포트폴리오](https://myeongjundev.github.io/about/)** · **[이력서](https://myeongjundev.github.io/about/resume.html)** · **[영문 이력서](https://myeongjundev.github.io/about/resume-en.html)** · **[프로젝트 설계 노트](#프로젝트에서-고민한-질문들)**

SKT ALEPH 네트워크 보안 과정 수료 · 2026년 11월

### 해담시청 · 방화벽 장애 진단과 차단 해제 검증

- **팀 프로젝트**에서 4인 팀을 이끌며 pfSense·OpenVPN 실습망 구성과 통합 시험을 맡았습니다. 캡처한 패킷과 방화벽 규칙을 대조해 허용 대상을 `Echo Reply`에서 `Echo Request`로 고쳤고, 해당 경로에서 **ping 4회 모두 응답**을 받았습니다. [팀 기여 기록](https://github.com/NoBugs-Aleph/aleph-soar-public/blob/adc1ba96aadd63c99e9f672a367baff28f0a0bcc/docs/member-contribution.md)
- **개인 재현 랩**에서는 두 클라이언트로 포털에 접속했습니다. 차단 대상의 요청만 시간 초과로 끝났고 정상 사용자는 HTTP 200을 받았습니다. 운영자 승인 후 차단을 해제하자 **양쪽 모두 200**을 받았습니다. [pfSense·포털 검증 결과](https://github.com/myeongjundev/haedam-soar-portfolio/blob/91806511c09af2d23d6a5dd56f1ef8b43c0c371e/docs/s10-results-20261110.md)

### NetProof · 라우팅과 접근 제어 목록(ACL) 시뮬레이션

실습 목표와 변경 범위를 정하고, Codex가 구현한 코드와 시험 결과를 검토해 병합했습니다. [과제 구현과 검토 기록](https://github.com/myeongjundev/netproof/pull/54)

[공개 데모의 첫 과제](https://netproof-vert.vercel.app/#/fix/fix-01)에서 두 설정 모두 HTTPS를 허용하고 SSH를 막습니다. 하지만 HTTPS만 허용한 설정은 **DNS와 ping까지 막습니다.**

학습용 모델의 [자동 시험](https://github.com/myeongjundev/netproof/blob/0511a3f3f363b069c920e556e20a25b2e54514c8/docs/release-v1.0.md)에는 합성 입력과 저장된 응답을 썼습니다. 실제 pfSense 장비와는 대조하지 않았습니다.

### CLOV · 웹 컨테이너에서 로그인 페이지 404 해결

팀 프로젝트에서 `/login`으로 바로 접속해도 React 화면을 불러오도록 Nginx 설정을 바꾼 PR을 작성해 병합했습니다. 컨테이너를 다시 빌드해 `/login`은 **404에서 200**으로 바뀌고, 없는 정적 파일은 404로 유지되는 것을 확인했습니다. [설정 변경과 경로별 결과](https://github.com/Pickeslog/clov-web/pull/161)

## 웹 개발과 보안 연구

<img src="work-strip.png" width="100%" alt="대표작 네 개의 실제 화면. 왼쪽부터 ExplainSOC 결론 카드, 10번 논문의 분할 방식별 성능 비교 차트, CLOV 일정 계획 화면, 플랜두씨 다이어리 로그인 화면.">

**ExplainSOC** · [웹 앱](https://myeongjundev.github.io/explainsoc/) · [저장소](https://github.com/myeongjundev/explainsoc)<br>
보안 AI 제품의 성능표에서 빠진 시험 조건을 찾아 업체에 물어볼 질문으로 바꾸는 도구입니다. 제가 앱의 범위와 화면 개선 방향을 정하고, Codex가 설계 초안과 검토를, Claude가 구현과 테스트를 맡았습니다.

**네트워크 침입 탐지 연구** · [논문 PDF](https://github.com/myeongjundev/explainsoc-research/blob/main/output/pdf/T10-research-paper.pdf) · [저장소](https://github.com/myeongjundev/explainsoc-research)<br>
CICIDS2017 데이터로 XGBoost를 평가했습니다. 무작위로 데이터를 나눴을 때 0.9979였던 Macro F1이 학습에 없던 공격 유형으로 시험하자 0.3871로 낮아졌습니다.

**CLOV · 풀스택 개발** · [프론트엔드](https://github.com/Pickeslog/clov-web) · [백엔드](https://github.com/Pickeslog/clov-api)<br>
[React 화면](https://github.com/Pickeslog/clov-web/pull/387)에는 다가오는 생일을 금색 티켓으로 표시했습니다. [Spring Boot API](https://github.com/Pickeslog/clov-api/pull/146)에는 일반 약속과 생일 약속을 구분하는 `planType` 필드를 추가했습니다.

**플랜두씨 다이어리** · [인증 설명서](https://github.com/myeongjundev/t07-plando-see-diary/blob/main/docs/T07-AUTH-GUIDE.md) · [저장소](https://github.com/myeongjundev/t07-plando-see-diary)<br>
인증 기능 구현과 자동 시험은 AI에 맡겼습니다. 저는 로그아웃 전후에 같은 쿠키로 보낸 요청과 서로 다른 계정의 자료 접근 결과를 대조했습니다.

**개인 포트폴리오 사이트** · [사이트 보기](https://myeongjundev.github.io/about/) · [소스 코드](https://github.com/myeongjundev/about)<br>
프로젝트마다 제가 맡은 일과 검증 결과를 정리했습니다. Python으로 공개할 기록을 HTML로 변환해 반응형 사이트를 만들고 GitHub Pages에 배포했습니다.

## 프로젝트에서 고민한 질문들

아래에서 프로젝트를 선택하면 제가 맡은 일과 확인한 범위를 볼 수 있습니다. 각 질문을 펼치면 답변과 꼬리 질문, 근거가 된 코드와 시험 기록이 나옵니다.

| 설계 노트 | 먼저 살펴볼 질문 |
|---|---|
| [해담시청](./projects/haedam/README.md) | ping이 돌아오면 포털도 정상일까요? |
| [NetProof](./projects/netproof/README.md) | 왜 설정을 바꾼 뒤 다른 통신까지 비교했나요? |
| [CLOV 백엔드](./projects/clov-api/README.md) | 같은 가입 신청을 동시에 승인하면 DB에는 무엇이 남을까요? |
| [CLOV 프론트엔드](./projects/clov-web/README.md) | 초대 버튼을 누르는 순간 서버에 신청이 갈까요? |
| [플랜두씨 다이어리](./projects/plando-see/README.md) | JWT가 아직 유효한데 로그아웃은 어떻게 반영할까요? |
| [ExplainSOC](./projects/explainsoc/README.md) | 오탐률이 낮아졌는데도 왜 더 많은 공격을 놓쳤을까요? |

### 해담시청 · 방화벽 차단은 풀렸는데 왜 복구가 멈췄나요?

개인 재현 랩에서 쓴 pfSense 도구의 `applied_verified` 값은 **차단이 남아 있는지**를 나타냈습니다. 차단을 풀면 `false`가 맞는데, 복구 코드는 이를 실패로 읽고 포털 차단을 풀기 전에 멈췄습니다.

수정한 코드에서는 도구가 장비를 다시 조회한 결과를 봅니다. 차단 설정·테이블 항목·규칙이 모두 사라져야 다음 단계로 넘어갑니다. 같은 티켓으로 재시도하자 포털 차단도 풀렸고, 차단 대상과 정상 사용자 모두 HTTP 200을 받았습니다.

[복구가 멈춘 기록과 재시도 결과](https://github.com/myeongjundev/haedam-soar-portfolio/blob/91806511c09af2d23d6a5dd56f1ef8b43c0c371e/docs/s10-results-20261110.md#부분-실패와-원복-재시도) · [해제 성공 조건을 바꾼 코드](https://github.com/myeongjundev/haedam-soar-portfolio/commit/d37287c215e8d964125b621fbb3a396688b4540a)

### NetProof · 44건이 달랐는데 왜 판정 엔진은 그대로 뒀나요?

Batfish와 비교한 모의 통신 1,660건은 허용·차단 결과가 모두 같았습니다. 차단된 1,511건 중 44건은 **어느 단계에서 막혔는지**만 달랐습니다.

두 도구의 결과를 비교하는 표에서 ‘다음 장비로 보내지 못함’을 ‘경로를 찾지 못함’으로 잘못 분류했습니다. Claude가 그 항목만 바꿔 보니 차이가 사라졌습니다. 저는 비교표 수정을 요청했고, Codex가 고친 뒤 두 AI의 재시험 결과에서 불일치가 0건임을 확인하고 병합했습니다.

[한 항목만 바꾼 시험](https://github.com/myeongjundev/netproof/pull/58#issuecomment-6099186098) · [수정 후 재검증](https://github.com/myeongjundev/netproof/pull/58#issuecomment-6099658532)

### CLOV · 친구 두 명을 초대할 때 왜 코드는 하나만 저장하나요?

친구들이 공유할 코드는 방마다 하나면 되지만, **가입 신청은 사람마다 따로** 남아야 합니다. 기존에는 코드를 재발급할 때마다 이전 코드가 DB에 쌓였습니다.

저는 Claude와 함께 작업한 변경을 PR로 올려 병합했습니다. 초대 코드 테이블에 `UNIQUE(room_id)` 제약을 두고 재발급할 때 같은 행을 갱신합니다. 통합 테스트에서는 재발급해도 한 행만 남는지, 두 사람이 같은 코드로 신청하면 두 건 모두 승인 대기가 되는지 확인했습니다.

[설계 변경 PR](https://github.com/Pickeslog/clov-api/pull/55) · [저장 SQL](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/main/resources/mapper/invite/InviteMapper.xml#L17-L27) · [두 경우의 통합 테스트](https://github.com/Pickeslog/clov-api/blob/51665b8a8457de0608424923e5c08e9a02d97ee4/src/test/java/com/korit/clovapi/domain/invite/InviteIntegrationTest.java#L215-L248)

### CLOV · 왜 초대 코드 입력칸만 키우지 않았나요?

입력칸이 눈에 잘 띄지 않는다는 피드백을 받고 방이 하나도 없는 계정으로 확인했습니다. 가장 큰 안내는 ‘방 만들기’였고, 이미 만든 초대 전용 화면으로 가는 버튼은 없었습니다. 그래서 두 선택지를 나란히 두었습니다.

이때 **방이 없는 경우와 즐겨찾기만 비어 있는 경우**를 구분했습니다. 필터를 적용하기 전의 방 목록을 확인해야 기존 사용자에게 신규 안내가 뜨지 않습니다.

[화면 변경과 모바일 확인](https://github.com/Pickeslog/clov-web/pull/344) · [목록을 구분하는 코드](https://github.com/Pickeslog/clov-web/blob/90a919a23fc1d39db767a971607459cb44da2487/src/pages/rooms/RoomList/RoomList.jsx#L146-L166)

### 플랜두씨 다이어리 · 로그아웃 후 401을 받고도 왜 다시 시험했나요?

처음 401을 받은 요청에는 쿠키가 없었습니다. 쿠키를 빼면 서버가 이전 세션을 폐기하지 않아도 401이 나올 수 있습니다. 그래서 AI가 수집한 기록에서 **같은 쿠키로 보낸 요청**을 비교했습니다. 토큰이 만료되기 전인데도 로그아웃 전에는 200, 후에는 401을 받았습니다.

[처음 시험에서 놓친 조건](https://github.com/myeongjundev/t07-plando-see-diary/blob/80301455b2463520dd010759a83c12139bb4b539/docs/T07-AUTH-GUIDE.md?plain=1#L133-L136) · [같은 쿠키로 비교한 기록](https://github.com/myeongjundev/t07-plando-see-diary/blob/80301455b2463520dd010759a83c12139bb4b539/docs/T07-EVIDENCE/03-logout-replay-blocked.md)

### ExplainSOC · 보안 제품에 점수를 매기지 않고 왜 질문을 만들었나요?

침입 탐지 연구에서 시험 데이터를 나누는 방법에 따라 모델 순위까지 바뀌었습니다. 그래서 저는 제품 소개서에서 빠진 시험 조건을 찾아 구매자가 업체에 물어볼 질문으로 바꾸기로 했습니다. 예를 들어 시험 데이터를 무작위로 나눴다면 이렇게 묻습니다. **“학습에 없던 공격만 따로 둔 시험 결과도 있습니까?”**

[시험 조건별 연구 결과](https://github.com/myeongjundev/explainsoc-research/blob/72b8c68f95382e962b8ad5cff2daf1ca71fc139b/README.md#주요-결과) · [질문을 만드는 방식과 화면](https://github.com/myeongjundev/explainsoc/blob/0456cd6b0edccd1bb5be41a13f9b3ec3b61d7657/README.md#30초-요약)
