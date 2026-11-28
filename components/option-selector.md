# Option Selector

주어진 텍스트 선택지 중 답이나 응답을 고르는 control입니다. 회화 응답 고르기, 빈칸에 들어갈 표현 고르기처럼 2개 이상의 선택지를 한 묶음으로 보여줄 때 씁니다. 선택지 하나는 Option Item이며, Option Selector는 Option Item의 묶음과 선택·확정·판정 표시 규칙을 소유합니다.

## 구조

```text
Option Selector
├── Group label (필수, 문제 영역에 둘 수 있음)
└── Option list
    └── Option Item × 2개 이상
        ├── Leading icon (선택)
        ├── Text
        │   ├── Romanization (선택, Label 위)
        │   ├── Label
        │   └── Meaning (선택, Label 아래)
        └── Indicator (Selected·Correct·Incorrect에서 표시)
```

Group label은 무엇을 고르는지 알리는 질문이나 지시문입니다. 화면 흐름상 문제 영역에 따로 두어도 Option list와 programmatically 연결합니다.

## 옵션

각 옵션은 독립적으로 조합합니다. 조합 전체를 별도 variant로 만들지 않습니다.

| 옵션 | 값 | 용도 |
|---|---|---|
| Variant | Filled / Outlined / Outlined-subtle | 놓이는 배경에 맞는 Option Item 표면 |
| Size | S / M / L | 선택지의 밀도와 강조 수준 |
| Selection | Single / Multiple | 고를 수 있는 선택지 수 |
| Commit | Deferred / Immediate | 선택을 확정하는 시점 |
| Layout | Stack / Grid | 선택지 배치 |
| Leading icon | None / Icon | Label의 뜻을 돕는 장식 그림 |
| Romanization | Off / On | Label 위에 두는 읽는 법(로마자) 한 줄 |
| Meaning | Off / On | Label 아래에 두는 뜻 한 줄 |
| Feedback | None / Correct / Incorrect | 확정 뒤 Option Item에 보이는 판정 |
| Alignment | Center / Start | Label 정렬 |
| Content language | UI language / Learning language | Label의 언어 semantics |

Romanization·Meaning·Feedback·Leading icon은 Option Item마다 정합니다. Romanization과 Meaning을 묶어 보조 줄이라 부릅니다.

### 조합 규칙

- Multiple은 Deferred만 사용합니다. 여러 개를 고른 뒤 제출 Button으로 확정합니다.
- Immediate는 Single에만 사용합니다. 선택하는 순간 답을 제출하거나 다음 대화로 넘어갑니다.
- 한 Option Selector 안에서 Variant와 Size를 섞지 않습니다.
- Option Item은 2개 이상 둡니다. 확정을 마쳐 결과만 보여주는 Option Selector는 Option Item 1개도 허용합니다.
- Option Item에는 텍스트 Label, 선택적인 Leading icon, 선택적인 보조 줄만 둡니다. 이미지·오디오 재생·긴 설명이 필요한 선택지는 Option Item에 slot을 더하지 않고 전용 선택 컴포넌트로 분리합니다.
- 보조 줄은 Outlined와 Outlined-subtle에만 씁니다. 보조 줄의 `fg.neutral-muted`는 Filled의 `gray.950` 배경에서 2.578:1로 기준에 미달합니다.
- Feedback은 확정한 뒤에만, Outlined와 Outlined-subtle에만 씁니다. Filled에는 판정 표면에 대응하는 색이 없으므로 Feedback을 쓰지 않습니다.
- Feedback이 Correct나 Incorrect인 Option Item은 입력과 focus를 받지 않습니다. 판정 표현은 Selected·Disabled 표현보다 우선합니다.
- 한 Option Selector 안에서 Option Item마다 Leading icon 유무나 Alignment를 다르게 섞지 않습니다. 아이콘을 쓰면 모든 Option Item에 둡니다.
- Leading icon을 쓰면 Alignment는 Start를 기본으로 합니다. 아이콘과 Label이 세로로 맞아 목록을 훑기 쉽기 때문입니다.
- Grid는 모든 Label이 2열 너비에서 두 줄 이하일 때만 사용합니다. 번역·학습 콘텐츠 길이를 미리 알 수 없으면 Stack을 사용합니다.

