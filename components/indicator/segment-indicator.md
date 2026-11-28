# Segment Indicator

전체 단계를 **같은 길이의 칸**으로 나눠 어디까지 왔는지 보여주는 가로 막대입니다. 단계 수를 셀 수 있고 순서대로만 나아가는 흐름에 씁니다. 누를 수 없습니다.

> 단계마다 번호를 보여줘야 하면 [Step Indicator](./step-indicator.md)를, 좌우로 넘기는 짧은 시퀀스에는 [Page Indicator](./page-indicator.md)를, 백분율로 차오르는 진행에는 [Progress Header](../header/progress-header.md)의 진행 바를 쓰세요.

---

## 구조

```text
Segment Indicator (줄 전체가 하나의 상태)
└── Segment × 단계 수
    ├── Track
    └── Fill (Timed의 Current에서만)
```

Segment Indicator는 Segment만 포함합니다. 단계 이름·남은 수를 알리는 문구와 나가기 control은 상위 영역이 조합하며 Segment Indicator에 포함하지 않습니다.

## 옵션

각 옵션은 독립적으로 조합합니다. 조합 전체를 별도 variant로 만들지 않습니다.

| 옵션 | 값 | 용도 |
|---|---|---|
| Size | S / M | 칸의 높이. 막대가 화면에서 맡는 비중에 맞춤 |
| Tone | Neutral / Inverse | 밝은 표면 위인지, 어두운 장면 위인지 |
| Progress | Step / Timed | 사용자가 단계를 마칠 때 넘어가는지, 시간이 지나면 넘어가는지 |

### 조합 규칙

- Timed는 Inverse에만 씁니다. Neutral의 Timed는 정의하지 않습니다.
- 한 줄 안에서 Size와 Tone을 섞지 않습니다.
- 칸 수는 흐름의 전체 단계 수와 같고, 흐름이 끝날 때까지 바꾸지 않습니다.

## 공통 스펙

| 항목 | 값 | 토큰 |
|---|---|---|
| 방향 | 가로 한 줄. 첫 단계가 읽기 방향의 시작 쪽 | — |
| 줄 너비 | 부모가 제공하는 너비를 채움 | — |
| 칸 너비 | 간격을 뺀 너비를 칸 수로 똑같이 나눔 | — |
| 칸 사이 간격 | 4px | `spacing.4` |
| 칸 모서리 | 알약. Track과 Fill 모두 | `radius.full` |
| 넘침 | Track 바깥으로 나가는 Fill을 잘라냄 | — |
| 테두리 | 없음 | — |
| 그림자 | 없음 | — |

### Size

| Size | 칸 높이 | 토큰 | 용도 |
|---|---:|---|---|
| S | 4px | `spacing.4` | 장면·이미지 위처럼 콘텐츠가 주인공인 화면의 얇은 막대 |
| M | 8px | `spacing.8` | 헤더 줄에서 진행을 주된 정보로 보여주는 막대 |

칸 사이 간격은 두 Size 모두 `spacing.4`입니다.

### Tone

| Tone | 놓이는 표면 | Completed | Current | Upcoming |
|---|---|---|---|---|
| Neutral | `white` #FFFFFF, `background.primary` #FFFDFC | `brand.primary` #F46B18 | `brand.secondary` #FF8D28 | `gray.300` #EEEFF1 |
| Inverse | `gray.950` #1A1C20처럼 어두운 단색 장면 | `white` #FFFFFF | `white` #FFFFFF | `white` #FFFFFF에 `opacity.45` |

- Inverse의 Upcoming은 Track 전체에 `opacity.45`를 적용합니다. 다른 불투명도로 바꾸지 않습니다.
- 이미지 위에 Inverse를 둘 때는 막대 뒤에 [Overlay](../overlay.md)나 [Fog](../fog.md)를 두어 단색에 가까운 어두운 배경을 만듭니다.

## 상태

