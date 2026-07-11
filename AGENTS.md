# AGENTS.md

이 저장소는 **FactoryGuard AI** 프로젝트의 코드 구현 기준과 AI 협업 방식을 정의한다. Codex 또는 다른 코드 구현 Agent는 이 파일을 먼저 읽고, 아래 규칙을 벗어나는 변경을 하지 않는다.

## 1. 프로젝트 정체성

FactoryGuard AI는 공장 설비를 직접 제어하는 시스템이 아니다.

이 프로젝트는 다음 흐름을 시뮬레이션하는 스마트팩토리 Agent MVP다.

```text
작업자 로그인/교대조 설정
→ 생산계획 설정
→ 설비 가동
→ RPM·부하·온도·진동·전류 데이터 생성
→ 이상징후/에러 발생
→ SOP 기반 원인 후보 및 조치 추천
→ 작업자 조치 완료
→ 교대조 인수인계 리포트 생성
```

핵심 문장:

> AI는 설비를 직접 제어하지 않고, 작업자의 판단을 돕는 조치 추천 Agent로 설계한다.

추가 핵심 원칙:

- 1단계에서는 전체 흐름을 얇게라도 끝까지 구현한다.
- 2~5단계에서는 데이터, 이상탐지, 시각화, RAG, 발표 완성도를 순서대로 높인다.
- 2026-06-27 이후 Stage 2 작업은 반도체 시나리오 게이트를 먼저 통과해야 한다. `docs/20_현재작업/Stage2_반도체_시나리오_게이트.md`와 `docs/40_반도체_MES시나리오/반도체_작업자보조_시나리오_V2.md`가 승인되기 전에는 SECOM/WM-811K/AI4I 어댑터, ML 모델 학습, RAG 실제 연결, DB 대규모 변경, UI 대개편을 시작하지 않는다.
- 새 모델이나 기술을 추가할 때는 반드시 왜 선택했는지, 대안은 무엇인지, 문제가 생기면 어떻게 해결하는지 문서화한다.
- 구현보다 중요한 것은 **공장 현장 흐름을 설명할 수 있는 구조**를 유지하는 것이다.
- MVP-first 원칙을 따른다. 즉, 최소기능을 먼저 끝까지 구현하고 기술스택은 5단계에 걸쳐 점진적으로 추가한다.
- 기술부채는 숨기지 않는다. 의도적으로 미룬 부분은 `docs/60_작업기록과_문제관리/기술부채_등록부.md`에 기록하고 해결 단계와 완화책을 남긴다.
- 구현 전 고민도 숨기지 않는다. 아직 작업하지 않은 문제의식, 변경 후보, 보류 이유는 `docs/60_작업기록과_문제관리/프로젝트_생각로그.md`에 기록한다.

## 2. 역할 분담

### ChatGPT: 프로젝트 머리 담당

- 프로젝트 방향, 범위, 우선순위 결정
- 데이터 전략 수립
- 기능별 수용 기준 정의
- 발표/README/포트폴리오 메시지 정리
- Gemini 검토 결과와 Codex 구현 결과를 종합해 최종 의사결정

### Gemini: 비판적 검토 담당

Gemini는 구현자가 아니라 **반대편 검토자**로 사용한다.

Gemini에게 맡길 일:

- 현재 방향의 약점 지적
- 데이터 전략 검토
- 구현 난이도 대비 효과가 낮은 기능 제거 제안
- 발표 시 설득력이 약한 부분 지적
- 대체 아키텍처 제안

Gemini 검토용 프롬프트는 기본적으로 `prompts/gemini_strategy_review_prompt.md`를 사용한다. 전체 프로젝트 5단계 토론에는 `prompts/gemini_full_project_debate_prompt.md`를 사용한다.

### Codex: 코드 구현 담당

Codex는 기획을 임의로 바꾸지 않고, 승인된 작업만 구현한다.

Codex에게 맡길 일:

- FastAPI API 구현
- SQLite 스키마/쿼리 구현
- 시뮬레이터 로직 구현
- 프론트엔드 화면 및 ECharts 시각화 구현
- LangChain/RAG 연결 코드 구현
- 데이터 어댑터 구현
- 리팩터링 및 실행 오류 수정

Codex 구현 요청은 기본적으로 `prompts/codex_implementation_prompt.md` 형식을 따른다. 5단계 구현 계획에 맞춘 작업은 `prompts/codex_5stage_implementation_prompt.md`를 사용한다.

## 3. 절대 바꾸지 말아야 할 결정

아래 결정은 프로젝트 방향이 크게 바뀌지 않는 한 유지한다.

