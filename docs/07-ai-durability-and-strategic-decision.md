---
title: ai-durability-and-strategic-decision
description: 인공지능 발전에 따른 43개 저장소 3등급 내구성 분류 및 향후 지속 여부 의사결정 프레임워크
authors: [coralstay, ai-antigravity]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-21'
updated_date: '2026-12-21'
---

# 07. 인공지능(Artificial Intelligence) 발전 내구성 분석 및 전략 의사결정

<!-- [왜] 인공지능 코딩 에이전트와 멀티모달 모델이 더 발전했을 때 43개 저장소 중 무엇이 대체·도태되고 무엇이 남는지 구분하고, 포트폴리오 지속·축소·전환의 의사결정 기준을 명시한다. -->
<!-- [동작] 43개 저장소 전체를 3개 내구성 등급(고위험·중간·고내구성)으로 분류하고, 4단 의사결정 프레임워크(왜 필요한가·어떻게 동작하는가·무엇으로 확인하는가·어디까지이고 대가·한계는 무엇인가)로 3개 대안을 비교한다. -->
<!-- [확인] 01~06편의 실측 지표(코드·문서 비중, 지속적 통합, 2단 시각 언어 모델 실험 패배 수치, 미완성·중복 현황)를 분류 근거로 사용한다. -->
<!-- [한계] 향후 모델·플랫폼 벤더의 제품 로드맵은 외부 불확실성이므로, 개별 저장소의 생존 여부는 기술적 대체 가능성과 유지비 구조에 근거한 구조적 판단이다. -->

> [← 색인으로 돌아가기](../README.md)

---

## 1. 인공지능이 더 발전하면 무엇이 사라지고 무엇이 남는가

### 1.1 고위험 — 빠르게 사라지거나 유지비 부채로 전락할 영역 (29개 저장소, 67.4%)

1. **현재 코딩 에이전트 결함을 외부에서 막는 임시 하네스·규율 껍데기 (11개)**
   - 대상: `claude-code-agile-hooks`, `coralstay-software-factory`, `agent-orchestrator`, `coding-agent-git-commit-tool`, `session-checkpoints`, `cli-showcase`, `source-header`, `requirements-engineering`, `refactoring-mechanical` *(PostgreSQL `relfilenode` 실측 부분 제외)*, `engineering-baselines` *(`cli-matrix`·에이전트 편의 규격 부분)*, `central-docs-collector` *(4개 벤더 세션 로그 스크래퍼 부분)*.
   - **사라지는 이유**: 대규모 언어 모델(Large Language Model)의 지시 추종·장문 맥락 유지·도구 호출 정확도가 높아지고, 코딩 에이전트 플랫폼 자체가 운영체제/컨테이너 샌드박스, 네이티브 서브에이전트 격리, 세션 영속화, 언어 서버 프로토콜(Language Server Protocol) 기반 리팩토링을 내장하면 외부 문자열 매칭 훅·벤더 전용 `claude -p` 강제 종료(`kill -9`) 래퍼·로컬 로그 스크래퍼는 효용보다 유지·우회 대응 비용이 커집니다.

2. **정적 도서 전사·타이핑 카타 공장과 요약 목록 (13개)**
   - 대상: `freeride`, `doctree`, `cloud-devops`, `coding-style-refactoring-principles`, `databases`, `handcrafted-cpp`, `handcrafted-java`, `handcrafted-python`, `networking`, `software-architecture`, `engineering-standards`, `must-read-papers` *(내부 저장소 인용 감사 원장 제외)*, `omnivim`.
   - **사라지는 이유**: 멀티모달 모델이 원본 PDF 페이지·수식·도표를 단일 패스로 읽는 성능이 이미 이 워크스페이스의 2단 파이프라인을 앞섰습니다(`FINAL_EXPERIMENT_REPORT.md`: 단일 패스 `90.0%` 대 2단 `89.0%`, 비용 2배). 또한 `125,000`줄의 스캐폴드·메타 테스트로 빈 트랙 16개와 정적 타이핑 카타를 유지하는 방식은 공식 문서·실제 코드베이스 기반 대화형 실습 생성에 구조적으로 밀립니다.

