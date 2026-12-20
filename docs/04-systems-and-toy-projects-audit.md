---
title: systems-and-toy-projects-audit
description: 프로필 대문, 시스템 도구, 문헌 아카이브, 토이 프로젝트 9개 저장소의 전수 감사 기록
authors: [coralstay, ai-antigravity]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-21'
updated_date: '2026-12-21'
---

# 04. 프로필 · 시스템 · 연구 · 토이 프로젝트 9개 저장소 전수 감사

<!-- [왜] 외부에 가장 먼저 노출되는 프로필 대문(.github-profile)과 주요 프로젝트·검증 랩·문헌 저장소 8개의 실제 구현 상태, 문서 괴리, 중복, 지속 가능성을 빠짐없이 기록한다. -->
<!-- [동작] 9개 저장소의 README.md 전문(911줄 풀스택 게시판 README 포함)과 소스·테스트·워크플로·브랜치 상태를 대조한 결과를 저장소별로 정리한다. -->
<!-- [확인] 2026-12-20 기준 9개 저장소 README.md 전문 열람 및 git ls-files·git status·브랜치 대조 결과에 근거한다. -->
<!-- [한계] 라이브 Cloud Run URL의 외부 네트워크 호출은 수행하지 않고 커밋된 OPS_REPORT.md와 VERIFICATION.md 스냅샷을 기준으로 확인했다. -->

> [← 색인으로 돌아가기](../README.md)

---

## 1. 9개 저장소 요약표

| # | 저장소 | 담당 | README(줄/KB) | 추적 파일 (소스/테스트/문서) | 지속적 통합 | 작업 트리 · 브랜치 | 실체 분류 |
| :-: | :--- | :---: | --: | :--- | :---: | :--- | :--- |
| 1 | `.github-profile` (`coralstay`) | antigravity | 269 / 51.6 | 10 코드 / 8 문서 | 3 | 정상 (`main`) | 프로필 대문 + 통합 허브 |
| 2 | `enclave-ssh-queue` | antigravity | 118 / 12.1 | 65 (21 / 10 / 21) | 2 | 정상 (`main`), 미정리 원격 브랜치 1 | 실동작·테스트 완료 네이티브 보안 도구 |
| 3 | `pg-orm-boundary-lab` | antigravity | 116 / 13.6 | 103 (55 / 8 / 13) | 2 | 정상 (`main`) | 비용 중단·아카이브(0계층 스모크만 실행) |
| 4 | `must-read-papers` | antigravity | 120 / 16.9 | 13 (0 / 0 / 5) | 0 | 정상 (`main`) | 순수 문헌 큐레이션·인용 감사 원장 |
| 5 | `toy-project/erp-toy` | antigravity | 48 / 4.9 | 18 (1 / 0 / 14) | 0 | 정상 (`main`, 1커밋) | 설계 명세 껍데기 (애플리케이션 코드 0줄) |
| 6 | `toy-project/pdf-flow-markdown` | antigravity | 73 / 6.5 | 31 (3 / 3 / 10) | 1 | 정상 (`main`), 미정리 원격 브랜치 1 | 스키마·검증기·채점기 (변환 엔진 0줄) |
| 7 | `toy-project/pdf-flow-server` | antigravity | 140 / 14.4 | 272 (115 / 39 / 37) | 12 | 정상 (`main`) | 실동작·테스트 완료 서버 + 라이브 배포 |
| 8 | `toy-project/react-next-spring-postgresql-terraform-aws` | claude | 911 / 101.7 | 880 (365 / 310 / 116) | 4 | **미커밋 68건**, `main` 1커밋, 미병합 10브랜치 | 테스트 풍부한 게시판 + 무거운 로컬 가상 머신 운영 |
| 9 | `toy-project/settlebook` | antigravity | 133 / 14.1 | 634 (255 / 111 / 100) | 14 | 정상 (`main`) | 실동작·테스트 완료 정산 도메인 플랫폼 + 라이브 배포 |

---

## 2. 저장소별 상세 문제점

