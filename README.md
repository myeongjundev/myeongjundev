![Myeongjun Kim · Network Engineering | 부산 광안대교의 케이블을 따라 이어지는 네트워크 노드](./assets/busan-network.svg)

## 김명준 · 부산 신입 네트워크 엔지니어 지원

패킷과 웹 응답을 대조해 장애 구간을 찾습니다. 네트워크 보안·인프라 운영에도 관심이 있습니다.

**[포트폴리오](https://myeongjundev.github.io/about/)** · **[이력서](https://myeongjundev.github.io/about/resume.html)** · **[영문 이력서](https://myeongjundev.github.io/about/resume-en.html)**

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
