# Speech Mic

말하기 답을 녹음하는 큰 마이크 control입니다. 단어·문장을 소리 내어 말하는 과제와 롤플레이처럼 학습자의 목소리를 받아 판정하는 자리에 씁니다. 누르면 듣기 시작하고, 듣는 동안 음량과 남은 시간을 보여주며, 다시 누르거나 시간이 다 되면 멈추고 판정을 기다립니다.

## 구조

```text
Speech Mic
├── Level bars (Listening에서만)
│   └── Bar × 7
├── Dial
│   ├── Ring (Listening에서만)
│   └── Button
│       └── Icon
├── Status (선택)
└── Hint (선택)
```

Level bars와 Ring은 Listening에서만 자리를 차지합니다. 그 밖의 Phase에서는 Button만 서서 작은 화면에서도 아래 콘텐츠와 겹치지 않습니다.

## 옵션

| 옵션 | 값 | 용도 |
|---|---|---|
| Phase | Idle / Listening / Checking / Disabled | 녹음의 진행 단계 |
| Status | 없음 / 한 줄 | Button 아래에 지금 단계를 알리는 문구 |
| Hint | 없음 / 한 줄 | Status 아래에 다음 행동을 알리는 문구 |

색과 Icon은 옵션이 아니라 Phase가 결정합니다. 크기는 하나이며 Size 옵션이 없습니다.

### 조합 규칙

- Phase는 한 번에 하나만 가집니다.
- 한 화면에는 Speech Mic을 하나만 둡니다.
- Listening과 Checking에는 Status를 항상 둡니다. 색과 Icon만으로 단계를 알리지 않습니다.
- Hint는 Status 없이 단독으로 두지 않습니다.

## 공통 스펙

| 항목 | 값 | 토큰 |
|---|---|---|
| 정렬 | 모든 요소를 세로로 쌓고 가로 중앙 정렬 | — |
| Button 크기 | 88 × 88px | `spacing.80` + `spacing.8` |
| Button 모서리 | 원형 | `radius.full` |
| Icon 크기 | 32 × 32px | `icon.size.lg` |
| Icon 에셋 | `padding` 변형 | `icon.$extensions.com.libitum.iconography.variants.padding` |
| Dial 크기 | Listening 112 × 112px, 그 밖은 Button과 같음 | `spacing.96` + `spacing.16` |
| Level bars ↔ Dial 간격 | 12px | `spacing.12` |
| Dial ↔ Status 간격 | 12px | `spacing.12` |
| Status ↔ Hint 간격 | 2px | `spacing.2` |
| Status 폰트 | 14px / 20px / 0px, Bold 700 | `typography.label.l` |
| Status 색 | `fg.neutral` #1A1C20 | `color.fg.neutral` |
| Hint 폰트 | 12px / 18px / 0px, Medium 500 | `typography.body.s` |
| Hint 색 | `fg.neutral-muted` #555D6D | `color.fg.neutral-muted` |
| Status·Hint 정렬 | 가운데, 가용 너비를 넘으면 줄바꿈 | — |
| 테두리·그림자 | 없음 | — |
| hit area | Button 전체 88 × 88px. 최소 48 × 48px 충족 | `spacing.48` |

Speech Mic은 `white` #FFFFFF 표면 위에 둡니다. Button과 Ring·Level bars의 `brand.primary`는 흰 표면에서만 그래픽 기준 3:1을 충족합니다.

### Ring

남은 듣기 시간을 Button 둘레의 호로 보여줍니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| 크기 | 112 × 112px. Button과 중심을 맞춤 | `spacing.96` + `spacing.16` |
| 선 두께 | 5px | 현재 대응 토큰 없음 |
| 선 끝 | 둥글게 | `radius.full` |
| Track | 원 전체, `background.elevated` #FFF3EA | `color.background.elevated` |
| Arc | 남은 시간만큼, `brand.primary` #F46B18 | `color.brand.primary` |
| 시작점·방향 | 12시에서 시작해 시계 방향으로 그림 | — |
| 최대 듣기 시간 | 8초 | — |