## 공통 스펙

| 항목 | 값 | 토큰 |
|---|---|---|
| 너비 | Stack은 부모 너비, Grid는 열 너비를 채움 | — |
| 최소 높이 | Size별 값, 콘텐츠에 맞게 늘어남 | — |
| 가로·세로 padding | Size별 값 | — |
| 테두리 영역 | 2px, 모든 상태에서 레이아웃 크기에 포함 | `stroke.width.strong` |
| Indicator 자리 | Center는 좌우 양쪽, Start는 끝 쪽에만 Indicator 크기와 간격 8px을 확보 | `spacing.8` |
| Indicator | `8-ui/tick`, Incorrect는 `8-ui/cross`, `padding` 에셋, 끝 가장자리, 크기는 Size별 값 | `icon.$extensions.com.libitum.iconography.variants.padding` |
| Label 정렬 | Center는 가로·세로 중앙, Start는 시작 가장자리·세로 중앙 | — |
| Leading icon 크기 | 높이는 Indicator 크기, 너비는 높이의 10/7 | 비율은 현재 대응 토큰 없음 |
| Leading icon ↔ Text 간격 | 8px | `spacing.8` |
| Leading icon 색 | 그림 자체의 색을 유지, Disabled에서는 35% | `opacity.disabled` |
| Label 폰트 | Size별 값 | — |
| Label 줄 수 | 제한 없음, 단어 경계에서 줄바꿈 | — |
| 보조 줄 폰트 | Pretendard Variable Medium 500, 12px / 18px / 0px. Romanization은 italic | `typography.body.s` |
| 보조 줄 정렬·줄 수 | Label과 같은 정렬, 제한 없음 | — |
| Label ↔ 보조 줄 간격 | 2px | `spacing.2` |
| 보조 줄이 있을 때 세로 padding | Size별 값 | — |
| 모서리 | Size별 값 | — |
| 그림자 | 없음 | — |

높이와 Label 너비는 다음 식으로 계산합니다.

```text
Text 높이 = Label 높이 + 보조 줄마다 (보조 줄 높이 + spacing.2)
높이 = max(최소 높이, Text 높이 + (세로 padding × 2) + (stroke.width.strong × 2))
Text 최대 너비 (Center) = Option Item 너비 − (stroke.width.strong + 가로 padding + Indicator 크기 + spacing.8) × 2
Text 최대 너비 (Start) = Option Item 너비 − (stroke.width.strong + 가로 padding) × 2 − (Indicator 크기 + spacing.8)
Text 최대 너비 (Leading icon 사용) = 위 값 − (Leading icon 너비 + spacing.8)
```

Center에서 Leading icon을 쓰면 Leading icon과 Text를 한 묶음으로 가운데 정렬합니다. Leading icon은 국기처럼 Label의 뜻을 돕는 장식 그림이며 Label 색으로 칠하지 않습니다.

보조 줄은 Label과 한 묶음으로 세로 중앙에 둡니다. Romanization은 Label 위, Meaning은 Label 아래이며 둘을 함께 쓰면 Romanization → Label → Meaning 순서입니다. 보조 줄이 있는 Option Item은 위 식의 세로 padding에 Size 표의 「보조 줄이 있을 때 세로 padding」을 써서, 줄 수가 늘어난 만큼 높이가 지나치게 커지지 않게 합니다.

보조 줄 없이 Label이 한 줄이면 높이는 Size 표의 최소 높이와 같습니다. Indicator 자리는 선택 여부와 관계없이 양쪽에 확보하므로 Selected가 되어도 Label 위치가 변하지 않습니다.

1px 선을 쓰는 상태는 테두리 영역 2px 중 바깥쪽 1px(`stroke.width.thin`)만 칠하고 나머지 1px은 배경색으로 채웁니다. 선택 여부나 상태가 바뀌어도 Option Item의 크기는 변하지 않습니다.

### Size