3. **실행·실측 없는 설계서 껍데기와 전형적 웹 애플리케이션 (5개)**
   - 대상: `toy-project/erp-toy`(애플리케이션 코드 0줄), `toy-project/react-next-spring-postgresql-terraform-aws`(전형적 생성·조회·수정·삭제 게시판 + 개인 8GB 맥 가상 머신 운영), `toy-project/pdf-flow-markdown`(커스텀 레이아웃 중간 표현 부분; 변환 엔진 0줄), `toy-project/pdf-flow-server`(교체 예정 코어 위의 표준 FastAPI·Celery 보일러플레이트 부분; 악성 PDF 보안·`doc-repro` 제외), `pg-orm-boundary-lab`(1계층 성능 실측 0회인 현행 아카이브 상태 한정).
   - **사라지는 이유**: 표준 웹 애플리케이션 보일러플레이트, 멀티 큐 업로드 서버, 장문 사전 설계 문서는 코딩 에이전트가 가장 먼저 상품화한 영역입니다.

### 1.2 중간 내구성 — 유효한 결정론적 기반이나 과잉 파편화·축소 필요 영역 (7개 저장소, 16.3%)

- 대상: `.github-profile`, `bin`, `dev-toolchain`, `homebrew-tap`, `upkeep`, `docsync`, `refactoring-domain`.
- **성격**:
  - `dev-toolchain` + `bin` + `upkeep` + `homebrew-tap`: 결정론적 환경 재현·서명 분리·패키지 배포 자체는 인공지능 발전과 무관하게 필요하나, 현행 3중 잠금 구조와 수만 줄 메타 코드는 대폭 단순화가 필요합니다.
  - `docsync`: 5절 `README.md` 서식 강제는 임시 규율이나, **원시 테스트·보안 XML/JSON 기계 재파싱을 통한 거짓 완료 차단**은 에이전트가 문서와 코드를 많이 생성할수록 가치가 커집니다.
  - `refactoring-domain`: `.refactoring-domain/` 절차 의식은 무겁지만, **반례 시드 고정·차분 오라클·형식 검증기(`Z3`, `TLA+`, `Alloy 6`, `Lean 4`) 연동** 개념은 에이전트가 형식 명세를 작성할수록 더 유효해집니다.

### 1.3 고내구성 — 인공지능이 발전할수록 가치가 유지·상승하는 영역 (7개 저장소, 16.3%)

확률적 모델의 추론 능력만으로 대체할 수 없는 **4가지 물리적·제도적 경계**에 기반합니다.

| 경계 유형 | 해당 저장소 | 대체 불가 근거 | 잔존 리스크 |
| :--- | :--- | :--- | :--- |
| **하드웨어·플랫폼 비우회 승인·보안 경계** | `enclave-ssh-queue`, `dev-tools/github-governance` | 에이전트 자율성이 높아질수록 에이전트가 스스로 우회할 수 없는 하드웨어 키 승인(Secure Enclave)과 플랫폼 규칙 집합(GitHub Rulesets)의 가치가 커짐 | Apple·GitHub·에이전트 벤더의 네이티브 기능 내장 리스크, macOS 공증 비용 |
| **실커널·하드웨어·운영체제 물리 실측** | `dev-tools/ebpf-wire-to-code-tracer` *(C/커널 코어)*, `troubleshooting` *(실전 장애 최소 재현 코드)* | 커널 스케줄러·네트워크 스택 나노초 지연과 소켓 프레이밍 버그는 추론으로 알 수 없고 실커널·실바이너리 측정이 필수 | `ebpf`의 `M:N` 코루틴·`HTTP/2`·`TLS` 미지원 및 7만 줄 Python/문서 무게; `troubleshooting` N=1 과잉 래퍼 |
| **고위험 도메인 불변식·배포 안전 오라클** | `toy-project/settlebook`, `canary-rollout-lab` *(카나리·SQL 가드 코어)* | 코드 생성 비용이 낮아질수록 병목은 불변 복식부기·3자 대사·동시성 검증·파괴적 스키마 변경 차단·자동 롤백으로 이동 | `settlebook` 외부 시뮬레이터 한계, `canary-rollout-lab` Cloud Run v2 한정 |
| **에이전트 무관 실용 운영 도구** | `infra-cost-radar` | 다중 클라우드·구독 비용 로컬 집계는 인간 운영자의 지속적 가시성 문제 | 지속적 통합 부재, macOS 미공증 |

---

## 2. 이 작업을 계속 이어나갈지 의사결정 프레임워크

