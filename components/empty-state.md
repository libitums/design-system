# Empty State

목록이나 화면에 보여줄 것이 없을 때 그 자리를 채우는 안내입니다. 왜 비어 있는지와, 채울 방법이 있다면 그 방법을 알립니다. Empty State 자체는 누를 수 없으며 행동은 Action의 [Button](./button.md)이 맡습니다.

## 구조

```text
Empty State
├── Mark (선택)
│   └── Icon
├── Text
│   ├── Title (선택)
│   └── Description
└── Action (선택, Button 1개)
```

Empty State는 Mark, Text, Action만 포함합니다. 헤더, 탭, 검색 입력처럼 목록 바깥에 있던 요소는 그대로 두고 목록이 놓일 자리만 채웁니다.

## 옵션

각 옵션은 독립적으로 조합합니다. 조합 전체를 별도 variant로 만들지 않습니다.

| 옵션 | 값 | 용도 |
|---|---|---|
| Mark | 있음 / 없음 | 화면 전체가 비었음을 한눈에 알려야 하는지 |
| Title | 있음 / 없음 | 비어 있다는 사실과 그 다음 안내를 나눠 말해야 하는지 |
| Action | 있음 / 없음 | 사용자가 바로 채우러 갈 수 있는지 |

### 조합 규칙

- Description은 항상 둡니다. 화면의 한 구역만 비었을 때는 Description 한 줄만 씁니다.
- Mark와 Action은 Title이 있을 때만 씁니다.
- Action은 1개만 둡니다. 채울 방법이 여러 가지여도 가장 가까운 길 하나만 고릅니다.
- 한 화면에 Mark가 있는 Empty State는 하나만 둡니다.

## 공통 스펙

| 항목 | 값 | 토큰 |
|---|---|---|
| 정렬 | 모든 요소를 가로 가운데. 텍스트도 가운데 정렬 | — |
| 좌우 padding | 32px | `spacing.32` |
| Mark와 Title 사이 | 12px | `spacing.12` |
| Title과 Description 사이 | 12px | `spacing.12` |
| Description과 Action 사이 | 20px | `spacing.20` |
| 배경 | 없음. 놓인 표면을 그대로 드러냄 | — |
| 테두리 | 없음 | — |
| 그림자 | 없음 | — |

Empty State는 `white` #FFFFFF, `background.primary` #FFFDFC 같은 밝은 표면에 놓습니다.

### 세로 위치

| 놓이는 자리 | 위치 |
|---|---|
| 화면의 목록 영역 전체 | 남은 영역의 세로 가운데. 하단을 가리는 [Bottom Navigator](./bottom-navigator.md)가 있으면 그 높이를 뺀 영역의 가운데 |
| 화면 안의 한 구역 | 목록의 첫 항목이 놓일 자리. 위 여백은 그 구역의 목록 여백을 따름 |

### Mark

| 항목 | 값 | 토큰 |
|---|---|---|
| 크기 | 80 × 80px | `spacing.80` |
| 모서리 | 원형 | `radius.full` |
| 배경 | `gray.100` #F7F8F9 | `color.gray.100` |
| Icon 크기 | 40 × 40px | `icon.size.xl` |
| Icon 색 | `fg.neutral-subtle` #868B94 | `color.fg.neutral-subtle` |
| Icon 배치 | Mark의 가로·세로 가운데 | — |

- Icon은 비어 있는 대상을 나타내는 것 하나를 `padding` 변형에서 고릅니다 — [Iconography](../foundations/iconography.json) 참고.
- Mark는 장식입니다. Mark 없이도 Title과 Description만으로 뜻이 전달되어야 합니다.

### Text

| 요소 | 타이포그래피 | 색 | 줄 수 |
|---|---|---|---|
| Title | `typography.heading.s` (18px / lh 24) | `fg.neutral` #1A1C20 | 2줄까지 |
| Description | `typography.body.m` (14px / lh 20) | `fg.neutral-muted` #555D6D | 제한 없음 |

- Title은 무엇이 비어 있는지를, Description은 어떻게 하면 채워지는지를 말합니다.
- 텍스트는 줄이지 않고 줄바꿈합니다. 번역으로 길어져도 말줄임하지 않습니다 — [International Design](../foundations/international-design.md) 참고.

### Action

| 항목 | 값 |
|---|---|
| 컴포넌트 | [Button](./button.md) 1개 |
| 변형 | Brand 또는 Neutral |
| 사이즈 | L |
| 너비 | Hug |

Action의 색·상태·hit area·Focused는 Button 문서를 그대로 따릅니다. Empty State에서 따로 바꾸지 않습니다.

## 상태

