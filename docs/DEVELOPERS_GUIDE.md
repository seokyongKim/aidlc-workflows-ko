# 개발자 가이드 (Developer's Guide)

## 로컬에서 CodeBuild 실행하기

[CodeBuild 로컬 에이전트](https://docs.aws.amazon.com/codebuild/latest/userguide/use-codebuild-agent.html)를 사용하여 로컬에서 AWS CodeBuild 빌드를 실행할 수 있습니다. 이는 원격 저장소에 푸시하지 않고도 buildspec 변경 사항을 테스트하는 데 유용합니다.

### 전제 조건

- Docker가 설치되어 실행 중이어야 함
- `codebuild_build.sh` 스크립트 필요

### 기본 사용법

1. 설정

- 로컬 CodeBuild 스크립트를 다운로드하고 실행 권한을 부여합니다.
- `GH_TOKEN` 환경 변수에 GitHub 개인 액세스 토큰(PAT)을 설정하여 `./.env` 파일에 저장합니다.

```bash
if [ ! -f codebuild_build.sh ]; then
  curl -O https://raw.githubusercontent.com/aws/aws-codebuild-docker-images/master/local_builds/codebuild_build.sh && chmod +x codebuild_build.sh;
fi;
echo "GH_TOKEN=${GH_TOKEN:-ghp_notset}" > "./.env";
```

2. 실행 과정

- *(선택 사항) `.github/workflows/codebuild.yml` GitHub 워크플로우에서 `buildspec-override` 값을 편집합니다.*
- 워크플로우 내용을 기반으로 로컬 파일에 `./buildspec.yml`을 업데이트합니다.
- 머신 아키텍처에 맞는 이미지를 사용하여 로컬에서 AWS CodeBuild 빌드를 실행합니다.

```bash
cat .github/workflows/codebuild.yml \
    | uvx yq -r '.jobs.build.steps[] | select(.id == "codebuild") | .with["buildspec-override"]' \
    > buildspec.yml
./codebuild_build.sh \
  -i "public.ecr.aws/codebuild/amazonlinux-$([ "$(arch)" = "arm64" -o "$(arch)" = "aarch64" ] && echo "aarch64" || echo "x86_64")-standard:$([ "$(arch)" = "arm64" -o "$(arch)" = "aarch64" ] && echo "3.0" || echo "5.0")" \
  -a "./.codebuild/artifacts/" \
  -l "public.ecr.aws/codebuild/local-builds:$([ "$(arch)" = "arm64" -o "$(arch)" = "aarch64" ] && echo "aarch64" || echo "latest")" \
  -c \
  -e "./.env"
```

### 스크립트 옵션 상세

| 플래그 | 필수 여부 | 설명 |
| :--- | :--- | :--- |
| `-i IMAGE` | 예 | 커스텀 빌드 컨테이너 이미지 (예: `aws/codebuild/standard:5.0`) |
| `-a DIR` | 예 | 산출물(Artifact) 출력 디렉토리 |
| `-b FILE` | 아니오 | Buildspec 재정의 파일. 기본값은 소스 디렉토리의 `buildspec.yml` |
| `-s DIR` | 아니오 | 소스 디렉토리. 첫 번째 `-s`는 기본 소스이며, 추가 `-s` 플래그는 보조 소스에 대해 `<sourceIdentifier>:<sourceLocation>` 형식을 사용함. 기본값은 현재 작업 디렉토리 |
| `-l IMAGE` | 아니오 | 기본 로컬 에이전트 이미지 재정의 |
| `-r DIR` | 아니오 | 보고서 출력 디렉토리 |
| `-c` | 아니오 | 로컬 호스트의 AWS 구성 및 자격 증명 사용 (`~/.aws` 및 `AWS_*` 환경 변수) |
| `-p PROFILE` | 아니오 | 사용할 AWS CLI 프로필 (`-c` 필요) |
| `-e FILE` | 아니오 | 환경 변수가 포함된 파일 (`VAR=VAL` 형식, 한 줄에 하나씩) |
| `-m` | 아니오 | 소스 디렉토리를 빌드 컨테이너에 직접 마운트 |
| `-d` | 아니오 | Docker privileged 모드에서 빌드 컨테이너 실행 |

---

## 보안 스캐너 (Security Scanners)

[`security-scanners.yml`](../.github/workflows/security-scanners.yml) 워크플로우는 `main` 푸시, `main` 대상 PR 및 매일 정해진 스케줄에 따라 6개의 스캐너를 실행합니다. 각 스캐너는 GitHub Code Scanning(**Security** 탭에서 확인 가능)에 SARIF 보고서를 업로드하고 다운로드 가능한 산출물로 제공합니다.

ClamAV를 제외한 모든 스캐너는 **지연 실패 패턴(Deferred-failure pattern)**을 사용합니다. 즉, 빌드가 중단되더라도 발견 사항이 기록되도록 스캔을 끝까지 실행하고 결과를 업로드한 후 작업을 실패 처리합니다.

### Bandit — Python SAST

**감지 대상:** Python 코드의 일반적인 보안 문제 (예: `subprocess`, `eval` 사용, 하드코딩된 비밀번호, 취약한 암호화).

**실패 트리거:** 모든 심각도 수준에서 **신뢰도가 높은(high confidence)** 발견 사항이 있는 경우. 사용된 정확한 필터는 [`.github/workflows/security-scanners.yml`](../.github/workflows/security-scanners.yml)의 Bandit 구성을 참조하십시오.

**범위:** 저장소 내에서 추적되는 모든 Python 파일. 정확한 포함/제외 패턴은 워크플로우 파일을 참조하십시오.

**발견 사항 검토 방법:**

1. GitHub Security 탭의 **Code Scanning** 경고를 확인하거나 `bandit.sarif` 산출물을 다운로드합니다.
2. 각 발견 사항에는 Bandit 규칙 ID(예: `B603`)와 위험 설명이 포함되어 있습니다.

**조치 방법:**

- **코드 수정** — 권장되는 방식입니다. Bandit 문서는 각 규칙에 대한 안전한 대안을 나열합니다.
- **인라인 억제(Suppression)** — 영향을 받는 줄에 근거와 함께 `# nosec BXXX`를 추가합니다:

  ```python
  subprocess.run(cmd, check=True)  # nosec B603 — cmd는 사용자 입력이 아닌 검증된 구성에서 빌드됨
  ```

- **경로 제외** — `.bandit` 파일의 `exclude` 목록에 추가합니다.

### Semgrep — 다중 언어 SAST

**감지 대상:** 전체 Semgrep Registry(`--config=r/all`)를 사용하여 모든 언어에서 보안 안티 패턴, 위험한 API 사용 및 코드 품질 문제를 감지합니다.

**실패 트리거:** 모든 발견 사항. PR의 경우, PR 베이스 커밋과 비교하여 **새로운** 발견 사항만 실패를 트리거합니다 (기존 발견 사항은 `--baseline-commit`을 통해 무시됨).

**발견 사항 검토 방법:**

1. **Code Scanning** 경고를 확인하거나 `semgrep.sarif` 산출물을 다운로드합니다.
2. 각 발견 사항에는 규칙 ID와 규칙 문서 링크가 포함되어 있습니다.

**조치 방법:**

- **코드 수정** — Semgrep Registry 문서의 권장 수정 사항을 따르십시오.
- **인라인 억제** — 영향을 받는 줄에 `# nosemgrep: <rule-id>`를 추가합니다:

  ```python
  time.sleep(5)  # nosemgrep: arbitrary-sleep — 서버 시작 대기를 위한 폴링
  ```

  YAML 파일의 경우:

  ```yaml
  run: exit ${{ steps.scan.outputs.exit_code }}  # nosemgrep: yaml.github-actions.security.curl-eval.curl-eval
  ```

- **경로 제외** — `.semgrepignore`에 경로를 추가합니다 (참고: `changed-semgrepignore` 감사 규칙은 앱 보안 리뷰를 위해 새로운 항목을 플래그로 표시합니다).

### Grype — 의존성 취약점 스캔 (SCA)

**감지 대상:** 잠금 파일, 매니페스트 및 컨테이너 이미지를 스캔하여 프로젝트 종속성에서 알려진 CVE를 감지합니다.

**실패 트리거:** **High 또는 Critical** 등급의 취약점 (`.grype.yaml`의 `fail-on-severity: high`). Low 및 Medium 취약점은 보고되지만 빌드를 실패시키지는 않습니다.

**발견 사항 검토 방법:**

1. **Code Scanning** 경고를 확인하거나 `grype.sarif` 산출물을 다운로드합니다.
2. 각 발견 사항에는 CVE ID, 영향을 받는 패키지, 설치된 버전 및 수정된 버전(사용 가능한 경우)이 포함됩니다.

**조치 방법:**

- **의존성 업그레이드** — 권장되는 방식입니다. 패치된 버전이 있는지 확인하고 `pyproject.toml` 또는 잠금 파일을 업데이트하십시오.
- **구성 파일에서 억제** — `.grype.yaml`의 `ignore` 목록에 근거와 함께 항목을 추가합니다:

  ```yaml
  ignore:
    - vulnerability: CVE-2024-12345
      reason: "우리가 사용하지 않는 서버 측 XML 파싱에만 영향을 미침"
  ```

  특정 패키지로 범위를 제한할 수 있습니다:

  ```yaml
  ignore:
    - vulnerability: CVE-2024-12345
      package:
        name: "some-package"
        version: "1.2.3"
      reason: "버전 고정됨; 영향을 받는 코드 경로에 도달할 수 없음"
  ```

> **참고:** Grype는 SCA 스캐너로, 소스 코드가 아닌 의존성을 분석합니다. 인라인 코드 주석을 통한 억제는 불가능하며, 모든 수용된 위험은 `.grype.yaml`에 기록되어야 합니다.

### Gitleaks — 비밀 정보 감지

**감지 대상:** git 이력의 모든 곳에 커밋된 비밀 정보 (API 키, 토큰, 비밀번호, 개인 키).

**실패 트리거:** 베이스라인 파일(`.gitleaks-baseline.json`)에 존재하지 않는 모든 비밀 정보.

**발견 사항 검토 방법:**

1. `gitleaks.sarif` 산출물을 다운로드합니다.
2. 각 발견 사항은 비밀 정보 유형(예: `generic-api-key`, `jwt`), 파일 및 커밋을 식별합니다.

**조치 방법:**

- **즉시 비밀 정보 교체(Rotate)** — 감지된 모든 비밀 정보는 유출된 것으로 간주하고 처리하십시오.
- **이력에서 제거** — `git filter-repo` 또는 BFG Repo-Cleaner를 사용하여 모든 커밋에서 비밀 정보를 삭제하십시오.
- **베이스라인에 추가** — 알려진 오탐(False Positive)의 경우에만 해당됩니다 (예: 가짜 자격 증명이 포함된 테스트 픽스처). 베이스라인을 다시 생성하십시오:

  ```bash
  gitleaks git --config=.gitleaks.toml --report-path=.gitleaks-baseline.json --report-format=json .
  ```

  커밋하기 전에 업데이트된 베이스라인을 주의 깊게 검토하십시오.
- **경로 허용 목록 추가** — 비밀 정보와 유사한 패턴을 의도적으로 포함하는 파일(예: 테스트용 자격 증명 제거 도구)에 대해 `.gitleaks.toml`의 `[allowlist] paths` 아래에 정규식을 추가합니다.

### Checkov — IaC(코드형 인프라) 스캔

**감지 대상:** GitHub Actions 워크플로우 및 Dockerfile의 오설정 (예: 고정되지 않은 액션, 보안 설정 누락, 과도하게 넓은 권한).

**범위:** `github_actions` 및 `dockerfile` 프레임워크만 스캔합니다 (`.checkov.yaml`에 구성됨).

**실패 트리거:** `skip-check`에 나열된 체크를 제외한 모든 체크 실패.

**발견 사항 검토 방법:**

1. **Code Scanning** 경고를 확인하거나 `checkov.sarif` 산출물을 다운로드합니다.
2. 각 발견 사항에는 체크 ID(예: `CKV_GHA_7`, `CKV_DOCKER_2`)와 오설정 설명이 포함되어 있습니다.

**조치 방법:**

- **구성 수정** — 특정 체크 ID에 대한 Checkov 문서를 따르십시오.
- **인라인 억제** — 영향을 받는 줄 위나 해당 줄에 주석을 추가합니다:

  Dockerfile의 경우:

  ```dockerfile
  # checkov:skip=CKV_DOCKER_2:빌드 전용 이미지에는 상태 확인(healthcheck)이 필요 없음
  FROM python:3.12-slim
  ```

  GitHub Actions 워크플로우의 경우:

  ```yaml
  # checkov:skip=CKV_GHA_7:buildspec-override에는 사용자 매개변수가 필요함
  - uses: aws-actions/aws-codebuild-run-build@v1
  ```

- **저장소 전체 적용 제외** — `.checkov.yaml`의 `skip-check` 목록에 이유와 함께 체크 ID를 추가합니다.

### ClamAV — 멀웨어 스캔

**감지 대상:** ClamAV의 시그니처 데이터베이스를 사용하여 저장소 파일 내의 멀웨어, 바이러스 및 트로이 목마를 감지합니다.

**실패 트리거:** 멀웨어 감지 여부 (성공/실패 이진 결과).

**발견 사항 검토 방법:**

1. `clamdscan.txt` 산출물을 다운로드합니다. 감염된 파일 경로와 함께 전체 스캔 로그가 포함되어 있습니다.

> **참고:** ClamAV는 SARIF 출력을 생성하지 않으며 GitHub Code Scanning과 통합되지 않습니다. 결과는 텍스트 로그 산출물로만 확인할 수 있습니다.

**조치 방법:**

- **감염된 파일 제거** 및 해당 파일이 어떻게 유입되었는지 조사하십시오.
- **탐지 결과 검증** — 오탐은 드물지만 가능합니다. 알려진 오탐 데이터베이스와 비교하여 ClamAV 시그니처 이름을 확인하십시오.

---

### 실패 임계값 요약

| 스캐너 | 실패 기준 | 심각도 필터 | 구성 파일 |
| :--- | :--- | :--- | :--- |
| Bandit | 신뢰도 높은 모든 발견 사항 | 모든 심각도 | `.bandit` |
| Semgrep | 모든 발견 사항 (PR: 새로운 것만) | 모든 심각도 | `.semgrepignore` |
| Grype | High 또는 Critical CVE | Low/Medium은 실패 안 함 | `.grype.yaml` |
| Gitleaks | 베이스라인에 없는 모든 비밀 정보 | 모든 항목 | `.gitleaks.toml`, `.gitleaks-baseline.json` |
| Checkov | 모든 체크 실패 | 건너뛴 것 제외 모든 항목 | `.checkov.yaml` |
| ClamAV | 멀웨어 감지 시 | 성공/실패 결과 | 없음 |

---

### 억제 방법 요약

| 스캐너 | 인라인 주석 | 구성 파일 수준 | 베이스라인/비교 방식 |
| :--- | :--- | :--- | :--- |
| Bandit | `# nosec BXXX` | `.bandit`의 `exclude` | — |
| Semgrep | `# nosemgrep: rule-id` | `.semgrepignore` | PR에서 `--baseline-commit` 사용 |
| Grype | _(해당 없음 — SCA)_ | `.grype.yaml`의 `ignore` | — |
| Gitleaks | — | `.gitleaks.toml`의 `allowlist` | `.gitleaks-baseline.json` |
| Checkov | `# checkov:skip=ID:reason` | `.checkov.yaml`의 `skip-check` | — |
| ClamAV | — | — | — |

---

## 로컬에서 GitHub Actions 실행하기

*참고: 이 방법은 [`act`](https://github.com/nektos/act) 도구를 사용하며, "us-east-1" 리전의 유효한 AWS CodeBuild 프로젝트인 `codebuild-project`에 접근할 수 있다고 가정합니다.*

```shell
act --platform ubuntu-latest=-self-hosted \
    --job build \
    --workflows .github/workflows/codebuild.yml \
    --env-file .env \
    --var CODEBUILD_PROJECT_NAME=codebuild-project \
    --var AWS_REGION=us-east-1 \
    --var ROLE_DURATION_SECONDS=7200 \
    --artifact-server-path=$PWD/.codebuild/artifacts \
    --cache-server-path=$PWD/.codebuild/artifacts \
    --env ACT_CODEBUILD_DIR=$PWD/.codebuild/downloads \
    --bind
```
