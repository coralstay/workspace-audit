---
title: freeride-tracks-audit
description: freeride, doctree, 8개 독립 학습 트랙 및 9개 내장 트랙(10개 저장소·17개 트랙)의 실물 대조, 미커밋 리셋 원인, 파이프라인 실측 실패 전수 감사 기록
authors: [coralstay, ai-antigravity]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-21'
updated_date: '2026-12-21'
---

# 05. `freeride` · `doctree` · 17개 학습 트랙 (10개 저장소) 전수 감사

<!-- [왜] 10개 Git 저장소(17개 학습 트랙)에 125,000줄 이상의 파이프라인·메타 테스트가 투입됐음에도 실제 실습 산출물이 비어 있고 2,185건의 미커밋 훼손 상태가 발생한 원인과 실증 결과를 기록한다. -->
<!-- [동작] 10개 저장소의 README.md, freeride/layout.yaml, handcrafted-python/sample/FINAL_EXPERIMENT_REPORT.md, git status·git diff·디스크 실물을 대조해 트랙별 현황, 리셋 훼손 원인, 파이프라인 실패 수치, 저작권 위험을 정리한다. -->
<!-- [확인] 2026-12-20 기준 10개 저장소 README.md 전문 열람 및 파일 시스템·Git 상태 전수 대조에 근거한다. -->
<!-- [한계] 저작권이 있는 원서 본문(contents/) 내용은 열람하지 않고 파일 수·확장자·디렉터리 구조와 공개된 보고서(FINAL_EXPERIMENT_REPORT.md) 수치만 확인했다. -->

> [← 색인으로 돌아가기](../README.md)

---

## 1. 트랙 수 불일치 ("15개" 대 "17개" 대 "9개 하위 저장소")

- `freeride/layout.yaml`은 총 **19개 구성 요소**를 정의합니다.
  - 컨트롤러 독립 Git 저장소 `1`개: `doctree`
  - 툴체인 심볼릭 링크 `1`개: `dev-toolchain -> ../dev-tools/dev-toolchain`
  - **17개 학습 트랙**: 독립 Git 저장소 `8`개(`cloud-devops`, `coding-style-refactoring-principles`, `databases`, `handcrafted-cpp`, `handcrafted-java`, `handcrafted-python`, `networking`, `software-architecture`) + `freeride` 내부 직접 추적 디렉터리 `9`개(`architecture`, `business`, `handcrafted-ts`, `it-certifications`, `law`, `learning`, `math`, `real-estate`, `research`).
- `doctree/docs/GUIDE.md`(649행)와 에이전트 스킬 문서에 남아 있는 **"15개 트랙"** 표기는 `2026-12-10` 구 `devOps-LifeCycle` 저장소가 `cloud-devops`·`networking`·`software-architecture` 3개로 분할되기 전의 구 수치 드리프트입니다.

---

## 2. 17개 트랙 전체 실물 현황표 (원본 대 생성물 대 직접 풀이)

| 저장소 / 트랙 군 | `.gitignore` 대상 `contents/` 원본 | 디스크 `content_data/` | 디스크 `practice/` | 디스크 `tips/` | 직접 푼 문제 (`main.*`) | 현재 상태 |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| **`handcrafted-python`** | 26개 디렉터리 (`29,276`파일: PDF 24 등) | 15개 디렉터리; 5권 `151`개 활성 `.txt`, **10권 0개** (`18,028`개 `content_data_pending/` 격리) | 5트랙 `151`개 생성(자체 작성 39 + 상용 서적 112) | 2파일 | **`0 / 151`** (전부 `def main() -> None: pass` 스텁) | 유일하게 생성 문제 존재; `golden_pack.v1.json` 88항목 |
| **`cloud-devops`** | PDF 10 + MD 2 | 0 | 0 | 0 | 0 | 빈 스캐폴드 + 셸 6개 + 테스트 `4,964`줄(9/10 미추적) |
| **`coding-style-refactoring-principles`** | PDF 35 | 0 | 0 *(`HEAD`의 `1,558`파일 작업 트리 삭제)* | 0 | 0 | 미커밋 리셋 훼손 + 셸 6개 + 테스트 `5,347`줄(7/8 미추적) |
| **`databases`** | PDF 18 | 0 | 0 *(`HEAD`의 `270`파일 작업 트리 삭제)* | 0 | 0 | 미커밋 리셋 훼손 + 셸 6개 + 테스트 `4,914`줄(7/8 미추적) |
| **`handcrafted-cpp`** | 30개 디렉터리 (`10,753`파일) | 0 | 0 *(`HEAD`의 커스텀 `scripts/` 40개·`CMakeLists.txt` 삭제)* | 0 | 0 | 미커밋 리셋 훼손 + 셸 6개 + 테스트 `5,555`줄(9/10 미추적) |
| **`handcrafted-java`** | PDF 20 | 0 | 0 *(`HEAD`의 `src/` Java 77개·Gradle 래퍼 삭제)* | 0 | 0 | 미커밋 리셋 훼손 + 셸 6개 + 테스트 `5,978`줄(9/10 미추적) |
| **`networking`** | PDF 4 | 0 | 0 | 0 | 0 | 빈 스캐폴드 + 셸 6개 + 테스트 `4,483`줄(7/8 미추적) |
| **`software-architecture`** | PDF 10 | 0 | 0 | 0 | 0 | 빈 스캐폴드 + 셸 6개 + 테스트 `4,225`줄(8/9 미추적) |
| **`freeride` 내장 9개 트랙** | 729개 최상위 항목(`law` 567, `architecture` 48, `business` 34, `research` 27 등) | 0 | 0 | 0 | 0 | 순수 빈 스캐폴드 + 셸 54개 + 루트 테스트 `6,610`줄 |

