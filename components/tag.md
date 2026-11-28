# Tag

항목 옆에 `NEW`, `이용 중`, `2개월 무료`처럼 짧은 속성 하나를 알약 모양으로 붙이는 읽기 전용 라벨입니다. 누를 수 없으며, 학습 항목의 진행 상태는 [Status Indicator](./indicator/status-indicator.md), 답안의 판정은 [Answer Label](./indicator/answer-label.md)을 씁니다.

## 구조

```text
Tag
├── Icon (선택)
└── Label
```

Tag는 Icon과 Label만 포함합니다. Tag가 붙는 항목의 제목·설명과 Tag의 위치는 상위 컴포넌트가 조합하며 Tag의 padding이나 너비에 포함하지 않습니다.

## 옵션

각 옵션은 독립적으로 조합합니다. 조합 전체를 별도 variant로 만들지 않습니다.

| 옵션 | 값 | 용도 |
|---|---|---|
| Size | S / M / L | 붙는 자리의 밀도 |
| Tone | Brand / Neutral / Positive / Warning / Coin | 라벨의 성격 |
| Emphasis | Solid / Subtle | 화면 안에서의 강조 수준 |
| Icon | 없음 / 있음 | Label의 뜻을 돕는 선행 아이콘 |

### 조합 규칙

- Label은 항상 표시합니다. Icon만 있는 Tag는 만들지 않습니다.
- Icon은 M·L에서만 씁니다. S에는 Icon을 넣지 않습니다.
- Warning과 Coin은 Subtle만 있습니다. Solid는 정의하지 않습니다.
- 한 항목에 Solid Tag는 하나만 붙입니다. 같은 줄에 여러 Tag를 나란히 둘 때는 Size와 Emphasis를 섞지 않습니다.
- 사용처에서 Tone과 다른 배경·전경 색을 직접 지정하지 않습니다.

## 공통 스펙

| 항목 | 값 | 토큰 |
|---|---|---|
| 모서리 | 알약 | `radius.full` |
| 너비 | 콘텐츠에 맞게 줄어듦 | — |
| 정렬 | Icon과 Label을 가로·세로 중앙 정렬 | — |
| Icon ↔ Label 간격 | 4px | `spacing.4` |
| Icon 크기 | 16 × 16px | `icon.size.xs` |
| Icon 에셋 | `padding` 변형 | `icon.$extensions.com.libitum.iconography.variants.padding` |
| Icon 색 | Label과 같은 전경색 | — |
| Label 폰트 | Pretendard Variable Bold 700 | `typography.label.*` |
| Label 줄 수 | 한 줄. 줄바꿈 없음 | — |
| 테두리 | 없음 | — |
| 그림자 | 없음 | — |

너비와 높이는 다음 식으로 계산합니다.

```text
너비 = Label 실측 너비 + (가로 padding × 2)
Icon 포함 = 너비 + icon.size.xs + spacing.4
높이 = Label line-height + (세로 padding × 2)
```

## Size

| Size | 높이 | 가로 / 세로 padding | Label | Icon |
|---|---:|---|---|---|
| S | 18px | 8px / 2px (`spacing.8` / `spacing.2`) | `typography.label.s` 10px / 14px / 0.8px | 없음 |
| M | 24px | 8px / 4px (`spacing.8` / `spacing.4`) | `typography.label.m` 12px / 16px / 0.12px | 선택 |
| L | 28px | 12px / 6px (`spacing.12` / `spacing.6`) | `typography.label.m` 12px / 16px / 0.12px | 선택 |

- M은 기본값입니다. 목록 행과 카드에서 항목의 분류나 혜택을 알릴 때 씁니다.
- S는 메뉴 제목 옆, 선택 버튼 안, 썸네일 모서리처럼 다른 텍스트에 바짝 붙는 자리에 씁니다.
- L은 Tag가 한 줄을 홀로 차지하거나 화면에서 한 번만 강조할 때 씁니다.
- 세로 padding 2px과 6px은 Tag처럼 컴팩트한 요소 안에서만 사용합니다.
- 글자 크기를 확대하면 높이를 고정하지 않고 Label line-height에 맞춰 늘립니다.

## Tone

Tone은 Emphasis별 배경·전경 색 묶음입니다. Icon과 Label은 같은 전경색을 사용합니다.

| Tone | Solid 배경 | Solid 전경 | Subtle 배경 | Subtle 전경 |
|---|---|---|---|---|
| Brand | `brand.strong` #B94208 | `fg.neutral-inverted` #FFFFFF | `background.elevated` #FFF3EA | `fg.brand` #B94208 |
| Neutral | `gray.900` #2A3038 | `fg.neutral-inverted` #FFFFFF | `gray.100` #F7F8F9 | `fg.neutral-muted` #555D6D |
| Positive | `feedback.correct-text` #206541 | `fg.neutral-inverted` #FFFFFF | `feedback.correct-surface` #EDFFF3 | `feedback.correct-text` #206541 |
| Warning | — | — | `feedback.warning-surface` #FFF4D6 | `feedback.warning-text` #2A3038 |
| Coin | — | — | `brand.coin-surface` #FFF4E0 | `brand.coin-text` #9A5E12 |

