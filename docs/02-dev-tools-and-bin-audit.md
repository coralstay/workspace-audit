---
title: dev-tools-and-bin-audit
description: bin 및 dev-tools 하위 12개 저장소의 README 대조, 구현 실체, 결함 및 인공지능 내구성 감사 기록
authors: [coralstay, ai-antigravity]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-21'
updated_date: '2026-12-21'
---

# 02. `bin` 및 `dev-tools/*` 12개 저장소 전수 감사

<!-- [왜] 워크스페이스 핵심 도구군(bin 및 dev-tools 하위 11개 저장소)의 실제 구현 밀도, README 모순, 저장소 간 결합, 지속적 통합 누락을 저장소 단위로 기록한다. -->
<!-- [동작] 12개 저장소의 README.md 전문과 Git 추적 코드·테스트·문서·워크플로를 대조해 실체 분류, 확인된 문제점, 인공지능 발전 시 감가상각 위험을 기록한다. -->
<!-- [확인] 2026-12-20 기준 12개 저장소 README.md 전문 열람 및 git ls-files 정적 분석 결과에 근거한다. -->
<!-- [한계] 개별 저장소 단위 테스트를 전부 재실행하지 않고 커밋된 코드·테스트 구조·설정·facts.v1.json을 기준으로 판정했다. -->

> [← 색인으로 돌아가기](../README.md)

---

## 1. 12개 저장소 요약표

| # | 저장소 | 커밋 | 비테스트 코드(파일/줄) | 테스트(파일/줄/함수) | 문서(파일/줄) | 지속적 통합 | 라이선스 | 실체 분류 |
| :-: | :--- | --: | --: | --: | --: | :--- | :--- | :--- |
| 1 | `bin` | 19 | 0 / 0 | 0 / 0 / 0 | 4 / 222 | 없음 | `AGPL-3.0-only` | 심볼릭 링크 허브 전용 |
| 2 | `dev-tools/central-docs-collector` | 33 | 45 / 12,110 | 11 / 8,979 / 179 | 3 / 290 | 없음 | `AGPL-3.0-only` | 실동작 도구 + 대형 테스트 |
| 3 | `dev-tools/dev-toolchain` | 165 | 82 / 19,730 | 39 / 16,662 / 271 (+19 shellspec) | 346 / 13,010 | `e2e-verify.yml` | `AGPL-3.0-only` | 실동작 툴체인 + 지속적 통합 |
| 4 | `dev-tools/ebpf-wire-to-code-tracer` | 62 | 119 / 43,566 | 17 / 20,103 / 289 | 55 / 46,805 | `release.yml` 전용 | `GPL-2.0-only` | 실커널 시스템 도구 + 대형 문서 |
| 5 | `dev-tools/engineering-baselines` | 34 | 46 / 12,913 | 18 / 9,178 / 201 | 9 / 907 | 없음 | `AGPL-3.0-only` | 실동작 감사·게이트 도구 |
| 6 | `dev-tools/engineering-standards` | 13 | 1 / 373 | 1 / 82 / 2 | 13 / 900 | 없음 | `AGPL-3.0-only` | 문서 아카이브 + 얇은 래퍼 |
| 7 | `dev-tools/github-governance` | 6 | 1 / 432 | 1 / 125 / 8 | 15 / 638 | `ci.yml` | `Apache-2.0` | 거버넌스 카탈로그 + 얇은 래퍼 |
| 8 | `dev-tools/omnivim` | 20 | 57 / 12,219 | 8 / 9,149 / 120 | 13 / 1,816 | `ci.yml` | `AGPL-3.0-only` | 실설정·드릴 + 과잉 Python 엔진 |
| 9 | `dev-tools/refactoring-domain` | 5 | 14 / 3,965 | 12 / 2,790 / 57 | 7 / 367 | 없음 | `AGPL-3.0-only` | 초기 실행 게이트 (`v0.1.0`) |
| 10 | `dev-tools/refactoring-mechanical` | 11 | 15 / 6,011 | 10 / 2,327 / 47 | 16 / 1,392 | 없음 | `AGPL-3.0-only` | 읽기 전용 상태 머신 플래너 |
| 11 | `dev-tools/requirements-engineering` | 15 | 34 / 5,258 | 11 / 5,783 / 138 | 10 / 898 | 없음 | `AGPL-3.0-only` | 마크다운 표 린터 + 표준 문서 |
| 12 | `dev-tools/source-header` | 257 | 30 / 7,063 | 24 / 9,806 / 286 | 65 / 4,975 | 없음 | `AGPL-3.0-only` | 실동작 린터·수정기 + 대형 테스트 |

