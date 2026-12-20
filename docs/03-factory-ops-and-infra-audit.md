---
title: factory-ops-and-infra-audit
description: 소프트웨어 팩토리 4개 저장소와 운영·문서·배포·비용 8개 저장소 등 총 12개 저장소의 전수 감사 기록
authors: [coralstay, ai-antigravity]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-21'
updated_date: '2026-12-21'
---

# 03. 소프트웨어 팩토리 · 운영 · 인프라 12개 저장소 전수 감사

<!-- [왜] 에이전트 오케스트레이션·훅 규율·커밋 도구·문서 검증·카나리 배포·비용 모니터링 등 12개 저장소의 실제 동작 범위, 미수정 보안·동시성 결함, 저장소 중복을 기록한다. -->
<!-- [동작] 12개 저장소의 README.md 전문, 코드·테스트·백로그 비중, 지속적 통합 유무, 미커밋 초안 내 확인 결함을 저장소별로 정리한다. -->
<!-- [확인] 2026-12-20 기준 12개 저장소 README.md 및 Git 메타데이터·소스 트리 대조 결과에 근거한다. -->
<!-- [한계] 비공개 저장소인 upkeep과 infra-cost-radar는 비밀 키·개인 계정 정보·민감 설정을 제외하고 공개 가능한 구조적·아키텍처 사실만 기록한다. -->

> [← 색인으로 돌아가기](../README.md)

---

## 1. 12개 저장소 요약표

| # | 저장소 | 커밋 | 프로덕션 코드(줄) | 테스트(줄/함수) | 마크다운(파일/줄) | 지속적 통합 | `docsync` 스냅샷 | 미커밋 |
| :-: | :--- | --: | --: | --: | --: | :---: | :---: | --: |
| 1 | `coralstay-software-factory` | 60 | 491 | 0 / 0 | 58 / 4,839 | 없음 | 0/0 PASS | 0 |
| 2 | `coralstay-software-factory/components/agent-orchestrator` | 69 | 2,862 | 4,964 / 148 (+35 pending) | 97 / 5,555 | 없음 | 0/0 PASS | 2 |
| 3 | `coralstay-software-factory/components/claude-code-agile-hooks` | 220 | 16,776 | 18,571 / 1,294 | 162 / 9,213 | `ci.yml` | 0/0 PASS | 2 |
| 4 | `coralstay-software-factory/components/coding-agent-git-commit-tool` | 48 | 1,683 | 3,821 / 152 | 265 / 14,952 | `test.yml` | 0/0 PASS | 2 |
| 5 | `cli-showcase` | 15 | 4,798 *(생성물 `data.js` 8,108줄 별도)* | 642 / 16 | 7 / 480 | 없음 | 2/2 PASS | 0 |
| 6 | `docsync` | 10 | 5,206 | 943 / 28 | 6 / 305 | `ci.yml` | 2/2 PASS | 0 |
| 7 | `homebrew-tap` | 7 | 33 | 0 / 0 | 4 / 178 | `ci.yml` | 0/0 PASS | 0 |
| 8 | `session-checkpoints` | 10 | 4,307 | 1,633 / 27 | 4 / 335 | 없음 | 0/0 PASS | 0 |
| 9 | `troubleshooting` | 41 | 1,070 | 78 / 2 | 12 / 1,080 | 없음 | 0/0 PASS | 0 |
| 10 | `upkeep` *(비공개)* | 148 | 6,422 | 8,139 / 121 | 42 / 2,080 | 없음 | 0/0 PASS | 0 |
| 11 | `canary-rollout-lab` | 10 | 2,704 | 1,428 / 23 | 9 / 759 | `ci.yml` | 2/2 PASS | 0 |
| 12 | `infra-cost-radar` *(비공개)* | 8 | 7,738 | 1,479 / 22 | 7 / 452 | 없음 | 0/0 PASS | 0 |

---

## 2. 저장소별 상세 문제점

### 2.1 `coralstay-software-factory`
- **역할**: 역할 격리형 소프트웨어 팩토리(`Sigkill Foundry`)의 5부작 명세 설계서와 다이어그램 렌더러(`design/build-diagrams.py`, `491`줄)를 보관하는 상위 설계 저장소.
- **확인된 문제점**:
  - `design/build-diagrams.py`(`~/githubs/bin/build-diagrams` 링크 대상)에 테스트가 0개이며 지속적 통합 워크플로가 없음.
  - `design/5-구현-결과-보고서/` 4개 문서 전부 `> 작성 전` 25~26줄 빈 자리표시자 상태(`2026-11-06` 이후 미갱신)이며, 핵심 미결 질문(`TBD(Q-1)` 점수 기준, `TBD(Q-11)` 4역할 임계, `TBD(Q-18)` 토큰 계량 컴포넌트)이 미해소 상태임.
  - 설계 문서 전용 저장소인데 `.docsync.json`이 `cli_engine`으로 분류하며 `0/0 PASS`를 기록함.
  - 하위 `components/`가 Git 서브모듈이 아닌 `.gitignore` 대상이어서 상위 저장소만 클론하면 `components/`가 비어 재현되지 않음.

