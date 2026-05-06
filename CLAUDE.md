# CLAUDE.md

이 파일은 이 저장소에서 작업하는 Claude Code(claude.ai/code)에게 가이드를 제공합니다.

## 프로젝트 개요

영수증 지출 관리 앱 — 영수증 이미지/PDF를 업로드하면 Upstage Vision LLM(LangChain 경유)으로 OCR 파싱하여, 구조화된 지출 데이터를 JSON 파일에 저장하는 1일 스프린트 웹 앱.

## 실행 명령어

### 백엔드
```bash
# 의존성 설치 (저장소 루트에서)
cd backend && pip install -r requirements.txt

# 개발 서버 실행
uvicorn backend.main:app --reload

# Swagger UI: http://localhost:8000/docs
```

### 프론트엔드
```bash
cd frontend && npm install
npm run dev      # http://localhost:5173
npm run build    # 프로덕션 빌드
```

## 아키텍처

```
frontend/ (React + Vite + TailwindCSS + Axios)
    src/pages/         Dashboard, UploadPage, ExpenseDetail
    src/components/    DropZone, ParsePreview, ExpenseCard, SummaryCard,
                       FilterBar, Badge, Modal, Toast, ProgressBar, Header
    src/api/axios.js   Axios 인스턴스 (baseURL은 VITE_API_BASE_URL 환경변수)

backend/ (Python FastAPI)
    main.py            앱 진입점, CORS 설정, 라우터 등록
    routers/           upload.py, expenses.py, summary.py
    services/
        ocr_service.py      이미지→Base64, PDF→이미지(pdf2image),
                            LangChain Chain (ChatUpstage + JsonOutputParser)
        storage_service.py  expenses.json 읽기/쓰기/추가
    data/expenses.json  append 방식의 JSON 배열 (데이터 원본)

vercel.json  /api/* → backend/main.py, /* → frontend/dist 라우팅
```

**데이터 흐름**: 파일 업로드 → multipart POST /api/upload → ocr_service(Pillow/pdf2image → Base64 → ChatUpstage Vision LLM → JsonOutputParser) → UUID 부여 → expenses.json에 추가 저장 → 파싱된 JSON을 프론트엔드 ParsePreview에 반환.

## 주요 구현 사항

**OCR LLM**: `langchain-upstage`의 `ChatUpstage`, 모델명 `document-digitization-vision`. 시스템 프롬프트는 아래 지출 스키마에 맞는 JSON만 출력하도록 지시해야 함.

**지출 JSON 스키마** (expenses.json 배열에 저장):
```json
{ "id": "uuid-v4", "created_at": "ISO8601", "store_name": "", "receipt_date": "YYYY-MM-DD",
  "receipt_time": "HH:MM|null", "category": "식료품|외식|교통|쇼핑|의료|기타",
  "items": [{"name":"","quantity":0,"unit_price":0,"total_price":0}],
  "subtotal": 0, "discount": 0, "tax": 0, "total_amount": 0,
  "payment_method": "string|null", "raw_image_path": "" }
```

**Vercel 데이터 영속성**: 서버리스 컨테이너는 요청 간 파일을 유지하지 않음. 프론트엔드에서 `localStorage` 병행 저장으로 대응. `VERCEL=1` 환경변수 감지 시 백엔드는 `/tmp/expenses.json` 경로를 사용.

**PDF 변환**: `pdf2image`는 Poppler가 필요함. Vercel 서버리스 환경에서 실패할 수 있으니 명확한 오류 메시지로 처리.

**CORS**: 백엔드 `CORSMiddleware`에서 Vercel 프론트엔드 origin을 반드시 허용해야 함.

## 환경변수

| 변수명 | 적용 위치 | 설명 |
|---|---|---|
| `UPSTAGE_API_KEY` | 백엔드 (.env / Vercel) | Upstage API 인증 키 |
| `VITE_API_BASE_URL` | 프론트엔드 빌드 | 백엔드 기본 URL. `.env.production`에서 `""`(빈값)으로 설정하면 같은 도메인 상대 경로 사용 |
| `DATA_FILE_PATH` | 백엔드 | expenses.json 저장 경로. `VERCEL=1` 감지 시 `/tmp/expenses.json` 자동 설정 |

## 디자인 시스템

TailwindCSS v3. 주색상: `indigo-600`. 폰트: `Pretendard`(CDN), 폴백 `Noto Sans KR`. 반응형 그리드: `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3`. `tailwind.config.js`에 커스텀 keyframes 추가: `slide-up`, `scale-in`, `fade-in`.

## 바이브 코딩 3원칙 (PRD 기준)

1. **구현 전**: 해당 기능의 "완료 기준" 체크리스트를 3~5개 먼저 정의한다
2. **새 기술 사용 전**: langchain-upstage, pdf2image, Vercel Python 서버리스 등은 `context7`으로 최신 문서를 먼저 조회한다
3. **버그 발생 시**: 수정 요청 전에 원인 분석을 먼저 요청한다 — "왜 발생하는지 설명하고, 수정 방향을 제안해줘"

### Git Push 작업은 반드시 확인을 받은 이후에 처리하세요.
### Source Code가 변경되거나 라이브러리 버전이 변경되면 반드시 @PRD_영수증_지출관리앱.md 문서에도 같이 업데이트 하고, "완료 기준"의 checkbox([ ])에 완료된 사항들에 대해서 [V] 와 같이 표시해줘.
