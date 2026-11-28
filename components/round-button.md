# Round Button

아이콘 하나로 자주 쓰는 명확한 행동을 실행하는 원형 버튼입니다. Neutral, Brand, Overlay 3종을 사용합니다.

## 구조

```text
Round Button
└── Icon
    └── Spinner (Loading에서 Icon을 대체)
```

## 변형

| 변형 | 용도 | 특징 |
|---|---|---|
| Neutral | 일반적인 아이콘 액션 | 중립색 아이콘 |
| Brand | 브랜드 강조가 필요한 아이콘 액션 | 브랜드색 아이콘 |
| Overlay | 어두운 장면·이미지 위의 아이콘 액션 | 배경 없음, 흰 아이콘 |

변형을 정하지 않으면 Neutral, 사이즈를 정하지 않으면 M입니다.

## 공통 스펙

| 항목 | 값 | 토큰 |
|---|---|---|
| 형태 | 정사각 프레임의 완전한 원 | `radius.full` |
| 배경 | Neutral·Brand `gray.100` #F7F8F9, Overlay 없음 | `color.gray.100` |
| 아이콘 정렬 | 수평·수직 중앙 | — |
| 아이콘 에셋 | `padding` 변형 | `icon.$extensions.com.libitum.iconography.variants.padding` |
| 테두리·그림자 | 없음 | — |

### 사이즈

가로와 세로는 항상 같은 고정값입니다. 아이콘의 실측 크기와 관계없이 외곽 프레임을 늘리거나 줄이지 않습니다.

| 사이즈 | 버튼 | 아이콘 | 토큰 |
|---|---:|---:|---|
| S | 28 × 28px | 16 × 16px | `icon.size.xs` |
| M | 36 × 36px | 18 × 18px | 현재 대응 토큰 없음 |
| L | 44 × 44px | 20 × 20px | `icon.size.sm` |
| XL | 56 × 56px | 24 × 24px | `icon.size.md` |

## 상태

### Neutral

| 상태 | 버튼 크기 | 배경 | 아이콘·Spinner |
|---|---|---|---|
| Default | 100% | `gray.100` #F7F8F9 | 아이콘 `fg.neutral-subtle` #868B94 |
| Pressed | 95% | `gray.100` #F7F8F9 | 아이콘 `fg.neutral-subtle` #868B94 |
| Disabled | 100% | `gray.50` #F9F9FA | 아이콘 `gray.500` #D1D3D8, `opacity.disabled` 35% |
| Loading | 100% | `gray.100` #F7F8F9 | Spinner `fg.neutral-subtle` #868B94 |

### Brand

| 상태 | 버튼 크기 | 배경 | 아이콘·Spinner |
|---|---|---|---|
| Default | 100% | `gray.100` #F7F8F9 | 아이콘 `brand.primary` #F46B18 |
| Pressed | 95% | `gray.100` #F7F8F9 | 아이콘 `brand.primary` #F46B18 |
| Disabled | 100% | `gray.50` #F9F9FA | 아이콘 `brand.reward-disabled-surface` #FFF0E6, `opacity.disabled` 35% |
| Loading | 100% | `gray.100` #F7F8F9 | Spinner `brand.primary` #F46B18 |

