# DB 표와 API 형식 초안 v0.3

2026-12-24, PM 우석민. 요구사항 BASE-1의 초안이다. 팀 확인 전이고, 기획서에 없어서 새로 정한 것은 `[제안]`이라고 적었다.

- 표 정의: 코드 레포의 `backend/src/main/resources/db/migration/V1__init.sql` (표 21개)
- DB는 MySQL 8.4를 쓴다. 아래 확인은 8.0에서 했고, 8.4에서는 아직 안 해 봤다.
- 확인한 것: MySQL 8.0에 표를 만들고 실제 부품 315개(파는 부품 55개, 그래픽카드 220개, 가진 부품용 40개)와 가격을 넣어 봤다. 개수가 모두 맞다. 그 뒤 가진 부품용은 52개로 늘었다(12/24).
- 가짜 응답: 기본, 예산 부족, 품절, 공유용, 영상 편집, 가벼운 게임, 덜 고른 견적, 불가 견적을 만들었다(12/24). 업그레이드는 추천 규칙을 확인한 뒤에 만든다.
- v0.2에서 바뀐 것(12/23): 03 요구사항과 맞춰 보고 업그레이드 추천(R8, 3-2), 읽기 실패 안내(R9, 3-9), 공유 견적의 품절 대체품(R14, 3-3)을 넣었다. 예시의 부품 번호와 가격을 12/23 값으로 고쳤다.
- v0.3에서 바뀐 것(12/24): 05 v0.6, 06 v0.3, 07 v0.3과 맞췄다. 그래픽카드 두께와 쿨러 폭 검사, 구형 그래픽카드 길이, 업그레이드 예산, 함께 나온 견적, 대체품 규칙, 케이스 치수 범위를 넣었다.
- 12/28에 바뀐 것: 로컬 AI는 시스템 램에서 8GB를 뺀다(3-3). 영상 편집은 램과 그래픽카드 메모리가 둘 다 모자라면 버거움이다(3-3). 다른 용도 확인은 예상 성능만 보여 준다(3-7). 저장장치는 두 개일 수 있고, 해결 부품에 `added`를 더했다(3-5).

누가 어디를 보면 되나:

| 누구 | 볼 곳 |
|---|---|
| 연익 (화면) | 3-2 견적 만들기, 3-3 견적 읽기, 3-4 부품 바꾸기, 3-10 공유와 구매 |
| 하윤 (3D) | 3-5 간섭 확인 |
| 종민 (AI·데이터) | 3-6 AI 설명, 3-9 스크린샷 읽기 |
| 서연 (DB·가격) | 2절 표와 `V1__init.sql` |

## 1. 먼저 볼 결정 5개

| 결정 | 이유 |
|---|---|
| **공유하면 사본을 만든다** `[제안]` | 공유한 뒤 원래 견적을 고쳐도 받은 사람이 보는 견적은 바뀌지 않는다. 사본은 읽기 전용이고, 공유한 날 가격을 같이 저장해 "N만 원 올랐어요"를 계산한다. "이 견적으로 시작하기"도 같은 방법으로 사본을 만든다. |
| **부품을 바꿀 때마다 번호(revision)를 올린다** `[제안]` | 간섭 확인 기록에 그때 번호를 적는다. 견적 번호와 다르면 구매가 닫힌다. "부품을 바꾸면 다시 확인"(정책 ②)을 이 비교 하나로 지킨다. |
| **그래픽카드는 칩셋 표와 제품 표로 나눈다** | 성능과 전력은 칩셋마다, 치수와 가격은 제품마다 다르다. |
| **판정 기준 숫자는 DB가 아니라 코드 한 파일에 둔다** `[제안]` | ×1.3, 5mm, 등급별 기본값 표 같은 규칙은 바뀐 기록이 남아야 하고, 테스트와 같이 고쳐야 한다. |
| **로그인이 없으니 견적 주소가 곧 열쇠다** `[제안]` | 주소는 짐작할 수 없는 10글자다. 편집 중인 주소를 남에게 주면 그 사람도 고칠 수 있으므로, 화면에서는 공유 버튼으로만 주소를 복사하게 한다. |

## 2. 표

| 묶음 | 표 | 담는 것 |
|---|---|---|
| 부품 | `part` | 모든 부품의 공통 값. 이름, 종류, 다나와 상품번호, 파는 부품인지 |
| | `cpu_spec` `board_spec` `ram_spec` `storage_spec` `psu_spec` `cooler_spec` `case_spec` `gpu_spec` | 종류마다 다른 규격과 치수 |
| | `gpu_chipset` | 칩셋 등급, 메모리, 공식 전력 |
| 가격 | `part_price` | 부품마다 하루 한 줄 |
| | `mall_offer` | "부품만 사기"에서 보여 줄 쇼핑몰별 가격(최신 것만) |
| | `collect_run` | 수집을 돌린 기록과 실패 수 |
| 프레임 | `bench_game` `gpu_fps` `cpu_fps` | 기준 게임 6줄, 칩셋별 평균, CPU별 최대 |
| 견적 | `build` `build_item` | 견적과 그 안의 부품 |
| | `check_run` | 간섭 확인을 누른 기록과 걸린 항목 |
| | `ai_explanation` | AI 설명과 사실 대조 결과 |
| | `purchase_demo` | 구매 시연 기록 |

헷갈리기 쉬운 것:

- **모르는 값은 0이 아니라 빈칸(NULL)이다.** 0으로 넣으면 "여유 0mm"로 판정된다. 값이 없어 검사를 못 하면 `DATA_MISSING` 주의를 낸다 `[제안]`.
- **낱개로 사는 램은 `pack_qty`가 2다.** 다나와 가격은 1개 값이라 견적 금액은 `unit_price × pack_qty`다.
- **Lambda는 DB에 접속하지 않는다**(12/28 서연). 파는 부품 275개의 상품번호 목록을 S3 파일로 읽고, 결과와 수집 기록도 S3 파일로 남긴다. 백엔드가 그 파일을 읽어 DB에 넣는다. 날짜는 모두 한국 날짜다.
- **올린 스크린샷은 저장하지 않는다**(05 P16). 그래서 표가 없다.

## 3. API

주소는 모두 `/api`로 시작한다. `{code}`는 견적 주소 10글자다.

| # | 주소 | 하는 일 | 요구사항 |
|---|---|---|---|
| 1 | `POST /recommendations` | 용도와 예산으로 견적을 만든다 | REC-1~6 |
| 2 | `POST /builds` | 직접 고르기용 빈 견적을 만든다 | PICK-1 |
| 3 | `GET /builds/{code}` | 견적을 읽는다 | EST-1, SHARE-1 |
| 4 | `PUT /builds/{code}/items/{kind}` | 한 종류의 부품을 바꾼다 | PICK-1, PICK-2, VIEW-4 |
| 5 | `POST /builds/{code}/check` | 간섭을 확인하고 기록한다 | CHK-1~7, VIEW-2, VIEW-3 |
| 6 | `POST /builds/{code}/explanation` | AI 설명을 만든다 | AI-1, AI-2 |
| 7 | `GET /builds/{code}/performance` | 다른 용도로 쓰면 어떤지 본다 | EST-2 |
| 8 | `GET /parts` | 부품 목록을 본다 | PICK-1, PICK-2, OWN-3 |
| 9 | `GET /parts/{partId}/prices` | 가격 흐름을 본다 | PRICE-3 |
| 10 | `POST /owned-parts/read` | 스크린샷 2장에서 부품을 읽는다 | OWN-1~3 |
| 11 | `POST /builds/{code}/share` | 읽기 전용 사본을 만든다 | SHARE-1 |
| 12 | `POST /builds/{code}/copy` | 이 견적으로 새로 시작한다 | SHARE-1 |
| 13 | `POST /builds/{code}/purchases` | 구매 두 갈래를 시연한다 | BUY-1, BUY-2 |
| 14 | `GET /accuracy` | AI 정확도 화면(S9)에 보여 줄 지표 결과를 읽는다. 지표마다 값, 목표, 시험 개수, 측정 날짜가 있고 DB 표가 아니라 파일 하나에서 읽는다(12/24 확정) | EVAL-3 |

