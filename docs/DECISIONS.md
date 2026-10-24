# DECISIONS — Manufacturing AX Fieldbook

> 이 문서는 **이 프로젝트(가짜연구소 13기)에 고유한 결정**만 담는다. 워크벤치 도구 자체(대시보드, 파이프라인, 온보딩, 계약, hook, 스킬, 개정 이력)의 설계는 `agent-workbench`의 `docs/DECISIONS.md`가 가진다(2026-10-24 이관). 이전 판의 전체 내용은 git 이력에 있다.

## 1. 목적과 범위

- 프로젝트: 가짜연구소 13기 *Manufacturing AX Fieldbook*. 열간단조 공정의 에너지 효율 문제를 조사하고, KAMP 데이터로 AX 도입 사례(전처리 → 절감 요인 분석 → 솔루션 제안 → 절감 예측)를 만든다.
- 병행 목표: 서브에이전트 오케스트레이션(Agentic AI)을 실습한다. 대시보드와 에이전트 도구는 `agent-workbench`를 쓴다.

## 2. 레포와 공개 정책

| 항목 | 결정 |
|---|---|
| 레포 | `pseudolab-13th`(이 프로젝트), 도구는 `agent-workbench`. 로컬은 `~/dev/` 아래 형제 폴더 |
| 소유자·공개 | `dpcivl` 개인 계정, **Public** |
| 라이선스 | MIT |
| 데이터 | KAMP 원본·가공 데이터는 **커밋하지 않는다** (`data/` gitignore). README에 다운로드 안내만 둔다 |
| 개인 자료 | 레포에 개인 평가·성향 자료나 그 해석을 넣지 않는다 |

## 3. 도메인 에이전트 (6개)

공통 에이전트(`pm-tracker`, `reviewer`, `fieldbook-writer`)와 hook·쓰기 가드 규칙은 워크벤치 문서를 따른다.

| 에이전트 | 모델 | 도구 | 쓰기 범위 |
|---|---|---|---|
| `domain-researcher` | sonnet | Read, Write, Glob, Grep, WebSearch, WebFetch | `docs/research/**` |
| `ax-strategist` | opus | Read, Write, Glob, Grep | `docs/ax/**` |
| `data-engineer` | sonnet | Read, Write, Edit, Bash, Glob, Grep | `src/pipeline/**`, `data/processed/**`, `docs/data/**` |
| `energy-analyst` | opus | Read, Write, Edit, Bash, NotebookEdit, Glob, Grep | `notebooks/**`, `docs/analysis/**` |
| `ml-modeler` | opus | Read, Write, Edit, Bash, NotebookEdit, Glob, Grep | `src/models/**`, `models/**`, `docs/models/**`, `results/**` |
| `savings-simulator` | sonnet | Read, Write, Edit, Bash, Glob, Grep | `docs/simulation/**`, `results/**` |

### 에이전트별 역할·산출물·완료 기준

| 에이전트 | 하는 일 | 남기는 것 | 완료 기준 |
|---|---|---|---|
| `domain-researcher` | 열간단조 에너지 소비 구조·손실 요인 조사, KAMP 후보 데이터셋 정리 | `docs/research/*.md`, `kamp-candidates.md` | 모든 주장에 출처·접근일, 후보 3개 이상 비교표 |
| `ax-strategist` | AX 유스케이스 후보, 우선순위, KPI, 데이터 요구사항 | `docs/ax/use-cases.md`, `kpi.md` | 유스케이스별 필요 데이터·기대효과·리스크, 선택 근거 |
| `data-engineer` | 원본을 재현 가능한 파이프라인으로 정제 | `src/pipeline/*`, `data/processed/*`, 데이터 사전, 품질 리포트 | 재실행 시 동일 출력, 행 수 변화 로그 |
| `energy-analyst` | 절감 요인 분석, 솔루션 후보 제안 | 노트북, `factors.md`, `solution-proposals.md` | 효과 크기·불확실성 표기, 상관/인과 구분, 반대 증거 |
| `ml-modeler` | 에너지 소비 예측 모델 | `src/models/*`, 모델 카드, `metrics.json` | 베이스라인 대비 개선, 시간순 분할, 누수 점검 통과 |
| `savings-simulator` | 솔루션 적용 시 kWh·비용·CO₂ 절감 예측, 민감도 | `docs/simulation/*`, 시나리오 결과, `metrics.json` | 가정 표(전력 단가·배출계수와 출처), 구간 추정, 민감도 |

## 4. 단계와 승인 지점

| 단계 | 에이전트 | 승인 지점 |
|---|---|---|
| P1 조사 | domain-researcher | **데이터셋 선택**(사용자가 후보 중 선택·다운로드) |
| P2 AX 도입 설계 | ax-strategist | 단계 종료 |
| P3 데이터 전처리 | data-engineer | 단계 종료 |
| P4 요인 분석·솔루션 제안 | energy-analyst | 단계 종료 |
| P5 예측·절감 분석 | ml-modeler → savings-simulator | 단계 종료 (외부 가정값 목록을 `reviewer`가 정리해 함께 확인) |

- `p3-data` 단계는 `data/raw/`가 있어야 시작할 수 있으므로 `phases[].requires_data: true`를 적어야 한다(워크벤치 개정 1.9). 이 도구는 프로젝트 파일을 대신 고치지 않는다.
- 단계 흐름, `project.yaml` 형식, 컨텍스트 문서, 승인과 실행 제어는 워크벤치 문서를 따른다.
