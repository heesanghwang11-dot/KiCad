# 학교 탈출: 감염 경보 — 코드 가이드

이 문서는 챕터 1 프로토타입의 전체 소스 구조와 동작 원리를 설명합니다. 실제 코드는 같은 저장소의
`src/`, `server/`, `scripts/` 아래에 있고, 배포용 압축 파일에도 그대로 들어 있습니다.

## 1. 개요

| 항목 | 내용 |
| --- | --- |
| 장르 | 1인칭 3D 학교 좀비 생존 · 구조 · 선택 엔딩 |
| 엔진 | Three.js 0.186, Rapier 0.21 (WASM 물리) |
| 언어/도구 | TypeScript 5.9, Vite 8, Vitest 5, pnpm 10 |
| 플레이 시간 | 약 8~15분 (프로토타입) |
| 화면 | HTML/CSS HUD + WebGL 3D |
| 언어 | 한국어 고정 (`src/i18n/ko.json`) |
| 온라인 | 게스트 리더보드 1종 (`chapter1-score`, rules v1) |
| 코드 규모 | 게임·엔진·UI 약 5,400줄, 서버 약 600줄 |

핵심 루프는 **탐색 → 전투/파밍 → 생존자 구출 → 헬기 선택 → 엔딩**입니다. 좀비 10마리로 시작해
생존자를 한 명 구출할 때마다 2마리가 추가되고, 5명을 모두 구하면 무전과 함께 헬기가 도착합니다.
탑승 정원은 8석이며 구조한 5명이 반드시 탑승하므로, 수색대 7명 중 3명만 함께 탈 수 있습니다.
탑승 후에는 감염을 숨긴 생존자 1명이 발각되어 헬기에서 떨어지고, 헬기가 워터파크로 추락하며
챕터 2 예고로 끝납니다.

## 2. 실행 방법

요구 사항: Nde.js 22 이상, pnpm 10.18 이상.

```bash
pnpm install
pnpm dev               # 개발 서버 (Vite, 기본 5173)
pnpm test              # Vitest 67개
pnpm typecheck         # tsc --noEmit
pnpm build             # Manus 관리형 빌드 (공유 OG/파비콘 포함, dist/)
pnpm build:standalone  # 독립 정적 사이트 (dist-standalone/)
```

### 독립 배포용 빌드

`scripts/export-standalone.mjs`가 게임이 쓰는 모델 4개와 오디오 9개를 `public/assets/`로 복사하고,
`VITE_LOCAL_ASSETS=true`로 Vite를 실행합니다. 이 모드에서 `src/game/asset-url.ts`는
`./assets/...` 상대 경로를 반환하므로 Manus 스토리지가 없어도 동작합니다. 빌드가 끝나면 임시
복사본을 지워 관리형 빌드(`pnpm build`)가 부풀지 않게 합니다. `dist-standalone/` 폴더의 내용을
Netlify·Vercel·GitHub Pages·S3 같은 정적 호스트에 그대로 올리면 됩니다.

리더보드 서버를 함께 배포하려면 `server/`를 Docker로 실행하고 `/api/*`를 서버로 라우팅해야 합니다.
정적 호스트만 쓰는 경우 리더보드는 자동으로 오프라인 모드가 되고 로컬 기록은 계속 동작합니다.

## 3. 폴더 구조

