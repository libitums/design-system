# Back Header

이전 화면으로 돌아가는 경로와 **지금 보고 있는 것이 무엇인지**를 함께 보여주는 헤더입니다.

색상은 `foundations/color.json`, 타이포그래피는 `foundations/typography.json`, 여백은 `foundations/spacing.json`의 토큰으로 매핑했습니다.

---

## 구조

```
Container (패딩 8 / 16, 하단 모서리 12, 최소 높이 64)
├── 좌  뒤로가기 묶음                              남은 너비를 채움
│   ├── 아이콘 상자 48 × 48 (아이콘 24 가운데)
│   └── 타이틀 + 서브타이틀                        상자와 간격 16
└── 우  정보 control 48 × 48 (선택, 아이콘 24 가운데)
```

양끝 정렬(`space-between`)입니다. 좌측 묶음이 남은 너비를 채우고 정보 control은 오른쪽 끝에 고정합니다.

---

## Container

| 항목 | 값 | 토큰 |
|---|---|---|
| 배경 | #FFF3EA | `background.elevated` |
| 가로 패딩 | 16px | `spacing.16` |
| 세로 패딩 | 8px | `spacing.8` |
| 모서리 | **하단 두 모서리만 12px** (상단 0) | `radius.md` |
| 최소 높이 | 64px (8 + 48 + 8) | `spacing.64` |
| 너비 | 화면 가로 꽉 채움 | — |
| 쌓임 순서 | 고정 바 | `elevation.z.sticky` |

화면 최상단에 밀착합니다. Elevated 배경이라 아래 콘텐츠가 스크롤되며 헤더를 통과하지 않고, 하단 모서리의 곡선이 콘텐츠와의 경계를 만듭니다. 하단에 밀착하며 상단 모서리만 둥근 [Bottom Navigator](../bottom-navigator.md)와 대칭이고, 네 모서리가 모두 둥근 [Progress Header](./progress-header.md)와는 다릅니다.

콘텐츠가 헤더 아래로 스크롤될 때 경계를 더 분명히 하려면 `elevation.shadow.s1`을 더합니다. 기본은 그림자 없음입니다.

---

## 좌측 — 뒤로가기 + 제목

아이콘 상자와 텍스트 블록 사이 간격 16px (`spacing.16`).

| 요소 | 스펙 |
|---|---|
| 아이콘 상자 | 48 × 48 (`spacing.48`). 줄어들지 않는 고정 크기이며 아이콘을 가로·세로 가운데에 둡니다 |
| 뒤로가기 아이콘 | 24 × 24 (`icon.size.md`). `8-ui/arrow-left-03`, `fg.neutral-subtle` #868B94 |
| 텍스트 블록 | 최소 높이 48 (`spacing.48`). 타이틀과 서브타이틀을 세로 가운데에 두고 남은 너비를 채웁니다 |
| 타이틀 | `typography.label.l` (14px / lh 20) · `fg.neutral` #1A1C20 |
| 서브타이틀 | `typography.body.s` (12px / lh 18) · `fg.neutral-muted` #555D6D |

- 타이틀과 서브타이틀 사이 간격은 4px (`spacing.4`).
- 아이콘 상자는 배경·테두리 없이 자리만 잡습니다. 아이콘은 상자 가장자리에서 12px 안쪽에 놓여, 화면 왼쪽 끝에서 28px 떨어집니다(가로 패딩 16 + 12).
- 타이틀은 **어디에 있는지**(`Episode 04`), 서브타이틀은 **무엇을 하는지**(`Listening "저기요"`)를 나타냅니다.
- **아이콘과 제목 묶음 전체가 하나의 터치 영역**입니다. 아이콘만 누를 수 있게 하지 마세요.

---

## 우측 — 정보

| 요소 | 스펙 |
|---|---|
| 정보 control | 48 × 48 (`spacing.48`). 줄어들지 않는 고정 크기이며 아이콘을 가로·세로 가운데에 둡니다 |
| 정보 아이콘 | 24 × 24 (`icon.size.md`). `8-ui/info-02`, `fg.neutral-subtle` #868B94 |

이 화면에서 무엇을 하는지 설명이 필요할 때만 둡니다. 쓰지 않으면 정보 control을 두지 않고 좌측 묶음이 그 너비까지 채우며, 타이틀은 그대로 좌측 정렬을 유지합니다. 정보를 여는 동작이 없으면 아이콘만 남겨 두지 않습니다.

---

## 상태

[Progress Header](./progress-header.md)의 나가기 버튼과 같은 규칙입니다. 배경 없이 아이콘 색만 바꿔서 크기가 흔들리지 않게 합니다.

| 상태 | 아이콘 |
|---|---|
| Default | `fg.neutral-subtle` #868B94 |
| Pressed | `fg.neutral` #1A1C20 |

- 뒤로가기와 정보는 서로 독립적으로 반응합니다. 한쪽을 눌러도 다른 쪽 아이콘은 바뀌지 않습니다.
- 뒤로가기는 아이콘과 제목 묶음을 함께 누른 상태로 처리합니다. Pressed에서 **타이틀·서브타이틀 색은 바뀌지 않습니다** — 아이콘만 반응합니다.
- 뒤로가기에 Disabled는 없습니다. 돌아갈 길은 언제나 열려 있어야 합니다.

### Focused

뒤로가기 control과 정보 control은 각각 자신의 최소 48 × 48 focusable hit area 바깥에 `white` #FFFFFF 2px inner ring과 `border.strong` #141115 2px outer ring을 표시합니다. 각 두께는 `stroke.width.strong`, ring 사이 간격은 `spacing.0`, 전체 외곽 범위는 `spacing.4`, 형태는 `radius.md`를 따릅니다. 뒤로가기 control은 아이콘과 제목 묶음 전체를 하나의 focus node로 유지합니다 — [Accessibility](../../foundations/accessibility.md) 참고.

---

## 사용 가이드

- **Progress Header와 함께 쓰지 마세요.** 학습 세션 중에는 Progress Header, 그 밖의 하위 화면에서는 Back Header를 씁니다.
- **서브타이틀은 생략할 수 있습니다.** 타이틀만으로 충분하면 한 줄로 두고, 이때 타이틀은 48px 텍스트 블록의 세로 가운데에 오고 헤더 높이는 64px을 유지합니다.
- **제목이 길면 한 줄로 자르고 말줄임(`…`)** 합니다. 두 줄로 늘리면 헤더 높이가 변해 아래 콘텐츠가 밀립니다.
- **번역 시 제목이 크게 늘어납니다.** 짧은 문구일수록 팽창률이 높습니다 — `foundations/international-design.md` 참고.
- **뒤로가기 control은 전체 48 × 48 hit area와 접근성 이름을 제공합니다.** 접근성 이름에는 돌아가는 행동과 타이틀을 함께 담고, 아이콘과 제목을 별도 focus node로 나누지 않습니다 — [Accessibility](../../foundations/accessibility.md) 참고.
- **정보 control에도 48 × 48 hit area와 접근성 이름을 제공합니다.** 아이콘만 있는 control이므로 무엇을 여는지 이름으로 알립니다.
- **제목 문구는 `foundations/writing-tone.md`를 따릅니다.** 수는 아라비아 숫자로 쓰고(`Episode 04`), 제목에는 마침표를 붙이지 않습니다.
