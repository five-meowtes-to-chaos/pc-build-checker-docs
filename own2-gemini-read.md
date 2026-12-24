# OWN-2 Gemini로 부품 읽기 — 프롬프트·JSON 초안

> 입력: 석민 작업 목록 v0.1 OWN-2 / `s4-screenshot-flow.md` (v0.3) / 석민 DB·API 초안 v0.3 3-9 `POST /owned-parts/read` / `05-policy.md` (v1.2) P8, P16\~P18 / `01-problem.md` (v2.40) 5-1, 7절
> 작성: 데이터·VoC 이종민 (2026-12-24, Claude와 정리)
> 표기: `[?]` 모름·미정 / `[제안]` 팀 채택 전
> 변경: **v0.5 (2026-12-24, 이종민 작성)** GPU 화면의 전용 메모리도 읽음(같은 이름에 메모리만 다른 그래픽카드 구분, 석민 12/24). 파워·케이스·쿨러 안내는 읽은 직후가 아니라 바꿀 부품이 정해진 뒤. 스크립트 v0.6
> 변경: **v0.4 (2026-12-24, 이종민 작성)** 30쌍 시험 결과 120/120 (8절), 램은 시스템 정보 총 용량 먼저·GPU 이름은 오른쪽 위 큰 글씨
> 변경: **v0.3 (2026-12-24, 이종민 작성)** 석민 답: 램 종류는 소켓으로(P12 v1.2), 키는 각자 AI Studio 무료 키, 429면 30초 쉬고 다시
> 변경: **v0.2 (2026-12-24, 이종민 작성)** 작업 관리자는 GPU 화면만(램은 msinfo 총 용량), 모델 ID 확인, 보드 줄 이름 '기본 보드', 시험 스크립트(7절)
> 변경: **v0.1 (2026-12-24, 이종민 작성)** 처음 만듦

## 0. 나누는 선

| 하는 쪽 | 하는 일 | 이유 |
|---|---|---|
| **Gemini** | 그림에 **보이는 글자만** 옮겨 적는다. 판단하지 않는다 | 01 7절 "숫자와 판정은 코드, Gemini는 문장 + 스크린샷 읽기" |
| **코드 (OWN-2)** | 노트북인지 판단, 외장 그래픽카드 고르기, 다시 읽기, `AI_LIMIT`·`UNREADABLE` 만들기 | 규칙이 바뀐 기록이 남고 시험하기 쉬움 `[제안]` |
| **코드 (OWN-3)** | 읽은 이름 → 부품 목록 맞추기 (`FOUND` / `PICK_PRODUCT` / `NOT_IN_LIST`), 램 종류: 소켓으로 정하고 LGA1700·목록에 없는 CPU만 질문 (P12) | 작업 목록 OWN-3 |

## 1. 보내는 것

- 그림 2장: `systemInfo` (msinfo32 첫 화면), `taskManager` (작업 관리자 성능 탭 **GPU 화면**, 정답표 '찍는 법'). 메모리 화면은 없음 (종민 12/24: 아까 말한 메모리 화면은 CPU-Z memory 탭) → 램은 msinfo `installedRam` 총 용량만 읽음. 정답도 총 용량 GB만 봄 (정답표 31행)
- 그림은 메모리에서만 쓰고 **저장·로그에 남기지 않는다** (P16)
- 설정 `[제안]`: `responseMimeType: "application/json"`, `responseSchema`는 3절. temperature는 기본값 그대로
- 모델: Gemini 3.5 Flash Lite 무료 (분당 15·하루 500, 01 v2.10). 모델 ID `gemini-3.5-flash-lite` (Google 공식 문서, 12/24 확인)

## 2. 프롬프트 `[제안]`

영어로 쓴다. 화면 글자는 한국어·영어 Windows 둘 다 나올 수 있어서 두 말의 줄 이름을 같이 준다.