Empty State는 누를 수 없으므로 Pressed·Focused·Disabled를 정의하지 않습니다. Action의 상태는 [Button](./button.md)이 정의합니다.

| 상황 | 표시 |
|---|---|
| 내용을 불러오는 중 | Empty State를 그리지 않음. [Skeleton](./skeleton.md)이나 [Spinner](./spinner.md)를 표시 |
| 불러왔고 내용이 없음 | Empty State를 표시 |
| 내용이 생김 | Empty State를 없애고 같은 자리에 내용을 표시 |

Empty State가 나타나고 사라질 때 전환은 두지 않습니다.

### 대비

| 조합 | 대비 | 기준 |
|---|---:|---|
| Title `fg.neutral` ↔ `white` | 17.061:1 | 텍스트 4.5:1 충족 |
| Title `fg.neutral` ↔ `background.primary` | 16.824:1 | 텍스트 4.5:1 충족 |
| Description `fg.neutral-muted` ↔ `white` | 6.619:1 | 텍스트 4.5:1 충족 |
| Description `fg.neutral-muted` ↔ `background.primary` | 6.527:1 | 텍스트 4.5:1 충족 |
| Mark Icon `fg.neutral-subtle` ↔ Mark `gray.100` | 3.220:1 | 그래픽 3:1 충족 |
| Mark `gray.100` ↔ `white` | 1.063:1 | 임시 예외 |
| Mark `gray.100` ↔ `background.primary` | 1.049:1 | 임시 예외 |

임시 예외로 적은 조합의 적용 범위와 기록 방식은 [Accessibility의 임시 시각 예외](../foundations/accessibility.md#임시-시각-예외)를 따릅니다.

Mark의 원은 Icon을 받치는 장식 면이며 그 경계로 정보를 전달하지 않습니다.

## 접근성

- **Mark는 접근성 트리에서 숨깁니다.** 원과 Icon 모두 장식이며 개별 node로 노출하지 않습니다.
- **Title은 heading으로 노출합니다.** 화면 전체가 비었을 때 보조 기술 사용자가 heading 탐색으로 바로 닿을 수 있어야 합니다.
- **Title, Description, Action 순서로 읽힙니다.** 시각 순서와 읽기 순서를 같게 둡니다.
- **Action은 Button의 접근성 기준을 따릅니다.** 48 × 48 hit area와 라벨이 곧 접근성 이름입니다.
- **사용자의 행동으로 목록이 비게 되면 알립니다.** 마지막 항목을 지워 Empty State로 바뀌었을 때 focus를 강제로 옮기지 않고 플랫폼의 announcement로 Title을 알립니다.

기준은 [Accessibility](../foundations/accessibility.md)를 따릅니다.

## 사용 가이드

- **정말 비었을 때만 씁니다.** 불러오는 중이거나 불러오지 못한 것을 빈 것처럼 보여주지 않습니다. 실패했다면 이유와 다시 시도하는 방법을 알립니다.
- **비어 있는 이유가 다르면 문구도 다르게 씁니다.** 아직 아무것도 없는 것과, 검색·필터 결과가 없는 것을 같은 문구로 뭉치지 않습니다.
- **채울 수 있으면 Action을 둡니다.** 사용자가 할 수 있는 일이 있는데 안내만 하고 끝내지 않습니다. 할 수 있는 일이 없으면 Action을 억지로 만들지 않습니다.
- **Action 라벨은 기능의 이름이 아니라 목적을 말합니다.** `친구 만나러 가기`처럼 누르면 무엇을 하게 되는지 적습니다.
- **Mark의 크기와 색을 화면마다 바꾸지 않습니다.** 강조가 더 필요하면 문구를 다듬고, 원을 키우거나 브랜드 색으로 칠하지 않습니다.
- **Icon으로 상태를 나르지 않습니다.** Icon이 없어도 같은 뜻이 전달되도록 Title과 Description을 씁니다.
- **문구는 [Writing Tone](../foundations/writing-tone.md)을 따릅니다.** 6번 Positive Sentences, 8번 User Actions, 9번 Emotions, 10번 Focus on One Purpose, 13번 Periods 원칙과 문서 끝의 체크리스트로 검토합니다. Title에는 마침표를 붙이지 않습니다.

| 요소 | 예시 |
|---|---|
| Title | `아직 대화가 없어요` |
| Description | `여정에서 친구를 만나면 대화를 시작할 수 있어요.` |
| Action | `친구 만나러 가기` |
| Description만 쓸 때 | `대화를 나누면 기억이 여기에 쌓여요.` |

관련 값은 [Color](../foundations/color.json), [Typography](../foundations/typography.json), [Spacing](../foundations/spacing.json), [Radius](../foundations/radius.json), [Iconography](../foundations/iconography.json)를 참고합니다.
