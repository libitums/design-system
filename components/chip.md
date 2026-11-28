# Chip

누르면 켜지고 꺼지는 알약 모양 control입니다. 단어장을 `복습`만 보이게 거르거나 앨범을 `사진`·`동영상`으로 나눠 보는 것처럼, 짧은 라벨 몇 개 중에서 조건을 골라 화면에 바로 반영할 때 씁니다. Chip 하나는 On과 Off 두 상태를 가지며, 여러 Chip은 Chip group으로 묶습니다.

## 구조

```text
Chip group
└── Chip × 2개 이상
    ├── Surface
    └── Label
```

Chip은 Surface와 Label만 포함합니다. Chip group의 제목과 Chip이 거르는 목록은 상위 화면이 조합하며 Chip의 크기에 포함하지 않습니다.

## 옵션

각 옵션은 독립적으로 조합합니다. 조합 전체를 별도 variant로 만들지 않습니다.

| 옵션 | 값 | 용도 |
|---|---|---|
| Size | M / L | 놓이는 자리의 밀도 |
| Width | Hug / Fill | Label에 맞출지, 한 줄을 같은 너비로 나눌지 |
| Selection | Single / Multiple | Chip group에서 켤 수 있는 Chip 수 |
| Availability | Enabled / Disabled | 지금 바꿀 수 있는지 |

### 조합 규칙

- Label은 항상 표시합니다. 아이콘만 있는 Chip은 만들지 않습니다.
- 한 Chip group 안에서 Size와 Width를 섞지 않습니다.
- Single은 Chip 하나가 항상 On입니다. `전체`처럼 조건이 없는 상태도 Chip으로 두고 기본값으로 켭니다.
- Multiple은 모든 Chip이 Off일 수 있습니다. 이때는 아무 조건도 걸지 않은 결과를 보여줍니다.
- Fill은 Chip이 2~3개이고 모든 Label이 한 줄에 들어갈 때만 씁니다. 그 밖에는 Hug를 씁니다.
- Chip은 밝은 표면에만 둡니다. 사진·영상·어두운 장면 위에 두는 변형은 정의하지 않습니다.
- 사용처에서 On·Off와 다른 배경·테두리·글자 색을 직접 지정하지 않습니다.

## 공통 스펙

| 항목 | 값 | 토큰 |
|---|---|---|
| 모서리 | 알약 | `radius.full` |
| 테두리 | 1px, 모든 상태에서 레이아웃 크기에 포함 | `stroke.width.thin` |
| 가로 padding | 16px | `spacing.16` |
| 정렬 | Label을 가로·세로 중앙 정렬 | — |
| Label 폰트 | Pretendard Variable SemiBold 600, 14px / 20px / 0px | `typography.button.m` |
| Label 줄 수 | 한 줄. 줄바꿈 없음 | — |
| 최소 너비 | 48px | `spacing.48` |
| 그림자 | 없음 | — |
| hit area | 최소 48 × 48px | `spacing.48` |

높이와 너비는 다음 식으로 계산합니다.

```text
높이 = max(최소 높이, Label line-height + (세로 padding × 2) + (stroke.width.thin × 2))
너비 (Hug) = max(spacing.48, Label 실측 너비 + (spacing.16 × 2) + (stroke.width.thin × 2))
너비 (Fill) = (Chip group 너비 − 간격 합계) ÷ Chip 수
```

On과 Off는 테두리 두께가 같으므로 상태가 바뀌어도 Chip의 크기와 Label 위치가 변하지 않습니다.

### Size

| Size | 최소 높이 | 세로 padding | 용도 |
|---|---:|---|---|
| M | 32px `spacing.32` | 4px `spacing.4` | 목록 위의 필터 줄. 기본값 |
| L | 40px `spacing.40` | 8px `spacing.8` | Dialog·Bottom Sheet 안에서 한 줄을 나눠 채우는 선택 |

- 두 Size 모두 보이는 높이가 48px보다 작으므로 위아래 투명 영역으로 48px hit area를 확보합니다. 보이는 Surface를 48px까지 키우지 않습니다.
- 글자 크기를 확대하면 높이를 고정하지 않고 Label line-height에 맞춰 늘립니다.

### Chip group

