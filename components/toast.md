# Toast

화면 위에 잠깐 떠서 방금 일어난 결과나 새 소식을 알리고 스스로 사라지는 표면입니다. 사용자의 판단을 기다리지 않는 알림에 쓰며, 답을 받아야 하면 [Dialog](./dialog.md)를 씁니다.

## 구조

```text
Toast
├── Leading (선택: Avatar 또는 Icon Badge)
├── Text
│   ├── Title
│   ├── Count (선택)
│   └── Description (선택)
└── Close (선택)
```

Toast는 Leading, Text, Close만 포함합니다. Button, 입력, 진행 바는 넣지 않습니다. 여러 Toast를 쌓는 Stack과 화면 안의 위치는 상위 화면이 조합합니다.

## 옵션

각 옵션은 독립적으로 조합합니다. 조합 전체를 별도 variant로 만들지 않습니다.

| 옵션 | 값 | 용도 |
|---|---|---|
| Leading | None / Avatar / Icon Badge | 누구의 소식인지, 무엇에 대한 결과인지 |
| Description | 없음 / 있음 | Title을 보충하는 한 줄 |
| Action | None / Open | Toast를 눌러 관련 화면으로 갈 수 있는지 |
| Position | Top / Bottom | 화면 위쪽에 뜨는지 아래쪽에 뜨는지 |

### 조합 규칙

- Title은 항상 표시합니다. Description만 있는 Toast는 만들지 않습니다.
- Close는 Action이 Open일 때만 둡니다. Action이 None인 Toast는 입력을 받지 않고 아래 화면의 탭을 가로채지 않습니다.
- Count는 Stack에 다 세우지 못한 소식이 있을 때 맨 아래 Toast에만 둡니다.
- Leading이 Avatar면 Description이 있을 때 sm, 없을 때 xs를 씁니다.
- Leading은 하나만 둡니다. Avatar와 Icon Badge를 함께 두지 않습니다.

## 공통 스펙

| 항목 | 값 | 토큰 |
|---|---|---|
| 배경 | `gray.900` #2A3038 | `color.gray.900` |
| 모서리 | 16px | `radius.lg` |
| 그림자 | 0 4px 16px, 12% | `elevation.shadow.s3` |
| 쌓임 순서 | 300 | `elevation.z.toast` |
| 위·아래 padding | 12px | `spacing.12` |
| 좌우 padding | 16px | `spacing.16` |
| Leading ↔ Text 간격 | 12px | `spacing.12` |
| 정렬 | Leading·Text·Close를 가로로 나란히, 세로 중앙 | — |
| 너비 | 화면 너비에서 좌우 여백을 뺀 전체 | — |
| 화면 좌우 여백 | 16px | `layout.screen.padding-x` |
| 테두리 | 없음 | — |

높이는 콘텐츠와 padding이 정하며 고정하지 않습니다.

```text
높이 = max(Leading 높이, Text 높이) + (spacing.12 × 2)
Text 높이 = Title line-height (+ spacing.2 + Description line-height)
```

### Text

| 요소 | 폰트 | 색 | 토큰 |
|---|---|---|---|
| Title | Pretendard Variable Bold 700, 14px / 20px / 0px | `white` #FFFFFF | `typography.label.l`, `color.fg.neutral-inverted` |
| Description | Pretendard Variable Medium 500, 12px / 18px / 0px | `gray.400` #DCDEE3 | `typography.body.s`, `color.gray.400` |

| 항목 | 값 | 토큰 |
|---|---|---|
| Title ↔ Description 간격 | 2px | `spacing.2` |
| Title ↔ Count 간격 | 8px | `spacing.8` |
| Text 너비 | Leading과 Close를 뺀 나머지 너비 전체 | — |
| Description 줄 수 | 한 줄. 넘치면 말줄임 | — |

- Title은 결과나 보낸 사람을 말합니다 — `Premium을 시작했어요`.
- Description은 Title을 보충하는 한 줄입니다 — `모든 대화를 이용할 수 있어요`. 새 메시지 알림처럼 Description이 사용자 콘텐츠의 미리보기면 문구를 고치지 않고 그대로 보여줍니다.
- Count는 [Tag](./tag.md)의 S, Brand Solid를 쓰고 `+2`처럼 세우지 못한 소식의 수를 표시합니다.

### Leading

| Leading | 크기 | 스펙 |
|---|---|---|
| Avatar | sm 32px 또는 xs 24px | [Avatar](./avatar.md)의 Size를 그대로 사용 |
| Icon Badge | 40 × 40px 원 | 아래 표 |