```
schoolout/
├─ index.html                 # 한국어 문서, 파비콘, 게임 캔버스
├─ src/
│  ├─ main.ts                 # 부트, 직업 선택, 리더보드 클라이언트, 일시정지
│  ├─ game/
│  │  ├─ game.ts              # 챕터 1 전체 상태 머신·전투·구출·방송·엔딩
│  │  ├─ school-world.ts      # 학교 맵, 충돌체, 조명, 헬기, 스피커, 은신처
│  │  ├─ nav.ts               # 격자 BFS 길찾기와 장애물 갱신
│  │  ├─ player.ts            # 1인칭 이동 컨트롤러 (스타터 엔진)
│  │  ├─ actors.ts            # 좀비/생존자 GLB 로드, 스켈레톤 복제, 프리미티브 폴백
│  │  ├─ viewmodel.ts         # 1인칭 방망이·권총 모델과 스윙/반동
│  │  ├─ hud.ts               # 한국어 HUD, 방송·탑승 패널, 시네마틱
│  │  ├─ roles.ts             # 5직업 정의와 이동 수치
│  │  ├─ rules.ts             # RunState, 점수·별 계산 (스타터 코어 규칙 포함)
│  │  ├─ asset-url.ts         # 관리형/독립 배포 에셋 경로 해석
│  │  ├─ config.ts            # 플레이어 이동·물리 튜닝 값
│  │  └─ (camera/world/collectibles/drones/fx/tuning: 스타터 잔여 모듈)
│  ├─ engine/
│  │  ├─ loop.ts              # 고정 스텝 시뮬레이션 + 보간 렌더
│  │  ├─ physics.ts           # Rapier 월드, 충돌체, lineOfSight
│  │  ├─ renderer.ts          # WebGL, 품질 프리셋, 블룸
│  │  ├─ input.ts             # 키보드·마우스·게임패드·터치 → 액션
│  │  ├─ audio.ts             # BGM 루프, 녹음 SFX, 합성 폴백
│  │  ├─ save.ts              # localStorage 설정·기록
│  │  └─ i18n.ts              # 한국어 고정 사전
│  ├─ ui/
│  │  ├─ ui.ts                # 타이틀·직업 카드·설정·결과·온라인 순위
│  │  └─ touch.ts             # 모바일 조이스틱·점프·대시
│  ├─ styles/
│  │  ├─ main.css             # 스타터 레이아웃
│  │  └─ school.css           # 학교 호러 테마, HUD, 패널, 부트 화면
│  ├─ i18n/                   # ko.json(사용), en/zh-CN(미사용 대체 사전)
│  └─ leaderboard.js/.d.ts    # 리더보드 REST 클라이언트
├─ server/                    # 게스트 리더보드 API (Node 22 + mysql2)
│  ├─ index.mjs               # HTTP 진입점, /api/health
│  ├─ Dockerfile
│  └─ leaderboard/
│     ├─ rest.mjs             # REST 라우트
│     ├─ service.mjs          # 게스트·런·점수·순위 로직
│     ├─ runtime.mjs          # DB 연결과 준비 상태
│     └─ migrations/001~004   # 스키마 + chapter1-score 보드
├─ scripts/
│  ├─ export-standalone.mjs   # 독립 정적 빌드
│  ├─ make-share-art.py       # 파비콘·OG 원본 생성
│  ├─ smoke.mjs               # 스타터 스모크 (새 게임과 불일치, 실행 비권장)
│  ├─ manus-game-assets/      # Manus 에셋 복원·Vite 스토리지 라우트
│  └─ manus-game-sharing/     # OG/파비콘을 빌드 HTML에 주입
├─ assets/
│  ├─ models/                 # 리깅 GLB (좀비 걷기, 생존자 대기 + 폴백)
│  ├─ audio/                  # BGM 1, 효과음 9
│  └─ share/                  # og.png, favicon.png
├─ public/                    # favicon.png, 폰트, 폰트 라이선스
├─ tests/                     # 엔진·규칙·한국어 정책 테스트
├─ game-sharing.json          # 제목·설명·SNS 문구·공유 이미지
├─ leaderboard.config.json    # 게스트 보드 chapter1-score/v1
├─ assets.lock.json           # 관리형 에셋 해시·스토리지 경로
└─ app.config.ts              # 프로젝트 로고 URL
```

## 4. 실행 흐름

```
index.html
  └─ src/main.ts
       ├─ SaveStore / I18n('ko') / Input / Audio / Ui 생성
       ├─ boot 화면: three·Rapier·폰트 로드, 진행 바
       ├─ Renderer + Game 생성
       │    ├─ SchoolWorld (맵·충돌·조명·내비게이션)
       │    ├─ Player, ViewModel, SchoolHud
       │    ├─ ActorFactory.preload() (GLB, 실패 시 프리미티브)
       │    └─ 좀비 10 + 생존자 5 + 파밍 아이템 스폰
       ├─ GameLoop: step(dt) → 시뮬레이션, render(alpha) → 카메라/HUD
       └─ 타이틀 → 직업 선택 → startRun()
            ├─ Game.start(): 상태 초기화, 감염자 랜덤 지정, BGM
            ├─ 리더보드 beginRun()
            └─ playing → (evac | cinematic | ended)
```

