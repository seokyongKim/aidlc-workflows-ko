# AGENTS.md

## 프로젝트 개요

AI-DLC (AI-Driven Development Life Cycle)는 AI 코딩 에이전트가 구조화된 소프트웨어 개발 워크플로우를 따르도록 안내하는 방법론입니다. 이 저장소에는 핵심 워크플로우 규칙, 단계별 세부 규칙 및 평가자(Evaluator) 프레임워크가 포함되어 있습니다.

배포 가능한 산출물은 `aidlc-rules/` 디렉토리이며, 이는 압축되어 GitHub 릴리스를 통해 게시됩니다.

## 저장소 구조

```text
aidlc-rules/
├── aws-aidlc-rules/              # 핵심 워크플로우 진입점 (이름 변경 금지)
│   └── core-workflow.md
└── aws-aidlc-rule-details/       # 워크플로우에서 참조하는 세부 규칙 (이름 변경 금지)
    ├── common/                   # 모든 단계에서 공유되는 지침
    ├── inception/                # 계획 및 아키텍처 규칙
    ├── construction/             # 설계 및 구현 규칙
    ├── extensions/               # 선택적인 횡단 제약 규칙
    └── operations/               # 배포 및 모니터링 규칙
scripts/aidlc-evaluator/          # Python 평가 프레임워크 (uv로 관리)
docs/
├── ADMINISTRATIVE_GUIDE.md       # CI/CD, 워크플로우, 비밀 정보(Secrets), 릴리스 프로세스
├── DEVELOPERS_GUIDE.md           # 로컬 빌드 (CodeBuild, act), 보안 스캐너
├── WORKING-WITH-AIDLC.md         # AI-DLC 방법론 사용자 가이드
├── GENERATED_DOCS_REFERENCE.md   # aidlc-docs/ 디렉토리 전체 참조
└── writing-inputs/               # 비전(Vision)/기술 환경(Tech-env) 문서 가이드 및 예시
.github/
├── workflows/                    # CI/CD 파이프라인 (8개 워크플로우)
├── dependabot.yml                # Dependabot 의존성 업데이트 구성
├── CODEOWNERS                    # PR 리뷰를 위한 코드 소유권 규칙
├── ISSUE_TEMPLATE/               # 이슈 템플릿
├── pull_request_template.md      # 기여자 선언문이 포함된 PR 템플릿
└── labeler.yml                   # 자동 레이블 지정 규칙 (경로 → 레이블 매핑)
.claude/                          # Claude Code 프로젝트 설정
```

## 주요 문서

- [CONTRIBUTING.md](CONTRIBUTING.md) — 기여 프로세스 및 컨벤션
- [docs/ADMINISTRATIVE_GUIDE.md](docs/ADMINISTRATIVE_GUIDE.md) — CI/CD 아키텍처, 보호된 환경, 비밀 정보, 권한 및 릴리스 프로세스
- [docs/DEVELOPERS_GUIDE.md](docs/DEVELOPERS_GUIDE.md) — 로컬에서 CodeBuild 실행하기, 보안 스캐너 상세 내용 및 조치 지침
- [docs/WORKING-WITH-AIDLC.md](docs/WORKING-WITH-AIDLC.md) — AI-DLC 방법론 사용자 가이드 (컨텍스트 관리, 프롬프트 패턴, 단계별 워크스루)
- [docs/GENERATED_DOCS_REFERENCE.md](docs/GENERATED_DOCS_REFERENCE.md) — 워크플로우 중 생성되는 `aidlc-docs/` 디렉토리 구조에 대한 완전한 참조
- [docs/writing-inputs/](docs/writing-inputs/) — 비전 및 기술 환경 문서 가이드 및 예시

**작업 유형별 읽어야 할 문서:**

- CI/CD, 워크플로우 또는 릴리스 → `ADMINISTRATIVE_GUIDE.md`, `DEVELOPERS_GUIDE.md`
- aidlc-rules 내용 → `WORKING-WITH-AIDLC.md`, `GENERATED_DOCS_REFERENCE.md`
- 비전 또는 기술 환경 문서 → `docs/writing-inputs/`

## 설정 명령

```bash
# 모든 마크다운 파일 린트(Lint) 실행
npx markdownlint-cli2 "**/*.md"

# 마크다운 린트 문제 자동 수정
npx markdownlint-cli2 --fix "**/*.md"

# 평가자(Evaluator) 테스트 실행 (scripts/aidlc-evaluator/ 에서 실행)
cd scripts/aidlc-evaluator && uv run pytest
```

## 코드 스타일

