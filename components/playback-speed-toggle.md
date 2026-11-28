# Playback Speed Toggle

듣기 속도를 보통과 천천히 사이에서 바꾸는 알약 control입니다. 예문·대사를 다시 듣는 재생 control 옆에 두고, 켜면 같은 소리를 천천히 들려줍니다. 듣기 속도 전용이며, 설정을 켜고 끄는 Track + Knob 스위치인 [Toggle](./toggle.md)과는 다른 컴포넌트입니다.

## 구조

```text
Playback Speed Toggle
├── Check icon (On에서만)
└── Label
```

Playback Speed Toggle은 Check icon과 Label만 포함합니다. 재생 Button과 재생 위치 표시는 상위 듣기 영역이 조합합니다.

## 옵션

| 옵션 | 값 | 용도 |
|---|---|---|
| Selection | Off / On | Off는 보통 속도, On은 천천히 |
| Availability | Enabled / Disabled | 지금 바꿀 수 있는지 |

크기와 변형은 하나입니다. Label은 `천천히`로 고정하며 사용처에서 다른 뜻의 문구로 바꾸지 않습니다.

### 조합 규칙

- Selection은 두 값만 가집니다. 세 가지 이상의 속도를 고르는 control로 늘리지 않습니다.
- On에서는 Check icon과 테두리를 항상 함께 표시합니다. 색만 바꾸지 않습니다.
- Off에서는 Check icon의 자리와 간격을 함께 제거합니다.
- 기기가 속도 조절을 지원하지 않으면 Disabled로 두지 않고 표시하지 않습니다.

## 공통 스펙

| 항목 | 값 | 토큰 |
|---|---|---|
| 너비 | 콘텐츠에 맞게 줄어듦 | — |
| 최소 높이 | 48px. 글자가 커지면 함께 늘어남 | `spacing.48` |
| 모서리 | 알약 | `radius.full` |
| 좌우 padding | 16px | `spacing.16` |
| 테두리 | 2px solid. Off에서도 배경과 같은 색으로 두께를 유지 | `stroke.width.strong` |
| Check icon ↔ Label 간격 | 4px | `spacing.4` |
| 정렬 | Check icon과 Label을 가로·세로 중앙 정렬 | — |
| Check icon | `8-ui/tick`, 16 × 16px | `icon.size.xs` |
| Check icon 에셋 | `padding` 변형 | `icon.$extensions.com.libitum.iconography.variants.padding` |
| Label 폰트 | 14px / 20px / 0px, Bold 700 | `typography.label.l` |
| Label 줄 수 | 한 줄. 줄바꿈하지 않고 너비가 늘어남 | — |
| 그림자 | 없음 | — |
| hit area | 최소 48 × 48px. 보이는 알약 전체 | `spacing.48` |

```text
Off 너비 = Label 실측 너비 + (spacing.16 × 2) + (stroke.width.strong × 2)
On 너비 = Off 너비 + icon.size.xs + spacing.4
```

테두리 두께를 Off에서도 유지하므로 켜고 끌 때 높이와 Label의 세로 위치가 바뀌지 않습니다. On의 너비는 Check icon만큼 늘어나며 즉시 반영합니다.

## 상태

상태는 Selection과 Availability를 조합합니다.

| 상태 | 배경 | 테두리 | Check icon | Label |
|---|---|---|---|---|
| Off | `gray.100` #F7F8F9 | `gray.100` #F7F8F9 | 없음 | `fg.neutral` #1A1C20 |
| On | `background.elevated` #FFF3EA | `brand.strong` #B94208 | `fg.brand` #B94208 | `fg.brand` #B94208 |
| Disabled + Off | `gray.50` #F9F9FA | `gray.50` #F9F9FA | 없음 | `fg.disabled` #DCDEE3 |
| Disabled + On | `gray.50` #F9F9FA | `border.disabled` #B7B4B8 | `fg.disabled` #DCDEE3 | `fg.disabled` #DCDEE3 |

### Pressed

Off와 On 모두 누르는 동안 색을 유지한 채 중심점을 고정하고 95%(`motion.scale.pressed`)로 줄어듭니다. Check icon과 Label은 알약과 함께 줄어들 뿐 따로 축소하지 않고, hit area와 주변 레이아웃은 움직이지 않습니다. Disabled는 축소하지 않습니다.

### 대비

| 조합 | 대비 |
|---|---:|
| Off Label ↔ 배경 | 16.045:1 |
| Off 배경 ↔ `white` 표면 | 1.063:1 (임시 예외) |
| On Label·Check icon ↔ 배경 | 5.008:1 |
| On 테두리 ↔ `white` 표면 | 5.461:1 |
| On 테두리 ↔ 배경 | 5.008:1 |
| 동작 줄이기 Pressed, Off Label ↔ 합성 배경 #E3E4E5 | 13.401:1 |
| 동작 줄이기 Pressed, On Label·Check icon ↔ 합성 배경 #EBE0D7 | 4.206:1 (임시 예외) |

