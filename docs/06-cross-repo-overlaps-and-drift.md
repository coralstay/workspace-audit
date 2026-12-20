---
title: cross-repo-overlaps-and-drift
description: 43개 저장소 전반에 걸친 중복 구현, 복제 분기, 숨은 결합, 수치 드리프트, 지속적 통합 및 docsync 공백 전수 목록
authors: [coralstay, ai-antigravity]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-21'
updated_date: '2026-12-21'
---

# 06. 저장소 간 중복 · 복제 분기 · 결합 · 드리프트 전수 목록

<!-- [왜] 단일 저장소 내부에서는 보이지 않는 다중 저장소 간 구조적 마찰, 복제 드리프트, 숨은 상대 경로 의존, 버전 고정 지연을 한곳에 정리한다. -->
<!-- [동작] 43개 저장소 교차 점검에서 직접 관찰된 11개 유형의 횡단 결합·중복·오염 사례를 근거 파일과 해시·수치와 함께 나열한다. -->
<!-- [확인] 2026-12-20 기준 Git 커밋 이력, 파일 바이트·줄 수 비교, grep 탐색 결과에 근거한다. -->
<!-- [한계] 원격 GitHub에만 존재하고 repos.tsv에 없는 5개 저장소(Backlog.md, central-docs, github-gardenning, langgraph, llama_index)의 내부 코드는 본 감사 범위에 포함하지 않았다. -->

> [← 색인으로 돌아가기](../README.md)

---

## 1. 3중 잠금 수정 결합 및 단일 정본 파편화

| 결합 대상 | 원인 | 관찰된 드리프트 |
| :--- | :--- | :--- |
| `bin` ↔ `dev-toolchain` ↔ `engineering-baselines` | 명령줄 도구 1개 추가·이동 시 `bin/<cmd>` + `bin/README.md`, `dev-toolchain/workspace/{links,tools,tools-ignore}.tsv`, `engineering-baselines/catalog/bin-cli-catalog.json` 3곳 동시 커밋 필요 (`2026-12-20` `krayctl` 이동: `784824d`, `af1dcfc`, `0514a17`) | `dev-toolchain/README.md`: `39/122/65` 기재 대 실제 `43/126/67` · `engineering-baselines/README.md`: 본문 `80종` 대 97행 표 `78종` |
| `dev-toolchain/workspace/repos.tsv` ↔ `github-governance/rulesets/catalog.json` | 로컬 저장소 배치(`43`개)와 원격 보호 수준(`48`개)이 두 저장소에 수동 이중 관리됨 | 신규 저장소 생성·소유권 변경 시 2개 저장소 + `TIERS_AND_INVENTORY.md` + `tests/test_workspace.py`(`OWNERS` 사전)까지 동시 수정 필요 |

---

## 2. 코드·문서 복제 및 분기 (외부 의존성 0개 원칙의 부작용)

1. **`design/build-diagrams.py` 4중 복제·분기 (전부 테스트 0개)**:
   - `coralstay-software-factory/design/build-diagrams.py`: `491`줄 (`2e5804575811`, `~/githubs/bin/build-diagrams` 링크)
   - `coralstay-software-factory/components/agent-orchestrator/design/build-diagrams.py`: `210`줄 (`f5ef3f7729a7`)
   - `coralstay-software-factory/components/claude-code-agile-hooks/design/build-diagrams.py`: `207`줄 (`76e9c56eaa41`)
   - `coralstay-software-factory/components/coding-agent-git-commit-tool/design/build-diagrams.py`: `218`줄 (`7a55b1ef325a`)
   - 하위 컴포넌트 복사본들은 비멱등 SVG 후처리 결함이 `draft-11`, `draft-23`에 보고됨.
2. **명령줄 공통 런타임(`CLI-01~09`) 6회 중복 재구현**:
   - `engineering-baselines/cli_runtime.py` (`413`줄)
   - `refactoring-domain/runtime.py` (`225`줄)
   - `refactoring-mechanical/runtime.py` (`209`줄)
   - `central-docs-collector/collector/runtime.py` (`170`줄)
   - `source-header/cli_runtime.py` (`125`줄)
   - `requirements-engineering/signals.py` (`95`줄)
3. **`claude-code-agile-hooks` 39개 훅 파일 간 유틸리티 복사**:
   - 훅 간 `import` 금지 원칙(`P-2`) 때문에 동일 파싱·경로 검사 유틸리티가 39개 파일에 복제됐고, 따옴표 heredoc 파싱 버그가 13개 훅에 동시 복제됨(`draft-19`).
4. **표준 문서 미러링 당일 드리프트**:
   - `refactoring-mechanical/references/`가 `engineering-baselines`와 `bin` 문서 12종 이상을 복사했으며, `experiment-rubric.md`가 생성 당일 원본(`15,866`바이트)과 복사본(`15,255`바이트)으로 분기됨.
5. **장애 재현 코드 중복·분기 (`troubleshooting` 대 `upkeep`)**:
   - `troubleshooting/troubleshooting-1/`(`framing_demo.c` `253`줄, `secretive_repro.py` `390`줄) 대 `upkeep/runbooks/secretive-short-read/`(`framing_demo.c` `228`줄, `secretive_short_read_repro.py` `266`줄).

---

## 3. 도메인 및 기능 중복 저장소 쌍

