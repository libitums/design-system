# Answer Feedback

답을 확정한 뒤 판정과 정답을 알리는 표시 묶음입니다. 화면 아래에서 판정·해설·다음 행동을 한자리에 모으는 Panel을 중심으로, 문제 영역 안에서 판정을 알리는 Verdict와 정답을 보여주는 Reveal을 함께 정의합니다. 문제 옆에 답을 기다리는 단계부터 두는 작은 라벨은 [Answer Label](./indicator/answer-label.md)을 씁니다.

## 구조

```text
Answer Feedback
├── Panel (화면 아래 가장자리)
│   ├── Body
│   │   ├── Head
│   │   │   ├── Badge
│   │   │   │   └── Icon
│   │   │   └── Title
│   │   └── Line × 0개 이상
│   ├── Actions
│   │   └── Button × 1~2개
│   └── Safe area fill
├── Verdict (문제 영역 안)
│   ├── Icon
│   └── Label
└── Reveal (문제 영역 안)
    ├── Heading (선택)
    └── Answer
```

세 요소는 서로를 포함하지 않습니다. 화면이 과제에 맞게 골라 배치하며, 한 문제의 판정이 끝난 뒤에만 표시합니다.

| 요소 | 역할 | 자리 |
|---|---|---|
| Panel | 판정과 해설을 알리고 다음으로 가는 Button을 담음 | 화면 아래 가장자리 |
| Verdict | 문제를 푼 자리에서 판정을 한 낱말로 알림 | 문제 영역 안, 가로 중앙 |
| Reveal | 정답을 내용으로 보여줌 | 문제 영역 안, 답을 입력한 자리 가까이 |

## 옵션

| 옵션 | 값 | 대상 | 용도 |
|---|---|---|---|
| Result | Correct / Incorrect | Panel·Verdict | 판정 결과 |
| Entrance | Slide / Steady | Panel | Panel이 나타나는 방식 |
| Line | 없음 / 1줄 이상 | Panel | 정답·해설처럼 판정에 덧붙이는 내용 |
| Heading | Off / On | Reveal | Answer 위에 두는 머리 줄 |

색과 Icon은 옵션이 아니라 Result가 결정합니다. 사용처에서 Result와 다른 색이나 Icon을 직접 지정하지 않습니다.

### 조합 규칙

- Result는 한 번에 하나만 가집니다. 한 화면의 Panel과 Verdict는 같은 Result를 씁니다.
- Panel의 Head와 Verdict는 Icon과 문구를 항상 함께 표시합니다. 한쪽만 남기지 않습니다.
- Reveal에는 Result가 없습니다. 판정과 관계없이 정답 자체를 보여주므로 항상 Correct의 색을 씁니다.
- Steady는 판정 전후로 화면 배치와 Button 자리가 바뀌면 안 되는 흐름에만 씁니다. 그 밖에는 Slide를 씁니다.
- 한 문제에는 Panel을 하나만 둡니다.

## Panel

### 스펙

| 항목 | 값 | 토큰 |
|---|---|---|
| 너비 | 화면 가로 전체. 화면 좌우 여백 바깥까지 닿음 | — |
| 아래 가장자리 | 화면 아래 끝까지 Result 표면 색으로 채움 | `layout.safe-area.bottom` |
| 위 모서리 | 24px | `radius.xl` |
| 아래 모서리 | 0px | — |
| 위 padding | 16px | `spacing.16` |
| 좌우 padding | 16px | `layout.screen.padding-x` |
| 아래 padding | 24px + 하단 safe area | `layout.screen.padding-bottom`, `layout.safe-area.bottom` |
| Head ↔ Line, Line ↔ Line 간격 | 4px | `spacing.4` |
| Body ↔ Actions 간격 | 12px | `spacing.12` |
| Body 최대 높이 | 화면 높이의 절반. 넘으면 Body만 세로 스크롤 | — |
| 테두리·그림자 | 없음 | — |

Safe area fill은 하단 safe area 높이만큼 Result 표면 색을 이어 칠하는 영역입니다. Body와 Actions는 safe area 위에 둡니다.

### Head

| 항목 | 값 | 토큰 |
|---|---|---|
| Badge ↔ Title 간격 | 8px | `spacing.8` |
| 정렬 | Badge와 Title을 세로 중앙 정렬 | — |
| Badge 크기 | 28 × 28px | `spacing.24` + `spacing.4` |
| Badge 모서리 | 원형 | `radius.full` |
| Icon 크기 | 16 × 16px | `icon.size.xs` |
| Icon 에셋 | `padding` 변형 | `icon.$extensions.com.libitum.iconography.variants.padding` |
| Icon 색 | `white` #FFFFFF | `color.white` |
| Title 폰트 | 22px / 28px / -0.4px, Bold 700 | `typography.heading.m` |

