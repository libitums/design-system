# Bottom Sheet

화면 아래에서 올라와 **현재 화면을 떠나지 않고** 부가 작업을 처리하는 레이어입니다. 학습 중 오디오 다시 듣기, 문장 복습처럼 흐름을 끊지 않아야 하는 동작에 씁니다.

---

## 구조

```
Scrim (화면 전체, 반투명 어두운 막)
└── Sheet (하단 정렬, 상단 모서리 16)
    ├── Handle       40 × 6, 가운데                  (끌어 닫을 수 있을 때만)
    ├── Header       오버라인 + 타이틀 · 닫기 버튼   (위 여백 20)
    ├── Description  본문 (선택)                     (위 여백 20)
    ├── Content      콘텐츠 slot (선택)              (위 여백 20)
    └── Action       버튼 (선택)                     (위 여백 20)
```

사용하지 않는 영역은 위 여백과 함께 제거하고 빈 자리를 남기지 않습니다.

---

## 옵션

| 옵션 | 값 | 용도 |
|---|---|---|
| Dismiss | Dismissible / Non-dismissible | 사용자가 고르지 않고 시트를 닫을 수 있는지 결정. 기본값은 Dismissible |
| Drag | On / Off | 아래로 끌어 닫기와 Handle 제공 여부. 기본값은 On이고 Non-dismissible에서는 항상 Off |
| Overline | None / Overline | 시트의 분류 안내 |
| Description | None / Description | 타이틀을 보충하는 설명 |
| Content | None / Content | 목록·선택지처럼 설명과 버튼 사이에 두는 콘텐츠 |
| Action | None / 1개 이상 | 시트에서 실행하는 행동 |

| Dismiss | 닫기 버튼 | Handle | Scrim 탭 | 아래로 끌기 |
|---|---|---|---|---|
| Dismissible | 있음 | Drag가 On일 때 있음 | 닫힘 | Drag가 On일 때 닫힘 |
| Non-dismissible | 없음 | 없음 | 아무 일도 일어나지 않음 | 아무 일도 일어나지 않음 |

Non-dismissible은 다음으로 넘어가려면 반드시 하나를 골라야 하는 선택에만 씁니다. 닫는 방법이 Action뿐이므로 Action을 1개 이상 둡니다.

---

## Scrim

| 항목 | 값 | 토큰 |
|---|---|---|
| 배경 | `gray.950` #1A1C20 45% — `rgba(26, 28, 32, .45)` | `color.gray.950`, `opacity.scrim` |
| 범위 | 화면 전체 | — |
| 쌓임 순서 | `elevation.z.sheet` | — |

Scrim을 누르면 시트를 닫습니다. Scrim은 [Overlay](./overlay.md)의 Screen · Dismiss Tap 조합입니다. Non-dismissible에서는 Scrim을 눌러도 닫히지 않으며 Screen · Dismiss None 조합입니다.

---

## Sheet

| 항목 | 값 | 토큰 |
|---|---|---|
| 배경 | `white` #FFFFFF | `color.white` |
| 모서리 | **상단 두 모서리만 16px** (하단 0) | `radius.lg` |
| 가로 패딩 | 16px | `spacing.16` |
| 상단 패딩 | 12px | `spacing.12` |
| 하단 패딩 | 20px | `spacing.20` |
| 그림자 | `0 -10px 14px rgba(26, 28, 32, .2)` — 위쪽으로 | — |
| 정렬 | 화면 하단에 밀착 | — |

- 높이는 내용에 따라 결정됩니다. 화면 높이를 넘지 않게 하고, 넘으면 내부를 스크롤합니다.
- **Sheet 위로 화면 상단에서 64px(`spacing.64`)을 항상 비웁니다.** 큰 글자에서 Sheet가 화면만큼 커져도 닫기 버튼이 상태 표시줄·노치 아래로 들어가지 않게 합니다. 일반 높이의 Sheet는 하단에 붙으므로 모양이 달라지지 않습니다.
- 하단 패딩에 `layout.safe-area.bottom`을 더합니다. 홈 인디케이터에 버튼이 가리지 않아야 합니다.
- 모서리 16px은 이 시스템에서 시트만 씁니다. 헤더·버튼·카드는 12px(`radius.md`)입니다.