임시 예외로 적은 조합의 적용 범위와 기록 방식은 [Accessibility의 임시 시각 예외](../foundations/accessibility.md#임시-시각-예외)를 따릅니다.

Label은 18.67px 미만이므로 일반 텍스트 기준 4.5:1을, 테두리와 Check icon은 control 경계·그래픽 기준 3:1을 적용합니다. Off의 `gray.100` 배경은 `white` 표면과 3:1에 미달하므로 Off는 4.5:1 이상의 Label과 hit area 전체로 식별합니다. 동작 줄이기의 Pressed 막 위 On Label은 `motion.duration.pressed` 150ms 동안만 4.206:1이 되며, 식별은 On(5.008:1)에서 끝납니다. Disabled는 수치 대비의 예외입니다.

On과 Off는 색만으로 구분하지 않습니다. 테두리와 Check icon을 함께 표시하고 켜짐 state를 제공합니다.

### Focus indicator

Focused는 Off·On·Pressed의 색과 크기를 유지한 채 알약 바깥에 공통 focus ring을 더합니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| Inner ring | 2px solid, `white` #FFFFFF | `stroke.width.strong`, `color.white` |
| Outer ring | 2px solid, `border.strong` #141115 | `stroke.width.strong`, `color.border.strong` |
| Ring 사이 간격 | 0px | `spacing.0` |
| 전체 외곽 범위 | 4px | `spacing.4` |
| 형태 | 알약의 바깥 윤곽을 따름 | `radius.full` |

- ring은 keyboard focus에만 표시합니다. 플랫폼별 적용은 [Accessibility의 Focus indicator](../foundations/accessibility.md#focus-indicator)를 따릅니다.
- ring이 이웃한 재생 control에 가려지지 않도록 사이 간격을 8px(`spacing.8`) 이상 둡니다.
- Disabled는 focus 순서에서 제외하고 ring을 표시하지 않습니다.

## 동작

| 입력·조건 | 결과 |
|---|---|
| 탭·클릭 | Off와 On을 전환하고 듣기 속도를 바로 적용 |
| Space·Enter | 탭·클릭과 같은 결과 |
| Disabled | 입력·focus를 허용하지 않음 |
| 긴 번역 문구·큰 글자 | 줄바꿈 없이 너비와 높이가 늘어나며 Label 전체 표시 |

| 대상 | motion | duration | easing |
|---|---|---|---|
| 배경·테두리·Label 색 | Selection이 바뀔 때 색 전환 | `motion.duration.color` 150ms | `motion.easing.easing` |
| Pressed | `motion.scale.pressed`로 축소하고 같은 시간으로 돌아옴 | `motion.duration.pressed` 150ms | `motion.easing.easing` |
| Check icon | 없음. 즉시 나타나고 사라짐 | — | — |

- Check icon에는 크기·회전 animation을 쓰지 않습니다. 너비 변화도 즉시 반영합니다.
- 동작 줄이기가 켜져 있으면 Pressed의 축소 대신 알약 위에 `color.black`을 `opacity.pressed-shade` 8%로 덮어 눌림을 알립니다. 막은 `motion.duration.pressed` · `motion.easing.easing`으로 나타나고 사라집니다. 색 전환은 원래 토큰 그대로 유지합니다 — [Motion](../foundations/motion.md) 참고.

## 접근성

- **켜짐 state를 가진 button으로 노출합니다.** 플랫폼의 toggle button이나 대응하는 접근성 API로 pressed·checked state를 제공합니다. 정적인 요소에 탭 동작만 붙이지 않습니다.
- **접근성 이름은 보이는 Label입니다.** 이름은 `천천히`이고 현재 상태는 이름이 아니라 state로 전달합니다. state를 쓸 수 없는 플랫폼에서만 `천천히, 켜짐`처럼 UI 언어의 상태 문구를 이름 뒤에 붙입니다.
- **하나의 요소로 묶습니다.** Check icon은 state와 같은 의미를 반복하므로 접근성 트리에서 숨기고, Label과 따로 focus를 받지 않게 합니다.
- **상태를 색만으로 알리지 않습니다.** On은 테두리와 Check icon이 함께 나타납니다.
- **최소 hit area는 48 × 48입니다.** 보이는 알약이 hit area이며 이웃한 재생 control의 hit area와 겹치지 않게 합니다 — [Accessibility](../foundations/accessibility.md) 참고.
- **Label은 UI 언어로 씁니다.** 학습 대상 언어로 바꾸지 않습니다.
- **Label을 말줄임하거나 줄바꿈하지 않습니다.** 글자 크기를 키우면 알약이 글자 폭만큼 커집니다.
- **Disabled만으로 이유를 설명하지 않습니다.** 바꿀 수 없는 이유를 가까운 문구로 알립니다.

## 사용 가이드

- **듣기 속도에만 사용합니다.** 눌러서 켜지는 일반 알약 control은 [Chip](./chip.md)이 맡습니다. 필터·분류·다른 설정을 이 컴포넌트로 만들지 않습니다.
- **설정 화면의 켜고 끄기에는 [Toggle](./toggle.md)을 사용합니다.** Playback Speed Toggle은 학습 화면에서 듣는 자리 바로 옆에 두는 control입니다.
- **재생 control 가까이에 둡니다.** 무엇의 속도를 바꾸는지 위치로 알 수 있어야 합니다.
- **한 듣기 영역에 하나만 둡니다.** 같은 화면의 여러 소리에 서로 다른 속도를 두지 않습니다.
- **Label은 켜면 무엇이 되는지 말합니다.** `천천히`처럼 켜진 상태의 결과를 쓰고 `속도`처럼 기능의 이름만 쓰지 않습니다 — [Writing Tone](../foundations/writing-tone.md) 참고.
- **Label 옆에 `켜짐`·`꺼짐`을 반복하지 않습니다.** 상태는 테두리와 Check icon으로 알 수 있습니다.
- **속도를 지원하지 않는 기기에서는 숨깁니다.** 누를 수 없는 control을 흐리게 남겨두지 않습니다.

색·폰트·간격·선 두께·모서리·아이콘·동작은 [Color](../foundations/color.json), [Typography](../foundations/typography.json), [Spacing](../foundations/spacing.json), [Stroke](../foundations/stroke.json), [Radius](../foundations/radius.json), [Iconography](../foundations/iconography.json), [Opacity](../foundations/opacity.json), [Motion](../foundations/motion.md)을, 접근성은 [Accessibility](../foundations/accessibility.md)를 참고합니다.
