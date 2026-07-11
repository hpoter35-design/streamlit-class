# FactoryGuard AI Simulator

공장 설비를 직접 가동하고, 생산계획을 바꾸고, 에러를 발생시키고, 작업자가 조치한 뒤 교대조 인수인계 리포트를 생성하는 스마트팩토리 시뮬레이션 MVP입니다.

## 프로젝트 정의

> FactoryGuard AI는 작업자의 설비 운영 흐름을 반영하여, 생산계획과 RPM·부하 변동 속에서 발생하는 이상징후를 분석하고 SOP 기반 조치 추천과 교대조 인수인계까지 지원하는 스마트팩토리 Agent 시뮬레이터입니다.

핵심은 단순 고장 예측이 아닙니다.

```text
설비 가동
→ 생산계획/RPM/부하 조건 반영
→ 이상징후 탐지
→ 원인 후보와 조치 추천
→ 작업자 조치 기록
→ 교대조 인수인계 리포트 생성
```

AI는 설비를 직접 제어하지 않고, 작업자의 판단을 돕는 조치 추천 Agent로만 동작합니다.

## 프로젝트 운영 구조

이 저장소는 코드만 모아둔 것이 아니라, 기획/검토/구현 역할을 분리해서 관리합니다.

```text
ChatGPT: Project Head / 프로젝트 머리 담당 / 방향성·데이터 전략·구현 지시 설계
Gemini: External Debate Partner / 반론·검토 담당
Codex: Implementation Agent / 코드 구현 담당
Human Team: 최종 승인자
```

중요한 주의사항:

- Gemini와 Codex가 이 앱 안에서 자동 실행되는 것은 아닙니다.
- 팀원이 `docs/`와 `prompts/` 문서를 각 도구에 전달해서 검토 또는 구현을 진행합니다.
- 최종 결정은 팀원이 승인하고 `docs/decision_notes/`에 남깁니다.
- 초기 큰 결정 흐름은 `docs/90_예전자료_보관함/초기_결정로그.md`에 보관합니다.

관련 문서:

- `AGENTS.md`: Codex 또는 구현 Agent가 반드시 먼저 읽어야 하는 저장소 운영 규칙
- `docs/README.md`: docs 폴더 전체 안내와 처음 볼 문서 순서
- `docs/00_문서지도/문서지도_2026-06-30.md`: 역할별 문서 위치와 읽는 기준
- `docs/10_프로젝트기준/프로젝트_전체계획_2026-06-19.md`: 지금까지 정한 전체 계획과 단계별 방향
- `docs/60_작업기록과_문제관리/GPT입력물_흐름정리_2026-06-19.md`: GPT 입력물과 임시 파일을 공식 문서 흐름으로 정리한 요약
- `docs/90_예전자료_보관함/다음작업_Stage1_2026-06-19.md`: 지금부터 바로 해야 할 작업 순서
- `docs/10_프로젝트기준/대화요약_Gemini_Codex.md`: 처음부터 현재까지의 대화/결정 요약
- `docs/10_프로젝트기준/MVP우선_기술부채관리_정책.md`: 최소기능 우선 구현, 5단계 기술 추가, 기술부채 방지 원칙
- `docs/60_작업기록과_문제관리/기술부채_등록부.md`: 의도적으로 허용한 기술부채와 해결 계획
- `docs/10_프로젝트기준/5단계_마스터플랜.md`: 1~5단계 전체 구현 계획과 세부 단계
- `docs/10_프로젝트기준/모델_기술선택_매트릭스.md`: 모델/기술 선택 이유, 대안, 문제 해결 비교표
- `docs/60_작업기록과_문제관리/리스크_문제해결로그.md`: 예상 문제와 해결 전략 기록
- `docs/30_데이터전략/데이터사용_예시정리.md`: 현재/후보 데이터의 형식과 선택 근거 요약
- `docs/70_ChatGPT_Gemini_Codex_협업/Gemini_Codex_핸드오프패킷.md`: Gemini/Codex 전달 순서와 바로 시킬 작업 TOP 5
- `docs/10_프로젝트기준/프로젝트_판단기준.md`: 프로젝트 판단 기준과 범위 제한
- `docs/30_데이터전략/데이터전략.md`: 데이터 확보 전략과 공개 데이터 활용 방향
- `docs/70_ChatGPT_Gemini_Codex_협업/AI협업_워크플로우.md`: ChatGPT, Gemini, Codex 협업 흐름
- `docs/10_프로젝트기준/구현_로드맵.md`: 7월 말까지의 구현 로드맵
- `docs/90_예전자료_보관함/Stage1_시뮬레이션_시나리오.md`: 발표/구현용 설비 운영 시나리오
- `docs/90_예전자료_보관함/초기_결정로그.md`: 주요 결정 기록
- `prompts/gemini_strategy_review_prompt.md`: Gemini 검토용 기본 프롬프트
- `prompts/gemini_full_project_debate_prompt.md`: Gemini 전체 프로젝트 토론용 프롬프트
- `prompts/codex_implementation_prompt.md`: Codex 구현 지시 템플릿
- `prompts/codex_5stage_implementation_prompt.md`: Codex 5단계 구현 지시 템플릿
- `data/README.md`: SQLite 및 공개 데이터셋 배치 원칙

