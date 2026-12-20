---
title: executive-metrics-and-structural-problems
description: 43개 등록 Git 저장소의 전체 정량 실측표와 6대 구조적 문제점 상세 분석
authors: [coralstay, ai-antigravity]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-21'
updated_date: '2026-12-21'
---

# 01. 전체 정량 실측표 및 6대 구조적 문제점

<!-- [왜] 43개 저장소 전체에 걸친 코드·문서 규모, 지속적 통합 유무, docsync 실측 여부, 작업 트리 훼손 상태를 한 표에 고정하고, 6대 구조적 문제점을 추측 없이 수치로 입증한다. -->
<!-- [동작] dev-toolchain의 workspace/repos.tsv에 등록된 43개 저장소를 대상으로 git ls-files, git status, .github/workflows, docs/docsync/facts.v1.json을 집계한 결과와 6개 핵심 문제 영역을 정리한다. -->
<!-- [확인] 2026-12-20 로컬 워크스페이스에서 Python 3 표준 라이브러리와 git 명령으로 직접 집계한 수치와 43개 README.md 전문 대조 결과에 근거한다. -->
<!-- [한계] 코드·문서 줄 수는 Git 추적 파일 기준이며 .gitignore로 제외된 외부 참조 트리(ref/, references/books/, contents/)는 별도 절에서 기술한다. -->

> [← 색인으로 돌아가기](../README.md)

---

## 1. 영역별 자원 배분 (Git 추적 파일 기준)

| 영역 | 저장소 수 | 코드(줄) | 문서(줄) | 합계(줄) | 저장소 비중 | 줄 수 비중 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **A. 메타 도구 · 에이전트 하네스 · 거버넌스** | 23 | 236,074 | 72,727 | 308,801 | 53.5% | 34.5% |
| **B. `freeride` 학습 · 도서 추출 파이프라인** | 10 | 140,190 | 7,171 | 147,361 | 23.3% | 16.5% |
| **C. 실제 시스템 · 제품 · 검증 랩 · 토이 프로젝트** | 10 | 296,681 | 142,957 | 439,638 | 23.3% | 49.1% |
| **전체 합계** | **43** | **672,945** | **222,855** | **895,800** | **100.0%** | **100.0%** |

- **A 영역(23개)**: `.github-profile`, `bin`, `cli-showcase`, `coralstay-software-factory`, `agent-orchestrator`, `claude-code-agile-hooks`, `coding-agent-git-commit-tool`, `central-docs-collector`, `dev-toolchain`, `engineering-baselines`, `engineering-standards`, `github-governance`, `omnivim`, `refactoring-domain`, `refactoring-mechanical`, `requirements-engineering`, `source-header`, `docsync`, `homebrew-tap`, `must-read-papers`, `session-checkpoints`, `troubleshooting`, `upkeep`.
- **B 영역(10개)**: `freeride`, `cloud-devops`, `coding-style-refactoring-principles`, `databases`, `doctree`, `handcrafted-cpp`, `handcrafted-java`, `handcrafted-python`, `networking`, `software-architecture`.
- **C 영역(10개)**: `canary-rollout-lab`, `ebpf-wire-to-code-tracer`, `enclave-ssh-queue`, `infra-cost-radar`, `pg-orm-boundary-lab`, `erp-toy`, `pdf-flow-markdown`, `pdf-flow-server`, `react-next-spring-postgresql-terraform-aws`, `settlebook`.

---

## 2. 43개 등록 저장소 전체 정량표 (기준일: `2026-12-20`)

`지속적 통합(CI)`은 `.github/workflows/*.yml` 존재 여부, `docsync 스냅샷`은 `docs/docsync/facts.v1.json`의 기계 파싱 원시 스냅샷 수(`0/0`은 스냅샷 배열 비어 있음), `미커밋`은 `git status --porcelain` 줄 수입니다.