---

## 2. 저장소별 상세 문제점

### 2.1 `bin`
- **역할**: 자체 제작 명령 `21`종과 고정 오픈소스·시스템 명령 `39`종 등 총 `60`개의 POSIX 상대 심볼릭 링크를 묶는 단일 `PATH` 진입점 허브.
- **확인된 문제점**:
  - 단독 실행 불가(`~/githubs` 배치, `dev-toolchain`, `engineering-baselines`에 전면 의존).
  - 자체 테스트와 지속적 통합이 없으며 검증을 외부 도구에 위임함.
  - 명령 1개 이동·추가 시 `bin`, `dev-toolchain`, `engineering-baselines` 3개 저장소 동시 커밋을 강제함(2026-12-20 `krayctl` 이동 커밋 `784824d`, `af1dcfc`, `0514a17`에서 확인).
  - `docs/docsync/facts.v1.json`이 `0/0 PASS` 상태임.

### 2.2 `dev-tools/central-docs-collector`
- **역할**: 4개 인공지능 도구 세션 로그(`~/.claude`, `~/.gemini`, `~/.codex`, `~/.cursor`)와 워크스페이스 문서·Git 이력을 6계층 민감정보 정화를 거쳐 `central-docs`로 수집하는 Python 3.9+ 도구(`44`개 모듈).
- **확인된 문제점**:
  - 지속적 통합 워크플로 부재 및 `docsync` `0/0 PASS`.
  - `.source-header.json`을 보유하면서도 `README.md`에 YAML 머리말과 4절 주석이 누락됨.
  - 로컬 개인 아카이버에 `44`개 모듈 6계층 구조와 `11`개 루트 테스트 파일(`21,089`줄)이 과도하게 분산됨.
  - 개인 워크스페이스 경로와 macOS `launchd`에 강결합되며, `test_mutation_quality.py`(`668`줄)가 형제 경로 `../engineering-baselines`를 직접 참조함.
- **인공지능 발전 내구성**: 4개 에이전트 클라이언트의 로컬 SQLite/JSONL 로그 스키마는 벤더 변경마다 깨지는 고위험 스크래핑 계층이며, 6계층 민감정보 정화 엔진만 중위 내구성을 가짐.

### 2.3 `dev-tools/dev-toolchain`
- **역할**: macOS 언어 런타임(`asdf`), 오픈소스 번들 `46`종(`@oss`), 워크스페이스 저장소 배치·심볼릭 링크·담당 표(`workspace/*.tsv`), 병합 요청 일괄 처리, 형식 검증 도구 설치를 통합 관리.
- **확인된 문제점**:
  - **`README.md` 수치 및 구조 드리프트**:
    - 4행이 `저장소 39개, 심볼릭 링크 122개, 도구 65개`로 기재하나 실제 데이터 행은 `repos.tsv = 43`, `links.tsv = 126`, `tools.tsv = 67`, `tools-ignore.tsv = 18`, `formal-tools.tsv = 12`임.
    - 2절 디렉터리 트리가 `formal-tools.tsv`를 누락했으나 3절은 `dev-toolchain formal status | install`을 안내함.
    - 2절이 `spec/` `18`개·`tests/` `14`개로 기재하나 실제 추적 파일은 `19`개·`20`개임.
  - `.source-header.json` 보유에도 `README.md`에 YAML 머리말과 4절 주석 누락.
  - **범위 비대화**: 런타임 관리, 워크스페이스 레지스트리, `bin` 감사, 교차 저장소 패치, GitHub Pull Request 일괄 병합(`scripts/pr.py`), 형식 검증기 설치(`scripts/formal.py`)가 `36,392`줄 코드 + `346`개 마크다운 문서(`13,010`줄)에 뒤섞임.
  - `antigravity` 담당 전환 이후에도 `CLAUDE.md`, `.claude/`, `.claude-code-agile-hooks.json` 잔존.
  - `tests/_advanced_quality_fitness_suite.py`(`488`줄)가 `../engineering-baselines`를 하드코딩 참조함.
  - `docsync` `0/0 PASS`.