```text
You are reading two Windows screenshots. Copy text exactly as shown. Do not guess, translate, or fix spelling.

Image 1 is System Information (msinfo32), Image 2 is Task Manager > Performance.
The system name and user name may be hidden with a box. Ignore hidden areas.

From Image 1, copy the value of these rows (Korean or English label):
- processor: "프로세서" / "Processor"
- baseboardManufacturer: "기본 보드 제조업체" or "베이스보드 제조업체" / "BaseBoard Manufacturer"
- baseboardProduct: "기본 보드 제품" or "베이스보드 제품" / "BaseBoard Product"
  (Use the BaseBoard rows, NOT "시스템 모델" / "System Model".)
- platformRole: "플랫폼 역할" / "Platform Role"
- installedRam: "설치된 실제 메모리(RAM)" / "Installed Physical Memory (RAM)"

From Image 2, copy:
- headerGpuName: the GPU name written large at the top right of the GPU page (this is the full name)
- dedicatedGpuMemory: the "전용 GPU 메모리" / "Dedicated GPU memory" value on the GPU page, as shown (e.g. "1.2/8.0GB")
- every GPU shown in the left list: its label (e.g. "GPU 0") and name
  (The left list often cuts long names with "..." — copy them as shown, do not complete them.)
- memory, only if the Memory page is visible: the total with type in the header (e.g. "16.0GB DDR4"),
  speed, and form factor ("폼 팩터" / "Form factor", e.g. "DIMM", "SODIMM", "칩 행" / "Row of chips")

Rules:
- If a row is not visible or not readable, use null. Never invent a value.
- Set readable to false for an image that is not the expected window or is too blurry to read any row.
- Return only JSON that matches the schema.
```

## 3. Gemini가 돌려줄 JSON (`responseSchema`)

```json
{
  "type": "OBJECT",
  "properties": {
    "systemInfo": {
      "type": "OBJECT",
      "properties": {
        "readable": { "type": "BOOLEAN" },
        "processor": { "type": "STRING", "nullable": true },
        "baseboardManufacturer": { "type": "STRING", "nullable": true },
        "baseboardProduct": { "type": "STRING", "nullable": true },
        "platformRole": { "type": "STRING", "nullable": true },
        "installedRam": { "type": "STRING", "nullable": true }
      },
      "required": ["readable", "processor", "baseboardManufacturer", "baseboardProduct", "platformRole", "installedRam"]
    },
    "taskManager": {
      "type": "OBJECT",
      "properties": {
        "readable": { "type": "BOOLEAN" },
        "gpus": {
          "type": "ARRAY",
          "items": {
            "type": "OBJECT",
            "properties": {
              "label": { "type": "STRING", "nullable": true },
              "name": { "type": "STRING" }
            },
            "required": ["name"]
          }
        },
        "headerGpuName": { "type": "STRING", "nullable": true },
        "dedicatedGpuMemory": { "type": "STRING", "nullable": true },
        "memoryHeader": { "type": "STRING", "nullable": true },
        "memorySpeed": { "type": "STRING", "nullable": true },
        "memoryFormFactor": { "type": "STRING", "nullable": true }
      },
      "required": ["readable", "headerGpuName", "dedicatedGpuMemory", "gpus", "memoryHeader", "memorySpeed", "memoryFormFactor"]
    }
  },
  "required": ["systemInfo", "taskManager"]
}
```

예 (지어낸 값, 3-9 예시와 같은 부품):

```json
{
  "systemInfo": { "readable": true, "processor": "AMD Ryzen 5 5600 6-Core Processor, 3501Mhz, 6 코어, 12 논리 프로세서", "baseboardManufacturer": "Micro-Star International Co., Ltd.", "baseboardProduct": "B550M PRO-VDH WIFI (MS-7C95)", "platformRole": "데스크톱", "installedRam": "16.0GB" },
  "taskManager": { "readable": true, "gpus": [ { "label": "GPU 0", "name": "NVIDIA GeForce RTX 5060" } ], "memoryHeader": null, "memorySpeed": null, "memoryFormFactor": null }
}
```