- 모든 콘텐츠는 마크다운(Markdown) 형식을 따릅니다 — `.markdownlint-cli2.yaml` 구성을 따르십시오.
- MD013 (행 길이) 비활성화 — 긴 URL, 표 및 코드 예제 허용.
- MD033 (인라인 HTML) 비활성화 — 스크린샷을 위해 `<img>` 태그 사용.
- MD024 (중복 제목) 비활성화 — 플랫폼별 가이드에서 섹션 이름 중복 가능.
- MD036 (강조를 제목으로 사용) 비활성화 — 목록에서 하위 레이블로 굵은 텍스트 사용.
- MD060 (표 정렬) 강제 적용 — 표의 파이프(`|`) 기호는 수직으로 정렬되어야 함.
- MD040 (코드 블록 언어 지정) 강제 적용 — 코드 블록에는 항상 언어를 지정해야 함.
- 커밋 메시지는 [Conventional Commits](https://www.conventionalcommits.org/)를 따릅니다.
  (예: `feat:`, `fix:`, `docs:`, `chore:`)

## 테스트 지침

- 제출하기 전에 최소 하나 이상의 지원 플랫폼(Amazon Q Developer, Kiro, Cursor, Cline, Claude Code 또는 GitHub Copilot)에서 규칙 변경 사항을 테스트하십시오.
- 설치 지침을 추가하거나 업데이트하는 경우 macOS, Windows CMD 및 Windows PowerShell에서 테스트하십시오.
- 커밋하기 전에 `npx markdownlint-cli2 "**/*.md"`를 실행하여 린트 문제를 확인하십시오.
- 구성된 경우 pre-commit 훅이 마크다운 린트를 자동으로 실행합니다.

## PR 지침

- PR 제목은 Conventional Commits 형식을 따라야 합니다 (예: `fix: description`).
- PR 본문 끝에 항상 다음 기여자 선언문을 포함하십시오:

  > 이 풀 리퀘스트를 제출함으로써, 본인은 [프로젝트 라이선스](https://github.com/awslabs/aidlc-workflows/blob/main/LICENSE) 약관에 따라 이 기여물을 사용, 수정, 복사 및 재배포할 수 있음을 확인합니다.

- CI 단계에서 다음을 강제합니다: Conventional Commit 제목, 기여자 선언문, markdownlint 및 do-not-merge 레이블 확인.
- `.github/pull_request_template.md`의 구조를 사용하십시오.

## 보안 스캐너

`main` 브랜치에 대한 모든 푸시, 모든 PR 및 매일 6개의 스캐너가 실행됩니다. 모든 HIGH 및 CRITICAL 결과는 머지 전에 해결되거나 문서화된 위험 수용이 있어야 합니다.

| 스캐너 | 감지 대상 | 실패 기준 | 구성 |
| :--- | :--- | :--- | :--- |
| Bandit | Python SAST 문제 | 신뢰도 높은 발견 사항 | `.bandit` |
| Semgrep | 다중 언어 SAST | 모든 발견 사항 (PR: 새로운 것만) | `.semgrepignore` |
| Grype | 의존성 CVE | High/Critical CVE | `.grype.yaml` |
| Gitleaks | git 이력 내 비밀 정보 | 베이스라인에 없는 비밀 정보 | `.gitleaks.toml`, `.gitleaks-baseline.json` |
| Checkov | IaC 오설정 | 모든 체크 실패 | `.checkov.yaml` |
| ClamAV | 멀웨어 | 모든 감지 | 없음 |

인라인 억제(Suppression) 패턴:

- Bandit: `# nosec BXXX — justification`
- Semgrep: `# nosemgrep: rule-id — justification`
- Checkov: `# checkov:skip=CKV_ID:justification`

상세한 해결 및 억제 방법은 [docs/DEVELOPERS_GUIDE.md](docs/DEVELOPERS_GUIDE.md#보안-스캐너)를 참조하십시오.

## 중요 제약 사항

- `aws-aidlc-rules/` 및 `aws-aidlc-rule-details/` 폴더 이름은 공개 계약의 일부입니다 — 이름을 바꾸거나, 이동하거나, 재구성하지 마십시오.
- 규칙 전체에서 내용을 중복하지 마십시오 — 공유 지침은 `common/`에 배치하고 이를 참조하십시오.
- 핵심 방법론은 IDE/에이전트/모델에 독립적(Agnostic)으로 유지하십시오.
- 보안 문제는 공개 GitHub 이슈가 아닌 [AWS 취약성 보고](http://aws.amazon.com/security/vulnerability-reporting/)를 통해 보고해야 합니다.
- `CHANGELOG.md`는 git-cliff에 의해 자동 생성됩니다 — 수동으로 수정하지 마십시오.

## 에이전트 실행 코드 스니펫 (Copilot 제공)

에이전트를 위한 간단 지침: 저장소의 uv 래퍼 및 npx 기반 도구를 선호하십시오. 명령을 실행하기 전에 docs/DEVELOPERS_GUIDE.md 및 docs/ADMINISTRATIVE_GUIDE.md를 읽으십시오.

테스트 (uv):

```bash
uv run pytest
uv run pytest --cov --cov-report=term-missing
```

마크다운 린트 (npx):

```bash
npx markdownlint-cli2 "**/*.md"
npx markdownlint-cli2 --fix "**/*.md"
```

도커(Docker) 기반 보안 스캔 (로컬 및 크로스 플랫폼 권장):

```bash
# Grype
docker run --rm -v "$PWD:/workspace" anchore/grype:latest grype dir:/workspace -o sarif=grype.sarif
# Gitleaks
docker run --rm -v "$PWD:/repo" zricethezav/gitleaks:latest detect --source /repo --report-format sarif --report-path gitleaks.sarif
# Semgrep
docker run --rm -v "$PWD:/src" returntocorp/semgrep semgrep --config=r/all --sarif /src > semgrep.sarif
# Checkov
docker run --rm -v "$PWD:/src" bridgecrew/checkov --directory /src --output-file-path checkov.sarif --output sarif
# Bandit
docker run --rm -v "$PWD:/src" python:3.12-slim bash -c "pip install -q bandit && bandit -r /src -f sarif -o /src/bandit.sarif"
# ClamAV
docker run --rm -v "$PWD:/data" mkodockx/docker-clamav clamscan -r /data --log=/data/clamdscan.txt
```

참고:

- 이 명령들은 CI/에이전트가 소비할 수 있도록 프로젝트 루트에 SARIF/텍스트 산출물을 생성합니다.
- CI는 이미 스캐너를 실행합니다. 도커를 사용할 수 있는 경우 로컬 검증에 이를 활용하십시오.
- 도커를 사용할 수 없는 경우 docs/DEVELOPERS_GUIDE.md에 문서화된 플랫폼별 설치 방법을 따르십시오.