### 2.2 `coralstay-software-factory/components/agent-orchestrator`
- **역할**: `backlog.md` 태스크 카드를 읽어 격리된 `git worktree`를 만들고 헤드리스 `claude -p` 프로세스를 생성·강제 회수(`SIGTERM` → 500ms → `SIGKILL`)하는 Java 25 명령줄 도구.
- **확인된 문제점**:
  - **핵심 클래스 4/10 미구현 스텁**: `AgentRunner.java`(`177`줄), `BacklogCardSource.java`(`114`줄), `TaskCardSource.java`(`172`줄), `ModelPolicy.java`(`149`줄)가 `UnsupportedOperationException`을 던지며 `build.gradle.kts`의 `pendingStubClasses`로 JaCoCo 100% 게이트에서 제외돼 있음. `README.md` 도입부는 4개 역할(`Implementer`, `Reviewer`, `Verifier`, `Logger`) 스폰을 설명하나 5절에서는 단일 역할 `Implementer`(동시성 기본값 1)로 축소됨.
  - **미커밋 초안(`draft-11`, `draft-12`)에 미수정 최우선 순위 결함 잔존**: `SessionRegistry.admit` 용량 1 중복 `taskId` 자가 데드락, `attach`/`retire` 검사 시점과 사용 시점 간 경쟁 조건(Time-of-Check to Time-of-Use) 고아 프로세스 생성, `BacklogClient` 가상 스레드 `pool.close()` 행 및 무제한 `readAllBytes()` 메모리 증가, `WorktreeManager` 누수, 미정제 `taskId` 명령줄 옵션 주입, `design/build-diagrams.py` 비멱등성.
  - 지속적 통합 부재, `docsync` `0/0 PASS`, 상위 저장소와 분기된 `design/build-diagrams.py`(`210`줄) 복제본 보유.

### 2.3 `coralstay-software-factory/components/claude-code-agile-hooks`
- **역할**: 39개 독립 Python 표준 라이브러리 훅 스크립트(11개 이벤트, 58개 바인딩, 3개 누적 프로필 `safety`·`backlog`·`personal`)로 Claude Code 세션의 테스트 우선 개발, 커버리지, 서명 승인, 비밀 보호를 강제.
- **확인된 문제점**:
  - **미커밋 초안(`draft-19`)에 최우선 순위 보안 우회 7건 및 실패-개방 버그 미수정**: macOS 대소문자 비구분 APFS(`.ENV`, `Settings.JSON`) 및 심볼릭 링크 우회, Python 추상 구문 트리 별칭·동적 `import` 우회, `cat<.env` 셸 구문 우회, 13개 훅 공통 따옴표 heredoc 파싱 버그, 붙어 쓴 플래그(`-sDone`) 우회, `git branch -df main`/`url.*.insteadOf` 우회, `rm -rf -- /` 우회, 미처리 예외 시 종료 코드 1 반환(Claude Code에서 허용 처리되는 실패-개방).
  - **무-임포트 원칙(`P-2`)으로 인한 복사-붙여넣기 비용**: 훅 간 모듈 임포트 금지로 공통 유틸리티를 39개 파일에 복제하고 `dedup_drift_guard.py`로 드리프트를 감시함.
  - `hooks/` 단일 디렉터리에 프로덕션 훅 39개와 테스트 49개가 혼재하고, 구 `.claude-rails/`와 미추적 `.coverage`·`coverage.xml` 잔존.
  - `pytest`와 `coverage.xml`이 존재함에도 `docsync` `0/0 PASS`, 분기된 `design/build-diagrams.py`(`207`줄) 보유, 4개 보안·게이트 훅이 대상 저장소 경로 대신 세션 `cwd`를 검사함.

