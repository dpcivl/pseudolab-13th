# DECISIONS — Manufacturing AX Fieldbook

> 상태: **승인됨** · 승인일 2026-10-11 · 개정 1.6 (2026-10-17, 12절 참조)
> `[1.5]` 표시는 개정 1.5에서 추가·변경된 내용이다.
> `[1.6]` 표시는 개정 1.6에서 추가·변경된 내용이다.
> 이 문서는 구현 전에 합의한 결정만 담는다. 여기 없는 것은 구현하지 않는다. 변경은 사전 보고 후 승인을 받아 이 문서를 먼저 고친다.

## 1. 목적과 범위

- 프로젝트: 가짜연구소 13기 *Manufacturing AX Fieldbook*. 열간단조 공정의 에너지 효율 문제를 조사하고, KAMP 데이터로 AX 도입 사례(전처리 → 절감 요인 분석 → 솔루션 제안 → 절감 예측)를 만든다.
- 병행 목표: 서브에이전트 오케스트레이션(Agentic AI)을 실습하고, 프로젝트 관리 대시보드를 다른 프로젝트에도 갈아끼울 수 있게 만든다.
- `[1.5]` 워크벤치 목표: **Streamlit 화면만으로** 프로젝트 정의 입력 → 에이전트·단계 구성 → 단계 실행·승인까지 진행할 수 있게 한다. 모든 에이전트가 같은 목표와 요구사항을 컨텍스트로 공유한다.
- `[1.6]` 확장 목표: 워크벤치를 **개인 프로젝트 전체를 관리하는 도구**로 넓힌다. 이 Mac의 로컬 워크벤치가 여러 프로젝트(앱, 학습·분석, 블로그, 도구)와 GitHub 저장소를 한 화면에서 다루고, 공개해도 되는 것만 내가 승인해 `agent.parkhyo.in`에 쇼케이스로 올린다. 비공개 진행 상황을 원격에서 보는 기능은 두지 않는다.

## 2. 레포와 공개 정책

| 항목 | 결정 |
|---|---|
| 레포 | `agent-workbench`(재사용 도구), `pseudolab-13th`(이 프로젝트). 로컬은 `~/dev/` 아래 형제 폴더 |
| 소유자·공개 | `dpcivl` 개인 계정, 둘 다 **Public** |
| 라이선스 | MIT |
| 커밋 이메일 | 현재 git 전역 설정 유지 |
| 데이터 | KAMP 원본·가공 데이터는 **커밋하지 않는다** (`data/` gitignore). README에 다운로드 안내만 둔다 |
| 실행 로그 | `.workbench/events*.jsonl`은 gitignore |
| 푸시 전 점검 | 두 레포에 `pre-push` 점검 (비밀값, 로컬 절대경로, 이메일 패턴). HEAD뿐 아니라 **푸시되는 커밋 범위의 추가분과 추가됐다 지워진 금지 파일**까지 검사한다 |
| 개인 자료 | 레포에 개인 평가·성향 자료나 그 해석을 넣지 않는다 |
| `[1.6]` 쇼케이스 | `agent.parkhyo.in`에는 프로젝트별로 `visibility: public`으로 지정한 것의 **허용 필드만** 올린다. 기본값은 비공개다. 올라간 내용은 영구 공개(캐시·아카이브 포함)로 간주하고, 올리는 것은 내가 직접 승인한다 (블로그의 "한 번 올라가면 회수 불가" 규칙과 같다) |
| `[1.6]` 개인 데이터 앱 | 개인 기록이 들어가는 앱(운동, 일정 등)은 공개로 지정하지 않는 것을 기본으로 한다. 지정해도 소개와 구조 설명만 허용 필드로 나간다 |

## 3. 구조

- **agent-workbench** (재사용): Streamlit 워크벤치(대시보드, `[1.5]` 정의 입력, 확정 사항 응답, 초안 검토, 실행 제어), 데이터 계약(스키마·검증기), 공통 에이전트 3개, hook(기록기, 쓰기 가드, `[1.5]` 단계 가드), 스킬 4개(`[1.5]` `project-bootstrap` 추가), 플러그인 매니페스트.
- **pseudolab-13th** (프로젝트): `CLAUDE.md`(도메인 맥락), 도메인 에이전트 6개, `.workbench/project.yaml`, `src/`, `notebooks/`, `docs/`, `[1.5]` `docs/context/`(컨텍스트 문서), `data/`(gitignore).
- **계약 폴더**: 각 프로젝트의 `.workbench/` (`project.yaml`, `events-YYYY-MM.jsonl`, `reviews/`, `[1.5]` `answers.yaml`, `proposal/`, `runs/`, `[1.6]` `checks.yaml`, `verify/`, `publish/`).
- `[1.6]` **관리는 로컬, 공개는 정적 파일**: 로컬 워크벤치(`localhost`)가 모든 관리·승인·실행을 맡고, 서버(AWS Lightsail, 블로그와 같은 인스턴스)에는 공개 정적 파일만 둔다. 서버에 로그인, 앱 실행, DB, 비공개 데이터가 없다. 서버 설정(nginx 서버 블록, 인증서, 쓰기 전용 키)은 사람이 `ubuntu` 계정으로 한 번 하고 워크벤치는 건드리지 않는다.
- `[1.6]` 데이터 모델은 여전히 `workspace > project`까지다. 홈·인박스는 저장된 상태가 아니라 등록된 프로젝트의 파일과 git에서 **읽을 때마다 계산**한 집계다.
- **등록부**: `~/.agent-workbench/workspace.yaml` (프로젝트 id와 경로). 레포에는 `workspace.example.yaml`만 둔다.
- 데이터 모델은 `workspace > project`까지만. 층·루틴 개념은 두지 않는다.

## 4. 에이전트 (9개)

오케스트레이터는 **메인 세션**이다. 서브에이전트는 다른 서브에이전트를 호출할 수 없다.

| 에이전트 | 모델 | 도구 | 쓰기 범위 |
|---|---|---|---|
| `domain-researcher` | sonnet | Read, Write, Glob, Grep, WebSearch, WebFetch | `docs/research/**` |
| `ax-strategist` | opus | Read, Write, Glob, Grep | `docs/ax/**` |
| `data-engineer` | sonnet | Read, Write, Edit, Bash, Glob, Grep | `src/pipeline/**`, `data/processed/**`, `docs/data/**` |
| `energy-analyst` | opus | Read, Write, Edit, Bash, NotebookEdit, Glob, Grep | `notebooks/**`, `docs/analysis/**` |
| `ml-modeler` | opus | Read, Write, Edit, Bash, NotebookEdit, Glob, Grep | `src/models/**`, `models/**`, `docs/models/**`, `results/**` |
| `savings-simulator` | sonnet | Read, Write, Edit, Bash, Glob, Grep | `docs/simulation/**`, `results/**` |
| `pm-tracker` | haiku | Read, Edit, Write, Glob, Grep | `.workbench/project.yaml`(상태 필드만), `docs/reports/**` |
| `reviewer` | opus | Read, Glob, Grep, Write | `.workbench/reviews/**` |
| `fieldbook-writer` | sonnet | Read, Write, Glob, Grep | `docs/fieldbook/**` |

- 공통 금지: `data/raw/**`, `.workbench/events*.jsonl`(hook만 기록), `.git/**`.
- 쓰기 범위가 있는 에이전트도 OS 임시 폴더(세션 scratchpad 포함)에는 쓸 수 있다. 보호 경로 규칙은 그대로다.
- **hook은 옵트인이다.** 폴더에 `.workbench/project.yaml`이 있을 때만 이벤트 기록기와 쓰기 가드가 동작한다. 없으면 아무것도 하지 않는다(기록, 차단, `.workbench/` 생성 없음).
- `[1.5]` **단계 가드**(`phase_guard`, `PreToolUse` `Agent`): 호출된 에이전트의 단계에 미확정 `decisions`가 있으면 호출을 거부한다(exit 2). 규칙은 6절. 옵트인과 fail-soft는 다른 hook과 같다.
- `[1.5]` **사용자 소유 파일**: `docs/context/**`, `.workbench/answers.yaml`, `.workbench/proposal/**`는 어떤 에이전트의 `write_scope`에도 넣지 않는다(쓰기 가드가 서브에이전트의 쓰기를 거부한다). 에이전트는 읽기만 한다. 수정 주체는 사용자(워크벤치 화면 또는 직접 편집)와, 사용자가 내용을 명시해 요청한 메인 세션뿐이다.
- 모델은 별칭으로 지정한다. 사용량 데이터(7-3)가 쌓이면 근거를 갖고 조정한다.
- 각 에이전트 명세는 같은 양식을 쓴다: `역할`, `읽는 것`, `남기는 것`, `완료 기준`, `하지 않는 것`, `도구`, `모델`, `쓰기 범위`.