EVAL-1의 조건 100개 시험은 서버 안에서 같은 코드를 돌리므로 API가 필요 없다.

### 3-1. 정해진 글자

| 이름 | 값 |
|---|---|
| `kind` | `CPU` `BOARD` `RAM` `STORAGE` `PSU` `COOLER` `CASE` `GPU` |
| `verdict` | `PASS` 통과, `WARN` 주의, `FAIL` 불가 |
| `level` (성능) | `GOOD` 쾌적, `OK` 가능, `HARD` 버거움 |
| `purpose` | `GAME` `VIDEO` `LOCAL_AI` |
| `gameGroup` | `FPS` `BATTLE_ROYALE` `MMORPG` `AAA` `STRATEGY` `LIGHT`(가벼운 온라인 게임) |
| `resolution` | `FHD` `QHD` `UHD` |
| `variant` | `ENOUGH` 예산 안에서 목표 달성, `IN_BUDGET` 예산 안 최선, `MEET_GOAL` 목표 맞춤 |
| `step` (3D가 멈추는 곳) | `BOARD` `CPU` `RAM` `RADIATOR` `COOLER` `GPU` `PSU` `SIDE_PANEL` `POWER_ON` |

### 3-2. 견적 만들기: `POST /recommendations`

보내는 값. 용도에 따라 `game`, `video`, `localAi` 중 하나만 넣는다.

```json
{
  "purpose": "GAME",
  "budget": 3000000,
  "game": { "gameGroup": "AAA", "resolution": "QHD", "targetFps": 60, "rayTracing": false },
  "ownedItems": []
}
```

- 영상 편집: `"video": { "resolution": "UHD", "work": "COLOR" }` (`CUT` 또는 `COLOR`)
- 로컬 AI: `"localAi": { "runsLocally": true, "task": "CODING" }` (`CHAT` `CODING` `ADVANCED` `IMAGE`). `runsLocally`가 `false`면 견적을 만들지 않고 `BAD_INPUT`과 "서비스만 쓰면 PC 성능과 거의 상관없어요. 다른 용도를 골라 주세요"가 온다 `[제안]`.
- 영상 편집의 `resolution`은 `FHD`와 `UHD`만 받는다. 영상 편집과 로컬 AI에 `ownedItems`를 넣으면 아직 `BAD_INPUT`이다. 업그레이드 규칙을 정하지 않았다.
- 레이 트레이싱은 `AAA`(최신 대작)에서만 묻는다. 다른 묶음은 `rayTracing`을 `false`로 보낸다(12/24 확정, PM).
- `LIGHT`를 고르면 해상도, 목표 프레임, 레이 트레이싱을 보내지 않는다.
- 가진 PC로 업그레이드할 때는 `ownedItems`에 4번의 부품 형식을 넣는다. 사용자가 모르는 부품은 `{ "kind": "PSU", "unknown": true }`로 보낸다. 스크린샷에 안 나오는 파워, 케이스, 쿨러는 바꿀 부품이 정해진 뒤 필요한 것만 묻는다(12/24 확정, PM). 저장장치는 보내지 않으면 쓰던 것을 그대로 쓰는 것으로 본다(12/24 확정, PM).

받는 값:

```json
{
  "result": "OK",
  "options": [ { "variant": "ENOUGH", "code": "k7Qm2XwP9a", "total": 2862730, "diffFromBudget": -137270, "upgrade": null } ],
  "minimumBudget": null
}
```

- 그래픽카드와 케이스는 간섭을 통과하는 짝 중 합계가 가장 싼 것으로 고른다(12/23 확정, PM). 판정에 필요한 값이 빈 제품은 자동 견적에 쓰지 않는다 `[제안]`.
- 예산이 모자라면 `options`에 `IN_BUDGET`과 `MEET_GOAL` 두 개가 온다. 예산 안 견적의 `level`이 이미 `GOOD`이면 그것 하나만 `ENOUGH`로 온다. 세 용도가 모두 같다(12/28 확정, PM).
- 영상 편집과 로컬 AI의 예산 안 견적은 표보다 높지 않은 부품 중에서 예상 성능이 좋은 것을 고른다. 영상 편집은 램을 한 단계 낮춘 조합도 비교하고, 예상 성능이 같으면 램을 낮추지 않은 쪽을 고른다(12/30 확정, PM). 그다음은 그래픽카드 메모리, 표에 있는 CPU, CPU 등급 순이고, 모두 같으면 싼 것을 고른다 `[제안]`. 표는 01 5-1에 있다.
- 화면은 고른 `code`로 3번을 부른다. 두 견적은 `siblingCode`로 서로를 가리킨다(06 E7 함께 나온 견적).
- 이 예산으로 만들 수 없으면 `result`가 `IMPOSSIBLE`, `options`가 `[]`이고 `minimumBudget`에 최소 금액이 온다.

업그레이드면 안마다 `upgrade`가 온다 `[제안]`. 새로 맞추는 견적이면 `null`이다.

```json
{
  "keep": ["CPU", "BOARD", "RAM", "STORAGE", "PSU", "COOLER", "CASE"],
  "replace": [
    { "kind": "GPU", "ownedName": "RTX 3060", "reason": "PERFORMANCE", "message": "목표 144프레임에 모자라요", "partId": 95, "name": "GIGABYTE 지포스 RTX 5060 WINDFORCE MAX OC D7 8GB 제이씨현", "amount": 668040, "alternatives": [] }
  ],
  "unknown": [],
  "uncertain": [ { "kind": "GPU", "message": "기준 근처라 확실하지 않아요" } ]
}
```

- `reason`: `PERFORMANCE` 목표를 못 넘음, `COMPATIBILITY` 다른 부품을 바꿔서 같이 바꿔야 함(예: CPU를 바꾸면 보드와 램), `NOT_OWNED` 내장 그래픽만 있어 그래픽카드를 새로 사야 함(`ownedName`은 `null`) `[제안]`
- 새 그래픽카드는 급 표에서 고른다. CPU는 지금 프레임이 목표와 급 표 CPU 프레임 중 낮은 쪽의 80%에 못 미칠 때만 급 표 CPU로 바꾼다(12/24 확정, PM·종민). 그래픽카드도 같은 기준으로 바꾼다(12/24 확정, PM). 급 표에 두 브랜드 부품이 있으면 프레임이 낮은 쪽과 비교한다(12/29 확정, PM).
- `total`과 예산 비교는 새로 사는 부품만 더한다.
- 고르는 순서는 바꾸는 부품이 적은 것, 주의가 적은 것, 싼 것이다(12/29 확정, PM).
- 견적은 하나로 주고, 주의가 하나 더 뜨는 대신 더 싼 메인보드와 같은 칩셋의 그래픽카드 제품은 `replace` 항목의 `alternatives`로 함께 보여 준다. 싼 것부터 3개까지다. 제조사 권장 파워에 못 미치는 것은 넣지 않는다(12/29 확정, PM).
- 구형 그래픽카드를 두고 케이스를 바꿀 때 맨 앞에 추천하는 케이스는 가장 긴 제품도 들어가는 것 중 가장 싼 것이고, 길이를 확인해야 하는 더 싼 케이스는 대체안으로 함께 보여 준다(12/24 확정, PM). 대체안은 `replace` 항목의 `alternatives`에 싼 순서로 3개까지 온다 `[제안]`. 대체안이 없으면 `[]`이다.

```json
{ "alternatives": [ { "partId": 51, "name": "잘만 N6 백사십 블랙", "amount": 36090, "priceDiff": -11410, "verdictAfter": "WARN", "message": "제품에 따라 안 들어갈 수 있어요. 그래픽카드 길이를 확인하세요" } ] }
```