| Size | 최소 높이 | 가로·세로 padding | 보조 줄이 있을 때 세로 padding | Indicator | Label | 모서리 | 목록 간격 |
|---|---:|---|---|---|---|---|---|
| S | 48px | 12px `spacing.12` | 6px `spacing.6` | 16px `icon.size.xs` | `typography.button.m` SemiBold 600, 14px / 20px / 0px | 12px `radius.md` | 8px `spacing.8` |
| M | 60px | 16px `spacing.16` | 8px `spacing.8` | 20px `icon.size.sm` | `typography.button.xl` SemiBold 600, 16px / 24px / 0px | 16px `radius.lg` | 12px `spacing.12` |
| L | 68px | 20px `spacing.20` | 12px `spacing.12` | 24px `icon.size.md` | `typography.heading.s` Bold 700, 18px / 24px / 0px | 16px `radius.lg` | 12px `spacing.12` |

- M은 기본값입니다.
- S는 짧은 단어를 고르거나 Grid로 선택지를 촘촘하게 배치할 때 사용합니다. 최소 높이 48px로 hit area 기준을 그대로 충족합니다.
- L은 이야기 장면의 응답 선택처럼 선택지가 적고 한 번의 선택을 강조해야 할 때 사용합니다.
- 텍스트 길이에 따라 Size를 자동으로 바꾸지 않습니다. 같은 흐름의 같은 목적에는 같은 Size를 사용합니다.

### Layout

| Layout | 값 | 토큰 |
|---|---|---|
| Stack | 1열, Option Item 사이는 Size의 목록 간격 | `spacing.8`, `spacing.12` |
| Grid | 같은 너비의 2열, 가로·세로 간격은 Size의 목록 간격, 같은 행의 높이는 가장 높은 Option Item에 맞춤 | `spacing.8`, `spacing.12` |

Grid의 읽기·focus 순서는 행 우선입니다. 글자 크기를 키워 한 Label이라도 세 줄 이상이 되면 전체를 Stack으로 전환합니다.

## Variant

| Variant | 용도 |
|---|---|
| Filled | 일러스트·이미지 장면 위. 불투명한 어두운 표면이 배경과 관계없이 Label을 읽을 수 있게 함 |
| Outlined | 밝은 화면 표면. 기본값 |
| Outlined-subtle | 밝은 화면 표면에서 선택지의 경계를 옅게 둘 때. Default와 Pressed의 테두리 색만 Outlined와 다름 |

Filled의 배경 `gray.950`과 비슷한 어두운 단색 배경에서는 선택지의 경계가 보이지 않으므로 Outlined를 사용합니다.

## 상태

상태는 하나의 배타적인 목록이 아니라 다음 축을 조합합니다.

| 축 | 값 | 의미 |
|---|---|---|
| Selection | Unselected / Selected | 현재 선택 여부 |
| Interaction | Default / Pressed / Focused | 누르거나 keyboard focus를 받은 상태 |
| Availability | Enabled / Disabled | 선택 가능 여부 |
| Feedback | None / Correct / Incorrect | 확정 뒤의 판정 |

시각 상태 우선순위는 Feedback → Disabled → Selected → Pressed → Default 순서입니다. Selected에서는 Pressed 배경과 축소를 적용하지 않고 Selected 표현을 유지합니다. Focused는 모든 Enabled 상태에 공통 focus ring을 더합니다.

### Filled

| 상태 | 배경 | 테두리 | Label·Indicator |
|---|---|---|---|
| Default | `gray.950` #1A1C20 | 2px, `gray.950` #1A1C20 | `gray.50` #F9F9FA, Indicator 없음 |
| Pressed | `gray.900` #2A3038 | 2px, `gray.900` #2A3038 | `gray.50` #F9F9FA, Indicator 없음 |
| Selected | `gray.950` #1A1C20 | 2px, `brand.primary` #F46B18 | `brand.primary` #F46B18, Indicator 표시 |
| Disabled | `gray.950` #1A1C20 | 2px, `gray.950` #1A1C20 | `gray.800` #555D6D, Indicator 없음 |
| Disabled + Selected | `gray.950` #1A1C20 | 2px, `gray.800` #555D6D | `gray.800` #555D6D, Indicator 표시 |

