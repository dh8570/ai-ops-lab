# 저장 데이터: 무엇을 어디에 어떻게 남기나

## 한 줄 요약

이 프로젝트는 데이터를 관계형 테이블 하나(방문 기록)와 작은 SQLite(장애 상태), 나머지는 파일(JSON Lines와 JSON)에 남긴다. 계획했던 벡터 데이터베이스와 AI 분석용 테이블은 만들지 않았다.

## 저장되는 데이터

| 데이터 | 만드는 쪽 | 저장 위치 | 형식 | 읽는 쪽 | 보존·크기 제한 | 민감 정보 가능성 | 공개 사이트 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 방문 기록 | app | db 서비스, 볼륨 db-data, 테이블 visits | PostgreSQL 행(id, visited_at) | app(방문 수 응답) | 제한 코드 없음 | 낮음(시각과 번호뿐) | 아니오 |
| 앱 요청 로그 | app | 볼륨 app-logs, 파일 app.jsonl | JSON Lines(ts, service, request_id, method, path, status, latency_ms, error) | watcher(읽기 전용 마운트) | 회전 코드 없음(확인한 한도 없음) | 중간: error 필드는 예외 종류와 메시지를 담을 수 있다 | 아니오 |
| watcher 상태 체크포인트 | watcher | 볼륨 watcher-state, 파일 watcher.db(SQLite) | 테이블 incidents, meta(checkpoint 한 행) | watcher(재시작 때 복원) | 장애 행은 지우는 코드가 없다 | 낮음(규칙 id, 시각, 숫자) | 아니오 |
| watcher 이벤트 로그 | watcher | 컨테이너 표준 출력(Docker 로그) | JSON 한 줄(start, window, probe, incident, notified 등) | 사람(docker compose logs), 합격 시험 스크립트 | compose에 로그 제한 설정 없음 | 낮음(웹훅 주소는 기록하지 않고 채널 종류만 남김) | 아니오 |
| AI 분석 기록 | watcher | 볼륨 watcher-state, 파일 llm_runs.jsonl | JSON Lines, 한 줄이 실행 기록 v1 | 내보내기 스크립트, 사람 | 기록 하나 2MB 상한, 파일이 20MB를 넘으면 llm_runs.jsonl.1로 돌림(이전 .1은 덮어씀) | 중간: 보낸 근거 글과 모델 답이 들어간다. 기록에 "마스킹 안 함, 공개 금지" 표시(exportable=false) | 사람이 고른 것만, 검사 뒤 |
| 탐험 사이트 실행 기록 | explorer | 볼륨 explorer-traces, runs/ 폴더의 run_id별 JSON과 index.json | JSON | 탐험 사이트 화면 | 기록 하나 2MB 상한, index.json은 최신 200개 | 중간: 놀이터에 사람이 입력한 글(최대 8000자)이 들어간다 | 사람이 고른 것만, 검사 뒤 |
| 채점 결과 | scripts/eval | 레포 docs/eval(raw/*.jsonl, scoreboard-*.md, human-grades-*.md) | JSONL, 마크다운 | 사람 | git이 보존 | 낮음(합성 시나리오) | 마크다운(.md)만 허용 목록에 올리면 나갈 수 있고, raw jsonl은 대상이 아님 |
| 공개 사이트 산출물 | scripts/export | 로컬 dist/(git 제외), 배포는 gh-pages 브랜치 | 정적 HTML, JSON, PNG | 방문자 | 파일 하나 10MB, 전체 50MB 상한(출력 검사) | 허용 목록과 패턴 검사로 막는다 | 예 |

## 장애 한 건이 저장소를 지나가는 순서

1. 앱이 요청마다 app.jsonl에 한 줄을 쓴다(경로, 상태 코드, 지연, 오류).
2. watcher가 15초 틱 루프 안에서 매 4번째 틱마다 새로 쓰인 줄만 읽어(offset 기반) 60초 창으로 집계한다(요청 수, 5xx, p95, 분당 요청). 집계 결과는 watcher 이벤트 로그(window)로도 남는다.
3. 규칙 판정 결과로 상태가 바뀌면(NORMAL → FIRING → RECOVERING → RESOLVED) SQLite의 incidents 행을 만들거나 고친다. 매 창이 끝날 때 읽은 위치와 기준선 기록을 meta 테이블의 checkpoint 한 행에 한꺼번에 저장해, 재시작해도 이어서 읽는다.
4. 알림은 큐를 거쳐 보내고, 결과는 이벤트 로그(notified, notify_failed, notify_dryrun)에 남는다.
5. AI 분석이 켜져 있으면 FIRING을 보낸 뒤 후속으로 분석을 요청하고, 성공이든 실패든 llm_runs.jsonl에 단계별 기록(근거, 프롬프트, 호출, 해석, 알림)을 한 줄 남긴다.

## AI에게 보내는 것과 보내지 않는 것

보내는 것은 근거 요약뿐이다: 창의 숫자(요청 수, 5xx 수, 에러율, p95, 분당 요청), 기준선 값, 켜진 규칙 id(R1~R4), 정규화한 경로와 상태별 건수, 예외 종류, 프로브의 연속 실패 수와 결과 코드.

- 경로는 쿼리와 프래그먼트를 지우고 숫자, 16진수, UUID, IP처럼 보이는 구간을 {id}로 바꾼다. 이상한 문자가 있으면 "/기타"로 쓴다(watcher/analysis.py의 normalize_path).
- 예외는 "종류: 메시지"에서 종류만 꺼내고, 이름이 Error, Exception 같은 말로 끝나는 것만 쓴다. 메시지는 어디에도 남기지 않는다(exception_kind).
- 원문 로그 줄과 예외 메시지는 보내지 않는다.
- 마스킹(IP, 토큰, 이메일 치환)은 구현하지 않았다. mask()가 자리만 있고 지금은 입력을 그대로 돌려준다. 계획 문서도 마스킹 구현을 이번 일정에서 제외했다. 그래서 위 정규화가 유일한 방어선이고, 분석 기록에는 "마스킹 단계 없음"이 적혀 있다.

## 계획했지만 하지 않은 것

계획 문서(docs/plan/ai-first-4weeks.md)는 저장 데이터 설명 문서를 "테이블 설계"로 적었고, "임베딩과 pgvector는 11/22에 시간이 있을 때만 한다"고 적었다. 장애, AI 분석, 사람 판정, 런북 조각과 벡터를 담는 테이블은 만들지 않았다. 대신 AI 분석은 llm_runs.jsonl 파일에, 사람 판정은 docs/eval의 human-grades 파일에, 런북 조각 선택은 파일 기반 비교(scripts/eval)로 처리했다. 계획 문서의 "일정이 밀리면 줄이는 순서"는 RAG 범위 축소와 규칙 대 ML 축소를 말하며, 이 항목들을 제외한 별도의 이유는 문서에 적혀 있지 않다(미확인).

## 한계와 미확인

- app.jsonl과 Docker 로그에 회전이 있는지: 코드와 compose에서 회전 설정을 찾지 못했다. 2주차 회고가 같은 문제를 빚으로 적었다.
- 장애 행을 지우거나 오래된 것을 정리하는 코드는 확인하지 못했다.
- 운영 서버에서 실제로 쌓인 데이터의 양은 이 문서에서 측정하지 않았다(미확인).
- 파일 기록은 여러 조건으로 묻거나 합치는 질의가 어렵다. 장애와 사람 판정을 하나로 이어 보려면 지금은 사람이 run_id와 장애 번호로 맞춰야 한다.