### 에이전트별 역할·산출물·완료 기준

| 에이전트 | 하는 일 | 남기는 것 | 완료 기준 |
|---|---|---|---|
| `domain-researcher` | 열간단조 에너지 소비 구조·손실 요인 조사, KAMP 후보 데이터셋 정리 | `docs/research/*.md`, `kamp-candidates.md` | 모든 주장에 출처·접근일, 후보 3개 이상 비교표 |
| `ax-strategist` | AX 유스케이스 후보, 우선순위, KPI, 데이터 요구사항 | `docs/ax/use-cases.md`, `kpi.md` | 유스케이스별 필요 데이터·기대효과·리스크, 선택 근거 |
| `data-engineer` | 원본을 재현 가능한 파이프라인으로 정제 | `src/pipeline/*`, `data/processed/*`, 데이터 사전, 품질 리포트 | 재실행 시 동일 출력, 행 수 변화 로그 |
| `energy-analyst` | 절감 요인 분석, 솔루션 후보 제안 | 노트북, `factors.md`, `solution-proposals.md` | 효과 크기·불확실성 표기, 상관/인과 구분, 반대 증거 |
| `ml-modeler` | 에너지 소비 예측 모델 | `src/models/*`, 모델 카드, `metrics.json` | 베이스라인 대비 개선, 시간순 분할, 누수 점검 통과 |
| `savings-simulator` | 솔루션 적용 시 kWh·비용·CO₂ 절감 예측, 민감도 | `docs/simulation/*`, 시나리오 결과, `metrics.json` | 가정 표(전력 단가·배출계수와 출처), 구간 추정, 민감도 |
| `pm-tracker` | 이벤트·산출물 기반 상태 갱신, 주간 보고 | `project.yaml`(상태), `weekly-*.md` | 상태가 이벤트·산출물 존재 여부와 일치 |
| `reviewer` | 단계 종료 시 독립 검증 | `reviews/<phase>-<n>.json` | 판정, 지적 목록, 결론마다 반대 증거 1건 이상 |
| `fieldbook-writer` | 승인된 단계의 챕터 초안 | `docs/fieldbook/NN-*.md` | 수치마다 원본 링크, 승인된 내용만 반영 |

## 5. 스킬 (4개 `[1.5]`)와 단계 흐름

- `/project-init`: `.workbench/project.yaml` 생성, 등록부에 프로젝트 추가.
- `/run-phase <phase>`: 아래 흐름을 메인 세션이 실행.
- `/weekly-report`: `pm-tracker`가 사용하는 보고서 절차·형식.
- `[1.5]` `/project-bootstrap`: 컨텍스트 문서를 읽어 단계·에이전트·확정 질문의 **초안**을 `.workbench/proposal/`에 만든다(`draft`). 사용자가 승인하면 `project.yaml`과 `.claude/agents/`에 반영한다(`apply`). 서브에이전트가 아니라 메인 세션이 실행한다.
- `[1.5]` `/run-phase <phase> check`: 시작 전 점검만 읽기 전용으로 실행한다(상태·이벤트 변경 없음).

```
/run-phase
 1. pm-tracker      단계를 doing으로 갱신
 2. 단계 에이전트    승인된 명세 안에서 중간 확인 없이 실행 (독립 작업은 병렬)
 3. reviewer        검증, reviews/*.json 기록
 4. pm-tracker      단계를 review로 갱신, gate_requested 기록
 5. 사용자           승인 또는 수정 요청
    승인 → pm-tracker가 done으로 갱신, gate_approved 기록, fieldbook-writer가 챕터 초안 작성
    수정 → change_requested / change_approved 기록 후 2로
```

| 단계 | 에이전트 | 승인 지점 |
|---|---|---|
| P1 조사 | domain-researcher | **데이터셋 선택**(사용자가 후보 중 선택·다운로드) |
| P2 AX 도입 설계 | ax-strategist | 단계 종료 |
| P3 데이터 전처리 | data-engineer | 단계 종료 |
| P4 요인 분석·솔루션 제안 | energy-analyst | 단계 종료 |
| P5 예측·절감 분석 | ml-modeler → savings-simulator | 단계 종료 (외부 가정값 목록을 `reviewer`가 정리해 함께 확인) |

### 시작 전 점검과 컨텍스트 전달 `[1.5]`

- `/run-phase` 시작 시 사전 점검에 **확정 사항**을 포함한다: 단계에 `decisions` 키가 선언되어 있고(`[]`은 "확정할 것 없음"), 모든 항목에 `answers.yaml`의 답이 있어야 한다. 하나라도 어긋나면 상태를 바꾸지 않고 중단한다. 같은 규칙을 단계 가드 hook과 `pm-tracker`(`doing` 전이)가 검사한다.
- 단계 에이전트와 `reviewer` 프롬프트에는 **컨텍스트 문서 경로**(`context:`에 선언된 것)와 **확정된 답**을 그대로 넣는다. 에이전트는 산출물이 충족하는 `REQ-id`를 적고, 컨텍스트와 충돌하거나 다루지 않는 지점은 추측하지 않고 `미검증`·`확인 불가`로 남긴다.
- `reviewer`는 범용 점검으로 요구사항 대조(`category: requirements`)와 확정된 답과의 일치(`category: decisions`)를 확인한다. 미확정 상태로 실행된 단계는 `high` 지적이다.
- 답은 사용자만 쓴다. 메인 세션과 에이전트는 답을 추측하거나 대신 채우지 않는다.

### 프로젝트 시작 흐름 `[1.5]`

```
화면: 컨텍스트 문서 입력 → docs/context/*
claude -p /project-bootstrap draft   초안 생성 → .workbench/proposal/ (project.yaml, 에이전트는 건드리지 않음)
화면: 초안 검토·수정 → 승인
claude -p /project-bootstrap apply   승인된 초안만 project.yaml, .claude/agents/ 에 반영
화면: 확정 질문 응답 → 단계 실행·승인
```

- 초안에는 단계 목록, 에이전트 명세 초안(`tools`, `write_scope`, 완료 기준), 단계별 `deliverables`, 확정 질문, 각 항목이 근거로 삼은 `REQ-id`를 넣는다.
- `apply`는 초안과 승인 표시가 일치할 때만 실행한다. 초안에 `Bash` 도구나 `data/raw` 접근이 있는 에이전트가 있으면 화면에서 눈에 띄게 표시한다.
- 컨텍스트가 부족해 초안을 만들 수 없으면 추측하지 않고 부족한 항목을 보고한다.

## 6. 데이터 계약

### `project.yaml`

