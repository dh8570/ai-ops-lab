# ai-ops-lab

장애 알림에 AI의 원인 분석을 뒤따르게 하고, 그 분석을 얼마나 믿을 수 있는지 채점표로 따져 본 4주 학습 프로젝트(2026-10-27 시작)입니다.

- 공개 사이트: https://dh8570.github.io/ai-ops-lab/ (장애 분석 기록, 채점표, 설계 그림, 문서)
- 배우려던 것 세 가지: (1) 어떤 문제를 AI로 푸는가 (2) AI는 어떻게 동작하는가 (3) 데이터를 어디에 저장해 어떻게 쓰는가
- 계획은 [docs/plan/ai-first-4weeks.md](docs/plan/ai-first-4weeks.md), 용어는 [docs/glossary.md](docs/glossary.md)에 있습니다.

## 문제와 접근

장애 알림이 "에러 발생" 한 줄만 알리면 받는 사람은 로그부터 뒤져야 합니다. 그래서 감시 프로그램(watcher)이 알림을 **먼저** 보내고, 그 뒤에 LLM(Ollama의 qwen2.5:7b)이 근거 요약을 읽고 요약, 원인 후보, 확인 항목을 **후속 알림**으로 보냅니다. AI가 느리거나 실패해도 기본 알림은 늦어지지 않습니다.

## 한눈에 보기: 실험 결과

시나리오 숫자는 모두 **합성**(실측이 아님)이고, 시나리오당 호출이 적어 방향만 믿습니다. 사람 채점은 정확성 0~2점이고 한 사람이 했습니다.

| 질문 | 결과 | 출처 |
| --- | --- | --- |
| 런북(점검 안내 문서)이 도움이 되나 | 도움이 된다. 합성 10칸 사람 정확성 평균이 런북 있음 1.4, 없음 0.6. 다만 런북의 DB 항목을 옮겨 적는 부작용이 있다 | [human-grades-v1](docs/eval/human-grades-v1.md) |
| 프롬프트 v2가 더 나은가 | 합성 새 시나리오에서는 정확성 1.75 대 0.75(v1)로 높았다. 실제 장애 모양에서는 0.17 대 0.67로 낮아 **폐기**했다 | [holdout2](docs/eval/human-grades-holdout2-t6b.md), [s16](docs/eval/human-grades-s16.md) |
| 런북을 원인 조각으로 골라 주면 나아지나 | 부분 효과. 비DB 시나리오의 DB 환각률이 100%에서 3.3%로 줄고 평균 입력 토큰은 1645에서 726으로 줄었다. 사람 정확성은 0.75에서 1.08이었지만 사전 기준(+0.5)에는 못 미쳤고, 둘째 원인이 근거 없는 "서버 리소스" 말로 바뀌었다. 채택하지 않았다 | [human-grades-t10](docs/eval/human-grades-t10.md) |
| 7B 모델의 한계 | 근거가 부족해도 "모른다"고 말하지 못한다. 진짜 기권("알 수 없음: 실제 이유")은 어느 조건에서도 0이었다 | [holdout2](docs/eval/human-grades-holdout2-t6b.md) |

## 구조

| 서비스 | 역할 | 실행 |
| --- | --- | --- |
| db | PostgreSQL 16. 방문 기록 | 기본 |
| app | Flask 방문 카운터. 요청마다 JSON 로그를 남긴다 | 기본 |
| watcher | 로그를 읽어 규칙 R1~R4로 장애를 판정하고 알림과 AI 분석을 보낸다 | 기본 |
| traffic | 평소 배경 트래픽(초당 5건) | 프로필 traffic |
| loadgen | 에러, 느림 같은 장애 주입기 | 프로필 load |
| explorer | 실행 기록을 보여 주는 탐험 사이트 | 프로필 explorer |
| fake-ollama | AI 합격 시험용 가짜 Ollama | 프로필 llmtest |

Ollama는 compose 밖의 별도 GPU 서버에서 돌고, watcher와 explorer는 설정된 주소로 부릅니다. microscope/는 모델 내부 값을 기록하는 학습용 엔진이며 compose에 없습니다.

## AI 분석의 안전장치

