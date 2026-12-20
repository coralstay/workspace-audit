---
title: workspace-audit
description: coralstay 워크스페이스 43개 등록 Git 저장소의 README 전수 열람, 구조적 문제점, 중복·드리프트, 인공지능 발전 내구성 평가 및 전략 의사결정 감사 기록
authors: [coralstay, ai-antigravity]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-21'
updated_date: '2026-12-21'
---

# coralstay 워크스페이스 전수 감사 — 이 레포지토리의 문제점

<!-- [왜] 43개 등록 저장소 전반에 누적된 구조적 문제, 미완성·중복·드리프트·운영 위생 결함과 인공지능 발전에 따른 지속 가능성을 빠짐없이 기록해 포트폴리오 정리와 의사결정의 기준선으로 삼기 위해 작성했다. -->
<!-- [동작] 2026-12-20 시점의 43개 저장소 README.md 전문(550,940바이트), Git 추적 코드·문서 줄 수, 지속적 통합 워크플로, docsync 스냅샷, 작업 트리 상태를 대조한 결과를 7편의 상세 마크다운 문서로 분류해 제공한다. -->
<!-- [확인] gitleaks, actionlint, source-header lint --strict를 로컬과 GitHub Actions 지속적 통합 워크플로에서 검증한다. -->
<!-- [한계] 본 문서는 2026-12-20 로컬 워크스페이스 스냅샷 기반 정적·구조 감사이며, 향후 저장소 아카이브·병합·리팩토링이 진행되면 개별 수치가 달라질 수 있다. 비공개 저장소(upkeep, infra-cost-radar)는 민감 정보를 제외한 구조적 관찰만 기록한다. -->

- **감사 기준일**: `2026-12-20` (문서 발행일 `2026-12-21`)
- **감사 대상**: `dev-tools/dev-toolchain/workspace/repos.tsv` 등록 Git 저장소 `43개` 전체 (`README.md` 총 `550,940`바이트 전수 열람 및 저장소별 실물 파일 대조)
- **총 규모 (Git 추적 파일 기준)**: 코드 `672,945`줄 + 문서 `222,855`줄 = **`895,800`줄**

---

## 1. 핵심 실측 요약

| 지표 | 실측 수치 | 비고 |
| :--- | :--- | :--- |
| 등록 Git 저장소 수 | `43`개 | `antigravity` 담당 `42`개 · `claude` 담당 `1`개 |
| 메타 도구 · `freeride` 비중 | `33/43`개 (`76.7%`) · `456,162`줄 (`50.9%`) | 실제 제품·시스템·검증 랩은 `10`개 (`23.3%`) |
| 지속적 통합(Continuous Integration) 부재 | `27/43`개 (`62.8%`) | `.github/workflows/` 보유 `16`개 중 `ebpf-wire-to-code-tracer`는 릴리스 전용 |
| `docsync` 빈 스냅샷 `PASS` (`0/0`) | `30/40`개 (`75.0%`) | 원시 산출물 기계 파싱 보유 `10`개 · `facts.v1.json` 미보유 `3`개 |
| 미커밋 작업 트리 보유 저장소 | `11/43`개 · 총 `2,259`건 | `freeride` 하위 7개(`2,185`건), 풀스택 게시판(`68`건), 팩토리 컴포넌트 3개(`6`건) |
| `freeride` 17개 트랙 실습 실물 | `16/17`개 트랙 `practice/` `0`개 | 유일한 생성 트랙 `handcrafted-python`도 직접 푼 `main.py` `0/151`개 |
| 인공지능(Artificial Intelligence) 발전 고위험 저장소 | 약 `28~30`개 (`65~70%`) | 임시 에이전트 하네스·정적 도서 전사·코드 0줄 설계서·전형적 게시판 |

---

## 2. 6대 구조적 문제점 요약