- 가진 부품의 프레임이 추정값이고 바꿀지 정하는 기준의 25% 안이면 "기준 근처라 확실하지 않아요"라고 알린다. 추천은 그대로 하고, 실측값이면 알리지 않는다(12/29 확정, PM). 그 부품은 `uncertain`에 온다 `[제안]`. 바꾸는 부품도, 그대로 쓰는 부품도 올 수 있고 없으면 `[]`이다. `result`가 `NO_CHANGE`면 `upgrade`가 없으므로 응답 맨 바깥 `uncertain`에 같은 모양으로 온다.
- `unknown`에는 사용자가 모른다고 한 부품이 온다. 그 부품이 필요한 검사는 `DATA_MISSING` 주의가 된다.
- 업그레이드 예산은 선택이라 비우면 `budget`에 `null`을 보낸다. 80만 원 하한도 없다(05 P6, P25).
- 예산 안에 목표를 넘는 부품이 없으면 새 견적처럼 `IN_BUDGET`(예산 안에서 가장 나은 부품)과 `MEET_GOAL`(목표에 맞는 급 표 부품)이 온다. 예산 안에서 지금보다 나아지는 부품이 없으면 `MEET_GOAL`만 온다(12/24 확정, PM). 더 필요한 금액은 `diffFromBudget`이고, 예산을 비웠으면 `null`이다.
- 판정에 더 필요한 답이 있으면 `result`가 `NEED_INFO`, `options`가 `[]`이고 `questions`에 3-9의 `notices`와 같은 모양이 온다 `[제안]`. 화면은 그것만 묻고, 답을 `ownedItems`에 더해 다시 보낸다. "모름"으로 보낸 것은 다시 묻지 않는다.

```json
{
  "result": "NEED_INFO", "options": [], "minimumBudget": null,
  "questions": [
    { "code": "NOT_IN_SCREENSHOT", "kind": "PSU", "message": "파워는 스크린샷에 나오지 않아요. 알면 골라 주세요", "next": "PICK_PART" },
    { "code": "NOT_IN_SCREENSHOT", "kind": "CASE", "message": "케이스는 스크린샷에 나오지 않아요. 알면 골라 주세요", "next": "PICK_PART" }
  ]
}
```

| 묻는 것 | 언제 |
|---|---|
| 파워, 케이스 | 그래픽카드를 바꿀 때 |
| 쿨러 | CPU를 바꿀 때 |
| 그래픽카드 제품 | 그래픽카드는 두고 케이스를 바꿀 때. 구형 칩셋이면 묻지 않는다 |
| 보드 크기 | 보드는 두고 케이스를 바꿀 때 |
| 램 종류 | CPU나 보드를 바꾸는데 LGA1700이거나 소켓을 모를 때 |

- 바꿀 것이 없으면 `result`가 `NO_CHANGE`, `options`가 `[]`이다.
- 가진 부품에 프레임 값이 없으면 바꿀지 정할 수 없다. 이때 `result`는 `NO_PERFORMANCE_DATA`이고, 화면은 직접 고르기로 이어 준다. 호환 검사는 그대로 된다. 다만 레이 트레이싱을 켰는데 가진 그래픽카드가 지원하지 않으면(GTX, RX 500번대) 값이 없어도 바꿀 부품으로 추천한다. `reason`은 `PERFORMANCE`, `message`는 "레이 트레이싱을 지원하지 않는 그래픽카드예요"다.

### 3-3. 견적 읽기: `GET /builds/{code}`

2, 4, 12번도 같은 모양을 돌려준다. 부품 가격은 실제 수집 값이고, **프레임 숫자는 모양을 보여 주려고 넣은 가짜다.** 부품도 모양을 보여 주는 예라서 가장 싼 조합은 아니다.

```json
{
  "code": "k7Qm2XwP9a",
  "name": null,
  "revision": 1,
  "readOnly": false,
  "variant": "ENOUGH",
  "siblingCode": null,
  "otherBrand": { "brand": "AMD", "code": "m3Fq8ZsE1u", "total": 2925330, "level": "GOOD", "changed": false },
  "conditions": { "purpose": "GAME", "game": { "gameGroup": "AAA", "resolution": "QHD", "targetFps": 60, "rayTracing": false } },
  "budget": 3000000,
  "total": 2862730,
  "items": [
    { "kind": "CPU", "partId": 3, "name": "AMD 라이젠7 7800X3D 멀티팩", "quantity": 1, "owned": false, "assumed": false, "price": { "amount": 320060, "date": "2026-12-23", "stale": false, "trend": "NORMAL", "soldOut": false } },
    { "kind": "BOARD", "partId": 11, "name": "MSI PRO B650M-B", "quantity": 1, "owned": false, "assumed": false, "price": { "amount": 102080, "date": "2026-12-23", "stale": false, "trend": "NORMAL", "soldOut": false } },
    { "kind": "RAM", "partId": 21, "name": "Apacer DDR5-6000 CL38 NOX BLACK 32GB(16Gx2)", "quantity": 1, "owned": false, "assumed": false, "price": { "amount": 711550, "date": "2026-12-23", "stale": false, "trend": "NORMAL", "soldOut": false } },
    { "kind": "STORAGE", "partId": 27, "name": "ESSENCORE KLEVV CRAS C910G 1TB", "quantity": 1, "owned": false, "assumed": false, "price": { "amount": 210000, "date": "2026-12-23", "stale": false, "trend": "NORMAL", "soldOut": false } },
    { "kind": "PSU", "partId": 34, "name": "MSI MAG A650GLS 80PLUS골드 풀모듈러 ATX3.1", "quantity": 1, "owned": false, "assumed": false, "price": { "amount": 80080, "date": "2026-12-23", "stale": false, "trend": "NORMAL", "soldOut": false } },
    { "kind": "COOLER", "partId": 41, "name": "DEEPCOOL AG400 G2 블랙", "coolerType": "AIR", "quantity": 1, "owned": false, "assumed": false, "price": { "amount": 20510, "date": "2026-12-23", "stale": false, "trend": "NORMAL", "soldOut": false } },
    { "kind": "CASE", "partId": 47, "name": "darkFlash DMO21 블랙", "quantity": 1, "owned": false, "assumed": false, "price": { "amount": 19530, "date": "2026-12-23", "stale": false, "trend": "NORMAL", "soldOut": false } },
    { "kind": "GPU", "partId": 161, "name": "GAINWARD 지포스 RTX 5070 파이썬 III D7 12GB", "quantity": 1, "owned": false, "assumed": false, "price": { "amount": 1398920, "date": "2026-12-23", "stale": false, "trend": "NORMAL", "soldOut": false } }
  ],
  "verdict": "PASS",
  "issues": [],
  "performance": { "purpose": "GAME", "level": "GOOD", "target": 60, "value": 78, "unit": "fps", "gpuFps": 78, "cpuFps": 130, "bottleneck": "GPU", "estimated": true, "settings": "울트라, 프레임 생성 끔", "measuredOn": "2025-06-01", "notice": null },
  "upgrade": null,
  "explanation": null,
  "purchase": { "open": false, "reason": "NOT_CHECKED", "missing": [], "unchecked": [] },
  "shared": null
}
```

