# Bottom Navigator

화면 하단에서 앱의 최상위 목적지를 오가는 탭 바입니다. 색상은 `foundations/color.json`, 모서리는 `foundations/radius.json`, 아이콘은 `foundations/iconography.json`의 토큰으로 매핑했습니다.

**아이콘만 사용하고 텍스트 라벨은 없습니다.**

---

## 구조

```
Bar (`background.primary` 배경, 상단 모서리 24, 그림자 없음)
└── Cell × 3~5 — 가로 중앙 정렬, 간격 32px (5개면 양끝 맞춤)
    ├── default  아이콘만
    ├── active   브랜드 컬러 알약 배경 + 흰 아이콘
    ├── action   브랜드 컬러 원 + 흰 아이콘 (선택)
    └── Badge    아이콘 우측 상단 (선택)
```

---

## Bar

| 항목 | 값 | 토큰 |
|---|---|---|
| 배경 | `background.primary` #FFFDFC | `color.background.primary` |
| 모서리 | 상단만 24px (하단 0) | `radius.xl` |
| 패딩 | 위 8px / 좌우 24px / 아래 12px | `spacing.8` / `spacing.24` / `spacing.12` |
| 높이 | 68px — 위 패딩 8 + Cell 48 + 아래 패딩 12 | — |
| 셀 간격 | 32px (셀 3~4개) | `spacing.32` |
| 정렬 | 가로 중앙 | — |
| 그림자·구분선 | 없음 | — |

- 화면 가로를 꽉 채웁니다. 콘텐츠와 Bar는 둥근 모서리와 배경 차이로 구분합니다.
- **하단 고정은 Bar를 담는 상위 셸이 맡습니다.** Bar는 스스로 화면에 고정되지 않고, 셸이 콘텐츠 아래에 Bar를 세우며 `layout.safe-area.bottom`을 한 번만 더합니다.
- 아래 패딩 12px은 Bar 배경이 화면 바닥까지 닿은 채 아이콘만 띄우는 여백입니다. Bar를 화면 바닥에서 띄워 그 아래로 화면 배경이 비치게 하지 않습니다.

### 셀 배치

| 셀 개수 | 셀 너비 | 배치 | 토큰 |
|---|---:|---|---|
| 3~4개 | 64px | 가운데로 모으고 간격 32px | `spacing.64`, `spacing.32` |
| 5개 | 56px | Bar 패딩 안쪽 너비에 양끝 맞춤(space-between), 간격은 남는 너비를 균등 분배 | `spacing.48` + `spacing.8` |

3~4개에서는 셀 개수가 바뀌어도 셀 크기와 간격이 변하지 않습니다. 5개는 64px 셀과 32px 간격이 좁은 화면을 넘기 때문에 너비를 56px로 줄이고 고르게 놓습니다.

---

## Cell

| 항목 | 값 | 토큰 |
|---|---|---|
| 크기 | 64 × 48px (셀 5개면 56 × 48px) | `spacing.64`, `spacing.48` |
| 아이콘 | 32 × 32 | `icon.size.lg` |
| 모서리 | 알약 | `radius.full` |
| 정렬 | 아이콘을 수평·수직 중앙 | — |
| Hit area | Cell 전체 | `spacing.48` |

**Cell의 크기는 상태와 관계없이 같습니다.** Active가 되어도 너비가 변하지 않아 이웃 셀이 옆으로 밀리지 않습니다. 알약 배경은 Cell과 같은 크기입니다.

### 상태

| 상태 | 배경 | 아이콘 | 모서리 |
|---|---|---|---|
| Default | 없음 | `fg.neutral-subtle` #868B94 | — |
| Pressed | 없음 | `fg.neutral-muted` #555D6D | — |
| Active | `brand.primary` #F46B18 | `fg.neutral-inverted` #FFFFFF | `radius.full` |
| Active Pressed | `brand.primary-pressed` #B94208 | `fg.neutral-inverted` #FFFFFF | `radius.full` |
| Disabled | 없음 | `fg.disabled` #DCDEE3 | — |

- 한 번에 **하나의 셀만 Active**입니다. Disabled 셀은 Active가 될 수 없습니다.
- Active는 현재 위치를 나타내는 상태이고, Pressed는 누르는 순간의 피드백입니다. 이미 Active인 셀을 누르면 Active Pressed가 됩니다.
- Active는 색과 알약 배경을 함께 써서 색만으로 선택을 알리지 않습니다.
- Active 알약과 Action의 `brand.primary` #F46B18는 Bar 배경 `background.primary` #FFFDFC와 2.974:1로 그래픽 기준 3:1에 미달하는 임시 예외입니다. 적용 범위와 기록 방식은 [Accessibility의 임시 시각 예외](../foundations/accessibility.md#임시-시각-예외)를 따릅니다.
- Default Pressed는 배경 없이 아이콘 색만 바뀝니다.

### Action

여러 기능을 여는 동작을 탭과 구분해 보여주는 원형 항목입니다. Cell의 크기와 hit area는 그대로 두고 알약 대신 원형 Surface를 둡니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| Surface | 48 × 48px 원, Cell 중앙 | `spacing.48`, `radius.full` |
| 배경 | `brand.primary` #F46B18 | `color.brand.primary` |
| 그림자 | `0 2px 10px rgba(26, 28, 32, .1)` | `elevation.shadow.s2` |
| 아이콘 | 32 × 32, `fg.neutral-inverted` #FFFFFF | `icon.size.lg`, `color.fg.neutral-inverted` |

