# 공학용 계산기

공학용 계산기 + 함수 그래프 시각화 웹 앱입니다.

## 기능

- **공학용 계산**: 사칙연산, 삼각/역삼각/쌍곡 함수, 로그·지수, pi, e 등 수학 표현식 계산
- **그래프**: 함수 식 입력(예: `sin(x)`, `x^2`) → x 범위 설정 → 그래프 시각화

## 필요 환경

- **Python 3.10** (Anaconda 권장)
- **Node.js** LTS (프론트엔드 빌드/실행용)

## 빠른 실행

### 1. 백엔드 (Python)

```bash
conda create -n calc python=3.10
conda activate calc
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

→ API 서버: `http://localhost:8000`

### 2. 프론트엔드 (React)

```bash
cd frontend
npm install
npm run dev
```

→ 웹 앱: `http://localhost:5173` (Vite가 백엔드로 API 프록시 연결)

## 폴더 구조

```
Calculator/
├── backend/           # FastAPI (calc, graph API)
│   ├── app/
│   │   ├── main.py
│   │   ├── calc.py
│   │   └── graph.py
│   └── requirements.txt
├── frontend/          # React (Vite)
│   ├── src/
│   └── package.json
├── PLAN.md            # 상세 기획·기술 스택·API 설계
└── README.md          # 이 파일
```

## API 요약

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | /api/health | 서버 상태 확인 |
| POST | /api/calc | 수식 계산 (`expression` → `result`) |
| POST | /api/graph | 그래프용 좌표 생성 (`expression`, xMin, xMax, points → `points`) |

상세 기획·라이브러리 설명·API 스펙은 **PLAN.md**를 참고하세요.
