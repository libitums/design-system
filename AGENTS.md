# libitum Design System — Agent Guide

이 저장소는 libitum(어학 학습 서비스)의 디자인 시스템입니다. **실행 UI 코드가 아니라 원본 스펙과 배포 파이프라인 저장소**입니다. 토큰(JSON), 컴포넌트·지침 문서(Markdown), 아이콘 에셋(SVG), 검증·생성 도구로 이루어져 있습니다.

이 문서는 에이전트가 이 저장소를 읽고 작업할 때의 규칙입니다. 항상 로드되는 기본 규칙이며, 작업 종류에 맞는 스킬이 따로 있습니다.

| 스킬 | 언제 | 위치 |
|---|---|---|
| `design-system` | UI 구현, 토큰 선택, 새 스펙 작성 | `.codex/skills/` · `.claude/skills/` |
| `writing-tone` | 사용자에게 보이는 한국어 문구 작성·수정 | `.codex/skills/` · `.claude/skills/` |

Codex는 `.codex/skills/`, Claude Code는 `.claude/skills/`를 읽습니다. 두 디렉터리의 내용은 같으며, **한쪽을 고치면 다른 쪽도 함께 고쳐야 합니다.**

---

## 구조

```
foundations/     토큰과 원칙 — 모든 값의 출처
├── color.json            46색 (gray scale 13: gray 11 + white + black, brand 17, feedback 10, background 3, border 3)
├── typography.json       22 스타일 (accent / display / heading / body / caption / label / button / dialogue)
├── font-delivery.md      Web·앱 폰트 제공 · 라이선스 · fallback 정책
├── accessibility.md      hit area · 대비 · 키보드 · focus · accessible semantics
├── spacing.json          Progressive primitive scale (0~96) · 컴팩트 내부 간격 2 / 6
├── stroke.json           선 두께 thin 1 / regular 1.5 / strong 2
├── layout.json           화면 여백 · 간격 3단계 · safe area
├── radius.json           sm 6 / md 12 / lg 16 / xl 24 / full
├── elevation.json        쌓임 순서 · 표면 색 · 그림자 s1~s3
├── opacity.json          불투명도 8 / 16 / 35 / 45 / 90 · scrim · disabled · pressed-overlay · pressed-shade · surface
├── motion.json           duration d0~d9 · easing 6종 · scale 3종 · reduced motion
├── motion.md             모션 원칙 · 분류 · 속성 규칙 · 학습 흐름 · 컴포넌트 매핑
├── iconography.json      아이콘 에셋 참조 메타 · 크기 스케일
├── writing-tone.md       UX 문구 13원칙
└── international-design.md   로케일 표기 · 번역 길이 대응

components/      컴포넌트 스펙
├── button.md             Neutral / Brand / Outline / Subtle / Text
├── round-button.md       아이콘 전용 Neutral / Brand / Overlay
├── compact-numeric-input.md  숫자 1자 입력 control
├── text-field.md         한 줄 일반 텍스트 입력 control
├── chat-bubble.md        대화 방향·크기·전송 상태를 조합하는 텍스트 메시지
├── card.md               한 주제의 정보와 행동을 묶는 slot 조합형 표면
├── option-selector.md    텍스트 선택지를 고르고 확정하는 control
├── bottom-navigator.md
├── bottom-sheet.md
├── dialog.md
├── overlay.md            콘텐츠를 어둡게 덮는 Scrim·영역 층
├── fog.md                스크롤이 이어짐을 알리는 가장자리 gradient
├── tooltip.md            트리거 옆에 짧은 설명을 띄우는 말풍선
├── avatar.md             사용자를 원형으로 나타내는 이미지·이니셜 표시
├── visual-novel-dialog.md  장면 위에서 대사·서술을 한 덩어리씩 보여주는 패널
├── toggle.md             설정을 즉시 켜고 끄는 control
├── learning-unit.md      학습 단위의 진행 상태를 알리는 원형 control
├── special-unit.md       레슨이 아닌 학습 단위의 상태를 알리는 둥근 사각 control
├── stat-button.md        학습 지표를 요약하고 상세를 여는 버튼
├── tag.md                짧은 라벨을 알약 모양으로 붙이는 읽기 전용 표시
├── toast.md              화면 위에 잠깐 떠서 결과·새 소식을 알리는 표면
├── skeleton.md           값을 받기 전 자리를 잡아 두는 표시
├── spinner.md            진행 중임을 알리는 회전 표시
├── empty-state.md        보여줄 것이 없는 자리를 채우는 안내
├── chip.md               누르면 켜지고 꺼지는 알약 필터·선택 control
├── segmented-control.md  한 줄 트랙에서 2~3개 보기 중 하나를 고르는 control
├── selection-control.md  행·카드 안에서 선택 여부를 보여주는 Radio·Checkbox 표시
├── answer-feedback.md    답을 확정한 뒤 판정·정답·다음 행동을 알리는 Panel · Verdict · Reveal
├── speech-mic.md         말하기 답을 녹음하고 음량·남은 시간을 보여주는 큰 마이크 control
├── playback-speed-toggle.md  듣기 속도를 보통 / 천천히로 바꾸는 알약 control
├── settings-cell.md      설정 한 줄을 보여주고 바꾸거나 이동하는 행
├── header/               progress-header · back-header · episode-header
└── indicator/            page · status · step · segment · answer-label

assets/icons/    SVG 822개 × 2 변형 (padding / no-padding), 12 카테고리
src/             원본 검증·package 생성 로직 (tooling 계층)
scripts/         build·validate CLI 진입점
test/            파이프라인 자동 테스트
packages/        배포 package — manifest는 추적, dist/ 산출물은 Git 제외
examples/        design-system 소유 private 소비 fixture·Host
```