### 2.1 `.github-profile` (`coralstay/coralstay`)
- **역할**: GitHub 프로필 대문(`README.md`, 로컬 `~/githubs/README.md` 심볼릭 링크 원본), 통합 문서일치 검증 허브(`docs/docsync/HUB.md`), GraphQL 지표 자동 동기화 관리.
- **확인된 문제점**:
  - **상단 주요 프로젝트 노출 불균형**: 코드가 0줄인 `erp-toy`와 변환 엔진이 없는 `pdf-flow-markdown`이 실운영 서비스(`settlebook`, `pdf-flow-server`)와 동일한 상단 6대 카드 비중으로 배치돼 있음.
  - **허브 집계 범위와 표기 불일치**: 43개 등록 저장소 중 `12`개만 `HUB.md`에 집계되고 그중 `2`개(`must-read-papers`, `pg-orm-boundary-lab`)는 `0/0` 스냅샷임. `README.md` 하단은 `docsync v2`로 표기하나 `HUB.md` 제목은 `docsync v1`이고, `refactoring-domain`의 `54/57 통과`(3건 건너뜀)가 `PASS`로 집계됨.
  - **실험 1 상세 문서 드리프트**: `docs/EXPERIMENT_1_ARCHIVE_AND_CATALOG.md`가 구 경로 `~/githubs/media-orchestrator/`를 루트로 표기하고 `toy-project/`를 1개 저장소로 기재하는 등 현재 배치(5개 토이 저장소, `toy-project/pdf-flow-server`)와 불일치함.

### 2.2 `enclave-ssh-queue`
- **역할**: Apple Secure Enclave 하드웨어 키(`NIST P-256`)를 직접 제어하고 불변 Git 스냅샷 1-depth 폭발 반경·3~5파일 슬라이스·내장 diff 뷰어·`SQLite3 WAL` 아웃박스·Touch ID 토글 승인을 결합한 Swift 6 macOS 메뉴바 Secure Shell(SSH) 에이전트(외부 패키지 0개, `13,372`줄 소스 + `3,318`줄 테스트).
- **확인된 문제점**:
  - 미정리 원격 브랜치 `origin/feat/approval-slice-and-diff-viewer`(커밋 `8d47c48`, 46개 테스트 기재)가 남아 있으며 `main` 스냅샷은 `41/41` 테스트를 보고함.
  - Homebrew Cask와 공급망 보안(`SLSA v1.0`) 릴리스를 제공하면서도 `README.md` 메타데이터는 `status: draft`로 남아 있음.
  - 유료 Apple Developer ID 공증 부재로 설치 후 `xattr -dr com.apple.quarantine` 수동 해제가 필요하고, macOS 14+ Apple Silicon/T2 `NIST P-256` 키로 한정됨(Ed25519·RSA·Linux·Windows 미지원).
  - 가상화된 지속적 통합 러너(`macos-15`)에서는 실제 Secure Enclave 하드웨어 서명을 자동 검증할 수 없음.

### 2.3 `pg-orm-boundary-lab`
- **역할**: `PostgreSQL 18`과 `Hibernate 7`/`Spring Boot 4.2`(`Java 25`) 영속성 경계 6축(`EXP-01~EXP-06`)을 단일 변인으로 비교하려던 랩 저장소(`V5`, 클라우드 비용 부담으로 공식 중단·아카이브).
- **확인된 문제점** (`README.md` 자체가 투명하게 공개하고 코드에서 확인된 사항):
  - **핵심 1계층 성능 실측 0회**: 로컬 0계층 스모크(`11/11`, `EXP-06` 부분), 합성 비모수 통계 테스트(`7/7`), 파이프라인 가드(`6/6`)만 통과했고 실제 지연·처리량·메모리·Write-Ahead Logging·통계 추론 결론이 0건임.
  - `scripts/run_tier1_campaign.py`(`174`줄)는 `manifest`와 `bootJar`만 빌드하는 스텁이며 `F=12` 본 실험 루프가 미구현됨.
  - `BenchmarkRunnerApplication.java` 명령줄 분기, `.jsonl` 출력, `plain-jdbc` 프로필이 미구현이고, `infra/scripts/launch_ephemeral_bench_vm.py`에 마운트 덮어쓰기·Ubuntu 24.04 OpenJDK 25 설치 결함이 남아 있음.
  - 축별 타당도 결함 잔존: `EXP-01`/`EXP-03` 형식 가설(`H0`/`H1`) 미기재, `EXP-02` `k=7` 대 `F=12` Williams 설계 `ValueError` 충돌 및 `A4` 와이어 비대칭 교란, `EXP-04` 4.0~5.5 GiB 코퍼스·`XFS reflink`·`vmtouch` 콜드캐시 게이트 부재, `EXP-06` 4자 대사 대신 단일 테이블 `COUNT/SUM` 스텁.

### 2.4 `must-read-papers`
- **역할**: 인공지능 코딩 에이전트·결정론적 제어 관련 무중복 문헌 `48`편(8대 주제, 동료 심사·원전 32 + 프리프린트 16), 19대 소프트웨어 공학 방법론, 실무 하네스, 11개 기업 사례, 20개 저장소 `42`건 인용 감사 원장 정리.
- **확인된 문제점**:
  - 코드·테스트·지속적 통합 워크플로 모두 0건(`README.md`의 검증 명령은 수동 전용), `docsync` `0/0 PASS`.
  - 48편 중 16편(`33.3%`)이 2025~2026 프리프린트이고 실무 하네스(`pstack`, `noodle`, `brainmaxxing`, `affaan-m/ECC`)는 수명 주기가 짧아 감가상각 속도가 빠름.
  - `docs/03`의 `42`건 적대적 인용 감사 항목은 미완료 정리 목록으로 남아 있고 `docs/04`의 4대 실험 가설(`H1~H4`)도 미실행 상태임.

