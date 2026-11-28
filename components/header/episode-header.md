# Episode Header

학습 맵 상단에서 **지금 어느 에피소드에 있는지**와 **그 에피소드의 유닛을 몇 개 끝냈는지**를 브랜드 주황 띠 하나로 보여주는 표시입니다. 누를 수 없으며, 나가기 버튼과 세션 진행률이 필요한 학습 세션 안에서는 [Progress Header](./progress-header.md)를 씁니다.

## 구조

```text
Episode Header
├── Label (에피소드 번호 줄)
├── Title (에피소드 이름)
└── Progress
    ├── Track
    │   └── Fill
    │       └── Sheen (등장할 때만)
    └── Count
```

Episode Header는 Label, Title, Progress만 포함합니다. 뒤로 가기, 지표 버튼, 유닛 목록은 상위 화면이 조합하며 Episode Header의 크기에 포함하지 않습니다.

## 옵션

| 옵션 | 값 | 용도 |
|---|---|---|
| Progress entrance | None / Fill | 띠가 화면에 처음 나타날 때 Fill의 등장 모션을 쓸지 |

### 조합 규칙

- Label, Title, Progress는 항상 함께 표시합니다. 한 줄만 남기거나 순서를 바꾸지 않습니다.
- Count는 `끝낸 유닛 수 / 전체 유닛 수` 형식입니다 — `7 / 20`. Fill 너비와 Count는 항상 같은 두 값에서 계산합니다.
- 전체 유닛 수는 1 이상입니다. 끝낸 수가 전체를 넘는 값은 진행이 아니라 오류이므로 100%로 눌러 표시하지 않습니다.
- Progress entrance의 기본값은 None입니다. Fill은 한 화면에서 띠가 처음 나타날 때 한 번만 씁니다.

## Container

| 항목 | 값 | 토큰 |
|---|---|---|
| 배경 | `brand.primary` #F46B18 | `color.brand.primary` |
| 모서리 | 네 모서리 모두 24px | `radius.xl` |
| 위·아래 padding | 16px | `spacing.16` |
| 좌우 padding | 20px | `spacing.20` |
| 줄 사이 간격 | 4px | `spacing.4` |
| 정렬 | 세 줄 모두 왼쪽 정렬 | — |
| 너비 | 상위 레이아웃의 가용 너비 | — |
| 테두리 | 없음 | — |
| 그림자 | 없음 | — |

너비는 Episode Header가 고정하지 않고 상위 화면이 정합니다. 높이는 다음 식으로 계산합니다.

```text
높이 = spacing.16 + Label line-height + spacing.4 + Title line-height + spacing.4 + Count line-height + spacing.16
```

기본 글자 크기에서 18 + 30 + 18에 padding과 간격을 더한 106px입니다. 글자 크기를 확대하면 높이를 고정하지 않고 콘텐츠에 맞춰 늘립니다.

## Label·Title

| 요소 | 폰트 | 색 | 토큰 |
|---|---|---|---|
| Label | Pretendard Variable Medium 500, 12px / 18px / 0px | `white` #FFFFFF | `typography.body.s`, `color.white` |
| Title | Jost Variable Bold 700, 24px / 30px / -0.8px | `white` #FFFFFF | `typography.accent.chapter`, `color.white` |

- Label은 에피소드 번호처럼 위치를 알리는 한 줄입니다 — `Episode 1, unit 02`.
- Title은 에피소드 이름입니다 — `Cosmetic`. Accent family에 없는 글자는 `font.family.accent`의 fallback 순서대로 Default family가 표시합니다.
- 두 줄 모두 Container의 가용 너비를 채우고 왼쪽 정렬합니다.

## Progress

Track과 Count를 가로로 나란히, 세로 중앙에 둡니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| Track ↔ Count 간격 | 8px | `spacing.8` |
| Track 너비 | Count를 뺀 나머지 너비 전체 | — |
| Track·Fill 높이 | 10px | 현재 대응 토큰 없음 |
| Track 배경 | `brand.reward-border` #C94B09 | `color.brand.reward-border` |
| Fill 배경 | `white` #FFFFFF | `color.white` |
| Track·Fill 모서리 | 알약 | `radius.full` |
| Fill 너비 | 끝낸 유닛 수 ÷ 전체 유닛 수 | — |
| Count 폰트 | Pretendard Variable Medium 500, 12px / 18px / 0px | `typography.body.s` |
| Count 색 | `white` #FFFFFF | `color.white` |
| Count 줄바꿈 | 없음. 한 줄 유지 | — |

Track은 넘치는 부분을 잘라, 등장 중인 Fill과 Sheen이 Track의 둥근 끝 밖으로 보이지 않게 합니다.

### Sheen

Progress entrance가 Fill일 때 Fill 위를 한 번 지나가는 장식 빛입니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| 색 | `feedback.warning` #FFC500 | `color.feedback.warning` |
| 너비 | Fill 너비의 40% | 현재 대응 토큰 없음 |
| 높이 | Fill 높이와 같음 | — |
| 모서리 | 알약 | `radius.full` |
| 불투명도 | 0 → 45% → 0 | `opacity.45` |

## 상태

Episode Header는 누를 수 없으므로 Pressed·Focused·Disabled를 정의하지 않습니다.

### 진행