Arc는 가득 찬 원에서 시작해 남은 시간의 비율만큼 남습니다. 시간이 흐르면 Arc의 끝이 12시를 향해 줄어들고, 다 줄어들면 듣기를 스스로 멈춥니다. 시간은 실제로 듣기 시작한 순간부터 흐르며, 마이크 권한을 묻는 동안에는 줄지 않습니다.

### Level bars

듣는 동안 학습자의 음량을 막대 7개로 보여줍니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| 영역 높이 | 40px | `spacing.40` |
| Bar 수 | 7개, 가로 한 줄 | — |
| Bar 너비 | 4px | `spacing.4` |
| Bar 사이 간격 | 4px | `spacing.4` |
| Bar 모서리 | 알약 | `radius.full` |
| Bar 색 | `brand.primary` #F46B18 | `color.brand.primary` |
| Bar 최소 / 최대 높이 | 6px / 40px | `spacing.6` / `spacing.40` |
| 정렬 | 영역 안 가로·세로 중앙 | — |

Bar의 높이는 음량과 자리별 비율로 계산합니다. 가운데가 가장 높고 양 끝으로 갈수록 낮습니다.

```text
Bar 높이 = spacing.6 + (spacing.40 − spacing.6) × 자리 비율 × 음량(0~1)
자리 비율 = 35% · 60% · 80% · 100% · 80% · 60% · 35%
```

## 상태

### Phase

| Phase | 의미 | Button 배경 | Icon | Ring·Level bars | 누름 |
|---|---|---|---|---|---|
| Idle | 말하기를 기다림 | `brand.primary` #F46B18 | `9-media/mic`, `white` #FFFFFF | 없음 | 듣기 시작 |
| Listening | 학습자의 말을 듣는 중 | `brand.primary` #F46B18 | `9-media/stop`, `white` #FFFFFF | 표시 | 듣기를 멈춤 |
| Checking | 다 듣고 판정을 기다림 | `brand.secondary` #FF8D28 | `9-media/stop`, `white` #FFFFFF | 없음 | 받지 않음 |
| Disabled | 지금 말할 수 없음 | `gray.300` #EEEFF1 | `9-media/mic`, `fg.neutral-subtle` #868B94 | 없음 | 받지 않음 |

### 전환

| 전환 | 조건 |
|---|---|
| Idle → Listening | Button을 누르고 마이크를 쓸 수 있음 |
| Listening → Checking | Button을 다시 누르거나 최대 듣기 시간 8초가 지남 |
| Checking → Idle | 판정이 끝나 다시 말할 수 있음 |
| Idle → Idle | 마이크 권한을 받지 못해 듣기를 시작하지 못함 |
| Disabled ↔ Idle | 말할 수 없는 이유가 생기거나 사라짐 |

### Pressed

Idle과 Listening의 Button은 누르는 동안 중심점을 고정한 채 95%(`motion.scale.pressed`)로 줄어듭니다. Icon은 Button과 함께 줄어들 뿐 따로 축소하지 않고, Ring·Level bars·Status·Hint와 주변 레이아웃은 움직이지 않습니다. Checking과 Disabled는 축소하지 않습니다.

### 대비

| 조합 | 대비 |
|---|---:|
| Idle·Listening Icon ↔ Button | 3.016:1 |
| Idle·Listening Button ↔ `white` 표면 | 3.016:1 |
| Checking Icon ↔ Button | 2.310:1 (임시 예외) |
| Checking Button ↔ `white` 표면 | 2.310:1 (임시 예외) |
| Disabled Icon ↔ Button | 2.975:1 |
| Disabled Button ↔ `white` 표면 | 1.151:1 |
| Ring Arc ↔ `white` 표면 | 3.016:1 |
| Ring Arc ↔ Track | 2.766:1 (임시 예외) |
| Level bars ↔ `white` 표면 | 3.016:1 |
| Status ↔ `white` 표면 | 17.061:1 |
| Hint ↔ `white` 표면 | 6.619:1 |