1. **수단이 목적을 압도함**: 전체 저장소의 `76.7%`(`33`개)와 추적 줄 수의 `50.9%`(`456,162`줄)가 메타 도구·에이전트 규율 훅·도서 스캐폴드 파이프라인에 집중돼 있으며, `freeride`에서는 `125,000`줄 이상의 파이프라인·메타 테스트가 빈 트랙 16개와 미풀이 문제 151개를 감싸고 있습니다.
2. **통과(`PASS`) 지표의 착시**: `27/43`개에 지속적 통합이 없고 `30/40`개 `docsync` 보고서가 `0/0` 빈 스냅샷으로 `PASS`를 표시합니다. `agent-orchestrator`의 4/10 스텁 클래스, `claude-code-agile-hooks`의 미수정 보안 우회 7건, `erp-toy`의 애플리케이션 코드 0줄, `pg-orm-boundary-lab`의 1계층 실측 0회가 형식 문서 뒤에 가려져 있습니다.
3. **핵심 가설의 실증 미완 또는 반증**: 프로필 대문이 내건 실험 1(`Apache Lucene` 연동 예정, 2단 시각 언어 모델 파이프라인은 단일 패스 대비 열세로 중단)과 실험 2(`cli-showcase`는 대규모 언어 모델 호출 0회 오프라인 시제품, 루브릭 초안) 모두 라이브 대조 실증 없이 실험 기구 저장소만 43개로 확장됐습니다.
4. **과도한 저장소 파편화와 중복·드리프트**: `bin` · `dev-toolchain` · `engineering-baselines` 3중 잠금 수정, `design/build-diagrams.py` 4개 분기 복제, 명령줄 공통 런타임 6회 재구현, `../engineering-baselines` 상대 경로 테스트 강결합, `pdf-flow-server` 대 `pdf-flow-markdown`, `settlebook` 대 `erp-toy`, `troubleshooting` 대 `upkeep` 중복이 누적됐습니다.
5. **대규모 미커밋 훼손과 문서·실구현 모순**: `freeride` 하위 4개 저장소의 미커밋 `--reset`이 기존 커밋 파일과 `.gitignore` 71줄 보호 규칙(저작권·워터마크 차단)을 6줄로 훼손했고, `react-next-spring-postgresql-terraform-aws`는 `main` 1커밋·미병합 10브랜치·68건 미커밋·911줄 `README.md` 상태로 정지해 있습니다.
6. **개인 머신·단일 환경 종속성**: 유료 공증 없는 macOS 전용 앱(`xattr` 수동 해제), 단일 Rocky Linux 9.8 가상 머신 커널 검증(`M:N` 코루틴·`HTTP/2`·실시간 `TLS` 미지원), Git에 커밋된 개인 절대 경로 심볼릭 링크(`coding-agent-git-commit-tool/template/hooks/*`)가 재현성을 제한합니다.

---

## 3. 문서 지도 (빠짐없는 전수 감사 기록)

| 번호 | 문서 | 수록 내용 |
| :---: | :--- | :--- |
| **01** | [`docs/01-executive-metrics-and-structural-problems.md`](docs/01-executive-metrics-and-structural-problems.md) | 43개 저장소 전체 정량 지표표 및 6대 구조적 문제점 상세 근거 |
| **02** | [`docs/02-dev-tools-and-bin-audit.md`](docs/02-dev-tools-and-bin-audit.md) | `bin` 및 `dev-tools/*` 12개 저장소 개별 전수 감사 |
| **03** | [`docs/03-factory-ops-and-infra-audit.md`](docs/03-factory-ops-and-infra-audit.md) | 소프트웨어 팩토리 4개, 운영·문서·인프라 8개 등 12개 저장소 개별 전수 감사 |
| **04** | [`docs/04-systems-and-toy-projects-audit.md`](docs/04-systems-and-toy-projects-audit.md) | 프로필 대문, 시스템 도구, 연구 목록, 토이 프로젝트 9개 저장소 개별 전수 감사 |
| **05** | [`docs/05-freeride-tracks-audit.md`](docs/05-freeride-tracks-audit.md) | `freeride`, `doctree`, 하위 8개 독립 트랙 및 9개 내장 트랙(10개 저장소·17개 트랙) 전수 감사 |
| **06** | [`docs/06-cross-repo-overlaps-and-drift.md`](docs/06-cross-repo-overlaps-and-drift.md) | 저장소 간 중복, 복제 분기, 숨은 상대 경로 결합, 수치 드리프트, 로컬 오염 전수 목록 |
| **07** | [`docs/07-ai-durability-and-strategic-decision.md`](docs/07-ai-durability-and-strategic-decision.md) | 인공지능 발전에 따른 43개 저장소 3등급 내구성 분류 및 지속 여부 의사결정 프레임워크(A안·B안·C안) |

---

## 4. 검증 및 라이선스

- **자체 검증**: `gitleaks`, `actionlint`, `source-header lint --strict .` ([`.github/workflows/ci.yml`](.github/workflows/ci.yml))
- **라이선스**: `AGPL-3.0-only` ([`LICENSE`](LICENSE))