### Handle

| 항목 | 값 | 토큰 |
|---|---|---|
| 크기 | 40 × 6 | `spacing.40`, `spacing.6` |
| 배경 | `gray.300` #EEEFF1 | `color.gray.300` |
| 모서리 | 알약 | `radius.full` |
| 정렬 | 가로 가운데 | — |

아래로 끌어 닫을 수 있다는 것을 알리는 표시입니다. 끌어 닫기를 지원하지 않으면 Handle을 두지 마세요. Handle을 두지 않아도 높이 6px의 자리는 유지해 Header의 위치가 달라지지 않게 합니다.

---

## Header

위 여백 20px (`spacing.20`). 양끝 정렬.

| 위치 | 요소 | 스펙 |
|---|---|---|
| 좌 · 위 | 오버라인 | `typography.label.m` (12px / lh 16) · `fg.brand` #B94208 |
| 좌 · 아래 | 타이틀 | `typography.heading.s` (18px / lh 24) · `fg.neutral` #1A1C20 |
| 우 | 닫기 버튼 | 아래 표 참고 |

- 오버라인과 타이틀 사이 간격 4px (`spacing.4`).
- 오버라인은 **이 시트가 무엇에 대한 것인지** 분류를 알려줍니다 — `lesson actions`.
- 타이틀은 **무엇을 물어보는지** 한 줄로 말합니다 — `Need a moment?`
- 오버라인은 생략할 수 있습니다. 타이틀은 필수입니다.
- Non-dismissible에서는 닫기 버튼을 두지 않고 타이틀이 그 자리까지 너비를 채웁니다. Header의 최소 높이 48px(`spacing.48`)은 유지합니다.

### 닫기 버튼

| 항목 | 값 | 토큰 |
|---|---|---|
| 크기 | 40 × 40 | `spacing.40` |
| 배경 | `gray.100` #F7F8F9 | `color.gray.100` |
| 모서리 | 12px | `radius.md` |
| 아이콘 | 18 × 18. `8-ui/cross`, `fg.neutral-subtle` #868B94 | 크기는 현재 대응 토큰 없음 |
| Hit area | 48 × 48, 버튼을 우측 상단에 맞춤 | `spacing.48` |

| 상태 | 배경 | 아이콘 |
|---|---|---|
| Default | `gray.100` #F7F8F9 | `fg.neutral-subtle` #868B94 |
| Pressed | `gray.300` #EEEFF1 | `fg.neutral` #1A1C20 |

Pressed의 색은 [Button](./button.md)의 Subtle과 같습니다. 닫기 버튼에는 행동의 목적을 말하는 접근성 이름이 반드시 있어야 합니다.

### Focused

닫기 버튼은 Default·Pressed 표현을 유지하고 48 × 48 focusable hit area 바깥에 `white` #FFFFFF 2px inner ring과 `border.strong` #141115 2px outer ring을 표시합니다. 각 두께는 `stroke.width.strong`, ring 사이 간격은 `spacing.0`, 전체 외곽 범위는 `spacing.4`, 형태는 `radius.md`를 따릅니다 — [Accessibility](../foundations/accessibility.md) 참고.

---

## Description

위 여백 20px (`spacing.20`).

| 항목 | 스펙 |
|---|---|
| 본문 | `typography.body.m` (14px / lh 20) · `fg.neutral-muted` #555D6D |

타이틀을 보충하는 설명입니다. 없어도 되면 생략하고, 두세 줄을 넘기지 마세요 — `foundations/writing-tone.md`의 *Focus on One Purpose* 참고.

큰 글자 등으로 Sheet가 최대 높이에 닿으면 Description 영역이 줄어들며 그 안에서 세로로 스크롤합니다.

---

## Content

위 여백 20px (`spacing.20`).

Description과 Action 사이에 두는 콘텐츠 slot입니다. 목록, 선택지처럼 문장만으로 담을 수 없는 내용을 기존 컴포넌트로 조합합니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| 위치 | Description 아래, Action 위 | — |
| 위 여백 | 20px | `spacing.20` |
| 너비 | Sheet 가로 패딩 안쪽을 채움 | — |
| 높이 | 콘텐츠에 맞춤. Sheet가 최대 높이에 닿으면 줄어듦 | — |
| 스크롤 | slot은 스스로 스크롤하지 않음 | — |

