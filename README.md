# Intent Classification API 정리

음성 질의를 **2단계로 처리**하는 서버-앱 간 인터페이스.

---

## 처리 흐름

```
[앱] 음성 인식 → text
  ↓
[Stage 1] POST /api/voice/query  →  Intent 분류 반환
  ↓
[앱 분기]
  ├─ ENVIRONMENT.IMAGE_CAPTIONING  →  [Stage 2] POST /api/voice/caption (이미지 포함)
  ├─ ENVIRONMENT.DEPTH             →  Depth 센서로 target_object 탐지
  └─ 그 외                         →  앱 자체 처리 (네비 정보, POI 검색 등)
  ↓
TTS 생성
```

---

## API 요약

| Method | Endpoint | 역할 |
|--------|----------|------|
| GET | `/health` | 서버 상태 확인 |
| POST | `/api/voice/query` | Stage 1 — 텍스트만 보내 Intent 분류 |
| POST | `/api/voice/caption` | Stage 2 — 이미지 포함해 VLM 캡셔닝 |
| POST | `/inference` | 기본 VLM 추론 (직접 호출용) |
| POST | `/ocr` | 이미지 내 텍스트 인식 |

---

## Stage 1 — Intent 분류

**Request**
```json
{ "text": "앞에 뭐가 보여?" }
```

**Response**
```json
{
  "intent": { "primary": "ENVIRONMENT", "secondary": "IMAGE_CAPTIONING" },
  "content": "앞에 뭐가 보여?",
  "target_object": null
}
```

---

## Stage 2 — Image Captioning

**Request**
```json
{
  "image_base64": "...",
  "prompt": "앞에 뭐가 보여?",
  "temperature": 0.2,
  "max_new_tokens": 512
}
```

**Response**
```json
{
  "intent": { "primary": "ENVIRONMENT", "secondary": "IMAGE_CAPTIONING" },
  "content": "전방에 횡단보도가 있고 빨간 신호등입니다.",
  "inference_time": 1.234
}
```

---

## Intent 구조

### Primary

| 값 | 설명 |
|----|------|
| `NAVIGATION` | 네비게이션 관련 |
| `POI` | 주변 장소 검색 |
| `ENVIRONMENT` | 주변 환경 인식 |
| `CONTROL` | 앱/네비 제어 |
| `GENERAL` | 일반 질문 |
| `UNKNOWN` | 분류 불가 |

### Secondary (주요 케이스)

| Primary | Secondary | 예시 | 비고 |
|---------|-----------|------|------|
| NAVIGATION | `CURRENT_LOCATION` | "지금 어디야?" | |
| NAVIGATION | `REMAINING_DISTANCE` | "얼마나 남았어?" | |
| NAVIGATION | `NEXT_INSTRUCTION` | "다음 어디로 가?" | |
| POI | `CAFE` | "스타벅스 어디있어?" | content = 검색 키워드 |
| POI | `RESTAURANT` | "맛집 알려줘" | content = 검색 키워드 |
| ENVIRONMENT | `IMAGE_CAPTIONING` | "앞에 뭐 보여?" | → Stage 2 호출 |
| ENVIRONMENT | `DEPTH` | "차 얼마나 멀어?" | → target_object 사용 |
| CONTROL | `PAUSE` / `RESUME` | "안내 멈춰" | |
| GENERAL | `WEATHER` / `TIME` | "날씨 어때?" | |
| UNKNOWN | `UNKNOWN` | — | content = 원본 발화 |

---

## 필드 정리

**`content`** — Intent에 따라 의미가 다름

- POI → 검색 키워드 (`"스타벅스"`)
- ENVIRONMENT → 질문 원문 (Stage1) / VLM 결과 (Stage2)
- UNKNOWN → 원본 발화
- 그 외 → 빈 문자열

**`target_object`** — `ENVIRONMENT.DEPTH`에서만 사용

Depth 센서로 탐지할 객체 영어 클래스명.
예: `car`, `person`, `bicycle`, `door`, `elevator` 등

---

## 에러

```json
{ "error": { "code": "LLM_ERROR", "message": "..." } }
```

| 코드 | 원인 |
|------|------|
| `LLM_ERROR` | Intent 분류 실패 (OpenAI API) |
| `VLM_ERROR` | Image Captioning 실패 (VLM 추론) |
