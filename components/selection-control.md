# Selection Control

행이나 카드 안에서 그 항목이 선택되었는지 보여주는 낱개 표시입니다. 하나만 고르는 Radio와 여러 개를 고르는 Checkbox 두 가지가 있으며, 신고 사유 목록·요금제 카드·`다시 보지 않기` 줄처럼 선택 표시가 Label 옆에 따로 보여야 하는 자리에 씁니다. Selection Control은 혼자 눌리지 않고, 자신을 담은 행이나 카드 전체가 하나의 control이 됩니다.

## 구조

```text
Selection Control
├── Radio
│   ├── Ring
│   └── Dot (Selected에서 표시)
└── Checkbox
    ├── Box
    └── Tick (Selected에서 표시)
```

Selection Control은 선택 표시만 포함합니다. Label과 설명, 누르는 영역, Pressed 표현은 Selection Control을 담은 행이나 카드가 소유합니다.

## 옵션

각 옵션은 독립적으로 조합합니다. 조합 전체를 별도 variant로 만들지 않습니다.

| 옵션 | 값 | 용도 |
|---|---|---|
| Type | Radio / Checkbox | 하나만 고르는지, 여러 개를 고르는지 |
| Selection | Unselected / Selected | 현재 선택 여부 |
| Availability | Enabled / Disabled | 지금 바꿀 수 있는지 |

### 조합 규칙

- Radio는 2개 이상을 한 그룹으로 묶어 씁니다. 하나만 놓인 Radio는 만들지 않습니다.
- Checkbox는 하나만 둘 수도 있고 여러 개를 나열할 수도 있습니다.
- 한 그룹 안에서 Radio와 Checkbox를 섞지 않습니다.
- Type은 모양으로 구분합니다. Radio는 원과 점, Checkbox는 둥근 사각형과 체크입니다. 원형 Checkbox나 사각형 Radio는 만들지 않습니다.
- Checkbox에는 일부만 선택된 중간 상태를 정의하지 않습니다.
- 크기는 하나입니다. 놓이는 자리에 따라 키우거나 줄이지 않습니다.

## 공통 스펙

| 항목 | 값 | 토큰 |
|---|---|---|
| 크기 | 20 × 20px | `icon.size.sm` |
| 선 두께 | 2px, 모든 상태에서 크기에 포함 | `stroke.width.strong` |
| 안쪽 면 | `white` #FFFFFF | `color.white` |
| 그림자 | 없음 | — |
| hit area | Selection Control을 담은 행·카드 전체, 최소 48 × 48px | `spacing.48` |

### Radio

| 항목 | 값 | 토큰 |
|---|---|---|
| Ring 모서리 | 원형 | `radius.full` |
| Dot 크기 | 8 × 8px, Ring의 가운데 | `spacing.8` |
| Dot 모서리 | 원형 | `radius.full` |
| Ring ↔ Dot 간격 | 4px | `spacing.4` |

```text
크기 = (stroke.width.strong × 2) + (spacing.4 × 2) + spacing.8
```

### Checkbox

| 항목 | 값 | 토큰 |
|---|---|---|
| Box 모서리 | 6px | `radius.sm` |
| Tick | `8-ui/tick`, 16 × 16px, Box의 가운데 | `icon.size.xs` |
| Tick 에셋 | `padding` 변형 | `icon.$extensions.com.libitum.iconography.variants.padding` |

```text
크기 = (stroke.width.strong × 2) + icon.size.xs
```

Selected의 Box는 테두리와 같은 색으로 면을 채우므로 Tick은 선 안쪽 16px 영역에 정확히 들어갑니다.

### Label과 함께 쓰는 줄

Selection Control과 Label만으로 한 줄을 만들 때는 다음 값을 씁니다. 카드나 다른 행 안에 넣을 때는 그 컴포넌트의 간격을 따릅니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| 최소 높이 | 48px | `spacing.48` |
| Selection Control ↔ Label 간격 | 12px | `spacing.12` |
| 배치 | Selection Control이 시작 가장자리, Label이 남는 너비를 채움 | — |
| Label 폰트 | Pretendard Variable Medium 500, 16px / 24px / 0px, `fg.neutral` #1A1C20 | `typography.body.l`, `color.fg.neutral` |
| Label 줄 수 | 제한 없음, 단어 경계에서 줄바꿈 | — |
| 세로 정렬 | Label이 한 줄이면 중앙, 여러 줄이면 Selection Control을 첫 줄의 가운데에 맞춤 | — |