- `verdict`는 서버가 견적을 읽을 때마다 계산한다. 그래도 구매를 열려면 5번 간섭 확인을 눌러야 한다(05 P1, P2).
- **덜 고른 견적 (12/24 확정, PM)**: 부품 8종을 다 골라야 간섭 확인과 구매가 열린다. 가진 부품과 "모름"도 고른 것으로 친다. 덜 골랐으면 `purchase.reason`이 `INCOMPLETE`이고 `missing`에 빠진 종류가 온다. 예: `["GPU", "CASE"]`. `verdict`와 `issues`는 고른 부품끼리만 판정한 값이고, 판정할 짝이 없으면 `verdict`는 `null`이다. CPU나 그래픽카드가 없으면 `performance`도 `null`이다.
- `issues`는 3-5와 같은 모양이고, 견적을 읽을 때마다 새로 계산한다. 마지막 간섭 확인 때의 값이 아니라서 부품을 바꿔도 옛 이유가 남지 않는다.
- `conditions`는 3-2에서 보낸 용도별 입력값이다. 직접 고르기로 만든 견적이면 `null`이다. 이때 `variant`와 `budget`도 `null`이다.
- `upgrade`는 3-2와 같은 모양이다. 바꾼 이유는 견적을 만들 때 저장하고, 부품 이름과 가격은 읽을 때 지금 견적의 값으로 채운다 `[제안]`. 업그레이드가 아니면 `null`이다.
- 쿨러에만 `coolerType`이 붙는다. `AIR` 공랭, `LIQUID` 수랭이고, 모르면 `null`이다(12/24 연익 요청). 윗면 라디에이터 크기는 `LIQUID`일 때만 묻는다.
- `price.trend`는 `LOW` 싼 편, `NORMAL` 보통, `HIGH` 비싼 편이다(3-8과 같음).
- 목록에 없는 부품은 `partId`가 `null`이고 `customName`과 `customSpec`이 온다. 모르는 부품은 `unknown`이 `true`다. 두 경우 모두 `price`는 `null`이다. 다른 부품에는 이 칸들이 없다.

```json
[
  { "kind": "CASE", "partId": null, "name": null, "customName": "내 케이스", "customSpec": { "maxBoard": "ATX", "gpuMaxMm": 330, "coolerMaxMm": 165, "psuMaxMm": 180 }, "quantity": 1, "owned": true, "assumed": false, "price": null },
  { "kind": "PSU", "partId": null, "name": null, "unknown": true, "quantity": 1, "owned": true, "assumed": false, "price": null }
]
```

- `purchase.reason`: `INCOMPLETE` 부품이 모자람, `NOT_CHECKED` 아직 안 누름, `CHANGED` 누른 뒤 부품이 바뀜, `FAIL` 불가 있음, `SHARED` 공유용 사본, 열렸으면 `null`. 공유용 사본은 간섭 확인을 통과했어도 `open`이 `false`이고 `reason`은 항상 `SHARED`다. 화면은 "이 견적으로 시작하기"를 안내한다(12/29 확정, PM).
- `purchase.unchecked`에는 부품을 몰라 확인하지 못한 항목의 안내 문장이 온다. 예: `["파워 용량을 몰라 확인하지 못했어요"]`. 비어 있지 않으면 구매 직전에 한 번 더 보여 준다(12/23 확정, PM).
- `performance.notice`는 예상 성능을 낮추지 않고 알려만 주는 정해진 문구다. 게임은 아래 표에서 위부터 맞는 문구 하나가 온다. 영상 편집에서 10비트 4:2:2를 푸는 부품이 없으면 "카메라로 찍은 10비트 4:2:2 영상은 재생이 끊길 수 있어요"가 온다. 퀵싱크만 있고 RTX 50이 없으면 "카메라로 찍은 H.264 4:2:2 영상은 재생이 끊길 수 있어요"가 온다(05 P27). AI 설명이 숨겨져도 이 문구는 남는다(12/24 확정, PM). 없으면 `null`이다.
- 게임의 `performance.notice` (12/24 확정, PM):

| 언제 | 문구 |
|---|---|
| 프레임 자료가 없고, 목록의 어떤 조합도 목표에 못 닿음 | 자료가 없다는 문구 뒤에 "목록의 어떤 조합도 목표에 못 닿음"의 한계 문구를 이어서 보여 준다. "이 조건에서 잰 자료가 없어 예상 프레임을 보여 드리지 못해요. 이 게임은 지금 나온 부품으로 N프레임 정도가 한계예요. 프레임 생성을 지원하는 게임이면 켰을 때 화면에는 더 높게 나와요". 그 조건에 프레임 자료가 하나도 없어 N이 0이면 이어 붙이지 않는다(12/30 확정, PM) |
| 그래픽카드나 CPU의 프레임 자료가 없음 | "이 조건에서 잰 자료가 없어 예상 프레임을 보여 드리지 못해요". `level`과 숫자 칸은 `null`이고 `target`만 온다(12/28 확정, PM) |
| 목록의 어떤 조합도 목표에 못 닿음 | "이 게임은 지금 나온 부품으로 N프레임 정도가 한계예요. 프레임 생성을 지원하는 게임이면 켰을 때 화면에는 더 높게 나와요". N은 서버가 같은 게임, 옵션, 해상도에서 가장 높은 값으로 채운다 |
| `OK`나 `HARD`이고 `bottleneck`이 `CPU` | "CPU가 한계라 옵션을 낮춰도 크게 안 올라요. 프레임 생성을 지원하는 게임이면 켰을 때 화면에는 더 높게 나와요" |
| `OK` | "옵션을 조금 낮추거나 업스케일링을 켜면 목표에 닿을 만해요" |
| `HARD` | "옵션을 낮춰도 목표에 닿기 어려워요" |
| `GOOD` | `null` |

- 영상 편집의 `performance`는 숫자 칸이 모두 `null`이고 `requirements`가 붙는다 `[제안]`. 다른 용도에는 이 칸이 없다. 램과 그래픽카드 메모리가 모두 `ok`면 쾌적, 하나 모자라면 가능, 둘 다 모자라면 버거움이다(12/28 확정, PM). `DECODER`는 숫자가 없어 `ok`만 온다. 컷 편집은 `DECODER`가 `false`여도 예상 성능을 낮추지 않는다.

```json
[
  { "name": "RAM", "needed": 64, "actual": 64, "unit": "GB", "ok": true },
  { "name": "VRAM", "needed": 12, "actual": 12, "unit": "GB", "ok": true },
  { "name": "DECODER", "needed": null, "actual": null, "unit": null, "ok": true }
]
```

- `performance.fix`는 예상 성능을 올릴 그래픽카드 안내다 `[제안]`. 영상 편집과 로컬 AI에서 바꿀 것이 있을 때만 이 칸이 온다. `priceDiff`는 그래픽카드만 바꿀 때 더 드는 돈(원)이고, 권하는 그래픽카드 중 가장 싼 제품으로 계산한다. 3-7에는 오지 않는다.

```json
{ "message": "메모리 12GB 이상인 RTX 50 그래픽카드로 바꾸면 예상 성능이 올라가요", "priceDiff": 751480 }
```