| 상태 | 배경 | 아이콘 | 바깥 표시 |
|---|---|---|---|
| Default | `brand.primary` #F46B18 | `fg.neutral-inverted` #FFFFFF | `elevation.shadow.s2` |
| Pressed | `brand.strong` #B94208 | `fg.neutral-inverted` #FFFFFF | `elevation.shadow.s2` |
| Active | `brand.primary` #F46B18 | `fg.neutral-inverted` #FFFFFF | 고리 |
| Active Pressed | `brand.strong` #B94208 | `fg.neutral-inverted` #FFFFFF | 고리 |

Active의 고리는 그림자를 대신합니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| 틈 | Surface 바깥 3px, `background.primary` #FFFDFC | 현재 대응 토큰 없음 |
| 고리 | 틈 바깥 2px, `brand.primary` #F46B18 | `stroke.width.strong`, `color.brand.primary` |

- Action은 Active가 되어도 알약으로 바뀌지 않습니다. 그림자가 고리로 바뀌는 형태 변화로 선택을 알립니다.
- 고리는 Cell 크기와 레이아웃을 바꾸지 않습니다. Bar의 위아래 패딩 안에 그려지므로 잘리지 않게 합니다.
- 그림자는 탭의 알약과 Action을 구분하는 용도입니다. 일반 Cell과 알약에는 그림자를 쓰지 않습니다.

### Focused

Focused는 Default·Pressed·Active·Active Pressed의 표현을 유지하고 각 Cell의 focusable hit area 바깥에 공통 ring을 더합니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| Inner ring | 2px solid, `white` #FFFFFF | `stroke.width.strong`, `color.white` |
| Outer ring | 2px solid, `border.strong` #141115 | `stroke.width.strong`, `color.border.strong` |
| Ring 사이 간격 | 0px | `spacing.0` |
| 전체 외곽 범위 | 4px | `spacing.4` |
| 형태 | Cell focusable hit area의 바깥 윤곽을 따르는 알약 | `radius.full` |

Disabled Cell은 focus 순서에서 제외하고 ring을 표시하지 않습니다. ring은 keyboard focus에만 표시합니다. 플랫폼별 적용은 [Accessibility의 Focus indicator](../foundations/accessibility.md#focus-indicator)를 따릅니다.

---

## Badge

새 소식을 표시합니다. 아이콘 영역의 우측 상단 모서리에서 바깥으로 4px(`spacing.4`) 걸치도록 배치하고, Active 셀에서는 알약 위에 겹칩니다.

| 종류 | 크기 | 배경 | 내용 |
|---|---|---|---|
| Dot | 8 × 8 | `feedback.incorrect` #DF4D54 | 없음 |
| Count | 높이 16px, 최소 너비 16px, 가로 패딩 4px | `feedback.incorrect-strong-surface` #A62E34 | `fg.neutral-inverted` #FFFFFF + `typography.label.s` |
| Label | Count와 같음 | `feedback.incorrect-strong-surface` #A62E34 | `fg.neutral-inverted` #FFFFFF + `typography.label.s` |

- 모두 모서리는 `radius.full`입니다.
- 개수를 정확히 보여줄 필요가 없으면 Dot을 씁니다.
- Count는 1 이상의 정수만 표시하고, 99를 넘으면 `99+`로 표시합니다.
- Label은 `NEW`처럼 줄바꿈 없는 짧은 글자만 씁니다. 글자가 길어지면 이웃 셀을 가리므로 문장을 넣지 않습니다.
- Badge는 Cell 밖으로 넘쳐도 잘리지 않게 합니다.

---

## 접근성

- **각 셀에 목적지 이름을 접근성 이름으로 붙입니다.** 아이콘만 있으므로 이름 없이는 목적지를 알 수 없습니다.
- **Active 셀은 선택 상태를 함께 알립니다.** 알약이나 고리 같은 시각 표현에만 맡기지 않습니다.
- **Disabled 셀에는 비활성 사유가 반드시 있어야 합니다.** 사유를 접근성 이름에 함께 넣어 왜 갈 수 없는지 알립니다.
- **Dot과 Label Badge에는 접근성 이름이 반드시 있어야 합니다.** Dot은 내용이 없고 Label은 화면의 글자만으로 뜻이 전달되지 않을 수 있어, 무엇을 알리는지 따로 적습니다. Count는 개수를 읽습니다.
- **Badge는 따로 노출하지 않습니다.** 접근성 트리에서 숨기고 셀 하나의 이름에 목적지, 선택 상태, 비활성 사유, Badge 내용 순서로 묶습니다.

공통 기준은 [Accessibility](../foundations/accessibility.md)를 따릅니다.

---

## 사용 가이드

- **셀 개수는 3~5개**로 유지합니다. 4개가 기준입니다.
- **최상위 목적지에만 씁니다.** 화면 안의 액션(저장, 공유, 제출)은 [Button](./button.md)을 쓰세요.
- **Action은 Bar에 1개까지만 둡니다.** 원형 항목이 여러 개면 탭과 구분하는 의미가 사라집니다.
- **Disabled는 예외적으로만 씁니다.** 잠긴 탭처럼 명확한 이유가 있을 때만 쓰고, 왜 갈 수 없는지 알려주세요.
- **아이콘은 `assets/icons`의 `padding` 변형을 씁니다.** 셀마다 아이콘의 광학 크기가 달라지지 않도록 고정 viewBox 변형이 필요합니다. 자세한 내용은 `foundations/iconography.json` 참고.
