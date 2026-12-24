# OWN-2 Gemini로 부품 읽기 — 프롬프트·JSON 초안

> 입력: 석민 작업 목록 v0.1 OWN-2 / `s4-screenshot-flow.md` (v0.3) / 석민 DB·API 초안 v0.3 3-9 `POST /owned-parts/read` / `05-policy.md` (v1.1) P8, P16\~P18 / `01-problem.md` (v2.40) 5-1, 7절
> 작성: 데이터·VoC 이종민 (2026-12-24, Claude와 정리)
> 표기: `[?]` 모름·미정 / `[제안]` 팀 채택 전
> 변경: **v0.1 (2026-12-24, 이종민 작성)** 처음 만듦

## 0. 나누는 선

| 하는 쪽 | 하는 일 | 이유 |
|---|---|---|
| **Gemini** | 그림에 **보이는 글자만** 옮겨 적는다. 판단하지 않는다 | 01 7절 "숫자와 판정은 코드, Gemini는 문장 + 스크린샷 읽기" |
| **코드 (OWN-2)** | 노트북인지 판단, 외장 그래픽카드 고르기, 다시 읽기, `AI_LIMIT`·`UNREADABLE` 만들기 | 규칙이 바뀐 기록이 남고 시험하기 쉬움 `[제안]` |
| **코드 (OWN-3)** | 읽은 이름 → 부품 목록 맞추기 (`FOUND` / `PICK_PRODUCT` / `NOT_IN_LIST`), LGA1700 램 질문 | 작업 목록 OWN-3 |

## 1. 보내는 것

- 그림 2장: `systemInfo` (msinfo32 첫 화면), `taskManager` (작업 관리자 성능 탭). 30쌍은 작업 관리자 메모리 화면도 찍혀 있음 (종민 12/24 확인) → 램 종류는 `memoryHeader`에서 읽음
- 그림은 메모리에서만 쓰고 **저장·로그에 남기지 않는다** (P16)
- 설정 `[제안]`: `temperature: 0`, `responseMimeType: "application/json"`, `responseSchema`는 3절
- 모델: Gemini 3.5 Flash Lite 무료 (분당 15·하루 500, 01 v2.10). `[?]` 정확한 모델 ID는 서연 확인

## 2. 프롬프트 `[제안]`

영어로 쓴다. 화면 글자는 한국어·영어 Windows 둘 다 나올 수 있어서 두 말의 줄 이름을 같이 준다.

```text
You are reading two Windows screenshots. Copy text exactly as shown. Do not guess, translate, or fix spelling.

Image 1 is System Information (msinfo32), Image 2 is Task Manager > Performance.
The system name and user name may be hidden with a box. Ignore hidden areas.

From Image 1, copy the value of these rows (Korean or English label):
- processor: "프로세서" / "Processor"
- baseboardManufacturer: "베이스보드 제조업체" / "BaseBoard Manufacturer"
- baseboardProduct: "베이스보드 제품" / "BaseBoard Product"
  (Use the BaseBoard rows, NOT "시스템 모델" / "System Model".)
- platformRole: "플랫폼 역할" / "Platform Role"
- installedRam: "설치된 실제 메모리(RAM)" / "Installed Physical Memory (RAM)"

From Image 2, copy:
- every GPU shown in the left list or the header: its label (e.g. "GPU 0") and full name
- memory, if the Memory page is visible: the total with type in the header (e.g. "16.0GB DDR4"),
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
        "memoryHeader": { "type": "STRING", "nullable": true },
        "memorySpeed": { "type": "STRING", "nullable": true },
        "memoryFormFactor": { "type": "STRING", "nullable": true }
      },
      "required": ["readable", "gpus", "memoryHeader", "memorySpeed", "memoryFormFactor"]
    }
  },
  "required": ["systemInfo", "taskManager"]
}
```

예 (지어낸 값, 3-9 예시와 같은 부품):

```json
{
  "systemInfo": { "readable": true, "processor": "AMD Ryzen 5 5600 6-Core Processor, 3501Mhz, 6 코어, 12 논리 프로세서", "baseboardManufacturer": "Micro-Star International Co., Ltd.", "baseboardProduct": "B550M PRO-VDH WIFI (MS-7C95)", "platformRole": "데스크톱", "installedRam": "16.0GB" },
  "taskManager": { "readable": true, "gpus": [ { "label": "GPU 0", "name": "NVIDIA GeForce RTX 5060" } ], "memoryHeader": "16.0GB DDR4", "memorySpeed": "3200 MT/s", "memoryFormFactor": "DIMM" }
}
```

## 4. 코드가 하는 일 (Gemini 답 → 3-9 응답)

| 순서 | 규칙 | 결과 | 근거 |
|---|---|---|---|
| 1 | 호출 실패·429·시간 초과·JSON이 스키마와 다름 → **한 번 다시** 부름 | 또 실패하면 `AI_LIMIT` → `PICK_PART`, `parts: []` | P18, 3-9 |
| 2 | 노트북 신호 하나라도: `platformRole`이 "모바일"/"Mobile", `memoryFormFactor`가 "칩 행"/"Row of chips", GPU 이름에 "Laptop" | `device: LAPTOP`, `LAPTOP` → `STOP`, `parts: []` | P8, S4 경우 1 |
| 3 | 두 그림 다 `readable: false`이거나 4칸이 다 null → 한 번 다시 읽음 | 또 그러면 `UNREADABLE`(`kind: null`) → `RETAKE` | P18 |
| 4 | GPU 고르기: 여러 개면 외장(NVIDIA GeForce·AMD Radeon RX·Intel Arc) 우선, 내장(Intel UHD/Iris, "AMD Radeon(TM) Graphics")은 뺌 | GPU `readText` 하나 | OWN-2 "외장을 읽는다" |
| 5 | 보드 `readText` = `baseboardProduct` (괄호 속 MS-xxxx 같은 내부 번호는 OWN-3에서 떼고 맞춤 `[제안]`) | BOARD `readText` | OWN-2 "베이스보드 줄" |
| 6 | 램 `readText` = `memoryHeader`가 있으면 그것, 없으면 `installedRam` | RAM `readText` | 3-9 예 "16.0GB DDR4" |
| 7 | 한 칸만 null → 그 칸만 `UNREADABLE`(`kind` 있음), 나머지는 OWN-3으로 | 칸별 `match` | S4 경우 2 |
| 8 | 파워·케이스·쿨러는 항상 | `NOT_IN_SCREENSHOT` → `PICK_PART` | P9 |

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

- `[?]` 정확한 모델 ID (서연)
- `[?]` 시간 초과 기준 몇 초로 할지 `[제안]` 15초
- `[제안]` 2절 프롬프트, 4절 외장 판별 단어 목록 — 30쌍으로 돌려 보고 고침