- 영상 색보정에서 디코더가 없으면 `message`는 FHD가 "RTX 50 그래픽카드로 바꾸면 예상 성능이 올라가요", 4K가 "메모리 12GB 이상인 RTX 50 그래픽카드로 바꾸면 예상 성능이 올라가요"다. 버거움이어도 보여 준다(12/29 확정, PM). 로컬 AI는 "쾌적하려면 RTX 5060 Ti 16GB"처럼 온다.
- 로컬 AI의 `level`: 그래픽카드 메모리가 필요한 크기 이상이면 `GOOD`, 그래픽카드 메모리에 (시스템 램 − 8GB)를 더해 필요한 크기 이상이면 `OK`, 그래도 모자라면 `HARD`다. 8GB는 윈도우와 앱이 쓰는 몫이다(12/28 확정, PM).
- 가벼운 온라인 게임(`LIGHT`)은 프레임을 예측하지 않는다. `level`과 숫자 칸이 `null`이고 `notice`에 "가벼운 게임은 입문 등급으로 맞춰요"가 온다(05 P14).
- `performance.settings`와 `measuredOn`은 프레임을 잰 옵션과 날짜다. 그래픽카드와 CPU 중 낮은 쪽 값의 것이 온다 `[제안]`. 게임이 아니면 둘 다 `null`이다.
- `ramUpgrade`는 최상급 그래픽카드 게임 견적의 램이 32GB일 때만 온다. 예: `{ "totalGb": 64, "priceDiff": 1080000 }`. 화면은 "64GB로 올리면 +108만 원"으로 보여 준다. 아니면 `null`이다(12/28 확정, PM). 보급 견적에서 낮춘 램은 `BALANCE_RAM`의 `fixes`에 있는 `priceDiff`로 보여 준다.
- 게임 견적의 CPU와 그래픽카드는 급 표(01 5-1)에서 고른다(12/24 확정, PM). 표는 DB가 아니라 설정 파일로 둔다 `[제안]`.
- 게임의 `level` (12/23 확정, PM): 목표 이상이면 `GOOD`, 목표의 80% 이상이면 `OK`, 그보다 낮으면 `HARD`. `value`는 `gpuFps`와 `cpuFps` 중 낮은 쪽이고 이 값으로 정한다. 목표가 144면 115.2부터 `OK`다. 응답의 프레임은 소수점을 버린 값이고, 예상 성능은 버리기 전 값으로 정한다(12/24 확정, PM·종민).
- 게임은 엔비디아와 AMD 견적 중 `level`이 더 좋은 쪽을 앞에 두고, 같으면 싼 쪽을 앞에 둔다. 영상 편집과 로컬 AI는 엔비디아가 앞이다. 급 표에 AMD가 없으면 버튼을 숨긴다(12/24 확정, PM·종민). 다른 쪽 견적은 `otherBrand`의 `code`로 연다 `[제안]`. 부품을 바꿔도 버튼은 남고, 그래픽카드를 바꿔 두 견적의 브랜드가 같아지면 양쪽 모두 `null`이다(12/29 확정, PM). 다른 쪽이 없거나, 다른 쪽 그래픽카드의 브랜드를 모르거나, 공유용 견적이어도 `null`이다. `changed`가 `true`면 만든 뒤에 부품을 바꾼 견적이고, 화면은 총액 옆에 "부품을 바꾼 견적이에요"를 보여 준다. 가진 부품으로 바꾸면 총액이 줄어 더 싸 보일 수 있기 때문이다.
- `price.stale`이 `true`면 오늘 받은 가격이 아니다. 화면에 `date`를 보여 준다.
- 가진 부품(`owned: true`)은 `price`가 `null`이고 총액에서 빠진다.
- 공유용 사본은 `readOnly: true`이고 `shared`에 `{ "date": "2026-12-23", "total": 2862730, "checked": true }`가 온다. 지금 `total`과의 차이가 가격 변화이고, 1만 원보다 작으면 화면에 알리지 않는다(05 P5). `checked`는 공유한 부품으로 간섭 확인을 했는지다. 불가가 나온 견적도 `true`이고, 받은 사람에게 "불가"로 보인다(12/29 하윤·연익).
- 품절이면 `price.soldOut`이 `true`이고, 총액에는 마지막으로 받은 가격을 넣는다 `[제안]`. 그 부품에 아래 모양의 `substitute`가 붙는다. 같은 종류에서 견적 판정이 나빠지지 않는 가장 싼 부품이고, 그래픽카드는 같은 칩셋에서만 찾는다(05 P22). 없으면 `null`이고, 화면은 "대체품이 없어요. 다른 부품을 골라 주세요"와 부품 바꾸기 버튼을 보여 준다. 품절이 아닌 부품에는 이 칸이 없다.

```json
{ "partId": 186, "name": "갤럭시 GALAX 지포스 RTX 5070 BLACK OC D7 12GB", "amount": 1421200, "priceDiff": 22280, "verdictAfter": "PASS" }
```

### 3-4. 부품 바꾸기: `PUT /builds/{code}/items/{kind}`

그 종류의 부품을 통째로 바꾼다. 저장장치처럼 여러 개일 수 있어서 목록으로 보낸다. `[]`를 보내면 비운다.

```json
{ "items": [ { "partId": 181, "quantity": 1, "owned": false, "assumed": false } ] }
```

목록에 없는 부품은 `partId` 대신 이름과 치수를 넣는다. 키는 DB 칸 이름을 영어 낙타 표기로 쓴다. 케이스는 네 칸이 모두 필수이고 `gpuMaxMm` 100~600, `coolerMaxMm` 30~300, `psuMaxMm` 100~400을 벗어나면 받지 않는다(05 P23). 수랭을 쓸 때만 윗면 라디에이터 크기(`radTopFans`)도 묻고, 모르면 `null`로 보낸다.

```json
{ "items": [ { "customName": "내 케이스", "customSpec": { "maxBoard": "ATX", "gpuMaxMm": 330, "coolerMaxMm": 165, "psuMaxMm": 180 }, "quantity": 1, "owned": true } ] }
```

가진 부품을 모르면 `unknown`만 보낸다.

```json
{ "items": [ { "unknown": true, "owned": true } ] }
```

### 3-5. 간섭 확인: `POST /builds/{code}/check`

보내는 값은 없다. 부품 8종을 다 고르지 않았으면 `INCOMPLETE` 오류가 온다. 걸린 항목을 **한 번에 전부** 준다. 아래는 3-3 견적에서 그래픽카드만 338mm짜리로 바꾼 결과다.

```json
{
  "code": "k7Qm2XwP9a",
  "revision": 2,
  "verdict": "FAIL",
  "stopAt": "GPU",
  "issues": [
    {
      "check": "GPU_LENGTH", "verdict": "FAIL", "step": "GPU", "kinds": ["GPU", "CASE"],
      "actual": 338, "limit": 300, "over": 38, "unit": "mm",
      "message": "그래픽카드가 케이스보다 38mm 길어요",
      "fixes": [
        { "kind": "GPU", "partId": 161, "name": "GAINWARD 지포스 RTX 5070 파이썬 III D7 12GB", "priceDiff": -63160, "verdictAfter": "PASS", "added": false },
        { "kind": "CASE", "partId": 54, "name": "darkFlash DRX90 AERO MESH RGB 블랙", "priceDiff": 33990, "verdictAfter": "PASS", "added": false },
        { "kind": "CASE", "partId": 53, "name": "DAVEN D7 Mesh 세븐팬 블랙", "priceDiff": 27970, "verdictAfter": "WARN", "added": false }
      ]
    },
    {
      "check": "GPU_HEIGHT", "verdict": "WARN", "step": "SIDE_PANEL", "kinds": ["GPU", "CASE"],
      "actual": 175, "limit": 160, "over": 15, "unit": "mm",
      "message": "전원 케이블이 옆판에 눌릴 수 있어요. 케이블 자리까지 15mm 모자라요",
      "fixes": [
        { "kind": "GPU", "partId": 161, "name": "GAINWARD 지포스 RTX 5070 파이썬 III D7 12GB", "priceDiff": -63160, "verdictAfter": "PASS", "added": false },
        { "kind": "CASE", "partId": 54, "name": "darkFlash DRX90 AERO MESH RGB 블랙", "priceDiff": 33990, "verdictAfter": "PASS", "added": false }
      ]
    }
  ],
  "dimensions": {
    "GPU": { "lengthMm": 338, "thickMm": 50, "heightMm": 140, "shape": null, "color": null },
    "CASE": { "widthMm": 195, "heightMm": 387, "depthMm": 325, "gpuMaxMm": 300, "coolerMaxMm": 160, "psuMaxMm": 160, "shape": "TOWER", "frontType": "MESH", "color": "블랙" },
    "COOLER": { "type": "AIR", "widthMm": 125, "depthMm": 92, "heightMm": 154.5, "radFans": null, "shape": "SINGLE", "color": null },
    "RAM": { "sticks": 2, "heightMm": 32, "shape": "HEATSINK", "color": null },
    "PSU": { "lengthMm": 150 },
    "BOARD": { "formFactor": "M-ATX", "ramSlots": 2, "shape": null, "color": null }
  }
}
```

