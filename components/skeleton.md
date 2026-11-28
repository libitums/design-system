# Skeleton

값이나 콘텐츠를 아직 받지 못한 자리를 같은 크기로 잡아 두는 표시입니다. 도착할 내용의 윤곽을 막대나 면으로 그려, 내용이 도착해도 주변 레이아웃이 움직이지 않게 합니다. 누를 수 없으며, 사용자가 누른 control이 응답을 기다리는 동안에는 [Button](./button.md)의 Loading을 씁니다.

## 구조

```text
Skeleton
├── Slot (도착할 내용과 같은 크기의 자리)
│   └── Bar 또는 Block
└── Shimmer (지나가는 빛 띠)
```

Skeleton은 Slot, Bar·Block, Shimmer만 포함합니다. 기다리는 이유를 알리는 문구와 아이콘은 상위 영역이 조합하며 Skeleton에 포함하지 않습니다.

## 옵션

각 옵션은 독립적으로 조합합니다. 조합 전체를 별도 variant로 만들지 않습니다.

| 옵션 | 값 | 용도 |
|---|---|---|
| Shape | Bar / Block | 텍스트·수 한 줄의 자리인지, 이미지·카드처럼 면의 자리인지 |
| Size | S / M | Bar의 두께. 도착할 텍스트의 크기에 맞춤 |
| Tone | Neutral / Inverse | 밝은 표면 위인지, 강한 색 표면 위인지 |

### 조합 규칙

- Slot의 높이는 도착할 텍스트의 line-height와 같게, Block의 크기는 도착할 콘텐츠의 크기와 같게 둡니다. Skeleton과 도착한 내용이 바뀔 때 높이와 너비가 달라지지 않아야 합니다.
- Size는 Bar에만 적용합니다. Block은 도착할 콘텐츠의 크기와 모서리를 따릅니다.
- 한 덩어리로 도착하는 내용은 Skeleton 하나로 묶고 Shimmer도 하나만 둡니다. Bar마다 Shimmer를 따로 돌리지 않습니다.
- 한 Skeleton 안에서 Tone을 섞지 않습니다.

## 공통 스펙

| 항목 | 값 | 토큰 |
|---|---|---|
| Slot 높이 | 도착할 텍스트의 line-height | `typography.*` |
| Slot 안 정렬 | Bar를 세로 중앙, 왼쪽 정렬 | — |
| Bar 모서리 | 알약 | `radius.full` |
| Bar 너비 | 도착할 값의 예상 너비. 가용 너비를 넘지 않음 | — |
| 넘침 | Skeleton 바깥으로 나가는 Shimmer를 잘라냄 | — |
| 테두리 | 없음 | — |
| 그림자 | 없음 | — |

### Size

| Size | Bar 높이 | 토큰 | 맞는 텍스트 |
|---|---:|---|---|
| S | 8px | `spacing.8` | line-height 18px 이하. `typography.body.s`, `typography.caption`, `typography.label.m` |
| M | 12px | `spacing.12` | line-height 20px 이상. `typography.body.m`, `typography.label.l`, `typography.body.l` |

여러 줄이 도착할 자리는 줄마다 Slot을 두고, 마지막 줄의 Bar를 더 짧게 그려 문단의 윤곽을 만듭니다.

### Block

| 항목 | 값 | 토큰 |
|---|---|---|
| 크기 | 도착할 콘텐츠와 같은 너비·높이 | — |
| 모서리 | 도착할 콘텐츠의 모서리와 같음 | `radius.*` |
| padding | 12px | `spacing.12` |
| 안쪽 Bar | S, 줄 사이 8px | `spacing.8` |

Block 안에 도착할 설명 줄의 윤곽이 필요하면 S Bar를 넣습니다. 안쪽 Bar는 Block보다 한 단계 어두운 색을 씁니다.

### Tone

| Tone | 놓이는 표면 | Bar·Block | Block 안쪽 Bar |
|---|---|---|---|
| Neutral | `white` #FFFFFF, `background.primary` #FFFDFC 같은 밝은 표면 | `gray.300` #EEEFF1 | `gray.400` #DCDEE3 |
| Inverse | `brand.primary` #F46B18, `gray.900` #2A3038 같은 강한 색 표면 | `white` #FFFFFF에 `opacity.45` | — |

Inverse는 Bar에만 씁니다. 강한 색 표면 위의 Block은 정의하지 않습니다.

### Shimmer

Skeleton 위를 왼쪽에서 오른쪽으로 지나가는 빛 띠입니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| 색 | 가로 gradient. 양 끝 투명, 가운데 `white` #FFFFFF | `color.white` |
| 불투명도 | 45% | `opacity.45` |
| 너비 | Skeleton 너비의 60% | 현재 대응 토큰 없음 |
| 높이 | Skeleton 높이 전체 | — |
| 이동 | 자기 너비만큼 왼쪽 밖 → 자기 너비의 260% 오른쪽 | 현재 대응 토큰 없음 |
| duration | 1000ms, 끝없이 반복 | `motion.duration.d9` |
| easing | 등속 | `motion.easing.linear` |