`Game`은 다음 모드만 가집니다: `attract`, `playing`, `paused`, `evac`, `cinematic`, `ended`.
방송 패널이나 탑승 패널이 열린 동안(`panelOpen`)에는 포인터 잠금 해제를 일시정지로 오인하지
않습니다. 이 예외는 `main.ts`의 `pointerlockchange` 처리에 연결되어 있습니다.

## 5. 주요 시스템

### 5.1 학교 월드와 길찾기

`school-world.ts`는 중앙 복도(약 z = -26 ~ +32)를 축으로 교실 8곳, 과학실, 도서실, 급식실,
보건실, 체육관 단상, 방송실, 교무실, 정문 헬기장을 절차적으로 만듭니다. 모든 벽·문·가구는
Rapier 고정 충돌체와 함께 생성되고, `world.nav` 격자에 장애물로 등록됩니다. `NavGrid`는 1m
격자에서 BFS로 경로를 찾고, 문이 열리면 `open()`으로 격자를 갱신합니다. 좀비와 생존자는 이
격자 경로를 따라 이동하므로 벽을 통과하지 않습니다.

주요 좌표·오브젝트:

| 이름 | 역할 |
| --- | --- |
| `world.spawn` | 플레이어 시작점 (정문 쪽) |
| `world.hidingSpots[0..4]` | 사물함·실험대·서가·커튼·콘솔 은신처 |
| `world.speakers[0..2]` | 정문·체육관·도서실 스피커 |
| `world.paConsole` | 방송실 콘솔 위치 |
| `world.helipad` | 헬기 탑승 판정 중심 |
| `world.setHeliVisible()` | 5명 구출 후 헬기 등장 |

### 5.2 플레이어와 전투

`player.ts`는 스타터의 1인칭 컨트롤러로, 가속·감속·코요테 타임·점프 버퍼·대시를 처리합니다.
직업 수치는 `Game.applyRoleStats()`가 `ROLE_BY_ID[role].stats`로 덮어씁니다.

전투 수치:

| 무기 | 피해 | 사거리/판정 | 비고 |
| --- | --- | --- | --- |
| 야구 방망이 | 34 (강화 48) | 2.75m, cos 0.45 | 소음 없음, 0.55초 쿨다운 |
| 9mm 권총 | 55 | 30m, cos 0.09 | 0.42초 쿨다운, 14초간 좀비 유인 |
| 좀비 공격 | 10 | 1.55m | 1.25초 간격, 체력 0이면 사망 |
| 좀비 체력 | 70 | — | 방망이 3대 또는 권총 2발 |

`zombieInAim()`은 거리·각도·`physics.lineOfSight()`를 모두 통과한 가장 가까운 좀비를 고릅니다.
좀비는 `wander → chase → attack` 상태를 가지며, 플레이어 시야(14m) 또는 소음(34m)을 감지하면
추격합니다. 화염 포션은 9m 이내 좀비를 8초간 `flee`로 만들고, 연막은 플레이어 시야와 좀비 감지를
동시에 차단합니다.

### 5.3 파밍

`spawnPickups()`가 교실·복도·과학실에 아이템을 배치합니다. 1.35m 이내로 접근하면 자동 획득합니다.

| 아이템 | 효과 |
| --- | --- |
| 권총 | `hasPistol = true`, 탄약 6발 지급 |
| 탄약 | 8발 추가 |
| 구급상자 | 체력 35 회복 |
| 화염 재료 / 연막 재료 | 과학부 포션 재료 +1 |
| 강화 배트 | 방망이 피해 48로 강화 |

과학부는 재료 2개를 Q로 소비해 해당 포션 1개를 만들고, 1/2 키로 투척합니다. 다른 직업은
재료를 모을 수는 있지만 포션을 제작하지는 않습니다.

### 5.4 직업

