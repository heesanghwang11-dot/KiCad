# 학교 탈출: 감염 경보 — Chapter 1

봉쇄된 한국어 고등학교를 배경으로 한 1인칭 3D 좀비 생존 프로토타입입니다. Three.js + Rapier로
만들었고, 브라우저에서 바로 플레이합니다. 학교에 퍼진 감염 학생을 제압하고, 사물함·실험대·서가·
커튼·방송 콘솔 아래에 숨은 생존자 5명을 구출한 뒤, 8석 헬기에서 누가 남을지 결정하세요.

## 빠른 시작

```bash
pnpm install          # Node 22+, pnpm 10
pnpm dev              # http://localhost:5173
pnpm test             # 67 unit tests
pnpm build            # managed Manus build (shared OG/favicon included)
pnpm build:standalone # self-contained static site in dist-standalone/
```

`pnpm build:standalone`은 모델·오디오를 `public/assets/`로 복사한 뒤 `VITE_LOCAL_ASSETS=true`로
빌드합니다. 결과물 `dist-standalone/`은 Manus 스토리지 없이 어떤 정적 호스트에도 올릴 수 있습니다.
(빌드 후 임시 복사본은 자동 정리됩니다.)

## 조작

| 입력 | 동작 |
| --- | --- |
| WASD / 마우스 | 이동 / 시점 |
| Shift | 질주 |
| Space | 점프 |
| E | 상호작용 — 수색, 검문, 방송 콘솔, 헬기 탑승 |
| 마우스 좌클릭 | 공격 |
| V | 방망이 / 권총 교체 |
| F 또는 J | 대시 |
| Q | 직업 능력 |
| T | 손전등 |
| 1 / 2 | 화염 포션 / 연막 포션 (과학부) |
| 1 / 2 / 3 (방송실) | 스피커 선택 |
| Esc | 일시정지 |

모바일에서는 좌측 조이스틱, 화면 드래그 시점, 점프·대시 버튼을 사용합니다.

## 직업

| 직업 | 능력 |
| --- | --- |
| 농구부 | 높은 점프(13.2), 단상·사물함 위 은신 |
| 육상부 | 빠른 이동(8.2), 긴 대시(27 × 0.22초) |
| 의료부 | Q로 30초마다 체력 25 회복 |
| 과학부 | 재료 2개로 포션 제작, 화염(좀비 도주)·연막(시야 차단) |
| 방송부 | 방송실에서 1·2·3번 스피커로 20초간 좀비 유인 |

## 문서

전체 코드 구조, 게임 규칙, 리더보드 API, 에셋 파이프라인, 확장 방법은 [CODE.md](CODE.md)를
참고하세요. 승인된 기획 범위는 [plan.md](plan.md), 진행 증거는 [TODO.md](TODO.md)에 있습니다.

## 크레딧

폰트: ManusCC0 / ManusCC0 Sans CJK SC (CC0 1.0). 라이브러리: three.js (MIT), Rapier (Apache-2.0),
Vite, TypeScript, Vitest.