## 상태

Skeleton은 누를 수 없으므로 Pressed·Focused·Disabled를 정의하지 않습니다.

| 상태 | 표시 |
|---|---|
| Loading | Bar·Block과 Shimmer를 표시 |
| Loading, 동작 줄이기 | Bar·Block만 표시. Shimmer를 그리지 않음 |
| 도착 | Skeleton을 없애고 같은 자리에 내용을 표시 |

- 동작 줄이기에서는 Shimmer의 이동을 없애고 멈춘 Bar·Block만 남깁니다. 기다리는 중이라는 사실은 접근성 이름과 가까운 문구가 전달합니다 — [Motion](../foundations/motion.md)의 Reduced motion 정책을 따릅니다.
- 내용이 도착하면 Skeleton이 차지하던 자리를 그대로 내용이 차지합니다. 주변 요소를 밀어내지 않습니다.

### 대비

| 조합 | 대비 |
|---|---:|
| Neutral Bar `gray.300` ↔ `white` 표면 | 1.151:1 |
| Neutral 안쪽 Bar `gray.400` ↔ Block `gray.300` | 1.170:1 |
| Inverse Bar ↔ `brand.primary` 표면 | 1.636:1 |
| Inverse Bar ↔ `gray.900` 표면 | 3.995:1 |

Inverse는 `white`를 `opacity.45`로 표면과 합성한 최종 색으로 계산했습니다. Skeleton은 내용의 자리만 표시하고 그 자체로 정보를 전달하지 않습니다. 대비가 3:1에 미달하는 조합에서는 기다리는 중이라는 사실을 Skeleton의 모양에 맡기지 않고 접근성 이름과 가까운 문구로 전달합니다. Neutral Bar·Block과 `white` 표면의 조합은 임시 예외이며 적용 범위와 기록 방식은 [Accessibility의 임시 시각 예외](../foundations/accessibility.md#임시-시각-예외)를 따릅니다.

## 접근성

- **Skeleton은 접근성 트리에서 숨깁니다.** Bar·Block·Shimmer 모두 장식이며 개별 node로 노출하지 않습니다.
- **기다리는 중이라는 사실은 Skeleton을 품은 요소가 알립니다.** 그 요소의 접근성 이름에 `해석을 불러오는 중이에요`처럼 무엇을 기다리는지 넣고 busy state를 함께 제공합니다.
- **내용이 도착하면 이름을 도착한 내용으로 바꿉니다.** 화면이 바뀌었는데 접근성 이름이 기다리는 중으로 남지 않게 합니다.
- **focus를 옮기지 않습니다.** Skeleton이 나타나거나 사라져도 focus 위치를 유지합니다.
- **오래 걸리는 대기에는 문구를 함께 둡니다.** Skeleton만으로는 얼마나, 무엇을 기다리는지 알 수 없습니다.

## 사용 가이드

- **자리가 정해진 내용에만 씁니다.** 도착할 내용의 크기와 줄 수를 알 때 쓰고, 알 수 없으면 Skeleton으로 지어내지 않습니다.
- **이미 보여준 값을 갱신할 때도 같은 자리에 둡니다.** 옛 값을 그대로 두면 바뀐 줄 알기 어려우므로, 새 값을 기다리는 동안 그 자리에 Bar를 세웁니다.
- **실패를 Skeleton으로 남기지 않습니다.** 내용을 받지 못하면 Skeleton을 없애고 이유와 다시 시도하는 방법을 문구로 알립니다 — [Writing Tone](../foundations/writing-tone.md)을 따릅니다.
- **화면 전체를 Skeleton으로 덮지 않습니다.** 이미 가진 내용은 그대로 보여주고, 기다리는 부분에만 씁니다.
- **Bar 색을 임의로 바꾸지 않습니다.** 표면이 Neutral과 Inverse 어느 쪽에도 맞지 않으면 opacity나 hex로 보정하지 않고 필요한 Tone을 먼저 보고합니다.
- **Shimmer 대신 깜빡임이나 회전을 쓰지 않습니다.** 기다림을 알리는 반복 motion은 Shimmer 하나로 통일합니다.

관련 값은 [Color](../foundations/color.json), [Opacity](../foundations/opacity.json), [Spacing](../foundations/spacing.json), [Radius](../foundations/radius.json), [Motion](../foundations/motion.md), 접근성 기준은 [Accessibility](../foundations/accessibility.md)를 참고합니다.