- 실제 동작하는 소프트웨어는 `doctree`(`20,696`줄 소스 + `21,660`줄 테스트)와 `handcrafted-python/scripts`(`27,889`줄 소스 + `12,964`줄 테스트) 2곳뿐입니다.
- **17개 트랙 중 16개는 `content_data/`, `practice/`, `tips/`가 100% 비어 있으며**, 유일한 생성 트랙 `handcrafted-python`도 직접 푼 문제는 **0/151개**, 중간 표현 거부·격리율은 **99.17%(`18,028/18,179`)**입니다.

---

## 3. 대규모 미커밋 작업 트리(`2,185`건) 발생 원인

`git status`, `git diff`, `git log`, 파일 수정 시각 대조 결과 두 단계의 미커밋 작업이 겹쳐 있습니다.

### 3.1 `2026-12-11 22:47` 미커밋 `doctree scaffold handcrafted <track> --reset --apply` (4개 트랙 훼손)
- `coding-style-refactoring-principles`(**`1,625~1,632`건 미커밋**): `HEAD`의 `practice/` `1,558`개 파일(10권 C++·TypeScript·Java·Python 카타 및 `PITFALLS.md`), `scripts/` 25개, `tracks/` 11개, `context/` 7개, `tips/` 6개, `.source-header.json` 등이 작업 트리에서 삭제된 채 미커밋 상태.
- `databases`(**`333~340`건 미커밋**): `practice/` SQL·MongoDB `270`개 파일, `scripts/` 34개, `tips/` 5개, `compose.yaml`, `docker-compose.yml` 등이 삭제된 채 미커밋 상태.
- `handcrafted-java`(**`112~121`건 미커밋**): `src/` Java 파일 `77`개, `practice/01_starter/` 3개, `build.gradle.kts`, `gradlew`, `.tool-versions` 등이 삭제된 채 미커밋 상태.
- `handcrafted-cpp`(**`64~72`건 미커밋**): 커스텀 `scripts/` `40`개, `CMakeLists.txt`, `EXTERNAL_LIBRARIES.md`, `main.cpp` 등이 삭제된 채 미커밋 상태.
- 이후 `2026-12-19` `docs(docsync)` 커밋들이 위 삭제 상태를 방치한 채 일부 파일만 선별 스테이징해 커밋했습니다.
- **`.gitignore` 안전망 후퇴**: 리셋 과정에서 기존 71줄(예: `coding-style-refactoring-principles`의 `__pycache__/`, `*.pyc`, `*.pdf`, `*.epub`, `.opensource/`, 워터마크 광학 문자 인식 캐시 제외 규칙)이 `doctree` 6줄 템플릿으로 덮어쓰여, `__pycache__/*.pyc`가 미추적 파일로 노출되고 저작권·워터마크 유출 차단선이 약화됐습니다.