- **긴 목록은 slot 안에 스크롤 영역을 직접 둡니다.** 스크롤이 이어짐을 알리는 [Fog](./fog.md)는 스크롤 영역 바깥에 두어 목록을 따라 움직이지 않게 합니다.
- Content가 없으면 slot과 위 여백을 만들지 않습니다.

---

## Action

위 여백 20px (`spacing.20`).

[Button](./button.md)을 **M 사이즈(36px), Fill**로 씁니다.

| 위치 | 변형 |
|---|---|
| 첫 번째 | Brand |
| 두 번째부터 | Subtle |

Action은 Button의 아이콘(라벨 앞 또는 뒤), Loading, Disabled를 그대로 사용합니다. Action의 Focused는 [Button](./button.md)의 공통 Focused 스펙을 그대로 사용합니다. Disabled Action에는 ring을 표시하지 않습니다.

- 버튼은 **하나만** 두는 것이 기본입니다. 두 개 이상 필요하면 세로로 쌓고 간격 8px(`spacing.8`), 강조가 높은 것을 위에 둡니다.
- Dismissible에서는 취소를 버튼으로 만들지 말고 닫기 버튼과 Scrim 탭에 맡깁니다.
- Action은 Sheet가 최대 높이에 닿아도 줄어들지 않고 하단에 남습니다.
- Action이 없으면 영역과 위 여백을 만들지 않습니다.

---

## 전환

| 대상 | 나타남 | 사라짐 |
|---|---|---|
| Scrim | 불투명도 0 → 1 | 1 → 0 |
| Sheet | 화면 아래 바깥에서 최종 위치까지 올라옴 | 역방향 |
| 시간 · 가속도 | `motion.duration.sheet`(300ms) · `motion.easing.enter` | 같은 시간 · `motion.easing.exit` |

- Sheet와 Scrim은 같은 시간에 움직입니다. Scrim이 먼저 사라지거나 늦게 남지 않습니다.
- 아래로 끌 때는 손가락을 따라가고, 놓으면 남은 거리를 `motion.duration.sheet` 안에 `motion.easing.exit`로 닫거나 `motion.easing.enter`로 되돌립니다.
- 전환 중에도 닫기 버튼과 Scrim 탭을 받습니다. 닫히는 중에 다시 열면 현재 위치에서 이어서 올라옵니다.
- Non-dismissible은 끌어도 Sheet가 움직이지 않습니다.

동작 줄이기가 켜져 있으면 이동을 없애고 Sheet도 불투명도만 전환합니다 — [Motion](../foundations/motion.md) 참고.

---

## 사용 가이드

- **현재 흐름을 떠나지 않아야 할 때만** 씁니다. 화면을 완전히 바꿔야 하는 작업은 새 화면으로 보내세요.
- **경고에는 쓰지 마세요.** 되돌릴 수 없는 동작의 확인이나 무언가를 잃는 상황의 경고는 Non-dismissible로 만들지 말고 [Dialog](./dialog.md)를 씁니다.
- **Dismissible은 닫는 방법을 셋 다 열어둡니다** — 닫기 버튼, Scrim 탭, 아래로 끌기.
- **Non-dismissible은 고를 때까지 머물러야 하는 선택에만 씁니다.** 목록·선택지처럼 Content가 필요하거나 선택지가 셋 이상이라 Dialog에 담을 수 없을 때 쓰고, 닫아도 되는 부가 작업은 Dismissible로 둡니다.
- **열리면 focus를 Sheet 안으로 옮기고 닫으면 원래 위치로 되돌립니다.** 아래로 끌 수 없는 입력에도 Dismissible은 닫기 버튼을, Non-dismissible은 Action을 제공합니다 — [Accessibility](../foundations/accessibility.md) 참고.
- **내용이 길면 시트 안에서 스크롤**하고, Handle과 Header는 상단에, Action은 하단에 고정합니다.
- **문구는 `foundations/writing-tone.md`를 따릅니다.** 타이틀에는 마침표를 붙이지 않고, 버튼 라벨은 기능 이름이 아니라 목적을 말합니다.