소스 코드에서도 프로젝트 방향을 확인할 수 있도록 `/api/project-direction` 엔드포인트를 추가했습니다.

## MVP-first / 기술부채 관리 원칙

이 프로젝트는 처음부터 모든 고급 기술을 한꺼번에 넣지 않습니다.

핵심 원칙은 다음과 같습니다.

```text
1단계에서 최소기능을 먼저 끝까지 구현한다.
2~5단계에서 데이터, 이상탐지, 시각화, RAG, 발표 완성도를 순서대로 높인다.
기술부채는 숨기지 않고 기록한다.
새 기술은 fallback과 테스트 없이 기본 실행 경로에 넣지 않는다.
```

이 원칙을 둔 이유는 기술스택을 욕심내다가 핵심 시연 흐름이 깨지는 것을 막기 위해서입니다.

따라서 1단계에서는 FastAPI, SQLite, static HTML/JS, ECharts, SOP fallback으로 전체 흐름을 먼저 완성합니다. 이후 2~5단계에서 pandas/scikit-learn, React 전환 여부, LangChain/Chroma RAG, 공개 데이터셋 어댑터, Docker 검증 등을 순차적으로 추가합니다.

의도적으로 미룬 부분은 `docs/60_작업기록과_문제관리/기술부채_등록부.md`에 기록하고, 해결 예정 단계와 완화책을 남깁니다.

상세 기준은 `docs/10_프로젝트기준/MVP우선_기술부채관리_정책.md`를 따릅니다.


## 1~5단계 구현 계획 요약

이 프로젝트는 한 번에 거대한 시스템을 만들지 않고, 1단계에서 전체 흐름을 먼저 완성한 뒤 2~5단계에서 기술스택과 모델을 고도화합니다.

```text
1단계: 처음부터 끝까지 동작하는 통합 MVP 구현
2단계: 데이터·이상탐지·시나리오 고도화
3단계: 그래프·시각화 중심 프론트 고도화
4단계: LangChain/RAG 기반 조치 추천 고도화
5단계: 모델 비교·검증·발표/포트폴리오 완성
```

핵심 전략:

> 1단계에서 작업자 입력, 설비 가동, 에러 발생, 조치 추천, 작업자 해결, 인수인계 리포트까지 전체 흐름을 얇게라도 구현하고, 이후 단계에서 데이터/모델/프론트/RAG를 고도화합니다.

상세 계획은 `docs/10_프로젝트기준/5단계_마스터플랜.md`에 정리되어 있습니다.

## 모델/기술 선택 기준

이 프로젝트에서 중요한 것은 단순히 어떤 모델이나 기술을 썼는지가 아니라, 아래 질문에 답할 수 있는 것입니다.

```text
왜 이 모델/기술을 썼는가?
다른 모델/기술을 쓰면 어떤 장점이 있는가?
현재 선택의 문제는 무엇인가?
그 문제를 어떻게 해결했는가?
```

따라서 다음 항목을 모두 비교 대상으로 둡니다.

- 룰 기반 이상탐지 vs Isolation Forest vs One-Class SVM vs LSTM/Autoencoder
- SOP 룰 기반 추천 vs LangChain RAG vs LLM 직접 호출
- Chroma vs FAISS vs SQLite FTS
- ECharts vs Chart.js vs Plotly.js vs D3.js vs Grafana
- FastAPI vs Flask/Django/Streamlit
- SQLite vs PostgreSQL/InfluxDB/CSV
- 시뮬레이터 데이터 vs 공개 예측정비 데이터셋

상세 비교는 `docs/10_프로젝트기준/모델_기술선택_매트릭스.md`에 정리되어 있고, 구현 중 발생한 문제와 해결 과정은 `docs/60_작업기록과_문제관리/리스크_문제해결로그.md`에 기록합니다.

## 데이터 전략 요약

1차 MVP의 메인 데이터는 직접 만든 시뮬레이션 데이터입니다.