### 2.5 `toy-project/erp-toy`
- **역할**: `C# / .NET 8`, `Oracle Database Free 23ai`, `ASP.NET Core` + `CoreWCF`(SOAP), `Blazor Web App`, `Terraform`, Google Cloud 기반 전사적 자원 관리(Enterprise Resource Planning) 계획 저장소.
- **확인된 문제점**:
  - **극단적 문서 대 코드 불균형**: 커밋 1개(`2410bd9`), 설계 문서 14개(`266,151`바이트, `DESIGN_SPEC.md` `962`줄 `139 KB` 포함)와 참조 동기화 Python 스크립트 1개(`447`줄)뿐이며, C# 코드·`.csproj`/`.sln`·SQL 마이그레이션·Terraform·테스트·지속적 통합 워크플로·`.docsync.json`이 **전부 0개**임. 그럼에도 `README.md`는 `status: active`를 표기하고 프로필 대문 상단 6대 카드에 배치돼 있음.
  - **도메인 중복**: 불변 복식부기 원장, 기간 마감, 엄격 락 경계, 멱등 외부 발송, Google Cloud + Terraform + Playwright 구성이 이미 구현·배포된 `toy-project/settlebook`과 직접 중복됨.

### 2.6 `toy-project/pdf-flow-markdown`
- **역할**: 이미지 기반 PDF에서 읽기 흐름을 보존하는 중간 표현 스키마(`flow.ir.v1`), 포터블 마크다운 규격(`pmd.v2`), `OmniDocBench` 정렬 무의존 채점 하네스 저장소.
- **확인된 문제점**:
  - **핵심 산출물 미구현**: JSON Schema 1개, 픽스처 1개, Python 스크립트 3개(`validate_flow_ir.py`, `eval_flow_benchmark.py`, `guard_source_header_edit.py`), 단위 테스트 `16`개만 존재하며 실제 PDF 파서·레이아웃 분석기·광학 문자 인식/시각 언어 모델 변환 파이프라인·`pmd.v2` 렌더러가 0줄임.
  - 3단계 통제 비교 실험(`ADR-0002`, 후보 5종 엔진 실측)은 설계서만 존재하며 실측 대기 상태임.
  - `pdf-flow-server`(`doctree@dd5ffdc` 기반 `pmd.v1` 라이브 운영)와 직접 충돌·중복되는 이원화 상태(`pmd.v1` 대 `pmd.v2`)를 만들었으며, 미정리 원격 브랜치 `origin/docs/add-docsync-raw-collectors` 잔존.

### 2.7 `toy-project/pdf-flow-server`
- **역할**: `document-core`, `FastAPI`, `Celery`·`RabbitMQ`·`Redis`·`PostgreSQL 17`, `React 19`, `doc-repro` 오프라인 재현 번들, 12개 지속적 통합 워크플로와 Cloud Run 라이브 배포를 갖춘 비동기 PDF 변환 서버(`20,796`줄 Python 소스, `6,617`줄 테스트, `docsync` `13/13 PASS`).
- **확인된 문제점**:
  - **폐기 예정 코어 위의 대형 인프라**: `doctree@dd5ffdc`에서 이식한 `document-core`(`pmd.v1`)를 향후 `pdf-flow-markdown`(`pmd.v2`)으로 전면 교체할 계획임을 양쪽 `README.md`가 명시해, 교체 대상 코어 위에 12개 워크플로와 다중 배포 구성을 유지 중임.
  - **미완료 이름 변경 잔재**: `2026-12-19` `media-orchestrator`에서 `pdf-flow-server`로 개명했으나 라이브 URL(`media-orchestrator-gateway`), GCP 프로젝트, Python 패키지(`media_platform`, `media_orchestrator.egg-info/`), `OPS_REPORT.md`(`2026-12-17`)에 구 명칭이 남아 있음.
  - **구조도와 라이브 구동 간 괴리**: `README.md` 상단 Mermaid 도식은 `PostgreSQL 17`·`RabbitMQ 4`·`Redis 7`·`Celery`·`Prometheus`를 배치하지만, 실제 라이브 Cloud Run `managed` 배포는 월 `$10` 예산 제약으로 `/tmp/media_orch.db` 임시 SQLite와 인라인 서브프로세스를 사용해 0-스케일 시 작업 이력이 초기화됨.
  - `worker-image/`는 `.gitkeep`만 존재하는 미구현 슬롯(`/v1/images/*` 미구현)이며, `references/` 디렉터리에 `.gitignore` 대상 미추적 파일 **`17,145`개**(PDF `360`개 포함)가 디스크에 남아 있음.