### Outlined · Outlined-subtle

두 Variant는 Default와 Pressed의 테두리 색만 다르고 나머지 상태는 같습니다.

| 상태 | 배경 | 테두리 | Label·Indicator |
|---|---|---|---|
| Default | `white` #FFFFFF | 1px, Outlined는 `border.strong` #141115, Outlined-subtle은 `gray.300` #EEEFF1 | `fg.neutral` #1A1C20, Indicator 없음 |
| Pressed | `gray.100` #F7F8F9 | Default와 같음 | `fg.neutral` #1A1C20, Indicator 없음 |
| Selected | `background.elevated` #FFF3EA | 2px, `brand.strong` #B94208 | `fg.brand` #B94208, Indicator 표시 |
| Disabled | `gray.50` #F9F9FA | 1px, `border.disabled` #B7B4B8 | `fg.disabled` #DCDEE3, Indicator 없음 |
| Disabled + Selected | `gray.50` #F9F9FA | 2px, `border.disabled` #B7B4B8 | `fg.disabled` #DCDEE3, Indicator 표시 |

### Feedback

Outlined와 Outlined-subtle에서 Feedback이 Correct나 Incorrect인 Option Item은 Selection·Availability와 관계없이 다음 표현을 씁니다.

| Feedback | 배경 | 테두리 | Label·Indicator |
|---|---|---|---|
| Correct | `feedback.correct-surface` #EDFFF3 | 2px, `feedback.correct` #35A66F | `feedback.correct-text` #206541, Indicator `8-ui/tick` |
| Incorrect | `feedback.incorrect-surface` #FFF0F1 | 2px, `feedback.incorrect` #DF4D54 | `feedback.incorrect-text` #A62E34, Indicator `8-ui/cross` |

판정의 의미와 Icon은 [Answer Label](./indicator/answer-label.md)의 Correct·Incorrect와 같습니다. 문제 단위의 판정 결과는 Answer Label로 함께 알립니다.

### 보조 줄

| 상태 | Romanization·Meaning |
|---|---|
| Default·Pressed | `fg.neutral-muted` #555D6D |
| Selected | `fg.brand` #B94208 |
| Disabled·Disabled + Selected | `fg.disabled` #DCDEE3 |
| Correct | `feedback.correct-text` #206541 |
| Incorrect | `feedback.incorrect-text` #A62E34 |

### 대비

| 조합 | 대비 |
|---|---:|
| Filled Default Label | 16.215:1 |
| Filled Pressed Label | 12.645:1 |
| Filled Selected Label·테두리 | 5.657:1 |
| Outlined·Outlined-subtle Default Label | 17.061:1 |
| Outlined Default 테두리 ↔ `white` 표면 | 18.737:1 |
| Outlined-subtle Default 테두리 ↔ `white` 표면 | 1.151:1 (임시 예외) |
| Outlined·Outlined-subtle Pressed Label | 16.045:1 |
| Outlined·Outlined-subtle Selected Label·Indicator·보조 줄 | 5.008:1 |
| Outlined·Outlined-subtle Selected 테두리 ↔ `white` 표면 | 5.461:1 |
| Outlined·Outlined-subtle Selected 테두리 ↔ 배경 | 5.008:1 |
| Default 보조 줄 | 6.619:1 |
| Pressed 보조 줄 | 6.225:1 |
| Correct Label·Indicator·보조 줄 | 6.735:1 |
| Correct 테두리 ↔ `white` 표면 | 3.072:1 |
| Correct 테두리 ↔ 배경 | 2.955:1 |
| Incorrect Label·Indicator·보조 줄 | 6.201:1 |
| Incorrect 테두리 ↔ `white` 표면 | 3.942:1 |
| Incorrect 테두리 ↔ 배경 | 3.564:1 |

