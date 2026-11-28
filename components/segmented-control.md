# Segmented Control

한 줄 트랙 안에서 2~3개 보기 중 하나를 고르는 control입니다. 요금제를 `월간`과 `연간`으로 바꿔 보거나 입력 방식을 전환하는 것처럼, 서로 배타적인 보기를 같은 자리에서 바로 바꿀 때 씁니다. 보기 하나는 Segment이며, 항상 Segment 하나가 Selected입니다.

## 구조

```text
Segmented Control
└── Track
    └── Segment × 2~3개
        ├── Leading icon (선택)
        ├── Label
        └── Badge (선택)
```

Segmented Control은 Track과 Segment만 포함합니다. 무엇을 전환하는지 알리는 제목과 Segment에 따라 바뀌는 콘텐츠는 상위 화면이 조합합니다.

## 옵션

각 옵션은 독립적으로 조합합니다. 조합 전체를 별도 variant로 만들지 않습니다.

| 옵션 | 값 | 용도 |
|---|---|---|
| Count | 2 / 3 | 보기의 수 |
| Leading icon | None / Icon | Label의 뜻을 돕는 그림 |
| Badge | None / Tag | Segment가 가진 혜택이나 속성 하나 |
| Availability | Enabled / Disabled | 지금 바꿀 수 있는지 |

### 조합 규칙

- Segment는 2개 또는 3개만 둡니다. 4개 이상이거나 Label이 한 줄에 들어가지 않으면 [Chip](./chip.md)이나 [Option Selector](./option-selector.md)를 사용합니다.
- Selected인 Segment는 항상 하나입니다. 모든 Segment가 Unselected인 상태는 만들지 않습니다.
- Label은 항상 표시합니다. 아이콘만 있는 Segment는 만들지 않습니다.
- Leading icon을 쓰면 모든 Segment에 둡니다. Segment마다 유무를 섞지 않습니다.
- Badge는 Segmented Control 하나에 한 Segment에만 둡니다.
- Segmented Control은 밝은 표면에만 둡니다. 어두운 표면 위에 두는 변형은 정의하지 않습니다.

## 공통 스펙

### Track

| 항목 | 값 | 토큰 |
|---|---|---|
| 너비 | 부모 너비를 채움 | — |
| 배경 | `gray.300` #EEEFF1 | `color.gray.300` |
| padding | 사방 4px | `spacing.4` |
| 모서리 | 12px | `radius.md` |
| Segment 배치 | 한 줄, 같은 너비로 나눔 | — |
| Segment 사이 간격 | 0px | `spacing.0` |
| 테두리·그림자 | 없음 | — |

### Segment

| 항목 | 값 | 토큰 |
|---|---|---|
| 최소 높이 | 36px | 현재 대응 토큰 없음 |
| 가로 padding | 6px | `spacing.6` |
| 세로 padding | 4px | `spacing.4` |
| 모서리 | 6px | `radius.sm` |
| 테두리 영역 | 1px, 모든 상태에서 레이아웃 크기에 포함 | `stroke.width.thin` |
| 정렬 | Leading icon·Label·Badge를 한 묶음으로 가로·세로 중앙 정렬 | — |
| Label 폰트 | Unselected는 Pretendard Variable SemiBold 600, Selected는 Bold 700, 14px / 20px / 0px | `typography.button.m`, `typography.label.l` |
| Label 줄 수 | 한 줄. 줄바꿈 없음 | — |
| Leading icon 크기 | 16 × 16px | `icon.size.xs` |
| Leading icon 에셋 | `padding` 변형 | `icon.$extensions.com.libitum.iconography.variants.padding` |
| Leading icon ↔ Label 간격 | 6px | `spacing.6` |
| Label ↔ Badge 간격 | 6px | `spacing.6` |
| Badge | [Tag](./tag.md) S, Brand Solid | — |
| 그림자 | 없음 | — |
| hit area | Segment 너비 × 최소 48px | `spacing.48` |

높이는 다음 식으로 계산합니다.

```text
Segment 높이 = max(36px, Label line-height + (spacing.4 × 2) + (stroke.width.thin × 2))
Track 높이 = Segment 높이 + (spacing.4 × 2)
Segment 너비 = (Track 너비 − (spacing.4 × 2)) ÷ Segment 수
```