| ID | 이름 | 이동/점프 | 대시 | 능력 |
| --- | --- | --- | --- | --- |
| `basketball` | 농구부 | 7.2 / 11.2 / 13.2 | 20 × 0.16초, 0.9초 | Q 고공 점프 |
| `track` | 육상부 | 8.2 / 13.0 / 10.8 | 27 × 0.22초, 0.6초 | Q 전력 질주 |
| `medical` | 의료부 | 7.0 / 10.6 / 10.4 | 21 × 0.16초, 0.9초 | Q 30초마다 25 회복 |
| `science` | 과학부 | 7.0 / 10.8 / 10.5 | 21 × 0.16초, 0.9초 | Q 포션 제작 |
| `broadcast` | 방송부 | 7.0 / 10.6 / 10.4 | 21 × 0.16초, 0.9초 | 방송실 스피커 1·2·3 |

새 직업은 `roles.ts`의 `Role` 유니온과 `ROLES` 배열에 추가하고, `game.ts`의 `useAbility()`에
분기를 추가하면 됩니다. UI 카드 목록(`ui.ts`)과 저장 데이터 검증도 함께 갱신하세요.

### 5.5 생존자 구출과 감염자

생존자 5명은 각각 이름·방 이름·은신 오브젝트를 가집니다. 2.8m 이내에서 E를 누르면 구출되고,
구출된 생존자는 플레이어를 따라다니며 22m 이상 떨어지면 텔레포트로 복구됩니다. 5명 구출 시
`radioCall()`이 헬기를 등장시키고 생존자들을 헬기장 좌석에 배치합니다.

매 런 시작 시 `Math.floor(Math.random() * 5)`로 감염자 1명이 지정됩니다. 감염자는 22~32초마다
기침 대사를 하고, 헬기 도착 후 2.6m 이내에서 E로 검문하면 검은 핏줄이 드러나며 +1000점을
받습니다. 검문하지 않아도 엔딩은 진행되지만, 결과 화면의 식별 보너스와 별 1개를 잃습니다.

### 5.6 헬기 선택과 엔딩

`openEvac()`은 방송 패널을 닫고 탑승 패널을 엽니다. 두 선택지가 있습니다.

| 선택 | 결과 | 점수 보너스 |
| --- | --- | --- |
| 투표로 4명 남기고 탑승 | 생존자 5명 + 수색대 3명 탑승, 4명이 계단 방어 | `2000 + 체력×10 + 식별 1000` |
| 내가 남아 시간을 벌기 | 생존자 5명 + 동료 3명 탑승, 플레이어 희생 | 위와 같음 + 희생 1500 |

두 경우 모두 `hud.cinematic()`이 감염자 발각 → 추락 → 워터파크 추락 → `CHAPTER 2` 예고를
순서대로 보여주고, `finish()`가 결과 화면으로 전환합니다. `finalize()`는 `RunState`에 점수,
제압 수, 구출 수, 별을 기록하고 `hooks.end()`로 UI에 전달합니다.

점수 공식:

```
점수 = 제압 수 × 100
     + 구출 수 × 500
     + (무전 수신 시 +500)
     + (감염자 검문 시 +1000)
     + 2000 + 체력 × 10 + (검문 시 1000) + (희생 시 1500)
```

별은 기본 1개, 체력 50 이상 +1, 감염자 검문 +1로 최대 3개입니다.

### 5.7 HUD·연출·오디오

`hud.ts`는 DOM 기반 HUD로 체력·탄약·무기·제압·구출·포션·방송 패널·탑승 패널·시네마틱을
담당합니다. `ui.ts`는 그 바깥의 타이틀·직업 카드·설정·결과·순위표를 담당하며, 모든 문자열은
`src/i18n/ko.json`을 거칩니다.

오디오는 `engine/audio.ts`가 WebAudio 버스 2개(음악/효과음)를 관리합니다. 녹음 파일이 있으면
`startMusic(url)`이 BGM을 루프 재생하고, 파일이 없으면 합성 톤으로 폴백합니다. 발소리·피격·
대시 같은 짧은 효과음은 녹음 파일이 없을 때 합성음으로 대체됩니다.

## 6. 리더보드

### 6.1 구성