## 4. 코드가 하는 일 (Gemini 답 → 3-9 응답)

| 순서 | 규칙 | 결과 | 근거 |
|---|---|---|---|
| 1 | 호출 실패·429·시간 초과·JSON이 스키마와 다름 → **한 번 다시** 부름 | 또 실패하면 `AI_LIMIT` → `PICK_PART`, `parts: []` | P18, 3-9 |
| 2 | 노트북 신호 하나라도: `platformRole`이 "모바일"/"Mobile", `memoryFormFactor`가 "칩 행"/"Row of chips", GPU 이름에 "Laptop" | `device: LAPTOP`, `LAPTOP` → `STOP`, `parts: []` | P8, S4 경우 1 |
| 3 | 두 그림 다 `readable: false`이거나 4칸이 다 null → 한 번 다시 읽음 | 또 그러면 `UNREADABLE`(`kind: null`) → `RETAKE` | P18 |
| 4 | GPU 이름은 GPU 화면 오른쪽 위 큰 글씨(`headerGpuName`)를 같이 읽고, 왼쪽 목록에서 "..."로 잘린 이름은 버림 (8절 S02). 여러 개면 외장(NVIDIA GeForce·AMD Radeon RX·Intel Arc) 우선, 내장(Intel UHD/Iris, "AMD Radeon(TM) Graphics")은 뺌 | GPU `readText` 하나 | OWN-2 "외장을 읽는다" |
| 5 | 보드 `readText` = `baseboardProduct` (괄호 속 MS-xxxx 같은 내부 번호는 OWN-3에서 떼고 맞춤 `[제안]`) | BOARD `readText` | OWN-2 "베이스보드 줄" |
| 6 | 램 `readText` = `installedRam` (예: "16.0GB"). `memoryHeader`는 `installedRam`이 없고 "/"가 없을 때만 (GPU 화면의 "8.0/31.4GB" 사용량을 램으로 읽은 적 있음, 8절) | RAM `readText` | 정답표 31행 "총 용량 GB" |
| 7 | 한 칸만 null → 그 칸만 `UNREADABLE`(`kind` 있음), 나머지는 OWN-3으로 | 칸별 `match` | S4 경우 2 |
| 7-1 | 전용 메모리 = `dedicatedGpuMemory`의 "/" 뒤 숫자(예: "1.2/8.0GB" → 8). 내장만 있으면 비움. OWN-3이 RTX 5060 Ti 8·16GB, RX 570 4·8GB 같은 쌍을 구분하는 데 씀 | GPU 전용 메모리 | 석민 12/24 |
| 8 | 파워·케이스·쿨러는 읽은 직후에 묻지 않음. 바꿀 부품이 정해진 뒤 3-2 `questions`로 필요한 것만 | — | P9, 석민 12/24 |

- 4칸(CPU·보드·램·GPU)의 `readText`가 지표 ① 정확도 비교 대상이다 (EVAL-2)

## 5. 시험 (OWN-2만)

| 묶음 | 기대 |
|---|---|
| 데스크톱 30쌍 S01\~S30 | 4칸 `readText`가 정답표와 같음. 120칸 중 90% 이상 (EVAL-2에서 자동 비교) |
| 노트북 N01\~N03 | 3쌍 모두 `LAPTOP` |
| 내장+외장이 같이 보이는 쌍 | 외장 이름 |
| 흐린 사진 2\~3장 `[제안]` | `UNREADABLE` |
| 키를 막고 1번 `[제안]` | `AI_LIMIT` |

- 시험은 팀 구글 드라이브 사진으로만 하고, 사진·Gemini 원문 답은 공개 레포에 올리지 않는다 (서연 12/23)

## 6. 남은 것

