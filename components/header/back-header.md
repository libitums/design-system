# Back Header

화면 맨 위에서 **이전 화면으로 돌아가는 길**을 주고, 필요하면 **지금 보고 있는 화면이 무엇인지**를 함께 알리는 헤더입니다. 학습 세션 안에서는 [Progress Header](./progress-header.md)를 씁니다.

색상은 `foundations/color.json`, 타이포그래피는 `foundations/typography.json`, 여백은 `foundations/spacing.json`의 토큰으로 매핑했습니다.

---

## 구조

```text
Back Header
├── Back control            뒤로가기. 항상 시작 가장자리
├── Title (선택)            Leading 또는 Center
│   └── Subtitle (선택)
└── Trailing (선택)         Info · Round Button · Slot
```

읽기 순서와 focus 순서는 Back control → Title → Trailing입니다.

---

## 옵션

| 옵션 | 값 | 용도 |
|---|---|---|
| Surface | Elevated / Plain / None | 헤더가 자기 면을 갖는지 |
| Title | Leading / Center / None | 제목을 뒤로가기 옆에 둘지, 행 가운데에 둘지, 본문에 맡길지 |
| Subtitle | Off / On | 제목 아래 보조 한 줄 |
| Trailing | None / Info / Round Button / Slot | 끝 가장자리에 두는 요소 |

Surface를 정하면 높이, 패딩, 뒤로가기의 형태, 제목 타이포그래피가 함께 정해집니다. 이 값들은 따로 고르지 않습니다.

| Surface | 언제 | 뒤로가기 | 제목 타이포그래피 | 최소 높이 |
|---|---|---|---|---:|
| Elevated | 위치(타이틀)와 하는 일(서브타이틀)을 좌측 정렬로 함께 보여주는 하위 화면 | 아이콘 | `typography.label.l` | 64px |
| Plain | 대화방과 그 설정처럼 콘텐츠가 헤더 아래에서 계속 스크롤되는 화면 | [Round Button](../round-button.md) Neutral L | `typography.heading.s` | 64px |
| None | 가입·설정·알림처럼 화면 배경 위에 뒤로가기만 얹는 화면 | Round Button Neutral XL | `typography.heading.m` | 56px |

### 조합 규칙

| Surface | Title | Subtitle | Trailing |
|---|---|---|---|
| Elevated | Leading | Off / On | None / Info |
| Plain | Center | Off / On | None / Round Button |
| None | None | Off | None / Slot |
| None | Center | Off | None |
| None | Leading | Off | None |

- **표에 없는 조합은 쓰지 않습니다.** Elevated와 Plain은 Title None을 쓰지 않습니다. 면을 가진 헤더는 그 면이 무엇의 머리인지 제목으로 알려야 합니다.
- **Center는 Elevated에 쓰지 않고, Leading은 Plain에 쓰지 않습니다.** 같은 Surface 안에서 제목 정렬이 화면마다 달라지면 안 됩니다.
- **Subtitle은 Title이 있는 Elevated·Plain에서만 씁니다.** None은 한 줄 높이 56px을 유지합니다.
- **Info는 Elevated에서만, Round Button은 Plain에서만 씁니다.** Trailing control의 형태는 그 Surface의 뒤로가기 형태와 맞춥니다.
- **Slot은 Surface None · Title None에서만 씁니다.** Center 제목은 행 전체의 가운데를 쓰므로 끝 가장자리에 다른 요소를 두지 않습니다.
- **한 화면에는 Back Header를 하나만 둡니다.** Progress Header와 함께 쓰지 않습니다.

---

## Surface Elevated

```text
Container (패딩 8 / 16, 하단 모서리 12, 최소 높이 64)
├── 시작  뒤로가기 묶음                             남은 너비를 채움
│   ├── 아이콘 상자 48 × 48 (아이콘 24 가운데)
│   └── Title + Subtitle                          상자와 간격 16
└── 끝    Info control 48 × 48 (선택, 아이콘 24 가운데)
```

### Container

| 항목 | 값 | 토큰 |
|---|---|---|
| 배경 | `background.elevated` #FFF3EA | `color.background.elevated` |
| 가로 패딩 | 16px | `spacing.16` |
| 세로 패딩 | 8px | `spacing.8` |
| 모서리 | 하단 두 모서리만 12px (상단 0) | `radius.md` |
| 최소 높이 | 64px (8 + 48 + 8) | `spacing.64` |
| 너비 | 화면 가로 꽉 채움 | — |
| 쌓임 순서 | 고정 바 | `elevation.z.sticky` |