| # | 저장소 경로 | 담당 | 커밋 | README(줄/바이트) | 코드(파일/줄) | 문서(파일/줄) | 지속적 통합 | `docsync` 스냅샷 | 미커밋 |
| :-: | :--- | :---: | --: | --: | --: | --: | :---: | :---: | --: |
| 1 | `.github-profile` | antigravity | 125 | 269 / 51,577 | 10 / 3,314 | 8 / 1,248 | 있음 | 미보유(허브) | 0 |
| 2 | `bin` | antigravity | 19 | 109 / 12,422 | 0 / 0 | 4 / 222 | 없음 | 0/0 PASS | 0 |
| 3 | `canary-rollout-lab` | antigravity | 10 | 104 / 12,221 | 15 / 4,132 | 9 / 759 | 있음 | 2/2 PASS | 0 |
| 4 | `cli-showcase` | antigravity | 15 | 112 / 11,131 | 8 / 11,638 | 7 / 480 | 없음 | 2/2 PASS | 0 |
| 5 | `coralstay-software-factory` | antigravity | 60 | 111 / 10,835 | 1 / 491 | 58 / 4,839 | 없음 | 0/0 PASS | 0 |
| 6 | `coralstay-software-factory/components/agent-orchestrator` | antigravity | 69 | 95 / 8,493 | 36 / 7,714 | 97 / 5,555 | 없음 | 0/0 PASS | 2 |
| 7 | `coralstay-software-factory/components/claude-code-agile-hooks` | antigravity | 220 | 98 / 9,697 | 102 / 35,347 | 162 / 9,213 | 있음 | 0/0 PASS | 2 |
| 8 | `coralstay-software-factory/components/coding-agent-git-commit-tool` | antigravity | 48 | 101 / 9,693 | 25 / 4,606 | 265 / 14,952 | 있음 | 0/0 PASS | 2 |
| 9 | `dev-tools/central-docs-collector` | antigravity | 33 | 95 / 7,729 | 56 / 21,089 | 3 / 290 | 없음 | 0/0 PASS | 0 |
| 10 | `dev-tools/dev-toolchain` | antigravity | 165 | 111 / 10,410 | 121 / 36,392 | 346 / 13,010 | 있음 | 0/0 PASS | 0 |
| 11 | `dev-tools/ebpf-wire-to-code-tracer` | antigravity | 62 | 137 / 17,207 | 138 / 64,123 | 55 / 46,805 | 릴리스 전용 | 1/1 PASS | 0 |
| 12 | `dev-tools/engineering-baselines` | antigravity | 34 | 108 / 11,022 | 64 / 22,091 | 9 / 907 | 없음 | 0/0 PASS | 0 |
| 13 | `dev-tools/engineering-standards` | antigravity | 13 | 120 / 9,757 | 2 / 455 | 13 / 900 | 없음 | 0/0 PASS | 0 |
| 14 | `dev-tools/github-governance` | antigravity | 6 | 90 / 7,418 | 2 / 557 | 15 / 638 | 있음 | 0/0 PASS | 0 |
| 15 | `dev-tools/omnivim` | antigravity | 20 | 106 / 10,113 | 121 / 21,400 | 499 / 7,669 | 있음 | 0/0 PASS | 0 |
| 16 | `dev-tools/refactoring-domain` | antigravity | 5 | 121 / 10,950 | 36 / 6,901 | 10 / 394 | 없음 | 2/2 PASS | 0 |
| 17 | `dev-tools/refactoring-mechanical` | antigravity | 11 | 140 / 14,163 | 25 / 8,338 | 16 / 1,392 | 없음 | 2/2 PASS | 0 |
| 18 | `dev-tools/requirements-engineering` | antigravity | 15 | 111 / 9,630 | 45 / 11,041 | 10 / 898 | 없음 | 0/0 PASS | 0 |
| 19 | `dev-tools/source-header` | antigravity | 257 | 111 / 8,384 | 54 / 16,869 | 65 / 4,975 | 없음 | 0/0 PASS | 0 |
| 20 | `docsync` | antigravity | 10 | 97 / 7,325 | 29 / 6,149 | 6 / 305 | 있음 | 2/2 PASS | 0 |
| 21 | `enclave-ssh-queue` | antigravity | 17 | 118 / 12,070 | 31 / 17,334 | 21 / 1,979 | 있음 | 3/3 PASS | 0 |
| 22 | `freeride` | antigravity | 19 | 96 / 9,417 | 66 / 28,399 | 29 / 1,007 | 없음 | 0/0 PASS | 0 |
| 23 | `freeride/cloud-devops` | antigravity | 11 | 86 / 7,435 | 7 / 3,039 | 7 / 305 | 없음 | 0/0 PASS | 18 |
| 24 | `freeride/coding-style-refactoring-principles` | antigravity | 16 | 81 / 6,866 | 7 / 3,770 | 6 / 234 | 없음 | 0/0 PASS | 1,625 |
| 25 | `freeride/databases` | antigravity | 15 | 84 / 6,008 | 7 / 3,726 | 6 / 231 | 없음 | 0/0 PASS | 333 |
| 26 | `freeride/doctree` | antigravity | 27 | 107 / 10,819 | 121 / 43,055 | 18 / 1,797 | 없음 | 0/0 PASS | 0 |
| 27 | `freeride/handcrafted-cpp` | antigravity | 16 | 95 / 8,044 | 7 / 3,297 | 6 / 235 | 없음 | 0/0 PASS | 64 |
| 28 | `freeride/handcrafted-java` | antigravity | 8 | 94 / 8,035 | 7 / 4,051 | 6 / 230 | 없음 | 0/0 PASS | 112 |
| 29 | `freeride/handcrafted-python` | antigravity | 27 | 131 / 11,587 | 276 / 42,972 | 73 / 2,766 | 없음 | 0/0 PASS | 0 |
| 30 | `freeride/networking` | antigravity | 5 | 81 / 7,227 | 7 / 4,239 | 4 / 138 | 없음 | 0/0 PASS | 16 |
| 31 | `freeride/software-architecture` | antigravity | 5 | 74 / 5,903 | 7 / 3,642 | 6 / 228 | 없음 | 0/0 PASS | 17 |
| 32 | `homebrew-tap` | antigravity | 7 | 82 / 4,941 | 1 / 33 | 4 / 178 | 있음 | 0/0 PASS | 0 |
| 33 | `infra-cost-radar` *(비공개)* | antigravity | 8 | 96 / 7,717 | 26 / 9,217 | 7 / 452 | 없음 | 0/0 PASS | 0 |
| 34 | `must-read-papers` | antigravity | 6 | 120 / 16,914 | 0 / 0 | 5 / 1,167 | 없음 | 0/0 PASS | 0 |
| 35 | `pg-orm-boundary-lab` | antigravity | 13 | 116 / 13,625 | 62 / 8,293 | 13 / 736 | 있음 | 0/0 PASS | 0 |
| 36 | `session-checkpoints` | antigravity | 10 | 107 / 9,006 | 20 / 5,940 | 4 / 335 | 없음 | 0/0 PASS | 0 |
| 37 | `toy-project/erp-toy` | antigravity | 1 | 48 / 4,866 | 1 / 447 | 14 / 2,452 | 없음 | 미보유 | 0 |
| 38 | `toy-project/pdf-flow-markdown` | antigravity | 4 | 73 / 6,519 | 6 / 1,599 | 10 / 733 | 있음 | 2/2 PASS | 0 |
| 39 | `toy-project/pdf-flow-server` | antigravity | 63 | 140 / 14,394 | 151 / 29,768 | 37 / 4,236 | 있음 | 13/13 PASS | 0 |
| 40 | `toy-project/react-next-spring-postgresql-terraform-aws` | claude | 79 | 911 / 101,749 | 655 / 87,043 | 119 / 8,693 | 있음 | 미보유 | 68 |
| 41 | `toy-project/settlebook` | antigravity | 97 | 133 / 14,091 | 362 / 74,725 | 100 / 76,112 | 있음 | 12/12 PASS | 0 |
| 42 | `troubleshooting` | antigravity | 41 | 72 / 5,517 | 4 / 1,148 | 12 / 1,080 | 없음 | 0/0 PASS | 0 |
| 43 | `upkeep` *(비공개)* | antigravity | 148 | 85 / 8,013 | 38 / 14,561 | 42 / 2,080 | 없음 | 0/0 PASS | 0 |