- `[?]` 노트북 신호 중 '칩 행'은 메모리 화면이 없어 거의 안 쓰임. 플랫폼 역할·'Laptop' 둘로 N01\~N03이 잡히는지 시험으로 확인
- `[?]` 시간 초과 기준 몇 초로 할지 `[제안]` 15초
- `[제안]` 2절 프롬프트, 4절 외장 판별 단어 목록 — 30쌍으로 돌려 보고 고침
- 전용 메모리를 더한 프롬프트로 30쌍 다시 돌리기 (종민 PC, 약 35회 호출). 120칸이 그대로인지, 전용 메모리를 다 읽는지 확인

## 7. 시험 스크립트 `own2_eval.py` (종민 PC)

- 하는 일: 사진 2장을 Gemini로 읽음 → 4절 규칙 → 정답표와 4칸 비교 → `own2_result.csv`(정답표 R\~Y·AA열 순서), `own2_summary.txt`(정확도, 칸별·모드·언어·윈도우·해상도별, 틀린 칸 목록)
- 채점 기준: 정답표 '찍는 법·목표' 28\~32행 그대로 — CPU 모델명, 보드 제조사+모델명(MSI = Micro-Star, 괄호 코드 무시), 램 총 GB, 그래픽카드 칩셋(RTX 4070 정답에 4070 SUPER는 틀림), 내장만 있으면 '내장'
- 입력: 드라이브에서 내려받은 사진 폴더, 정답표 시트 CSV, 환경 변수 `GEMINI_API_KEY`. `--grade-only`로 저장한 답을 다시 채점(호출 한도 안 씀)
- 키: 각자 AI Studio에서 무료 키를 만들어 씀 (석민 12/24 "한도가 프로젝트마다 따로라서, 시험하셔도 팀에서 쓸 횟수가 줄지 않아요"). 환경 변수로만 넣고 채팅·레포에는 올리지 않음
- 간격: 쌍마다 4.5초 쉼(분당 15회 아래). 429(한도)면 30초 쉬고 한 번 다시 부름 → 시험이 한도 때문에 AI_LIMIT으로 낮게 나오지 않게. 그래도 AI_LIMIT이면 요약에 따로 셈
- 레포에 두지 않음: 사진, Gemini 답(`gemini/` 폴더), 결과 파일, 키. 스크립트는 써 본 뒤 코드 레포에 PR (종민 12/24)
- 정답표 '파란 칸'(AI 읽은 값·맞음)은 구현 뒤 하윤(QA)이 채우는 곳이라 스크립트가 직접 쓰지 않음

## 8. 30쌍 시험 결과 (12/24, 종민 PC, `own2_eval.py`)

| 차례 | 결과 | 고친 것 |
|---|---|---|
| 1 (S01·S02) | 8칸 중 7 | S02 그래픽카드를 왼쪽 목록의 잘린 이름 "NVIDIA GeForce R..."로 읽음 (창을 좁게 캡처한 쌍) → 오른쪽 위 큰 글씨 이름을 따로 읽게 함 (v0.4) |
| 2 (전체) | 120칸 중 117 = 97.5% | 램 3칸(S04·S08·S09): GPU 화면의 그래픽 메모리 사용량 "8.0/31.4GB"를 램으로 씀 → 시스템 정보 총 용량을 먼저 쓰고 "/"가 있으면 버림 (v0.5) |
| 3 (저장한 답으로 다시 채점) | **120칸 중 120 = 100%** | — |

- 노트북 N01\~N03: 3쌍 모두 `LAPTOP` / 데스크톱에 노트북 안내가 잘못 뜬 쌍 0 / 한도·못 읽음 0
- 모드·언어·윈도우·해상도별 모두 100% (다크 36, 영어 24, 윈도우 10 44, 4K 8칸 포함)
- 지표 ① 목표 90% 넘음. 구현 뒤 하윤(QA)이 정답표 파란 칸을 다시 채워 확인
- 남은 시험: 별도묶음 B01\~B16 (파일 이름이 달라 스크립트에 이름 맞추기를 더해야 함), 흐린 사진·한도 초과 `[제안]`