화면 최상단에 밀착합니다. 아래 콘텐츠가 스크롤되며 헤더를 통과하지 않고, 하단 모서리의 곡선이 콘텐츠와의 경계를 만듭니다. 경계를 더 분명히 하려면 `elevation.shadow.s1`을 더합니다. 기본은 그림자 없음입니다.

### 뒤로가기 묶음

| 항목 | 값 | 토큰 |
|---|---|---|
| 아이콘 상자 | 48 × 48px, 줄어들지 않음. 배경·테두리 없음 | `spacing.48` |
| 뒤로가기 아이콘 | 24 × 24px, `8-ui/arrow-left-03` | `icon.size.md` |
| 아이콘 색 | `fg.neutral-subtle` #868B94 | `color.fg.neutral-subtle` |
| 아이콘 상자 ↔ 텍스트 | 16px | `spacing.16` |
| 텍스트 블록 | 최소 높이 48px, 세로 가운데, 남은 너비를 채움 | `spacing.48` |
| Title | 14px / 20px, `fg.neutral` #1A1C20 | `typography.label.l`, `color.fg.neutral` |
| Subtitle | 12px / 18px, `fg.neutral-muted` #555D6D | `typography.body.s`, `color.fg.neutral-muted` |
| Title ↔ Subtitle | 4px | `spacing.4` |

- Title은 **어디에 있는지**(`Episode 04`), Subtitle은 **무엇을 하는지**(`Listening "저기요"`)를 나타냅니다.
- **아이콘과 제목 묶음 전체가 하나의 터치 영역**입니다. 아이콘만 누를 수 있게 하지 않습니다.
- Title은 한 줄로 자르고 말줄임(`…`)합니다. Subtitle을 생략하면 Title이 48px 텍스트 블록의 세로 가운데에 오고 헤더 높이는 64px을 유지합니다.

### Trailing Info

| 항목 | 값 | 토큰 |
|---|---|---|
| Info control | 48 × 48px, 줄어들지 않음. 배경·테두리 없음 | `spacing.48` |
| 아이콘 | 24 × 24px, `8-ui/info-02` | `icon.size.md` |
| 아이콘 색 | `fg.neutral-subtle` #868B94 | `color.fg.neutral-subtle` |

이 화면에서 무엇을 하는지 설명이 필요할 때만 둡니다. Trailing None이면 자리를 비워 두지 않고 뒤로가기 묶음이 그 너비까지 채웁니다. 정보를 여는 동작이 없으면 아이콘만 남겨 두지 않습니다.

---

## Surface Plain

```text
Container (배경 background.primary, safe area 상단 포함)
└── Row (패딩 8 / 16, 최소 높이 64)
    ├── 시작 칸 48    Round Button Neutral L
    ├── Title + Subtitle                           남은 너비, 가운데 정렬
    └── 끝 칸 48      Round Button Neutral L 또는 빈 칸
```

### Container

| 항목 | 값 | 토큰 |
|---|---|---|
| 배경 | `background.primary` #FFFDFC | `color.background.primary` |
| 가로 패딩 | 16px | `spacing.16` |
| 세로 패딩 | 8px | `spacing.8` |
| 모서리 | 없음 | — |
| 최소 높이 | 64px (8 + 48 + 8) | `spacing.64` |
| 너비 | 화면 가로 꽉 채움 | — |
| 위치 | 스크롤 영역 밖 위쪽에 고정 | — |

배경은 `layout.safe-area.top`까지 이어 칠하고, Row는 그 아래에 놓습니다. 콘텐츠는 헤더 아래에서만 스크롤됩니다.

### 시작 칸·끝 칸

| 항목 | 값 | 토큰 |
|---|---|---|
| 칸 크기 | 48 × 48px, 줄어들지 않음 | `spacing.48` |
| 뒤로가기 | Round Button Neutral L, `8-ui/arrow-left-03` | — |
| Trailing Round Button | Round Button Neutral L, 행동에 맞는 아이콘 (`8-ui/menu` 등) | — |
| 버튼 정렬 | 칸의 시작 가장자리, 세로 가운데 | — |

