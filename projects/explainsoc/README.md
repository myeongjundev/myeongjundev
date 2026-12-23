[프로젝트 목록](../../README.md#프로젝트에서-고민한-질문들)　/　06　ExplainSOC · 침입 탐지 연구와 도구

# 정확도 99%라는 숫자를 보면 무엇부터 물어볼까?

> 침입 탐지 연구에서 같은 모델도 시험 데이터를 어떻게 나누느냐에 따라 결과가 크게 달랐습니다. 그래서 제품 소개서에서 빠진 조건을 찾아, 구매자가 업체에 확인할 질문으로 바꾸는 도구를 만들었습니다.

**내가 결정한 일**　연구 결과를 앱에서 어떻게 보여 줄지, 사용자 피드백 중 무엇을 반영할지 정했습니다. 앱 설계 초안과 독립 검토는 Codex, 구현과 테스트·배포 자동화는 Claude가 맡았습니다. [작업 분담](https://github.com/myeongjundev/explainsoc/blob/0456cd6b0edccd1bb5be41a13f9b3ec3b61d7657/README.md?plain=1#L65-L74)

## 같은 XGBoost를 두 가지 방법으로 시험하면

| CICIDS2017 시험 구성 | Macro F1 | 공격 재현율 | 오탐률 |
|---|---:|---:|---:|
| 공격 종류별 비율을 유지해 무작위로 분할 | 0.9979 | 0.9974 | 0.0009 |
| 월~목 학습 후 금요일의 낯선 공격으로 시험 | 0.3871 | 0.0007 | 0.0002 |

**공격 재현율**은 실제 공격 중 잡아낸 비율이고, **오탐률**은 정상 통신 중 공격으로 잘못 분류한 비율입니다. Macro F1은 각 분류의 정밀도와 재현율을 함께 반영한 F1을 분류별로 같은 비중으로 평균한 값입니다. 숫자는 연구의 모델 측정값입니다. 앱에 입력한 상용 제품의 점수로 쓰지 않습니다.

[실험 설계와 결과](https://github.com/myeongjundev/explainsoc-research/blob/72b8c68f95382e962b8ad5cff2daf1ca71fc139b/README.md?plain=1#L77-L114) · [실제 탐지 건수](https://github.com/myeongjundev/explainsoc-research/blob/72b8c68f95382e962b8ad5cff2daf1ca71fc139b/README.md?plain=1#L60-L65)

## 앱에서 입력한 문장이 질문이 되기까지

1. `reviewRules.ts`에 확인할 조건과 업체에 물어볼 문장을 짝지어 둡니다.
2. `review.ts`는 입력에 맞는 규칙을 골라 질문과 근거를 모읍니다.
3. `conclusion.ts`는 사용자가 제공한 정보로 어디까지 말할 수 있는지 정리합니다.

앱은 이 과정을 브라우저 안에서 처리합니다. AI는 개발 과정에서 활용했고, 사용자가 성능표를 입력할 때는 미리 작성한 규칙을 적용합니다.

## 질문으로 돌아보기

<details>
<summary><strong>1. 낯선 공격을 시험할 때 오탐률이 더 낮아졌는데 왜 좋은 결과가 아닌가요?</strong></summary>

정상으로 분류하는 비중이 높아지면 오탐은 적어지면서 공격도 놓칠 수 있습니다. 이 시험에서 XGBoost는 실제 공격 220,788건 중 160건만 탐지했습니다. 오탐률과 함께 얼마나 많은 공격을 놓쳤는지도 봐야 했습니다.

**공격 재현율 0.0007은 0.0007%라는 뜻인가요?**

표의 숫자는 비율입니다. 160을 220,788로 나누고 100을 곱하면 약 0.0725%입니다. Macro F1과도 다른 값입니다.

[세 모델 비교](https://github.com/myeongjundev/explainsoc-research/blob/72b8c68f95382e962b8ad5cff2daf1ca71fc139b/README.md?plain=1#L100-L114)

</details>

<details>
<summary><strong>2. 새 공격이 포함됐다는 말과 새 공격을 따로 평가했다는 말은 왜 다른가요?</strong></summary>

익숙한 공격과 새 공격이 섞여 있으면 전체 점수만으로 새 공격을 얼마나 잡았는지 알기 어렵습니다. 앱은 새 공격이 들어 있었다는 답과 그 공격만 분리해 평가했다는 답을 서로 다르게 처리합니다.

**그럼 금요일 시험에서 점수가 떨어진 이유가 새 공격 때문이라고 볼 수 있나요?**

날짜와 공격 유형이 함께 달라졌습니다. 이 실험으로 확인한 것은 두 조건에서 결과가 달랐다는 점입니다. 어느 한 요인의 영향만 분리하려면 추가 실험이 필요합니다.

[결론을 나누는 조건](https://github.com/myeongjundev/explainsoc/blob/0456cd6b0edccd1bb5be41a13f9b3ec3b61d7657/src/domain/conclusion.ts#L99-L112) · [연구 해석의 한계](https://github.com/myeongjundev/explainsoc-research/blob/72b8c68f95382e962b8ad5cff2daf1ca71fc139b/README.md?plain=1#L225-L231)

</details>

<details>
<summary><strong>3. 정확도만 적힌 소개서를 넣으면 앱은 어떤 질문을 만드나요?</strong></summary>

`reviewRules.ts`에서 해당하는 규칙을 찾고 `review.ts`에서 질문을 모읍니다. 정확도만 있고 공격 재현율과 혼동행렬이 없으면 R03이 공격 재현율과 네 가지 분류 건수를 요청합니다. 자료 분할 방식을 모르면 R02가 분할 기준도 묻습니다.

**학습에 없던 공격만 따로 시험했는지는 언제 묻나요?**

무작위로 나눈 시험이라고 입력하면 R01이 그 질문을 만듭니다. 같은 숫자라도 함께 받은 정보에 따라 물어볼 내용이 달라집니다. 이 과정은 브라우저 안에서 정해진 조건을 검사합니다.

[세 가지 규칙](https://github.com/myeongjundev/explainsoc/blob/0456cd6b0edccd1bb5be41a13f9b3ec3b61d7657/src/domain/reviewRules.ts#L83-L108) · [규칙 적용](https://github.com/myeongjundev/explainsoc/blob/0456cd6b0edccd1bb5be41a13f9b3ec3b61d7657/src/domain/review.ts#L34-L53)

</details>

<details>
<summary><strong>4. 실제로 다른 사람이 써 보고 무엇을 바꿨나요?</strong></summary>

결과를 읽어도 다음에 뭘 해야 하는지 모르겠다는 반응이 있었습니다. 결과 맨 위에 결론과 이유, 다음 행동을 담은 카드를 두기로 했습니다. 이후 동기가 휴대폰에서 도움 없이 업체 질문까지 찾아가는 것을 확인했습니다.

**사용자가 한 번 성공한 것으로 충분한가요?**

그 사람이 그 환경에서 진행할 수 있었다는 근거로 봤습니다. 전체 사용자에게 더 쉽다고 일반화하려면 같은 과업에서 막힌 지점과 완료 여부를 여러 사용자에게 다시 확인하겠습니다.

[관찰과 화면 변경 기록](https://github.com/myeongjundev/explainsoc/blob/0456cd6b0edccd1bb5be41a13f9b3ec3b61d7657/README.md?plain=1#L49-L59) · [현재 공개 앱](https://myeongjundev.github.io/explainsoc/)

</details>

## 검증 범위

연구의 범위는 CICIDS2017 한 데이터셋입니다. 앱은 제품의 측정값을 재현하거나 구매 등급을 매기지 않습니다. 누락된 시험 조건을 확인하는 데 쓰고, 도입 판단에는 해당 제품의 별도 검증 자료가 필요합니다.

---

[프로젝트 목록](../../README.md#프로젝트에서-고민한-질문들)　·　[다음 글 → 해담시청](../haedam/README.md)