이유:

- 발표 시연에는 작업자, 교대조, 생산계획, 에러코드, 조치, 인수인계 흐름이 필요합니다.
- 공개 데이터셋은 보통 센서값과 고장 라벨은 있어도 작업자 조치 흐름이 없습니다.
- 따라서 시연은 시뮬레이터 데이터로 안정적으로 재현하고, 공개 데이터셋은 후속 검증/고도화용으로 둡니다.

데이터 우선순위:

```text
1단계: 내부 시뮬레이터 생성 데이터
2단계: SQLite 저장 데이터
3단계: 반복 시연용 시나리오 CSV
4단계: NASA/PHM/UCI 공개 예지보전 데이터셋 어댑터
```

앱은 발표 안정성을 위해 실행 중 인터넷에서 공개 데이터셋을 자동 다운로드하지 않습니다.
공개 데이터셋을 붙일 때는 `data/raw/`에 파일을 직접 넣고 어댑터로 변환하는 방식을 사용합니다.

## 현재 구현된 기능

- 하나의 PC에서 FastAPI 백엔드와 웹 대시보드 통합 실행
- 설비 가동/정지/초기화
- 생산계획 입력: 제품명, 목표 RPM, 목표 부하율
- 작업자/교대조 입력
- 에러 주입
  - E203: 진동 증가
  - E301: 온도 상승
  - E105: 목표 RPM 대비 실제 RPM 편차
  - E410: 전류 과부하
  - E500: 센서 이상
- 센서 데이터 자동 생성
  - 목표 RPM
  - 실제 RPM
  - RPM 편차
  - 부하율
  - 온도
  - 진동
  - 전류
  - 상태
- ECharts 기반 시각화
  - 목표 RPM vs 실제 RPM
  - 온도/진동/전류 복합 추세
  - RPM × 부하율 산점도
  - 에러코드별 발생 횟수
  - RPM 구간별 에러 집중도
  - 부하율 구간별 에러 집중도
- SOP 기반 조치 추천
- 작업자 조치 완료 처리
- 교대조 인수인계 리포트 자동 생성
- SQLite 저장

## 실행 방법

```bash
cd FactoryGuardAI_Simulator
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload
```

브라우저에서 아래 주소로 접속합니다.

```text
http://127.0.0.1:8000
```

## 주요 API

- `GET /`: 웹 대시보드
- `GET /api/project-direction`: 프로젝트 방향, 역할 분담, 데이터 우선순위
- `GET /api/state`: 현재 시뮬레이터 상태
- `POST /api/simulation/start`: 설비 가동
- `POST /api/simulation/stop`: 설비 정지
- `POST /api/simulation/reset`: 시뮬레이션과 DB 초기화
- `POST /api/simulation/plan`: 생산계획 설정
- `POST /api/simulation/worker`: 작업자/교대조 설정
- `POST /api/simulation/inject-fault`: 에러 주입
- `POST /api/tick`: 1분 단위 센서 데이터 생성
- `GET /api/readings/recent`: 최근 센서 데이터 조회
- `GET /api/events`: 이상 이벤트 목록 조회
- `GET /api/events/{event_id}`: 이상 이벤트 상세 조회
- `POST /api/events/{event_id}/resolve`: 작업자 조치 완료 처리
- `GET /api/analytics/summary`: 에러/상태 분석 요약
- `POST /api/handover`: 인수인계 리포트 생성

## 발표 시연 흐름

1. 작업자명과 교대조를 입력한다.
2. 제품명, 목표 RPM, 목표 부하율을 설정한다.
3. `생산계획 적용`을 누른다.
4. `설비 가동`을 누른다.
5. 그래프에서 RPM, 부하율, 온도, 진동, 전류가 실시간처럼 변하는 것을 보여준다.
6. `E203 진동 증가` 또는 `E410 전류 과부하`를 눌러 이상상황을 만든다.
7. 이상 이벤트가 생성되는 것을 보여준다.
8. 이벤트를 클릭해서 원인 후보와 추천 조치를 확인한다.
9. 작업자 조치 내용을 입력하고 `선택 이벤트 조치 완료`를 누른다.
10. `인수인계 리포트 생성`을 눌러 다음 교대조 전달 내용을 보여준다.

## 핵심 설계 문장

> 이 프로젝트는 단순 임계값 알람이 아니라, 생산계획과 목표 RPM 대비 실제 RPM 편차, 부하율, 온도, 진동, 전류, 에러코드 집중도를 함께 분석해 설비 이상징후를 판단합니다.

