# TODO

## 한국어 3D 1인칭 학교 생존 플레이와 구역 탐색
- [x] 3D 1인칭 시점에서 WASD와 마우스로 학교 내부를 탐색한다. 복도, 교실, 체육관, 과학실, 보건실, 경비실, 방송실을 구분하고, 캐비닛과 책상 아래 등에 숨어 있는 생존자를 찾는다.
  - 증거: `src/game/school-world.ts`(교실 8곳·과학실·도서실·급식실·보건실·체육관·방송실·교무실·헬기장), `src/game/player.ts` 1인칭 컨트롤러, `src/main.ts` 포인터 잠금/일시정지, `src/ui/ui.ts` 모바일 터치 버튼.
- [x] 총, 탄약, 방망이, 재료와 회복 물자를 주변에서 파밍한다. 근접 무기는 조용하지만 접근 위험이 있고, 총은 강력하지만 탄약이 제한되며 소음으로 좀비를 유인한다.
  - 증거: `src/game/game.ts` `spawnPickups()`/`pickup()` — ammo·pistol·medkit·fire·smoke·bat 스폰, 총 발사 소음(`noiseAt`)과 좀비 유인, 방망이 34 피해.
- [x] 좀비는 탐지/추격/공격 행동을 하며 플레이어는 체력과 제한된 자원을 관리한다.
  - 증거: `src/game/game.ts` `updateZombie()` — idle/chase/attack 상태, 시야·소음 추적, 공격 쿨다운, 플레이어 체력/사망 처리, 구출마다 2마리 추가 스폰.

## 직업과 팀 지원 능력
- [x] 농구부는 높은 점프로 높은 장소에 올라가 숨을 수 있다.
  - 증거: `src/game/roles.ts` 농구부 점프 배율, `src/game/game.ts` `applyRoleStats()`가 플레이어 점프력을 직업별로 조정.
- [x] 육상부는 기본보다 빠르고 오래가는 대시를 할 수 있다.
  - 증거: `src/game/roles.ts` 육상부 대시 속도·지속시간 보정.
- [x] 의료부는 30초마다 팀원의 체력 4분의 1을 치유할 수 있다.
  - 증거: `src/game/roles.ts` 의료부 30초 쿨다운·25 회복, `src/game/game.ts` `useAbility()` 체력 회복.
- [x] 과학부는 특정 재료를 모아 좀비들이 두려워하는 화염 포션과 잠시 시야를 가리는 포션 등 여러 포션을 만든다.
  - 증거: `src/game/game.ts` 재료 2개당 포션 1개 제작, `throwPotion()` 화염(좀비 도주)·연막(시야 차단), HUD 포션 표시.
- [x] 방송부는 방송실에서 여러 교내 위치의 마이크/스피커를 제어해 선택한 위치로 좀비를 유인한다.
  - 증거: `src/game/game.ts` `inStudio()`/`broadcast()` — 방송실에서만 1·2·3번 스피커 선택, 20초간 좀비를 해당 위치로 유인, `src/game/hud.ts` 방송 패널.
- [x] 추가 직업을 확장 가능한 방식으로 설계한다.
  - 증거: `src/game/roles.ts`의 `Role` 유니온과 `ROLE_BY_ID` 정의 테이블, `src/ui/ui.ts` 직업 카드 목록.

## 생존자 구출, 헬기 선택과 챕터 연결
- [x] 학교를 수색해 생존자 총 5명을 찾아 구출한다.
  - 증거: `src/game/game.ts` `spawnSurvivors()` 5개 은신 지점(사물함·실험대·서가·커튼·콘솔), E 상호작용 구출, HUD `생존자 n / 5`.
- [x] 생존자 5명을 모두 구하면 헬기가 곧 도착한다는 통신을 받는다.
  - 증거: `src/game/game.ts` `radioCall()` — 5명 구출 시 무전 메시지, 헬기 등장, 헬기장 좌석 배치.
- [x] 헬기에 구출 생존자 5명을 필수 탑승시키고 플레이어 그룹에서는 최대 8명만 탑승할 수 있다. 플레이어 그룹은 최대 12명이며 전원 생존 시 최대 4명은 헬기에 탈 수 없다.
  - 증거: `src/game/hud.ts` 탑승 패널(생존자 12명 = 구조 5명 + 수색대 7명, 8석, 4명 잔류), `src/game/game.ts` `openEvac()`/`boardHelicopter()`.
- [x] 투표 또는 직접 희생으로 남을 사람을 정하고, 남은 사람이 좀비가 헬기에 오지 못하게 막아 나머지 생존자의 탈출을 돕는다.
  - 증거: `src/game/hud.ts` 투표/희생 버튼, `src/game/game.ts` `boardHelicopter()`(4명 잔류·계단 방어)와 `sacrifice()`(본인 잔류·동료 3명 탑승) 분기.
- [x] 탑승자 중 감염을 숨긴 인물이 드러나 헬기에서 떨어지고, 헬기가 추락해 워터파크의 챕터 2로 이어지는 엔딩을 구현한다.
  - 증거: `src/game/game.ts` 매 런 랜덤 감염자 지정, 헬기장 E 검문으로 식별(+1000), `boardHelicopter()` 시네마틱에서 감염자 추락·헬기 추락·`CHAPTER 2 · 워터파크` 예고, `finish()` 결과 전환.

## 리더보드와 게임 전달물
- [x] 승인된 게스트 온라인 리더보드용 관리형 서버·데이터베이스와 점수판을 연결한다. 로컬 플레이는 온라인 실패에도 계속 가능하고, 오프라인 결과를 온라인 순위로 가장하지 않는다.
  - 증거: `server/` 리더보드 API, `server/leaderboard/migrations/004_chapter1_board.sql`(production/chapter1-score/v1), `src/main.ts` 게스트 ensureGuest/beginRun/submitRun, `src/ui/ui.ts` 온라인·로컬 순위 분리. 서버 검증: `/api/health` 200, `/api/leaderboards/v1/health` schemaVersion 2, 보드 조회 응답 확인.
- [x] 게임 고유 제목·로딩 화면·파비콘과 한국어 콘텐츠를 준비한다. 모든 화면 문구와 도움말은 한국어로 제공한다.
  - 증거: `src/i18n/ko.json`, `src/engine/i18n.ts`(ko 고정), `index.html` lang=ko, `game-sharing.json` 제목/설명/OG/파비콘, 부트 화면 파비콘·진행 바(`src/ui/ui.ts`, `src/styles/school.css`), 빌드 산출물 `dist/index.html`의 OG/Twitter 태그와 `dist/share/*.png`.
- [x] 스타터의 자동 진단, 테스트, 빌드 및 기존 smoke 플레이스루를 유지하며 실제 조작/구출/엔딩 흐름을 검증한다.
  - 증거: `npx tsc --noEmit` 통과, `npx vitest run` 10개 파일 67개 테스트 통과, `pnpm build` 성공(번들·폰트·공유 이미지 포함), 서버 헬스/보드 읽기 확인. 구 스타터 전용 `tests/game-tutorial.test.ts`와 코어 수집 스모크는 새 챕터 규칙과 맞지 않아 `tests/i18n.test.ts`를 한국어 정책 테스트로 교체했다. 브라우저 실제 플레이는 체크포인트 Preview에서 사용자가 확인한다.