### 3.2 `2026-12-12~13` 미커밋 셸 스크립트·메타 테스트 7개 저장소 방치 및 README 허위 기재
- 7개 독립 트랙 저장소 모두 수정된 `scripts/{help,locate,reset,run,snippets,test}.sh`와 7~10개의 미추적 고급 테스트 모듈(`test_architectural_fitness.py`, 변이·상태기반·동시성·차분·메타모픽·속성 기반 테스트)이 디스크에만 남아 있고 커밋되지 않았습니다.
- 그러나 `2026-12-19` `docs(docsync)` 커밋이 `README.md`를 갱신하면서 위 미추적 테스트 모듈 6~10개를 모두 기재해, **커밋된 `README.md` 내용과 Git `HEAD`(테스트 파일 `tests/test_scripts_idempotency.py` 1개만 추적)가 불일치**합니다.

---

## 4. `freeride` 군의 6대 문제점

1. **도구·메타 테스트 대 학습 실물의 극단적 역전**: `doctree`(`42,356`줄) + `handcrafted-python/scripts`(`40,853`줄) + `freeride/tests`(`6,610`줄) + 7개 트랙 테스트(`35,466`줄) = **`125,000`줄 이상**이 도구와 6개 보일러플레이트 셸 스크립트 테스트(`42,076`줄)에 투입됐으나 실제 학습 산출물은 빈 트랙 16개·풀이 0개입니다.
2. **비-서브모듈 다중 저장소 동기화 붕괴**: `.gitmodules` 없이 `.gitignore`로 중첩 저장소 9개를 얹어 모든 공통 변경을 10개 저장소에 수동 전파해야 하며, 복제된 테스트 파일명(`script_test_harness.py` 대 `_script_test_harness.py` 대 `script_test_support.py` 대 `quality_support.py`)과 변이 테스트 파일명까지 저장소마다 제각각 분기됐습니다. `doctree`와 `handcrafted-python/scripts/handcrafted/`는 광학 문자 인식·시각 언어 모델·카타·스니펫 파이프라인을 이중 구현하고 있습니다.
3. **지속적 통합 0/10 및 공허한 `docsync` 통과**: 10개 저장소 전부 `.github/workflows/`가 없고, `docs/docsync/VERIFICATION.md`가 존재하는 8곳(나머지 2곳은 파일 부재) 모두 `PASS (0/0 스냅샷 통과)`입니다. `doctree/snapshots/` 최신 Google Drive 스냅샷도 `2026-10-28.json`으로 2개월 가까이 정지해 있습니다.
4. **2단 시각 언어 모델 전사 파이프라인의 실증적 패배 및 중단**: `handcrafted-python/sample/FINAL_EXPERIMENT_REPORT.md`(`2026-12-19` 감사 수정본)에 따르면 100쪽 대응표본 실험에서 2단 파이프라인(`ocr.txt -> vlm.txt -> .md`)이 단일 패스 기준선보다 열세였습니다.
   - Gate 2 통과율 하락: `89.0%` 대 `90.0%` (McNemar 양측 정확검정 `p = 1.0000`, 통계적 우위 없음)
   - 실제 복사 위험률 악화: `7.11%` 대 `5.98%`
   - 비용 약 2배 증가: API 호출 `2.13배`, 토큰 `1.96배`(`6,095` 대 `3,102`), 지연 `2.28배`(`18.5초` 대 `8.1초`)
   - 인간 정답지 `0쪽`으로 실제 전사 정확도 개선 미입증, 합성 오류 주입 `17.7%`(`164/927`) 생존자 편향 확인
   - 과거 보고서에서 환각 인용·비공개 대화 링크 제거 커밋(`b661161`) 필요
   - macOS 전용 Apple Vision(`ocr_pdf.swift`) 및 7일 만료 Google OAuth 테스트 토큰 의존
5. **저작권·워터마크 유출 위험과 공개 저장소 공동화**: 상용 원서와 구매자 워터마크가 포함된 전자책 파일이 로컬 `contents/`에 다수 존재하며, 리셋으로 약화된 6줄 `.gitignore`가 보안 경계를 취약하게 만듭니다. 동시에 저작권 격리 때문에 상용 서적 기반 카타는 공개 저장소에 올릴 수 없어 외부에서는 빈 껍데기만 노출됩니다.
6. **실현 불가능한 범위 확장**: `layout.yaml`이 프로그래밍을 넘어 법률(`law` 567항목), 건축·건설 기준(`architecture`), 부동산 감정(`real-estate`), 재무·계리(`business`), 수학(`math`), 자격증(`it-certifications`), 일반 학습법(`learning`)까지 17개 트랙으로 확장했으나 핵심 추출 파이프라인 자체가 중단된 상태입니다.