> LLM은 설비를 직접 제어하지 않고, 이상탐지 결과를 바탕으로 SOP 문서를 검색해 작업자에게 원인 후보와 조치 순서를 추천합니다.

> 작업자는 추천 조치를 확인한 뒤 실제 조치 내용을 기록하고, 시스템은 다음 교대조를 위한 인수인계 리포트를 자동 생성합니다.

## 다음 단계

현재 MVP는 SOP 룰 기반 추천입니다. 이후 LangChain/RAG를 붙이면 `docs/` 폴더의 SOP 문서, 에러코드 매뉴얼, 점검표를 벡터DB에 넣고 실제 문서 검색 기반 답변으로 확장할 수 있습니다.

Codex에게 넘길 다음 구현 후보는 아래 순서입니다.

1. 조치 완료 후 화면 즉시 갱신 개선
2. 인수인계 리포트에 작업자 조치 내용과 메모 반영
3. 이벤트 타임라인 차트 추가
4. 상태 판정 근거 표시
5. LangChain + Chroma 기반 실제 RAG 조치 추천 연결
6. 반복 시연용 시나리오 CSV 로드 기능 추가


## Gemini 피드백 반영 사항

프로젝트 구조 검토 후 다음 세 가지를 보강했다.

1. `app/rag_agent.py`를 추가하여 SOP fallback과 향후 LangChain/Chroma RAG 전환 인터페이스를 분리했다.
2. `requirements.txt`에 `pandas`, `scikit-learn`, `langchain`, `chromadb`, `SQLAlchemy` 등 데이터/AI 확장 의존성을 명시했다.
3. `Dockerfile`, `docker-compose.yml`, `.dockerignore`를 추가하여 하나의 로컬 환경에서 통합 실행 가능한 인프라 뼈대를 만들었다.

추가로 외부 리뷰 도구에서 ZIP 내부 파일이 깨질 경우를 대비해 `docs/SOURCE_CODE_REVIEW_DUMP.md`에 핵심 소스코드를 UTF-8 텍스트로 덤프했다.

### Docker 실행

```bash
docker compose up --build
```

접속:

```text
http://127.0.0.1:8000
```

### RAG 상태 확인

```text
GET /api/rag/status
POST /api/rag/warmup
POST /api/events/{event_id}/recommendation/refresh
GET /api/events/{event_id}/recommendation/job
```

현재 Stage 1은 SOP fallback을 사용한다. Stage 4에서 `app/rag_agent.py` 내부를 LangChain/Chroma 기반 검색으로 확장한다.

## Project history and decision notes

This project keeps its architectural and product decisions inside the source tree.

Read first:

- `docs/PROJECT_FULL_FLOW_HISTORY_2026-06-19.txt`
- `docs/decision_notes/README.txt`
- `docs/decision_notes/결정기록-0001-왜-품질검사가-아니라-설비-이상징후-분석인가.txt`
- `docs/decision_notes/결정기록-0002-왜-1단계는-코어-데이터-연결부터-고정하는가.txt`

Rule: when a new important opinion or direction is accepted, create a new txt file under `docs/decision_notes/`.
The note must explain the initial idea, the problem found, the final decision, rejected alternatives, Codex instructions, impacted files, and technical-debt impact.

## 비전공자용 전체 이해 문서

프로젝트 방향, 모듈형 모놀리스 선택 이유, React/ML/LangChain 전환을 나중에 하는 이유, DB 연결 고리를 먼저 고정하는 이유는 아래 문서에 비전공자도 이해할 수 있게 정리했습니다.

- `docs/PROJECT_UNDERSTANDING_FOR_NON_MAJOR.txt`
- `docs/CODEX_STAGE1_MVA_CORE_LINKS_FINAL_INSTRUCTION.txt`
- `docs/decision_notes/결정기록-0003-왜-DB-무결성과-RAG-인터페이스를-먼저-고정하는가.txt`
- `docs/decision_notes/결정기록-0004-왜-모듈형-모놀리스이고-왜-기술-전환을-나중에-하는가.txt`
- `docs/adr/ADR-001-use-modular-monolith.txt`
- `docs/adr/ADR-002-static-js-before-react.txt`
- `docs/adr/ADR-003-rag-agent-interface-before-langchain.txt`



## Decision note naming rule

Decision note files are named so that non-engineers can understand the decision without opening the file.

Example:

```text
docs/decision_notes/결정기록-0004-왜-모듈형-모놀리스이고-왜-기술-전환을-나중에-하는가.txt
```

This project records not only what was chosen, but why it was chosen, what problem was found, and what alternative was rejected.