- 클라이언트: `src/leaderboard.js` (`createLeaderboardClient`)

- 서버: `server/index.mjs` + `server/leaderboard/*`

- DB: `game_lb_players`, `game_lb_boards`, `game_lb_runs`, `game_lb_best`, `game_lb_rate_limits`

- 보드 정의: `server/leaderboard/migrations/004_chapter1_board.sql`
(`production` / `chapter1-score` / `v1` / 내림차순 / 0~~1,000,000점 / 1초~~30분)

- 클라이언트 설정: `src/main.ts`의 `createLeaderboardClient({ identity: 'guest', boardId: 'chapter1-score', rulesVersion: 'v1' })`

게스트는 `ensureGuest(displayName)`으로 서버 발급 토큰을 받아 localStorage에 보관합니다.
`beginRun()`은 런 티켓을 발급하고, `submitRun(ticket, score, durationMs)`은 정산 시 한 번만
제출합니다. 실패하면 `retryRun(ticket)`으로 같은 페이로드를 재시도합니다. 네트워크 오류가 나도
로컬 게임과 로컬 기록은 계속 동작하며, 온라인 순위를 로컬 기록으로 대체하지 않습니다.

### 6.2 API

| 메서드 | 경로 | 용도 |
| --- | --- | --- |
| GET | `/api/health` | 컨테이너 시작 헬스 (DB 미접근) |
| GET | `/api/leaderboards/v1/health` | DB·스키마·보드 준비 상태 |
| POST | `/api/leaderboards/v1/guests` | 게스트 생성 |
| GET | `/api/leaderboards/v1/boards/chapter1-score` | 상위 순위 |
| POST | `/api/leaderboards/v1/boards/chapter1-score/runs` | 런 시작 |
| PUT | `/api/leaderboards/v1/runs/:id` | 점수 제출 |

### 6.3 마이그레이션

```bash
npm --prefix server install
npm --prefix server run db:migrate:leaderboard
```

`DATABASE_URL`은 Manus 관리형 데이터베이스가 런타임에 주입합니다. 마이그레이션은 파일명과
해시를 `game_lb_schema_migrations`에 기록하므로 이미 적용된 파일을 수정하면 실패합니다.
점수 규칙을 바꿀 때는 기존 보드를 고치지 말고 새 보드 ID와 새 rules 버전을 추가하세요.

## 7. 에셋 파이프라인

게임은 다음 키를 사용합니다.

| 키 | 파일 | 용도 |
| --- | --- | --- |
| `assets/models/infected-student-walk.glb` | 리깅 좀비 | 걷기 애니메이션 |
| `assets/models/infected-student.glb` | 폴백 좀비 | 리깅 파일 실패 시 |
| `assets/models/survivor-student-idle.glb` | 리깅 생존자 | 대기 애니메이션 |
| `assets/models/survivor-student.glb` | 폴백 생존자 | 리깅 파일 실패 시 |
| `assets/audio/*.mp3` | BGM·효과음 9종 | 녹음 사운드 |

관리형 빌드에서는 `assets.lock.json`의 `/manus-storage/...` 경로를 사용하고, 에셋 바이트는
Git이 아니라 Manus 스토리지에 있습니다. `scripts/manus-game-assets/restore.mjs`가 개발·빌드
전에 필요한 바이트를 복원합니다. 독립 빌드에서는 `scripts/export-standalone.mjs`가 같은
파일을 `public/assets/`로 복사하고 `asset-url.ts`가 상대 경로로 바꿉니다.

모델이 없거나 로드에 실패하면 `actors.ts`의 `buildPrimitive()`가 사람 형태의 박스 모델을
만들어 게임이 멈추지 않습니다. 오디오도 마찬가지로 실패하면 합성음으로 폴백합니다.

## 8. 빌드와 배포

### Manus 관리형 배포

`webdev.config`는 다음을 사용합니다.

```json
{
  "build": { "command": "npx --yes pnpm@10.18.0 install --frozen-lockfile && npx --yes pnpm@10.18.0 build", "outputDirectory": "dist" },
  "deploy": { "dockerfilePath": "server/Dockerfile", "healthPath": "/api/health" },
  "routes": [
    { "path": "/api/*", "target": "server" },
    { "path": "/*", "target": "static" }
  ]
}
```