Label line-height 24px이 Selection Control 20px보다 크므로 첫 줄 가운데에 맞추면 위아래로 2px씩 남습니다.

## 상태

| 상태 | Radio | Checkbox |
|---|---|---|
| Unselected | Ring `border.default` #848184, 안쪽 면 `white` #FFFFFF, Dot 없음 | Box 테두리 `border.default` #848184, 안쪽 면 `white` #FFFFFF, Tick 없음 |
| Selected | Ring `brand.strong` #B94208, 안쪽 면 `white` #FFFFFF, Dot `brand.strong` #B94208 | Box 테두리·면 `brand.strong` #B94208, Tick `fg.neutral-inverted` #FFFFFF |
| Disabled | Ring `border.disabled` #B7B4B8, 안쪽 면 `gray.50` #F9F9FA, Dot 없음 | Box 테두리 `border.disabled` #B7B4B8, 안쪽 면 `gray.50` #F9F9FA, Tick 없음 |
| Disabled + Selected | Ring `border.disabled` #B7B4B8, 안쪽 면 `gray.50` #F9F9FA, Dot `fg.disabled` #DCDEE3 | Box 테두리 `border.disabled` #B7B4B8, 안쪽 면 `gray.50` #F9F9FA, Tick `fg.disabled` #DCDEE3 |

- Selected는 색과 함께 Dot이나 Tick이 나타납니다. 선택 여부를 색만으로 알리지 않습니다.
- Selection Control에는 Pressed 표현이 없습니다. 누르는 동안의 표현은 행이나 카드가 맡고 Selection Control은 Unselected나 Selected의 모습을 유지합니다.
- Disabled + Selected의 Checkbox는 면을 채우지 않고 Tick만 남깁니다. Radio와 같은 방식으로 흐려져 두 Type의 Disabled가 한 목록에서 같아 보입니다.
- Dot과 Tick은 전환과 함께 바로 표시하고 크기·위치 animation은 사용하지 않습니다.
- 색 전환은 `motion.duration.color` 150ms와 `motion.easing.easing`을 사용합니다. 동작 줄이기가 켜져 있어도 그대로 유지합니다.

### 대비

| 조합 | 대비 |
|---|---:|
| Unselected Ring·Box 테두리 ↔ 안쪽 면 `white` | 3.850:1 |
| Unselected Ring·Box 테두리 ↔ `gray.100` 표면 | 3.621:1 |
| Unselected Ring·Box 테두리 ↔ `background.elevated` 표면 | 3.531:1 |
| Selected Ring·Dot ↔ 안쪽 면 `white` | 5.461:1 |
| Selected Ring·Box ↔ `gray.100` 표면 | 5.136:1 |
| Selected Ring·Box ↔ `background.elevated` 표면 | 5.008:1 |
| Selected Tick ↔ Box 면 | 5.461:1 |
| Label ↔ `white` 표면 | 17.061:1 |

Ring·Box 테두리·Dot·Tick은 control 경계와 상태를 나타내므로 3:1을 적용합니다. `white` 표면, 행의 Pressed 배경으로 쓰는 `gray.100` #F7F8F9, 선택된 행의 배경으로 쓰는 `background.elevated` #FFF3EA 위에서 모두 기준을 충족합니다.

다음 색은 기준에 미달하므로 Selection Control에 쓰지 않습니다.

| 조합 | 대비 | 기준 |
|---|---:|---:|
| Unselected 테두리 `gray.400` #DCDEE3 ↔ `white` | 1.346:1 | 3:1 |
| Unselected 테두리 `gray.500` #D1D3D8 ↔ `white` | 1.498:1 | 3:1 |
| Unselected 테두리 `gray.600` #B0B3BA ↔ `white` | 2.099:1 | 3:1 |
| Selected `brand.primary` #F46B18 ↔ `background.elevated` 표면 | 2.766:1 | 3:1 |

