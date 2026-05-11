# 관리자 가이드 (Administrative Guide)

이 가이드는 `awslabs/aidlc-workflows` 저장소의 CI/CD 인프라, GitHub 워크플로우(Workflows), 보호된 환경, 비밀 정보(Secrets), 변수, 권한 및 릴리스 프로세스를 설명합니다.

**대상 독자:** 저장소 관리자, 유지 관리자 및 이 저장소에서 작업하는 AI 코딩 에이전트.

**관련 문서:**

- [개발자 가이드](DEVELOPERS_GUIDE.md) — 로컬에서 빌드 실행하기 (CodeBuild + `act`)
- [기여 가이드라인](../CONTRIBUTING.md) — 기여 프로세스 및 컨벤션
- [README](../README.md) — 사용자 대상 설정 및 사용법

---

## 목차

- [저장소 개요](#저장소-개요)
- [CI/CD 아키텍처](#cicd-아키텍처)
- [워크플로우 참조](#워크플로우-참조)
  - [릴리스 PR 워크플로우](#릴리스-pr-워크플로우-release-pryml)
  - [태그 릴리스 워크플로우](#태그-릴리스-워크플로우-tag-on-mergeyml)
  - [CodeBuild 워크플로우](#codebuild-워크플로우-codebuildyml)
  - [릴리스 워크플로우](#릴리스-워크플로우-releaseyml)
  - [풀 리퀘스트 검증 워크플로우](#풀-리퀘스트-검증-워크플로우-pull-request-lintyml)
  - [보안 스캐너 워크플로우](#보안-스캐너-워크플로우-security-scannersyml)
- [보호된 환경](#보호된-환경)
- [비밀 정보 및 변수](#비밀-정보-및-변수)
- [권한 모델](#권한-모델)
- [보안 태세](#보안-태세)
  - [보안 발견 사항 요구사항](#보안-발견-사항-요구사항)
- [코드 소유권](#코드-소유권)
- [릴리스 프로세스](#릴리스-프로세스)
- [변경 이력(Changelog) 구성](#변경-이력changelog-구성)
- [고정 버전 업데이트](#고정-버전-업데이트)

---

## 저장소 개요

이 저장소는 **AI-DLC (AI-Driven Development Life Cycle)** 방법론을 `aidlc-rules/` 아래의 마크다운 규칙 파일 세트로 게시합니다. CI/CD 인프라는 다음을 처리합니다:

- **지속적 통합(CI)**: AWS CodeBuild를 통한 평가 및 보고
- **릴리스 배포**: GitHub Releases를 통한 압축된 규칙 파일 배포
- **변경 이력 생성**: git-cliff를 통한 변경 이력 우선(Changelog-first) 방식 (릴리스 전 업데이트되어 태그된 커밋에 포함됨)

```text
awslabs/aidlc-workflows/
├── .github/
│   ├── CODEOWNERS
│   ├── ISSUE_TEMPLATE/           # 버그, 기능, RFC, 문서 템플릿
│   ├── labeler.yml               # 자동 레이블 지정 규칙 (경로 → 레이블 매핑)
│   ├── pull_request_template.md  # 기여자 선언문이 포함된 PR 템플릿
│   └── workflows/
│       ├── codebuild.yml         # AWS CodeBuild를 통한 CI
│       ├── pull-request-lint.yml # PR 검증 (제목, 레이블, 머지 게이트)
│       ├── release.yml           # 태그 푸시 시 GitHub Release 생성
│       ├── release-pr.yml        # 릴리스 전 변경 이력 PR 생성
│       ├── security-scanners.yml # 보안 스캔 스위트 (6개 스캐너)
│       └── tag-on-merge.yml      # 릴리스 PR 머지 시 자동 태그 생성
├── .claude/
│   └── settings.json             # 공유 Claude Code 프로젝트 설정
├── aidlc-rules/                  # 배포 가능한 제품
│   ├── aws-aidlc-rules/          # 핵심 워크플로우 규칙
│   └── aws-aidlc-rule-details/   # 단계별 세부 규칙
├── cliff.toml                    # git-cliff 변경 이력 구성
├── docs/
│   ├── ADMINISTRATIVE_GUIDE.md   # 본 파일
│   └── DEVELOPERS_GUIDE.md       # 로컬 빌드 지침
└── scripts/
    └── aidlc-evaluator/          # 평가 프레임워크 (개발 중)
```

---

## CI/CD 아키텍처

6개의 워크플로우가 2개의 고유 파이프라인, 보안 스캔 스위트 및 풀 리퀘스트 검증 게이트를 형성합니다:

### 파이프라인 1: 릴리스 (Changelog-first)

```mermaid
flowchart TD
    A["workflow_dispatch\n(선택적 버전 입력)"] --> B["release-pr.yml"]
    B --> C["버전 결정\n(입력 또는 git-cliff)"]
    C --> D["git-cliff를 사용하여\nCHANGELOG.md 생성"]
    D --> E["PR 생성: release/vX.Y.Z\n업데이트된 CHANGELOG 포함"]

    E --> F["담당자 리뷰\n및 PR 머지"]

    F --> G["tag-on-merge.yml"]
    G --> H["브랜치 이름에서\n버전 추출"]
    H --> I["머지 커밋 SHA에\nvX.Y.Z 태그 생성"]

    I --> J["release.yml 호출"]
    J --> K["release.yml이\n규칙 압축 파일을 포함한\n드래프트 릴리스 생성"]
    K --> L["드래프트 생성 후\ncodebuild.yml 호출"]
    L --> M{{"수동 승인\n(codebuild 환경)"}}
    M --> N["AWS CodeBuild 실행 및\n드래프트에 산출물 업로드"]

    K --> O["담당자 리뷰 및\n드래프트 게시"]
    N --> O

    P["workflow_dispatch\n(UI에서 태그 선택)"] -.->|"수동 백업\n트리거"| M
```

릴리스 흐름은 **변경 이력 우선(Changelog-first)** 방식입니다. 태그가 생성되기 *전에* CHANGELOG가 업데이트되므로, 태그된 커밋은 항상 자체 변경 이력 항목을 포함합니다. 이 흐름에는 세 가지 수동 작업 포인트가 있습니다:

1. **릴리스 PR 머지** — 변경 이력을 검토하고 자동 태그 지정을 트리거합니다.
2. **CodeBuild 환경 승인** — 빌드를 위한 AWS 자격 증명 액세스를 제어합니다.
3. **드래프트 릴리스 게시** — 산출물을 검토하고 릴리스를 공개합니다.

`tag-on-merge.yml`은 태그 생성 후 `gh workflow run --ref vX.Y.Z`를 통해 `release.yml`과 `codebuild.yml`을 명시적으로 호출합니다. 이 호출은 **순차적**입니다. `release.yml`이 먼저 실행되고 완료될 때까지 대기하여 `codebuild.yml`이 산출물을 업로드하기 전에 드래프트 릴리스가 생성되도록 합니다. 이는 `GITHUB_TOKEN`으로 생성된 태그가 `on: push: tags` 이벤트를 트리거하지 않기 때문에 필요하지만, `workflow_dispatch`는 이 제한에서 제외됩니다. 두 워크플로우 모두 수동 태그 푸시를 위한 폴백(Fallback)으로 `push: tags: v*` 구성을 유지합니다. `codebuild.yml` 워크플로우는 빌드가 진행되기 전에 `codebuild` 보호 환경을 통한 **수동 승인**이 필요합니다. 업로드 단계는 모든 릴리스 상태를 탄력적으로 처리합니다:

- **드래프트 존재** (일반적인 경우) — `release.yml`이 약 30초 내에 완료되어 드래프트를 생성합니다. CodeBuild는 수분이 걸리므로 산출물이 업로드될 때 드래프트가 준비되어 있습니다.
- **릴리스가 아직 없음** (CodeBuild가 먼저 끝난 경우) — 빌드 산출물을 포함한 드래프트를 생성합니다. `release.yml`이 나중에 업데이트합니다.
- **이미 게시됨** (재실행) — 산출물 교체를 시도하며, 변경 불가능한 경우 정상적으로 경고를 표시합니다.

**백업 전략:** 태그 트리거 CodeBuild 실행이 실패하거나 차단된 경우, 관리자는 GitHub UI의 브랜치/태그 선택기에서 `v*` 태그를 선택하고 `workflow_dispatch`를 통해 워크플로우를 수동으로 실행할 수 있습니다. `github.ref`가 선택된 태그로 해석되므로 업로드 단계가 자동으로 활성화됩니다.

### 파이프라인 2: 지속적 통합 (CI)

```mermaid
flowchart LR
    A["git push main"] --> B{{"수동 승인\n(codebuild 환경)"}}
    C["workflow_dispatch\n(태그 입력 없음)"] --> B
    D["pull_request\n(aidlc-rules/** 수정됨)"] --> E{"rules\n레이블?"}
    E -->|예| F["레이블 정리\n(알림 댓글 제거)"]
    F --> B
    E -->|아니오| I["레이블 알림\n(경고 + PR 댓글)"]
    B --> G["AWS CodeBuild 실행"]
    G --> H["워크플로우 산출물 업로드"]
```

### 파이프라인 3: 보안 스캐닝

```mermaid
flowchart TD
    A["push main"] --> G["security-scanners.yml"]
    B["pull_request to main"] --> G
    C["스케줄 (매일 03:47 UTC)"] --> G
    D["workflow_dispatch"] --> G

    G --> H["gitleaks\n(비밀 정보 감지)"]
    G --> I["semgrep\n(다중 언어 SAST)"]
    G --> J["grype\n(의존성 SCA)"]
    G --> K["bandit\n(Python SAST)"]
    G --> L["checkov\n(IaC 스캔)"]
    G --> M["clamav\n(멀웨어 스캔)"]

    H --> N["SARIF 업로드\nto Code Scanning"]
    I --> N
    J --> N
    K --> N
    L --> N
    M --> O["텍스트 로그 업로드\n(산출물 전용)"]
```

6개의 스캐너 작업이 모두 병렬로 실행됩니다. 각 스캐너(ClamAV 제외)는 GitHub Code Scanning(Security 탭)에 업로드되고 다운로드 가능한 워크플로우 산출물로 제공되는 SARIF 보고서를 생성합니다. 모든 스캐너는 **지연 실패 패턴(Deferred-failure pattern)**을 사용합니다. 스캔은 완료될 때까지 실행되고 결과는 항상 업로드되며, 발견 사항이 구성된 임계값을 초과하는 경우에만 작업이 실패합니다. 자세한 내용은 [보안 스캐너 워크플로우](#보안-스캐너-워크플로우-security-scannersyml) 참조를 확인하십시오.

### 파이프라인 4: 풀 리퀘스트 검증

```mermaid
flowchart TD
    A["pull_request_target\n(to main)"] --> B["get-pr-info"]
    C["merge_group\n(checks_requested)"] --> B

    B --> D["머지 상태 확인\n(HALT_MERGES + 열린 릴리스 PR)"]
    B --> E["레이블에 따른 실패 처리\n(do-not-merge 레이블)"]
    A --> F["검증\n(Conventional Commit 제목)"]
    A --> G["기여자 선언문\n(PR 본문의 승인 문구)"]
    A --> H["자동 레이블 지정\n(actions/labeler)"]
```

`pull-request-lint.yml`은 `main`을 대상으로 하는 모든 PR과 머지 큐 체크에서 실행됩니다. 4개의 게이트(Conventional Commit PR 제목, PR 템플릿의 기여자 선언문, 구성 가능한 머지 중단 메커니즘, do-not-merge 레이블 체크)를 강제하고 변경된 파일 경로에 따라 레이블을 자동으로 적용합니다. 이 워크플로우는 `pull_request`가 아닌 `pull_request_target`을 사용하므로 베이스 브랜치의 컨텍스트에서 실행됩니다. 이는 PR 코드를 체크아웃하지 않고 `auto-label` 작업이 API에서 파일 경로만 읽는 `actions/labeler`를 사용하기 때문에 안전합니다.

---

## 워크플로우 참조

### 릴리스 PR 워크플로우 (`release-pr.yml`)

| 속성 | 값 |
| :--- | :--- |
| **파일** | `.github/workflows/release-pr.yml` |
| **트리거** | 선택적 `version` 입력을 포함한 `workflow_dispatch` |
| **환경** | *(없음)* |
| **러너** | `ubuntu-latest` |

**목적:** git-cliff를 사용하여 Conventional Commit으로부터 업데이트된 `CHANGELOG.md`를 생성하고, 릴리스 버전을 `aidlc-rules/VERSION`에 기록하며, `release/vX.Y.Z` 브랜치에서 PR을 생성합니다. 이는 변경 이력 우선 릴리스 흐름의 첫 번째 단계입니다. `aidlc-rules/VERSION` 업데이트는 PR이 `aidlc-rules/`를 수정하도록 보장하여 `codebuild.yml` 경로 필터와 `rules` 자동 레이블을 트리거합니다.

**작업: `release-pr` ("릴리스 PR 생성")**

| 단계 | 이름 | 액션 |
| :--- | :--- | :--- |
| 1 | 코드 체크아웃 | `actions/checkout` (git-cliff를 위한 전체 히스토리 포함) |
| 2 | git-cliff 설치 | CLI를 사용하기 위한 `orhun/git-cliff-action` |
| 3 | 버전 결정 | `inputs.version` (semver 검증 포함) 또는 `git-cliff --bumped-version` 사용. 실패 시 최신 태그에서 패치 버전 업그레이드 |
| 4 | 태그 존재 여부 확인 | 대상 태그가 이미 존재하는 경우 조기 종료 |
| 5 | 변경 이력 생성 | `CHANGELOG.md` 생성을 위한 `orhun/git-cliff-action` (`--tag vX.Y.Z` 포함) |
| 6 | 릴리스 PR 생성 | `aidlc-rules/VERSION`에 버전 기록, 브랜치 중복 확인, 커밋, 브랜치 푸시 및 PR 생성 |

**버전 감지:** 버전이 지정된 경우 유효한 semver(`MAJOR.MINOR.PATCH`)여야 하며, `v0.2.0`과 `0.2.0` 모두 허용됩니다. 버전이 지정되지 않은 경우 `git-cliff --bumped-version`이 Conventional Commit 접두사로부터 다음 버전을 결정합니다. `cliff.toml`의 `[bump]` 구성이 규칙을 제어합니다 (예: `feat` → 마이너 버전 업그레이드, breaking change → 메이저 버전 업그레이드). Conventional Commit이 발견되지 않으면 최신 태그에서 패치 버전 업그레이드를 수행합니다. 태그가 전혀 존재하지 않으면 경고와 함께 정상 종료됩니다 (PR은 생성되지 않음).

**외부 액션 (SHA 고정):**

| 액션 | 버전 | SHA |
| :--- | :--- | :--- |
| `actions/checkout` | v6.0.1 | `8e8c483db84b4bee98b60c0593521ed34d9990e8` |
| `orhun/git-cliff-action` | v4.7.0 | `e16f179f0be49ecdfe63753837f20b9531642772` |

---

### 태그 릴리스 워크플로우 (`tag-on-merge.yml`)

| 속성 | 값 |
| :--- | :--- |
| **파일** | `.github/workflows/tag-on-merge.yml` |
| **트리거** | `pull_request: types: [closed]` |
| **조건** | PR이 머지됨 AND 브랜치 이름이 `release/v`로 시작함 |
| **환경** | *(없음)* |
| **러너** | `ubuntu-latest` |

**목적:** 릴리스 PR이 머지될 때 머지 커밋에 버전 태그를 자동으로 생성한 다음, `release.yml`을 호출(완료 대기)하고 이어서 `codebuild.yml`을 호출합니다.

**작업: `tag` ("릴리스 태그 생성")**

| 단계 | 이름 | 액션 |
| :--- | :--- | :--- |
| 1 | 태그 생성 | 브랜치 이름에서 버전 추출, 태그 존재 확인 후 GitHub API를 통해 생성 |
| 2 | 릴리스 워크플로우 호출 및 대기 | `gh workflow run release.yml --ref $TAG --repo $REPO` 실행 후 완료될 때까지 `gh run watch` |
| 3 | CodeBuild 워크플로우 호출 | `gh workflow run codebuild.yml --ref $TAG --repo $REPO` (드래프트 릴리스 생성 후 실행) |

**태그 생성:** 경량 태그를 생성하기 위해 `gh api repos/.../git/refs`를 사용합니다.

**워크플로우 호출:** `GITHUB_TOKEN`으로 생성된 태그는 다른 워크플로우에서 `on: push: tags` 이벤트를 트리거하지 않습니다. 이를 해결하기 위해 `tag-on-merge.yml`은 `gh workflow run --ref $TAG`를 통해 `release.yml`과 `codebuild.yml`을 명시적으로 호출합니다. `workflow_dispatch` 이벤트는 이 `GITHUB_TOKEN` 제한에서 제외됩니다. `--ref`가 태그로 설정되므로 호출된 두 워크플로우 모두 `github.ref = refs/tags/vX.Y.Z`로 인식하며, 이는 실제 태그 푸시와 동일합니다. 호출은 **순차적**입니다. `release.yml`이 먼저 실행되어 `codebuild.yml`이 산출물을 업로드하기 전에 드래프트 릴리스가 존재하도록 보장합니다. 릴리스 실행을 찾을 수 없거나 실패하더라도 `codebuild.yml`은 폴백으로 호출됩니다.

**보안:** 브랜치 이름 `release/vX.Y.Z`는 커맨드 인젝션을 방지하기 위해 직접 보간되지 않고 환경 변수를 통해 전달됩니다. 작업 수준의 `if` 조건은 `github.event.pull_request.merged == true`를 사용하여 머지된 PR만 태그 지정을 트리거하도록 보장합니다.

---

### CodeBuild 워크플로우 (`codebuild.yml`)

| 속성 | 값 |
| :--- | :--- |
| **파일** | `.github/workflows/codebuild.yml` |
| **트리거** | `main` 푸시, `v*` 태그 푸시, `main` 대상 PR (레이블 제한, 경로 필터링), `workflow_dispatch` (`tag-on-merge.yml`에 의해 호출되거나 수동 실행 — UI에서 태그를 선택하여 릴리스 빌드 트리거 가능) |
| **환경** | `codebuild` (보호됨, 수동 승인 필요) |
| **러너** | `ubuntu-latest` |
| **동시성** | `{workflow}-{event_name}-{ref}`로 그룹화, 진행 중인 작업 취소 |

**목적:** AWS CodeBuild 프로젝트를 실행하고, S3에서 기본 및 보조 산출물을 다운로드하며, GitHub Actions 캐시에 캐싱하고, 워크플로우 산출물로 업로드합니다. `v*` 태그에서 트리거된 경우 GitHub Release에 산출물을 첨부합니다.

**PR 레이블 게이트:** `pull_request` 이벤트의 경우, `aidlc-rules/**` 아래의 파일이 수정되었을 때만(경로 필터) 워크플로우가 시작되며, `build` 작업은 PR에 `rules` 레이블이 있을 때만(레이블 체크) 실행됩니다. `rules` 레이블은 `pull-request-lint.yml`의 `auto-label` 작업에 의해 자동으로 적용됩니다. 트리거에는 `types: [opened, synchronize, reopened, labeled]`가 포함되어 레이블이 지정된 PR에 대한 후속 푸시가 빌드를 자동으로 재트리거하도록 합니다. `push`, `workflow_dispatch` 및 태그 이벤트는 레이블 체크를 완전히 건너뜁니다.

**작업: `label-reminder`** (PR 전용, `rules` 레이블 없음)

| 단계 | 이름 | 액션 |
| :--- | :--- | :--- |
| 1 | 규칙 레이블 누락 경고 | Actions 요약에 `::warning::` 어노테이션 생성 |
| 2 | PR에 댓글 작성 | 일회성 PR 댓글 게시 (중복 댓글 방지 처리) |

이 작업은 `aidlc-rules/**`가 수정되었지만 `rules` 레이블이 없는 `pull_request` 이벤트에서만 실행됩니다. 평가 파이프라인이 트리거되지 않았음을 유지 관리자와 리뷰어에게 알립니다. HTML 댓글 마커(`<!-- rules-label-reminder -->`)를 사용하여 중복을 방지합니다. 일반적인 상황에서는 `auto-label` 작업이 레이블을 자동으로 적용하므로, 이 작업은 안전장치 역할을 합니다.

**작업: `label-cleanup`** (PR 전용, `rules` 레이블 있음)

| 단계 | 이름 | 액션 |
| :--- | :--- | :--- |
| 1 | 레이블 알림 댓글 제거 | `label-reminder` PR 댓글을 찾아 삭제 |

이 작업은 `rules` 레이블이 적용될 때 실행되며, `codebuild` 환경 승인 게이트를 기다리지 않고 즉시 알림 댓글을 제거합니다.

**작업: `build`**

| 단계 | 이름 | 조건 | 액션 |
| :--- | :--- | :--- | :--- |
| 1 | 캐시 목록 확인 | *(항상)* | 기존 프로젝트 캐시 확인을 위한 `gh cache list` |
| 2 | 캐시 확인 | *(항상)* | `actions/cache/restore` (`lookup-only: true`) |
| 3 | AWS 자격 증명 구성 | 캐시 미스 | `aws-actions/configure-aws-credentials` (OIDC) |
| 4 | CodeBuild 실행 | 캐시 미스 | 인라인 buildspec을 사용한 `aws-actions/aws-codebuild-run-build` |
| 5 | 빌드 ID 출력 | 캐시 미스 | CodeBuild 빌드 ID 표시 |
| 6 | 산출물 다운로드 | 캐시 미스 | S3에서 기본 및 보조 산출물 다운로드 |
| 7 | 산출물 목록 확인 | 캐시 미스 | 다운로드된 zip 파일 확인 |
| 8 | 오래된 보고서 캐시 삭제 | 캐시 미스 | 브랜치에 대한 가장 오래된 캐시 3개 삭제 |
| 9 | 보고서를 캐시에 저장 | 캐시 미스 | `{project}-{branch}-{sha}` 키로 `actions/cache/save` |
| 10 | 기본 산출물 업로드 | `!env.ACT` | `{project}.zip` 업로드 |
| 11 | 평가 산출물 업로드 | `!env.ACT` | `evaluation.zip` 업로드 |
| 12 | 트렌드 산출물 업로드 | `!env.ACT` | `trend.zip` 업로드 |
| 13 | 릴리스에 산출물 업로드 | `v*` 태그 트리거 | GitHub Release에 빌드 산출물 첨부 |

**캐싱 전략:** `{project}-{branch}-{sha}` 캐시 키를 사용하여 동일한 브랜치의 동일한 커밋이 두 번 빌드되지 않도록 합니다. 캐시 히트 시 단계 3~9는 건너뜁니다.

**인라인 Buildspec:** 워크플로우는 외부 파일을 참조하는 대신 전체 `buildspec-override`를 포함합니다. Buildspec은 다음을 수행합니다:

- `gh` CLI 및 `uv` (Python 패키지 매니저) 설치
- 빌드 컨텍스트 결정: 릴리스 (태그됨), 프리릴리스 (기본 브랜치), 프리머지 (피처 브랜치)
- `.codebuild/` 아래에 평가 및 트렌드 보고서 플레이스홀더 파일 생성
- 기본 산출물(`.codebuild/` 아래의 모든 파일) 및 두 개의 보조 산출물(`evaluation`, `trend`) 생성

**산출물 업로드 호환성:** `actions/upload-artifact` v6가 [`act`](https://github.com/nektos/act) 로컬 러너와 호환되지 않으므로 업로드 단계는 `!env.ACT`로 제한됩니다.

**외부 액션 (SHA 고정):**

| 액션 | 버전 | SHA |
| :--- | :--- | :--- |
| `actions/cache/restore` | v5.0.3 | `cdf6c1fa76f9f475f3d7449005a359c84ca0f306` |
| `aws-actions/configure-aws-credentials` | v6.0.0 | `8df5847569e6427dd6c4fb1cf565c83acfa8afa7` |
| `aws-actions/aws-codebuild-run-build` | v1.0.18 | `d8279f349f3b1b84e834c30e47c20dcb8888b7e5` |
| `actions/cache/save` | v5.0.3 | `cdf6c1fa76f9f475f3d7449005a359c84ca0f306` |
| `actions/upload-artifact` | v6.0.0 | `b7c566a772e6b6bfb58ed0dc250532a479d7789f` |

---

### 릴리스 워크플로우 (`release.yml`)

| 속성 | 값 |
| :--- | :--- |
| **파일** | `.github/workflows/release.yml` |
| **트리거** | `workflow_dispatch` (`tag-on-merge.yml`에 의해 호출), `v*` 태그 푸시 (수동 태그 푸시용 폴백) |
| **환경** | *(없음)* |
| **러너** | `ubuntu-latest` |

**목적:** 버전 태그가 생성되거나 푸시될 때 `aidlc-rules/`의 압축 파일을 포함한 **드래프트** GitHub Release를 생성합니다. CodeBuild 산출물이 첨부되고 게시 전에 검토될 수 있도록 드래프트 상태로 유지됩니다.

**작업: `release` ("릴리스 생성")**

| 단계 | 이름 | 조건 | 액션 |
| :--- | :--- | :--- | :--- |
| 1 | 코드 체크아웃 | *(항상)* | `actions/checkout` |
| 2 | 버전 추출 | *(항상)* | `v*` 태그가 아닌 경우 경고 후 중단. 태그인 경우 `version` 및 `tag` 파싱 |
| 3 | 릴리스 산출물 생성 | `v*` 태그인 경우 | `ai-dlc-rules-v{VERSION}.zip` 생성 |
| 4 | GitHub Release 생성 | `v*` 태그인 경우 | `softprops/action-gh-release` (`draft: true`) 및 zip 첨부 |

**정상 종료:** 태그가 아닌 브랜치에서 수동으로 실행된 경우, 작업은 실패하는 대신 경고 어노테이션과 함께 성공으로 표시됩니다.

**릴리스 명명:** `AI-DLC Workflow v{VERSION}` (예: `AI-DLC Workflow v0.1.6`)

**외부 액션 (SHA 고정):**

| 액션 | 버전 | SHA |
| :--- | :--- | :--- |
| `actions/checkout` | v6.0.1 | `8e8c483db84b4bee98b60c0593521ed34d9990e8` |
| `softprops/action-gh-release` | v2.5.0 | `a06a81a03ee405af7f2048a818ed3f03bbf83c7b` |

---

### 풀 리퀘스트 검증 워크플로우 (`pull-request-lint.yml`)

| 속성 | 값 |
| :--- | :--- |
| **파일** | `.github/workflows/pull-request-lint.yml` |
| **트리거** | `main` 대상 `pull_request_target`, `merge_group` (checks_requested) |
| **환경** | *(없음)* |
| **러너** | `ubuntu-latest` |
| **동시성** | `{workflow}-{event_name}-{ref}`로 그룹화, 진행 중인 작업 취소 |

**목적:** 머지 전 PR 검증. Conventional Commit 제목, 기여자 선언문, 머지 중단 제어 및 do-not-merge 레이블 체크를 강제합니다. 머지 큐 체크로도 실행됩니다.

**왜 `pull_request_target`인가:** 이 트리거는 PR 헤드가 아닌 베이스 브랜치의 컨텍스트에서 실행됩니다. PR 코드를 체크아웃하거나 실행하지 않고 메타데이터(제목, 레이블, 본문)만 검사하므로 안전합니다. 또한 포크된 PR에 대해서도 비밀 정보 및 레이블에 접근할 수 있습니다.

**작업: `get-pr-info`**

| 단계 | 이름 | 액션 |
| :--- | :--- | :--- |
| 1 | PR 정보 가져오기 | 이벤트 컨텍스트 또는 API 조회를 통해 PR 번호 및 레이블 추출 |

**작업: `check-merge-status` ("머지 상태 확인")**

| 체크 항목 | 동작 |
| :--- | :--- |
| 열린 릴리스 PR | 다른 `release/` PR이 열려 있는 경우 머지 차단 (동시 릴리스 방지) |
| `HALT_MERGES = 0` | 모든 머지 허용 (기본값) |
| `HALT_MERGES = -N` | 모든 머지 차단 |
| `HALT_MERGES = N` | PR #N만 머지 허용 |

**작업: `fail-by-label` ("레이블에 따른 실패")**

PR에 `do-not-merge` 레이블(구성 가능)이 있는 경우 체크 실패 처리.

**작업: `validate` ("PR 제목 검증")**

`amannn/action-semantic-pull-request`를 사용하여 PR 제목의 Conventional Commit 형식을 강제합니다. 허용되는 유형: `fix`, `feat`, `build`, `chore`, `ci`, `docs`, `style`, `refactor`, `perf`, `test`.

**작업: `auto-label` ("자동 레이블 지정")**

`actions/labeler`를 사용하여 파일 경로에 따라 레이블을 자동 지정합니다. 규칙은 `.github/labeler.yml`에 정의됩니다:

| 레이블 | 경로 패턴 | 설명 |
| :--- | :--- | :--- |
| `rules` | `aidlc-rules/**` | CodeBuild 평가 파이프라인 트리거 |
| `documentation` | `**/*.md` (`aidlc-rules/**` 제외) | 일반 마크다운 파일 수정 |
| `github` | `.github/**` | 워크플로우 또는 설정 수정 |

**작업: `contributorStatement` ("기여자 선언문 필수")**

봇 계정을 제외한 모든 사용자에 대해 PR 본문에 특정 기여자 선언문이 포함되어 있는지 확인합니다.

---

### 보안 스캐너 워크플로우 (`security-scanners.yml`)

| 속성 | 값 |
| :--- | :--- |
| **파일** | `.github/workflows/security-scanners.yml` |
| **트리거** | `main` 푸시, `main` 대상 PR, 스케줄 (매일 03:47 UTC), `workflow_dispatch` |
| **환경** | *(없음)* |
| **러너** | `ubuntu-latest` |

**목적:** 6개의 독립적인 보안 스캐너를 병렬로 실행하여 비밀 정보, 취약점, 오설정 및 멀웨어를 감지합니다. 모든 HIGH 및 CRITICAL 발견 사항은 머지 전 조치되어야 합니다.

**작업:**

| 작업 | 스캐너 | 감지 대상 | 실패 기준 |
| :--- | :--- | :--- | :--- |
| `gitleaks` | Gitleaks | git 이력 내 비밀 정보 | 베이스라인에 없는 비밀 정보 |
| `semgrep` | Semgrep | 보안 안티 패턴 (모든 언어) | 모든 발견 사항 (PR: 새로운 것만) |
| `grype` | Grype | 의존성 CVE | High/Critical CVE |
| `bandit` | Bandit | Python 보안 문제 | 신뢰도 높은 발견 사항 |
| `checkov` | Checkov | IaC 오설정 (Actions, Dockerfiles) | 모든 실패 (건너뛴 것 제외) |
| `clamav` | ClamAV | 멀웨어 및 바이러스 | 모든 감지 |

**지연 실패 패턴:** 모든 스캐너는 단계 실패 없이 실행을 완료하고, 보고서를 업로드한 다음 발견 사항이 있는 경우에만 작업을 실패 처리합니다.

---

## 보호된 환경

| 환경 | 사용처 | 목적 |
| :--- | :--- | :--- |
| `codebuild` | `codebuild.yml` build 작업 | CodeBuild를 위한 AWS 자격 증명 액세스 제어 |

`codebuild` 환경에는 `AWS_CODEBUILD_ROLE_ARN` 비밀 정보가 포함되어 있습니다.

---

## 비밀 정보 및 변수

### 비밀 정보 (Secrets)

- `AWS_CODEBUILD_ROLE_ARN`: AWS OIDC 역할을 위한 IAM 역할 ARN.
- `GITHUB_TOKEN`: GitHub API 호출 인증을 위해 자동으로 제공되는 토큰.

### 저장소 변수 (Variables)

- `CODEBUILD_PROJECT_NAME`: AWS CodeBuild 프로젝트 이름 (기본값: `codebuild-project`).
- `AWS_REGION`: AWS 리전 (기본값: `us-east-1`).
- `DO_NOT_MERGE_LABEL`: 머지를 차단하는 레이블 이름 (기본값: `do-not-merge`).
- `HALT_MERGES`: 머지 게이트 설정 (기본값: `0`).

---

## 권한 모델

모든 워크플로우는 **전체 거부 후 개별 허용(deny-all-then-grant)** 패턴을 따릅니다. 워크플로우 수준에서 모든 권한을 `none`으로 설정하고, 작업 수준에서 필요한 최소한의 권한만 부여합니다.

---

## 보안 태세

- **공급망 보호**: 외부 액션을 변경 불가능한 커밋 SHA로 고정.
- **AWS 인증**: OIDC 기반 역할 위임 사용 (정적 자격 증명 없음).
- **최소 권한 토큰**: 작업별 최소 권한 부여.
- **보안 스캔**: 6개의 자동 스캐너 실행 및 결과 게시.

---

## 코드 소유권 (Code Ownership)

`.github/CODEOWNERS`에 정의되어 있으며, `.github/` 아래의 모든 파일(워크플로우 포함)은 `@awslabs/aidlc-admins`만 수정 승인을 할 수 있습니다.

---

## 릴리스 프로세스

1. **릴리스 PR 워크플로우 실행**: UI에서 실행하여 변경 이력과 버전을 포함한 PR 생성.
2. **PR 검토 및 머지**: 변경 이력을 검토하고 `@awslabs/aidlc-admins` 승인을 얻어 머지.
3. **자동 태그 및 빌드**: 머지 시 태그가 자동 생성되고, `release.yml`과 `codebuild.yml`이 실행되어 산출물이 포함된 드래프트 릴리스를 생성.
4. **릴리스 게시**: UI에서 산출물을 확인하고 "Publish release"를 클릭하여 공개.

---

## 변경 이력(Changelog) 구성

`cliff.toml`에서 Conventional Commit 형식을 사용하도록 구성되어 있으며, `feat`, `fix`, `docs` 등의 접두사에 따라 그룹화됩니다.

---

## 고정 버전 업데이트

워크플로우의 스캐너 도구, GitHub Actions 및 컨테이너 이미지는 특정 버전이나 커밋 SHA로 고정되어 있습니다. 이는 최소 분기별로 검토하고 업데이트해야 합니다.
