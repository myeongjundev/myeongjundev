[프로젝트 목록](../../README.md#프로젝트에서-고민한-질문들)　/　01　해담시청 · 네트워크와 원복

# ping은 돌아왔습니다. 포털도 열릴까요?

> 팀 실습에서 패킷과 허용 규칙을 대조해 ping 요청과 응답을 뒤바꾼 설정을 고쳤습니다. 같은 경로로 ping을 다시 보내 4회 모두 응답을 받았습니다. 포털 접속은 두 출발지의 HTTP 응답과 차단 기록으로 따로 확인했습니다.

**내가 맡은 일**　NoBugs 4인 팀에서 실습망과 접근 결과를 확인하고, 팀원들과 시험 시각을 맞춰 각자 본 결과를 모았습니다. 포털 원본, 티켓, 관제 도구의 기록은 담당자와 대조했습니다. Codex와 Claude는 설정과 시험 도구 작성, 실행과 결과 해석을 도왔습니다. [팀 역할과 AI 지원 범위](https://github.com/NoBugs-Aleph/aleph-soar-public/blob/adc1ba96aadd63c99e9f672a367baff28f0a0bcc/docs/member-contribution.md?plain=1#L39-L56)

## 같은 요청을 두 곳에서 차단하면

**팀 LIVE01**　방화벽을 먼저 풀어야 포털이 그 요청을 어떻게 처리하는지 볼 수 있었습니다. 두 곳을 한꺼번에 풀면 어느 차단이 실제로 남아 있었는지 구별하기 어렵습니다.

| 단계 | 차단 대상 | 정상 사용자 |
|---|---|---|
| 방화벽과 포털 모두 차단 | 포털에 요청이 도착한 기록 없음 | HTTP 200 |
| 방화벽 차단만 해제 | 포털이 HTTP 403 반환 | HTTP 200 |
| 포털 차단도 해제 | HTTP 200 | HTTP 200 |

첫 칸은 포털 쪽 관찰입니다. 이 기록만으로 사용자 화면에 표시된 오류를 특정하지 않았습니다. [팀 순차 해제 기록](https://github.com/NoBugs-Aleph/aleph-soar-public/blob/adc1ba96aadd63c99e9f672a367baff28f0a0bcc/docs/integration-walkthrough.md?plain=1#L32-L43)

**개인 재현 랩**　별도 실습에서는 Docker 안의 QEMU 가상머신으로 pfSense를 실행했습니다. P04는 경계 차단 검증, S10은 탐지와 두 차단의 연계 및 복구 검증입니다. [랩 구성과 Claude의 작업 범위](https://github.com/myeongjundev/haedam-soar-portfolio/blob/91806511c09af2d23d6a5dd56f1ef8b43c0c371e/docs/s10-lab.md?plain=1#L1-L24)

## 접속 경로와 경보 처리 순서

- **접속 경로**　개인 P04의 대상 클라이언트 → pfSense → 포털 상태 조회. 방화벽에서 막히면 포털에 요청이 도착하지 않습니다.
- **경보 처리**　개인 S10의 경계·웹·인증 로그 → Graylog에서 신호를 묶어 탐지 → n8n에서 티켓 기록 → 포털 차단 → pfSense 차단.

요청이 지나가는 순서와 차단 명령을 내리는 순서는 다릅니다. 티켓에 차단 적용이 기록돼도 사용자가 실제로 겪는 결과는 별도의 접속 시험으로 확인했습니다. [개인 S10의 단계별 기록](https://github.com/myeongjundev/haedam-soar-portfolio/blob/91806511c09af2d23d6a5dd56f1ef8b43c0c371e/docs/s10-results-20261110.md?plain=1#L31-L47)

## 질문으로 돌아보기

<details>
<summary><strong>1. 핑 요청이 도착했는데 왜 응답이 없었나요?</strong></summary>

10월 20일 팀 실습에서 캡처로 요청이 목적지까지 온 것을 확인했습니다. 허용 규칙의 ICMP 종류를 대조했더니 요청을 받아야 하는 자리에 응답이 지정돼 있었습니다. `Echo Reply`를 `Echo Request`로 고친 후 같은 경로에서 ping 응답이 4번 돌아왔습니다.

**패킷이 보이면 방화벽을 통과했다는 뜻인가요?**

캡처는 관찰한 지점까지 패킷이 왔다는 근거입니다. 허용 여부를 판단하려면 규칙과 응답을 함께 봅니다. 여기서는 설정을 바꾼 뒤 같은 경로를 다시 시험해 확인했습니다.

[패킷 관찰과 재시험](https://github.com/NoBugs-Aleph/aleph-soar-public/blob/adc1ba96aadd63c99e9f672a367baff28f0a0bcc/docs/member-contribution.md?plain=1#L14-L24)

</details>

<details>
<summary><strong>2. OpenVPN이 연결됐는데 HTTPS가 열리지 않으면 어디부터 보나요?</strong></summary>

우선 같은 주소가 다른 PC에서도 안 열리는지 묻고, 이름을 조회한 IP와 VPN 경로를 확인하겠습니다. 이어 대상 포트까지 TCP가 연결되는지 봅니다. 연결되면 TLS 인증서와 HTTP 응답을 확인하고, 연결되지 않으면 같은 시각의 패킷과 방화벽 기록을 대조하겠습니다.

**ping은 되는데도 HTTPS가 안 될 수 있나요?**

ping은 ICMP 응답을 확인합니다. HTTPS는 보통 TCP 443 연결과 TLS 협상 등을 거칩니다. 팀 실습에서도 한 프로토콜의 차단 기록으로 다른 TCP 요청의 실패 원인을 단정하지 않았습니다. 위 순서는 같은 증상을 다시 만났을 때의 점검 계획입니다.

[팀에서 실제로 확인한 범위](https://github.com/NoBugs-Aleph/aleph-soar-public/blob/adc1ba96aadd63c99e9f672a367baff28f0a0bcc/docs/member-contribution.md?plain=1#L16-L24)

</details>

<details>
<summary><strong>3. 정상 사용자도 같은 시간에 접속시킨 이유가 뭔가요?</strong></summary>

대상 쪽만 시간 초과가 나면 전체 서비스가 멈췄을 가능성도 있습니다. 개인 P04에서 차단 전에는 두 출발지 모두 200이었습니다. 차단 중에는 대상만 시간 초과, 정상 요청은 200이었고 해제 뒤에는 둘 다 200이었습니다.

**Docker 내부에서 방화벽을 우회했을 가능성은 어떻게 확인했나요?**

대상 컨테이너는 pfSense WAN 쪽 네트워크에만 붙어 있었습니다. 포털에 접속할 때 두 출발지의 TCP 연결이 pfSense 상태표에도 남았습니다. 망 구성과 실제 연결 기록을 함께 근거로 봤습니다.

[TCP 상태표](https://github.com/myeongjundev/haedam-soar-portfolio/blob/91806511c09af2d23d6a5dd56f1ef8b43c0c371e/docs/evidence/p04-live-20261110.json#L56-L77) · [P04 시험 결과](https://github.com/myeongjundev/haedam-soar-portfolio/blob/91806511c09af2d23d6a5dd56f1ef8b43c0c371e/docs/s10-results-20261110.md?plain=1#L13-L25)

</details>

<details>
<summary><strong>4. 개인 S10에서 방화벽은 풀렸는데 왜 포털 차단이 남았나요?</strong></summary>

당시 도구의 `applied_verified`는 차단이 존재하는지를 나타냈습니다. 해제 뒤에는 `false`가 정상인데, 복구 절차가 이 값을 실패로 처리해 멈췄습니다. 수정본은 장비 재조회 결과에서 차단 설정, 테이블 항목, 규칙이 모두 없어졌을 때 해제 성공으로 처리합니다.

**같은 티켓으로 다시 시도하면 방화벽을 두 번 변경하지 않나요?**

이 회차에서는 같은 요청 ID로 이전 해제 결과를 재사용해 추가 변경이 0건이었습니다. 남아 있던 포털 차단이 풀리고 티켓은 `restored`로 바뀌었습니다. 두 요청 모두 200이었고, 다시 해제하자 `nothing_to_release`가 돌아왔습니다.

[최초 실패와 재시도](https://github.com/myeongjundev/haedam-soar-portfolio/blob/91806511c09af2d23d6a5dd56f1ef8b43c0c371e/docs/s10-results-20261110.md?plain=1#L49-L55) · [판정 조건 수정](https://github.com/myeongjundev/haedam-soar-portfolio/blob/d37287c215e8d964125b621fbb3a396688b4540a/tools/build_s10_workflows.py#L48-L55) · [재시도 결과](https://github.com/myeongjundev/haedam-soar-portfolio/blob/91806511c09af2d23d6a5dd56f1ef8b43c0c371e/docs/evidence/s10-release-retry-20261110.json#L43-L130)

</details>

## 검증 범위

팀의 ping, 팀의 순차 해제, 개인 랩의 차단·재시도는 서로 다른 시험입니다. 개인 랩의 상태 조회 성공은 실제 민원 업무 전체나 운영 환경의 가용성을 보장하지 않습니다. [재현하지 못한 조건](https://github.com/myeongjundev/haedam-soar-portfolio/blob/91806511c09af2d23d6a5dd56f1ef8b43c0c371e/docs/s10-results-20261110.md?plain=1#L68-L72)

---

[프로젝트 목록](../../README.md#프로젝트에서-고민한-질문들)　·　[다음 글 → NetProof](../netproof/README.md)