| Icon Badge 항목 | 값 | 토큰 |
|---|---|---|
| 크기 | 40 × 40px | `spacing.40` |
| 모서리 | 원 | `radius.full` |
| 배경 | `brand.primary` #F46B18 | `color.brand.primary` |
| Icon 크기 | 20 × 20px | `icon.size.sm` |
| Icon 색 | `white` #FFFFFF | `color.white` |

Leading은 크기를 유지하고 Text가 길어져도 줄어들지 않습니다.

### Close

| 항목 | 값 | 토큰 |
|---|---|---|
| Icon | `8-ui/cross`, 16 × 16px | `icon.size.xs` |
| Icon 색 | `gray.400` #DCDEE3 | `color.gray.400` |
| hit area | 48 × 48px | `spacing.48` |
| Text ↔ Close 간격 | 4px | `spacing.4` |
| Toast 오른쪽 padding | Close가 있으면 4px | `spacing.4` |

Close가 있으면 Close의 hit area가 Toast의 위·아래 padding을 대신하므로, Toast의 높이는 48px보다 작아지지 않습니다. Toast를 여는 영역과 Close의 hit area는 겹치지 않습니다.

### Position

| Position | 위치 | 토큰 |
|---|---|---|
| Top | safe area 위쪽 끝에서 8px 아래 | `layout.safe-area.top`, `spacing.8` |
| Bottom | 하단에 고정된 요소에서 12px 위 | `spacing.12` |

Toast는 스크롤 영역 밖에 두어 콘텐츠와 함께 움직이지 않게 합니다.

## 상태

| 상태 | 표시 |
|---|---|
| 나타남 | Toast가 등장하고 보조 기술에 내용을 한 번 알림 |
| 표시 | 표시 시간 동안 자리를 지킴 |
| 사라짐 | 표시 시간이 지났거나 닫혔을 때 퇴장 |

