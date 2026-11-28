# Dialog

화면 가운데에 떠서 **사용자가 선택하기 전까지 진행을 막는** 레이어입니다. 되돌릴 수 없는 동작의 확인, 진행 중인 작업이 사라지는 상황의 경고에 씁니다.

> [Bottom Sheet](./bottom-sheet.md)와의 차이는 **닫는 방법과 용도**입니다. 시트는 기본적으로 닫기 버튼·Scrim 탭·아래로 끌기로 닫히지만, Dialog는 **Scrim을 눌러도 닫히지 않습니다.** 사용자가 버튼 중 하나를 반드시 골라야 합니다. 그래서 Dialog는 아껴 씁니다. 시트의 Non-dismissible도 고를 때까지 머물지만, 되돌릴 수 없는 동작의 확인과 경고는 Dialog가 맡고 Non-dismissible 시트는 목록·선택지처럼 Dialog에 담을 수 없는 선택이 맡습니다.

---

## 구조

```
Scrim (화면 전체, 반투명 어두운 막)
└── Container (화면 가운데, 모서리 16)
    ├── Media        그림 (선택)
    ├── Title        타이틀
    ├── Description  본문 (선택)     (위 여백 8)
    └── Actions      버튼 1~2개      (위 여백 20)
```

---

## Scrim

| 항목 | 값 | 토큰 |
|---|---|---|
| 배경 | `gray.950` #1A1C20 45% — `rgba(26, 28, 32, .45)` | `color.gray.950`, `opacity.scrim` |
| 범위 | 화면 전체 | — |
| 쌓임 순서 | `elevation.z.dialog` | — |

[Bottom Sheet](./bottom-sheet.md)와 같은 Scrim이지만 **탭해도 닫히지 않습니다.** Scrim은 [Overlay](./overlay.md)의 Screen · Dismiss None 조합입니다.

---

## Container

| 항목 | 값 | 토큰 |
|---|---|---|
| 배경 | `white` #FFFFFF | `color.white` |
| 모서리 | 16px | `radius.lg` |
| 패딩 | 20px | `spacing.20` |
| 그림자 | `0 4px 16px rgba(26, 28, 32, .12)` | `elevation.shadow.s3` |
| 좌우 여백 | 32px | `spacing.32` |
| 최대 너비 | 320px | 현재 대응 토큰 없음 |
| 정렬 | 화면 가로·세로 가운데 | — |

- 높이는 내용에 따라 결정됩니다.
- **닫기(X) 버튼을 두지 않습니다.** 선택을 강제하는 것이 이 컴포넌트의 목적입니다.

---

## Media

Title 위에 두는 선택 slot입니다. 상황을 한눈에 알리는 일러스트나 아이콘을 둡니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| 위치 | Container 상단, Title 위 | — |
| 정렬 | 가로 가운데 | — |
| 크기 | 콘텐츠에 맞춤 | — |

- Media가 없으면 slot을 만들지 않고 Title이 Container의 첫 요소가 됩니다.
- 장식용 Media는 접근성 트리에서 숨깁니다. 정보가 있는 Media에는 내용을 설명하는 대체 텍스트를 제공합니다.

---

## Title

| 항목 | 스펙 |
|---|---|
| 타이틀 | `typography.heading.s` (18px / lh 24) · `fg.neutral` #1A1C20 |

- **무엇이 일어나는지 한 줄로** 말합니다 — `학습을 그만둘까요?`
- 타이틀은 필수입니다. 생략할 수 없습니다.
- 질문형으로 쓰고 마침표를 붙이지 않습니다.

---

## Description

위 여백 8px (`spacing.8`).

| 항목 | 스펙 |
|---|---|
| 본문 | `typography.body.m` (14px / lh 20) · `fg.neutral-muted` #555D6D |

- **결과를 알려줍니다** — 무엇을 잃는지, 되돌릴 수 있는지.
- 두세 줄을 넘기지 마세요. 넘어가면 Dialog가 아니라 화면으로 만들 일입니다.
- 타이틀에서 이미 다 말했다면 생략합니다. 생략하면 위 여백도 함께 제거합니다.

---

## Actions

위 여백 20px (`spacing.20`).