| 상황 | 처리 |
|---|---|
| 0% | Fill을 그리지 않습니다. 너비 0인 Fill을 남기지 않습니다 |
| 0% 초과 100% 미만 | Fill 너비는 진행 비율 그대로입니다 |
| 100% | Fill이 Track을 완전히 덮습니다. 별도 표현은 없습니다 |

### 등장

Progress entrance가 Fill이면 Fill이 Track 왼쪽 밖에서 밀려 들어오고, 그 뒤에 Sheen이 한 번 지나갑니다. 너비가 아니라 위치를 옮기므로 Fill의 둥근 오른쪽 끝이 찌그러지지 않습니다.

| 대상 | 변화 | duration | easing | 시작 지연 |
|---|---|---|---|---|
| Fill | 위치: Fill 너비만큼 왼쪽 밖 → 제자리 | `motion.duration.d8` 600ms | `motion.easing.enter` | `motion.duration.d4` 200ms |
| Sheen | 위치: 자기 너비만큼 왼쪽 밖 → 자기 너비의 250% 오른쪽, 불투명도 0 → `opacity.45` → 0 | `motion.duration.d9` 1000ms | `motion.easing.easing` | `motion.duration.d9` 1000ms |

- 시작 지연 200ms는 띠가 화면에 먼저 자리 잡는 동안 기다리는 시간입니다.
- Sheen은 Fill이 다 들어온 뒤에 시작합니다. 반복하지 않습니다.
- Progress entrance가 None이면 Fill을 진행 비율의 너비로 바로 그리고 Sheen을 두지 않습니다.
- **동작 줄이기에서는 등장 모션을 쓰지 않습니다.** Fill을 진행 비율의 너비로 즉시 반영하고 Sheen을 그리지 않습니다 — [Motion](../../foundations/motion.md)의 Reduced motion 정책을 따릅니다.

### 대비

| 조합 | 대비 | 기준 |
|---|---:|---:|
| Title `white` ↔ `brand.primary` 배경 | 3.016:1 | 3:1 |
| Label `white` ↔ `brand.primary` 배경 | 3.016:1 | 4.5:1 |
| Count `white` ↔ `brand.primary` 배경 | 3.016:1 | 4.5:1 |
| Fill `white` ↔ Track `brand.reward-border` | 4.673:1 | 3:1 |
| Track `brand.reward-border` ↔ `brand.primary` 배경 | 1.549:1 | 3:1 |

Title은 24px Bold라 큰 텍스트 기준 3:1을 적용하고 충족합니다. Label과 Count는 12px 일반 텍스트라 4.5:1을 적용하며 3.016:1로 기준에 미달합니다. Track과 배경의 경계도 3:1에 미달합니다. 진행 정도는 Fill과 Track의 대비, Count의 수, 접근성 이름으로 함께 전달합니다. 두 조합은 임시 예외이며 적용 범위와 기록 방식은 [Accessibility의 임시 시각 예외](../../foundations/accessibility.md#임시-시각-예외)를 따릅니다.

## 접근성

- **띠 전체를 접근성 요소 하나로 노출합니다.** Label·Title·Count를 따로 읽으면 `7 / 20`이 무엇의 수인지 알 수 없습니다. 안쪽 텍스트는 개별 node로 노출하지 않습니다.
- **role은 heading입니다.** 화면의 현재 위치를 알리는 제목으로 전달합니다.
- **접근성 이름에 Label, Title, 진행을 순서대로 넣습니다.** 진행은 `유닛 20개 중 7개를 끝냈어요`처럼 단위와 전체 범위를 함께 말합니다. `7 / 20`을 기호 그대로 읽게 두지 않습니다.
- **Sheen은 장식입니다.** 접근성 트리에서 숨기고 입력을 받지 않습니다.
- **진행을 색만으로 전달하지 않습니다.** Fill 너비와 Count의 수를 항상 함께 표시합니다.
- **글자 크기를 확대해도 Count를 자르지 않습니다.** Track이 줄어들고 Count는 한 줄을 유지합니다.

## 사용 가이드

- **에피소드 단위의 위치와 진행을 알릴 때만 씁니다.** 한 화면에 하나만 두고, 목록 항목마다 반복하지 않습니다.
- **조작을 넣지 않습니다.** 나가기·뒤로 가기가 필요하면 [Back Header](./back-header.md)나 [Progress Header](./progress-header.md)를 함께 또는 대신 씁니다.
- **Label은 한 줄로 짧게 유지합니다.** 번역 시 길이가 늘어나므로 [International Design](../../foundations/international-design.md)의 팽창률을 확인합니다.
- **Title이 학습 대상 언어의 콘텐츠면 번역하지 않습니다.** 대상 언어의 `lang` 속성을 붙이고 UI 문구처럼 고치지 않습니다.
- **Count의 수는 아라비아 숫자로 씁니다.** 접근성 이름의 문구는 [Writing Tone](../../foundations/writing-tone.md)을 따릅니다.
- **등장 모션은 띠가 처음 나타날 때만 씁니다.** 진행 값이 바뀔 때마다 Sheen을 반복하지 않습니다.
- **배경색을 다른 표면으로 바꾸지 않습니다.** 흰 텍스트와 Fill은 `brand.primary` 위에서만 이 스펙의 대비를 가집니다.

관련 값은 [Color](../../foundations/color.json), [Typography](../../foundations/typography.json), [Spacing](../../foundations/spacing.json), [Radius](../../foundations/radius.json), [Motion](../../foundations/motion.md), 접근성 기준은 [Accessibility](../../foundations/accessibility.md)를 참고합니다.
