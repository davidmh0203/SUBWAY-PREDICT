# 여유로

수도권 전철 **혼잡도 예측·경로 안내** 서비스입니다.  
출발·도착·시간을 입력하면 혼잡도 차트와 추천 경로를 보여 주고, 경로 상세에서는 호선별 다이어그램과 역별 혼잡도를 확인할 수 있습니다.

**라이브 데모:** https://subway-predict-dashboard.vercel.app

## 문제 정의와 해결 방식

최단 시간만으로는 혼잡한 통근 경험을 충분히 설명하기 어렵습니다. 출발·도착·시간을 입력받아 경로와 혼잡 정보를 함께 보여주는 방식으로 선택을 돕습니다.

| 문제 | 구현 방식 | 주요 코드 |
| --- | --- | --- |
| 경로의 시간과 혼잡도를 함께 비교하기 어려움 | 경로 검색 결과와 시간대별 혼잡 차트 구성 | 프론트 화면·경로 API |
| 외부 경로 API 연결 실패 | 클라이언트 fallback과 서버 캐시·mock 경로 분리 | backend/app/odsay_service.py |
| 역 이름·식별자 기준이 달라짐 | 역 레지스트리와 타입 정의 | backend/app/station_registry.py |
| 기능별 API와 처리 로직이 한곳에 모임 | 라우터·서비스·외부 클라이언트 분리 | backend/app/routers/ |
| 개인 설정을 다시 활용하기 | 사용자 인증·즐겨찾기·캘린더 라우터 구성 | auth.py·favorites.py·calendar.py |

현재 표시 데이터는 실행 모드와 외부 서비스 설정에 따라 실제 API, 모델 결과 또는 목업일 수 있습니다. 예측 정확도나 실시간 혼잡 측정값으로 일괄 해석하지 않습니다.

## 주요 화면

| 화면 | 설명 |
|------|------|
| 홈 | 출발/도착·시간 입력, 당일 정체 예보, 즐겨찾기 |
| 경로 결과 | 시간대별 혼잡 차트, 최단/쾌적 경로 비교 |
| 경로 상세 | 노선색 경로 다이어그램, 역별 혼잡도, 대안 안내 |
| 노선도 | 수도권 전철 지도에서 역 선택 후 검색 |

## 기술 스택

React (JSX) · Vite · Tailwind CSS · Recharts · FastAPI · SQLAlchemy · bcrypt/JWT · httpx · pandas/scikit-learn/LightGBM/XGBoost 관련 모델 의존성 (백엔드, `backend/`)

## 실행 방법

### 프론트만 (목업 fallback)

```bash
npm install
npm run dev
```

### 프론트 + 백엔드 API 연동 (로컬)

터미널 1 — 백엔드 (`:8000`):

```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
fastapi dev app/main.py
```

터미널 2 — 프론트 (`:5173`, `/api` → 백엔드 프록시):

```bash
npm run dev
```

API 문서: http://localhost:8000/docs  
경로 검색은 `POST /predict/route`를 사용합니다 (ODsay 경로 + mock 혼잡도). 백엔드가 꺼져 있으면 경로 결과 화면은 자동으로 기존 목업 데이터로 fallback 합니다.

**ODsay 연동:** `ODSAY_API_KEY`는 `backend/.env` 또는 루트 `.env`에 **Server API 키**로 설정하세요. Web 키는 백엔드에서 `ApiKeyAuthFailed`가 납니다. [ODsay LAB](https://lab.odsay.com/)에서 IP 등록 후 Server 키 발급.

**배포(FE + 백엔드 + ODsay):** Vercel만으로는 ODsay가 동작하지 않습니다. FastAPI를 별도 호스트에 올리고 Vercel `VITE_API_BASE_URL`을 맞춥니다. 절차·역할 분담은 [`docs/deploy-backend-odsay.md`](docs/deploy-backend-odsay.md).

> Vercel **Redeploy**가 빨간 경고(`Prebuilt deployments cannot be redeployed`)를 내면 Redeploy 말고 `main`에 푸시해 **새 배포**를 만드세요. (GitHub Actions가 Vercel 원격 빌드로 올립니다.)


환경 변수 예시: [`.env.example`](.env.example) · [`backend/.env.example`](backend/.env.example)

빌드 및 배포:

```bash
npm run build
npm run deploy          # 빌드 + Vercel만
npm run ship -- "메시지"  # 빌드 + 커밋 + push + 배포 (권장)
```

자세한 릴리스 절차: [`docs/RELEASE.md`](docs/RELEASE.md) · Agent 워크플로: [`AGENTS.md`](AGENTS.md)

## 베이스라인

목업 1차 베이스라인: [`mockup-first-baseline`](https://github.com/davidmh0203/SUBWAY-PREDICT/releases/tag/mockup-first-baseline)
