# Button

텍스트 라벨로 사용자의 행동을 실행하는 버튼입니다. Neutral, Brand, Inverse, Outline, Subtle, Text 6종을 사용합니다.

## 구조

```text
Button (최소 48 × 48 hit area)
└── Surface
    ├── Spinner (Loading에서만)
    ├── Label
    └── Icon (선택, 앞 또는 뒤 1개)
```

Surface는 배경·테두리·라벨·아이콘을 담은 보이는 프레임입니다. 아래 사이즈·색·Pressed 축소는 모두 Surface에 적용하고, hit area는 Surface가 줄어들어도 그대로입니다.

## 변형

| 변형 | 용도 | 특징 |
|---|---|---|
| Neutral | 일반 화면의 주 액션 | 중립색 고강조 표면 |
| Brand | 브랜드가 중요한 주 액션 | 브랜드색 고강조 표면 |
| Inverse | 어두운 장면 위의 주 액션 | 흰 고강조 표면 |
| Outline | 보조 액션 | 흰 배경과 1px (`stroke.width.thin`) 테두리 |
| Subtle | 낮은 강조의 보조 액션 | 연한 중립색 표면 |
| Text | 건너뛰기·취소 등 최소 강조 액션 | 배경과 테두리 없음 |

## 공통 스펙

| 항목 | 값 | 토큰 |
|---|---|---|
| 정렬 | 라벨·아이콘을 수평·수직 중앙 정렬 | — |
| 라벨 폰트 | Pretendard Variable SemiBold 600 | `typography.button.*` |
| 아이콘 위치 | 라벨 앞 또는 뒤 1개 | — |
| 아이콘 크기 | 16 × 16px, 모든 사이즈 공통 | `icon.size.xs` |
| 아이콘 색 | 같은 상태의 라벨 색 | — |
| 아이콘 ↔ 라벨 간격 | 8px | `spacing.8` |
| Outline 테두리 | 1px, 레이아웃 크기에 포함 | `stroke.width.thin` |
| 그림자 | 없음 | — |

`spacing.6`은 S 사이즈의 세로 padding처럼 컴팩트한 간격에만 사용합니다. Loading에서는 라벨을 숨기고 Spinner만 두므로 둘 사이의 간격은 없습니다. 일반적인 아이콘과 라벨 사이에는 기본 inline 간격인 `spacing.8`을 사용합니다.

### 사이즈

표의 높이는 라벨 line-height와 세로 padding으로 계산한 **실제 프레임 높이**입니다. Outline은 `stroke.width.thin` 1px가 양쪽에 더해집니다.

| 사이즈 | 기본 높이 | Outline 높이 | 가로 / 세로 padding | 모서리 | 라벨 토큰 |
|---|---:|---:|---|---|---|
| S | 28px | 30px | 12px / 6px (`spacing.12` / `spacing.6`) | 12px `radius.md` | `typography.button.s` |
| M | 36px | 38px | 16px / 8px | 12px `radius.md` | `typography.button.m` |
| L | 44px | 46px | 20px / 12px | 16px `radius.lg` | `typography.button.l` |
| XL | 56px | 58px | 24px / 16px | 16px `radius.lg` | `typography.button.xl` |

### 너비

너비 모드는 `Hug`와 `Fill` 2가지입니다.

| 모드 | 계산 규칙 | 용도 |
|---|---|---|
| Hug | 라벨 실측 너비 + 좌우 padding + 선택 아이콘 너비 + 아이콘 간격 + Outline 테두리 | 내용에 맞게 너비가 변하는 버튼 |
| Fill | 부모가 제공하는 너비를 채우고 콘텐츠를 가운데 정렬 | 바텀 시트·다이얼로그처럼 가로로 채우는 버튼 |

`Hug`의 실제 너비는 다음 식으로 계산합니다.