1. Streamlit은 사용하지 않는다.
2. 설비/서버/작업자 PC를 나누지 않는다. 하나의 로컬 프로젝트로 통합 실행한다.
3. 실제 PLC, 로봇, 설비, 액추에이터를 직접 제어하지 않는다.
4. AI가 자동으로 RPM을 변경하거나 설비를 정지시키지 않는다.
5. 품질검사 비전 AI는 메인이 아니다. 설비 이상징후 분석이 메인이다.
6. MVP의 1차 데이터는 외부 데이터셋이 아니라 시뮬레이터가 생성하는 공장 운영 데이터다.
7. 외부 데이터셋은 검증/확장/부가 분석용으로만 사용한다.
8. LangChain은 센서값을 직접 판단하는 주체가 아니라, 이상 이벤트를 바탕으로 SOP를 검색하고 조치 설명을 만드는 역할이다.

## 4. 기술 기준

현재 기준 기술스택:

```text
Backend: Python, FastAPI, SQLite, pandas, scikit-learn
Frontend: HTML/CSS/JavaScript, Apache ECharts
Future Frontend Upgrade: React, Vite, TypeScript, ECharts
AI/RAG: LangChain, Chroma 또는 FAISS, LLM API
Data: simulator-generated CSV/SQLite + optional public benchmark datasets
```

## 5. 구현 우선순위

Codex는 아래 순서로 구현한다.

0. Stage 2 이후 작업은 먼저 반도체 후공정/검사 라인 시나리오를 확정한다.
1. 지금 실행되는 MVP를 깨지 않는다.
2. 설비 가동 → 에러 발생 → 조치 추천 → 조치 완료 → 인수인계 흐름을 우선 유지한다.
3. 화면 디자인보다 데이터 흐름과 상태 전이가 먼저다.
4. 복잡한 ML보다 설명 가능한 이상탐지 로직이 먼저다.
5. LangChain/RAG는 룰 기반 추천이 안정된 뒤 붙인다.
6. 외부 데이터셋 연결은 데이터 어댑터 설계 후 진행한다.
7. 모든 모델/기술 추가는 `docs/10_프로젝트기준/모델_기술선택_매트릭스.md`에 선택 이유와 대안을 기록한다.
8. 구현 중 발생한 문제와 해결 방법은 `docs/60_작업기록과_문제관리/리스크_문제해결로그.md`에 기록한다.
9. 구현 전 고민, 변경 후보, 보류 이유는 `docs/60_작업기록과_문제관리/프로젝트_생각로그.md`에 기록한다.

## 6. MVP-first 및 기술부채 방지 규칙

Codex는 Gemini 검토가 진행 중이어도 승인된 최소기능 구현은 계속할 수 있다. 단, 아래 규칙을 반드시 지킨다.

1. 1단계에서는 전체 시연 흐름을 완성하는 최소기능만 구현한다.
2. 2~5단계에서 기술스택을 추가한다. 기술을 앞당겨 추가하려면 이유와 fallback을 문서화한다.
3. React, ML, LangChain/RAG, 공개 데이터셋, Docker 고도화는 한 번에 몰아서 넣지 않는다.
4. 새 기술은 실패해도 기본 앱이 실행되어야 한다.
5. `app/rag_agent.py`처럼 확장 지점은 유지하되, 내부 구현은 단계적으로 교체한다.
6. 기술부채가 생기면 `docs/60_작업기록과_문제관리/기술부채_등록부.md`에 등록한다.
7. 자세한 기준은 `docs/10_프로젝트기준/MVP우선_기술부채관리_정책.md`를 따른다.

다음 변경은 금지한다.

```text
기존 MVP 흐름을 깨는 대규모 리팩터링
fallback 없는 외부 API/LLM 의존성 추가
한 작업에서 React 전환 + ML 추가 + RAG 연결 + DB 개편을 동시에 수행
기술이 구현되지 않았는데 README에서 완성된 것처럼 표현
```

## 7. 코드 변경 원칙

- 새 기능은 작고 검증 가능한 단위로 추가한다.
- 기존 API 응답 구조를 바꿀 때는 프론트엔드 영향도를 함께 수정한다.
- DB 스키마를 바꿀 때는 README 또는 관련 문서에 변경 이유를 남긴다.
- 안전 관련 문구는 삭제하지 않는다.
- 발표 시연 흐름을 방해하는 기능은 우선순위를 낮춘다.
- 외부 API 키가 필요한 기능은 기본 실행 경로에 넣지 않는다.

## 8. 완료 기준

작업 완료 후 최소 확인:

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

브라우저에서 확인:

```text
http://127.0.0.1:8000
```

시연 흐름 확인:

1. 생산계획 적용
2. 설비 가동
3. E203 또는 E410 에러 주입
4. 이상 이벤트 생성 확인
5. 조치 추천 확인
6. 작업자 조치 완료
7. 인수인계 리포트 생성

## 9. 문서 우선순위

기획/구현 판단 기준은 아래 순서로 따른다.