```yaml
project: {id, name, description}
agents:  [{id, role}]
phases:
  - id: p3-data
    name: 데이터 전처리
    status: todo | doing | review | blocked | done   # review = 사용자 승인 대기
    agents: [data-engineer]
    deliverables: [docs/data/data-dictionary.md, ...] # 완료 판단: 파일 존재 + 수정 시각
    gate: phase-end
    tasks: [{id, title, status: todo|doing|done, agent}]
    decisions:                # [1.5] 선택(run-phase는 필수로 요구). 시작 전 사용자가 확정할 질문. [] = 확정할 것 없음
      - {id: scope, question: "조사할 공정·설비는?"}
context:                      # [1.5] 선택. 모든 에이전트가 참고할 컨텍스트 문서
  - {path: docs/context/goal.md, title: 목표와 범위, agents: [domain-researcher]}   # agents 생략 = 모든 단계 에이전트
review:                       # 선택. 공통 reviewer가 읽는 프로젝트별 검토 설정
  sources: [docs/research/**] # 선택. 근거 대조를 위해 추가로 읽을 경로(상대 경로 글롭)
  checks:                     # 선택. 공통 기준에 더해 적용할 도메인 점검
    - {id: leakage, text: "...", phases: [p4-analysis]}   # phases 생략 = 모든 단계
fieldbook:
  title: Manufacturing AX Fieldbook   # 선택. 챕터 머리말의 문서 제목, 생략하면 project.name
```

- 공통 에이전트(`reviewer`, `fieldbook-writer`)는 범용이며, 프로젝트 고유 내용은 `review`, `fieldbook`에만 둔다. 생략하면 공통 기준만 적용한다.
- 상태의 단일 기록자는 `pm-tracker`. 다른 에이전트는 이벤트만 남긴다.
- 태스크는 얇게: 담당자·마감·우선순위 없음.

### 컨텍스트 문서 `[1.5]`

에이전트들이 같은 목표를 두고 일하도록 하는 사용자 소유 문서. 요구사항 관리 도구가 아니라 **참고 문서 묶음**이다. 경로는 `docs/context/`, 형식은 마크다운, 목록은 `project.yaml`의 `context:`.

| 문서 | 내용 |
|---|---|
| `goal.md` | 목표, 성공 기준, 범위와 비범위 |
| `requirements.md` | 요구사항·기능 정의. 항목마다 안정적인 ID (`- REQ-001: ...`) |
| `constraints.md` | 데이터·공개 정책, 도구·예산·일정 제약 |
| `glossary.md` | 도메인 용어와 약어 |
| `inputs.md` | 이미 있는 자료와 데이터의 위치, 이용 조건 |

- 우선순위, 담당자, 마감, 변경 이력 필드는 두지 않는다(9절). 변경 이력은 git이 남긴다.
- 공개 레포에 커밋되므로 개인정보, 로컬 절대경로, 비공개 자료를 넣지 않는다. 푸시 전 점검이 같은 규칙을 검사한다.
- `REQ-id`는 삭제하지 않고 폐기 표시만 한다(산출물이 인용하기 때문).

### `answers.yaml` `[1.5]`

확정 질문의 답을 담는 사용자 소유 파일. `pm-tracker`가 쓰는 `project.yaml`과 분리해 단일 기록자 규칙과 쓰기 충돌을 피한다.

```yaml
answers:
  p1-research:
    scope: "가열로와 프레스, 전력만. 보조 설비는 제외"
```

- 질문(`decisions[].id`, `question`)은 `project.yaml`, 답은 `answers.yaml`이다. 답이 없거나 공백이면 **미확정**이다.
- `answers.yaml`에 있지만 질문이 없는 키는 검증 경고, 질문이 있는데 답이 없는 것은 오류가 아니라 미확정이다.

### `.workbench/proposal/`, `.workbench/runs/` `[1.5]`

- `proposal/`: `project-bootstrap draft`의 결과(`proposal.yaml`, `agents/*.md`, `summary.md`). 실제 구성에는 반영되지 않은 임시 파일이며 `apply` 후에도 남긴다. gitignore 대상.
- `runs/`: 화면이 띄운 실행의 상태(`<run-id>.json`: 슬래시 명령, 단계, 시작·종료 시각, 비용 상한·실제 비용, 도구 호출 수, 호출된 에이전트, 오류)와 구조화된 진행 로그(`.log`: 에이전트 호출, 쓰는 파일 경로, `Bash` 실행 여부만). gitignore 대상이며 프롬프트와 도구 입력은 저장하지 않는다. 최종 보고는 사용자가 읽어야 하므로 절대경로·이메일·비밀값 패턴을 마스킹해 `<run-id>.result.md`에 둔다.
- 활성 실행의 잠금은 `.workbench/runs/active.lock`이다.

### 프로젝트 메타와 앱 개발 계약 `[1.6]`

```yaml
project:
  id: hi-stronglifts
  name: ...
  description: ...
  kind: app | analysis | blog | tool      # [1.6] 선택. 홈의 분류와 부트스트랩 템플릿 선택에 쓴다
  repo: dpcivl/hi-stronglifts             # [1.6] 선택. GitHub owner/name
  visibility: private | public            # [1.6] 선택, 기본 private
verify:                                    # [1.6] 선택. 단계 검증 때 실행할 명령 (사용자가 직접 적는다)
  - flutter analyze
  - flutter test --coverage
showcase:                                  # [1.6] 선택. visibility: public일 때만 의미가 있다
  include: [intro, timeline, decisions, reviews, fieldbook]   # agents는 기본 끔
  intro: docs/showcase/intro.md           # 사용자가 직접 쓴 소개 문단
  method: docs/showcase/method.md         # 사용자가 직접 쓴 "일하는 방식"
  decisions: docs/DECISIONS.md
```

- `workspace.yaml`의 `projects[]`는 `{id, path}`이거나, 저장소가 아직 없는 예정 프로젝트 `{id, name, planned: true}`다. 예정 프로젝트는 홈에 점선 카드로만 보인다.
- **게이트 값 추가**: `design-approval`(사용자가 설계 문서를 승인하면 끝나는 단계), `device-check`(사용자가 실기기 결과를 기록하면 끝나는 단계). 기존 `dataset-selection`, `phase-end`는 그대로다.
- **`agents: []`인 단계**를 허용한다(사람만 하는 단계, 주로 `device-check`). `run-phase`는 에이전트 실행을 건너뛰고 점검 후 바로 `review`로 올린 뒤 게이트를 요청한다.
- **`verify`**: 사용자 소유 설정이다. 에이전트는 명세에 `verify`를 제안할 수 있지만 초안 승인 없이는 반영되지 않는다. 각 항목은 인자 배열로 쪼개 셸 없이 실행한다(8절 앱 개발 프로필).
- **`.workbench/checks.yaml`** (사용자 소유, 커밋한다, `answers.yaml`처럼 에이전트는 쓸 수 없다):

```yaml
checks:
  <feature>:
    <item-id>: {title: "세트 완료 후 알림이 오는가", how: "화면을 끄고 휴식 시간이 끝날 때까지 기다린다", result: untested | pass | fail, note: ""}
```

- **`.workbench/verify/<phase>-<n>.json`** (로컬 전용, gitignore): `{commands: [{argv, exit, seconds}], passed, started_at}`. 같은 이름의 `.log`에 출력을 둔다. `reviewer`가 읽는 근거 파일이다.

### 공개 쇼케이스 계약 `[1.6]`

- **고정 문구는 사용자가 직접 쓴다**: 소개 문단(`showcase.intro`)과 "일하는 방식"(`showcase.method`)은 사용자가 쓴 문서만 그대로 들어간다. 생성기와 에이전트는 공개 문구를 새로 쓰거나 다듬지 않고, 허용 필드를 옮기기만 한다. 두 문서를 지정하지 않으면 해당 칸은 비워 두고 게시 화면에 경고한다. 공개 문구의 어투 기준은 블로그 `CLAUDE.md`의 발행 어투·AI 티 규칙(`~다`, 방어적 해명 금지, 미래 약속 금지)을 따르며, 게시 전 사람이 읽는 것으로 확인한다.
- **읽는 것(허용 목록)**: `project.name`·`description`·`kind`, `showcase.intro`·`showcase.method` 문서, 단계의 id·이름·`status`(`done`인 것만 타임라인에 표시), `showcase.decisions` 문서, `reviews/*.json`의 판정·지적 수·`counter_evidence_count`, `docs/fieldbook/*.md`, (켠 경우) 에이전트 id·역할·도구.
- **읽지 않는 것**: `events*.jsonl`, `runs/`, `answers.yaml`, `proposal/`, `verify/`, `checks.yaml`, 비용, git 상태, `src/`, `data/`, 프롬프트·응답. 생성기가 이 경로들을 열지 않도록 코드에서 허용 목록 밖은 접근하지 않는다.
- **산출**: `.workbench/publish/site/`(HTML과 정적 JSON)와 파일 목록·해시 `manifest.json`. 마지막으로 게시한 목록은 `.workbench/publish/published.json`에 둔다(둘 다 gitignore).
- **자동 검사(하나라도 걸리면 게시 불가, 실패 시 닫힘)**: 산출물 전체에 마스킹 규칙(`wbcommon.mask_text`)을 적용했을 때 바뀌는 곳이 없음(절대경로, 이메일, 비밀값 패턴), 비공개 프로젝트의 id·이름·저장소 이름이 한 글자도 나오지 않음, 금지 필드 이름(`cost`, `usd`, `error`, `answers` 등)이 없음, 외부 스크립트 로드 없음, 크기 상한.