- 3D는 `dimensions`로 크기를 잡고 `stopAt`에서 멈춘 뒤 `issues`의 mm를 그대로 보여 준다. 화면에서 다시 계산하지 않는다.
- 3D 그림에 쓰려고 `shape`, `color`, `frontType`, `radFans`를 더 보낸다(12/31, #114). `shape`와 `color`는 판정에 쓰지 않는다. `radFans`는 수랭 라디에이터의 120mm 팬 수다. `shape`가 `null`이면 기본 모양, `color`가 `null`이면 블랙으로 그린다.

| 부품 | `shape` | `null`이면 |
|---|---|---|
| 케이스 | `TOWER` 기본 탑, `DUAL` 보드 뒤에 파워 칸이 따로 있는 넓은 케이스 | (늘 값이 있음) |
| 그래픽카드 | `GAMING` 회색 백플레이트 3팬, `AERO` 흰색 3팬 | 길이와 색으로 고름 |
| 메인보드 | `COVERED` 덮개와 방열판이 기판을 많이 가림 | 기본 보드 |
| 쿨러 (공랭만) | `SINGLE` 방열판 하나, `DUAL` 방열판 둘 | 싱글 |
| 램 | `BARE` 방열판 없음, `HEATSINK` 방열판, `RGB` 위에 조명 | 방열판 |

- 불가가 없으면 `stopAt`은 `null`이다. 주의만 있으면 멈추지 않고 끝에 보여 준다 `[제안]`.
- `verdictAfter`는 그 부품 하나만 바꿨을 때 견적 전체의 판정이다. 통과가 되는 것을 먼저, 그 안에서 싼 순서로 준다 `[제안]`.
- 해결 부품의 `added`가 `true`면 지금 것을 두고 하나 더 사는 것이다. 저장장치만 그렇다. 4번에는 지금 저장장치와 새 저장장치를 함께 보낸다. 보드에 M.2 슬롯이 남을 때만 준다 `[제안]`.
- 고칠 부품을 누르면 4번을 부르고 5번을 다시 부른다.
- 공유용 사본에서는 간섭 확인을 새로 기록하지 못하게 막는다. 받은 사람이 눌러 공유할 때의 결과가 바뀔 수 있기 때문이다(12/29 확정, PM). 이때 `READ_ONLY` 오류를 준다 `[제안]`.

검사에 걸리는 부품이 모두 `owned`면 그 검사는 하지 않는다. 이미 같이 쓰고 있는 조합이라서다. 새로 사는 부품이 하나라도 있으면 검사한다(12/24 확정, PM).

검사 이름:

| `check` | 걸리면 | 요구사항 |
|---|---|---|
| `SOCKET` `RAM_TYPE` `BOARD_SIZE` | 불가 | CHK-1 |
| `PSU_POWER` | 불가 | CHK-2 |
| `PSU_RECOMMENDED` | 주의 | CHK-2 |
| `PSU_CONNECTOR` | 주의 `[제안]` | CHK-2 |
| `COOLER_POWER` | 쿨러 등급이 CPU 발열보다 낮으면 불가, 1.1배 미만이면 주의 | CHK-3 |
| `GPU_LENGTH` `COOLER_HEIGHT` `PSU_LENGTH` | 넘으면 불가, 여유 5mm 미만 주의 | CHK-4 |
| `GPU_HEIGHT` | 주의. 그래픽카드 높이 + 35mm(16핀·8핀 같음)가 케이스 쿨러 최대 높이보다 클 때 | CHK-4 |
| `GPU_THICKNESS` | 케이스 아래쪽 여유가 5mm 미만이면 주의. 남는 자리 = (`slot_count` − `x16_slot_pos` + 1) × 20.3 − 두께 | CHK-4 |
| `COOLER_GPU` | 여유가 5mm 미만이면 주의. 여유 = `cpu_to_x16_mm` − 쿨러 폭 ÷ 2 − 5(뒤판 `[제안]`) | CHK-4 |
| `RADIATOR_MOUNT` | 케이스 윗면에 들어간다고 확인되지 않았거나 라디에이터가 더 크면 불가 | CHK-5 |
| `COOLER_RAM` | 공랭 쿨러에 높이 40mm 이상 램이면 주의 | CHK-5 |
| `BALANCE_RAM` `BALANCE_STORAGE` `BALANCE_PSU` `BALANCE_BOARD` | 주의. 램은 용량만 보고 속도는 보지 않는다. 최상급 그래픽카드도 게임이면 32GB부터 통과다(12/24 확정, PM). 저장장치는 용량을 모두 더해서 보고, 영상 편집·로컬 AI는 1TB를 더한 값과 비교한다. 9950X 작업용은 램 64GB부터 통과다(12/28 확정, PM) | CHK-6 |
| `BALANCE_CASE` | 주의. 중상급 이상 그래픽카드에 `front_type`이 `MESH`가 아니고 `has_intake_fan`이 `false`일 때(12/24 확정, PM). 직접 넣은 케이스는 앞면을 묻지 않으므로 보지 않는다 `[제안]` | CHK-6 |
| `GPU_ASSUMED` | 주의. 제품을 몰라 가장 긴 것으로 판정함. 구형 그래픽카드는 가장 긴 제품도 들어가면 통과 | OWN-3 |
| `DATA_MISSING` | 주의. 사용자가 부품을 모를 때(12/23 확정, PM)와 우리 자료에 값이 없을 때 `[제안]` | 전체 |

### 3-6. AI 설명: `POST /builds/{code}/explanation`

몇 초 걸리므로 견적과 따로 부른다. 같은 `revision`의 설명이 있으면 새로 만들지 않고 저장된 것을 준다. Gemini 하루 한도를 아끼려는 것이다 `[제안]`.

```json
{ "revision": 1, "body": "QHD에서 60프레임을 넘기는 데 맞춘 견적이에요. ...", "factOk": true }
```

틀린 문장은 서버가 한 번 다시 쓴다. 또 틀리면 `body`가 `null`, `factOk`가 `false`이고, 화면은 "설명을 만들지 못했어요"를 보여 준다(05 P19).

### 3-7. 다른 용도 확인: `GET /builds/{code}/performance`

용도마다 주소에 붙이는 값이 다르다. 고를 수 있는 값은 3-2와 같다. 답은 3-3의 `performance`와 같은 모양이다. 예상 성능과 근거 숫자만 주고, 버거울 때 바꿀 부품은 추천하지 않는다(12/28 확정, PM). 1차에 넣고 석민이 1/10까지 만든다.

| 용도 | 묻는 예 |
|---|---|
| 게임 | `?purpose=GAME&gameGroup=AAA&resolution=QHD&targetFps=60&rayTracing=false` (`LIGHT`면 `gameGroup`까지만, `rayTracing`은 빼면 꺼짐) |
| 영상 편집 | `?purpose=VIDEO&resolution=UHD&work=COLOR` |
| 로컬 AI | `?purpose=LOCAL_AI&task=CODING` (내 PC에서 직접 돌릴 때만 묻는다) |

직접 고른 견적에도 물을 수 있고, 물어도 견적의 조건은 바뀌지 않는다. 그래픽카드나 CPU를 고르지 않았으면 `level`이 `null`이고 `notice`가 "그래픽카드와 CPU를 고르면 예상 성능을 볼 수 있어요"이다. 가벼운 게임(`LIGHT`)은 고른 부품과 상관없이 `level`이 `null`이고 `notice`가 "가벼운 게임은 입문 등급 그래픽카드면 충분해요"이다(12/30 확정, PM). 값이 빠지거나 틀리면 400이다.

```json
{ "purpose": "LOCAL_AI", "level": "GOOD", "target": 12, "value": 12, "unit": "GB", "estimated": false, "settings": null, "measuredOn": null, "notice": null }
```

### 3-8. 부품 목록과 가격 흐름

`GET /parts?kind=CASE&build=k7Qm2XwP9a&sort=price` — `build`를 넣으면 그 견적에 넣었을 때의 판정이 같이 온다. 그래픽카드는 `chipset=RTX 5070`으로 거른다. 기본은 파는 부품만 오고, `owned=true`를 넣으면 가진 부품용 목록도 함께 온다(12/24 연익 요청). 가진 부품용은 `price`가 `null`이다.

```json
{ "parts": [ { "partId": 53, "kind": "CASE", "name": "DAVEN D7 Mesh 세븐팬 블랙", "price": { "amount": 47500, "date": "2026-12-23", "stale": false, "soldOut": false }, "spec": { "maxBoard": "ATX", "gpuMaxMm": 400, "frontType": "MESH" }, "verdictInBuild": "PASS" } ] }
```

`GET /parts/{partId}/prices?days=365` — 쌓이기 전 구간은 `demo`가 `true`다. `trend`는 `LOW` 싼 편, `NORMAL` 보통, `HIGH` 비싼 편이다.

```json
{ "partId": 53, "trend": "NORMAL", "points": [ { "date": "2026-12-22", "amount": 47000, "demo": true }, { "date": "2026-12-23", "amount": 47500, "demo": false } ] }
```

### 3-9. 스크린샷 읽기: `POST /owned-parts/read`

`multipart/form-data`로 `systemInfo`와 `taskManager` 그림 2장을 보낸다. 읽은 결과는 저장하지 않는다. 화면은 사진을 고르기 전에 "우리는 읽고 바로 지워요. 사진은 Google Gemini로 보내지고, Google이 서비스 개선에 쓸 수 있어요"를 보여 준다(12/24 확정, 05 P16). 사용자가 고친 뒤 1번이나 4번으로 보낸다.

```json
{
  "device": "DESKTOP",
  "parts": [
    { "kind": "CPU", "readText": "AMD Ryzen 5 5600 6-Core Processor", "match": "FOUND", "candidates": [ { "partId": 279, "name": "AMD 라이젠5 5600" } ] },
    { "kind": "BOARD", "readText": "B550M PRO-VDH WIFI", "match": "SPEC_FOUND", "candidates": [], "spec": { "socket": "AM4", "ramType": "DDR4", "formFactor": null } },
    { "kind": "RAM", "readText": "16.0GB", "match": "SPEC_FOUND", "candidates": [], "spec": { "ramType": "DDR4", "totalGb": 16 } },
    { "kind": "GPU", "readText": "NVIDIA GeForce RTX 5060", "match": "PICK_PRODUCT", "candidates": [ { "partId": 95, "name": "GIGABYTE 지포스 RTX 5060 WINDFORCE MAX OC D7 8GB 제이씨현" } ] }
  ],
  "notices": []
}
```

- `match`: `FOUND` 찾음, `PICK_PRODUCT` 칩셋은 알지만 제품을 골라야 함, `SPEC_FOUND` 제품은 모르지만 판정할 규격은 앎(램, 보드), `INTEGRATED` 내장 그래픽만 있음(그래픽카드만) `[제안]`, `NOT_IN_LIST` 목록에 없어 직접 입력, `UNREADABLE` 못 읽음
- `notices`는 왜 안 되는지(`message`)와 다음에 할 일(`next`)이다 `[제안]`. 화면은 이것만 보고 안내한다. 읽은 직후에는 `LAPTOP`, `UNREADABLE`, `AI_LIMIT`, `NOT_IN_LIST`만 온다. 나머지 네 가지는 바꿀 부품이 정해진 뒤 3-2의 `questions`로 온다(12/24 확정, PM).

| `code` | 언제 | `next` |
|---|---|---|
| `LAPTOP` | 노트북. `device`가 `LAPTOP`, `parts`는 `[]` | `STOP` 끝 |
| `UNREADABLE` | 그림에서 못 읽음. 전부 못 읽었으면 `kind`가 `null` | `RETAKE` 다시 올리거나 직접 고르기 |
| `AI_LIMIT` | Gemini 한도를 넘었거나 응답 없음. `parts`는 `[]` | `PICK_PART` 직접 고르기 |
| `PICK_PRODUCT` | 칩셋만 앎 | `PICK_PRODUCT` 내 제품 고르기 |
| `NOT_IN_LIST` | 두 목록에 없음 | `ENTER_SPEC` 아는 규격만 넣기 |
| `ASK_RAM_TYPE` | LGA1700 CPU, 목록에 없는 CPU `[제안]` | `ASK_RAM_TYPE` DDR4·DDR5 고르기 |
| `ASK_BOARD_SIZE` | 읽은 보드 `[제안]` | `ASK_BOARD_SIZE` ATX·M-ATX·M-ITX 고르기 |
| `NOT_IN_SCREENSHOT` | 파워, 케이스, 쿨러 | `PICK_PART` 고르거나 모른다고 하기 |

- 램은 시스템 정보에 나오는 총 용량만 읽는다. 종류는 CPU 소켓으로 정한다. AM4·LGA1151v2·LGA1200은 DDR4, AM5·LGA1851은 DDR5, LGA1700은 묻는다(05 P12).
- 읽은 램은 `SPEC_FOUND`로 주고 안내를 띄우지 않는다(12/24 확정, PM). 화면은 `spec`을 `customSpec`에 그대로 넣어 1번이나 4번으로 보낸다. 램 종류를 모르면 `spec.ramType`이 `null`이고, 필요할 때 `ASK_RAM_TYPE`으로 묻는다.
- CPU가 LGA1700이거나 목록에 없으면 보드 이름의 칩셋으로 소켓을 정한다. LGA1700은 보드 이름에 `D4`나 `DDR4`가 있으면 DDR4로 보고, 없으면 묻는다(12/24 확정, PM·종민).
- 읽은 보드는 목록과 맞추지 않고 이름의 칩셋으로 소켓만 채운다. 칩셋도 모르면 `NOT_IN_LIST`다(12/24 확정, PM·종민). 슬롯은 두 번째 칸, CPU에서 슬롯까지는 80mm로 보고 판정한다. M-ITX면 `COOLER_GPU`만 `DATA_MISSING` 주의다. 직접 넣은 케이스의 슬롯은 ATX 7칸, M-ATX 4칸으로 본다(12/24 확정, PM).
- 내장 그래픽만 있으면 `match`가 `INTEGRATED`, `candidates`가 `[]`이다. 화면은 `ownedItems`에 그래픽카드를 넣지 않고, 서버는 새로 사는 부품으로 본다(12/24 확정, PM·종민).
- F가 붙은 CPU는 F가 없는 같은 모델의 값을 쓰되 `has_422_decode`는 `false`다. 같은 이름에 메모리만 다른 그래픽카드는 작업 관리자의 전용 메모리로 8GB와 16GB를 구분한다(12/24 확정, PM·종민).
- 읽은 램은 높이를 모른다. 램이나 쿨러를 새로 살 때, 공랭 쿨러면 `DATA_MISSING` 주의가 되고, 문구는 "램 높이를 몰라 쿨러에 닿는지 확인하지 못했어요"다.
- 스크린샷 읽기의 한도 초과는 503이 아니라 `AI_LIMIT` 안내로 준다. 다른 실패와 같은 화면에서 처리하려는 것이다 `[제안]`. 서버가 한 번 다시 읽어 본 뒤에 이 안내를 준다(05 P18).

### 3-10. 공유, 복사, 구매

- `POST /builds/{code}/share` → `{ "code": "공유용 새 주소" }`. 마지막 간섭 확인 기록(`check_run`)도 사본에 함께 복사한다. 복사하지 않으면 통과한 견적도 받은 사람에게는 "확인 전"으로 보인다(12/29 확정, PM). 견적 번호(`revision`)도 원래 값 그대로 옮긴다. 그래야 간섭 확인 뒤에 부품을 바꾼 견적이 통과로 보이지 않는다(12/29 확정, PM). 공유용 사본을 다시 공유하면 새로 만들지 않고 같은 주소를 준다(12/29 하윤·연익).
- `POST /builds/{code}/copy` → 새 견적 (3-3 모양). 간섭 확인 기록은 복사하지 않아 "확인 전"부터 시작한다(05 3-4).
- `POST /builds/{code}/purchases`에 `{ "route": "PARTS" }` 또는 `{ "route": "ASSEMBLY" }`를 보낸다. 공유용 사본의 주소로 보내면 거절한다. 받은 사람은 "이 견적으로 시작하기"로 새 견적을 만들어 간섭 확인을 한 뒤 구매한다(12/29 확정, PM). 이때 `PURCHASE_CLOSED` 오류를 준다 `[제안]`.

```json
{
  "route": "PARTS",
  "partsTotal": 2862730,
  "fee": 85881,
  "feeBasis": "판매액의 3%",
  "malls": [ { "partId": 3, "productUrl": "https://prod.danawa.com/info/?pcode=19627934", "offers": [ { "mallName": "예시 쇼핑몰", "amount": 320060, "shippingFee": 0 } ] } ]
}
```

`productUrl`은 다나와 상품 페이지 주소다. 다나와 상품번호로 만든다(12/28 서연 확인). `offers`는 싼 순서다. 수수료율은 순서에 쓰지 않는다(정책 ④). `ASSEMBLY`면 `malls` 대신 업체에 넘긴 간섭 확인 결과 `check`(3-5 모양)가 온다.

### 3-11. 오류

```json
{ "error": "PURCHASE_CLOSED", "message": "간섭 확인을 먼저 해 주세요" }
```

| 상태 | `error` | 언제 |
|---|---|---|
| 400 | `BAD_INPUT` | 값이 빠졌거나 틀림 |
| 404 | `NOT_FOUND` | 없는 견적이나 부품 |
| 409 | `READ_ONLY` | 공유용 사본을 고치거나 간섭 확인을 새로 하려 함 |
| 409 | `PURCHASE_CLOSED` | 간섭 확인을 통과하지 않았거나 공유용 사본에서 구매하려 함 |
| 409 | `INCOMPLETE` | 부품 8종을 다 고르지 않았는데 간섭 확인을 누름 |
| 503 | `NO_PARTS` | 예산은 되는데 품절 등으로 견적을 만들 부품이 모자람 `[제안]` |
| 503 | `AI_UNAVAILABLE` | AI 설명(6번)에서 Gemini 한도를 넘었거나 응답 없음. 견적은 그대로 쓸 수 있다 |

## 4. 정해야 할 것

표와 API를 쓰다가 찾은 빈 곳이다.

| # | 빈 곳 | 제안 | 누가 |
|---|---|---|---|
| 1 | **06과 비교해 빠진 칸 두 개.** LGA1700의 램 종류 답(E8), 가상 조립 업체 이름(E12) | 램 종류는 `build_item.custom_spec`에, 업체 이름은 `purchase_demo`에 칸을 더해 넣는다. 확인 답을 받을 때 같이 고친다 | 석민 |

## 5. 데이터에서 찾은 것

- 영상 편집은 10비트 4:2:2 영상을 하드웨어로 푸는 부품이 있는지 본다. RTX 50 그래픽카드와 11세대 이상 퀵싱크 CPU가 둘 다 없으면 `COLOR`(색보정)일 때만 한 단계 내린다. `CUT`(컷 편집)은 내리지 않고 안내만 보여 준다(12/24 확정, PM·종민). 모두 내리면 가진 부품 조합 400개 중 260개가 걸려서 색보정으로 좁혔다. H.264 4:2:2는 예상 성능에 반영하지 않는다.
- `has_422_decode`에 넣을 값(종민 12/24 조사): 파는 CPU는 울트라 250K Plus, 270K Plus, 285K가 `true`이고 225F와 라이젠은 `false`다. 가진 CPU는 i5-11400, i5-12400, i7-12700, i5-13400, i5-13600K, i5-14400, i7-14700K가 `true`이고 나머지 13개는 `false`다. 칩셋은 RTX 50만 `true`이고, 가진 그래픽카드 20개는 모두 `false`다. 12/24에 더한 12개 중에는 RTX 5060 Ti 8GB만 `true`다.
- 케이스 9개의 슬롯 수는 `ideas/data/case-slots-20261224.tsv`, 보드 9개의 슬롯 위치와 CPU까지 거리는 `ideas/data/board-slots-20261224.tsv`에 있다. 보드 값은 사진으로 재서 2mm쯤 틀릴 수 있다. 두 값이 비면 `DATA_MISSING` 주의다.
- 보드 9개의 SSD용 M.2 슬롯 수는 `ideas/data/board-m2-20261228.tsv`에 있다. `board_spec`의 `m2_slots` 칸에 넣는다. 모르면 비우고, 빈 보드는 SSD가 하나인 견적에만 쓴다. SSD가 두 개인 견적은 2개 이상인 보드만 쓴다(12/28 확정, PM).
- `has_intake_fan`에 넣을 값: DMO21과 R120은 뒤 팬만 있어 `false`, 나머지 7개는 앞이나 옆에 팬이 있어 `true`다. 출처는 `ideas/data/case-mounts-20261223.tsv`에 있다.
- 구형 그래픽카드 27개는 칩셋마다 가장 긴 제품의 길이를 `length_mm`에 넣고 `GPU_ASSUMED`로 판정한다(12/24 확정, PM). 값과 출처는 `ideas/data/owned-gpu-max-length-20261224.tsv`(20개)와 `ideas/data/owned-gpu-add7-20261228.tsv`(7개)에 있다.
- 그래픽카드 220개의 길이, 높이, 권장 파워, 전원 단자는 빈칸이 없다(12/23). 새로 채운 21개의 출처는 `ideas/data/gpu-fill-20261223.tsv`에 있다. 제조사 권장 파워는 출처끼리 다르면 큰 값을 쓰고, 값이 없으면 같은 칩셋의 다른 제품 중 가장 큰 값을 쓴다(12/23 확정, PM).
- 파는 칩셋 12개의 공식 전력과 메모리는 `ideas/data/gpu-chipsets-20261223.tsv`에 채웠다. NVIDIA와 AMD 공식 사양 페이지 값이다.
- **그래픽카드 모델은 172개가 아니라 171개다.** `ASUS DUAL RTX 5060 Ti OC 16GB`가 `Ti`와 `TI`로 달리 적혀 두 번 세어졌다. 치수는 같다.

## 6. 미리 답해 두는 질문

| 질문 | 답 |
|---|---|
| 06에 데이터가 이미 있는데 왜 표가 또 있나? | 06은 무엇을 담는지, 이 문서는 어떤 표와 이름으로 담는지를 적는다. 둘이 다르면 06의 뜻에 맞춰 이 문서를 고친다. |
| 06은 부품이 종류별로 나뉘는데 왜 `part` 표 하나로 묶었나? | 가격, 견적, 부품 바꾸기가 종류와 상관없이 부품 번호 하나로 이어진다. 종류마다 다른 치수만 따로 뺐다. |
| 판정 결과는 왜 견적에 저장하지 않나? | 부품을 바꾸면 바로 틀린 값이 된다. 읽을 때마다 계산하고, "간섭 확인"을 눌렀을 때의 결과만 기록으로 남긴다. |
| 업그레이드는 왜 주소가 따로 없나? | 새 견적과 입력, 결과 모양이 거의 같다. 가진 부품을 `ownedItems`에 넣어 보내면 업그레이드가 된다. |
| 견적 주소를 아는 사람은 누구나 고칠 수 있나? | 편집 중인 주소는 그렇다. 로그인이 없기 때문이다. 공유 버튼으로 나가는 주소는 읽기 전용 사본이라 고칠 수 없다. |
| 지금 정하면 나중에 못 바꾸나? | 바꿀 수 있다. 다만 가짜 응답으로 화면을 만들기 시작하면 이름을 바꿀 때 여러 명이 같이 고쳐야 한다. 그래서 지금 확인받는다. |
| `ideas/data` 파일은 어디에 있나? | 아직 석민 PC에만 있다. 가격이 든 파일은 공개 레포에 올리지 않고 팀 안에서만 나눈다. |