---

## 3. 6대 구조적 문제점 상세

### 3.1 수단이 목적을 압도하는 역전 현상
- 실제 최종 사용자·운영 시스템(`settlebook`, `pdf-flow-server`, `enclave-ssh-queue`, `ebpf-wire-to-code-tracer`, `canary-rollout-lab`, `infra-cost-radar`)에 비해, 이를 규율·감사·문서화·추출하는 메타 계층이 저장소 수 기준 `76.7%`, 줄 수 기준 `50.9%`를 차지합니다.
- 특히 코딩 에이전트로 메타 테스트(변이 테스트, 속성 기반 테스트, 아키텍처 적합성 테스트)와 다계층 청정 아키텍처 보일러플레이트를 대량 생성하는 비용이 낮아지면서, 실제 내용물이 비어 있거나 소규모인 저장소에도 수만 줄의 테스트·모듈이 누적됐습니다.
  - `freeride` 빈 트랙 16개의 셸 스크립트 6종 검증 테스트: `42,076`줄
  - `omnivim` Python 엔진 및 테스트: `21,368`줄(43개 모듈)
  - `requirements-engineering` 마크다운 파이프 표 린터: 6계층 구조 `11,041`줄
  - `source-header` 4절 주석 린터: 5계층 구조 `16,869`줄
  - `coding-agent-git-commit-tool` 백로그 마크다운: `236`개 파일 `13,475`줄(프로덕션 훅·설치 스크립트 `1,353`줄의 약 10배)

