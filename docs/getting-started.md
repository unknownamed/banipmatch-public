# 로컬 실행

Python 3.12와 Node.js 24, Git을 준비합니다. 외부 항만·기상 API 키 없이도 모의 배차 계산과 조건 보완을 실행할 수 있습니다. 지도와 웹 푸시는 별도 키·설정이 필요합니다.

## 저장소 받기

```powershell
git clone https://github.com/unknownamed/banipmatch-public.git
cd banipmatch-public
```

## 백엔드

저장소 루트에서 실행합니다.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt -r backend/data/requirements.txt -r requirements-workflow.txt
$env:BANIPMATCH_DEMO='1'
$env:BANIPMATCH_WORKFLOW='1'
$env:BANIPMATCH_RUN_MODE='engine'
$env:BANIPMATCH_CORS_ORIGINS='http://localhost:5173'
.\.venv\Scripts\python.exe -m uvicorn backend.webapp:create --factory --port 8000
```

## 프론트엔드

다른 PowerShell 창에서 저장소의 `frontend` 폴더로 이동합니다.

```powershell
cd frontend
npm ci --ignore-scripts
$env:VITE_API_MODE='v2'
npm run dev
```

`http://localhost:5173`을 엽니다. 받은 변경에서 마감 앞당김 사례를 선택하고 영향 점검, 조정안 비교, 조건 보완, 확정 순서로 확인합니다. 준비 시각이나 차량을 바꾸면 새 결과가 나옵니다.

## 선택 설정

| 기능 | 필요한 설정 |
|---|---|
| 카카오 지도 | JavaScript 앱 키와 등록된 웹 도메인 |
| 외부 참고 자료 | 제공기관별 자격·키·한도와 수집 설정 |
| 기사 웹 푸시 | VAPID 키, HTTPS 등 브라우저 조건, 수신자 동의와 발송 권한 |

`.env.example`, `deployment/cloud/app.env.example`과 [배포 안내](deployment/production.md)를 참고하세요. 서버용 비밀값을 프론트 환경변수에 넣거나 Git에 커밋하지 않습니다. 대회에서 사용한 발송 코드는 공개하지 않습니다. 새 환경에서는 본인의 설정으로 준비합니다.

## 검사

```powershell
# 저장소 루트
.\.venv\Scripts\python.exe -m pytest -q
python tools/check_development.py

# frontend 폴더
npm test
npm run build
```

개별 재현 명령은 [실험 안내](evaluation.md)를 확인하세요. 공개 사본은 비공개 정보를 제외하며 일부 Git 이력이 다릅니다. 과거 커밋을 직접 조회하는 검사는 해당 실험 README의 실행 조건을 함께 확인해야 합니다.