- Label이 한 줄이면 Track 높이는 44px입니다. 48px보다 작으므로 Track 위아래 투명 영역으로 hit area를 확보합니다. 보이는 Track을 48px까지 키우지 않습니다.
- Selected의 Label은 Bold로 굵어지지만 Segment 너비가 고정되어 있으므로 Track과 이웃 Segment의 크기는 변하지 않습니다.
- 테두리 영역 1px은 Unselected에서 투명하게 두고 Selected에서만 칠합니다. 상태가 바뀌어도 Label 위치가 변하지 않습니다.
- Leading icon은 Label의 뜻을 돕는 그림이며 그림 자체의 색을 유지합니다. 단색 아이콘은 Label과 같은 전경색을 씁니다.
- Badge의 크기·색·문구는 [Tag](./tag.md)를 따르며 Segmented Control이 따로 정하지 않습니다.

## 상태

상태는 하나의 배타적인 목록이 아니라 다음 축을 조합합니다.

| 축 | 값 | 의미 |
|---|---|---|
| Selection | Unselected / Selected | 현재 보이는 보기인지 |
| Interaction | Default / Pressed / Focused | 누르거나 keyboard focus를 받은 상태 |
| Availability | Enabled / Disabled | 바꿀 수 있는지 |

| 상태 | Segment 배경 | Segment 테두리 | Label |
|---|---|---|---|
| Unselected | 없음. Track의 `gray.300` #EEEFF1이 보임 | 없음 | `fg.neutral-muted` #555D6D, SemiBold 600 |
| Unselected + Pressed | `gray.100` #F7F8F9 | 없음 | `fg.neutral` #1A1C20, SemiBold 600 |
| Selected | `white` #FFFFFF | 1px, `border.default` #848184 | `fg.neutral` #1A1C20, Bold 700 |
| Disabled | 각 상태의 색 그대로 | 각 상태의 색 그대로 | Segmented Control 전체에 `opacity.disabled` 35% |

- Selected는 Track 위에 흰 면을 올리고 테두리로 둘러 나타냅니다. 색상이 아니라 면·테두리·Label 굵기로 구분하므로 색을 제거해도 어느 Segment가 Selected인지 알 수 있습니다.
- Selected인 Segment는 눌러도 표현이 바뀌지 않습니다. Pressed는 Unselected에만 적용하며 Segment를 축소하지 않습니다.
- Disabled는 Track과 모든 Segment에 같은 불투명도를 적용합니다. Segment 하나만 Disabled로 만들지 않습니다.
- 선택이 바뀌면 이전 Segment와 새 Segment의 배경·테두리·Label 색을 함께 바꿉니다. 흰 면을 옆으로 미끄러뜨리는 이동 animation은 사용하지 않습니다.
- 색 전환은 `motion.duration.color` 150ms, Pressed는 `motion.duration.pressed` 150ms와 `motion.easing.easing`을 사용합니다. 동작 줄이기가 켜져 있어도 색 전환은 그대로 유지합니다.

### 대비

| 조합 | 대비 |
|---|---:|
| Unselected Label ↔ Track | 5.753:1 |
| Unselected + Pressed Label ↔ 배경 | 16.045:1 |
| Selected Label ↔ 배경 | 17.061:1 |
| Selected 테두리 ↔ Selected 배경 | 3.850:1 |
| Selected 테두리 ↔ Track | 3.346:1 |
| Selected 테두리 ↔ Unselected + Pressed 배경 | 3.621:1 |
| Selected 배경 ↔ Track | 1.151:1 |
| Track ↔ `white` 표면 | 1.151:1 |
| Badge 배경 ↔ Track | 4.746:1 |
| Badge 배경 ↔ Selected 배경 | 5.461:1 |

Label은 18.67px 미만이므로 일반 텍스트 기준 4.5:1을 적용하고 모든 상태가 충족합니다. Selected를 알리는 경계에는 control 상태 기준 3:1을 적용합니다. 흰 면과 Track의 밝기 차이는 1.151:1이라 면만으로는 Selected를 알릴 수 없으므로, 양쪽과 모두 3:1 이상인 `border.default` 테두리가 그 경계를 맡습니다. 테두리를 빼거나 `gray.400` #DCDEE3처럼 옅은 색으로 바꾸지 않습니다.