```text
기본 너비 = 라벨 실측 너비 + (가로 padding × 2)
아이콘 포함 = 기본 너비 + icon.size.xs + spacing.8
Outline = 위 계산값 + (stroke.width.thin × 2)
Loading = 같은 버튼의 Default 상태 너비 그대로 (아이콘 포함이면 「아이콘 포함」 값, 아니면 「기본 너비」. 라벨·아이콘 자리를 Spinner가 차지하고 폭은 바뀌지 않음)
```

Pretendard Variable을 기준으로 검증한 예시입니다.

| 예시 | 계산 | 실제 너비 |
|---|---|---:|
| S Neutral `Continue` | 52 + (12 × 2) | 76px |
| S Outline `Continue` | 52 + (12 × 2) + (1 × 2) | 78px |
| XL Neutral `Continue` + 아이콘 | 68 + (24 × 2) + 16 + 8 | 140px |

**고정 프레임 너비를 Hug 스펙으로 사용하지 않습니다.** Figma나 구현의 프레임 너비가 위 산식과 다르면, 명시적으로 `Fill`을 쓰는 경우를 제외하고 라벨을 해당 폰트로 다시 측정해 산식에 맞춥니다.

## 상태

Pressed는 모든 변형에서 Surface를 95%로 줄여 누른 순간을 알립니다. Neutral은 배경색을 유지하고, Brand·Inverse·Outline·Subtle·Text는 색도 함께 바꿉니다. 표의 Surface 크기는 Default 대비 비율이며 시간과 동작 줄이기 처리는 [전환](#전환)을 따릅니다.

Loading은 라벨과 아이콘을 숨기고 그 자리에 [Spinner](#spinner)만 둡니다. 버튼의 너비·높이는 Default 그대로라 주변 레이아웃이 움직이지 않습니다. 접근성 이름은 라벨을 유지하고 처리 중 상태를 함께 알립니다.

### Neutral

| 상태 | Surface 크기 | 배경 | 라벨 | Spinner |
|---|---|---|---|---|
| Default | 100% | `gray.900` #2A3038 | `gray.50` #F9F9FA | — |
| Pressed | 95% | `gray.900` #2A3038 | `gray.50` #F9F9FA | — |
| Disabled | 100% | `gray.50` #F9F9FA | `fg.disabled` #DCDEE3 | — |
| Loading | 100% | `gray.900` #2A3038 | 숨김 | `gray.50` #F9F9FA |

라벨 대비는 12.645:1입니다.

### Brand

| 상태 | Surface 크기 | 배경 | 라벨 | Spinner |
|---|---|---|---|---|
| Default | 100% | `brand.primary` #F46B18 | `white` #FFFFFF | — |
| Pressed | 95% | `brand.primary-pressed` #B94208 | `white` #FFFFFF | — |
| Disabled | 100% | `gray.50` #F9F9FA | `fg.disabled` #DCDEE3 | — |
| Loading | 100% | `brand.primary` #F46B18 | 숨김 | `white` #FFFFFF |

`brand.primary`와 `white` 조합은 3.016:1로 일반 텍스트 4.5:1 기준에 미달하는 승인된 제품 예외입니다. 적용 범위와 검증 기록 방식은 [Accessibility의 Brand Button 예외](../foundations/accessibility.md#brand-button-예외)를 따릅니다. Pressed의 `brand.primary-pressed`와 `white`는 5.461:1로 기준을 충족합니다.

### Inverse

`gray.950` #1A1C20처럼 어두운 장면이나 Scrim 위에서 쓰는 주 액션입니다. 밝은 표면에서는 Neutral 또는 Brand를 씁니다.

| 상태 | Surface 크기 | 배경 | 라벨 | Spinner |
|---|---|---|---|---|
| Default | 100% | `white` #FFFFFF | `fg.neutral` #1A1C20 | — |
| Pressed | 95% | `gray.300` #EEEFF1 | `fg.neutral` #1A1C20 | — |
| Disabled | 100% | `white` #FFFFFF, `opacity.disabled` 35% | `fg.neutral` #1A1C20, `opacity.disabled` 35% | — |
| Loading | 100% | `white` #FFFFFF | 숨김 | `fg.neutral` #1A1C20 |

- 라벨 대비는 Default 17.061:1, Pressed 14.829:1입니다.
- 버튼 표면과 `gray.950` 배경의 대비는 17.061:1입니다. 배경이 이미지라면 버튼 뒤에 [Overlay](./overlay.md)를 두어 단색에 가까운 배경을 만듭니다.
- Disabled는 버튼 전체에 같은 불투명도를 적용합니다. 어두운 배경에서 `gray.50`처럼 밝은 Disabled 표면을 쓰면 활성 버튼과 구분되지 않기 때문입니다.
- 다른 변형의 색을 덮어써서 흰 버튼을 만들지 않고 Inverse를 사용합니다.

### Outline

| 상태 | Surface 크기 | 배경 | 테두리 | 라벨 | Spinner |
|---|---|---|---|---|---|
| Default | 100% | `white` #FFFFFF | `border.default` #848184 | `fg.neutral-muted` #555D6D | — |
| Pressed | 95% | `gray.100` #F7F8F9 | `border.default` #848184 | `fg.neutral-muted` #555D6D | — |
| Disabled | 100% | `gray.50` #F9F9FA | `border.disabled` #B7B4B8 | `fg.disabled` #DCDEE3 | — |
| Loading | 100% | `white` #FFFFFF | `border.default` #848184 | 숨김 | `fg.neutral-muted` #555D6D |

### Subtle

| 상태 | Surface 크기 | 배경 | 라벨 | Spinner |
|---|---|---|---|---|
| Default | 100% | `gray.100` #F7F8F9 | `fg.neutral-muted` #555D6D | — |
| Pressed | 95% | `gray.300` #EEEFF1 | `fg.neutral` #1A1C20 | — |
| Disabled | 100% | `gray.50` #F9F9FA | `gray.300` #EEEFF1 | — |
| Loading | 100% | `gray.100` #F7F8F9 | 숨김 | `fg.neutral-muted` #555D6D |

### Text

| 상태 | Surface 크기 | 라벨 | Spinner |
|---|---|---|---|
| Default | 100% | `fg.brand` #B94208 | — |
| Pressed | 95% | `fg.neutral` #1A1C20 | — |
| Disabled | 100% | `gray.300` #EEEFF1 | — |
| Loading | 100% | 숨김 | `fg.brand` #B94208 |

Text는 모든 상태에서 배경과 테두리가 없습니다.

### Loading + Disabled

Loading 중인 버튼을 함께 Disabled로 두면 Disabled 표면 위에 Spinner만 남깁니다.

| 변형 | 배경 | 테두리 | Spinner |
|---|---|---|---|
| Neutral · Brand · Subtle | `gray.50` #F9F9FA | — | `border.default` #848184 |
| Outline | `gray.50` #F9F9FA | `border.disabled` #B7B4B8 | `border.default` #848184 |
| Text | 없음 | — | `border.default` #848184 |

- 라벨과 아이콘은 Loading과 같이 숨기고 너비·높이는 Default 그대로 둡니다.
- 탭을 받지 않고 축소하지 않으며, focus 순서에서 제외합니다. 접근성 이름은 라벨을 유지하고 disabled와 처리 중 상태를 함께 알립니다.
- Spinner와 `gray.50` 배경의 대비는 3.659:1입니다.
- Inverse는 Loading 표현 전체에 `opacity.disabled` 35%를 적용합니다.

### 전환

Pressed의 95%는 `motion.scale.pressed`이며 Surface의 중심점을 고정한 채 `motion.duration.pressed` 150ms · `motion.easing.easing`으로 줄어들고 같은 시간으로 돌아옵니다. 색 전환은 `motion.duration.color` 150ms · `motion.easing.easing`입니다. Loading과 Disabled는 축소하지 않습니다. 동작 줄이기가 켜져 있으면 축소 대신 Neutral은 Surface 위에 `color.white`를 `opacity.pressed-shade` 8%로 덮어 눌림을 알립니다(Brand·Inverse·Outline·Subtle·Text는 축소 없이 위 표의 색 변화만). Spinner 회전은 동작 줄이기에서도 유지합니다 — [Motion](../foundations/motion.md) 참고.

- 막은 Surface와 같은 radius로 Surface만 덮고 라벨·아이콘 색은 바꾸지 않습니다. `motion.duration.pressed` 150ms · `motion.easing.easing`으로 나타나고 사라집니다.
- 막이 덮인 Neutral 표면은 #3B4148로 라벨과 9.805:1입니다.
- 축소는 Surface 전체에 한 번만 적용합니다. 라벨과 아이콘을 따로 줄이지 않고, 주변 레이아웃과 hit area는 움직이지 않습니다.

### Spinner

Loading의 Spinner는 [Spinner](./spinner.md)의 S입니다. 단독으로 쓰는 Spinner의 Size와 Tone은 그 문서를 따릅니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| 크기 | 12 × 12px | `spacing.12` |
| 선 두께 | 1.5px | `stroke.width.regular` |
| 배치 | 라벨·아이콘을 대체하고 Surface 중앙 정렬 | — |
| 회전 | 한 바퀴 1000ms, 등속, 끝없이 반복 | `motion.duration.spinner`, `motion.easing.linear` |

동작 줄이기에서도 회전을 유지합니다 — 진행 중임을 알리는 유일한 수단이기 때문입니다.

### Focused

Focused는 위 상태의 색·크기·Spinner를 유지한 채 focusable hit area 바깥에 ring을 더합니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| Inner ring | 2px solid, `white` #FFFFFF | `stroke.width.strong`, `color.white` |
| Outer ring | 2px solid, `border.strong` #141115 | `stroke.width.strong`, `color.border.strong` |
| Ring 사이 간격 | 0px | `spacing.0` |
| 전체 외곽 범위 | 4px | `spacing.4` |
| 형태 | focusable hit area의 바깥 윤곽을 따름 | 버튼과 같은 radius |

- Default·Pressed·Loading은 Focused와 결합할 수 있습니다. Pressed에서 Surface가 줄어도 ring은 hit area를 따라 그대로 둡니다.
- Disabled와 Loading + Disabled는 focus 순서에서 제외하고 ring을 표시하지 않습니다.
- Text도 라벨 글자만 두르지 않고 최소 48 × 48 focusable hit area를 두릅니다.
- ring은 keyboard focus에만 표시합니다. 플랫폼별 적용은 [Accessibility의 Focus indicator](../foundations/accessibility.md#focus-indicator)를 따릅니다.

## 사용 가이드

- **한 화면의 최상위 버튼은 Neutral·Brand·Inverse 중 하나만** 둡니다. 어두운 장면에서는 Inverse를 씁니다.
- **모든 사이즈의 hit area는 최소 48 × 48입니다.** S·M·L의 시각 높이는 유지하고 부모 control이나 투명 padding으로 `spacing.48`을 확보합니다 — [Accessibility](../foundations/accessibility.md) 참고.
- **버튼 너비는 라벨을 실제 폰트로 측정해 계산합니다.** 텍스트를 바꾸면서 이전 고정 너비를 유지하지 않습니다.
- **Fill 버튼에서도 좌우 padding을 보장합니다.** 번역으로 라벨이 길어지면 줄바꿈하지 말고 상위 레이아웃을 조정합니다.
- **Pressed에서는 Surface의 중심점을 유지한 채 95%로 축소합니다.** 주변 레이아웃은 움직이지 않습니다.
- **Loading에서는 라벨을 숨기고 Spinner만 돌립니다.** 무엇을 기다리는지는 접근성 이름과 버튼을 누르기 전 문맥이 알리고, 너비는 바뀌지 않습니다.
- **Disabled만으로 이유를 설명하지 않습니다.** 누를 수 없는 이유를 가까운 문구로 함께 안내합니다.
- **라벨은 `foundations/writing-tone.md`를 따릅니다.** 기능 이름보다 목적을 말하고 마침표를 붙이지 않습니다.

아이콘만 사용하는 액션은 [Round Button](./round-button.md)을 참고합니다.