경로별 책임과 의존 방향은 [workspace 구조](./README.md#workspace-구조)를 따릅니다.

---

## 작업 전에 읽을 것

| 하려는 일 | 먼저 읽을 파일 |
|---|---|
| 컴포넌트 구현 | 해당 `components/**/*.md` → 거기 참조된 `foundations/*.json` |
| Web·앱 폰트 제공·fallback | `foundations/font-delivery.md` → `foundations/typography.json` |
| 접근성 동작·검증 | `foundations/accessibility.md` → 관련 컴포넌트 문서 |
| 전환·애니메이션 정의 | `foundations/motion.md` → `foundations/motion.json` |
| 사용자에게 보이는 한국어 문구 작성 | `foundations/writing-tone.md` (**필수**) |
| 날짜·숫자·통화 표기, 다국어 레이아웃 | `foundations/international-design.md` |
| 아이콘 선택·배치 | `foundations/iconography.json` |
| 새 컴포넌트 스펙 작성 | 기존 `components/**/*.md` 두어 개를 읽고 형식을 맞출 것 |
| foundation JSON 수정 | `npm run validate`와 `npm test`로 token 구조·alias를 검증할 것 |

---

## 규칙

### 1. 값을 지어내지 않는다

색·간격·선 두께·폰트·모서리는 **반드시 `foundations/`의 토큰을 쓴다.** 필요한 값이 토큰에 없으면 임의로 만들지 말고, 없다는 사실을 보고한다.

```
❌ padding: 15px            ❌ color: #F5F5F5
✅ padding: {spacing.16}    ✅ color: {color.gray.100}
```

### 2. 문서가 Figma보다 우선한다

`components/`와 `foundations/`의 값이 원본 디자인 파일과 다를 수 있다. **이 저장소의 문서가 기준이다.** 문서에 없는 값을 외부에서 가져오지 않는다.

### 3. 사용자에게 보이는 문구는 지침을 따른다

버튼 라벨, 토스트, 에러 메시지, 빈 화면, 알림 문구를 쓰거나 고칠 때는 `foundations/writing-tone.md`를 먼저 읽고, 문서 끝의 체크리스트로 검토한다. 특히 자주 어긋나는 것:

- 존칭어 최소화 — `등록할 수 있어요` (○) / `등록하실 수 있어요` (×)
- 기능의 이름보다 목적 — `채팅으로 거래하기` (○) / `채팅하기` (×)
- 버튼·라벨·타이틀에 마침표 없음
- 수는 아라비아 숫자 — `1개` (○) / `한 개` (×)

**학습 콘텐츠는 이 지침의 대상이 아니다.** 예문·지문·보기는 대상 언어 그대로 두고 UI 문구처럼 고치지 않는다.

### 4. 두 종류의 언어를 섞지 않는다

어학 서비스라 **UI 언어**와 **학습 대상 언어**가 한 화면에 공존한다. 학습 콘텐츠(예문, 지문, 보기)는 번역 대상이 아니며 대상 언어의 `lang` 속성이 필요하다. `foundations/international-design.md` 참고.

### 5. 그림자는 표면의 깊이에만 쓴다

- **부드러운 그림자** `elevation.shadow.s1~s3`로 표면의 깊이를 표현한다.
- Button과 Round Button에는 그림자를 쓰지 않는다.

### 6. 접근성은 선택이 아니다

- 공통 기준은 `foundations/accessibility.md`를 따른다.
- custom interactive element의 hit area는 최소 48 × 48이며 `spacing.48`을 사용한다.
- Focused는 `white` 2px inner ring과 `border.strong` 2px outer ring을 함께 쓰고, Disabled에는 표시하지 않는다.
- 밝은 표면의 일반 텍스트는 `fg.neutral-muted` 이상, 의미 있는 아이콘·UI 그래픽은 `fg.neutral-subtle` 이상을 사용한다. 보조 정보 caption은 대비 기준의 예외다 — `foundations/accessibility.md`의 Caption 보조 정보 예외를 따른다.
- 아이콘만 있는 버튼에는 접근성 이름을 붙인다.
- 상태를 **색만으로** 나타내지 않는다. 점·아이콘·라벨을 함께 둔다.
- 인디케이터는 개별 요소가 아니라 줄 전체를 하나의 상태로 알린다.

### 7. 저장소 경계를 지킨다

플랫폼별 구현과 검증은 **이 저장소가 소유한다.** 소비 저장소에 wrapper, adapter, alias, loader, plugin이나 우회 코드를 두지 않는다. 소비 저장소가 할 일은 완성된 package를 설치하고 공개된 설정을 연결하는 것까지다.

- 의존은 `foundations`·`components`·`assets` → `src` → `packages` → `examples` 한 방향으로만 흐른다. 역방향 의존을 만들지 않는다.
- 다른 package는 `exports`에 선언된 공개 경로로만 참조한다. 비공개 경로나 생성 산출물의 내부 파일을 직접 가리키지 않는다.
- `examples/*`는 `private: true`이며 배포하지 않는다.
- `packages/<name>/package.json`은 추적하고 `packages/<name>/dist/`는 생성물이므로 커밋하지 않는다. manifest의 version은 루트 `package.json`과 같아야 한다.
- 배포 대상은 workspace 전체가 아니라 `src/package-publish-config.mjs`의 명시적 allowlist다.
- 검증에서 package 문제를 발견하면 fixture에 우회 코드를 넣지 말고 별도 이슈로 분리한다.

---

## 스펙 문서를 새로 쓸 때

기존 문서와 같은 형식을 지킨다.

1. 한 줄 요약 — 무엇이고 언제 쓰는가
2. `## 구조` — 코드블록 트리
3. 영역별 스펙 표 — `항목 | 값 | 토큰` 3열, 값과 토큰명을 함께 적는다
4. `## 상태` — Default / Pressed / Disabled / Loading 등
5. `## 사용 가이드` — 굵은 글씨로 시작하는 규칙 문장
6. 관련 문서로 상대 경로 링크

지키는 것:

- **한국어로 쓴다.** 토큰명·상태명·컴포넌트명은 영문 그대로 둔다.
- **색은 토큰명과 hex를 함께** 적는다 — `` `gray.700` #868B94 ``
- **해결 내역·변경 이력을 문서에 넣지 않는다.** 문서는 현재 스펙만 담는다.
- **외부 링크(Figma 등)를 넣지 않는다.** 저장소 안에서 완결되어야 한다.

---

## 아직 없는 것

작업 중 필요해지면 만들지 말고 먼저 보고할 것.

- **dark mode** — `color.json`은 라이트 모드 단일 값이다.
- **지원 로케일 확정** — `international-design.md`의 로케일 표는 참고용 기준값이다.