### 2.4 `coralstay-software-factory/components/coding-agent-git-commit-tool`
- **역할**: Git `prepare-commit-msg` 훅(`786`줄)과 설치 스크립트(`567`줄)로 커밋 메시지 형식을 검증하고 `Task-Id`, `AI-Agent`, `Hooks-Commit`, `Signed-off-by` 트레일러를 자동 주입.
- **확인된 문제점**:
  - **개인 절대 경로 심볼릭 링크 Git 커밋**: `template/hooks/` 아래 3개 파일(`gitformat.conf`, `prepare-commit-msg`, `readme.md`)이 `/Users/<user>/githubs/...` 형식의 개인 절대 경로 심볼릭 링크로 추적돼 다른 머신이나 체크아웃 경로에서 즉시 깨짐.
  - **미커밋 초안(`draft-23`, `draft-24`)에 확인 결함 잔존**: `GIT_CONFIG_*` 환경변수 유입 시 `3/152` 테스트 실패, `Fixes:` 2번째 줄 및 소문자 `fixes:` 검증 우회, `install.sh` 중복 `--plugins` 덮어쓰기, CRLF 커밋 거부, 무제한 트랜스크립트 메모리 적재, `CLAUDE_CODE_SESSION_ID` 경로 순회, 개행 트레일러 주입, `.githooks/` 디스패처 종료 코드 127 실패-개방.
  - **극단적 문서·백로그 과잉**: `1,353`줄의 핵심 훅·설치 스크립트에 `236`개 백로그 마크다운 파일(`13,475`줄, 약 10배)이 누적됨.
  - `docsync` `0/0 PASS`, 분기된 `design/build-diagrams.py`(`218`줄) 보유.

### 2.5 `cli-showcase`
- **역할**: 명령줄 제어 평면 4대 아키텍처 패턴, `18`종 터미널 녹화 `GIF`, `80`종 카탈로그 중 `59`종을 모델링한 오프라인 비트마스크 동적 계획법 파이프 열거 시제품(`1,689` 유효 경로)을 공개하는 정적 GitHub Pages 저장소.
- **확인된 문제점**:
  - `specs/TEST_PLAN.md`에 자동화 게이트를 선언하고 라이브 페이지를 호스팅하면서도 `.github/workflows/` 지속적 통합 부재.
  - 생성된 동일 페이로드 `docs/data.json`(`8,107`줄)과 `docs/data.js`(`8,108`줄, 약 `465 KB`)를 Git에 중복 추적함.
  - `scripts/build_site.py`가 외부 형제 경로 `dev-tools/engineering-baselines/catalog/bin-cli-catalog.json`에 하드코딩 의존하며, 카탈로그 `80`종 중 `21`종이 파이프 모델에서 미모델링 상태임.
  - `README.md`(`AUDIT-05`)가 스스로 밝히듯 대규모 언어 모델 호출 `0회`인 오프라인 정적 열거 시제품이며, 실제 토큰 절감·라이브 대조 실험 수치는 없음.

### 2.6 `docsync`
- **역할**: 프로젝트 유형별 문서 매트릭스 검사, 통일 5절 `README.md` 규격 검사, 원시 XML/JSON 테스트·보안 결과 기계 재파싱(`facts.v1.json`), SVG 배지·통합 허브 생성을 수행하는 Python 3.9+ 도구(`5,206`줄).
- **확인된 문제점**:
  - 프로덕션 코드 `5,206`줄(다종 XML/JSON 파서, 보안 입출력 가드, 마크다운 슬롯, SVG 렌더러, 허브 집계기) 대비 테스트 밀도가 낮음(`943`줄, `28`개 테스트 함수; `test_facts_and_parsers.py`는 `2`개 함수뿐).
  - 워크스페이스 전반에서 `30/40`개 저장소가 `raw_collectors=[]` (`0/0 PASS`)로 남아 있어, 실질적으로는 기계 실측 원장이 아니라 `README.md` 서식 검사기로만 동작하는 비중이 큼.
  - `README.md`는 프로젝트 유형 `7`종(`T1~T7`)이라 적으나 실제 `docsync_core/project_types.py`는 `8`종(`T7-HUB` 포함)을 정의함.

### 2.7 `homebrew-tap`
- **역할**: `enclave-ssh-queue` macOS 앱(`v0.5.2`) 배포용 단일 Cask(`Casks/enclave-ssh-queue.rb`, `33`줄)를 호스팅하는 Homebrew Tap 저장소.
- **확인된 문제점**:
  - `33`줄 Ruby 파일 1개를 둘러싼 메타 파일 10종(`.docsync.json`, `0/0` `docsync` 문서, `.source-header.json` 등) 과잉.
  - Apple Developer ID 미공증으로 사용자 측 `xattr -dr com.apple.quarantine` 수동 해제 필요.
  - `ci.yml`은 `brew trust coralstay/tap || true`를 실행하나 `README.md`는 `brew trust --cask coralstay/tap/enclave-ssh-queue`를 안내하는 경미한 플래그 차이 존재.

### 2.8 `session-checkpoints`
- **역할**: 에이전트(`antigravity`, `claude`)와 저장소별 세션 체크포인트(`CURRENT.json`, `CURRENT.md`)를 원자적 파일 치환·비밀 정화로 저장·복원하는 명령줄 도구(`ck`, `4,307`줄).
- **확인된 문제점**:
  - 지속적 통합 부재 및 `docsync` `0/0 PASS`.
  - `~/githubs` 배치, `dev-toolchain/workspace/repos.tsv`, 개인 에이전트 네임스페이스(`antigravity`, `claude`, `human`)에 강결합돼 외부 재사용성이 낮음.