### Line

| 항목 | 값 | 토큰 |
|---|---|---|
| 폰트 | 14px / 20px / 0px, Medium 500 | `typography.body.m` |
| 학습 대상 언어 줄의 굵기 | SemiBold 600 | `font.weight.semiBold` |
| 줄 수 | 제한 없음. 가용 너비를 넘으면 줄바꿈 | — |

Line은 한 줄이 한 언어입니다. 학습 대상 언어의 정답·예문과 UI 언어의 해설을 한 Line에 섞지 않습니다.

### Actions

다음 문제로 가는 [Button](./button.md)을 둡니다. Button의 변형·사이즈·상태는 Button 문서를 따르고, 이 문서는 자리만 정합니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| 배치 | 가로 한 줄, Panel 안쪽 너비를 채움 | — |
| Button 사이 간격 | 16px | `spacing.16` |

### Result별 색

| Result | Panel 표면 | Badge | Icon | Title·Line |
|---|---|---|---|---|
| Correct | `feedback.correct-surface` #EDFFF3 | `feedback.correct` #35A66F | `8-ui/tick`, `white` #FFFFFF | `feedback.correct-text` #206541 |
| Incorrect | `feedback.incorrect-surface` #FFF0F1 | `feedback.incorrect` #DF4D54 | `8-ui/cross`, `white` #FFFFFF | `feedback.incorrect-text` #A62E34 |

### Entrance

| Entrance | 배치 | 나타남 |
|---|---|---|
| Slide | 화면 흐름의 맨 아래에 놓여 위 콘텐츠의 영역을 줄임 | Panel 전체가 아래에서 올라옴 |
| Steady | 화면 아래에 고정된 Actions 자리에 겹쳐 놓임. 화면 배치와 Button 자리가 바뀌지 않음 | 표면과 Actions는 바로 서고 Body만 나타남 |

Steady는 고정 바와 같은 층이므로 `elevation.z.sticky`를 씁니다. Panel에 가린 콘텐츠를 볼 수 있도록 스크롤 영역 끝에 96px(`spacing.96`)의 여유를 더합니다.

## Verdict

| 항목 | 값 | 토큰 |
|---|---|---|
| 너비 | 콘텐츠에 맞게 줄어듦. 줄을 채우지 않음 | — |
| 정렬 | 문제 영역 안 가로 중앙, Icon과 Label 세로 중앙 | — |
| 모서리 | 12px | `radius.md` |
| padding | 사방 8px, 끝 가장자리만 12px | `spacing.8`, `spacing.12` |
| Icon ↔ Label 간격 | 8px | `spacing.8` |
| Icon 크기 | 20 × 20px | `icon.size.sm` |
| Icon 에셋 | `padding` 변형 | `icon.$extensions.com.libitum.iconography.variants.padding` |
| Label 폰트 | 14px / 20px / 0px, Bold 700 | `typography.label.l` |
| Label 줄 수 | 한 줄, 가용 너비를 넘으면 줄바꿈 | — |
| 테두리·그림자 | 없음 | — |

Icon 에셋이 제 여백을 가지고 있어 사방이 같으면 시작 쪽이 넓어 보입니다. 끝 가장자리 padding을 4px 더 두어 양쪽 여백을 눈으로 맞춥니다.

| Result | 배경 | Icon | Icon·Label 색 | 기본 Label |
|---|---|---|---|---|
| Correct | `feedback.correct-text` #206541 | `8-ui/tick` | `fg.neutral-inverted` #FFFFFF | `정답이에요` |
| Incorrect | `feedback.incorrect-strong-surface` #A62E34 | `8-ui/cross` | `fg.neutral-inverted` #FFFFFF | `오답이에요` |

배경은 Answer Label의 Solid와 같은 색입니다. `feedback.correct` #35A66F, `feedback.incorrect` #DF4D54는 흰 Label과 4.5:1 미만이므로 Verdict의 배경으로 쓰지 않습니다.

## Reveal

| 항목 | 값 | 토큰 |
|---|---|---|
| 너비 | 놓인 영역의 가로를 채움 | — |
| 배경 | `feedback.correct-surface` #EDFFF3 | `color.feedback.correct-surface` |
| 모서리 | 12px | `radius.md` |
| 세로 / 가로 padding | 12px / 16px | `spacing.12` / `spacing.16` |
| Heading ↔ Answer 간격 | 2px | `spacing.2` |
| Heading 폰트 | 12px / 16px / 0.12px, Bold 700 | `typography.label.m` |
| Answer 폰트 | 18px / 24px / 0px, Bold 700 | `typography.heading.s` |
| Heading·Answer 색 | `feedback.correct-text` #206541 | `color.feedback.correct-text` |
| 글 정렬 | 가운데 | — |
| 줄 수 | 제한 없음. 가용 너비를 넘으면 줄바꿈 | — |
| 테두리·그림자 | 없음 | — |