`pnpm build`는 `scripts/manus-game-sharing/build.mjs`를 통해 `game-sharing.json`의 제목·설명·
OG·파비콘을 `dist/index.html`에 주입합니다. 공유 이미지는 `assets/share/`의 PNG를 사용합니다.

### 일반 정적 호스팅

```bash
pnpm build:standalone
# dist-standalone/ 내용을 그대로 업로드
```

서버가 없으므로 `/api/*` 요청은 404가 되고, 게임은 오프라인 리더보드로 동작합니다.

### 백엔드만 Docker로

```bash
docker build -f server/Dockerfile -t schoolout-api .
docker run -p 3000:3000 -e DATABASE_URL="mysql://..." schoolout-api
```

정적 프론트와 함께 배포할 때는 `/api/*`를 이 컨테이너로, 나머지를 정적 파일로 라우팅하세요.

## 9. 확장 가이드

### 새 직업 추가

1. `src/game/roles.ts`의 `Role` 유니온과 `ROLES` 배열에 ID·이름·능력·수치를 추가합니다.

1. `src/game/game.ts`의 `applyRoleStats()`와 `useAbility()`에 분기를 추가합니다.

1. `src/ui/ui.ts`의 직업 카드 목록에 버튼을 추가합니다.

1. 필요하면 `src/engine/save.ts`의 역할 검증과 `tests/i18n.test.ts`의 키 일치를 확인합니다.

### 새 무기 추가

1. `Pickup['kind']`에 새 종류를 추가하고 `spawnPickups()`에 배치합니다.

1. `collect()`에서 해금·탄약 지급을 처리합니다.

1. `attack()`과 `viewmodel.ts`에 피해·사거리·모델·반동을 추가합니다.

1. HUD의 `weapon` 표시를 갱신합니다.

### 새 챕터 추가

챕터 2(워터파크)는 별도 `WaterparkWorld`와 `Chapter2Game`을 만들고, `main.ts`에서 챕터 1
결과(`run.phase === 'won'`)를 받아 전환하면 됩니다. `Game`은 `Mode`와 `RunState`만 공유하므로
챕터별로 독립 구현하는 편이 안전합니다. 엔딩 시네마틱의 마지막 줄을 챕터 2 시작 조건으로
사용하세요.

## 10. 검증 결과

| 검증 | 결과 |
| --- | --- |
| `npx tsc --noEmit` | 통과 |
| `npx vitest run` | 10개 파일, 67개 테스트 통과 |
| `pnpm build` | 성공, 공유 OG 포함 |
| `pnpm build:standalone` | 성공, 모델·오디오 포함 22MB |
| 서버 `/api/health` | 200 `{status:'ok'}` |
| 서버 `/api/leaderboards/v1/health` | 200 `schemaVersion:2`, `protocolVersion:1` |
| 보드 조회 | `chapter1-score` v1, 빈 순위표 응답 |

브라우저 WebGL 실제 플레이는 체크포인트 Preview에서 사용자가 확인해야 합니다. 자동 브라우저
검증은 프로젝트 규칙상 사용자 요청 없이 실행하지 않았습니다.

## 11. 알려진 한계

- 싱글 플레이 프로토타입입니다. 수색대 12명과 투표는 서버 멀티플레이가 아니라 내러티브·선택
시스템으로 구현되어 있습니다.

- 모바일 터치에는 점프·대시만 있고 상호작용(E) 버튼이 없어, 모바일에서는 수색·탑승이 어렵습니다.

- 챕터 2(워터파크)는 예고만 있고 플레이 가능한 맵은 없습니다.

- 좀비 모델의 리깅·방향은 생성된 GLB 기준이며, 교체 시 `actors.ts`의 회전 보정이 필요할 수 있습니다.

- `scripts/smoke.mjs`는 스타터의 코어 수집 게임 기준이라 새 챕터와 맞지 않습니다.

- 온라인 순위는 클라이언트가 보고한 점수 기반의 캐주얼 순위이며, 서버 검증 리플레이는 없습니다.