- 칸이 Round Button L의 48 × 48 hit area입니다. 버튼의 크기·색·Pressed·Loading은 [Round Button](../round-button.md)을 그대로 따릅니다.
- **Trailing None이어도 끝 칸은 빈 채로 남깁니다.** 시작 칸과 같은 너비가 양쪽에 있어야 제목이 행의 가운데에 옵니다.

### Title·Subtitle

| 항목 | 값 | 토큰 |
|---|---|---|
| 영역 | 두 칸 사이의 남은 너비, 가로·세로 가운데 정렬 | — |
| Title | 18px / 24px, `fg.neutral` #1A1C20 | `typography.heading.s`, `color.fg.neutral` |
| Subtitle | 12px / 18px, `fg.neutral-muted` #555D6D | `typography.body.s`, `color.fg.neutral-muted` |
| Subtitle 강조 | `fg.brand` #B94208 | `color.fg.brand` |
| Title ↔ Subtitle | 0px | `spacing.0` |

- Subtitle이 On이면 Title과 Subtitle을 각각 한 줄로 자르고 말줄임합니다.
- Subtitle이 Off면 Title은 줄바꿈할 수 있고, 헤더 높이는 최소 높이에서 콘텐츠에 맞춰 늘어납니다.
- Subtitle 강조는 남은 횟수가 얼마 없을 때처럼 주의를 끌어야 하는 상태에만 씁니다 — `무료 메시지 1개 남았어요`. 색만 바꾸지 않고 문구가 상태를 말해야 합니다.

---

## Surface None

```text
Row (배경·패딩 없음, 최소 높이 56)
├── Back control   Round Button Neutral XL
├── Title (선택)    Center: 행 전체 기준 가운데 · Leading: 버튼 옆
└── Slot (선택)     남은 너비
```

### Row

| 항목 | 값 | 토큰 |
|---|---|---|
| 배경·모서리·그림자 | 없음 | — |
| 패딩 | 없음. 화면 여백 안쪽에 놓임 | — |
| 화면 위 여백 | 12px, safe area 아래 | `layout.screen.padding-top` |
| 화면 좌우 여백 | 16px | `layout.screen.padding-x` |
| 최소 높이 | 56px. Round Button XL의 높이 | `spacing.48` + `spacing.8` |
| 세로 정렬 | 가운데 | — |
| 위치 | 스크롤 영역 밖 위쪽에 고정 | — |

- 화면 배경은 `background.primary` #FFFDFC입니다. 헤더가 면을 갖지 않으므로 콘텐츠가 헤더 뒤로 지나가게 두지 않습니다.
- 뒤로가기는 Round Button Neutral XL에 `8-ui/arrow-left-03`을 씁니다. 버튼의 크기·색·Pressed·Loading은 [Round Button](../round-button.md)을 그대로 따릅니다.
- **돌아갈 곳이 없어 뒤로가기를 숨기는 화면에서도 Row의 높이는 유지합니다.** 같은 흐름의 화면 사이에서 본문이 위아래로 움직이지 않습니다.
- 어두운 단색 장면이나 이미지 위에 놓는 Title None 헤더는 Round Button Overlay XL을 쓰고, 대비 조건은 Round Button의 Overlay 규칙을 따릅니다.

### Title None

언어 선택 화면이나 인증 번호 입력 화면처럼 화면 제목이 본문의 첫 요소일 때 씁니다. 제목은 헤더가 아니라 본문이 `typography.heading.l`로 가집니다.

### Title Center

알림, 프로필 화면처럼 짧은 화면 이름 하나를 보여줄 때 씁니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| Title | 22px / 28px / -0.4px, `gray.800` #555D6D | `typography.heading.m`, `color.gray.800` |
| 정렬 | 행 전체 너비 기준 가로 가운데, 세로 가운데 | — |
| 좌우 비움 | 각각 56px. Round Button XL의 너비 | `spacing.48` + `spacing.8` |

- **Title은 행 전체를 기준으로 가운데 정렬합니다.** 뒤로가기와 남은 너비를 나눠 갖지 않습니다.
- 끝 가장자리에도 뒤로가기와 같은 너비를 비워 두어 제목이 버튼과 겹치지 않게 합니다.

### Title Leading

| 항목 | 값 | 토큰 |
|---|---|---|
| Title | 22px / 28px / -0.4px, `gray.800` #555D6D | `typography.heading.m`, `color.gray.800` |
| 뒤로가기 ↔ Title | 8px | `layout.gap.inline` |
| 정렬 | 뒤로가기 옆에서 남은 너비를 채움, 세로 가운데 | — |