Heading은 `정답`처럼 Answer가 무엇인지 알리는 UI 문구이고, Answer는 학습 콘텐츠입니다. Heading이 Off이면 Answer만 표시하고 간격도 함께 제거합니다.

## 상태

Answer Feedback은 누를 수 없는 표시 요소이므로 Pressed·Focused·Disabled 상태가 없습니다. Actions의 Button만 [Button](./button.md)의 상태를 가집니다.

| 조건 | Panel | Verdict | Reveal |
|---|---|---|---|
| 답을 기다림 | 표시하지 않음 | 표시하지 않음 | 표시하지 않음 |
| 정답으로 판정됨 | Correct | Correct | 과제에 따라 표시 |
| 오답으로 판정됨 | Incorrect | Incorrect | 과제에 따라 표시 |
| 다음 문제로 이동 | 사라짐 | 사라짐 | 사라짐 |

### 대비

| 조합 | 대비 |
|---|---:|
| Panel Correct Title·Line ↔ 표면 | 6.735:1 |
| Panel Incorrect Title·Line ↔ 표면 | 6.201:1 |
| Panel Correct Icon ↔ Badge | 3.072:1 |
| Panel Incorrect Icon ↔ Badge | 3.942:1 |
| Panel Correct Badge ↔ 표면 | 2.955:1 (임시 예외) |
| Panel Incorrect Badge ↔ 표면 | 3.564:1 |
| Verdict Correct Icon·Label ↔ 배경 | 7.002:1 |
| Verdict Incorrect Icon·Label ↔ 배경 | 6.859:1 |
| Reveal Heading·Answer ↔ 배경 | 6.735:1 |