### `events-YYYY-MM.jsonl` (추가 전용, 삭제 안 함)

| 필드 | 설명 |
|---|---|
| `v` | 스키마 버전 |
| `ts` | ISO 8601 시각 |
| `event` | `agent_start`, `agent_stop`, `agent_error`, `gate_requested`, `gate_approved`, `change_requested`, `change_approved` |
| `session_id`, `agent_id`, `agent` | hook이 제공. 오케스트레이터 이벤트의 `agent`는 `orchestrator` |
| `phase` | `project.yaml`에서 `doing`인 단계로 파생한다. `doing`이 없고 `review` 상태인 단계가 **하나뿐이면** 그 단계, 그 외에는 `null`. 대시보드는 `null` 이벤트를 같은 세션의 직전 게이트 이벤트의 단계로 추정해 귀속한다(원본은 바꾸지 않고 추정 표시). |
| `gate` | 게이트 이벤트에만 값 (예: `dataset-selection`) |
| `summary` | 응답 앞 200자, 절대경로 마스킹 (선택) |
| `rev` | 프로젝트 git 짧은 해시, 없으면 null |
| `usage` | `agent_stop`에만: `{model, input_tokens, output_tokens, cache_creation_input_tokens, cache_read_input_tokens}`, 추출 실패 시 null. 입력량의 대부분이 캐시 토큰이라 두 캐시 필드를 함께 기록한다 |

- 프롬프트·응답 원문 전체는 기록하지 않는다. 소요 시간은 시작·종료 이벤트를 `agent_id`로 짝지어 대시보드가 계산한다.
- 종료 이벤트가 없는 `agent_start`는 대시보드가 **정체**로 표시한다.

### `reviews/<phase>-<n>.json`

`verdict`(`pass` | `needs_change`), `findings[{category, severity, resolved}]`, `counter_evidence_count`. 커밋 여부는 구현 단계에서 정한다.

- `severity`: `high` | `medium` | `low`. `category`는 자유 문자열.
- `pass`는 `counter_evidence_count`가 1 이상이고 미해결(`resolved: false`) `high` 지적이 없을 때만 유효하다.
- 지적 상세 설명은 같은 폴더의 `<phase>-<n>.md` 요약에 둔다(JSON에는 상세 필드 없음).

### 산출물 배치 규칙

- `deliverables`에는 구체 경로나 글롭(`*`, `**`)을 쓸 수 있고, 대시보드가 글롭을 펼쳐 존재 여부와 수정 시각으로 완료를 판단한다.
- 확정한 파일 이름: `docs/research/energy-structure.md`, `docs/data/quality-report.md`, `docs/models/model-card.md`, `notebooks/*.ipynb`, `results/p5-forecast/scenario-*`.
- `results/p5-forecast/metrics.json`은 `ml-modeler`가 `model` 키, `savings-simulator`가 `savings` 키만 쓴다. KPI 카드는 이 두 키를 읽으며 별도 스키마는 두지 않는다.
- 리뷰(`.workbench/reviews/`)와 챕터(`docs/fieldbook/`)는 단계 산출물 목록에 넣지 않고, 대시보드가 각각 별도로 읽는다.

## 7. 운영 방식

1. 보고는 **결론·추천 → 근거 → 되돌릴 수 있는지** 순서. 결정 요청은 한 번에 3개 이하, 선택지는 3개 이하. 어조는 건조하고 직접적으로.
2. 승인된 명세 안에서는 에이전트가 중간 확인 없이 진행한다. 사용자는 승인 지점에서만 호출된다. 명세·범위·스키마·공개와 관련된 변경은 **사전 보고 후 승인**.
3. 에이전트가 맡는 것: 상태 기록, 보고서 포맷, 문서 초안, 반복 전처리. 사용자가 쥐는 것: 데이터셋 선택, 요인 해석, 솔루션 판단. `reviewer`는 결론마다 반대 증거를 붙인다.

## 8. 대시보드

- **Streamlit**, 로컬 전용. 실행: 등록부의 프로젝트 목록에서 선택.
- 화면: 개요(단계 진행판, "내가 해야 할 일"=`review` 상태), 에이전트 타임라인(정체 표시), 산출물 목록, 리뷰 현황, 운영 지표(소요 시간, 승인 대기, 재작업, 사용량), KPI 카드(`metrics.json`).
- `[1.5]` 추가 화면: **프로젝트 정의**(컨텍스트 문서 편집), **확정 사항**(질문 응답), **초안 검토**(`project-bootstrap` 초안 확인·수정·승인), **실행**(단계 실행, 승인, 수정 요청, 진행 상황, 비용).
- `[1.5]` **쓰기 범위**(개정 1의 "읽기 전용"을 대체): 대시보드가 직접 쓰는 것은 `docs/context/**`, `.workbench/answers.yaml`, `.workbench/proposal/`의 초안 파일 편집과 승인 표시(`approval.json`), `.workbench/runs/`뿐이다. 단계 상태, 이벤트, 리뷰, 에이전트 명세, `project.yaml`은 직접 쓰지 않고 `claude -p`로 실행한 스킬과 에이전트가 쓴다. 파일은 임시 파일에 쓴 뒤 교체하고, 활성 실행이 있으면 편집을 막는다.

### 실행 제어 `[1.5]`

- 대시보드는 `claude -p`를 로컬 백그라운드 프로세스로 실행한다: `/agent-workbench:run-phase <phase>`, `... check`, `... approve`, `... revise <reason>`, `... revise confirm`, `/agent-workbench:project-bootstrap draft|apply`. 실행 상태는 `runs/`에 파일로 남기고 화면은 이를 주기적으로 읽는다.
- 한 번에 한 건만 실행한다(`doing` 최대 1개 규칙과 같다). 실행 중에는 편집과 새 실행을 막는다.
- **승인은 사용자가 버튼을 직접 눌렀을 때만** 실행한다. `approve`와 `revise confirm`은 확인 단계를 한 번 더 거친다. 화면은 대신 승인하지 않는다.
- 권한: 권한 우회(`--dangerously-skip-permissions`)는 쓰지 않는다. 실행마다 대상 단계 에이전트 명세의 `tools`에서 허용 목록(`--allowedTools`)을 만들고, 실행당 비용 상한(`--max-budget-usd`)을 반드시 지정한다. 상한 값은 사용자가 화면에서 정한다. 기본값(USD): 점검·초안 점검·반영·수정 요청 1, 초안 생성 3, 단계 승인 2, 단계 실행·수정 후 재실행 5. 제한 시간 기본 45분. 허용 목록은 그 실행이 시작할 수 있는 에이전트 명세의 `tools` 합집합과 메인 세션의 `Read`, `Glob`, `Grep`이다. 시작 전 점검(상태, 앞 단계, 확정 사항, 에이전트 명세, 승인 유효, 다른 실행 없음)을 통과해야 버튼이 눌린다. 승인과 수정 후 재실행은 확인 체크박스가 필요하다.
- 실행 중인 프로세스를 중단할 수 있다. 중단되면 단계는 `doing`으로 남고 `run-phase`의 이어서 실행으로 재개한다.
- 비대화형 실행은 사용자에게 되묻지 못한다. 명세가 부족하면 멈추고 사유를 보고하며, 화면은 그 보고를 그대로 보여 준다.
- 운영 지표(오케스트레이션)와 프로젝트 지표(모델 정확도, 절감량)를 구분한다.