[Button](./button.md)을 **XL 사이즈(56px), Fill**로 씁니다. Dialog의 Action은 그 순간 화면에서 가장 중요한 조작이므로 화면의 주 버튼과 같은 크기를 씁니다.

| 개수 | 배치 |
|---|---|
| 1개 | Brand 하나 |
| 2개 | 세로로 쌓고 간격 8px (`spacing.8`) |

**2개일 때 순서**

| 위치 | 역할 | 변형 |
|---|---|---|
| 위 | 사용자가 원래 하려던 것을 **계속**하는 쪽 | Brand |
| 아래 | 그만두거나 되돌리는 쪽 | Subtle |

### Action 상태

Action은 [Button](./button.md)의 아이콘(라벨 앞 또는 뒤), Loading, Disabled를 그대로 사용합니다.

| 상태 | 용도 | 동작 |
|---|---|---|
| Loading | 고른 동작을 처리하는 동안 | Dialog를 연 채로 Spinner를 보여주고, 탭을 받지 않음 |
| Disabled | 처리 중에 다른 쪽을 고르지 못하게 할 때 | 탭을 받지 않고 focus 순서에서 제외 |

- **조작할 수 있거나 Loading 중인 Action이 최소 1개 있어야 합니다.** 모든 Action이 Loading 없이 Disabled이면 사용자가 Dialog에서 나갈 수 없습니다.
- **Loading 중인 Action이 있으면 뒤로가기·ESC로 닫을 수 없습니다.** 처리가 끝날 때까지 취소 경로를 두지 않습니다.

- **가로로 나란히 놓지 마세요.** 번역 시 라벨이 늘어나면 두 버튼의 폭이 어긋나고 잘립니다 — `foundations/international-design.md` 참고.
- **위험한 쪽을 기본값으로 두지 마세요.** 실수로 눌러도 손실이 없는 쪽이 위에 옵니다.
- Action의 Focused는 [Button](./button.md)의 공통 두 색 ring을 사용합니다. Dialog가 열리면 목적에 맞는 안전한 Action이나 Container로 focus를 옮기며, Disabled Action은 focus 순서에서 제외합니다.

---

## 동작

| 입력 | 결과 |
|---|---|
| Scrim 탭 | **아무 일도 일어나지 않음** |
| 뒤로가기 · ESC | 가장 아래 버튼(취소)과 동일. Loading 중인 Action이 있으면 아무 일도 일어나지 않음 |
| 버튼 탭 | 해당 동작 실행 후 닫힘. 처리에 시간이 걸리면 그 Action을 Loading으로 두고 끝난 뒤 닫힘 |
| Loading · Disabled 버튼 탭 | 아무 일도 일어나지 않음 |

### 전환

| 대상 | 나타남 | 사라짐 |
|---|---|---|
| Scrim | 불투명도 0 → 1 | 1 → 0 |
| Container | 불투명도 0 → 1, 크기 `motion.scale.enter` 0.96 → 1 | 역방향 |
| 시간 · 가속도 | `motion.duration.dialog`(250ms) · `motion.easing.enter` | 같은 시간 · `motion.easing.exit` |

동작 줄이기가 켜져 있으면 크기 변화를 없애고 불투명도만 전환합니다 — [Motion](../foundations/motion.md) 참고.

---

## 사용 가이드

- **되돌릴 수 없거나 무언가를 잃는 동작에만** 씁니다. 그 외의 부가 작업은 [Bottom Sheet](./bottom-sheet.md)입니다.
- **한 번에 하나만** 띄웁니다. Dialog 위에 Dialog를 쌓지 마세요.
- **알림·성공 메시지에 쓰지 마세요.** 선택할 것이 없다면 Dialog가 아닙니다.
- **버튼 라벨에 결과를 담습니다.** `확인`/`취소`가 아니라 `그만두기`/`계속 학습하기`처럼 무엇이 일어나는지 말합니다 — `foundations/writing-tone.md`의 *Function Names* 참고.
- **접근성:** 열릴 때 focus를 Dialog 안으로 옮기고 밖으로 나가지 않게 가둡니다. 닫히면 원래 위치로 되돌리고, 배경 콘텐츠는 접근성 트리에서 숨깁니다 — [Accessibility](../foundations/accessibility.md) 참고.