Brand 아이콘은 `gray.100` 배경과 2.836:1로 그래픽 기준 3:1에 미달하는 승인된 예외입니다 — [Accessibility의 시각 예외](../foundations/accessibility.md#시각-예외) 참고.

### Overlay

| 상태 | 버튼 크기 | 배경 | 아이콘·Spinner |
|---|---|---|---|
| Default | 100% | 없음 | 아이콘 `white` #FFFFFF |
| Pressed | 95% | `white` #FFFFFF, `opacity.pressed-overlay` 16% | 아이콘 `white` #FFFFFF |
| Disabled | 100% | 없음 | 아이콘 `gray.500` #D1D3D8, `opacity.disabled` 35% |
| Loading | 100% | 없음 | Spinner `white` #FFFFFF |

- `gray.950` #1A1C20처럼 어두운 단색 장면 위에서만 사용합니다. 흰 아이콘과 `gray.950`의 대비는 17.061:1입니다.
- 이미지 위에 둘 때는 아이콘 주변 모든 픽셀에서 3:1을 확인하거나 [Overlay](./overlay.md)로 배경을 어둡게 만듭니다.
- Disabled 아이콘은 Neutral과 같은 `gray.500`에 `opacity.disabled`를 적용합니다. `gray.950` 위 합성 색은 #5A5C60, 대비는 2.547:1이며 Disabled의 수치 대비 예외에 해당합니다 — [Accessibility](../foundations/accessibility.md) 참고.
- 비활성 아이콘의 불투명도는 `opacity.disabled`를 사용합니다. 다른 값으로 바꾸지 않습니다.

### Disabled + Loading

Disabled와 Loading이 함께 주어지면 Icon 대신 Spinner를 유지하고, 동작과 semantics는 Disabled를 따릅니다.

| 변형 | 버튼 크기 | 배경 | Spinner |
|---|---|---|---|
| Neutral | 100% | `gray.50` #F9F9FA | `border.default` #848184, 불투명도 100% |
| Brand | 100% | `gray.50` #F9F9FA | `border.default` #848184, 불투명도 100% |
| Overlay | 100% | 없음 | `white` #FFFFFF, 불투명도 100% |

- Spinner에는 `opacity.disabled`를 적용하지 않습니다. 처리 중임을 알리는 유일한 표시이므로 흐리게 하지 않습니다.
- `border.default` Spinner와 `gray.50` 배경의 대비는 3.659:1로 그래픽 기준 3:1을 충족합니다.
- 누를 수 없고 focus 순서에서 제외하며 ring을 표시하지 않습니다. 보조 기술에는 disabled state와 처리 중 상태를 함께 알립니다.

### 전환

Pressed의 95%는 `motion.scale.pressed`이며 중심점을 고정한 채 `motion.duration.pressed` 150ms · `motion.easing.easing`으로 줄어들고 같은 시간으로 돌아옵니다. 색 전환은 `motion.duration.color` 150ms · `motion.easing.easing`입니다. Loading과 Disabled는 축소하지 않습니다. 동작 줄이기가 켜져 있으면 축소 대신 Surface 위에 `color.black`을 `opacity.pressed-shade` 8%로 덮어 눌림을 알립니다(Overlay 변형은 기존 `opacity.pressed-overlay` 그대로). Spinner 회전은 동작 줄이기에서도 유지합니다 — [Motion](../foundations/motion.md) 참고.

### Spinner

Loading의 Spinner는 [Spinner](./spinner.md)의 S입니다. 단독으로 쓰는 Spinner의 Size와 Tone은 그 문서를 따릅니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| 크기 | 12 × 12px | `spacing.12` |
| 선 두께 | 1.5px | `stroke.width.regular` |
| 형태 | 원 둘레의 4분의 1을 비운 호 | `radius.full` |
| 배치 | 아이콘을 대체하고 중앙 정렬 | — |
| 회전 | 한 바퀴 1000ms, 등속, 끝없이 반복 | `motion.duration.spinner`, `motion.easing.linear` |

### Focused

Focused는 Default·Pressed·Loading 위에 결합되며(Disabled + Loading 제외), focusable hit area 바깥에 공통 ring을 더합니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| Inner ring | 2px solid, `white` #FFFFFF | `stroke.width.strong`, `color.white` |
| Outer ring | 2px solid, `border.strong` #141115 | `stroke.width.strong`, `color.border.strong` |
| Ring 사이 간격 | 0px | `spacing.0` |
| 전체 외곽 범위 | 4px | `spacing.4` |
| 형태 | 원형 focusable hit area의 바깥 윤곽을 따름 | `radius.full` |

S·M·L은 48 × 48 focusable hit area를, XL은 56 × 56 버튼 프레임을 ring으로 두릅니다. Disabled는 focus 순서에서 제외하고 ring을 표시하지 않습니다 — [Accessibility](../foundations/accessibility.md) 참고.

## 사용 가이드

- **아이콘만으로 행동이 분명할 때만** 씁니다. 설명이 필요하면 [Button](./button.md)의 라벨을 사용합니다.
- **접근성 이름을 반드시 제공합니다.** 화면에 라벨이 없어도 보조 기술에는 행동의 목적이 전달되어야 합니다 — [Accessibility](../foundations/accessibility.md) 참고.
- **S·M·L의 시각 크기를 hit area로 사용하지 않습니다.** 별도 영역으로 `spacing.48`의 최소 48 × 48을 확보합니다.
- **Pressed에서는 중심점을 유지한 채 95%로 축소합니다.** 주변 레이아웃은 움직이지 않습니다.
- **Loading에서는 Icon만 Spinner로 교체합니다.** 접근성 이름은 유지하고 처리 중 상태를 함께 알립니다. Loading 중에는 누름을 받지 않습니다.