### 프로젝트 홈과 인박스 `[1.6]`

- **프로젝트 홈**: 등록부의 모든 프로젝트를 카드로 보여 준다(이름, `kind`, 저장소, 최신 태그, 브랜치, 진행률, 다음 할 일, 마지막 커밋). 진행률은 단계 완료 수(앱은 기능 수). 프로젝트 상세는 지금의 화면(개요, 정의, 초안 검토, 확정 사항, 실행, ...)을 그대로 쓰고 앱 개발 프로필 탭이 더해진다.
- **인박스**: 모든 프로젝트에서 **내 결정을 기다리는 것**만 모은다. 종류: 단계·설계 승인, 확정 필요, 실기기 검증, 커밋·푸시, 초안 검토, 저장소 연결, 공개 게시. 항목마다 해당 화면으로 가는 링크가 있고, 에이전트가 대신 처리하지 않는다. 집계는 매번 파일과 git에서 계산하며 인박스 자체는 저장 상태가 없다.
- **git 읽기**: 홈은 프로젝트마다 `git`을 읽기 전용 인자 배열로 실행한다(`status --porcelain`, `describe --tags --abbrev=0`, `log -1`, 브랜치, `origin`과의 앞섬·뒤처짐). 결과는 짧게 캐시한다. 저장소가 없거나 `git`이 실패한 프로젝트는 "확인 불가"로 표시하고 나머지는 보여 준다.
- **프로젝트 추가**: GitHub 연결(로컬 `gh` 로그인 사용), 저장소 선택 또는 새 저장소 생성, 유형 선택, 작업 폴더(없으면 clone), 정의 입력, 초안 검토 순서다. 저장소 생성과 clone은 확인 단계를 거치고 에이전트가 하지 않는다. 기존 `CLAUDE.md`가 있으면 컨텍스트 문서의 출발점으로 가져올 수 있다(복사만 하고 원본은 바꾸지 않는다). 구현 규칙: 실행할 단계를 화면에 순서대로 적고 확인 체크 뒤에만 실행하며(공개 저장소 생성은 별도 확인), 첫 실패에서 멈추고 자동으로 되돌리거나 지우지 않는다. 작업 폴더는 홈 폴더 아래의 새 폴더·빈 폴더·같은 저장소의 기존 복제본만 허용한다. 프로젝트 파일 생성과 등록부 항목 추가는 `project-init` 도우미를 그대로 재사용한다. 등록부의 예정 항목을 고르면 같은 id로 실제 항목이 되고 예정 항목은 줄 단위로 지운다(실패하면 원래 내용으로 복원).

### 앱 개발 프로필 `[1.6]`

`project.kind: app`인 프로젝트에 적용한다. 앱 개발은 기능 1개가 계속 반복되는 구조라서 다음을 더한다. 에이전트 지침(설계, 구현, QA, 리뷰 기준)은 프로젝트가 이미 가진 것을 유지하고 워크벤치 연결(`write_scope`, 게이트)만 얹는다.

1. **기능 = 단계 3개**: `<기능>-design`(게이트 `design-approval`, `coder`), `<기능>-build`(`phase-end`, `coder`·`qa`, 끝에 검증 실행), `<기능>-device`(`device-check`, `agents: []`). 사용자의 두 번의 중간 승인(설계 승인, 실기기 확인)이 게이트에 대응한다.
2. **기능 추가**: `/project-bootstrap add <기능 설명>`은 위 단계 3개의 초안을 만들고, 같은 승인·반영 흐름을 거쳐 `project.yaml` **끝에 추가**한다. 이미 있는 단계는 어떤 상태든 수정하지 않는다. 추가 초안은 새 단계 id만 허용하고 기존 id와 겹치면 오류다. (1.5의 "모든 단계가 `todo`일 때만 반영" 규칙은 최초 구성에만 적용한다.)
3. **검증 단계**: `verify: true`인 단계(`<기능>-build`)는 에이전트가 모두 끝난 뒤, 리뷰 전에 `run-phase`가 **검증 도구**(`python -m agent_workbench.verify run`)를 실행해 `project.yaml`의 `verify` 명령을 순서대로(에이전트가 아니라 도구가) 돌리고 `.workbench/verify/`에 기록한다. `reviewer`는 이 파일을 읽어 판정한다. 마지막 검증이 실패했거나 없으면 승인할 수 없다(화면의 승인 버튼이 꺼지고 `run-phase approve`도 중단한다). 명령은 사용자가 적은 `verify` 목록에서만, 셸 없이, 첫 실패에서 멈추며 실행한다. 한 번의 검증은 전체 540초(명령당 기본 300초) 안에 끝나야 한다(Bash 도구 한 번의 호출 상한 10분 안에서). [개정 1.6 구현 중 변경: 처음에는 "화면이 실행"이라고 적었으나, 검증이 리뷰어의 판정보다 먼저 끝나야 해서 `run-phase`의 한 단계로 옮겼다]
4. **실기기 체크리스트**: 설계 문서가 확인 항목 후보를 제안하면 사용자가 `checks.yaml`에 옮긴다. `<기능>-device`는 해당 기능의 항목이 모두 `pass`일 때만 승인된다. `fail`이면 수정 작업 후보로 인박스에 올린다. 에이전트는 이 결과를 쓰지 않는다.
5. **Flutter 템플릿**: `kind: app`이고 스택이 Flutter이면 부트스트랩 초안의 기본 `write_scope`는 `lib/**`, `test/**`, `docs/design|logs|reviews/**`다. `pubspec.yaml`·`pubspec.lock`은 명시적으로 넣은 경우만, `android/**`·`ios/**`는 해당 기능이 네이티브 연동을 요구하고 사용자가 초안에서 승인한 경우만 허용한다(점검에서 경고).
6. **리뷰어와 git 분리**: 기존 앱 프로젝트의 `reviewer`가 맡던 커밋·푸시·병합·태그는 사람이 승인하는 화면 동작으로 옮긴다(아래). 에이전트의 `git push/commit` 금지는 그대로다.

### git 작업 `[1.6]`

로컬 화면이 직접 실행하는 동작이다. 모두 인자 배열로 실행하고 셸을 쓰지 않으며, 각각 확인 체크박스가 필요하다.

| 동작 | 규칙 |
|---|---|
| 커밋 | 변경 파일 목록과 diff 요약을 보여 주고, 사용자가 확인한 **파일 경로를 하나씩 지정**해 스테이징한다(`add -A` 금지). 메시지는 구현 로그에서 제안하고 편집할 수 있다. |
| 푸시 | 현재 브랜치만. 강제 푸시 금지. 저장소의 `pre-push` 점검(있으면)과 비밀값 패턴 점검을 통과해야 한다. |
| 병합·태그 | 기능 브랜치를 `main`에 병합하고 `v<숫자>.<숫자>.<숫자>` 형식의 태그만 허용한다. `main` 푸시는 별도 확인이다. |

- 인증은 이 Mac의 `git`·`gh` 로그인을 쓴다. 워크벤치는 토큰을 저장하지 않는다.
- 실패하면 출력을 그대로 보여 주고 아무것도 되돌리지 않는다(자동 `reset`, `clean` 없음).

### 공개 쇼케이스 `[1.6]`

