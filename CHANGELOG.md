# CHANGELOG

FactoryGuard AI Stage 1 MVA의 주요 변경 이력을 기록한다.

## 2026-06-30 - DOCUMENTATION-ROLE-BASED-KOREAN-REORG

- `docs/` 아래 Markdown 문서를 역할별 한글 폴더로 정리했다.
- `docs/README.md`를 추가해 처음 보는 사람이 문서 입구를 찾을 수 있게 했다.
- `docs/00_문서지도/문서지도_2026-06-30.md`를 기준으로 현재 작업, 데이터 전략, 반도체 MES 시나리오, 발표자료, 작업기록과 문제관리, AI별 역할과 전달자료, 예전자료 보관함을 구분했다.
- 파일명은 가능한 한 비전공자가 이해할 수 있는 한글 제목으로 바꿨다.
- 기존 `docs/decision_notes/` 파일명과 `docs/SOURCE_CODE_REVIEW_DUMP.md`는 보존했다.
- 문서 경로 변경에 맞춰 README, AGENTS, 프롬프트, data 안내 문서의 참조를 갱신했다.
- `docs/decision_notes/결정기록-0028-왜-문서는-역할별-폴더와-한글제목으로-정리하는가.txt`를 추가했다.

## 2026-06-19 - STAGE1-PACKAGING-AND-DOC-SYNC

Commit: `5d5811a`

- 조건부 검수 결과를 `docs/60_작업기록과_문제관리/기술부채_등록부.md`에 반영했다.
- TD-009로 `main.py`에 route, schema, report 책임이 함께 있는 구조 부채를 기록했다.
- TD-010으로 `rag_agent.py`가 아직 명시적 `event_context` 객체를 받지 않는 RAG 인터페이스 부채를 기록했다.
- TD-011로 `init_db`의 schema rebuild가 runtime table drop을 수행할 수 있는 migration 부채를 기록했다.
- 다음 검수 패킷에 `tests/`와 `static/` 실제 파일을 포함하도록 패키징 기준을 바로잡았다.
- 기능 코드는 변경하지 않았다.

검증:

- `python -X utf8 -m pytest -q` -> `6 passed`
- `node --check static/app.js` -> passed

## 2026-06-19 - STAGE1-MVA-CORE-LINKS-INTEGRITY-FIX

Commit: `542129c`

- 공식 기준 소스 ZIP을 기준으로 작업 트리를 정리했다.
- `reading -> event -> recommendation -> worker_action -> handover_report` 흐름을 구현했다.
- SQLite 외래키와 `PRAGMA foreign_keys = ON`을 적용했다.
- recommendation/event mismatch를 차단했다.
- handover event/action mismatch를 차단했다.
- worker action이 `completed`이면 연결된 event 상태를 `action_taken`으로 변경하도록 했다.
- RAG fallback recommendation에 `engine`, `mode`, `summary`, `source_refs`, `used_rules`, `confidence`, `fallback_used` 등 계약 필드를 유지하도록 했다.
- static UI에서 `reading_id`, 판단 근거, recommendation id, source refs, worker action 정보를 볼 수 있게 했다.
- `docs/decision_notes/결정기록-0006-왜-recommendation과-handover의-짝-무결성을-DB에서-강제하는가.txt`를 추가했다.
- `docs/60_작업기록과_문제관리/기술부채_등록부.md`에 Stage 1 무결성 guardrail 반영 내용을 기록했다.

테스트:

- recommendation/event mismatch 차단 테스트
- handover event/action mismatch 차단 테스트
- worker action 완료 후 event 상태 `action_taken` 변경 테스트
- SQLite FK 위반 테스트
- RAG recommendation contract 테스트
- smoke API 테스트

검증:

- `python -X utf8 -m pytest -q` -> `6 passed`
- `python -X utf8 -m py_compile ...` -> passed
- `node --check static/app.js` -> passed

## 2026-06-19 - Codex Stage 1 Operating Context

Commit: `27591ba`

- Codex가 Stage 1 작업 방향을 잃지 않도록 운영 문맥 문서를 추가했다.
- 필수로 읽을 문서, 수정 가능한 파일, 수정 금지 파일의 기준을 정리했다.
- 과거 의사결정과 프로젝트 철학 문서를 보존해야 한다는 규칙을 명시했다.

## 2026-06-19 - Initial Stage 1 MVA Core Links

Commit: `9dc7f34`

- 초기 Stage 1 MVA 코어 흐름을 구성했다.
- FastAPI 기반으로 센서 reading, anomaly event, recommendation, worker action, handover report 흐름을 빠르게 연결했다.
- 이후 공식 기준 소스 반영 과정에서 구조와 파일 구성이 재정리되었다.
