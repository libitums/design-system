# Spinner

진행 중임을 알리는 회전 표시입니다. 사용자가 시작한 일이 처리되기를 기다리는 동안, 끝나는 시점을 알 수 없을 때 씁니다. 누를 수 없으며 [Button](./button.md)과 [Round Button](./round-button.md)의 Loading 안에서, 또는 문구 옆이나 빈 자리에 단독으로 씁니다.

## 구조

```text
Spinner
└── Arc (한쪽이 비는 원형 호)
```

Spinner는 Arc만 포함합니다. 무엇을 기다리는지 알리는 문구와 Spinner를 담는 표면은 상위 영역이 조합하며 Spinner에 포함하지 않습니다.

## 옵션

각 옵션은 독립적으로 조합합니다. 조합 전체를 별도 variant로 만들지 않습니다.

| 옵션 | 값 | 용도 |
|---|---|---|
| Size | S / M | 문구·control 안에 끼워 넣는지, 아이콘 자리를 단독으로 차지하는지 |
| Tone | Neutral / Brand / Inverse | 단독으로 쓸 때 놓이는 표면과 강조에 맞춤 |

### 조합 규칙

- Button과 Round Button의 Loading은 S를 쓰고, 색은 Tone이 아니라 각 문서의 변형별 Spinner 색을 따릅니다.
- Tone은 단독으로 쓸 때만 고릅니다.
- 한 영역에는 Spinner를 하나만 둡니다.

## 공통 스펙

| 항목 | 값 | 토큰 |
|---|---|---|
| 형태 | 원 둘레의 4분의 1을 비운 호 | `radius.full` |
| 선 끝 | 채우지 않은 구간은 투명 | — |
| 회전 | 시계 방향, 한 바퀴 1000ms, 끝없이 반복 | `motion.duration.spinner` |
| easing | 등속 | `motion.easing.linear` |
| 회전 중심 | Arc의 중심. 주변 요소를 밀어내지 않음 | — |
| 배경 | 없음 | — |
| 그림자 | 없음 | — |

### Size

| Size | 크기 | 선 두께 | 토큰 | 용도 |
|---|---:|---:|---|---|
| S | 12 × 12px | 1.5px | `spacing.12`, `stroke.width.regular` | Button·Round Button의 Loading, 문구 앞에 붙는 진행 표시 |
| M | 24 × 24px | 2px | `spacing.24`, `stroke.width.strong` | 행의 아이콘·보조 값 자리를 대신하거나 빈 영역에 단독으로 서는 진행 표시 |

- 선 두께는 크기 안쪽에 포함합니다. Spinner가 차지하는 자리는 Size의 크기와 같습니다.
- S와 M 사이의 크기를 임의로 만들지 않습니다.

### Tone

| Tone | 놓이는 표면 | Arc |
|---|---|---|
| Neutral | `white` #FFFFFF, `background.primary` #FFFDFC, `gray.100` #F7F8F9 같은 밝은 표면 | `fg.neutral-muted` #555D6D |
| Brand | 같은 밝은 표면과 `background.elevated` #FFF3EA | `fg.brand` #B94208 |
| Inverse | `gray.900` #2A3038, `gray.950` #1A1C20 같은 어두운 표면 | `white` #FFFFFF |

- 기본은 Neutral입니다. Brand는 브랜드 강조 문구나 재화·구매 흐름처럼 옆의 요소가 브랜드 색일 때 씁니다.
- Arc에 `opacity.disabled`를 적용하지 않습니다. 진행 중임을 알리는 표시이므로 흐리게 하지 않습니다.

### 문구와 함께 쓸 때

| 항목 | 값 | 토큰 |
|---|---|---|
| 배치 | 문구 앞, 문구 첫 줄의 세로 가운데 | — |
| Spinner와 문구 사이 | 6px | `spacing.6` |
| Size | S | `spacing.12` |
| 문구가 줄어들 때 | Spinner는 줄어들지 않음 | — |

## 상태

Spinner는 누를 수 없으므로 Pressed·Focused·Disabled를 정의하지 않습니다.

| 상태 | 표시 |
|---|---|
| 진행 중 | Arc가 회전 |
| 진행 중, 동작 줄이기 | Arc가 같은 값으로 회전 |
| 끝남 | Spinner를 없애고 그 자리에 결과나 원래 내용을 표시 |