- **화면(로컬)**: '공개 게시'. 프로젝트별 공개 범위(`visibility`)와 `showcase.include`를 고르고, 이번에 올라갈 내용(추가·변경·삭제, 마지막 게시 대비)과 자동 검사 결과, 공개 화면 미리보기를 보여 준다. **"인터넷에 영구 공개되어도 괜찮다" 체크와 승인 버튼을 눌러야** 게시된다. 자동 검사가 하나라도 걸리면 승인 버튼은 꺼진다. 단계가 승인된 공개 프로젝트가 있으면 인박스에 '공개 게시' 항목이 생긴다(자동 게시는 하지 않는다).
- **전송**: 생성된 정적 파일을 `rsync`로 Lightsail의 `/var/www/agent.parkhyo.in/releases/<릴리스 id>/`에 올리고, 서버 쪽 `activate-release`가 심볼릭 링크를 바꾼다(블로그 배포와 같은 원자적 교체·롤백, 이전 릴리스 5개 보존). 키는 이 디렉터리에만 쓸 수 있게 `deploy-gate`와 같은 방식(`command=` 제한, `rrsync -wo -munge`)으로 묶은 **전용 키**이고 블로그 키와 분리한다.
- **서버**: 블로그와 같은 인스턴스에서 `agent.parkhyo.in` 서버 블록, 인증서(`certbot -d agent.parkhyo.in`), 별도 디렉터리와 키를 쓴다. 정적 파일만 서빙하므로 로그인, 앱 프로세스, DB가 없다. 설정 파일 초안은 `agent-workbench/deploy/agent-site/`에 둔다.
- **비공개로 되돌리기**: `visibility`를 `private`으로 바꾸면 다음 게시에서 해당 프로젝트가 삭제 항목으로 표시되고 승인 후 사라진다. 이미 퍼진 사본은 회수할 수 없다.
- **Mac이 꺼져 있어도** 쇼케이스는 마지막 게시 내용 그대로 보인다.

### 구현 순서 `[1.6]`

1. 데이터 모델(`kind`, `repo`, `visibility`, 예정 프로젝트)과 **로컬 프로젝트 홈·인박스**. 웹이 없어도 바로 쓸모가 있다.
2. **프로젝트 추가**(`gh` 연동, clone, 가져오기).
3. **앱 개발 프로필**: 새 게이트, 빈 `agents` 단계, `add`, 검증 실행, `checks.yaml`, git 작업, Flutter 템플릿.
4. **공개 게시**: 생성기, 자동 검사, 미리보기·승인 화면, 전송.
5. **서버 설정**(사람이 수행): 서버 블록, 인증서, 전용 키, `deploy/agent-site/` 문서.

## 9. 범위에서 제외한 것

Notion·Slack 등 MCP 연동, 픽셀 오피스형 시각화, 층·루틴 같은 비프로젝트 단위, 프로젝트 레지스트리의 일반 편집 UI(수정·삭제·재정렬. `[1.6]` 8절 '프로젝트 추가'가 항목을 **추가**하고 예정 항목을 실제 항목으로 **바꾸는 것**만 예외), 풀 PM 모델(담당자·마감·우선순위). 실제 필요가 생길 때 별도 결정으로 다시 연다. `[1.5]` 추가 제외: 요구사항의 우선순위·담당·마감·변경 이력 관리, 원격·다중 사용자 접근, 대시보드에서 단계 상태·이벤트·리뷰를 직접 편집하는 기능. `[1.6]` 제외 해제: 정적 스냅샷 공유(공개 쇼케이스로 허용, 8절). 계속 제외: **비공개 진행 상황의 원격 보기**(폰·웹), 웹·폰에서의 승인·답 입력·실행 요청, 서버 쪽 로그인·앱·DB, 에이전트의 `git push/commit`, 쇼케이스의 자동 게시.

## 10. 알려진 한계

- **쓰기 범위 강제는 `Write`/`Edit`/`NotebookEdit`에 대해서만 완전하다.** (`Bash`의 알려진 사각지대 예: `cd data/raw && rm x`, `find ... -delete`, `git clean -fdx`, `python -c "os.remove(...)"`) `Bash`가 있는 에이전트(`data-engineer`, `energy-analyst`, `ml-modeler`, `savings-simulator`)는 셸로 경로 제한을 우회할 수 있다. 보완책: `Bash` 호출에서 보호 경로(`data/raw`, `.workbench/events`, `.git`)를 문자열로 감지해 차단하는 best-effort hook, 그리고 `reviewer`의 변경 파일 점검. `reviewer`에는 `Bash`를 주지 않는다.
- `[1.5]` **화면의 실행 버튼은 로컬 코드 실행 권한이다.** `claude -p`가 사용자 계정의 권한으로 도구를 쓴다. 대시보드는 `127.0.0.1`에만 열고 다른 호스트에 노출하지 않는다. 허용 목록은 에이전트 명세의 `tools` 수준이라 `Bash`가 있는 에이전트는 경로 제한을 우회할 수 있다(위 항목과 같다).
- `[1.5]` 비용은 실행당 상한으로만 통제한다. 점검 한 번에도 비용이 든다(실측 $0.28, 11절 7). 터미널에서 직접 연 세션과 화면의 실행이 동시에 같은 프로젝트를 쓰는 것은 막지 못한다(잠금은 화면 실행끼리만).
- `[1.5]` 진행 표시는 `claude -p`의 출력 형식에 의존해 깨질 수 있다. 실패하면 이벤트 로그(hook)가 진행의 기준이다.
- `[1.5]` `project-bootstrap` 초안은 모델이 만든 명세 초안이다. 에이전트의 `tools`와 `write_scope`는 보안 경계이므로 사용자가 검토하고 승인해야 반영된다. 초안의 품질은 컨텍스트 문서의 품질에 달려 있다.
- `[1.6]` **공개는 되돌릴 수 없다.** 쇼케이스에 올라간 내용은 캐시·아카이브·스크래퍼에 남을 수 있다. 방어선은 허용 목록 생성, 자동 검사, 미리보기, 내 승인의 네 겹이고, 생성기의 버그나 허용 필드 안에 들어 있는 민감한 문장(예: 결정 이력 본문)은 자동 검사가 못 잡을 수 있다. 그래서 승인 때 사람이 읽는 것이 마지막 방어선이다.
- `[1.6]` 쇼케이스 서버는 블로그와 같은 인스턴스다. 서버에는 공개 파일만 있으므로 유출될 비공개 정보는 없지만, 인스턴스가 뚫리면 쇼케이스와 블로그의 내용이 바뀔 수 있다. 전용 키와 쓰기 전용 제한으로 게시 경로의 권한을 줄일 뿐 인스턴스 자체의 보안은 블로그 문서(`deploy/README.md`)의 범위다.
- `[1.6]` git·GitHub 동작은 이 Mac의 `git`·`gh` 로그인에 의존한다. 홈의 git 읽기는 프로젝트 수에 비례해 느려질 수 있어 캐시한다. `verify` 명령은 사용자 권한으로 실행되는 임의 명령이므로 사용자가 적은 목록만 실행하고 에이전트가 바꿀 수 없다.
- `[1.6]` 실기기 확인은 사람이 한다. 알림, 부팅 후 재등록, 위젯, 터치 동작은 에이전트가 확인할 수 없고, 체크리스트는 사람의 기록일 뿐 검증이 아니다.
- 표본이 작다(사용자 1명, 에이전트 9개). 운영 지표는 기술 통계 수준이다.
- `usage` 추출은 트랜스크립트 형식에 의존해 깨질 수 있다. 실패는 `null`로 두고 핵심 스키마에는 영향이 없게 한다.

## 11. 구현 전 검증 항목과 결과 (결정 아님, W3 실측 반영 2026-10-11)