- 알림 먼저, 분석 뒤따름: 장애 시작(FIRING) 알림은 AI를 기다리지 않고 나가고, 분석은 별도 스레드에서 장애당 한 번 후속으로 보낸다.
- 시간 상한: AI 호출은 연결부터 응답 끝까지 총 30초(LLM_TIMEOUT_SEC). 실패하면 "AI 분석 실패(이유)" 한 줄을 보낸다.
- 원문을 보내지 않음: 숫자, 건수, 정규화한 경로, 예외 종류, 규칙 id, 프로브 결과 코드만 보낸다. 마스킹(치환)은 구현하지 않았고 자리만 있다([data-storage](docs/site/data-storage.md)).
- 기본은 꺼짐: LLM_ENABLED 기본값이 0이다. LLM_PROMPT_VERSION 기본은 v1이고 v1, v2가 아니면 시작을 거부한다.
- 그림자 모드: ANALYSIS_WEBHOOK_URL(https://)을 주면 AI 분석 알림만 그 채널로 간다. 운영 채널에는 가지 않는다.
- 위험한 조합은 시작 거부: LLM_ENABLED=1이고 운영 웹훅이 있는데 분석 웹훅이 없으면, LLM_ANALYSIS_ON_MAIN=1을 명시하지 않는 한 watcher가 시작하지 않는다.

## 실험으로 배운 것

1. 런북은 효과가 있지만, 런북에 없는 상황에서는 다른 장애 항목을 옮겨 적는다.
2. 합성 시나리오가 실제를 대표하지 못했다. v2는 합성에서 높고 실제 장애 모양에서 낮았다.
3. 자동 판정과 사람 판정은 다르다. 자동 판정은 방향 확인용이고 결정은 사람 채점으로 했다.
4. 후보는 결과를 보기 전에 정한 채택 기준으로 버렸다(v3 폐기, v2 폐기, 조각 선택 미채택).
5. 7B는 모르는 것을 모른다고 하지 않는다. 프롬프트로 풀리지 않을 수 있다(가설).

## 직접 실행해 보기

값이 들어가는 `.env`는 레포에 없습니다. 예시 파일을 복사해 값을 채웁니다(값은 직접 정하고, 커밋하지 않습니다).

```bash
cp .env.example .env          # POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB, APP_BIND_IP, NOTIFY_PROVIDER, NOTIFY_WEBHOOK_URL
docker compose up -d --build                              # db, app, watcher
docker compose --profile traffic up -d traffic            # 배경 트래픽
docker compose run --rm loadgen --rps 3 --error-rate 1.0 --duration 120   # 에러 장애 주입(R1)
docker compose --profile explorer up -d --build explorer  # 탐험 사이트(APP_BIND_IP가 비면 시작 거부)
```

시험(일회용 컨테이너에서 ruff와 pytest):

```bash
scripts/check-watcher.sh      # watcher, acceptance, eval
scripts/check-explorer.sh     # explorer
scripts/check-export.sh       # 공개 내보내기 안전 게이트
```

합격 시험은 실제 장애를 주입해 알림이 맞게 가는지 확인하며 수십 분이 걸립니다. 알림 시험은 `python3 scripts/acceptance/alerts.py`(`--quick`, `--scenario stop`), AI 시험(F·G·H·R4)은 [docs/acceptance/llm-scenarios.md](docs/acceptance/llm-scenarios.md)를 따릅니다. 공개 사이트 만드는 법은 [docs/site/publish.md](docs/site/publish.md)에 있습니다.

## 레포 지도

| 위치 | 내용 |
| --- | --- |
| app/ | Flask 방문 카운터 |
| watcher/ | 감지, 상태 전이, 알림, AI 분석(표준 라이브러리 중심), 런북 |
| explorer/ | 탐험 사이트(실행 기록 뷰어) |
| microscope/ | 현미경 엔진(학습용, 모델 내부 값 기록) |
| scripts/loadgen, acceptance, eval, export | 장애 주입기, 합격 시험, 채점 도구와 시나리오, 공개 내보내기 |
| docs/ | 계획, 회고, 채점 결과, 사이트 문서, 그림 |
| infra/, llm/, observability/, pipeline/ | 빈 자리(.gitkeep만 있음) |

## 문서

- 사이트 문서: [저장 데이터](docs/site/data-storage.md), [규칙 대 ML](docs/site/rules-vs-ml.md), [실제 장애 3건 읽는 법](docs/site/reading-real-incidents.md), [실행 기록 형식](docs/site/trace-schema.md), [공개 절차](docs/site/publish.md)
- 채점 결과(docs/eval): [런북 조각 선택 사람 채점](docs/eval/human-grades-t10.md), [실제 장애 모양 v1 대 v2](docs/eval/human-grades-s16.md), [새 보류 시나리오](docs/eval/human-grades-holdout2-t6b.md), [최신 점수판](docs/eval/scoreboard-20261123T022603Z.md)
- 회고: [1주차](docs/retros/2026-w01-retro.md), [2주차](docs/retros/2026-w02-retro.md), [A주(3주차)](docs/retros/2026-w03-retro.md), [느린 시나리오 조사](docs/retros/2026-10-19-slow-scenario-investigation.md)
- 계획과 맥락: [4주 계획](docs/plan/ai-first-4weeks.md), [PROJECT_CONTEXT](docs/PROJECT_CONTEXT.md), [용어집](docs/glossary.md)

## 한계와 후속

- 마스킹(IP, 토큰, 이메일 치환)은 구현하지 않았다. 지금의 방어는 근거 요약만 보내는 것이다.
- 계획했던 pgvector와 AI용 테이블은 만들지 않고 파일 기록과 사람 채점 파일을 썼다([data-storage](docs/site/data-storage.md)).
- 규칙과 ML의 비교 실험은 하지 않았다([rules-vs-ml](docs/site/rules-vs-ml.md)). 후속 실험 제안이 거기 있다.
- 토큰화 5단계(M1)와 현미경 층별 화면(M3~M5)은 이번 일정에서 제외했다.
- 운영 채널에서 AI 분석을 켜는 결정은 하지 않았다. 시나리오가 합성이고 표본이 작으며, 실제 장애 기록과 사람 채점이 더 필요하다.
- watcher 자체가 죽는 것은 감지하지 못하고, 앱 로그와 Docker 로그의 회전은 확인하지 못했다(2주차 회고의 빚).
