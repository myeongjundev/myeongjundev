[프로젝트 목록](../../README.md#프로젝트에서-고민한-질문들)　/　02　NetProof · 라우팅과 ACL

# HTTPS가 열리고 SSH가 막히면 정답일까?

> 요청한 두 조건을 만족해도 원래 되던 DNS가 끊길 수 있습니다. 그래서 실습 과제를 만들 때 목표를 달성했는지와 다른 통신이 어떻게 바뀌었는지를 따로 보여 주기로 했습니다.

**내가 정한 범위**　세 과제의 목표와 결과를 보여 줄 방식을 정하고, 시험 결과를 검토해 병합했습니다. Claude가 설계와 독립 검토를, Codex가 구현과 시험을 맡았습니다. 기존 판정 엔진을 활용했습니다. [과제 결정 기록](https://github.com/myeongjundev/netproof/blob/bfb7b4f46c80dc51a8c0dce398cfed723e41117e/decisions/ai-work-log.md?plain=1#L150-L152) · [구현 PR #54](https://github.com/myeongjundev/netproof/pull/54)

## 첫 과제에서 두 설정을 비교하면

| 같은 PC에서 서버로 | HTTPS만 허용 | SSH만 차단하고 나머지 허용 |
|---|---|---|
| HTTPS / TCP 443 | 허용 | 허용 |
| SSH / TCP 22 | 차단 | 차단 |
| 기존 HTTP·DNS·ping | 새로 차단 | 기존 결과 유지 |

실습의 목적은 **검사한 다른 통신을 유지하면서 두 조건을 맞추는 것**입니다. 실제 운영망에서는 허용해야 할 범위를 별도로 정해야 합니다. [두 설정의 비교 기록](https://github.com/myeongjundev/netproof/pull/54#issuecomment-6098141516)

## 판정이 이상하면 어디부터 볼까?

- **한 패킷이 어떤 규칙과 일치했나**　`engine/src/netproof_engine/acl.py`에서 최초로 일치한 줄을 찾습니다.
- **요청만 갔나, 답도 돌아왔나**　`engine/src/netproof_engine/verify.py`에서 요청과 응답의 계산을 구분합니다.
- **목표는 맞는데 화면에 변화가 남는 이유는 뭔가**　`web/src/exercises.ts`에서 출발지·목적지·서비스를 비교하는 조건을 봅니다.

## 질문으로 돌아보기

<details>
<summary><strong>1. 접근 제어 목록(ACL)은 왜 줄 순서가 중요한가요?</strong></summary>

이 모델은 위에서부터 조건을 보고 처음 일치한 줄에서 멈춥니다. 첫 과제의 수정 예시에서는 지정한 두 대역 사이의 TCP 목적지 포트 22를 첫 줄에서 차단합니다. HTTPS는 첫 줄에 맞지 않아 두 번째 허용 줄까지 내려갑니다.

**두 줄의 순서를 바꾸거나 허용 줄을 지우면요?**

전체 허용을 위에 두면 SSH도 거기서 허용됩니다. 반대로 차단 줄만 남기면 다른 패킷도 어느 줄과도 맞지 않아 마지막에 암묵적으로 차단됩니다. 해석할 수 없는 규칙은 이 엔진이 별도로 판정을 중단합니다.

[예시 ACL 두 줄](https://github.com/myeongjundev/netproof/blob/bfb7b4f46c80dc51a8c0dce398cfed723e41117e/server/tests/test_fix_exercises.py#L33-L40) · [엔진이 규칙을 읽는 순서](https://github.com/myeongjundev/netproof/blob/bfb7b4f46c80dc51a8c0dce398cfed723e41117e/engine/src/netproof_engine/acl.py#L95-L105)

</details>

<details>
<summary><strong>2. 목표를 만족한 것과 다른 통신이 그대로인 것을 어떻게 구분하나요?</strong></summary>

`policy-matrix`는 각 목표와 실제 계산 결과를 대조합니다. `change-impact`는 수정 전후의 차이를 찾습니다. 여기서 출발지·목적지·서비스가 모두 목표와 같은 항목만 빼면 목표 밖의 변화가 남습니다.

**변화 목록이 비어 있으면 영향이 0건인가요?**

비교가 끝났는지 먼저 봐야 합니다. 두 응답이 정상이고 비교 한도를 넘지 않았으며 미비교 항목이 없고 모든 목표가 맞는지까지 확인합니다. 반대 방향 통신도 별도 항목입니다.

[결과를 합치는 조건](https://github.com/myeongjundev/netproof/blob/bfb7b4f46c80dc51a8c0dce398cfed723e41117e/web/src/exercises.ts#L26-L44) · [누락·한도·반대 방향 테스트](https://github.com/myeongjundev/netproof/blob/bfb7b4f46c80dc51a8c0dce398cfed723e41117e/web/src/exercises.test.ts#L43-L66)

</details>

<details>
<summary><strong>3. 요청이 서버에 도착했는데도 ping이 실패하는 이유가 뭔가요?</strong></summary>

두 번째 과제의 R1에는 서버로 가는 경로가 있지만 R2에는 PC 쪽으로 돌아갈 경로가 없습니다. 왕복 모드는 요청이 도착하면 출발지와 목적지를 바꿔 응답도 추적합니다. 그래서 편도 도착과 왕복 성공이 다르게 나옵니다.

**어느 쪽 경로를 바꾸고 어떻게 확인하나요?**

R2에 PC 대역으로 가는 다음 장비를 R1으로 지정합니다. 그 뒤 PC에서 시작한 ping과 서버에서 시작한 ping을 각각 봅니다. 이 결과는 가상 구성에서 계산한 왕복 경로입니다.

[처음 구성](https://github.com/myeongjundev/netproof/blob/bfb7b4f46c80dc51a8c0dce398cfed723e41117e/cases/synthetic-02-missing-return-route.json#L31-L61) · [왕복 계산](https://github.com/myeongjundev/netproof/blob/bfb7b4f46c80dc51a8c0dce398cfed723e41117e/engine/src/netproof_engine/verify.py#L57-L101) · [R2 수정 예시](https://github.com/myeongjundev/netproof/blob/bfb7b4f46c80dc51a8c0dce398cfed723e41117e/server/tests/test_fix_exercises.py#L41-L43)

</details>

<details>
<summary><strong>4. 두 모델에서 44건이 다르면 어느 쪽을 고쳐야 하나요?</strong></summary>

Batfish와 대조한 1,660건은 허용·차단이 모두 같았습니다. 양쪽이 차단한 1,511건 중 44건은 장비와 방향도 같고 실패 단계만 달랐습니다. 이미 경로를 골랐지만 다음 장비에 전달하지 못했으므로 `route`와 `send`를 구분해야 했습니다.

**숫자를 맞추려고 비교표를 고친 건 아닌가요?**

Claude가 비교표에서 해당 분류만 바꾼 실험으로 차이를 재현하고 원인을 좁혔습니다. 저는 엔진과 기대값을 그대로 두고 비교 도구를 고치도록 요청했습니다. Codex 수정 후 Claude가 재실행해 단계 불일치가 0건이 됐고 다른 유형의 불일치는 계속 잡혔습니다. 두 결과를 대조해 병합했습니다.

[원인 분석](https://github.com/myeongjundev/netproof/pull/58#issuecomment-6099186098) · [수정 후 회귀 시험](https://github.com/myeongjundev/netproof/pull/58#issuecomment-6099658532) · [역할별 기록](https://github.com/myeongjundev/netproof/blob/de56130dc217fceaa43892a651cdd767ee42a21c/decisions/ai-work-log.md?plain=1#L157-L160)

</details>

## 검증 범위

과제와 교차 검증에 쓴 합성 구성 안에서의 결과입니다. 차이가 0건이라는 말은 이번에 비교한 두 도구의 결과가 같았다는 뜻입니다. 실제 pfSense 장비와 대조한 결과는 없습니다. [비교 범위와 최종 결과](https://github.com/myeongjundev/netproof/blob/de56130dc217fceaa43892a651cdd767ee42a21c/docs/batfish-diff.md?plain=1#L69-L75)

---

[프로젝트 목록](../../README.md#프로젝트에서-고민한-질문들)　·　[다음 글 → CLOV 백엔드](../clov-api/README.md)