| # | 항목 | 결과 | 구현에 미치는 영향 |
|---|---|---|---|
| 1 | 서브에이전트 실패가 hook으로 들어오는지 | **부분 확인.** 존재하지 않는 에이전트 유형을 호출하면 `PostToolUseFailure`(matcher `Agent`)가 발화하고 `agent_error`가 기록된다. 이때 `agent_id`는 없다(`null`). **서브에이전트가 실행 도중 실패하는 경우는 아직 확인하지 못했다** | `agent_error`의 `agent_id`를 `null` 허용으로 계약을 맞췄다(12절). 실행 중 실패는 정체 표시 폴백이 담당한다 |
| 2 | 트랜스크립트에서 모델명·토큰 추출 | **확인.** 라이브 세션에서 `agent_stop`의 `usage`(모델, 입력, 출력, 캐시 2종)가 기록됨. 같은 요청의 중복 항목은 `requestId`로 제거 | 비공개 형식이므로 실패 시 `null` 유지는 그대로 |
| 3 | 서브에이전트의 스킬 사전 로드 | **확인.** `pm-tracker`의 `skills: [weekly-report]`가 로드됨 | 사전 로드된 스킬이 요청에 없는 작업을 유발했다(주간 보고서를 쓰려 함). 스킬 앞머리에 적용 조건을 추가해 해소를 재시험으로 확인했다 |
| 4 | 플러그인 구조와 소비 방식 | **부분 확인.** `claude plugin validate`가 마켓플레이스와 `plugin.json`을 통과시켰고, `--plugin-dir`로 로드한 세션에서 `/agent-workbench:run-phase`, `agent-workbench:*` 에이전트, hook이 모두 동작했다. **마켓플레이스 경유 영구 설치는 시험하지 않았다** | 설치 문서(README)는 `--plugin-dir`을 검증된 방법으로, 마켓플레이스 설치를 미검증으로 표기한다 |
| 5 | `reviews/` 커밋 정책 | 미정 | 사용자 결정 |
| 6 | `phase` 귀속 | **문제 확인 후 해결(12-1 A안).** 승인 흐름에서 단계가 `doing`을 벗어난 뒤 기록되는 이벤트의 `phase`가 `null`이 되었다 | 파생 규칙에 `review` 단계 폴백과 대시보드 추정 귀속을 추가했다(12절 1.2) |
| 7 | `claude -p`로 스킬 실행 (2026-10-11 실측) | **확인.** `--plugin-dir`로 플러그인과 스킬이 로드되고 `run-phase <phase> check`가 끝까지 실행됐다. 약 25초, $0.28(Opus). `--output-format json`으로 결과·비용·세션 id를 받는다. 허용하지 않은 도구는 조용히 거부되어 점검 일부가 "확인 불가"로 보고됐다 | 허용 목록 설계가 필수다(8절 실행 제어) |
| 8 | 실제 단계 한 개를 화면 실행(`runner`)으로 완주 (2026-10-11 실측, 가짜 컨텍스트 프로젝트) | **확인.** `project-bootstrap draft`($0.61, 108초)→승인→`apply`($0.19)→`run-phase` 시작(에이전트 4회 호출, 도구 73회, 약 6분, $1.29)→`review`와 `gate_requested`→`approve`($0.58, 챕터 초안 생성)까지 `stream-json` 진행 파싱, `--allowedTools`, `Bash` 패턴 허용, hook 이벤트 기록이 모두 동작했다. 관찰: (1) 사전 로드된 `weekly-report` 때문에 `pm-tracker`가 요청하지 않은 주간 보고서를 한 번 썼다 → `run-phase`가 `pm-tracker` 요청마다 "요청하지 않은 파일을 쓰지 말 것"을 덧붙이도록 고쳤고 승인 실행에서는 재발하지 않았다. (2) `reviewer`는 `Bash`가 없어 스크립트를 실행해 보지 못하고 그 사실을 확인 불가로 보고했다. (3) 실제 도메인 에이전트(opus 다수)의 비용은 아직 모른다 | 비용 상한 기본값은 이 실측의 3~4배로 잡았다. 실제 프로젝트 첫 단계의 비용을 보고 조정한다 |
| 9 | 로컬에서 `gh`로 저장소 목록·생성·clone | **일부 확인(2026-10-18).** 로그인(`dpcivl`) 0.4초, 저장소 60개 목록 1.2초, 공개 저장소(`dpcivl/dotfiles`) 복제와 프로젝트 파일 생성·등록·검증 1.7초까지 실제 `gh`로 확인했다. **저장소 생성(`gh repo create`)은 실제 계정에서 시험하지 않았다**(가짜 `gh`로 인자만 검증). `CLAUDE.md` 가져오기는 임시 폴더에서 확인 | 첫 새 저장소(`hi-running` 등)를 만들 때 실제로 확인하고 반영 |
| 10 | 기능 1개를 3단계(설계·구현·실기기) + 검증 실행으로 완주 | **확인(2026-10-18, 가짜 컨텍스트의 작은 Python 앱, 실제 `claude -p`).** `bootstrap add`($0.40) → 승인·반영($0.20) → `median-design`($1.06, 게이트 `design-approval`) → 승인($0.61) → `median-build`($1.20, 검증 도구 실행·리뷰어가 결과 파일을 읽고 "검증 명령이 테스트를 돌리지 않는다"고 지적) → 승인($0.65) → `median-device`(사람만 하는 단계, 에이전트·리뷰어 없이 `review`, $0.43+$0.43) → `checks.yaml`에 통과 항목 기록 → 승인($0.58). 합계 약 $5.6. 관찰: (1) 사람만 하는 단계의 `doing`→`review` 전이를 `checks.yaml` 항목 유무에 묶었더니 `pm-tracker`가 거부했다 → 전이 조건에서 빼고 승인 조건으로만 남겼다. (2) 이미 있는 에이전트는 초안에서 재사용되고 기존 단계·명세는 바뀌지 않았다. (3) Flutter 자체와 실제 앱(`hi-stronglifts`)에서는 아직 시험하지 않았다 | 실제 앱의 다음 기능(예: `hi-stronglifts` #6 홈 위젯)으로 시범한다 |
| 11 | 두 번째 사이트(`agent.parkhyo.in`)용 쓰기 전용 키와 원자적 릴리스 | **미확인.** 블로그용 `deploy-gate`와 `rrsync -wo -munge`는 블로그 문서에서 확인됨. 같은 방식을 별도 디렉터리·키로 복제한 동작은 시험 전 | 서버 설정 때 `deploy/README.md`의 점검 목록을 그대로 시험 |
| 12 | 프로젝트 8개 규모의 홈 집계 속도 | **확인.** 등록 5개(저장소 5개 + 예정 2개) 집계 0.48초(2026-10-17, 프로젝트당 `git` 3회). 캐시 TTL 15초 | 규모가 커지면 다시 측정 |

로컬 개발 중에는 `claude --plugin-dir <agent-workbench 경로>`로 플러그인을 로드한다(세션 한정, 설정 변경 없음).

## 12. 변경 이력

| 개정 | 날짜 | 변경 | 근거 |
|---|---|---|---|
| 1 | 2026-10-11 | `usage`에 `cache_creation_input_tokens`, `cache_read_input_tokens` 추가 (10-1) | 실제 트랜스크립트에서 `input_tokens`가 12인데 캐시 토큰이 약 50만이라 비용 분석이 불가능했다 |
| 1 | 2026-10-11 | 리뷰 규칙(`severity` 값, `pass` 조건)과 쓰기 가드의 임시 폴더 허용 (10-2) | 서브에이전트 보고의 미정 사항 확정, 범위 있는 에이전트와 없는 에이전트의 불일치 해소 |
| 1 | 2026-10-11 | 산출물 배치 규칙 확정 (10-3) | 서브에이전트가 임시로 정한 파일 이름과 `metrics.json` 키 구조의 확정 |
| 1 | 2026-10-11 | `pre-push` 점검을 푸시 범위까지 확대 (보강) | HEAD만 검사하면 공개 레포 이력에 남은 비밀값을 놓친다 |
| 1.1 | 2026-10-11 | `agent_error` 이벤트의 `agent_id`를 `null` 허용으로 변경 | 실제 세션에서 시작되지 못한 호출의 실패는 `agent_id`가 없음을 확인. 계약 문서(`contract.md`)는 이미 `agent_id`로 짝지을 수 없다고 적고 있었다 |
| 1.2 | 2026-10-11 | `phase` 파생 규칙: `doing` 우선, 없으면 `review`가 하나뿐일 때 그 단계, 그 외 `null`. 대시보드는 `null`을 같은 세션의 직전 게이트 단계로 추정 귀속(추정 표시) (12-1 A) | 라이브 세션에서 승인 후 이벤트의 `phase`가 `null`이 되어 단계별 집계에서 빠졌다 |
| 1.3 | 2026-10-11 | hook을 옵트인으로 변경: `.workbench/project.yaml`이 있는 폴더에서만 기록기·가드 동작 | 플러그인을 켠 세션이 workbench가 아닌 폴더에서도 `.workbench/`를 만들고 `write_scope` 없는 에이전트의 쓰기를 막는 문제(재사용 시 영향) |
| 1.4 | 2026-10-11 | `project.yaml`에 선택 항목 `review`(`sources`, `checks`)와 `fieldbook`(`title`) 추가. 공통 `reviewer`·`fieldbook-writer`를 범용으로 변경하고 프로젝트 고유 점검은 이 항목으로 이동 | 공통 에이전트에 이 프로젝트 전용 내용이 들어 있어 다른 프로젝트에 쓸 수 없었다. 플러그인 이름으로 호출되어 프로젝트 파일로 대체할 수도 없었다 |
| 1.4 | 2026-10-11 | 이름이 빈 에이전트(Claude Code 내부 보조 에이전트)의 이벤트는 기록하지 않음 (버그 수정) | 라이브 세션에서 빈 `agent`의 `agent_stop`이 시작 없이 쌓여 계약 검증에 실패했다. 명세는 `agent`를 비어 있지 않은 문자열로 정한다 |
| 1.5 | 2026-10-11 | **시작 전 확정 사항**: 단계 `decisions`(질문)와 `answers.yaml`(답), 미확정이면 시작 불가. 점검 지점 3곳(`run-phase`, 단계 가드 hook, `pm-tracker`) | 단계를 무작정 시작하면 범위·기준을 추측으로 채우게 된다 (P1을 확정 없이 시작하려던 사례) |
| 1.5 | 2026-10-11 | **컨텍스트 문서** 5종(`docs/context/`)과 `project.yaml`의 `context:`. 에이전트 프롬프트에 경로 전달, `reviewer`의 요구사항 대조 | 모든 에이전트가 같은 목표를 두고 구현하게 한다 |
| 1.5 | 2026-10-11 | 스킬 3개 → 4개(`project-bootstrap`), 초안 → 사용자 승인 → 반영 흐름 | 프로젝트 정의에서 단계·에이전트를 만들되, 보안 경계인 에이전트 명세는 사용자 승인 후에만 반영한다 |
| 1.5 | 2026-10-11 | 대시보드를 읽기 전용에서 **사용자 소유 내용 쓰기 + 실행 제어**로 변경 (8절). 단계 상태·이벤트·리뷰·에이전트 명세는 직접 쓰지 않음 | 화면만으로 프로젝트를 진행하는 것이 목표다. 상태의 단일 기록자 규칙은 유지한다 |
| 1.5 | 2026-10-11 | 9절 제외 목록과 10절 알려진 한계, 11절 검증 항목 7·8 추가 | 로컬 실행 권한, 비용, 미검증 항목을 명시한다 |
| 1.5 | 2026-10-11 | 8절 쓰기 범위에 초안 파일 편집 명시. `project-bootstrap`의 `check`(명세 frontmatter, 도구·쓰기 범위 허용 목록, 산출물 쓰기 가능성, 요구사항 대응)와 `apply`(승인·무변경 일치, 모든 단계 `todo`, 백업) 규칙을 구현 | 5절의 "승인된 초안만 반영"을 기계적으로 검사하기 위한 구체화. 시험: 가짜 컨텍스트로 `draft`·`apply`를 `claude -p`로 실행해 확인(비용 $0.61, $0.19) |
| 1.5 | 2026-10-11 | 6절 `runs/`에 최종 보고 저장(마스킹)을 명시, 8절 실행 제어의 기본 비용 상한·허용 목록·시작 전 점검·확인 체크박스를 확정, 11절 8 확인 | 4단계(실행 제어) 구현과 실측. 사용자가 화면에서 결과 보고를 읽어야 하므로 최종 보고를 저장한다 |
| 1.6 | 2026-10-17 | **로컬이 관리, 웹은 공개 쇼케이스**: 공개 쇼케이스의 고정 문구(소개, 일하는 방식)는 사용자가 직접 쓴 문서만 쓴다. 비공개 원격 보기는 두지 않고 `agent.parkhyo.in`에는 `visibility: public`으로 지정한 프로젝트의 허용 필드만, 내가 승인해 올린다. 로그인·앱·DB 없는 정적 서빙(Lightsail) | 로컬 실행이 전제이고, 비공개 데이터를 서버에 두지 않는 것이 가장 안전하다. 개인 포트폴리오로는 과정(결정 이력, 독립 리뷰, 승인 지점)을 보여 주는 쪽이 가치가 있다 |
| 1.6 | 2026-10-17 | 로컬 **프로젝트 홈·인박스**(여러 프로젝트 집계)와 **프로젝트 추가**(`gh` 연동). `project.yaml`에 `kind`, `repo`, `visibility` 추가, `workspace.yaml`에 예정 프로젝트 | 개인 프로젝트 전체를 한 화면에서 관리하려는 목표 |
| 1.6 | 2026-10-17 | **앱 개발 프로필**: 기능 1개 = 단계 3개, 게이트 `design-approval`·`device-check`, `agents: []` 단계, `project-bootstrap add`, `verify` 실행기, `checks.yaml`, 사람이 승인하는 git 작업, Flutter 템플릿 | `hi-stronglifts`·`hi-ticktick`의 기능 단위 워크플로우를 워크벤치로 옮기기 위해 필요한 6가지 간격(기능 추가, git, 쓰기 가드, 검증, 중간 승인, 실기기) 해소 |
| 1.6 | 2026-10-17 | 9절 "정적 스냅샷 공유" 제외 해제(공개 쇼케이스). 계속 제외: 비공개 원격 보기, 웹·폰 승인, 자동 게시. 10절 한계와 11절 검증 항목 9~12 추가 | 공개와 비공개의 경계를 명시 |
| 1.6 | (승인 대기) | 9절 "프로젝트 레지스트리 UI 편집 기능" 제외를 좁힘: '프로젝트 추가'가 등록부에 항목을 추가하고 예정 항목을 실제 항목으로 바꾸는 것만 허용. 8절에 프로젝트 추가의 실행 규칙(확인, 실패 시 멈춤, 작업 폴더 제한, 도우미 재사용) 명시 | 2단계 구현에서 '프로젝트 추가'가 등록부를 고쳐야 한다는 점이 제외 목록과 부딪혀 드러났다 |
| 1.6 | 2026-10-18 | 3단계 구현에서 확정한 세부: ① 단계 필드 `feature`, `verify`와 최상위 `verify` 목록, 게이트 `design-approval`·`device-check`, `agents: []`(초안 점검은 `device-check`일 때만 허용). ② `project-bootstrap add`(초안 `mode: add`: 기존 단계·에이전트·명세는 불변, 새 단계만 끝에 추가, 진행 중인 프로젝트에도 반영). ③ 8절 검증 단계를 "화면 실행"에서 `run-phase` 안의 검증 도구 실행으로 변경. ④ 실기기 확인 단계의 승인 조건은 항목 1개 이상·전부 통과, 전이(`doing`→`review`) 조건은 아님. ⑤ `.workbench/checks.yaml`은 사용자 소유, `.workbench/verify/**`는 도구 소유 파일로 서브에이전트 쓰기 금지에 추가. ⑥ git 작업: 커밋은 변경 목록의 파일만(경로 하나씩), 비밀값 패턴·`.env`·`*.pem`·`data/raw` 등은 거부, 푸시는 현재 브랜치만(`main` 푸시는 추가 확인, 강제 없음, hook 우회 없음), 병합은 깨끗한 작업 트리와 무충돌(`git merge-tree`로 사전 확인)일 때만, 태그는 `v<n>.<n>.<n>`만. | 구현 중 드러난 점: 검증이 리뷰어 판정보다 먼저 끝나야 하고, 사람만 하는 단계는 에이전트·산출물·리뷰가 없어서 기존 전이 근거를 쓸 수 없었다. 실제 `claude -p`로 한 기능 완주를 확인(11절 10) |