| 중복 쌍 | 중복 영역 | 충돌·비효율 지점 |
| :--- | :--- | :--- |
| `toy-project/pdf-flow-server` 대 `toy-project/pdf-flow-markdown` | PDF → 포터블 마크다운 변환 | `pdf-flow-server`는 `doctree` 기반 `pmd.v1`으로 라이브 운영 중이나, `pdf-flow-markdown`은 `doctree` 구조 실패를 이유로 `flow.ir.v1`·`pmd.v2`를 새로 설계(변환기 0줄). 교체 예정 코어 위에 대형 서버 인프라를 유지하는 모순 상태 |
| `toy-project/settlebook` 대 `toy-project/erp-toy` | 불변 복식부기 원장 · 기간 마감 · 멱등 발송 · Google Cloud + Terraform | `settlebook`이 38,000줄 규모로 이미 구현·배포됐으나 `erp-toy`가 `C# / Oracle 23ai` 스택으로 `266 KB` 설계서만 중복 착수(코드 0줄) |
| `freeride/doctree` 대 `freeride/handcrafted-python/scripts/handcrafted` | 광학 문자 인식 · 시각 언어 모델 · 카타 생성 · 스니펫 관리 | 각 `42,356`줄, `40,853`줄의 별도 파이프라인 코드베이스가 핵심 기능을 이중 구현 |
| `claude-code-agile-hooks` · `coding-agent-git-commit-tool` · `canary-rollout-lab` · `upkeep` | 코딩 에이전트 가드레일·커밋/푸시 차단·규칙 배포 | 4개 저장소가 각기 독립 스크립트(`hooks/*.py`, `.githooks/`, `guard_source_header_edit.py`, `install-antigravity-rules.sh`)로 에이전트 제어 분산 구현 |
| `engineering-standards` · `requirements-engineering` · `engineering-baselines` · `refactoring-mechanical` · `refactoring-domain` · `source-header` · `github-governance` | 공학 표준·규칙·린터 | 7개 저장소로 파편화돼 각각 `.docsync.json`, `.source-header.json`, `docs/`, `LICENSE`, 명령줄 래퍼를 중복 유지 |

---

## 4. 숨은 형제 경로 결합 및 소비자 버전 지연

- **숨은 `../engineering-baselines` 테스트 결합 (5개 저장소)**: `dev-toolchain/workspace/tools-ignore.tsv`가 `arch-fitness.py`와 `mut-audit.py`를 저장소 로컬 전용으로 선언했으나, `source-header`, `requirements-engineering`, `central-docs-collector`, `dev-toolchain`, `refactoring-mechanical` 5개 저장소 테스트가 `../engineering-baselines/` 상대 경로를 하드코딩해 단독 클론 시 조용히 `skipTest`됨. 반대로 `omnivim`은 `3,466`줄의 품질 테스트를 자체 중복 작성함.
- **기타 워크스페이스 상대/절대 경로 강결합**:
  - `coding-agent-git-commit-tool/template/hooks/*`: 개인 절대 경로 심볼릭 링크 Git 커밋.
  - `cli-showcase/scripts/build_site.py`: `dev-tools/engineering-baselines/catalog/bin-cli-catalog.json` 하드코딩.
  - `session-checkpoints`: `~/githubs`와 `dev-tools/dev-toolchain/workspace/repos.tsv` 하드코딩.
  - `refactoring-domain/corpus/`: 형제 저장소 `refactoring-mechanical`과 `req-lint` 회귀 픽스처 상향 결합.
- **`canary-rollout-lab` 소비자 커밋 고정 지연**:
  - `canary-rollout-lab` 최신 커밋: `af11d78`
  - `toy-project/pdf-flow-server` 고정 커밋: `2d801cc` (`5`커밋 뒤, 엔진·훅 하드닝 커밋 `b72508f`, `b73134a`, `1147e69` 누락)
  - `toy-project/settlebook` 고정 커밋: `b73134a` (`3`커밋 뒤, `1147e69` 누락)

---

## 5. 전역 거버넌스·위생 공백

- **지속적 통합 부재**: `27/43`개(`62.8%`) 저장소에 `.github/workflows/` 없음(`ebpf-wire-to-code-tracer` 릴리스 전용 포함 시 푸시·병합 요청 자동 검증 부재 `28/43`개, `65.1%`).
- **`docsync` 형식 통과 편중**: `facts.v1.json` 보유 `40`개 중 `30`개(`75.0%`)가 `snapshots=[]`(`0/0 PASS`).
- **라이선스 불일치**: `facts.v1.json` 집계 기준 `AGPL-3.0-only` `34`개, `Apache-2.0` `4`개(`github-governance`, `pdf-flow-markdown`, `pg-orm-boundary-lab`, `settlebook`), `GPL-2.0-only` `1`개(`ebpf-wire-to-code-tracer`), `MIT` `1`개(`infra-cost-radar`).
- **미커밋 소유권 전환 초안 잔존**: `repos.tsv`는 소프트웨어 팩토리 3개 컴포넌트를 `antigravity`로 이관했으나, 이전 담당 시기 작성된 6개 미추적 초안(`draft-11/12`, `draft-19/20`, `draft-23/24`)의 최우선 순위 결함이 미수정 상태로 방치됨.
- **로컬 워크스페이스 및 저장소 루트 오염**:
  - `~/githubs` 루트: `.hypothesis`(`131`파일), `.pytest_cache`(`4`파일), `.ruff_cache`(`98`파일), 빈 `.worktrees/`, `nvim.log`(`0`바이트), `PyCharmHome/.idea`.
  - `toy-project/pdf-flow-server/references/`: 미추적 `17,145`파일(PDF `360`개).
  - `dev-tools/ebpf-wire-to-code-tracer`: 루트에 컴파일 바이너리·`.dSYM`과 `ref/` 약 `130,000`파일.
  - `toy-project/settlebook`: 루트에 `node_modules/`와 `test-results/.last-run.json`.
  - `claude-code-agile-hooks`, `source-header`: 루트에 미추적 `.coverage`, `coverage.xml`.