- **동작 줄이기에서도 회전을 유지합니다.** 회전이 진행 중임을 알리는 유일한 시각 수단이므로 멈추지 않습니다 — [Motion](../foundations/motion.md)의 Reduced motion 정책을 따릅니다.
- Spinner가 나타나고 사라질 때 전환은 두지 않습니다.
- Spinner가 차지하던 자리는 끝난 뒤에도 같은 크기를 유지해 주변 레이아웃이 움직이지 않게 합니다.

### 대비

| 조합 | 대비 | 그래픽 기준 3:1 |
|---|---:|---|
| Neutral `fg.neutral-muted` ↔ `white` | 6.619:1 | 충족 |
| Neutral `fg.neutral-muted` ↔ `background.primary` | 6.527:1 | 충족 |
| Neutral `fg.neutral-muted` ↔ `gray.100` | 6.225:1 | 충족 |
| Brand `fg.brand` ↔ `white` | 5.461:1 | 충족 |
| Brand `fg.brand` ↔ `background.primary` | 5.385:1 | 충족 |
| Brand `fg.brand` ↔ `gray.100` | 5.136:1 | 충족 |
| Brand `fg.brand` ↔ `background.elevated` | 5.008:1 | 충족 |
| Inverse `white` ↔ `gray.900` | 13.305:1 | 충족 |
| Inverse `white` ↔ `gray.950` | 17.061:1 | 충족 |

Button과 Round Button 안의 Spinner 대비는 각 문서의 변형별 표를 따릅니다.

## 접근성

- **Spinner는 접근성 트리에서 숨깁니다.** Arc는 개별 node로 노출하지 않습니다.
- **진행 중이라는 사실은 Spinner를 품은 요소가 알립니다.** 그 요소에 busy state를 제공하고, 접근성 이름에 `결제를 확인하는 중이에요`처럼 무엇을 기다리는지 넣습니다.
- **옆에 문구가 있으면 그 문구가 이름입니다.** Spinner와 문구를 하나의 node로 묶고 같은 내용을 두 번 읽히지 않게 합니다.
- **문구 없이 단독으로 쓰면 이름을 따로 붙입니다.** 보이는 문구가 없어도 품은 요소가 무엇을 기다리는지 이름으로 전달합니다.
- **시작과 끝을 한 번씩 알립니다.** 진행이 시작될 때와 결과가 나왔을 때 플랫폼의 announcement로 알리고, 도는 동안 반복해 읽지 않습니다.
- **focus를 옮기지 않습니다.** Spinner가 나타나거나 사라져도 focus 위치를 유지합니다. control 안에서는 그 control의 이름을 보존합니다.

기준은 [Accessibility](../foundations/accessibility.md)를 따릅니다.

## 사용 가이드

- **끝나는 시점을 모를 때 씁니다.** 얼마나 진행됐는지 알 수 있으면 [Progress Header](./header/progress-header.md)의 진행 바나 [Segment Indicator](./indicator/segment-indicator.md)를 씁니다.
- **도착할 내용의 자리를 알면 Skeleton을 씁니다.** 내용의 크기와 줄 수를 아는 자리는 [Skeleton](./skeleton.md)이 윤곽을 잡아 둡니다. Spinner는 사용자가 누른 control이 응답을 기다리거나, 도착할 내용의 크기를 알 수 없는 자리에 씁니다.
- **Skeleton과 겹쳐 쓰지 않습니다.** 한 영역의 기다림은 Skeleton의 Shimmer나 Spinner 중 하나로만 알립니다.
- **누른 control 안에서 기다리게 합니다.** 버튼을 눌러 시작한 일은 화면 다른 곳에 Spinner를 띄우지 않고 그 버튼의 Loading으로 알립니다.
- **화면 전체를 Spinner 하나로 덮지 않습니다.** 이미 가진 내용은 그대로 보여주고 기다리는 부분에만 둡니다.
- **오래 걸리면 문구를 함께 둡니다.** Spinner만으로는 무엇을, 얼마나 기다리는지 알 수 없습니다. 문구는 [Writing Tone](../foundations/writing-tone.md)을 따릅니다.
- **실패를 Spinner로 남기지 않습니다.** 끝내지 못하면 Spinner를 없애고 이유와 다시 시도하는 방법을 알립니다.
- **색과 크기를 임의로 바꾸지 않습니다.** 표면이 어느 Tone에도 맞지 않으면 opacity나 hex로 보정하지 않고 필요한 Tone을 먼저 보고합니다.

관련 값은 [Color](../foundations/color.json), [Spacing](../foundations/spacing.json), [Stroke](../foundations/stroke.json), [Motion](../foundations/motion.md)을 참고합니다.