Segment Indicator는 누를 수 없으므로 Pressed·Focused·Disabled를 정의하지 않습니다. 상태는 칸마다 하나씩 가집니다.

| 상태 | 뜻 | 표시 |
|---|---|---|
| Completed | 마친 단계 | Tone의 Completed 색으로 Track 전체를 칠함 |
| Current | 지금 단계 | Step은 Tone의 Current 색으로 Track 전체를 칠함. Timed는 [Timed](#timed)를 따름 |
| Upcoming | 남은 단계 | Tone의 Upcoming 색 |

- **Current는 항상 하나**입니다. Completed는 Current의 앞쪽에만, Upcoming은 뒤쪽에만 옵니다.
- **칠해진 칸의 수가 지금 단계의 번호입니다.** 5단계 중 2단계라면 Completed 1칸, Current 1칸, Upcoming 3칸입니다. 지금 위치는 칠해진 마지막 칸의 자리로 읽히며, Completed와 Current의 색 차이에만 맡기지 않습니다.
- 마지막 단계를 마치면 모든 칸이 Completed입니다.
- Step의 칸 색은 단계가 바뀌는 순간 전환 없이 바꿉니다.

### Timed

Current 칸이 정해진 시간 동안 차오르고, 다 차면 다음 칸으로 넘어갑니다.

| 항목 | 값 | 토큰 |
|---|---|---|
| Current Track | `white` #FFFFFF에 `opacity.45` | `color.white`, `opacity.45` |
| Current Fill | `white` #FFFFFF | `color.white` |
| Fill 크기 | 시작 쪽 끝을 고정하고 Track 너비의 0% → 100% | — |
| duration | 그 칸의 콘텐츠를 보여주는 시간 | 현재 대응 토큰 없음 |
| easing | 등속 | `motion.easing.linear` |
| 멈춤 | Fill을 그 자리에 세우고, 이어 가면 그 자리부터 다시 참 | — |
| 동작 줄이기 | Fill을 움직이지 않고 Track 너비의 50%에 세움 | 현재 대응 토큰 없음 |

- duration은 콘텐츠가 정합니다. 칸이 차는 시간과 콘텐츠가 넘어가는 시간은 같은 값에서 계산합니다.
- 다른 칸으로 옮기면 그 칸의 Fill은 0%에서 다시 시작합니다. 지나온 칸은 Completed, 되돌아간 칸의 뒤쪽은 Upcoming이 됩니다.
- 동작 줄이기에서는 콘텐츠를 저절로 넘기지 않으며, 절반만 찬 Fill이 Completed와 Current를 모양으로 구분합니다 — [Motion](../../foundations/motion.md)의 Reduced motion 정책을 따릅니다.

### 대비

| 조합 | 대비 | 그래픽 기준 3:1 |
|---|---:|---|
| Neutral Completed `brand.primary` ↔ `white` | 3.016:1 | 충족 |
| Neutral Completed `brand.primary` ↔ `background.primary` | 2.974:1 | 임시 예외 |
| Neutral Current `brand.secondary` ↔ `white` | 2.310:1 | 임시 예외 |
| Neutral Current `brand.secondary` ↔ `background.primary` | 2.277:1 | 임시 예외 |
| Neutral Upcoming `gray.300` ↔ `white` | 1.151:1 | 임시 예외 |
| Neutral Upcoming `gray.300` ↔ `background.primary` | 1.135:1 | 임시 예외 |
| Neutral Completed `brand.primary` ↔ Upcoming `gray.300` | 2.621:1 | 임시 예외 |
| Neutral Current `brand.secondary` ↔ Upcoming `gray.300` | 2.007:1 | 임시 예외 |
| Inverse Completed `white` ↔ `gray.950` | 17.061:1 | 충족 |
| Inverse Upcoming ↔ `gray.950` | 4.436:1 | 충족 |
| Inverse Completed `white` ↔ Upcoming | 3.846:1 | 충족 |

임시 예외로 적은 조합의 적용 범위와 기록 방식은 [Accessibility의 임시 시각 예외](../../foundations/accessibility.md#임시-시각-예외)를 따릅니다.

Inverse의 Upcoming은 `white`를 `opacity.45`로 `gray.950`과 합성한 최종 색 #818284로 계산했습니다. 대비가 3:1에 미달하는 조합에서는 진행을 칸의 색에만 맡기지 않고, 줄 전체의 접근성 이름과 가까운 진행 문구로 함께 전달합니다.

## 접근성

- **줄 전체를 하나의 상태로 알립니다.** 칸 하나하나를 개별 node로 노출하지 않고 container 하나만 노출합니다 — [Accessibility](../../foundations/accessibility.md)의 container semantics를 따릅니다.
- **접근성 이름에 지금 위치와 전체 수를 함께 넣습니다.** `5단계 중 2단계`처럼 읽히게 하고, 칠해진 칸의 수와 같은 값을 씁니다.
- **단계가 바뀌면 이름을 새 값으로 바꿉니다.** focus는 옮기지 않습니다.
- **Timed는 차오르는 과정을 알리지 않습니다.** Fill의 진행을 값으로 계속 읽어 주지 않고, 칸이 넘어갈 때의 위치만 전달합니다.
- **Timed에는 멈춤 control을 함께 둡니다.** 시간에 따라 저절로 넘어가는 콘텐츠는 사용자가 멈추고 이어 갈 수 있어야 하며, 그 control은 48 × 48 hit area와 접근성 이름을 가집니다.
- **이전·다음 이동은 별도 control이 맡습니다.** 칸은 hit area가 아니므로, 이동이 필요한 흐름에는 48 × 48 control이나 플랫폼 accessibility action을 제공합니다.

## 사용 가이드

- **단계 수를 셀 수 있을 때만 씁니다.** 전체 수를 미리 알 수 없거나 진행 중에 늘고 줄어드는 흐름에는 쓰지 않습니다.
- **번호가 필요하면 Step Indicator를 씁니다.** 2~5단계이고 단계마다 번호를 보여줘야 하는 설정·온보딩 흐름은 [Step Indicator](./step-indicator.md)가 맡습니다. Segment Indicator는 번호 없이 양만 보여줍니다.
- **넘겨 보는 시퀀스는 Page Indicator를 씁니다.** 앞뒤로 자유롭게 오가는 캐러셀은 [Page Indicator](./page-indicator.md)가 맡습니다. Segment Indicator는 지나온 칸을 모두 칠하므로 한 방향으로 쌓이는 진행에 씁니다.
- **백분율 진행은 진행 바를 씁니다.** 단계의 크기가 서로 다르거나 진행률을 숫자로 보여줘야 하면 [Progress Header](../header/progress-header.md)의 진행 바를 씁니다.
- **칸이 너무 좁아지면 쓰지 않습니다.** 칸 너비가 `spacing.8`보다 좁아지면 칸을 셀 수 없으므로 `4 / 12` 같은 숫자 표기나 진행 바로 바꿉니다.
- **칸을 눌러 이동하게 만들지 마세요.** 4~8px 높이의 칸은 상태 표시에만 씁니다.
- **Neutral을 색이 있는 표면이나 이미지 위에 올리지 않습니다.** 표가 정한 표면에만 놓고, 어두운 장면에는 Inverse를 씁니다. 어느 Tone에도 맞지 않는 표면이면 opacity나 hex로 보정하지 않고 필요한 Tone을 먼저 보고합니다.
- **진행 문구는 [Writing Tone](../../foundations/writing-tone.md)을 따릅니다.** 수는 아라비아 숫자로 쓰고 마침표를 붙이지 않습니다.

관련 값은 [Color](../../foundations/color.json), [Opacity](../../foundations/opacity.json), [Spacing](../../foundations/spacing.json), [Radius](../../foundations/radius.json), [Motion](../../foundations/motion.md), 접근성 기준은 [Accessibility](../../foundations/accessibility.md)를 참고합니다.