| 항목 | 값 | 토큰 |
|---|---|---|
| 배치 | 한 줄, 시작 가장자리부터 나열 | — |
| Chip 사이 간격 | 8px | `spacing.8`, `layout.gap.inline` |
| 좌우 여백 | 16px, 화면 여백과 같음 | `layout.screen.padding-x` |
| 위아래 여백 | 8px 이상 | `spacing.8` |
| 넘침 (Hug) | 줄바꿈하지 않고 가로로 스크롤 | — |

- Hug에서 Chip이 화면 너비를 넘으면 가로로 스크롤합니다. 스크롤 영역은 화면 끝까지 넓히고 좌우 여백을 안쪽에 두어, 넘친 Chip이 화면 끝에서 잘려 보이게 합니다.
- 위아래 여백 8px은 M의 투명 hit area가 이웃 control과 겹치지 않게 하는 최소값입니다.
- Chip group을 두 줄 이상으로 쌓지 않습니다. 조건이 많아 한 줄로 훑기 어려우면 [Bottom Sheet](./bottom-sheet.md)로 옮깁니다.

## 상태

상태는 하나의 배타적인 목록이 아니라 다음 축을 조합합니다.

| 축 | 값 | 의미 |
|---|---|---|
| Selection | Off / On | 현재 켜짐 여부 |
| Interaction | Default / Pressed / Focused | 누르거나 keyboard focus를 받은 상태 |
| Availability | Enabled / Disabled | 바꿀 수 있는지 |

| 상태 | 배경 | 테두리 | Label |
|---|---|---|---|
| Off | `white` #FFFFFF | 1px, `border.default` #848184 | `fg.neutral` #1A1C20 |
| Off + Pressed | `gray.100` #F7F8F9 | 1px, `border.default` #848184 | `fg.neutral` #1A1C20 |
| On | `gray.900` #2A3038 | 1px, `gray.900` #2A3038 | `fg.neutral-inverted` #FFFFFF |
| On + Pressed | `gray.950` #1A1C20 | 1px, `gray.950` #1A1C20 | `fg.neutral-inverted` #FFFFFF |
| Disabled | Off나 On의 색 그대로 | Off나 On의 색 그대로 | Chip 전체에 `opacity.disabled` 35% |

- Off는 선으로 둘러싼 흰 면, On은 짙게 채운 면입니다. 켜짐 여부를 색상이 아니라 면의 채움과 밝기 차이로 나타내므로 색을 제거해도 구분됩니다.
- Pressed는 배경과 테두리 색만 바꿉니다. Chip을 축소하지 않습니다.
- Disabled는 Surface와 Label에 같은 불투명도를 적용해 Chip 전체를 흐리게 만듭니다. On·Off는 채움 여부와 보조 기술의 state로 구분합니다.
- 색 전환은 `motion.duration.color` 150ms, Pressed는 `motion.duration.pressed` 150ms와 `motion.easing.easing`을 사용합니다. 동작 줄이기가 켜져 있어도 색 전환은 그대로 유지합니다.

### 대비

| 조합 | 대비 |
|---|---:|
| Off Label ↔ 배경 | 17.061:1 |
| Off + Pressed Label ↔ 배경 | 16.045:1 |
| Off 테두리 ↔ `white` 표면 | 3.850:1 |
| Off 테두리 ↔ `background.primary` 표면 | 3.797:1 |
| Off 테두리 ↔ `background.secondary` 표면 | 3.607:1 |
| Off + Pressed 테두리 ↔ 배경 | 3.621:1 |
| On Label ↔ 배경 | 13.305:1 |
| On + Pressed Label ↔ 배경 | 17.061:1 |
| On 배경 ↔ `white` 표면 | 13.305:1 |
| On 배경 ↔ `background.secondary` 표면 | 12.466:1 |
| On 배경 ↔ Off 배경 | 13.305:1 |

Label은 18.67px 미만이므로 일반 텍스트 기준 4.5:1을 적용하고, Off의 테두리와 On의 배경은 control 경계 기준 3:1을 적용합니다. 모든 조합이 기준을 충족합니다.

다음 색은 기준에 미달하므로 Chip에 쓰지 않습니다.

