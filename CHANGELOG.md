# Changelog

이 저장소에서 생성하는 `@libitums/design-tokens`와 `@libitums/icons`의 주요 변경을 기록합니다.

형식은 [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)를 따르며, version은 [Semantic Versioning](https://semver.org/)과 [release policy](./RELEASING.md)를 기준으로 판정합니다.

## [Unreleased]

### Added

- 엽전 재화 색 token 5개를 추가했습니다. `brand.coin` #C27A22는 아이콘·그래픽, `brand.coin-strong` #8E5414는 그래픽의 그늘, `brand.coin-surface` #FFF4E0는 배경 표면, `brand.coin-border` #F3DDB3는 테두리·구분선, `brand.coin-text` #9A5E12는 수와 텍스트에 씁니다. `brand.coin-text`는 흰 배경과 5.271:1, `brand.coin-surface`와 4.837:1입니다. `brand.coin`은 흰 배경과 3.442:1이라 텍스트에는 쓰지 않고, `brand.coin-border`는 승인된 시각 예외가 적용되는 표현에만 씁니다. CSS 변수 `--libitum-color-brand-coin`·`-coin-strong`·`-coin-surface`·`-coin-border`·`-coin-text`와 TypeScript export로 배포합니다.
- 아이콘 5개를 추가했습니다. `2-items/ticket`(학습 티켓), `8-ui/more`(가로 점 셋 더보기), `8-ui/chevron-right`(선 꺾쇠), `8-ui/backspace`(자판 지우기), `12-misc/five-pointed-star-02`(`five-pointed-star`와 같은 실루엣의 선형 별)입니다. 선형도 stroke 없이 채운 외곽선 도형이라 세트의 `fill="currentColor"` 규칙을 그대로 따릅니다. `@libitums/icons/{name}`, `no-padding/*`, `lynx/*` 경로로 배포합니다.
- 문서만: 컴포넌트 스펙 [Episode Header](./components/header/episode-header.md), [Tag](./components/tag.md), [Toast](./components/toast.md), [Skeleton](./components/skeleton.md)을 추가했습니다. package 산출물 변경 없음.
- 문서만: 컴포넌트 스펙 [Spinner](./components/spinner.md), [Empty State](./components/empty-state.md), [Chip](./components/chip.md), [Segmented Control](./components/segmented-control.md), [Selection Control](./components/selection-control.md), [Segment Indicator](./components/indicator/segment-indicator.md), [Answer Feedback](./components/answer-feedback.md), [Speech Mic](./components/speech-mic.md), [Playback Speed Toggle](./components/playback-speed-toggle.md)을 추가했습니다.

### Changed

- 문서만: [Accessibility](./foundations/accessibility.md)에 「임시 시각 예외」 표를 추가했습니다. 제품에 이미 쓰이지만 대비 기준에 미달하고 아직 승인되지 않은 조합 21개를 한곳에 모아, 색을 바꾸거나 시각 예외로 승인하기 전까지만 허용합니다. 검증 결과는 `temporary-exception`으로 기록합니다. 해당 컴포넌트 문서의 대비 표기를 「미달」에서 「임시 예외」로 바꿨습니다. package 산출물 변경 없음.
- 문서만: 제품 구현에 맞춰 컴포넌트 스펙을 개정했습니다. package 산출물 변경 없음.
  - Button·Interactive Card·Option Selector의 Pressed에 `motion.scale.pressed` 축소를 더했습니다. Button Neutral은 Default 배경이 `gray.900`이고 동작 줄이기에서 `white` `opacity.pressed-shade` 막으로 눌림을 알립니다. [Motion](./foundations/motion.md)의 Scale·컴포넌트 매핑·Reduced motion을 함께 맞췄습니다.
  - Bottom Navigator의 Bar·Cell 치수와 배경을 바꾸고 Action 항목, 5개 배치, Label Badge를 추가했습니다.
  - Bottom Sheet에 Non-dismissible과 Content slot을, Dialog에 Media slot과 Action 상태를 추가했습니다. 두 표면의 Action은 첫 번째 Brand, 나머지 Subtle이며 Dialog 배경은 `white`, Action은 XL입니다.
  - Card에 Surface(Default / Secondary)와 Elevation(Raised / Flat / Stage) 옵션을 추가했습니다.
  - Option Selector에 Outlined-subtle, Feedback(Correct / Incorrect), 보조 줄(Romanization · Meaning)을 추가하고 Outlined의 테두리·Selected 색을 바꿨습니다.
  - Visual Novel Dialog에 Aside, Romanization, Translation, Header switch를, Chat Bubble에 Supplement(Translation / Annotation)와 Reveal을 추가했습니다.
  - Learning Unit에 Checking을 추가하고 Narrative 배지를 Ring이 끊긴 자리의 아이콘으로 바꿨습니다. Special Unit의 기본 아이콘을 `12-misc/five-pointed-star`로 바꾸고 Icon 옵션을 추가했습니다.
  - Back Header를 Surface(Elevated / Plain / None)가 뒤로가기 형태·높이·제목 타이포를 함께 정하는 구조로 다시 정의했습니다. Plain과 None은 뒤로가기에 Round Button을 씁니다.
  - Stat Button의 Metric을 Streak / Trophy / Coin / Ticket으로 바꾸고 Coin의 Plus 상자를 추가했습니다. Tag에 Coin Tone을 추가했습니다.
  - Stat Button의 Count를 `typography.label.m`, 높이를 40px로 바꾸고 Surface·Height·Density·Interaction 옵션과 값 변화 전환을 추가했습니다.
  - Back Header·Progress Header의 48 × 48 control 배치, Text Field·Compact Numeric Input의 Focused 테두리(`brand.strong`), Round Button의 Overlay Disabled·Disabled + Loading을 바꿨습니다.
  - [Accessibility](./foundations/accessibility.md) 시각 예외 표에서 더는 쓰이지 않는 Option Selector Outlined 테두리와 Learning Unit Narrative 배지 테두리 행을 뺐습니다.

## [0.5.0] - 2026-10-19

### Added

- `9-media`에 알림 아이콘 2개를 추가했습니다. `notification-02`는 채움 종, `notification-03`은 같은 실루엣의 선형 종입니다. 상단 알림 버튼에서 새 알림이 없으면 `notification-03`, 있으면 `notification-02`로 모양을 바꿔 색에만 기대지 않고 알립니다. 선형도 stroke 없이 선을 채운 외곽선 도형(solid)이라 세트의 `fill="currentColor"` 규칙을 그대로 따르며, 선 두께는 24px 렌더 기준 1.75px입니다. 광학 크기는 기존 `notification`에 맞췄고, 기존 `notification`은 바뀌지 않습니다. `@libitums/icons/notification-02`·`notification-03`, `no-padding/*`, `lynx/*` 경로로 배포합니다.
- 문서만: 레슨이 아닌 학습 단위(메신저·전화·비주얼 노벨·문화·최종 테스트)를 위한 컴포넌트 스펙 [Special Unit](./components/special-unit.md)을 추가했습니다. Halo·Face·Icon으로 이루어진 둥근 사각 블록이며, 모든 단위에 `4-nature/star` 하나만 쓰고 Status를 Face 색과 보조 기술 state로 알립니다. 이 상태 색 표시와 Default·Checking·Halo의 대비 미달을 [Accessibility](./foundations/accessibility.md)에 Special Unit 한정 승인된 예외로 기록했습니다. 블록 모양의 Shade(x 5px · y 6px · blur 0)는 `elevation.shadow`와 성격이 달라 토큰을 만들지 않고 컴포넌트 고유 값으로 두었습니다. package 산출물 변경 없음.

### Changed

- 문서만: 접근성 시각 예외 표에 동작 줄이기 Pressed 막 위 아이콘 세 행(Round Button Neutral 2.693:1 · Brand 2.373:1, Learning Unit Available 2.267:1)을 더하고, Visual Novel Dialog의 Typewriter 간격(35ms)과 Button의 Spinner↔라벨 간격 행(Loading 라벨 숨김으로 무의미)을 0.4.0 결정에 맞췄습니다. package 산출물 변경 없음.

## [0.4.0] - 2026-10-09

### Added

- duration scale에 `motion.duration.d0` 35ms(content 영역)를 더하고, 불투명도 의미 token `opacity.pressed-shade`(`opacity.8`)를 추가했습니다. 동작 줄이기에서 Round Button·Learning Unit이 축소 대신 Surface 위에 `black`을 이 불투명도로 덮어 눌림을 알립니다. CSS 변수 `--libitum-motion-duration-d0`·`--libitum-opacity-pressed-shade`와 TypeScript export로 배포합니다.
- Motion token을 libitum 학습 흐름에 맞춰 확장했습니다. duration scale에 `d7` 400ms·`d8` 600ms·`d9` 1000ms를 더하고, 의미 token `motion.duration.reveal`(Typewriter 글자 간격)·`page`(화면 전환)·`reward`(학습 단위 완료·재화 획득)·`spinner`(Spinner 한 바퀴)와 크기 비율 token `motion.scale.pressed` 0.95·`enter` 0.96·`reward` 0.8을 추가했습니다. CSS 변수 `--libitum-motion-duration-*`·`--libitum-motion-scale-*`와 TypeScript `motion` export로 배포합니다. 원칙·분류·속성 규칙·컴포넌트 매핑·reduced motion 정책은 [Motion](./foundations/motion.md)에 정리했습니다.
- Gem 계열 색 token 3개를 추가했습니다. `brand.gem-surface` #E8FAFF는 배경 표면, `brand.gem-border` #AFEFFF는 테두리·구분선, `brand.gem-strong` #008FBD는 밝은 표면의 고대비 그래픽에 씁니다. CSS 변수 `--libitum-color-brand-gem-surface`·`-gem-border`·`-gem-strong`으로 배포합니다. `brand.gem-surface`와 `brand.gem-border`는 그래픽 기준 3:1에 미달하므로 승인된 시각 예외가 적용되는 표현에만 사용합니다.

### Changed

- `motion.duration.reveal`의 값을 `d1` 50ms에서 `d0` 35ms로 바꿨습니다. 이름과 역할(Typewriter 글자 간격)은 같고 시간만 제품에서 쓰던 값에 맞췄습니다.
- Button의 Loading을 「라벨 유지 + 앞에 Spinner」에서 「라벨을 숨기고 Spinner만」으로 바꾸고 너비는 Default와 같게 했습니다. Button·Round Button의 Spinner는 `motion.duration.spinner`·`motion.easing.linear`로 회전하며 동작 줄이기에서도 회전을 유지합니다. 동작 줄이기의 Round Button·Learning Unit Pressed 처리를 「색만 유지」에서 `opacity.pressed-shade` 막으로 바꿨습니다([Motion](./foundations/motion.md)).
- BREAKING: `brand.gem-text`의 값을 `gray.900` alias(#2A3038)에서 #4B8B9E로 바꾸고, 역할을 Gem 지표의 수 텍스트에서 Gem 계열의 보조 텍스트·그래픽으로 바꿨습니다. 흰 배경과 3.828:1이므로 24px 미만의 일반 텍스트와 18.67px 미만의 Bold 텍스트에는 쓸 수 없습니다. `--libitum-color-brand-gem-text`를 작은 텍스트에 쓰던 곳은 `gray.900`으로 바꿔야 합니다. Stat Button의 Gem 수는 `gray.900`을 직접 사용합니다.

## [0.3.0] - 2026-09-29

### Added

- 원색 token `color.black` #000000을 추가했습니다. CSS 변수 `--libitum-color-black`과 TypeScript `color.black`으로 배포합니다. 제3자 브랜드 규정이 순수 검정을 요구할 때만 씁니다 — Apple Human Interface Guidelines의 Sign in with Apple 버튼 검정 스타일이 첫 사용처입니다. 제품 UI의 짙은 면과 전경색은 계속 `gray.900`·`gray.950`을 씁니다.
- 불투명도 token `opacity`를 추가했습니다. 기본값 `opacity.8`·`opacity.35`·`opacity.45`·`opacity.90`과 의미 token `opacity.scrim`·`opacity.disabled`·`opacity.surface`로 이루어지며, CSS 변수 `--libitum-opacity-*`와 TypeScript `opacity` export로 배포합니다. Scrim 45%, Disabled 아이콘 35%, 고정 바 그림자 8%, 그림 위 표면 90%처럼 여러 컴포넌트가 반복해 쓰던 값을 한 곳에서 관리합니다.
- 불투명도 token `opacity.16`과 의미 token `opacity.pressed-overlay`를 추가했습니다. 어두운 장면 위 Round Button Overlay 변형의 Pressed 배경(`white` 16%)에 씁니다.
- 보석·재화 지표 색 token `brand.gem` #00C3FF와 `brand.gem-text`(`gray.900` alias)를 추가했습니다. Stat Button의 Gem 아이콘과 수에 씁니다. 아이콘 색은 흰 배경과 2.049:1이므로 승인된 시각 예외로만 사용합니다.

### Changed

- Accent family `font.family.accent`의 첫 항목을 `Futura`에서 `Jost Variable`·`Jost`로 바꿨습니다. Futura는 Web·App 라이선스가 없어 플랫폼마다 Accent가 다르게 보였습니다. Jost는 SIL Open Font License 1.1로 Web·앱에 포함해 배포할 수 있으며, 버전 `3.710`과 배포처·checksum을 [Font Delivery](./foundations/font-delivery.md)에 고정했습니다. `--libitum-font-family-accent`와 `typography.accent.*`의 font-family 값이 바뀌므로 소비 프로젝트는 Jost 폰트 파일을 함께 제공해야 합니다.
- Brand Button의 Default·Pressed·Loading 배경을 `brand.primary` #F46B18, label·icon·Spinner를 `white` #FFFFFF로 정하고, 이 3.016:1 조합을 해당 상태에만 적용되는 명시적인 접근성 예외로 문서화했습니다. 검증에서는 WCAG AA 통과가 아닌 `approved-exception`으로 기록합니다.
- ReactLynx 아이콘 색 지정의 공식 경로를 `<svg current-color={...}>`로 정하고 소비 가이드와 `examples/lynx-consumer` fixture를 그 경로로 고쳤습니다. Lynx `<svg>`는 CSS `color`를 읽지 않고 `src`·`content`·`current-color` 세 prop만 받습니다. `current-color`는 CSS 선언이 아니라 속성이라 `var()`가 풀리지 않으므로, 색 값은 TypeScript token 상수에서 가져와야 합니다. 아이콘 색은 CSS 커스텀 프로퍼티만으로 지정할 수 없는 유일한 항목입니다. `withIconColor`는 XML에 색을 직접 넣어야 할 때의 경로로 남습니다. (LIB-215)

## [0.2.0] - 2026-09-01

### Fixed

- BREAKING: `css/variables.css`와 `css/typography.css`의 alias token을 `var()` 참조 대신 리터럴 값으로 내보냅니다. 값이 또 `var()`인 커스텀 프로퍼티는 ReactLynx 번들에서 해석되지 않아 선언이 통째로 버려집니다. 227개 변수 중 73개가 alias여서 `color.fg.*`, `layout.*`, `icon.size.*`와 typography의 `font-family`·`font-weight`가 host에서 적용되지 않았습니다. 변수 이름과 최종 값은 그대로이고 CSS만 소비하면 영향이 없지만, 생성된 CSS의 `var()` 참조에 의존해 값을 덮어쓰던 곳은 동작이 달라집니다. (LIB-214)

  > **정정 (2026-09-01)**: 이 항목은 원인을 *"Lynx가 `var()` 치환을 한 번만 하고 그 결과를 다시 파싱한다"* 고 적었습니다. **사실이 아닙니다.** 근거로 든 `CSSVariableHandler::ResolveCSSVariables`의 단일 치환은 use-site 치환이고, 커스텀 프로퍼티 map은 그 전에 `CSSValue::SubstituteAll`이 `CycleDetector`와 `max_depth` 10으로 **재귀 해석**합니다. 즉 엔진은 중첩을 지원합니다. 관측(1단계는 되고 2단계부터 안 됨)은 재확인했고 `engineVersion`을 3.2에서 3.9로 올려도 같았으므로 빌드 산출물 쪽 문제로 보이지만, **정확한 원인은 규명하지 못했습니다.** 평탄화라는 조치 자체는 유효합니다.

## [0.1.0] - 2026-08-31

### Added

- 두 package의 lockstep SemVer, deprecation과 changelog 운영 정책을 정의했습니다. (LIB-128)
- GitHub Packages stable·canary 배포 workflow와 중복 version 차단·결과 기록을 추가했습니다. (LIB-129)
- Frontend package 인증·설치·token·icon 사용과 upgrade 가이드를 추가했습니다. (LIB-130)
- 아이콘 렌더 크기를 위한 CSS 변수 `--libitum-icon-size-xs~xl` 5개를 `css/variables.css`에 추가했습니다. (LIB-182)
- ReactLynx `<svg content>`용 아이콘 export `@libitums/icons/lynx/{name}`, `@libitums/icons/lynx/no-padding/{name}`과 `withIconColor` helper를 추가했습니다. (LIB-183)
- ReactLynx 소비 fixture `examples/lynx-consumer`와 `npm run check:example-consumer`를 추가했습니다. 두 package의 공개 export만 사용해 토큰·아이콘 연결을 Lynx·Web 두 production 번들에서 확인하며, dev server의 Web Platform 미리보기로 화면을 직접 볼 수 있습니다. (LIB-131)

### Changed

- BREAKING: GitHub Packages scope를 실제 조직 owner와 일치하는 `@libitums`로 변경했습니다. 아직 배포된 기존 package version은 없습니다. (LIB-180)
- 소비 가이드의 인증 설정을 registry 연결(저장소 `.npmrc`)과 인증(사용자 수준 설정·CI `NODE_AUTH_TOKEN`)으로 분리했습니다. pnpm v10.34.2·v11.5.3부터 저장소 `.npmrc`의 인증 환경 변수 치환이 무시되어 `401`이 발생합니다. (LIB-181)

### Fixed

- npm publish가 상대 package 경로를 GitHub repository shorthand로 잘못 해석하던 오류를 수정했습니다. (LIB-179)