Track은 Segment를 한 묶음으로 보여주는 배경이며, 각 Segment는 4.5:1 이상의 Label로 식별합니다.

다음 색은 기준에 미달하므로 Segmented Control에 쓰지 않습니다.

| 조합 | 대비 | 기준 |
|---|---:|---:|
| Selected 배경 `brand.primary` #F46B18 ↔ Label `white` | 3.016:1 | 4.5:1 |
| 테두리 없는 Selected 배경 `white` ↔ Track `gray.300` | 1.151:1 | 3:1 |
| 테두리 없는 Selected 배경 `white` ↔ Track `gray.200` #F3F4F5 | 1.101:1 | 3:1 |

Disabled는 수치 대비의 예외이며, 바꿀 수 없는 이유를 가까운 문구로 안내합니다.

### Focus indicator

Focused는 상태의 색과 크기를 유지한 채 Segment 바깥에 공통 focus ring을 더합니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| Inner ring | 2px solid, `white` #FFFFFF | `stroke.width.strong`, `color.white` |
| Outer ring | 2px solid, `border.strong` #141115 | `stroke.width.strong`, `color.border.strong` |
| Ring 사이 간격 | 0px | `spacing.0` |
| 전체 외곽 범위 | 4px | `spacing.4` |
| 형태 | Segment의 바깥 윤곽을 따름 | `radius.sm` |