`brand.primary`는 `white` 표면에서는 3.016:1이지만 선택된 행이 `background.elevated`로 바뀌면 미달하므로, 표면과 관계없이 `brand.strong`을 씁니다. Disabled는 수치 대비의 예외이며, 고를 수 없는 이유를 가까운 문구로 안내합니다.

### Focus indicator

Selection Control은 focus를 받지 않습니다. Focused는 Selection Control을 담은 행이나 카드의 바깥 윤곽에 공통 focus ring을 더합니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| Inner ring | 2px solid, `white` #FFFFFF | `stroke.width.strong`, `color.white` |
| Outer ring | 2px solid, `border.strong` #141115 | `stroke.width.strong`, `color.border.strong` |
| Ring 사이 간격 | 0px | `spacing.0` |
| 전체 외곽 범위 | 4px | `spacing.4` |
| 형태 | 행·카드의 바깥 윤곽을 따름 | 해당 행·카드의 radius |

- ring은 keyboard focus에만 표시합니다. 플랫폼별 적용은 [Accessibility의 Focus indicator](../foundations/accessibility.md#focus-indicator)를 따릅니다.
- Selection Control 둘레에 ring을 따로 그리지 않습니다. 행 전체가 하나의 focus 대상입니다.
- Disabled는 focus 순서에서 제외하고 ring을 표시하지 않습니다.

## 동작

### Radio

| 입력·조건 | 결과 |
|---|---|
| 행을 탭·클릭 | 해당 Radio를 Selected로, 같은 그룹의 이전 Selected를 Unselected로 전환 |
| Selected인 행을 다시 탭 | Selected 유지 |
| Tab | 그룹에 들어오면 Selected인 행, 없으면 첫 행에 focus. 다시 Tab이면 그룹 밖으로 이동 |
| 방향키 | 이전·다음 행으로 focus와 선택을 함께 이동 |
| Space | focus를 받은 행을 선택 |

### Checkbox

| 입력·조건 | 결과 |
|---|---|
| 행을 탭·클릭·Space | 해당 Checkbox의 Selected를 켜고 끔 |
| Tab | 행마다 순서대로 focus |

### 공통

| 입력·조건 | 결과 |
|---|---|
| Label을 탭·클릭 | Selection Control을 누른 것과 같은 결과 |
| Disabled | 입력·focus를 허용하지 않음 |

Selection Control은 선택만 바꿉니다. 선택을 확정하거나 화면을 넘기는 일은 같은 표면의 [Button](./button.md)이 맡습니다. 선택이 필요한데 아무것도 고르지 않았다면 그 Button을 Disabled로 두고 이유를 가까운 문구로 안내합니다.

## 접근성

- **행 전체가 하나의 control입니다.** Selection Control과 Label, 설명을 접근성 node 하나로 묶고 Selection Control은 접근성 트리에서 숨깁니다. Selection Control만 누를 수 있게 만들지 않습니다.
- **최소 hit area는 48 × 48입니다.** 보이는 크기는 20px이므로 행이나 카드 전체를 hit area로 씁니다. Label과 함께 쓰는 줄은 최소 높이 48px로 기준을 충족합니다 — [Accessibility](../foundations/accessibility.md) 참고.
- **Radio는 radio group으로 묶습니다.** 그룹에 `신고 사유`처럼 무엇을 고르는지 알리는 접근성 이름을 연결하고, 각 행은 radio role과 checked state를 제공합니다. 보조 기술이 전체 개수와 현재 위치를 알 수 있어야 합니다.
- **Checkbox는 checkbox role과 checked state를 제공합니다.** 여러 개를 나열하면 그룹으로 묶고 이름을 붙입니다. 하나만 두면 Label이 곧 접근성 이름입니다.
- **정적인 요소에 탭 동작만 붙이지 않습니다.** 플랫폼의 native radio·checkbox나 대응하는 접근성 API를 사용합니다.
- **선택 여부는 state로 전달합니다.** state를 쓸 수 없는 환경에서만 이름 뒤에 `선택됨`을 UI 언어로 붙입니다.
- **Selected를 색만으로 알리지 않습니다.** Dot과 Tick이 함께 나타나며 Type은 원과 사각형으로 구분합니다.
- **Disabled만으로 이유를 설명하지 않습니다.** `프리미엄 플랜에서 고를 수 있어요`처럼 고를 수 없는 이유를 가까운 문구로 알립니다.
- **글자 크기를 키워도 Selection Control의 크기는 유지합니다.** Label이 여러 줄로 늘어나면 행의 높이를 늘리고 Selection Control은 첫 줄에 맞춥니다.
- **RTL에서는 방향을 논리적으로 따릅니다.** Selection Control이 논리적 시작 가장자리로 이동합니다. Tick은 좌우를 뒤집지 않습니다.

## 확장

Selection Control은 선택 표시만 소유하고, 화면의 요구는 다음 규칙으로 확장합니다.

1. **Label·설명·가격은 상위 행이나 카드가 조합합니다.** Selection Control에 slot을 추가하지 않습니다.
2. **새 Size는 `icon.size.*`에서 고릅니다.** Radio의 Dot과 간격, Checkbox의 Tick을 `spacing`·`icon.size.*` 토큰으로 다시 계산하고 산식이 맞는지 확인합니다.
3. **중간 상태가 필요하면 Checkbox의 Selection 값으로 추가합니다.** 글리프와 보조 기술에 전달할 mixed state를 함께 정합니다.
4. **사진이나 어두운 표면 위의 Selection Control은 모든 상태를 정의합니다.** 가능한 모든 배경에서 경계 3:1을 확인하고, 기준을 충족하는 토큰이 없으면 임의 hex나 opacity로 만들지 않고 보고합니다.
5. **판정을 보여야 하면 [Option Selector](./option-selector.md)를 사용합니다.** Selection Control에 Correct·Incorrect를 추가하지 않습니다.

## 사용 가이드

- **선택 표시가 Label 옆에 따로 보여야 할 때 사용합니다.** 설명이나 가격이 붙은 행, 선택 표시를 모서리에 두는 [Card](./card.md)에 넣습니다.
- **학습 문제의 텍스트 선택지에는 [Option Selector](./option-selector.md)를 사용합니다.** Option Item은 표면 전체가 선택을 나타내고 Selected에서만 체크 Indicator를 보이지만, Selection Control은 Unselected에서도 빈 표시를 보여 고를 수 있는 항목임을 알립니다. 한 Option Item 안에 Selection Control을 넣지 않습니다.
- **즉시 적용되는 설정에는 [Toggle](./toggle.md)을 사용합니다.** Checkbox는 확정 Button과 함께 쓰는 선택입니다.
- **화면의 보기 조건을 바로 바꿀 때는 [Chip](./chip.md)이나 [Segmented Control](./segmented-control.md)을 사용합니다.**
- **하나만 고르면 Radio, 여러 개를 고르면 Checkbox를 사용합니다.** 모양이 고를 수 있는 수를 알리므로 바꿔 쓰지 않습니다.
- **Radio 그룹에는 기본 선택을 둡니다.** 사용자에게 유리하거나 가장 자주 쓰는 항목을 미리 고르고, 고르지 않는 것도 답이라면 `선택 안 함`을 항목으로 둡니다.
- **Checkbox의 Label은 선택하면 무엇이 되는지 말합니다.** `다시 보지 않기`처럼 긍정문으로 쓰고 마침표를 붙이지 않습니다 — [Writing Tone](../foundations/writing-tone.md) 참고.
- **한 목록에서 Selection Control의 위치를 맞춥니다.** 행마다 시작과 끝을 섞지 않습니다.

색·간격·선 두께·모서리·동작은 [Color](../foundations/color.json), [Spacing](../foundations/spacing.json), [Stroke](../foundations/stroke.json), [Radius](../foundations/radius.json), [Motion](../foundations/motion.json), 타이포그래피는 [Typography](../foundations/typography.json), 아이콘은 [Iconography](../foundations/iconography.json), 접근성은 [Accessibility](../foundations/accessibility.md), 문구는 [Writing Tone](../foundations/writing-tone.md)을 참고합니다.