임시 예외로 적은 조합의 적용 범위와 기록 방식은 [Accessibility의 임시 시각 예외](../foundations/accessibility.md#임시-시각-예외)를 따릅니다.

Line·Verdict Label·Reveal Heading은 18.67px 미만이므로 일반 텍스트 기준 4.5:1을 적용합니다. Panel의 Title은 22px Bold라 큰 텍스트 기준 3:1을, Icon과 Badge는 그래픽 기준 3:1을 적용합니다. Correct의 Badge는 Panel 표면과 2.955:1이므로 판정은 Badge 색이 아니라 Title 문구와 Icon 모양으로 알립니다.

Panel과 Reveal의 표면은 `white` #FFFFFF와 1.040:1, 1.106:1(Incorrect Panel)이라 표면의 경계만으로 영역을 알릴 수 없습니다. 영역은 위 모서리의 형태와 4.5:1 이상의 글로 식별합니다.

## 동작

| 입력·조건 | 결과 |
|---|---|
| 판정이 끝남 | Verdict와 Reveal은 즉시 표시되고 Panel이 Entrance에 따라 나타남. 판정을 한 번 알림 |
| Panel이 나타나는 중 | Actions의 Button이 바로 입력을 받음 |
| Actions의 Button을 누름 | 다음 문제로 이동하고 Answer Feedback이 화면 전환과 함께 사라짐 |
| Body가 최대 높이를 넘음 | Body만 스크롤하고 Actions는 자리를 지킴 |
| 긴 문구·큰 글자 | Verdict와 Reveal은 높이가 늘어나며 내용 전체 표시 |

| 대상 | motion | duration | easing |
|---|---|---|---|
| Panel Slide | 불투명도 0 → 1, 아래 16px(`spacing.16`)에서 제자리로 이동 | `motion.duration.sheet` 300ms | `motion.easing.enter` |
| Panel Steady의 Body | 불투명도 0 → 1 | `motion.duration.d4` 200ms | `motion.easing.enter` |
| Verdict·Reveal | 없음. 즉시 표시 | — | — |

- 판정에는 expressive motion을 쓰지 않습니다. 매 문제의 정답마다 강조하면 학습 단위 완료의 의미가 사라집니다.
- Panel은 따로 퇴장하지 않고 다음 문제로 넘어가는 화면 전환(`motion.duration.page`)에 포함되어 사라집니다.
- 동작 줄이기가 켜져 있으면 Slide의 이동을 없애고 불투명도만 `motion.duration.d2` 100ms · `motion.easing.linear`로 바꿉니다. Steady의 불투명도 전환은 유지합니다 — [Motion](../foundations/motion.md) 참고.
- 효과음을 함께 내더라도 소리만으로 판정을 알리지 않습니다. 소리를 끈 상태에서도 Icon과 문구로 같은 판정이 전달되어야 합니다.

## 접근성

- **판정을 색만으로 알리지 않습니다.** Panel은 Badge의 Icon과 Title 문구, Verdict는 Icon과 Label을 함께 표시하고, 판정은 문구로 전달합니다.
- **판정이 끝나면 결과를 한 번 알립니다.** focus를 옮기지 않고 플랫폼 announcement나 정중한 live region으로 판정 문구를 알립니다. Panel과 Verdict가 함께 있어도 같은 판정을 두 번 알리지 않습니다.
- **Icon은 장식으로 처리합니다.** 문구와 같은 의미를 반복하므로 접근성 트리에서 숨깁니다.
- **Panel의 Body는 하나의 요소로 읽습니다.** Title과 Line을 순서대로 묶어 `정답이에요, …`처럼 읽히게 하고, Actions의 Button은 Body 밖에서 따로 focus를 받습니다.
- **Panel은 modal이 아닙니다.** Scrim을 두지 않고 focus를 가두지 않으며, 뒤 콘텐츠도 읽을 수 있습니다.
- **정적인 요소로 노출합니다.** Panel·Verdict·Reveal에 button role이나 keyboard focus를 주지 않습니다.
- **학습 콘텐츠에는 대상 언어의 `lang`을 지정합니다.** Reveal의 Answer와 학습 대상 언어의 Line은 번역하지 않고, UI 언어인 Title·Heading·해설 Line과 언어 범위를 나눕니다. 한 접근성 이름 안에서 언어를 나눌 수 없는 플랫폼에서는 Heading과 Answer를 이웃한 두 요소로 나눠 순서대로 읽게 합니다 — [International Design](../foundations/international-design.md) 참고.
- **확대와 번역 길이를 허용합니다.** 글자 크기를 키워도 Title·Line·Label·Answer를 말줄임하지 않습니다. Panel은 Body만 스크롤해 Button이 화면 안에 남게 합니다.
- **RTL에서는 논리적 가장자리를 따릅니다.** Verdict의 Icon과 Panel의 Badge는 시작 가장자리에, Verdict의 넓은 padding은 끝 가장자리에 옵니다.

## 사용 가이드

- **답을 확정한 뒤에만 표시합니다.** 답을 기다리는 단계의 안내는 [Answer Label](./indicator/answer-label.md)의 Pending을 사용합니다.
- **역할이 다른 판정 표시와 나눠 씁니다.** 문제 옆에서 Pending부터 판정까지 이어지는 작은 라벨은 Answer Label, 어느 선택지가 맞고 틀렸는지는 [Option Selector](./option-selector.md)의 Feedback이 알립니다. Answer Feedback은 판정 뒤의 해설·정답·다음 행동을 맡습니다.
- **문제 하나에 같은 모양의 판정 띠를 겹치지 않습니다.** Verdict를 둔 문제 영역에는 Answer Label의 Solid를 함께 두지 않습니다.
- **Title은 판정이 드러나는 문구로 씁니다.** `정답이에요`, `오답이에요`처럼 쓰고 `아쉬워요`처럼 판정이 드러나지 않는 문구는 쓰지 않습니다. 느낌표와 마침표를 붙이지 않습니다 — [Writing Tone](../foundations/writing-tone.md) 참고.
- **Line에는 다음 문제로 가기 전에 알아야 할 내용만 둡니다.** 정답과 짧은 해설까지 두고, 긴 설명은 별도 화면으로 보냅니다.
- **Reveal에는 정답만 둡니다.** Answer는 학습 콘텐츠이므로 대상 언어 그대로 두고 UI 문구처럼 고치지 않습니다. `정답`처럼 설명하는 말은 Heading에 둡니다.
- **Verdict와 Reveal을 섞지 않습니다.** Verdict는 판정을 알리는 표식이고 Reveal은 내용입니다. Verdict에 정답을 넣거나 Reveal에 판정 문구를 넣지 않습니다.
- **Panel 안에 다음으로 가는 Button을 둡니다.** 판정을 읽은 자리에서 바로 다음 행동을 할 수 있어야 합니다. Panel 밖에 같은 Button을 반복하지 않습니다.

색·폰트·간격·모서리·아이콘·동작은 [Color](../foundations/color.json), [Typography](../foundations/typography.json), [Spacing](../foundations/spacing.json), [Layout](../foundations/layout.json), [Radius](../foundations/radius.json), [Iconography](../foundations/iconography.json), [Elevation](../foundations/elevation.json), [Motion](../foundations/motion.md)을, 접근성과 언어 처리는 [Accessibility](../foundations/accessibility.md), [International Design](../foundations/international-design.md)을 참고합니다.
