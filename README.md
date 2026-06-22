# PLOT:ON Backend (FastAPI 단일 백엔드 — CI/CD 연습용 골격)

FastAPI 하나로 시작하는 최소 뼈대. **외부 의존성(DB/Redis/RabbitMQ) 없이도 hello world가 즉시 뜨도록** 만들었다. 여기에 CI/CD를 먼저 붙여 연습하고, 이후 기능을 살 붙인다.

## 구조
```
app/
  main.py            # FastAPI 진입점 (create_app)
  core/config.py     # 환경설정 (pydantic-settings)
  api/routes/health.py  # /health, / (hello)
tests/
  test_health.py     # CI가 돌릴 최소 테스트
Dockerfile           # 운영 이미지 (slim, 비루트)
docker-compose.yml   # 로컬 전체 스택 (api + pgvector + redis + rabbitmq)
.github/workflows/ci.yml  # CI/CD 연습의 핵심
```

## 1) 로컬 실행 (의존성 없이 바로 뜬다)
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
uvicorn app.main:app --reload
# http://localhost:8000/health  ->  {"status":"ok", ...}
# http://localhost:8000/docs    ->  자동 생성 API 문서
```

## 2) 테스트 / 린트 (CI와 동일하게 로컬에서)
```bash
ruff check .
pytest -q
```

## 3) 도커로 실행
```bash
docker build -t ploton-backend .
docker run -p 8000:8000 ploton-backend
```

## 4) 전체 스택(선택)
```bash
cp .env.example .env
docker compose up --build
# RabbitMQ 관리 UI: http://localhost:15672  (guest/guest)
```

## CI/CD 연습 순서 (권장)
한 번에 다 짜지 말고 **하루 한 단계씩** 얹으면 디버깅이 쉽다.
1. `on: push`에 `echo hello` 한 줄짜리 워크플로우 → "Actions가 실제로 돈다" 확인
2. `ruff check` 추가 (lint)
3. `pytest` 추가 (test)
4. `docker build` 추가 (이미지 빌드까지 검증)
5. main push 시 GHCR에 Docker 이미지 발행  ← **현재 ci.yml 상태**
6. EC2/ECS/Kubernetes 배포 job 추가  ← 배포 환경 준비된 뒤

## 현재 CI/CD 흐름
`.github/workflows/ci.yml`은 두 job으로 나뉜다.

1. `verify`
   - `ruff check .`로 문법/스타일/미사용 import를 검사한다.
   - `pytest -q`로 최소 API 테스트를 실행한다.
2. `image`
   - `verify`가 통과한 뒤에만 Docker 이미지를 빌드한다.
   - PR에서는 빌드만 확인한다.
   - `main` 브랜치에 push되면 `ghcr.io/<owner>/<repo>`로 이미지를 발행한다.

이미지 태그는 두 종류가 생긴다.
- `sha-<커밋해시>`: 어떤 커밋에서 나온 이미지인지 추적하기 위한 태그
- `latest`: main 브랜치의 최신 성공 이미지

GitHub 저장소에서 Actions가 패키지를 발행하려면 workflow에 `packages: write`
권한이 필요하다. 이 저장소의 `ci.yml`에는 이미 설정되어 있다.

## 참고: 이 이미지에 PyTorch를 넣지 않는 이유
GPU 추론(TRELLIS/SAM/ControlNet)은 무겁고 GPU가 필요하다. API 이미지에 섞으면
빌드/CI가 느려지고 배포가 복잡해진다. **추론은 별도 워커 서비스**로 분리하고,
이 백엔드는 그 워커를 호출·오케스트레이션만 한다.