### 3.2 형식 통과(`PASS`)와 실제 검증·완성도의 괴리
- **지속적 통합 공백**: 43개 중 `27`개(`62.8%`)에 `.github/workflows/`가 없고, `ebpf-wire-to-code-tracer`는 릴리스 워크플로 전용이므로 푸시·병합 요청 자동 검증이 도는 저장소는 `15/43`개(`34.9%`)뿐입니다.
- **빈 스냅샷 `PASS`**: `docs/docsync/facts.v1.json` 보유 40개 중 `30`개(`75.0%`)가 `snapshots=[]`(`0/0 스냅샷 통과`) 상태에서 `PASS`를 표시합니다. 실제 테스트·보안 원시 출력을 파싱해 봉인한 저장소는 `10`개뿐이며, 통합 허브(`HUB.md`)에도 43개 중 `12`개만 집계되고 그중 `2`개(`must-read-papers`, `pg-orm-boundary-lab`)는 `0/0`입니다.
- **미구현·결함 은폐**: `agent-orchestrator`의 4/10 스텁 클래스 `JaCoCo` 제외, `claude-code-agile-hooks`의 최우선 순위 보안 우회 7건 및 실패-개방 버그 미수정, `erp-toy`의 코드 0줄 상태 `status: active` 및 프로필 상단 카드 노출, `pg-orm-boundary-lab`의 1계층 실측 0회, `pdf-flow-markdown`의 변환 엔진 미구현이 공존합니다.

### 3.3 핵심 연구 가설(실험 1 · 실험 2)의 대조 실증 미완
- **실험 1**: `Apache Lucene` 역색인 연동은 미구현 예정 상태이고, 지식 추출 핵심인 2단 시각 언어 모델(Vision-Language Model) 전사 파이프라인은 100쪽 대응표본 실험(`handcrafted-python/sample/FINAL_EXPERIMENT_REPORT.md`)에서 단일 호출 대비 통과율 하락(`89.0%` 대 `90.0%`), 호출 `2.13배`, 토큰 `1.96배`, 지연 `2.28배`, 인간 정답지 `0쪽`으로 중단됐습니다.
- **실험 2**: `cli-showcase`는 대규모 언어 모델 호출 `0회`인 오프라인 정적 동적 계획법 열거 시제품이며, 실시간 모델 연동 3-평면 제어 루프와 공통 6대 축 루브릭(`experiment-rubric.md`)은 미구현·초안 상태입니다.