임시 예외로 적은 조합의 적용 범위와 기록 방식은 [Accessibility의 임시 시각 예외](../foundations/accessibility.md#임시-시각-예외)를 따릅니다.

Label은 모든 Size에서 18.67px 미만이므로 일반 텍스트 기준 4.5:1을 적용하고, 테두리는 control 경계 기준 3:1을 적용합니다. Outlined-subtle의 `gray.300` 테두리는 3:1에 미달하지만, Option Item은 4.5:1 이상의 Label과 hit area 전체로 식별합니다. Correct의 `feedback.correct` 테두리는 Option Item의 경계가 되는 `white` 표면과 3:1을 충족하고, 안쪽 `feedback.correct-surface`와는 2.955:1이므로 판정은 테두리 색이 아니라 Indicator와 판정 state로 알립니다. Filled Selected에 Pressed 배경 `gray.900`을 쓰면 Label 대비가 4.412:1로 떨어지므로 Selected는 Pressed 배경을 적용하지 않습니다. Disabled는 수치 대비 예외이며 선택할 수 없는 이유를 가까운 문구로 안내합니다.

Selected와 Feedback은 색만으로 구분하지 않습니다. 테두리 색과 함께 Indicator를 표시하고 선택·판정 semantics를 제공합니다.

### Focus indicator

| 항목 | 값 | 토큰 |
|---|---|---|
| Inner ring | 2px solid, `white` #FFFFFF | `stroke.width.strong`, `color.white` |
| Outer ring | 2px solid, `border.strong` #141115 | `stroke.width.strong`, `color.border.strong` |
| Ring 사이 간격 | 0px | `spacing.0` |
| 전체 외곽 범위 | 4px | `spacing.4` |
| 형태 | Option Item의 바깥 윤곽을 따름 | Size별 모서리 |

- ring은 keyboard focus에만 표시합니다. 플랫폼별 적용은 [Accessibility의 Focus indicator](../foundations/accessibility.md#focus-indicator)를 따릅니다.
- 가장 좁은 목록 간격 8px도 ring 범위 4px보다 넓으므로 ring이 이웃 선택지에 가려지지 않습니다.
- Disabled는 focus 순서에서 제외하고 ring을 표시하지 않습니다.

## 동작

### Deferred · Single

| 입력·조건 | 결과 |
|---|---|
| 탭·클릭 | 해당 Option Item을 Selected로, 이전 Selected를 Unselected로 전환 |
| Selected 항목을 다시 탭 | Selected 유지 |
| Tab | 그룹에 들어오면 Selected 항목, 없으면 첫 항목에 focus. 다시 Tab이면 그룹 밖으로 이동 |
| 방향키 | 이전·다음 Option Item으로 focus와 선택을 함께 이동 |
| Space | focus를 받은 Option Item 선택 |
| 제출 Button 실행 | 선택을 확정하고 모든 Option Item을 Disabled로 전환 |

### Deferred · Multiple

| 입력·조건 | 결과 |
|---|---|
| 탭·클릭·Space | 해당 Option Item의 Selected를 켜고 끔 |
| Tab | Option Item마다 순서대로 focus |
| 제출 Button 실행 | 선택을 확정하고 모든 Option Item을 Disabled로 전환 |

### Immediate · Single

| 입력·조건 | 결과 |
|---|---|
| 탭·클릭·Enter·Space | 해당 Option Item을 Selected로 바꾸고 바로 확정 |
| 확정 후 | 모든 Option Item을 Disabled로 전환하고 고른 항목은 Disabled + Selected로 남김 |
| Tab | Option Item마다 순서대로 focus. 방향키로는 선택하지 않음 |

### 확정 뒤 판정

| 입력·조건 | 결과 |
|---|---|
| 판정 결과가 정해짐 | 판정을 보일 Option Item의 Feedback을 Correct나 Incorrect로 전환. 나머지는 Disabled나 Disabled + Selected로 유지 |
| 판정된 Option Item을 탭·클릭 | 아무것도 실행하지 않음 |

Deferred에서는 선택만으로 답을 제출하거나 화면을 넘기지 않습니다. 선택이 없는 동안에는 제출 Button을 Disabled로 두고 이유를 가까운 문구로 안내합니다.

Enabled이면서 Unselected인 Option Item을 누르면 Pressed 배경과 함께 Option Item 전체를 중심점을 유지한 채 `motion.scale.pressed` 95%로 축소합니다. 축소는 이웃 Option Item을 밀어내지 않으며, Selected·Disabled·판정된 Option Item은 축소하지 않습니다.

색 전환은 `motion.duration.color` 150ms, Pressed의 색과 축소는 `motion.duration.pressed` 150ms와 `motion.easing.easing`을 사용합니다. Indicator는 전환과 함께 바로 표시하고 크기·위치 animation은 사용하지 않습니다. 동작 줄이기가 켜져 있으면 축소하지 않고 색 변화만 유지합니다.

## 접근성

- **그룹에 이름을 붙입니다.** Group label을 Option list의 접근성 이름으로 연결해 무엇을 고르는지 먼저 알 수 있게 합니다.
- **Selection과 Commit에 맞는 semantics를 사용합니다.** Deferred · Single은 radio group, Deferred · Multiple은 checkbox group, Immediate는 button 목록입니다. 선택 여부는 radio·checkbox group에서는 checked state로, button 목록에서는 pressed state로 제공합니다.
- **Selected를 색만으로 알리지 않습니다.** Indicator를 함께 표시합니다. Indicator는 선택 semantics와 같은 의미를 반복하므로 접근성 트리에서 숨깁니다.
- **판정을 색만으로 알리지 않습니다.** Correct는 `8-ui/tick`, Incorrect는 `8-ui/cross` Indicator로 구분하고, 판정을 보조 기술에 state나 UI 언어의 판정 문구로 함께 전달합니다. 판정된 Option Item은 disabled state로 두고 focus 순서에서 제외합니다.
- **Label이 접근성 이름입니다.** Label이 학습 대상 언어이면 해당 텍스트에 올바른 `lang`을 지정하고 Group label은 UI locale을 유지합니다.
- **보조 줄은 접근성 이름에 Label 뒤로 잇습니다.** Label, Romanization, Meaning 순서로 읽히게 하고 별도 node로 나누지 않습니다. Romanization은 학습 대상 언어의 로마자 표기에 맞는 `lang`을, Meaning은 그 문구의 언어에 맞는 `lang`을 지정합니다.
- **화면 Label과 다른 접근성 이름은 Label을 포함할 때만 씁니다.** 약어·기호처럼 Label만으로 뜻이 모호할 때 이름을 따로 줄 수 있습니다. 이때도 화면 Label의 글자를 같은 순서로 앞에 두어 음성 조작으로 부를 수 있게 합니다.
- **Leading icon은 접근성 트리에서 숨깁니다.** 뜻은 Label이 전달합니다.
- **상태 문구는 UI 언어로 읽습니다.** 선택 여부는 플랫폼의 checked·pressed state로 제공하는 것이 우선입니다. 이를 쓸 수 없어 이름에 `선택됨` 같은 상태 문구를 붙이면 UI 언어로 쓰고(영어 UI는 `selected`), 학습 대상 언어의 `lang` 범위 밖에 둡니다 — [International Design](../foundations/international-design.md) 참고.
- **확정 결과를 알립니다.** Immediate로 확정하거나 제출 뒤 모든 선택지가 Disabled가 되면 focus를 잃지 않게 다음 영역으로 옮기거나, 확정한 선택을 announcement로 알립니다.
- **최소 hit area는 48 × 48입니다.** 가장 작은 S의 최소 높이 48px도 기준을 충족하며 Option Item 전체가 hit area입니다. 8px 이상의 목록 간격으로 이웃 선택지와 hit area가 겹치지 않습니다.
- **확대와 번역 길이를 허용합니다.** 글자 크기 확대나 긴 Label·보조 줄에서 높이를 고정하거나 말줄임하지 않습니다.
- **RTL에서는 방향을 논리적으로 따릅니다.** Indicator가 논리적 끝 가장자리로 이동하고 Grid의 읽기 순서도 반전합니다.

## 확장

Option Selector는 선택·확정 규칙을 소유하고, 표면과 콘텐츠는 다음 규칙으로 확장합니다.

1. **새 판정 값은 Feedback 축에 추가합니다.** 부분 정답처럼 판정 종류를 늘릴 때는 Selection 값을 늘리지 않고 Feedback 축에 값을 더합니다. 배경·테두리·글자 색을 `feedback.*` 토큰에서 짝으로 고르고, Indicator 글리프와 보조 기술에 전달할 판정을 함께 정합니다.
2. **새 Variant는 모든 상태를 정의합니다.** Default·Pressed·Selected·Disabled·Disabled + Selected의 배경·테두리·Label 색과 Feedback·보조 줄을 쓸 수 있는지를 정하고 Label 4.5:1, 테두리 3:1을 확인합니다. 기준을 충족하는 토큰이 없으면 임의 hex나 opacity로 만들지 않고 보고합니다.
3. **Leading icon과 보조 줄 외의 콘텐츠는 전용 선택 컴포넌트로 분리합니다.** 이미지·오디오 재생·긴 설명이 붙은 선택지는 Option Item에 slot을 추가하지 않고 별도 컴포넌트로 정의합니다. 이때도 Selection·Commit 옵션, 상태 우선순위, 동작 표는 이 문서를 따릅니다.
4. **새 Layout은 순서와 전환 규칙을 함께 정의합니다.** 3열 이상이나 가로 스크롤을 추가할 때는 읽기·focus 순서와 큰 글자에서 Stack으로 전환하는 조건을 함께 정합니다.
5. **Indicator 모양은 Selection 의미와 함께 바꿉니다.** Single과 Multiple을 원형·사각형처럼 구분해야 하면 두 Selection 값에 모두 정의하고, Unselected에서도 표시할지 함께 정합니다.
6. **새 Size는 토큰 값으로만 정의합니다.** padding·보조 줄이 있을 때의 세로 padding·Label·Indicator·모서리·목록 간격을 모두 토큰에서 고르고, Indicator는 Label line-height를 넘지 않는 `icon.size.*` 토큰을 씁니다. 높이 산식의 결과는 48px 이상이어야 합니다.

## 사용 가이드

- **텍스트 선택지 2개 이상 중에서 고를 때 사용합니다.** 하나의 행동을 실행할 때는 [Button](./button.md)을 사용합니다.
- **Group label로 무엇을 고르는지 알립니다.** 선택지만 보고 질문을 추측하게 두지 않습니다.
- **점수에 반영되는 문제는 Deferred로 만듭니다.** 잘못 누른 선택을 제출 전에 바꿀 수 있어야 합니다. Immediate는 회화 응답처럼 흐름을 이어가는 선택에만 씁니다.
- **제출 Button은 Option Selector 밖에 둡니다.** 제출 Button은 [Button](./button.md)을 사용하고 선택지 목록 아래에 둡니다.
- **선택지 Label은 원문을 유지합니다.** 학습 콘텐츠는 UX writing 대상으로 고치거나 번역하지 않습니다. Romanization과 Meaning도 학습 콘텐츠이므로 주어진 그대로 보여줍니다.
- **보조 줄은 한 줄 분량으로 씁니다.** 읽는 법과 뜻을 짧게 덧붙이는 자리이며, 해설이나 예문을 넣지 않습니다.
- **판정은 확정 뒤에만 보여줍니다.** 고르는 중에는 Feedback을 None으로 두고, 판정 결과는 [Answer Label](./indicator/answer-label.md)과 함께 알립니다.
- **UI 언어 Label은 짧게 쓰고 마침표를 붙이지 않습니다.** [Writing Tone](../foundations/writing-tone.md)을 따릅니다.
- **Disabled만으로 이유를 설명하지 않습니다.** 제출을 마쳤거나 시간이 끝나 고를 수 없으면 가까운 문구로 알립니다.

색·폰트·간격·선 두께·불투명도·동작은 [Color](../foundations/color.json), [Typography](../foundations/typography.json), [Spacing](../foundations/spacing.json), [Stroke](../foundations/stroke.json), [Radius](../foundations/radius.json), [Opacity](../foundations/opacity.json), [Iconography](../foundations/iconography.json), [Motion](../foundations/motion.json)을, 접근성과 언어 처리는 [Accessibility](../foundations/accessibility.md), [International Design](../foundations/international-design.md)을 참고합니다.