### 2.8 `toy-project/react-next-spring-postgresql-terraform-aws` *(담당: `claude`)*
- **역할**: `Next.js 16`, `Spring Boot 4.1`(`Java 25`), `PostgreSQL 18`, `Terraform` AWS 기반 풀스택 게시판 + macOS UTM Rocky Linux 9.8 로컬 가상 머신·`k3s`·`SonarQube`·`Infracost` 운영 하네스(`14,040`줄 Java 소스, `34,166`줄 Java 테스트, `10,627`줄 프론트엔드 소스, `11,401`줄 프론트엔드 테스트).
- **확인된 문제점**:
  - **극단적 `README.md` 비대화**: `911`줄 / `101,749`바이트(타 저장소의 7~15배)에 AppleScript 가상 머신 프로비저닝, Secretive 키 이전, 8 GB 맥 `k3s` 메모리 계산, 커널 파라미터, 환경변수 전수표, 개별 태스크 번호(`TASK-16~74`)가 혼재함.
  - **심각한 브랜치 파편화와 미커밋 정지 상태**: `main`은 최초 커밋 1개(`86175f8`, `2026-11-06`)에 정지해 있고 나머지 `78`개 커밋이 `10`개 미병합 로컬 브랜치(`task/TASK-36`, `66`~`74`, `draft/DRAFT-25`)에 분산됨. 원격 `origin`은 `task/TASK-70`(`2026-11-29`)에서 멈춰 있고, `task/TASK-74` 작업 트리에 **`68`개 미커밋 항목**이 `2026-12-10`부터 정지해 있음.
  - **이중 인프라 스택과 미해결 운영 차단 요소**: 구 `infra/main`(EC2 Docker Compose + CloudFront)과 미적용 `infra/platform`(단일 스팟 노드 `k3s` + 인클러스터 PostgreSQL/Kafka/MinIO)이 병존하며 운영 차단 요소 9건(IMDS 차단, 스팟 중단 복구, HAProxy `PROXY`, WAF/IPv6 부재)이 미해결임.
  - `test-nfr`·`test-platform`은 메시지 출력 후 종료 코드 0을 반환하는 스텁이며, `README.md` 자체가 Claude Code 커밋 훅(`make test`)이 가상 머신에서 600초 시간 제한을 초과해 **실패-개방**됨을 명시함.
  - `scripts/`에 셸 스크립트 `37`개 대 Python `2`개로 개인 8 GB 맥-가상 머신 프록시 셸 스크립트가 비대화됨.

### 2.9 `toy-project/settlebook`
- **역할**: 외식 프랜차이즈·다점포 배달 매출 통합 정산, 불변 복식부기 원장(지연 균형 트리거), 트랜잭션 아웃박스 전표 발송, 2계층 3자 대사, 행 수준 보안(`Row-Level Security`)을 구현한 `Java 25`·`Spring Boot 4.2`·`PostgreSQL 18`·`jOOQ`/`JPA`·`Next.js 16` 플랫폼(`23,330`줄 백엔드, `14,870`줄 백엔드 테스트, `11,322`줄 프론트엔드, `5,652`줄 프론트엔드 테스트, `14`개 지속적 통합 워크플로, `docsync` `12/12 PASS`).
- **확인된 문제점**:
  - **데모·비용 제약 타협**: 라이브 Cloud Run `serverless,demo` 프로필은 단일 영역 `Cloud SQL db-f1-micro`를 쓰고 커스텀 도메인·무중단 다중 키 `HMAC`/`JWKS` 회전이 없으며, 실제 배달사·외부 회계 시스템 대신 `external-simulator`를 사용함.
  - **벤치마크 방법론 한계** (`README.md` 5절 명시): `ADR-0002` 5단계 키셋·파티셔닝 절제 실험이 로컬 단일 노드 핫 캐시 PostgreSQL 18 환경에서 `S3`/`S4` 행 수준 보안 비대칭 상태로 수행됐고, 동시성 비교 구 기준선(`baseline.json`)은 콜드 `N=1` 측정치임.
  - 최신 운영 보고서(`OPS_REPORT.md`, `2026-12-20`)가 자동 GitHub Actions가 아닌 로컬 명령줄 직접 실행으로 생성됐고, 루트(`frontend/` 외부)에 `.gitignore` 대상 `node_modules/`와 `test-results/.last-run.json` 잔존.
  - `canary-rollout-lab` 고정 커밋(`b73134a`)이 최신보다 3커밋 뒤처졌으며, `toy-project/erp-toy`와 복식부기·정산·GCP 도메인이 중복됨.