### 2.4 `dev-tools/ebpf-wire-to-code-tracer`
- **역할**: 네트워크 카드 수신(`L2 XDP`)부터 커널 스택(`L3~L6`)·사용자 함수(`L7 Uprobe`)·송신까지 단일 64비트 요청 식별자(`req_id`)로 나노초 지연을 실측하는 확장 버클리 패킷 필터(Extended Berkeley Packet Filter) 커널 트레이서(`kray` / `krayctl`).
- **확인된 문제점**:
  - **푸시·병합 요청 지속적 통합 테스트 부재**: `.github/workflows/release.yml`만 존재하며, 모든 실커널 검증이 단일 로컬 가상 머신(`Rocky Linux 9.8 aarch64`, 커널 `5.14.0-687.10.1.el9_8.0.1.aarch64`)에 묶여 Ubuntu와 바닐라 Linux `5.8~6.10`은 미검증임.
  - **현대 서버 런타임 사각지대**: `active_ctx_map[tid]`와 1소켓-1요청 가정으로 `M:N` 사용자 공간 코루틴(Go 고루틴, Rust Tokio, Java Virtual Threads, WebFlux, Node.js `libuv`, Python `asyncio`), 단일 소켓 `HTTP/2`/`gRPC` 다중화, 실시간 `TLS` 복호화를 미지원함.
  - **제어 평면·문서 비대화**: 핵심 C/커널 코어(`progs/` `5,070`줄 + `daemon/` `3,208`줄 = `8,278`줄) 대비 Python 제어 평면(`kray/` `24,739`줄)과 마크다운 문서(`46,805`줄, 커널 코드의 `5.6배`)의 유지보수 비중이 큼.
  - **작업 공간 오염**: 저장소 루트에 컴파일 산출물(`libcrypto_mock.so`, `libcrypto_mock.so.dSYM/`, `libtracer_kernel_sim.dylib`, `mock_server`, `tracer_kernel_bpf.o`, `trace_output.dot/.svg`, `ai_diagnosis.json`)과 약 `130,000`개 파일의 `.gitignore` 대상 `ref/` 트리가 혼재함.
- **인공지능 발전 내구성**: C/커널 실측 코어는 대규모 언어 모델로 대체할 수 없는 높은 내구성을 가지나, 7만 줄 이상의 Python 제어 평면·문서 유지비와 `M:N`/`HTTP/2`/`TLS` 미지원이 실사용 한계임.

### 2.5 `dev-tools/engineering-baselines`
- **역할**: 명령줄 인터페이스 표준 10선, 워크스페이스 카탈로그(`bin-cli-catalog.json`), 블랙박스 계약 감사기(`cli-audit`), 매 턴 에이전트 호출 계측기(`cli-matrix`), 아키텍처 적합성 검사(`arch-fitness.py`), 추상 구문 트리(Abstract Syntax Tree) 변이 테스트(`mut-audit.py`) 제공.
- **확인된 문제점**:
  - **`README.md` 내부 수치 모순**: 14·25·56행은 `80종`(실제 `21 + 39 + 20 = 80`)으로 기재하나 97행 문서 지도 표는 `78종`으로 구 수치 잔존.
  - 워크스페이스 중앙 품질 게이트 저장소임에도 지속적 통합 워크플로 부재 및 `docsync` `0/0 PASS`.
  - `arch-fitness.py`와 `mut-audit.py`를 `tools-ignore.tsv`에 저장소 로컬 전용으로 선언했으나, 5개 형제 저장소 테스트가 `../engineering-baselines/` 상대 경로로 호출함.
  - 카탈로그 관리, 블랙박스 명령줄 감사, 에이전트 턴 원격 측정(`cli-matrix`), Python 정적 변이/적합성 테스트라는 이질적 책임이 단일 저장소에 혼재함.