Action이 None인 Toast는 누를 수 없으므로 Pressed·Focused를 정의하지 않습니다. Action이 Open인 Toast는 여는 영역과 Close에 각각 공통 focus ring을 표시합니다 — [Accessibility의 Focus indicator](../foundations/accessibility.md#focus-indicator)를 따릅니다.

### 표시 시간

| 구성 | 표시 시간 | 토큰 |
|---|---:|---|
| Title만 | 3초 | 현재 대응 토큰 없음 |
| Title과 Description | 4초 | 현재 대응 토큰 없음 |

- 표시 시간은 motion 토큰이 아니라 읽는 데 필요한 시간입니다. 퇴장 motion의 시간을 포함합니다.
- 떠 있는 Toast의 내용을 새 소식으로 바꾸면 표시 시간을 처음부터 다시 셉니다.

### 등장·퇴장

| Position | 변화 | 등장 | 퇴장 |
|---|---|---|---|
| Top | 위치: 화면 위쪽 밖 → 제자리, 불투명도 0 → 1 | `motion.duration.d6` 300ms · `motion.easing.enter` | `motion.duration.d4` 200ms · `motion.easing.exit` |
| Bottom | 없음. 즉시 나타나고 사라짐 | — | — |

- **동작 줄이기에서는 위치를 옮기지 않습니다.** Top은 불투명도만 `motion.duration.d4` 200ms · `motion.easing.linear`로 바꿉니다.
- Toast는 Scrim을 쓰지 않습니다. 뒤 화면을 가리거나 입력을 막지 않습니다.

### 대비

| 조합 | 대비 | 기준 |
|---|---:|---:|
| Title `white` ↔ `gray.900` | 13.305:1 | 4.5:1 |
| Description `gray.400` ↔ `gray.900` | 9.884:1 | 4.5:1 |
| Close Icon `gray.400` ↔ `gray.900` | 9.884:1 | 3:1 |
| Icon Badge `brand.primary` ↔ `gray.900` | 4.412:1 | 3:1 |
| Icon `white` ↔ `brand.primary` | 3.016:1 | 3:1 |
| Count Label `white` ↔ `brand.strong` | 5.461:1 | 4.5:1 |
| Count 배경 `brand.strong` ↔ `gray.900` | 2.437:1 (임시 예외) | 3:1 |

임시 예외로 적은 조합의 적용 범위와 기록 방식은 [Accessibility의 임시 시각 예외](../foundations/accessibility.md#임시-시각-예외)를 따릅니다.

Count의 배경은 Toast 면과 3:1에 미달합니다. Count는 5.461:1의 Label로 읽히고, 세우지 못한 소식의 수는 접근성 이름이 함께 전달합니다.

## 동작

| 입력·조건 | 결과 |
|---|---|
| 표시 시간이 지남 | 그 Toast만 사라짐 |
| Toast를 탭 (Action: Open) | 관련 화면으로 이동하고 떠 있는 Toast를 모두 닫음 |
| Close를 탭 | 그 Toast만 닫음 |
| Toast를 위로 24px 이상 밀기 (Action: Open) | 그 Toast만 닫음 |
| 아래 화면을 탭 | Toast와 관계없이 아래 화면이 입력을 받음 |

밀어서 닫는 거리는 `spacing.24`입니다. 밀기는 Close와 같은 결과를 내는 보조 수단이며, 밀기만으로 닫게 만들지 않습니다.

### Stack

| 항목 | 값 | 토큰 |
|---|---|---|
| 방향 | 위에서 아래로. 가장 새 Toast가 맨 위 | — |
| Toast 사이 간격 | 8px | `spacing.8` |
| 최대 개수 | 3개 | 현재 대응 토큰 없음 |

- Toast마다 표시 시간을 따로 셉니다. 하나가 사라져도 나머지는 자기 시간을 채웁니다.
- 3개를 넘는 소식은 새 Toast를 세우지 않고 맨 아래 Toast의 Count에 더합니다.
- 같은 대상의 소식이 다시 오면 Toast를 하나 더 세우지 않고 그 Toast의 내용을 바꿉니다.

## 접근성

- **나타날 때 내용을 한 번 알립니다.** focus를 Toast로 옮기지 않고 플랫폼의 announcement 기능으로 Title과 Description을 이어서 알립니다. 떠 있는 동안 반복해 알리지 않습니다.
- **Toast 하나를 접근성 요소 하나로 묶습니다.** 접근성 이름은 Title과 Description을 합친 문장이고, Count가 있으면 `외 2명`처럼 풀어서 넣습니다. 안쪽 텍스트는 개별 node로 노출하지 않습니다.
- **Leading은 접근성 트리에서 숨깁니다.** Avatar와 Icon Badge는 Title이 이미 말한 내용을 반복하는 장식입니다.
- **Action이 Open이면 여는 영역의 role은 button입니다.** Action이 None인 Toast에는 button role을 주지 않습니다.
- **Close에는 접근성 이름을 붙입니다.** `알림 닫기`처럼 무엇을 닫는지 말합니다.
- **Close와 여는 영역의 hit area는 각각 48 × 48 이상입니다.** [Accessibility](../foundations/accessibility.md)의 Pointer target 기준을 따릅니다.
- **Toast로만 전하지 않습니다.** 스스로 사라지므로 놓쳐도 되는 내용만 담고, 같은 정보는 화면 안에 남깁니다 — 새 메시지는 목록의 안 읽은 수로, 결제 결과는 요금제 표시로 다시 확인할 수 있어야 합니다.

## 사용 가이드

- **방금 일어난 일 하나만 알립니다.** Title 하나에 내용 하나를 담고, 여러 결과를 한 Toast에 묶지 않습니다.
- **문구는 [Writing Tone](../foundations/writing-tone.md)을 따릅니다.** 사용자의 행위로 말하고 Title에 마침표를 붙이지 않습니다 — `대화 목록에 추가했어요` (○) / `추가가 완료되었습니다.` (×)
- **오류와 되돌릴 수 없는 결과에는 쓰지 않습니다.** 해결 방법을 읽고 판단해야 하는 내용은 사라지지 않는 문구나 [Dialog](./dialog.md)로 알립니다.
- **학습 중에는 띄우지 않습니다.** 문제를 푸는 동안 온 소식은 모아 두었다가 학습 화면을 벗어난 뒤에 알립니다.
- **이미 그 내용을 보고 있는 화면에서는 띄우지 않습니다.** 대화 목록이나 그 대화방 안에서는 새 메시지 Toast를 세우지 않습니다.
- **Position은 화면의 고정 요소를 가리지 않는 쪽을 고릅니다.** Top은 상단 헤더 아래 콘텐츠 위에, Bottom은 하단 고정 바 위에 둡니다.
- **Toast 안에 Button을 넣지 않습니다.** 실행할 것이 하나면 Toast 전체를 Open으로 만들고, 둘 이상이면 Toast가 아닙니다.
- **배경색과 Tone을 바꾸지 않습니다.** 성공·경고를 색으로 나누지 않고 Title 문구와 Leading으로 구분합니다.

관련 값은 [Color](../foundations/color.json), [Typography](../foundations/typography.json), [Spacing](../foundations/spacing.json), [Elevation](../foundations/elevation.json), [Motion](../foundations/motion.md), 접근성 기준은 [Accessibility](../foundations/accessibility.md)를 참고합니다.