임시 예외로 적은 조합의 적용 범위와 기록 방식은 [Accessibility의 임시 시각 예외](../foundations/accessibility.md#임시-시각-예외)를 따릅니다.

Icon·Button·Ring·Level bars는 그래픽 기준 3:1을, Status와 Hint는 일반 텍스트 기준 4.5:1을 적용합니다. Checking은 Icon과 Button 모두 3:1에 미달하므로 단계는 색이 아니라 Status 문구와 busy state로 알립니다. Ring의 Arc는 Track과 2.766:1이므로 남은 시간은 Arc의 길이와 `white` 표면 사이의 대비로 읽히며, Track은 전체 길이를 보여주는 장식입니다. Disabled는 수치 대비의 예외입니다.

### Focus indicator

Focused는 Idle·Listening의 색과 크기를 유지한 채 Button 바깥에 공통 focus ring을 더합니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| Inner ring | 2px solid, `white` #FFFFFF | `stroke.width.strong`, `color.white` |
| Outer ring | 2px solid, `border.strong` #141115 | `stroke.width.strong`, `color.border.strong` |
| Ring 사이 간격 | 0px | `spacing.0` |
| 전체 외곽 범위 | 4px | `spacing.4` |
| 형태 | 원형 Button의 바깥 윤곽을 따름 | `radius.full` |

- focus ring은 Button 바깥 4px까지이고 남은 시간 Ring의 안쪽 가장자리는 그보다 바깥에 있으므로 Listening에서도 서로 겹치지 않습니다.
- ring은 keyboard focus에만 표시합니다. 플랫폼별 적용은 [Accessibility의 Focus indicator](../foundations/accessibility.md#focus-indicator)를 따릅니다.
- Checking과 Disabled는 누름을 받지 않으므로 ring을 표시하지 않습니다.

## 동작

| 입력·조건 | 결과 |
|---|---|
| Idle에서 탭·클릭, Space·Enter | 마이크 권한을 확인하고 듣기 시작 |
| Listening에서 탭·클릭, Space·Enter | 듣기를 멈추고 Checking으로 바뀜 |
| 최대 듣기 시간 8초가 지남 | 스스로 멈추고 Checking으로 바뀜 |
| 화면을 떠남 | 듣기를 멈춤. 마이크를 켠 채로 두지 않음 |
| 마이크 권한을 아직 묻지 않음 | 시스템 권한 창을 띄움. 묻는 동안 남은 시간은 줄지 않음 |
| 마이크 권한을 받지 못함 | Idle로 남고, 설정에서 허용하는 방법을 [Bottom Sheet](./bottom-sheet.md)로 안내 |
| 기기가 음성 인식을 지원하지 않음 | Disabled로 두고 이유를 가까운 문구로 알림 |
| Checking·Disabled | 입력을 받지 않음 |

| 대상 | motion | duration | easing |
|---|---|---|---|
| Button 배경 색 | Phase가 바뀔 때 색 전환 | `motion.duration.color` 150ms | `motion.easing.easing` |
| Button Pressed | `motion.scale.pressed`로 축소하고 같은 시간으로 돌아옴 | `motion.duration.pressed` 150ms | `motion.easing.easing` |
| Icon | 없음. Phase가 바뀌는 순간 바로 교체 | — | — |
| Level bars 높이 | 음량을 읽을 때마다 바로 반영 | — | — |
| Ring Arc | 남은 시간을 읽을 때마다 바로 반영 | — | — |

- Level bars와 Ring은 음량과 시간에 동기화되는 Content motion입니다. 토큰이 길이를 정하지 않으며 값 사이를 따로 보간하지 않습니다.
- Level bars와 Ring이 나타나고 사라질 때 Dial의 자리는 즉시 바뀝니다. 크기 animation을 쓰지 않습니다.
- 동작 줄이기가 켜져 있으면 Level bars는 음량을 따르지 않고 음량 50%에 해당하는 높이로 멈춰 섭니다. 듣는 중이라는 사실은 멈춘 막대와 Status가 알립니다.
- 동작 줄이기에서도 Ring은 남은 시간을 계속 반영합니다. 남은 시간을 눈으로 알리는 유일한 수단이므로 멈추지 않습니다.
- 동작 줄이기에서는 Pressed의 축소 대신 Button 위에 `color.black`을 `opacity.pressed-shade` 8%로 덮어 눌림을 알립니다. 합성 색 #E06216 위 흰 Icon의 대비는 3.523:1입니다 — [Motion](../foundations/motion.md) 참고.

## 접근성

- **button으로 노출하고 이름은 지금 누르면 일어나는 일로 붙입니다.** Idle은 `말하기`, Listening은 `말하기 멈추기`처럼 Phase마다 이름을 바꿉니다. 화면에 같은 조작을 하는 Button이 따로 있으면 같은 이름을 씁니다.
- **Phase를 색만으로 알리지 않습니다.** Icon이 `mic`와 `stop`으로 바뀌고 Status가 `듣고 있어요`, `확인하고 있어요`처럼 단계를 문구로 알립니다.
- **Phase가 바뀌면 Status를 한 번 알립니다.** focus를 옮기지 않고 플랫폼 announcement나 정중한 live region으로 전달합니다.
- **Checking에서는 요소를 유지하고 busy state를 알립니다.** 이름을 보존한 채 누를 수 없음을 함께 알려 focus를 잃지 않게 합니다.
- **Disabled는 disabled state로 노출하고 이유를 가까운 문구로 알립니다.** 색을 흐리게 하는 것만으로 설명하지 않습니다.
- **시간 제한을 듣기 전에 알립니다.** `8초 안에 말해주세요`처럼 Hint나 가까운 문구로 먼저 알리고, Ring만으로 알리지 않습니다. 시간이 다 되어 스스로 멈추면 그 사실을 Status로 알립니다.
- **Ring과 Level bars는 접근성 트리에서 숨깁니다.** 음량과 남은 시간을 계속 읽어 학습자의 말을 방해하지 않습니다.
- **마이크 권한이 없을 때 Button을 숨기지 않습니다.** Idle로 두어 다시 누를 수 있게 하고, 누르면 설정에서 허용하는 방법을 안내합니다. 안내를 닫으면 focus를 Button으로 되돌립니다.
- **말할 수 없는 상황을 막다른 길로 만들지 않습니다.** 건너뛰기처럼 말하지 않고 다음으로 갈 수 있는 control을 가까이 둡니다.
- **Status와 Hint는 UI 언어로 씁니다.** 학습자가 말해야 할 문장은 Speech Mic 밖 문제 영역에 대상 언어의 `lang`과 함께 둡니다 — [International Design](../foundations/international-design.md) 참고.
- **확대와 번역 길이를 허용합니다.** 글자 크기를 키우면 Status와 Hint가 줄바꿈하며 내용 전체를 표시합니다. Button과 Ring의 크기는 바꾸지 않습니다.

## 사용 가이드

- **목소리로 답하는 과제에만 사용합니다.** 일반적인 아이콘 액션은 [Round Button](./round-button.md)을 사용합니다.
- **`white` 표면 위에 둡니다.** `background.elevated`나 그림 위에서는 Button과 Ring의 대비가 3:1 아래로 떨어집니다.
- **Listening에는 멈추는 방법을 Hint로 알립니다.** `다 말했으면 눌러서 멈춰주세요`처럼 다음 행동을 말합니다 — [Writing Tone](../foundations/writing-tone.md) 참고.
- **Status는 짧게 쓰고 마침표를 붙이지 않습니다.** `듣고 있어요`, `확인하고 있어요`처럼 지금 일어나는 일을 말합니다.
- **Checking을 오래 두지 않습니다.** 판정이 늦어지거나 실패하면 Idle로 돌려 다시 말할 수 있게 하고 이유를 가까운 문구로 알립니다.
- **판정 결과는 Speech Mic 안에 넣지 않습니다.** 결과는 [Answer Feedback](./answer-feedback.md)이나 [Answer Label](./indicator/answer-label.md)이 알립니다.
- **Button에 그림자를 쓰지 않습니다.** 강조는 크기와 색으로 충분합니다.
- **Ring과 Level bars의 색·수·크기를 화면마다 바꾸지 않습니다.** 듣는 중이라는 신호가 항상 같은 모양으로 보여야 합니다.

색·폰트·간격·모서리·아이콘·동작은 [Color](../foundations/color.json), [Typography](../foundations/typography.json), [Spacing](../foundations/spacing.json), [Radius](../foundations/radius.json), [Iconography](../foundations/iconography.json), [Opacity](../foundations/opacity.json), [Motion](../foundations/motion.md)을, 접근성은 [Accessibility](../foundations/accessibility.md)를 참고합니다.