### 2.1 왜 필요한가 (문제와 배경)
- 현재 1인이 `43`개 저장소(`895,800`줄)를 동시에 운영하면서 **고내구성 자산(7개)의 완성도**가 **고위험 메타 계층·빈 스캐폴드(29개)의 유지·동기화 비용**에 잠식되고 있습니다.
- 현행 방식으로는 지속적 통합 공백(`27/43`), `0/0` 빈 `docsync` 통과(`30/40`), `2,259`건의 미커밋 훼손, 실험 1·2의 미완 대조 실증, 임시 하네스의 감가상각을 해소할 수 없습니다.

### 2.2 대안 비교 (어떻게 동작하는가 · 무엇으로 확인하는가 · 어디까지이고 대가·한계는 무엇인가)

| 항목 | A안: 현행 유지 (43개 병행) | B안: 선별 집중 · 통합 (추천) | C안: 전면 아카이브 후 신규 전환 |
| :--- | :--- | :--- | :--- |
| **어떻게 동작하는가** | 43개 저장소 전부를 계속 유지·동기화하고 실험 1·2 도구와 `freeride` 트랙을 추가 확장 | ① 고위험 임시 하네스·빈 스캐폴드·중복 저장소(~29개)를 동결·아카이브 또는 단일 도구 저장소로 축소 ② 고내구성 핵심 4~6개 저장소(`enclave-ssh-queue`, `settlebook`, `ebpf-wire-to-code-tracer` 코어, `canary-rollout-lab`, `docsync` 원시 파서, `github-governance`)에 집중 ③ 실험 1·2는 새 도구 제작을 중단하고 현 도구로 라이브 대조 실험 1회만 수행·기록 후 종료 | 기존 43개 전체를 읽기 전용 아카이브로 전환하고, 실제 외부 사용자가 있는 단일 제품 또는 단일 연구 저장소 1개만 새로 착수 |
| **무엇으로 확인하는가** | 전 저장소 드리프트 0건·지속적 통합 100% 여부(현재 `2,259`건 미커밋, `27/43` 지속적 통합 부재로 실패) | ① 활성 저장소 `5~7`개 이하 축소 ② 활성 저장소 전원 지속적 통합 `100%` 통과 및 `docsync` 원시 스냅샷 `>0` ③ 핵심 자산 진전(`enclave-ssh-queue` 공증/릴리스, `ebpf` 실사용 프로토콜 확장 또는 `settlebook` 실측 보강, 실험 1·2 대조 수치 1건 확정) | 신규 단일 프로젝트의 실사용자 지표·단일 저장소 완결성 |
| **어디까지이고 대가·한계는 무엇인가** | 1인 유지 한계를 이미 초과했으며, 에이전트 플랫폼 진화 시 메타 계층 29개의 매몰 비용이 계속 누적됨 | **적용 경계**: `freeride` 17트랙 확장, `erp-toy` 착수, `claude-code-agile-hooks`/`agent-orchestrator`/`source-header`/`req-lint` 고도화 중단.<br>**대가**: 기존 메타 도구에 투입한 수십만 줄을 매몰 비용으로 수용해야 하며, 아카이브·중복·미커밋 정리에 초기 1~2주 정리 비용 필요 | 이미 실구동·실검증까지 도달한 핵심 자산(`enclave-ssh-queue`, `settlebook`, `ebpf-wire-to-code-tracer`, `canary-rollout-lab`)의 누적 공학 가치까지 포기하게 됨 |

### 2.3 추천 방향 (B안 요약)
- **지속할 축**: 하드웨어 승인 경계(`enclave-ssh-queue`), 실커널 나노초 계측(`ebpf-wire-to-code-tracer` 커널 코어), 금융 불변식·점진적 배포 검증(`settlebook` + `canary-rollout-lab`), 원시 산출물 기계 검증(`docsync` 원시 파서 + 형식 검증기 오라클), 플랫폼 규칙 집합(`github-governance`).
- **중단·동결할 축**: `freeride` 17트랙 도서 전사·카타 공장, 코드 0줄 `erp-toy`, `pdf-flow-server`와 충돌하는 이중 PDF 스택 중 하나, 벤더 종속 외부 훅·프로세스 강제 종료 하네스 확장(`claude-code-agile-hooks`, `agent-orchestrator`, `source-header`, `req-lint`, `refactoring-mechanical`의 5단계 잠금).
