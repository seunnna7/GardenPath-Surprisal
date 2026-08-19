# Garden Path Surprisal Study

[Comparing Human and Language Models Sentence Processing Difficulties on Complex Structures](https://arxiv.org/pdf/2510.07141) (Amouyal, Meltzer-Asscher & Berant) 논문을 읽고, 논문에서 "추측"으로만 남겨둔 부분을 직접 실험해본 파일.

## 배경

논문은 사람과 LLM에게 7가지 어려운 문장 구조(그중 하나가 가든패스 문장)를 풀게 하고 정답률을 비교했다. 결과는:

- 일반 문장: LLM 정확도 93.7%
- 가든패스 문장: GPT-5조차 46.8%로 급락

가든패스 문장이란 문장을 읽어가다 특정 지점(disambiguating word)에서 이전 해석이 틀렸다는 걸 깨닫고 다시 해석해야 하는 문장이다.

> The horse raced past the barn **fell**.
> (처음엔 "말이 헛간 옆을 달렸다"로 읽다가 `fell`에서 "그 말이 (다른 말에 의해) 경주에 내보내졌는데, 쓰러졌다"로 재해석해야 함)

논문은 "왜 LLM이 이 지점에서 헷갈리는지"는 정답 여부만으로 추측했을 뿐, 모델 내부의 확률이 실제로 그 지점에서 급락하는지는 검증하지 않았다. 이 저장소는 오픈소스 모델(GPT-2)의 log-probability를 직접 뽑아 그 부분을 확인한다.

## 파일 구성

| 파일 | 내용 |
|---|---|
| `01_surprisal_pair_comparison.ipynb` | **문장 쌍 비교**: 가든패스 문장(ambiguous) vs 살짝 고친 명확한 문장(unambiguous)을 짝지어, 함정 단어(disambiguating word) 하나의 surprisal을 계산해 두 버전의 차이를 비교 |
| `02_token_surprisal_visualization.ipynb` | **토큰별 흐름 분석**: 문장 전체를 처음부터 끝까지 한 토큰씩 훑으며 surprisal을 계산하고, 함정 지점에서 급등하는지 막대그래프로 시각화 |
| `surprisal_complex_houses.png` | `The complex houses married and single students.` 토큰별 surprisal 그래프 |
| `surprisal_horse_raced.png` | `The horse raced past the barn fell.` 토큰별 surprisal 그래프 |
| `surprisal_old_man.png` | `The old man the boat.` 토큰별 surprisal 그래프 |

## 방법

- 모델: GPT-2 (`gpt2`, HuggingFace `transformers`)
- 지표: **surprisal** = `-log2(P(다음 토큰 | 이전 문맥))`, 값이 클수록 모델이 해당 단어를 예측하지 못했다는 뜻
- `01_surprisal_pair_comparison.ipynb`는 문장 쌍(ambiguous/unambiguous)의 함정 단어 surprisal 차이를 측정
- `02_token_surprisal_visualization.ipynb`는 teacher forcing 방식으로 문장 내 모든 토큰의 surprisal을 한 번에 계산 후 시각화

## 실행 방법

```bash
pip install transformers torch matplotlib
```

각 노트북을 순서대로 실행하면 된다. 처음 실행 시 GPT-2 가중치를 HuggingFace Hub에서 다운로드한다.

## 결과 요약

### 1) 문장 쌍 비교 (`01_surprisal_pair_comparison.ipynb`)

| 예시 | 함정 단어 | ambiguous surprisal | unambiguous surprisal | 차이 |
|---|---|---|---|---|
| The horse raced past the barn fell. | fell | 18.58 bits | 11.66 bits | **+6.92** |
| The guitarist knew the song was too hard to play. | was | 2.03 bits | 1.61 bits | +0.42 |
| While the politician signed the bill was passed. | was | 8.18 bits | 1.83 bits | **+6.35** |

세 사례 모두 가든패스(ambiguous) 버전에서 함정 단어의 surprisal이 더 높았다. GPT-2도 사람처럼 그 지점에서 "더 놀랐다"는 뜻.

### 2) 토큰별 흐름 분석 (`02_token_surprisal_visualization.ipynb`)

| 문장 | 함정 단어 | 함정 지점 surprisal | 나머지 평균 | 급등 여부 |
|---|---|---|---|---|
| The complex houses married and single students. | married | 16.98 bits | 9.04 bits | ✅ 급등 |
| The horse raced past the barn fell. | fell | 18.58 bits | 7.47 bits | ✅ 급등 |
| The old man the boat. | man | 4.40 bits | 10.31 bits | ❌ 급등 없음 |

두 고전 가든패스 문장에서는 함정 지점 surprisal이 뚜렷하게 급등했지만, `The old man the boat.`에서는 오히려 함정 지점(`man`)의 surprisal이 낮게 나와 GPT-2가 이 문장에서는 사람과 다르게 반응했다.

## 참고

- 원 논문: https://arxiv.org/pdf/2510.07141