### 3.4 과도한 저장소 파편화·중복·드리프트
- 명령줄 1개 이동에 `bin`, `dev-toolchain`, `engineering-baselines` 3개 저장소 동시 커밋이 필요하며, `README.md` 수치 드리프트(`39/122/65` 대 `43/126/67`, `80종` 대 `78종`)와 원격 목록 불일치(`48개` 대 `43개`)가 이미 발생했습니다.
- 외부 의존성 0개 정책으로 인해 `design/build-diagrams.py`(4분기), 명령줄 공통 런타임(6회), `claude-code-agile-hooks` 유틸리티(39파일 복제), `experiment-rubric.md` 복제본(생성 당일 원본과 불일치)이 분기됐고, 5개 저장소 테스트가 `../engineering-baselines/` 상대 경로를 하드코딩해 단독 클론 시 테스트를 건너뜁니다.
- 도메인 중복 저장소 쌍(`pdf-flow-server` 대 `pdf-flow-markdown`, `settlebook` 대 `erp-toy`, `troubleshooting` 대 `upkeep`, `doctree` 대 `handcrafted-python/scripts`)과 소비자 버전 고정 지연(`canary-rollout-lab` 대비 `pdf-flow-server` 5커밋 뒤, `settlebook` 3커밋 뒤)이 존재합니다.

### 3.5 대규모 미커밋 훼손과 문서·현실 모순
- 11개 저장소에 `2,259`건의 미커밋 변경이 방치돼 있습니다(`freeride` 하위 7개 `2,185`건, `react-next-spring-postgresql-terraform-aws` `68`건, 소프트웨어 팩토리 컴포넌트 3개 `6`건).
- `freeride` 하위 4개 저장소는 미커밋 `doctree scaffold --reset`으로 기존 커밋 파일과 `.gitignore` 71줄 보호 규칙(저작권·워터마크 차단)을 6줄로 덮어쓴 채 남아 있으며, `README.md`에는 미추적 테스트 모듈 7~10개가 기재돼 있습니다.
- `omnivim/README.md`와 `install.sh` 모순, `pdf-flow-server/README.md` 구조도와 실제 Cloud Run 임시 SQLite 구동 간 괴리, `EXPERIMENT_1_ARCHIVE_AND_CATALOG.md`의 구 디렉터리명(`media-orchestrator`) 잔재가 확인됩니다.

### 3.6 개인 머신·단일 환경 종속성과 로컬 오염
- `coding-agent-git-commit-tool/template/hooks/*`가 개인 절대 경로 심볼릭 링크를 Git에 추적하고, `session-checkpoints`, `cli-showcase`, `central-docs-collector`, `infra-cost-radar`, `upkeep`이 로컬 워크스페이스 배치에 강결합돼 있습니다.
- macOS 앱(`enclave-ssh-queue`, `infra-cost-radar`)은 Apple Developer ID 공증 부재로 수동 격리 해제가 필요하고, `ebpf-wire-to-code-tracer`는 단일 Rocky Linux 9.8 가상 머신 검증에 묶여 `M:N` 코루틴·`HTTP/2`·실시간 `TLS`를 미지원합니다.
- 상위 워크스페이스 루트(`.hypothesis` 131파일, `.pytest_cache` 4파일, `.ruff_cache` 98파일, 빈 `.worktrees/`, `nvim.log`)와 `pdf-flow-server/references/`(미추적 `17,145`파일, PDF `360`개), `ebpf-wire-to-code-tracer` 루트(컴파일 산출물 `.so`/`.dylib`/`.dSYM`과 `ref/` 약 13만 파일)에 대규모 비추적 산출물이 남아 있습니다.