### 2.6 `dev-tools/engineering-standards`
- **역할**: 로컬 `.gitignore` 대상 표준 원서 PDF 5종(`SWEBOK V4.0a`, `PMBOK 8th`, `ISTQB CTFL/CT-AI`, `OWASP ASVS v5.0.0`)의 요약 마크다운 `13`개와 읽기 전용 조회 래퍼(`eng-standards.py`, `373`줄).
- **확인된 문제점**:
  - 13개 정적 마크다운 조회 래퍼에 독립 저장소, `~/githubs/bin/eng-standards` 심볼릭 링크, `bin-cli-catalog.json` 등록, `docsync`·`source-header` 구성을 얹은 과잉 분리.
  - 지속적 통합 부재, 테스트 `2`개 함수(`82`줄), `docsync` `0/0 PASS`.
  - 국제 공학 표준이 `engineering-standards`, `requirements-engineering`, `engineering-baselines` 3개 저장소로 임의 분할됨.

### 2.7 `dev-tools/github-governance`
- **역할**: `coralstay/.github` 특수 저장소. 커뮤니티 기본 문서, 아키텍처 결정 기록(Architecture Decision Record), 원격 `48`개 저장소 규칙 집합 카탈로그(`rulesets/catalog.json`), 드리프트 감사 스크립트(`sync_github_governance.py`, `432`줄) 관리.
- **확인된 문제점**:
  - `README.md` 2절 디렉터리 트리가 `0002-copilot-quota-fallback-and-review-separation.md`를 누락함(본문 24·80행은 링크).
  - 저장소 목록이 `rulesets/catalog.json`(`48`개)과 `dev-toolchain/workspace/repos.tsv`(`43`개) 두 곳에 이원화돼 수동 동기화가 필요함.
  - 라이선스(`Apache-2.0`)가 동일 도구군 대부분(`AGPL-3.0-only`)과 불일치하며 `docsync` `0/0 PASS`.

### 2.8 `dev-tools/omnivim`
- **역할**: JetBrains·VS Code·Vim·Neovim 키맵 통합 설정과 144개 4파일 Vim 드릴(`practice/`), diff 기반 채점기, 인공지능 에이전트 3종 인터페이스 제공.
- **확인된 문제점**:
  - **`README.md`와 `install.sh` 직접 모순**: `README.md`는 `./install.sh`가 전역 명령(`practice`, `check`, `reset`, `omnivim`, `omnivim-ai`)을 배포한다고 적고 빠른 시작에서 bare 명령 실행을 안내하나, 실제 `install.sh` 357~385행은 `$SCRIPT_DIR/bin/*`에 `chmod +x`만 적용하고 `PATH`에 연결하지 않음(`dev-toolchain/workspace/tools-ignore.tsv`도 `/usr/bin/reset` 충돌을 이유로 전역 제외 명시).
  - **극단적 과잉 설계**: 8개 설정 복사와 diff 채점에 `43`개 모듈(`10,248`줄), 모델 컨텍스트 프로토콜 서버(`148`줄), macOS 키 입력 주입기(`124`줄), 중복 품질 게이트 테스트(`test_advanced_quality.py` `3,466`줄 포함 총 `9,149`줄)를 유지함.
  - 루트 디렉터리에 마크다운 7개 산재, 저작권 제외로 공개 클론에서 `generate_practice.py` 실행 불가, `docsync` `0/0 PASS`.