### Trailing Slot

단계 표시, 재화·이용권 상태, `건너뛰기` 같은 Text [Button](../button.md)처럼 화면이 정하는 요소를 놓는 자리입니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| 위치 | 뒤로가기 뒤, 남은 너비 전체 | — |
| 뒤로가기 ↔ Slot | 16px | `spacing.16` |
| 세로 정렬 | 가운데 | — |

- Slot 안의 요소와 배치는 화면이 정합니다. Back Header는 자리만 정의합니다.
- **Slot의 내용이 Row의 높이를 56px보다 키우지 않게 합니다.** 글자 크기를 확대했을 때만 높이가 늘어납니다.
- 단계 표시처럼 화면 가운데에 와야 하는 요소는 끝 가장자리에 뒤로가기 너비와 간격만큼(`spacing.48` + `spacing.24`) 비워 균형을 맞춥니다.
- Slot 안의 control은 각자의 스펙과 48 × 48 hit area를 따르고, 뒤로가기의 hit area와 겹치지 않습니다.

---

## 상태

### 뒤로가기·Info (Surface Elevated)

배경 없이 아이콘 색만 바꿔서 크기가 흔들리지 않게 합니다.

| 상태 | 아이콘 |
|---|---|
| Default | `fg.neutral-subtle` #868B94 |
| Pressed | `fg.neutral` #1A1C20 |

- 뒤로가기와 Info는 서로 독립적으로 반응합니다. 한쪽을 눌러도 다른 쪽 아이콘은 바뀌지 않습니다.
- 뒤로가기는 아이콘과 제목 묶음을 함께 누른 상태로 처리합니다. Pressed에서 Title·Subtitle 색은 바뀌지 않습니다.
- 색 전환은 `motion.duration.color` 150ms · `motion.easing.easing`이며 동작 줄이기에서도 유지합니다 — [Motion](../../foundations/motion.md) 참고.

### Round Button (Surface Plain·None)

Default·Pressed·Loading·Focused와 전환, 동작 줄이기의 Pressed 표현은 [Round Button](../round-button.md)의 Neutral(어두운 장면 위에서는 Overlay) 상태를 그대로 따릅니다. Back Header는 값을 다시 정의하지 않습니다.

### Disabled

**뒤로가기에 Disabled는 없습니다.** 돌아갈 길은 언제나 열려 있어야 합니다. 돌아갈 곳이 없으면 비활성으로 두지 않고 뒤로가기를 그리지 않습니다.

### Focused

| 대상 | Ring을 두르는 영역 | 형태 |
|---|---|---|
| Elevated 뒤로가기 묶음 | 아이콘과 제목 묶음 전체 (최소 48 × 48) | `radius.md` |
| Elevated Info control | 48 × 48 hit area | `radius.md` |
| Plain의 Round Button L | 48 × 48 hit area | `radius.full` |
| None의 Round Button XL | 56 × 56 버튼 프레임 | `radius.full` |

모든 대상은 focusable 영역 바깥에 `white` #FFFFFF 2px inner ring과 `border.strong` #141115 2px outer ring을 표시합니다. 각 두께는 `stroke.width.strong`, ring 사이 간격은 `spacing.0`, 전체 외곽 범위는 `spacing.4`입니다. Ring이 화면 가장자리나 헤더 면의 clipping에 잘리지 않게 합니다 — [Accessibility](../../foundations/accessibility.md) 참고.

### 대비

| 조합 | 대비 | 기준 |
|---|---:|---:|
| Elevated Title `fg.neutral` ↔ `background.elevated` | 15.647:1 | 4.5:1 |
| Elevated Subtitle `fg.neutral-muted` ↔ `background.elevated` | 6.070:1 | 4.5:1 |
| Elevated 아이콘 `fg.neutral-subtle` ↔ `background.elevated` | 3.139:1 | 3:1 |
| Plain Title `fg.neutral` ↔ `background.primary` | 16.823:1 | 4.5:1 |
| Plain Subtitle `fg.neutral-muted` ↔ `background.primary` | 6.526:1 | 4.5:1 |
| Plain Subtitle 강조 `fg.brand` ↔ `background.primary` | 5.384:1 | 4.5:1 |
| None Title `gray.800` ↔ `background.primary` | 6.526:1 | 4.5:1 |