### 2.9 `troubleshooting`
- **역할**: 실전 장애 근본 원인 분석과 최소 재현 코드 보관 아카이브 + 목록·검색·무결성 검사 명령줄 도구(`troubleshooting.py`, `427`줄).
- **확인된 문제점**:
  - **1건의 장애(`troubleshooting-1.md`: Secretive 4.0.0 Secure Shell short-read 버그)**를 위해 전용 `427`줄 명령줄 인터페이스, `~/githubs/bin/troubleshooting` 심볼릭 링크, 백로그, `docsync` 구성을 얹은 과잉 래핑.
  - **직접 중복 및 분기**: 동일한 장애와 재현 코드(`framing_demo.c`, `secretive_repro.py`)가 `upkeep/runbooks/secretive-short-read/`에도 서로 다른 줄 수(C `253` 대 `228`줄, Python `390` 대 `266`줄)로 분기 복제돼 단일 정본이 없음.
  - 테스트가 `2`개 함수(`78`줄)뿐이며 C/Python 재현 코드의 컴파일·실행 테스트가 없고, 지속적 통합 부재 및 `docsync` `0/0 PASS`.

### 2.10 `upkeep` *(비공개 저장소 — 구조적 관찰만 기록)*
- **역할**: 개인 워크스페이스의 신원·하드웨어 서명 분리, 저장소 재초기화·아카이브, 에이전트 규칙 동기화, 운영 런북과 읽기 전용 점검 명령줄 도구(`upkeep.py`) 관리.
- **확인된 문제점**:
  - `troubleshooting`과 `secretive-short-read` 재현 코드 중복·분기.
  - 워크스페이스 자체 규칙(`dev-toolchain decision-26`: 비-진입점 실행 파일은 Python 3 표준 라이브러리)과 달리 운영·라이브러리 셸 스크립트 `11`개가 공존해 이중 언어 유지보수 부담 발생.
  - `121`개 테스트가 존재하나 지속적 통합이 없고 `docsync` `0/0 PASS`.

### 2.11 `canary-rollout-lab`
- **역할**: Google Cloud Run v2 대상 점진적 카나리 배포 제어 엔진(`1,679`줄), 정적 SQL 데이터 정의어(Data Definition Language) 마이그레이션 가드(`244`줄), 14대 시나리오(`S01~S14`) 검증 및 재사용 워크플로 타겟.
- **확인된 문제점**:
  - **구 저장소명·경로 잔재**: `README.md`가 `coralstay/media-orchestrator`와 `../media-orchestrator/deploy/rollout.json`을 인용하나, 실제 로컬 소비자는 `toy-project/pdf-flow-server`와 `toy-project/settlebook`임.
  - **소비자 커밋 고정 지연**: 최신 `HEAD`는 `af11d78`이나 `pdf-flow-server`는 `2d801cc`(5커밋 뒤, 엔진·훅 하드닝 커밋 3건 누락), `settlebook`은 `b73134a`(3커밋 뒤, `1147e69` 누락)에 고정돼 있음.
  - 재사용 배포 엔진 저장소에 워크스페이스 전용 에이전트 거버넌스 스크립트(`guard_source_header_edit.py`, `.agents/`)가 혼재함.
  - Cloud Run v2 정수 트래픽 분할과 산술 휴리스틱(통계 검정 부재), 정규식 기반 SQL 가드에 한정됨(`README.md` 5절 명시).

### 2.12 `infra-cost-radar` *(비공개 저장소 — 구조적 관찰만 기록)*
- **역할**: 외부 패키지 0개의 Swift 6 / SwiftUI macOS 14+ 앱으로 16개 플랫폼 로컬 흔적 스캔, AWS·GCP·Kubernetes·Fly·사용자 정의 플러그인 수동 갱신, 월간 구독 비용 추이를 로컬 캐시로 집계.
- **확인된 문제점**:
  - `22`개 Swift 테스트와 `scripts/run_tests.py`를 보유하나 지속적 통합 부재 및 `docsync` `0/0 PASS`(그럼에도 `README.md`에 녹색 `docsync` 배지 표시).
  - 라이선스가 `MIT`로 동일 그룹 나머지 11개 저장소(`AGPL-3.0-only`)와 불일치.
  - 개인 워크스페이스 경로(`~/githubs/bin`) 및 `~/Desktop/InfraCostRadar.app` 기본 출력·임시 서명(`codesign --sign -`)에 결합됨.
  - `ContentView.swift`(`1,354`줄)와 `Models.swift`(`917`줄)의 대형 단일 파일 집중.