- ring은 keyboard focus에만 표시합니다. 플랫폼별 적용은 [Accessibility의 Focus indicator](../foundations/accessibility.md#focus-indicator)를 따릅니다.
- ring 범위 4px은 Track의 padding 4px 안에 들어갑니다. Segment 사이에는 간격이 없으므로 focus를 받은 Segment의 ring을 이웃 Segment보다 위에 그리고, Track이 ring을 자르지 않게 합니다.
- Disabled는 focus 순서에서 제외하고 ring을 표시하지 않습니다.

## 동작

| 입력·조건 | 결과 |
|---|---|
| Unselected Segment를 탭·클릭 | 해당 Segment를 Selected로, 이전 Selected를 Unselected로 바꾸고 보기를 바로 전환 |
| Selected Segment를 다시 탭 | Selected 유지. 아무것도 실행하지 않음 |
| Tab | Selected인 Segment에 focus. 다시 Tab이면 Segmented Control 밖으로 이동 |
| 방향키 | 이전·다음 Segment로 focus와 선택을 함께 이동. 끝에서 반대쪽 끝으로 넘어가지 않음 |
| Space·Enter | focus를 받은 Segment를 Selected로 전환 |
| Disabled | 입력·focus를 허용하지 않음 |
| 보기를 불러오지 못함 | 이전 Segment로 되돌리고 이유를 가까운 문구로 알림 |

Segmented Control은 누르는 즉시 적용합니다. 확인 단계를 두거나 제출 Button을 기다리지 않습니다. 보기를 바꿔도 화면의 스크롤 위치와 입력 중인 내용을 가능한 한 유지합니다.

## 접근성

- **그룹에 이름을 붙입니다.** `결제 주기`처럼 무엇을 전환하는지 알리는 접근성 이름을 Segmented Control에 연결합니다.
- **역할에 맞는 semantics를 사용합니다.** 값 하나를 고르면 radio group으로 묶어 checked state를 제공합니다. 같은 화면 안의 패널을 바꾸면 tab list로 묶어 selected state를 제공하고 각 Segment를 패널과 연결합니다.
- **Label이 접근성 이름입니다.** Badge가 있으면 `연간, 17% 할인`처럼 이름 뒤에 잇고 별도 node로 나누지 않습니다. 선택 여부는 이름이 아니라 state로 전달합니다.
- **Selected를 색상만으로 알리지 않습니다.** 흰 면·테두리·Label 굵기로 구분하고 보조 기술에는 state를 제공합니다.
- **Leading icon은 접근성 트리에서 숨깁니다.** 뜻은 Label이 전달합니다.
- **최소 hit area는 48 × 48입니다.** Segment의 너비는 Track을 나눈 값이므로 48px보다 좁아지지 않는지 확인하고, 높이는 Track 위아래 투명 영역으로 확보합니다 — [Accessibility](../foundations/accessibility.md) 참고.
- **글자 크기를 키워도 잘리지 않습니다.** Label line-height에 맞춰 Segment와 Track의 높이를 늘립니다. 한 줄에 들어가지 않으면 말줄임하지 않고 다른 컴포넌트로 바꿉니다.
- **전환 결과를 알립니다.** 화면의 내용이 함께 바뀌면 focus를 옮기지 않고 변화를 announcement로 전달합니다.
- **RTL에서는 방향을 논리적으로 따릅니다.** Segment의 나열 순서와 방향키의 이전·다음을 반전합니다.

## 확장

Segmented Control은 한 줄 안의 배타적인 전환만 소유하고, 화면의 요구는 다음 규칙으로 확장합니다.

1. **Segment 수를 늘리지 않습니다.** 4개 이상은 [Chip](./chip.md)의 Single이나 전용 탭 컴포넌트로 정의합니다.
2. **새 Size는 토큰 값으로만 정의합니다.** Segment의 최소 높이와 padding을 `spacing` 토큰에서 고르고 hit area 48 × 48을 다시 확인합니다.
3. **새 표면 위의 Segmented Control은 모든 상태를 정의합니다.** Track·Segment·Label 색을 정하고 Label 4.5:1, Selected 경계 3:1을 확인합니다. 기준을 충족하는 토큰이 없으면 임의 hex나 opacity로 만들지 않고 보고합니다.
4. **Selected를 강조 색으로 채우려면 Tone 옵션으로 추가합니다.** 채운 면과 Track, 채운 면과 Label의 대비를 모두 확인합니다.
5. **Label 외의 콘텐츠는 Segment에 더하지 않습니다.** 설명이나 가격이 필요한 선택은 [Card](./card.md)와 [Selection Control](./selection-control.md)로 만듭니다.

## 사용 가이드

- **서로 배타적인 보기 2~3개에만 사용합니다.** 켜고 끄는 설정 하나는 [Toggle](./toggle.md)입니다.
- **조건을 여러 개 켜거나 수가 늘어날 수 있으면 [Chip](./chip.md)을 사용합니다.** Segmented Control은 가로로 스크롤하지 않습니다.
- **답을 고르고 확정하는 선택지에는 [Option Selector](./option-selector.md)를 사용합니다.** Segmented Control은 누르는 즉시 보기를 바꿉니다.
- **Label은 한 단어로 씁니다.** `월간`, `연간`처럼 보기의 이름을 쓰고 마침표를 붙이지 않습니다 — [Writing Tone](../foundations/writing-tone.md) 참고.
- **Label의 품사와 길이를 맞춥니다.** Segment 너비가 같으므로 한쪽만 긴 Label은 번역에서 먼저 잘립니다 — [International Design](../foundations/international-design.md) 참고.
- **Badge에는 그 Segment를 고르면 얻는 것 하나만 씁니다.** `17% 할인`처럼 아라비아 숫자로 짧게 쓰고, 설명은 Segmented Control 아래 콘텐츠로 옮깁니다.
- **기본값은 사용자에게 유리하거나 가장 자주 쓰는 보기로 정합니다.** 처음 들어왔을 때 Selected인 Segment가 화면의 기본 보기입니다.
- **한 화면에 Segmented Control을 겹쳐 쌓지 않습니다.** 전환이 두 단계로 필요하면 화면을 나눕니다.

색·폰트·간격·선 두께·모서리·불투명도·동작은 [Color](../foundations/color.json), [Typography](../foundations/typography.json), [Spacing](../foundations/spacing.json), [Stroke](../foundations/stroke.json), [Radius](../foundations/radius.json), [Opacity](../foundations/opacity.json), [Iconography](../foundations/iconography.json), [Motion](../foundations/motion.json)을, 접근성과 언어 처리는 [Accessibility](../foundations/accessibility.md), [International Design](../foundations/international-design.md)을 참고합니다.