| Tone | 언제 |
|---|---|
| Brand | 새 소식, 추천, 혜택처럼 눈에 띄어야 하는 속성 — `NEW`, `추천`, `2개월 무료` |
| Neutral | 현재 선택, 한정, 분류처럼 강조 없이 알리는 속성 — `이용 중`, `LIMITED` |
| Positive | 이미 얻었거나 익힌 것 — `아는 단어`, `받았어요` |
| Warning | 다시 살펴볼 것 — `복습` |
| Coin | 엽전으로 받거나 쓰는 것 — `보너스 +20` |

### 대비

| Tone | Solid | Subtle |
|---|---:|---:|
| Brand | 5.461:1 | 5.008:1 |
| Neutral | 13.305:1 | 6.225:1 |
| Positive | 7.002:1 | 6.735:1 |
| Warning | — | 12.142:1 |
| Coin | — | 4.837:1 |

Label은 모든 Size에서 18.67px 미만의 Bold 텍스트이므로 일반 텍스트 기준 4.5:1을 적용하고 모든 조합이 충족합니다. `brand.primary` #F46B18과 `feedback.correct` #35A66F는 흰 전경과 4.5:1 미만이므로 Tag의 배경으로 쓰지 않습니다. [Accessibility의 Brand Button 예외](../foundations/accessibility.md#brand-button-예외)도 적용하지 않습니다.

Brand Subtle의 배경은 `elevation.surface.floating`과 같은 값입니다. 바텀 시트·다이얼로그처럼 floating 표면 위에서는 Tag의 경계가 사라지므로 Solid를 사용합니다.

## 상태

Tag는 누를 수 없으므로 Pressed·Focused·Disabled를 정의하지 않습니다. 상태는 Default 하나이며 motion을 쓰지 않습니다.

| 상황 | 처리 |
|---|---|
| 속성이 생김 | Tag를 즉시 표시 |
| 속성이 사라짐 | Tag를 즉시 없애고 자리를 비워 두지 않음 |
| 속성이 바뀜 | Label과 Tone을 함께 바꿈. 색만 바꾸지 않음 |

Tag가 붙은 항목이 Disabled여도 Tag의 색을 따로 흐리게 만들지 않습니다. 항목 전체를 감출지는 상위 컴포넌트가 정합니다.

## 접근성

- **Tag는 focus를 받지 않습니다.** button role을 주지 않고 hit area를 만들지 않습니다.
- **Tag의 뜻은 Label 텍스트가 전달합니다.** 색과 Icon은 보조이며, Icon은 접근성 트리에서 숨깁니다.
- **붙어 있는 항목과 함께 읽히게 합니다.** 항목이 접근성 요소 하나로 묶여 있으면 Tag의 Label을 그 접근성 이름에 넣습니다 — `Premium, 이용 중`.
- **약어와 대문자 Label은 풀어서 알립니다.** `NEW`가 글자 단위로 읽히는 환경에서는 접근성 이름에 `새 소식`처럼 뜻을 넣습니다.
- **Tone을 색만으로 구분하지 않습니다.** Brand와 Positive처럼 Tone이 달라도 Label이 서로 다른 뜻을 말해야 합니다.

## 사용 가이드

- **누를 수 없는 속성에만 씁니다.** 눌러서 고르거나 걸러내는 알약은 Tag가 아닙니다. 선택지는 [Option Selector](./option-selector.md), 실행은 [Button](./button.md)을 씁니다.
- **학습 항목의 진행 상태에는 [Status Indicator](./indicator/status-indicator.md)를 씁니다.** Completed·In progress·Needs retry·Locked는 점과 라벨을 함께 두는 Status Indicator의 네 상태로 알리고, Tag의 Tone으로 흉내 내지 않습니다.
- **답안의 판정에는 [Answer Label](./indicator/answer-label.md)을 씁니다.** 제출한 답의 정답·오답은 Icon과 Label을 함께 두는 Answer Label로 알립니다. Tag의 Positive는 판정이 아니라 항목이 가진 속성입니다.
- **수를 세는 알림 배지로 쓰지 않습니다.** 탭의 안 읽은 수는 [Bottom Navigator](./bottom-navigator.md)의 Badge를 씁니다.
- **Label은 한두 단어로 씁니다.** 문장이 필요하면 Tag가 아니라 본문입니다. 번역 시 짧은 문구일수록 크게 늘어나므로 너비를 고정하지 않습니다 — [International Design](../foundations/international-design.md) 참고.
- **Label 문구는 [Writing Tone](../foundations/writing-tone.md)을 따릅니다.** 수는 아라비아 숫자로 쓰고 마침표를 붙이지 않습니다 — `2개월 무료` (○) / `두 달 무료.` (×)
- **한 항목에 Tag를 쌓지 않습니다.** 알릴 속성이 여럿이면 가장 중요한 하나만 Tag로 두고 나머지는 설명 문구로 옮깁니다.
- **이미지 위에 직접 올리지 않습니다.** 사진이나 gradient 위에서는 대비를 보장할 수 없으므로 Solid를 쓰고 가능한 모든 배경에서 경계를 확인합니다.

관련 값은 [Color](../foundations/color.json), [Typography](../foundations/typography.json), [Spacing](../foundations/spacing.json), [Radius](../foundations/radius.json), 접근성 기준은 [Accessibility](../foundations/accessibility.md)를 참고합니다.