1. `AGENTS.md`
2. `docs/README.md`
3. `docs/00_문서지도/문서지도_2026-06-30.md`
4. `docs/20_현재작업/Stage2_반도체_시나리오_게이트.md`
5. `docs/40_반도체_MES시나리오/반도체_작업자보조_시나리오_V2.md`
6. `docs/30_데이터전략/반도체공장_방향과_데이터계획.md`
7. `docs/10_프로젝트기준/대화요약_Gemini_Codex.md`
8. `docs/10_프로젝트기준/MVP우선_기술부채관리_정책.md`
9. `docs/60_작업기록과_문제관리/기술부채_등록부.md`
10. `docs/10_프로젝트기준/5단계_마스터플랜.md`
11. `docs/60_작업기록과_문제관리/프로젝트_생각로그.md`
12. `docs/10_프로젝트기준/모델_기술선택_매트릭스.md`
13. `docs/60_작업기록과_문제관리/리스크_문제해결로그.md`
14. `docs/70_ChatGPT_Gemini_Codex_협업/Gemini_Codex_핸드오프패킷.md`
15. `docs/10_프로젝트기준/프로젝트_판단기준.md`
16. `docs/30_데이터전략/데이터전략.md`
17. `docs/10_프로젝트기준/구현_로드맵.md`
18. `docs/90_예전자료_보관함/Stage1_시뮬레이션_시나리오.md`
19. `docs/90_예전자료_보관함/초기_결정로그.md`
20. `README.md`


## Gemini 긴급 피드백 반영 후 고정 규칙

Codex는 다음 파일을 삭제하거나 무력화하면 안 된다.

- `app/rag_agent.py`: Stage 1은 SOP fallback이지만 Stage 4 LangChain/RAG 전환을 위한 안정 인터페이스다.
- `Dockerfile`, `docker-compose.yml`, `.dockerignore`: 하나의 로컬 환경 통합 실행과 배포 고려를 보여주는 인프라 뼈대다.
- `docs/SOURCE_CODE_REVIEW_DUMP.md`: Gemini/외부 리뷰 도구에서 ZIP 인코딩이 깨질 경우를 대비한 텍스트 코드 검토 파일이다.

`requirements.txt`에는 현재 사용 중인 라이브러리뿐 아니라 확정 기술스택의 구현 예정 핵심 라이브러리를 명시한다. 단, optional dependency 때문에 앱 시작이 실패하지 않도록 LangChain/Chroma import는 방어적으로 처리한다.


## MVP-first / 기술부채 관리 고정 규칙

- Codex는 최소기능 구현을 먼저 끝까지 완료하고, 기술스택은 5단계에 걸쳐 추가한다.
- 기술을 새로 추가할 때는 “선택 이유, 대안, fallback, 테스트, 문서 업데이트”가 있어야 한다.
- 의도적으로 미룬 부분은 숨기지 말고 `docs/60_작업기록과_문제관리/기술부채_등록부.md`에 등록한다.
- Gemini 검토 중이라도 Codex는 작은 단위의 승인된 MVP 보강 작업만 진행한다.
- 자세한 기준은 `docs/10_프로젝트기준/MVP우선_기술부채관리_정책.md`를 최우선으로 따른다.

## Decision note rule

Whenever a project direction, technical choice, implementation priority, architecture rule, or risk response is accepted, create a txt decision note under `docs/decision_notes/`.
Use the format documented in `docs/decision_notes/README.txt` and start from `docs/decision_notes/TEMPLATE.txt`.
Do not rely only on chat history. Decisions must be traceable in the source tree.
Before coding, read `docs/PROJECT_FULL_FLOW_HISTORY_2026-06-19.txt` and the latest files in `docs/decision_notes/`.
Before a large implementation or architecture change, record important open questions, change candidates, and reasons in `docs/60_작업기록과_문제관리/프로젝트_생각로그.md`. This thinking log is allowed to contain ideas that are not implemented yet.

## Non-major explanation and final Stage 1 instruction

Before changing Stage 1 core architecture, read:
- docs/PROJECT_UNDERSTANDING_FOR_NON_MAJOR.txt
- docs/CODEX_STAGE1_MVA_CORE_LINKS_FINAL_INSTRUCTION.txt
- docs/decision_notes/결정기록-0003-왜-DB-무결성과-RAG-인터페이스를-먼저-고정하는가.txt
- docs/decision_notes/결정기록-0004-왜-모듈형-모놀리스이고-왜-기술-전환을-나중에-하는가.txt

Do not skip DB integrity or rag_agent.py interface encapsulation. The first priority is traceability:
sensor_reading -> anomaly_event -> recommendation -> worker_action -> handover_report.



## Decision note filename rule

From now on, every accepted decision note under `docs/decision_notes/` must use a descriptive Korean question-style filename.

Required style:

```text
결정기록-0004-왜-모듈형-모놀리스이고-왜-기술-전환을-나중에-하는가.txt
```

Do not create vague files such as `DN-0004.txt`, `update.txt`, or `core-links.txt`. The filename itself must explain what decision was made and why it matters. Keep the number only to preserve decision order.