Round Button 아이콘과 그 배경의 대비는 [Round Button](../round-button.md)에 정의되어 있습니다.

---

## 접근성

- **뒤로가기의 hit area는 최소 48 × 48입니다.** Elevated는 아이콘과 제목 묶음 전체, Plain은 48 × 48 칸, None은 56 × 56 버튼 프레임이 hit area입니다. Trailing control의 hit area와 겹치지 않습니다.
- **뒤로가기의 접근성 이름에는 돌아가는 행동과 목적지를 담습니다.** 목적지를 알면 `설정으로 돌아가기`처럼 쓰고, 한 칸 뒤로 가는 것만 알면 `뒤로 가기`를 씁니다. 화살표 모양을 설명하지 않습니다.
- **Elevated의 뒤로가기는 아이콘과 제목을 하나의 focus node로 묶습니다.** 접근성 이름에 돌아가는 행동과 Title을 함께 담고, 아이콘과 제목을 별도 node로 나누지 않습니다. Title이 버튼 이름의 일부이므로 화면의 heading은 본문의 첫 제목이 맡습니다.
- **Plain·None의 Title은 heading으로 노출합니다.** 뒤로가기와 별개의 node이며, 화면에서 가장 높은 단계의 제목입니다. Subtitle은 Title 다음에 읽히는 일반 텍스트로 둡니다.
- **Title None이면 본문의 화면 제목이 heading을 맡습니다.** 뒤로가기 바로 다음에 읽히게 합니다.
- **Trailing의 아이콘 전용 control에는 접근성 이름을 붙입니다.** `메뉴 열기`처럼 무엇을 하는지 이름으로 알립니다. Slot의 단계 표시는 낱개 칸이 아니라 줄 전체를 하나의 상태로 알립니다.
- **RTL에서는 방향을 논리적으로 따릅니다.** 뒤로가기는 논리적 시작 가장자리, Trailing은 끝 가장자리로 옮기고 뒤로가기 화살표를 좌우 반전합니다. Center 제목은 그대로 가운데에 둡니다.
- **시스템 뒤로가기와 같은 동작을 합니다.** 플랫폼의 뒤로가기 버튼·제스처와 화면의 뒤로가기는 같은 곳으로 돌아갑니다.

---

## 사용 가이드

- **Surface는 화면 종류로 고릅니다.** 같은 흐름에 속한 화면들은 같은 Surface와 Title 옵션을 써서 뒤로가기와 제목의 위치가 화면마다 움직이지 않게 합니다.
- **Progress Header와 함께 쓰지 않습니다.** 학습 세션 중에는 Progress Header, 그 밖의 하위 화면에서는 Back Header를 씁니다.
- **뒤로가기는 항상 시작 가장자리에 둡니다.** Trailing 자리에 닫기나 뒤로가기를 하나 더 두지 않습니다.
- **Center 제목은 짧게 유지합니다.** 좌우를 비운 안쪽 너비에 들어가야 하고, 번역 시 짧은 문구일수록 크게 늘어납니다 — [International Design](../../foundations/international-design.md)의 팽창률 참고.
- **Elevated의 제목이 길면 한 줄로 자르고 말줄임합니다.** 두 줄로 늘리면 헤더 높이가 변해 아래 콘텐츠가 밀립니다.
- **None의 뒤로가기를 작은 Round Button으로 바꾸지 않습니다.** XL은 버튼 프레임이 곧 hit area라 헤더가 따로 영역을 넓히지 않습니다.
- **제목이 학습 대상 언어의 콘텐츠면 번역하지 않습니다.** 대상 언어의 `lang` 속성을 붙이고 UI 문구처럼 고치지 않습니다.
- **제목과 접근성 이름의 문구는 [Writing Tone](../../foundations/writing-tone.md)을 따릅니다.** 수는 아라비아 숫자로 쓰고(`Episode 04`), 제목에는 마침표를 붙이지 않습니다.

관련 값은 [Color](../../foundations/color.json), [Typography](../../foundations/typography.json), [Spacing](../../foundations/spacing.json), [Layout](../../foundations/layout.json), [Radius](../../foundations/radius.json), [Elevation](../../foundations/elevation.json), 접근성 기준은 [Accessibility](../../foundations/accessibility.md)를 참고합니다.