### 2.9 `dev-tools/refactoring-domain`
- **역할**: 반례 주도 이중 진화 루프로 도메인 로직 리팩토링을 검증하는 명령줄 도구(`v0.1.0`, 5커밋). 비결정성 5요소 진단, 줄 단위 JSON 차분 오라클, 외부 형식 검증기(`TLA+`, `Quint`, `Alloy 6`, `Lean 4`, `Z3`) 연동, 사람 `SHA-256` 승인 게이트 제공.
- **확인된 문제점**:
  - 지속적 통합 워크플로 부재.
  - 외부 형식 검증기를 번들하지 않아 선택 도구 부재 시 테스트 `54/57` 통과(`3`건 건너뜀) 상태로 `docsync` `PASS` 기록.
  - 저장소별 4종 원장과 사람 승인 해시를 수동 관리해야 하는 높은 절차 비용.
  - `corpus/`가 형제 도구 `refactoring-mechanical`과 `req-lint` 회귀 픽스처를 포함해 상향 결합됨.
  - `CLI-01~09` 런타임(`runtime.py` `225`줄) 중복 재구현.

### 2.10 `dev-tools/refactoring-mechanical`
- **역할**: 외부 행위 100% 보존 기계적 리팩토링 전용 5단계 상태 잠금(`session.json` `SHA-256`) 플래너·검증기(`11`커밋). 실제 코드 수정은 수행하지 않는 읽기 전용 게이트.
- **확인된 문제점**:
  - 지속적 통합 워크플로 부재.
  - **복제 문서 당일 드리프트 확인**: `references/`에 `engineering-baselines`와 `bin` 문서 12종 이상을 복사했으며, `references/cli-standards/experiment-rubric.md`(`15,255`바이트)가 생성 당일 이미 원본(`15,866`바이트)과 불일치함.
  - **표면적 광범위함**: Python 표준 라이브러리만으로 13개 언어·8개 프레임워크·PostgreSQL 데이터 정의어(Data Definition Language)를 다룬다고 선언하나, 비-Python 언어와 SQL 분석은 구문 트리가 아닌 정규식·텍스트 휴리스틱 기반임(`analyzers.py` 493줄, `scanner.py` 521줄, `pg_engine.py` 693줄).
  - `runtime.py`(`209`줄) 중복 구현 및 `tests/test_mutation_and_fitness_gate.py`의 `../engineering-baselines` 하드코딩 결합.

### 2.11 `dev-tools/requirements-engineering`
- **역할**: 요구사항 공학 표준(`ISO/IEC/IEEE 29148`, `EARS`, `GORE`) 정리 및 마크다운 파이프 표 기반 요구사항·추적성 매트릭스 린터(`req-lint`).
- **확인된 문제점**:
  - 지속적 통합 워크플로 부재 및 `docsync` `0/0 PASS`.
  - 마크다운 파이프 표 10개 문자열·정규식 규칙 검사에 6계층 청정 아키텍처(`domain`, `ports`, `parser`, `rules`, `adapters`, `renderers`, `cli`) `11,041`줄을 투입한 과잉 구조.
  - 엄격한 마크다운 파이프 표 템플릿만 검사 가능해 산문 명세·이슈 트래커·실제 코드 추적 불가.
  - 테스트 2건(`1,406`줄)이 `../engineering-baselines`를 하드코딩 참조하고, `.gitignore` 대상 PDF 8개가 `ref/`에 혼재함.

### 2.12 `dev-tools/source-header`
- **역할**: 소스·테스트·문서 파일 머리의 YAML 메타데이터와 `[왜][동작][확인][한계]` 4절 주석을 검사·갱신하는 린터(`257`커밋).
- **확인된 문제점**:
  - 지속적 통합 워크플로 부재 및 `docsync` `0/0 PASS`.
  - 주석 헤더 린터에 5계층 청정 아키텍처 + PEP 562 파사드(`7,063`줄) + 저장소 루트에 나열된 `test_round1_*`~`test_round5_*` 24개 파일(`9,806`줄) 구성.
  - 파일 수정마다 `updated_date` 변경을 강제해 diff 노이즈와 `ruff` `ERA001` 충돌을 유발하면서도, 정작 `dev-tools` 12개 저장소 중 2개(`central-docs-collector`, `dev-toolchain`)는 `README.md` YAML 헤더가 없고 7개는 4절 HTML 주석이 없어 자가 적용이 일관되지 않음.
  - `cli_runtime.py`(`125`줄) 중복 구현, `../engineering-baselines` 상대 경로 테스트 결합, 저장소 루트에 미추적 `.coverage`·`coverage.xml` 잔존.
