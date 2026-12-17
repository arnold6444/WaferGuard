# WaferGuard — 에이전트 운영 규칙

반도체 Fab Quality Ops 데모. synthetic Virtual FAB(Photo → Etch → Deposition → CMP → Cleaning)의 telemetry · 계측 · 검사를 Lot/Wafer 로 묶어 이상탐지 · late fusion · Candidate RCA · Inspection/MLOps Agent(LangGraph) · HITL RAG 로 잇는다(FastAPI + React/Vite + PostgreSQL + Mosquitto). 처음이면 `README.md` → `docs/ARCHITECTURE.md`(구조) → `docs/RUN_LOCAL.md`(실행). 계획·결정 Delta 는 루트 `PLAN.md`, 결정 기록은 `docs/decisions.md`, 사양은 `docs/spec.md`, 진행은 `docs/progress.md`, 공정별 모델 lifecycle 은 `docs/process_multimodal_runtime.md`, AWS 는 `docs/AWS_*.md`.

## 변경 금지 계약
- 기존 Chamber · Vision · Inspection Agent · RAG 기능, API, process ID 를 보존한다(`deposition` · `cmp` 이름 변경 금지). 삭제보다 재사용 · 이동, 단계적 마이그레이션
- DB 스키마는 `CREATE TABLE IF NOT EXISTS` + `_ensure_column` 으로 추가만 한다. 기존 표 · 호환 열 삭제나 destructive migration 금지
- PostgreSQL 이 표준 backend. SQLite 는 `STORAGE_BACKEND=sqlite` 를 명시한 unit test · 가벼운 demo 에서만 쓰고, 설정 누락 · 연결 실패 때 SQLite 로 조용히 fallback 하지 않는다
- Data Quality Gate: `VALID` 만 예측 · 학습에 쓴다. `WARNING` 은 audit telemetry · 집계 event 만, `REJECT` 는 모델에서 차단
- Generator 와 Inspection 을 직접 묶지 않는다. Fab Scenario Orchestrator 가 wafer 완료 뒤 lag 를 적용해 잇는다
- detector 는 MAD primary + EWMA secondary. context threshold 는 `equipment+recipe → equipment → recipe → global` 순으로 fallback
- Production 자동 승격 금지. 자동 학습은 Staging Candidate 까지, promote 는 사람의 명시적 호출만. 기존 wafer MLOps(`model_registry` 등)는 workflow 시뮬레이션이고 Chamber 는 별도 `chamber_model_registry` · `runtime/models/chamber/` artifact 라 섞지 않는다
- `simulation_faults` · GT mask 는 평가 · debug 전용이다. detector · RCA · public API/MQTT payload 에 넣지 않는다(`FAB_SYNTHETIC_DEBUG=1` 일 때만 debug read model). `baseline_detector_is_anomaly` 는 비교용 예측이지 label · feature 가 아니다. identity · baseline · GT 열은 feature allowlist 에서 뺀다
- 실험 분할은 process-run 시간순 grouped split, normal-only Train, Validation 에서 threshold 선택, Test 는 최종 1회 전까지 봉인. 노트북 `RUN_EXPERIMENT` / `RUN_FINAL_TEST` / `CREATE_CANDIDATE` 와 CLI `--run-experiment` / `--run-final-test` / `--create-candidate` 는 기본 꺼짐(opt-in) 유지
- 노트북은 orchestration 만 하고 분석 · 학습 로직은 `app/services/fab_analysis.py` 등 `.py` 모듈에 둔다. `data/input` · `data/output` 내용은 Git 에 넣지 않는다
- process event 와 wafer 의 연결은 같은 Lot · 검사 이전 30분의 시간적 후보다. UI · Agent · 문서에서 원인을 단정하지 않고 `Candidate root cause` 와 확인 항목으로 쓴다
- synthetic 계수 · 범위 · Vision 임계값(통계 2.0 / AI 50.0 등)은 실제 Fab spec 이 아니다. synthetic 데이터에 맞춰 threshold · 모델을 튜닝하지 않고, 실제 recipe/장비 제어나 Fab 성능을 구현 · 입증했다고 말하지 않는다
- Static Demo(`USE_TIME` 3,000행) · Vision snapshot · legacy/demo process profile 은 지우지 않고 유지한다

## 보고 규칙
- 화면 · 문서의 값에는 출처(Runtime DB / Synthetic runtime / Proxy runtime / Demo profile)를 표시한다. F2 · FPR 등 수치는 synthetic GT 평가임을 밝힌다
- 결정을 바꾸면 `docs/decisions.md` 에 날짜 항목을 더하고 옛 결정은 지우지 않고 당시 기록으로 남긴다. 기능을 바꾸면 README · `docs/spec.md` · `docs/progress.md` 를 같이 맞춘다
- PR 은 GitHub CI 통과 뒤에만 병합한다. push 는 `arnold6444` 계정으로 한다(기본 gh 계정에는 이 저장소가 없다)

## 빌드·테스트 명령
```powershell
py -3.11 -m venv .venv; .\.venv\Scripts\python.exe -m pip install -r requirements.txt   # 노트북은 requirements-notebook.txt 추가
python -m pytest -q                  # conftest 가 STORAGE_BACKEND=sqlite 기본, pytest.ini 가 --basetemp=.pytest_tmp 고정. PLAN 검증은 -W error 를 붙인다
python scripts/smoke_test.py         # FastAPI TestClient 로 앱을 import 해 검사, 서버 불필요
python -m compileall -q app scripts tests
cd frontend; npm ci; npm run build
```
PostgreSQL 통합 테스트: `docker compose up -d postgres` 뒤 `STORAGE_BACKEND=postgres`, `RDS_*`(값은 `.env.example`), `RUN_POSTGRES_TESTS=1` 로 `python -m pytest tests/test_postgres_integration.py -q`. host 5432 는 다른 프로젝트 PostgreSQL 이 쓰고 있을 수 있다. 다른 컨테이너를 멈추지 말고 `.env` 의 `POSTGRES_PORT` · `RDS_PORT` 를 같이 바꾼다(PLAN 기록은 5433, 지금 빈 포트인지 확인 필요). CI(`.github/workflows/ci.yml`): pip install → pytest(SQLite) → PostgreSQL 통합 → `npm ci` · build → compileall.