| 조합 | 대비 | 기준 |
|---|---:|---:|
| Off 테두리 `gray.300` #EEEFF1 ↔ `white` 표면 | 1.151:1 | 3:1 |
| On 배경 `brand.secondary` #FF8D28 ↔ `white` 표면 | 2.310:1 | 3:1 |
| On 배경 `brand.primary` #F46B18 ↔ Label `white` | 3.016:1 | 4.5:1 |

Disabled는 수치 대비의 예외이며, 바꿀 수 없는 이유를 가까운 문구로 안내합니다.

### Focus indicator

Focused는 On·Off의 색과 크기를 유지한 채 Surface 바깥에 공통 focus ring을 더합니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| Inner ring | 2px solid, `white` #FFFFFF | `stroke.width.strong`, `color.white` |
| Outer ring | 2px solid, `border.strong` #141115 | `stroke.width.strong`, `color.border.strong` |
| Ring 사이 간격 | 0px | `spacing.0` |
| 전체 외곽 범위 | 4px | `spacing.4` |
| 형태 | Surface의 바깥 윤곽을 따름 | `radius.full` |

- ring은 keyboard focus에만 표시합니다. 플랫폼별 적용은 [Accessibility의 Focus indicator](../foundations/accessibility.md#focus-indicator)를 따릅니다.
- Chip 사이 간격 8px이 ring 범위 4px보다 넓으므로 ring이 이웃 Chip에 가려지지 않습니다. 가로 스크롤 영역이 ring을 자르지 않도록 위아래 여백 안에서 그립니다.
- Disabled는 focus 순서에서 제외하고 ring을 표시하지 않습니다.

## 동작

### Single

| 입력·조건 | 결과 |
|---|---|
| Off Chip을 탭·클릭 | 해당 Chip을 On으로, 이전 On을 Off로 바꾸고 결과를 바로 반영 |
| On Chip을 다시 탭 | On 유지. 아무것도 실행하지 않음 |
| Tab | 그룹에 들어오면 On인 Chip에 focus. 다시 Tab이면 그룹 밖으로 이동 |
| 방향키 | 이전·다음 Chip으로 focus와 선택을 함께 이동 |
| Space | focus를 받은 Chip을 On으로 전환 |

### Multiple

| 입력·조건 | 결과 |
|---|---|
| 탭·클릭·Space·Enter | 해당 Chip의 On과 Off를 전환하고 결과를 바로 반영 |
| Tab | Chip마다 순서대로 focus |

### 공통

| 입력·조건 | 결과 |
|---|---|
| focus가 화면 밖 Chip으로 이동 | 그 Chip이 모두 보이도록 Chip group을 스크롤 |
| Disabled | 입력·focus를 허용하지 않음 |
| 결과를 불러오지 못함 | 이전 선택으로 되돌리고 이유를 가까운 문구로 알림 |

Chip은 누르는 즉시 적용합니다. 확인 단계를 두거나 제출 Button을 기다리지 않습니다. Fill로 Dialog·Bottom Sheet 안에 둔 Chip은 그 표면의 확정 Button이 값을 가져가기 전까지 선택만 바꿉니다.

## 접근성

- **그룹에 이름을 붙입니다.** `단어 필터`처럼 무엇을 거르는지 알리는 접근성 이름을 Chip group에 연결합니다.
- **Selection에 맞는 semantics를 사용합니다.** Single은 radio group으로 묶어 checked state를, Multiple은 Chip마다 toggle button으로 pressed state를 제공합니다. 정적인 요소에 탭 동작만 붙이지 않습니다.
- **Label이 접근성 이름입니다.** 켜짐 여부는 이름이 아니라 state로 전달합니다. state를 쓸 수 없는 환경에서만 이름 뒤에 `선택됨`을 UI 언어로 붙입니다.
- **On을 색상만으로 알리지 않습니다.** 면의 채움과 밝기로 구분하고 보조 기술에는 state를 제공합니다.
- **최소 hit area는 48 × 48입니다.** 보이는 Surface는 그대로 두고 위아래 투명 영역으로 확보합니다. 가로로는 최소 너비 48px과 간격 8px으로 이웃 Chip과 겹치지 않습니다 — [Accessibility](../foundations/accessibility.md) 참고.
- **가로 스크롤만으로 가려진 Chip에 닿게 하지 않습니다.** keyboard focus와 보조 기술의 이동으로도 모든 Chip에 닿을 수 있어야 합니다.
- **바뀐 결과를 알립니다.** 목록이 걸러져 개수가 달라지면 `단어 12개`처럼 결과를 announcement로 전달합니다.
- **Disabled만으로 이유를 설명하지 않습니다.** 바꿀 수 없는 이유를 가까운 문구로 알립니다.
- **RTL에서는 방향을 논리적으로 따릅니다.** Chip의 나열 순서와 스크롤 시작 가장자리를 반전합니다.

## 확장

Chip은 켜고 끄는 알약 하나와 그 묶음만 소유하고, 화면의 요구는 다음 규칙으로 확장합니다.

1. **새 Size는 토큰 값으로만 정의합니다.** 최소 높이와 세로 padding을 `spacing` 토큰에서 고르고 hit area 48 × 48을 다시 확인합니다.
2. **아이콘이 필요하면 옵션으로 추가합니다.** Label 앞 아이콘의 크기는 `icon.size.*`에서, 색은 Label과 같은 전경색으로 정하고 On·Off 모두 3:1을 확인합니다.
3. **새 표면 위의 Chip은 모든 상태를 정의합니다.** Off·On·Pressed의 배경·테두리·Label 색을 정하고 Label 4.5:1, 경계 3:1을 확인합니다. 기준을 충족하는 토큰이 없으면 임의 hex나 opacity로 만들지 않고 보고합니다.
4. **지울 수 있는 Chip은 별도 컴포넌트로 정의합니다.** 닫기 버튼처럼 Chip 안에 두 번째 control을 넣지 않습니다.
5. **개수나 속성을 붙여야 하면 Label에 씁니다.** Chip 안에 [Tag](./tag.md)나 배지를 넣지 않습니다.

## 사용 가이드

- **눌러서 켜고 끄는 조건에만 사용합니다.** 누를 수 없는 속성 라벨은 [Tag](./tag.md)입니다. Tag는 focus와 hit area가 없고 Tone으로 성격을 나타내지만, Chip은 On·Off 두 상태만 가집니다.
- **답을 고르고 확정하는 선택지에는 [Option Selector](./option-selector.md)를 사용합니다.** Option Selector는 Group label과 제출·판정 규칙을 가진 목록이고, Chip은 화면의 보기 조건을 바로 바꾸는 가벼운 control입니다. 학습 문제의 보기는 Chip으로 만들지 않습니다.
- **보기 2~3개를 한 트랙에서 전환할 때는 [Segmented Control](./segmented-control.md)을 사용합니다.** Chip은 조건이 많아지거나 가로로 넘칠 수 있는 줄에 씁니다.
- **두 상태뿐인 설정에는 [Toggle](./toggle.md)을 사용합니다.** 알림 받기처럼 한 설정을 켜고 끄는 것은 Chip이 아닙니다.
- **한 번 실행하고 끝나는 행동에는 [Button](./button.md)을 사용합니다.** 추천 답장처럼 누르면 바로 보내는 알약은 상태가 남지 않으므로 Chip이 아닙니다.
- **Label은 한두 단어로 씁니다.** `전체`, `즐겨찾기`, `복습`처럼 조건의 이름을 쓰고 마침표를 붙이지 않습니다 — [Writing Tone](../foundations/writing-tone.md) 참고.
- **Label의 품사와 길이를 맞춥니다.** 한 Chip group 안에서 `복습`과 `복습할 단어 보기`를 섞지 않습니다.
- **Label 너비를 고정하지 않습니다.** 번역 시 짧은 문구일수록 크게 늘어나므로 Hug에서는 Label에 맞춰 늘리고 말줄임하지 않습니다 — [International Design](../foundations/international-design.md) 참고.
- **가장 자주 쓰는 조건을 앞에 둡니다.** 가로 스크롤 뒤쪽에 있는 Chip은 발견하기 어렵습니다.

색·폰트·간격·선 두께·모서리·불투명도·동작은 [Color](../foundations/color.json), [Typography](../foundations/typography.json), [Spacing](../foundations/spacing.json), [Layout](../foundations/layout.json), [Stroke](../foundations/stroke.json), [Radius](../foundations/radius.json), [Opacity](../foundations/opacity.json), [Motion](../foundations/motion.json)을, 접근성과 언어 처리는 [Accessibility](../foundations/accessibility.md), [International Design](../foundations/international-design.md)을 참고합니다.
