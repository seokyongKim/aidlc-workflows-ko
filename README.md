# AI-DLC (AI 기반 개발 생명 주기)

> [!IMPORTANT]
> 생성형 AI(Generative AI)는 실수를 할 수 있습니다. 선택한 AI 모델과 에이전트 기반 코딩 어시스턴트가 생성한 모든 결과물과 비용을 검토하는 것이 좋습니다. [AWS 책임감 있는 AI 정책](https://aws.amazon.com/ai/responsible-ai/policy/)을 참조하십시오.

<!-- TODO: Replace this Amplify URL with a permanent/stable URL when available -->
AI-DLC는 사용자의 요구에 적응하고 품질 표준을 유지하며 프로세스를 제어할 수 있도록 돕는 지능형 소프트웨어 개발 워크플로우(Workflow)입니다. AI-DLC 방법론에 대해 자세히 알아보려면 이 [블로그](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/)와 해당 블로그에서 언급된 [방법론 정의서(Method Definition Paper)](https://prod.d13rzhkk8cj2z0.amplifyapp.com/)를 읽어보시기 바랍니다.

## 목차

- [일반 사항](#일반-사항)
- [플랫폼별 설정](#플랫폼별-설정)
- [사용법](#사용법)
- [3단계 적응형 워크플로우](#3단계-적응형-워크플로우)
- [주요 특징](#주요-특징)
- [확장 기능](#확장-기능)
- [원칙(Tenets)](#원칙tenets)
- [전제 조건](#전제-조건)
- [문제 해결](#문제-해결)
- [버전 관리 권장 사항](#버전-관리-권장-사항)
- [추가 리소스](#추가-리소스)
- [생성된 aidlc-docs/ 참조](#생성된-aidlc-docs-참조)
- [실험적 기능: AI 보조 설정 (릴리스 다운로드)](#실험적-기능-ai-보조-설정-릴리스-다운로드)
- [기여하기](#기여하기)
- [라이선스](#라이선스)

---

## 일반 사항

1. [릴리스 페이지](../../releases/latest)에서 `ai-dlc-rules-v<release-number>.zip`이라는 이름의 최신 릴리스 압축 파일을 프로젝트 디렉토리 **외부** 폴더(예: `~/Downloads`)에 다운로드합니다.
2. 압축을 해제합니다. 여기에는 두 개의 하위 디렉토리가 포함된 `aidlc-rules/` 폴더가 있습니다.
   - `aws-aidlc-rules/` — 핵심 AI-DLC 워크플로우 규칙
   - `aws-aidlc-rule-details/` — 핵심 규칙에서 조건부로 참조하는 세부 규칙
3. 아래의 코딩 에이전트(Agent) 및 플랫폼에 대한 설정 지침을 따릅니다.

---

## 플랫폼별 설정

- [Kiro](#kiro)
- [Amazon Q Developer IDE 플러그인](#amazon-q-developer-ide-플러그인확장-프로그램)
- [Cursor IDE](#cursor-ide)
- [Cline](#cline)
- [Claude Code](#claude-code)
- [GitHub Copilot](#github-copilot)
- [OpenAI Codex](#openai-codex)
- [기타 에이전트](#기타-에이전트)

---

### Kiro

AI-DLC는 프로젝트 워크스페이스 내에서 [Kiro Steering Files](https://kiro.dev/docs/cli/steering/)를 사용합니다.

아래 명령은 `Downloads` 폴더에 압축을 푼 것으로 가정합니다. 다른 위치를 사용한 경우 `Downloads`를 실제 폴더 경로로 바꾸십시오.

macOS/Linux에서:

```bash
mkdir -p .kiro/steering
cp -R ~/Downloads/aidlc-rules/aws-aidlc-rules .kiro/steering/
cp -R ~/Downloads/aidlc-rules/aws-aidlc-rule-details .kiro/
```

Windows (PowerShell)에서:

```powershell
New-Item -ItemType Directory -Force -Path ".kiro\steering"
Copy-Item -Recurse "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rules" ".kiro\steering\"
Copy-Item -Recurse "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rule-details" ".kiro\"
```

Windows (CMD)에서:

```cmd
mkdir .kiro\steering
xcopy %USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rules .kiro\steering\aws-aidlc-rules\ /E /I
xcopy %USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rule-details .kiro\aws-aidlc-rule-details\ /E /I
```

프로젝트 구조는 다음과 같아야 합니다:

```text
<project-root>/
    ├── .kiro/
    │     ├── steering/
    │     │      ├── aws-aidlc-rules/
    │     ├── aws-aidlc-rule-details/
```

규칙이 로드되었는지 확인하려면:

#### Kiro IDE에서 확인

스티어링 파일 패널을 열고 아래 스크린샷과 같이 `Workspace` 아래에 `core-workflow` 항목이 있는지 확인합니다.

<img src="./assets/images/kiro-ide-aidlc-rules-loaded.png?raw=true" alt="Kiro IDE에 로드된 AI-DLC 규칙" width="700" height="450">

우리는 Kiro IDE를 Vibe 모드로 사용하여 AI-DLC 워크플로우를 실행합니다. 이는 AI-DLC 워크플로우가 Kiro의 개발 워크플로우를 안내하도록 보장합니다. 때때로 Kiro가 spec 모드로 전환하라는 메시지를 표시할 수 있습니다. Vibe 모드를 유지하려면 해당 메시지에서 `No`를 선택하십시오.

<img src="./assets/images/kiro-sdd-nudge.png?raw=true" alt="Kiro Vibe 모드 유지" width="500" height="175">

#### Kiro CLI에서 확인

`kiro-cli`를 실행한 후 `/context show`를 입력하여 `.kiro/steering/aws-aidlc-rules` 항목이 있는지 확인합니다.

<img src="./assets/images/kiro-cli-aidlc-rules-loaded.png?raw=true" alt="Kiro CLI에 로드된 AI-DLC 규칙" width="700" height="660">

---

### Amazon Q Developer IDE 플러그인/확장 프로그램

AI-DLC는 프로젝트 워크스페이스 내에서 [Amazon Q Rules](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/context-project-rules.html)를 사용합니다.

아래 명령은 `Downloads` 폴더에 압축을 푼 것으로 가정합니다. 다른 위치를 사용한 경우 `Downloads`를 실제 폴더 경로로 바꾸십시오.

macOS/Linux에서:

```bash
mkdir -p .amazonq/rules
cp -R ~/Downloads/aidlc-rules/aws-aidlc-rules .amazonq/rules/
cp -R ~/Downloads/aidlc-rules/aws-aidlc-rule-details .amazonq/
```

Windows (PowerShell)에서:

```powershell
New-Item -ItemType Directory -Force -Path ".amazonq\rules"
Copy-Item -Recurse "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rules" ".amazonq\rules\"
Copy-Item -Recurse "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rule-details" ".amazonq\"
```

Windows (CMD)에서:

```cmd
mkdir .amazonq\rules
xcopy %USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rules .amazonq\rules\aws-aidlc-rules\ /E /I
xcopy %USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rule-details .amazonq\aws-aidlc-rule-details\ /E /I
```

프로젝트 구조는 다음과 같아야 합니다:

```text
<project-root>/
    ├── .amazonq/
    │     ├── rules/
    │     │     ├── aws-aidlc-rules/
    │     ├── aws-aidlc-rule-details/
```

규칙이 로드되었는지 확인하려면:

1. Amazon Q 채팅 창의 오른쪽 하단에 있는 `Rules` 버튼을 클릭합니다.
2. `.amazonq/rules/aws-aidlc-rules` 항목이 있는지 확인합니다.

<img src="./assets/images/q-ide-aidlc-rules-loaded.png?raw=true" alt="Q Developer IDE 플러그인에 로드된 AI-DLC 규칙" width="700" height="400">

---

### Cursor IDE

AI-DLC는 [Cursor Rules](https://cursor.com/docs/context/rules)를 사용하여 지능형 워크플로우를 구현합니다.

아래 명령은 `Downloads` 폴더에 압축을 푼 것으로 가정합니다. 다른 위치를 사용한 경우 `Downloads`를 실제 폴더 경로로 바꾸십시오.

#### 옵션 1: 프로젝트 규칙 (권장)

**Unix/Linux/macOS:**

```bash
mkdir -p .cursor/rules

cat > .cursor/rules/ai-dlc-workflow.mdc << 'EOF'
---
description: "AI-DLC (AI-Driven Development Life Cycle) adaptive workflow for software development"
alwaysApply: true
---

EOF
cat ~/Downloads/aidlc-rules/aws-aidlc-rules/core-workflow.md >> .cursor/rules/ai-dlc-workflow.mdc

mkdir -p .aidlc-rule-details
cp -R ~/Downloads/aidlc-rules/aws-aidlc-rule-details/* .aidlc-rule-details/
```

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force -Path ".cursor\rules"

$frontmatter = @"
---
description: "AI-DLC (AI-Driven Development Life Cycle) adaptive workflow for software development"
alwaysApply: true
---

"@
$frontmatter | Out-File -FilePath ".cursor\rules\ai-dlc-workflow.mdc" -Encoding utf8

Get-Content "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rules\core-workflow.md" | Add-Content ".cursor\rules\ai-dlc-workflow.mdc"

New-Item -ItemType Directory -Force -Path ".aidlc-rule-details"
Copy-Item "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rule-details\*" ".aidlc-rule-details\" -Recurse
```

**Windows CMD:**

```cmd
mkdir .cursor\rules

(
echo ---
echo description: "AI-DLC (AI-Driven Development Life Cycle) adaptive workflow for software development"
echo alwaysApply: true
echo ---
echo.
) > .cursor\rules\ai-dlc-workflow.mdc

type "%USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rules\core-workflow.md" >> .cursor\rules\ai-dlc-workflow.mdc

mkdir .aidlc-rule-details
xcopy "%USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rule-details" ".aidlc-rule-details\" /E /I
```

#### 옵션 2: AGENTS.md (간단한 대안)

**Unix/Linux/macOS:**

```bash
cp ~/Downloads/aidlc-rules/aws-aidlc-rules/core-workflow.md ./AGENTS.md
mkdir -p .aidlc-rule-details
cp -R ~/Downloads/aidlc-rules/aws-aidlc-rule-details/* .aidlc-rule-details/
```

**Windows PowerShell:**

```powershell
Copy-Item "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rules\core-workflow.md" ".\AGENTS.md"
New-Item -ItemType Directory -Force -Path ".aidlc-rule-details"
Copy-Item "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rule-details\*" ".aidlc-rule-details\" -Recurse
```

**Windows CMD:**

```cmd
copy "%USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rules\core-workflow.md" ".\AGENTS.md"
mkdir .aidlc-rule-details
xcopy "%USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rule-details" ".aidlc-rule-details\" /E /I
```

**설정 확인:**

1. **Cursor Settings → Rules, Commands**를 엽니다.
2. **Project Rules** 아래에 `ai-dlc-workflow`가 있는지 확인합니다.
3. `AGENTS.md`를 사용한 경우 자동으로 감지되어 적용됩니다.

![Cursor의 AI-DLC 규칙](./assets/images/cursor-ide-aidlc-rules-loaded.png?raw=true "Cursor의 AI-DLC 규칙")

**디렉토리 구조 (옵션 1):**

```text
<my-project>/
├── .cursor/
│   └── rules/
│       └── ai-dlc-workflow.mdc
└── .aidlc-rule-details/
    ├── common/
    ├── inception/
    ├── construction/
    ├── extensions/
    └── operations/
```

---

### Cline

AI-DLC는 Cline Rules를 사용하여 지능형 워크플로우를 구현합니다.

아래 명령은 `Downloads` 폴더에 압축을 푼 것으로 가정합니다. 다른 위치를 사용한 경우 `Downloads`를 실제 폴더 경로로 바꾸십시오.

#### 옵션 1: .clinerules 디렉토리 (권장)

**Unix/Linux/macOS:**

```bash
mkdir -p .clinerules
cp ~/Downloads/aidlc-rules/aws-aidlc-rules/core-workflow.md .clinerules/
mkdir -p .aidlc-rule-details
cp -R ~/Downloads/aidlc-rules/aws-aidlc-rule-details/* .aidlc-rule-details/
```

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force -Path ".clinerules"
Copy-Item "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rules\core-workflow.md" ".clinerules\"
New-Item -ItemType Directory -Force -Path ".aidlc-rule-details"
Copy-Item "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rule-details\*" ".aidlc-rule-details\" -Recurse
```

**Windows CMD:**

```cmd
mkdir .clinerules
copy "%USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rules\core-workflow.md" ".clinerules\"
mkdir .aidlc-rule-details
xcopy "%USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rule-details" ".aidlc-rule-details\" /E /I
```

#### 옵션 2: AGENTS.md (대안)

**Unix/Linux/macOS:**

```bash
cp ~/Downloads/aidlc-rules/aws-aidlc-rules/core-workflow.md ./AGENTS.md
mkdir -p .aidlc-rule-details
cp -R ~/Downloads/aidlc-rules/aws-aidlc-rule-details/* .aidlc-rule-details/
```

**Windows PowerShell:**

```powershell
Copy-Item "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rules\core-workflow.md" ".\AGENTS.md"
New-Item -ItemType Directory -Force -Path ".aidlc-rule-details"
Copy-Item "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rule-details\*" ".aidlc-rule-details\" -Recurse
```

**Windows CMD:**

```cmd
copy "%USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rules\core-workflow.md" ".\AGENTS.md"
mkdir .aidlc-rule-details
xcopy "%USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rule-details" ".aidlc-rule-details\" /E /I
```

**설정 확인:**

1. Cline의 채팅 인터페이스에서 채팅 입력 필드 아래의 Rules 팝오버를 찾습니다.
2. `core-workflow.md`가 목록에 있고 활성화되어 있는지 확인합니다.
3. 필요에 따라 규칙 파일을 켜거나 끌 수 있습니다.

![Cline의 AI-DLC 규칙](./assets/images/cline-ide-aidlc-rules-loaded.png?raw=true "Cline의 AI-DLC 규칙")

**디렉토리 구조 (옵션 1):**

```text
<my-project>/
├── .clinerules/
│   └── core-workflow.md
└── .aidlc-rule-details/
    ├── common/
    ├── inception/
    ├── construction/
    ├── extensions/
    └── operations/
```

---

### Claude Code

AI-DLC는 Claude Code의 프로젝트 메모리 파일(`CLAUDE.md`)을 사용하여 지능형 워크플로우를 구현합니다.

아래 명령은 `Downloads` 폴더에 압축을 푼 것으로 가정합니다. 다른 위치를 사용한 경우 `Downloads`를 실제 폴더 경로로 바꾸십시오.

#### 옵션 1: 프로젝트 루트 (권장)

**Unix/Linux/macOS:**

```bash
cp ~/Downloads/aidlc-rules/aws-aidlc-rules/core-workflow.md ./CLAUDE.md
mkdir -p .aidlc-rule-details
cp -R ~/Downloads/aidlc-rules/aws-aidlc-rule-details/* .aidlc-rule-details/
```

**Windows PowerShell:**

```powershell
Copy-Item "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rules\core-workflow.md" ".\CLAUDE.md"
New-Item -ItemType Directory -Force -Path ".aidlc-rule-details"
Copy-Item "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rule-details\*" ".aidlc-rule-details\" -Recurse
```

**Windows CMD:**

```cmd
copy "%USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rules\core-workflow.md" ".\CLAUDE.md"
mkdir .aidlc-rule-details
xcopy "%USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rule-details" ".aidlc-rule-details\" /E /I
```

#### 옵션 2: .claude 디렉토리

**Unix/Linux/macOS:**

```bash
mkdir -p .claude
cp ~/Downloads/aidlc-rules/aws-aidlc-rules/core-workflow.md .claude/CLAUDE.md
mkdir -p .aidlc-rule-details
cp -R ~/Downloads/aidlc-rules/aws-aidlc-rule-details/* .aidlc-rule-details/
```

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force -Path ".claude"
Copy-Item "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rules\core-workflow.md" ".claude\CLAUDE.md"
New-Item -ItemType Directory -Force -Path ".aidlc-rule-details"
Copy-Item "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rule-details\*" ".aidlc-rule-details\" -Recurse
```

**Windows CMD:**

```cmd
mkdir .claude
copy "%USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rules\core-workflow.md" ".claude\CLAUDE.md"
mkdir .aidlc-rule-details
xcopy "%USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rule-details" ".aidlc-rule-details\" /E /I
```

**설정 확인:**

1. 프로젝트 디렉토리에서 Claude Code를 시작합니다 (CLI: `claude` 또는 VS Code 확장 프로그램).
2. `/config` 명령을 사용하여 현재 구성을 확인합니다.
3. Claude에게 질문합니다: "What instructions are currently active in this project?" (이 프로젝트에서 현재 활성화된 지침은 무엇인가요?)

**디렉토리 구조 (옵션 1):**

```text
<my-project>/
├── CLAUDE.md
└── .aidlc-rule-details/
    ├── common/
    ├── inception/
    ├── construction/
    ├── extensions/
    └── operations/
```

---

### GitHub Copilot

AI-DLC는 [GitHub Copilot 사용자 지정 지침(Custom Instructions)](https://code.visualstudio.com/docs/copilot/customization/custom-instructions)을 사용하여 지능형 워크플로우를 구현합니다. `.github/copilot-instructions.md` 파일은 워크스페이스의 모든 채팅 요청에 자동으로 감지되어 적용됩니다.

아래 명령은 `Downloads` 폴더에 압축을 푼 것으로 가정합니다. 다른 위치를 사용한 경우 `Downloads`를 실제 폴더 경로로 바꾸십시오.

**Unix/Linux/macOS:**

```bash
mkdir -p .github
cp ~/Downloads/aidlc-rules/aws-aidlc-rules/core-workflow.md .github/copilot-instructions.md
mkdir -p .aidlc-rule-details
cp -R ~/Downloads/aidlc-rules/aws-aidlc-rule-details/* .aidlc-rule-details/
```

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force -Path ".github"
Copy-Item "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rules\core-workflow.md" ".github\copilot-instructions.md"
New-Item -ItemType Directory -Force -Path ".aidlc-rule-details"
Copy-Item "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rule-details\*" ".aidlc-rule-details\" -Recurse
```

**Windows CMD:**

```cmd
mkdir .github
copy "%USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rules\core-workflow.md" ".github\copilot-instructions.md"
mkdir .aidlc-rule-details
xcopy "%USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rule-details" ".aidlc-rule-details\" /E /I
```

**설정 확인:**

1. 프로젝트 폴더로 VS Code를 엽니다.
2. Copilot Chat 패널을 엽니다 (Cmd/Ctrl+Shift+I).
3. **Configure Chat** (톱니바퀴 아이콘) > **Chat Instructions**를 선택하고 `copilot-instructions`가 목록에 있는지 확인합니다.
4. 또는 채팅 입력창에 `/instructions`를 입력하여 활성화된 지침을 확인합니다.

**디렉토리 구조:**

```text
<my-project>/
├── .github/
│   └── copilot-instructions.md
└── .aidlc-rule-details/
    ├── common/
    ├── inception/
    ├── construction/
    ├── extensions/
    └── operations/
```

---

### OpenAI Codex

AI-DLC는 지원되는 코딩 에이전트로 OpenAI Codex를 지원하며, 지능형 워크플로우를 제공하기 위해 [Codex AGENTS.md](https://developers.openai.com/codex/guides/agents-md) 규칙을 사용합니다. Codex는 세션을 시작할 때 프로젝트 루트에서 `AGENTS.md`를 자동으로 찾아 로드합니다.

아래 명령은 `Downloads` 폴더에 압축을 푼 것으로 가정합니다. 다른 위치를 사용한 경우 `Downloads`를 실제 폴더 경로로 바꾸십시오.

**Unix/Linux/macOS:**

```bash
cp ~/Downloads/aidlc-rules/aws-aidlc-rules/core-workflow.md ./AGENTS.md
mkdir -p .aidlc-rule-details
cp -R ~/Downloads/aidlc-rules/aws-aidlc-rule-details/* .aidlc-rule-details/
```

**Windows PowerShell:**

```powershell
Copy-Item "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rules\core-workflow.md" ".\AGENTS.md"
New-Item -ItemType Directory -Force -Path ".aidlc-rule-details"
Copy-Item "$env:USERPROFILE\Downloads\aidlc-rules\aws-aidlc-rule-details\*" ".aidlc-rule-details\" -Recurse
```

**Windows CMD:**

```cmd
copy "%USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rules\core-workflow.md" ".\AGENTS.md"
mkdir .aidlc-rule-details
xcopy "%USERPROFILE%\Downloads\aidlc-rules\aws-aidlc-rule-details" ".aidlc-rule-details\" /E /I
```

**설정 확인:**

1. 프로젝트 디렉토리에서 Codex 세션을 시작합니다.
2. Codex에게 질문합니다: 기존 프로젝트의 경우 - "Using AIDLC analyze the project?" (AIDLC를 사용하여 프로젝트를 분석해줘) 또는 새 프로젝트의 경우 "Using Aidlc what workflow do you see" (Aidlc를 사용하면 어떤 워크플로우가 보이나요?).
3. Codex는 AI-DLC의 3단계 워크플로우 (Inception → Construction → Operations)를 설명해야 합니다.

> [!NOTE]
> `AGENTS.md` 파일은 기본 설정에서 Codex의 지침 용량 내에 맞도록 설계되었습니다. 프로젝트 전용 내용을 많이 추가하여 Codex가 프로젝트 문서가 지침 제한을 초과한다고 보고하는 경우, Codex 구성에서 제한을 늘릴 수 있습니다 (예: `config.toml` 파일에서 `project_doc_max_bytes` 조정):
>
> ```toml
> project_doc_max_bytes = 65536  # 예시 값; 프로젝트에 적절한 제한을 선택하십시오.
> ```

**디렉토리 구조:**

```text
<my-project>/
├── AGENTS.md
└── .aidlc-rule-details/
    ├── common/
    ├── inception/
    ├── construction/
    ├── extensions/
    └── operations/
```

---

### 기타 에이전트

AI-DLC는 프로젝트 수준의 규칙 또는 스티어링 파일을 지원하는 모든 코딩 에이전트와 함께 작동합니다. 일반적인 접근 방식은 다음과 같습니다:

1. 에이전트가 프로젝트 규칙을 읽는 위치에 `aws-aidlc-rules/`를 배치합니다 (에이전트 문서를 참조하십시오).
2. 규칙이 참조할 수 있도록 동일한 수준에 `aws-aidlc-rule-details/`를 배치합니다.

에이전트에 규칙 파일에 대한 규칙이 없는 경우, 두 폴더를 프로젝트 루트에 배치하고 에이전트가 `aws-aidlc-rules/`를 규칙 디렉토리로 가리키도록 설정하십시오.

---

## 사용법

1. 채팅에서 **"Using AI-DLC, ..."** (AI-DLC를 사용하여...)라는 문구로 시작하여 개발 의도를 명시합니다.
2. AI-DLC 워크플로우가 자동으로 활성화되어 프로세스를 안내합니다.
3. AI-DLC가 제시하는 구조화된 질문에 답변합니다.
4. AI가 생성한 모든 계획을 신중하게 검토하고 감독 및 검증을 제공합니다.
5. 실행 계획(Execution Plan)을 검토하여 어떤 단계가 실행될지 확인합니다.
6. 결과물을 신중하게 검토하고 각 단계를 승인하여 제어권을 유지합니다.
7. 모든 산출물(Artifacts)은 `aidlc-docs/` 디렉토리에 생성됩니다.

---

## 3단계 적응형 워크플로우

AI-DLC는 프로젝트의 복잡성에 따라 적응하는 구조화된 3단계 접근 방식을 따릅니다:

### 🔵 INCEPTION(시작) 단계

**무엇(WHAT)**을 구축하고 **왜(WHY)** 구축하는지 결정합니다.

- 요구사항 분석 및 검증
- 사용자 스토리(User Story) 작성 (해당하는 경우)
- 애플리케이션 설계 및 병렬 개발을 위한 작업 단위(Units of Work) 생성
- 위험 평가 및 복잡성 평가

### 🟢 CONSTRUCTION(구축) 단계

**어떻게(HOW)** 구축할지 결정합니다.

- 세부 컴포넌트 설계
- 코드 생성 및 구현
- 빌드 구성 및 테스트 전략
- 품질 보증(QA) 및 검증

### 🟡 OPERATIONS(운영) 단계

배포 및 모니터링 (향후 지원 예정)

- 배포 자동화 및 인프라
- 모니터링 및 관찰성(Observability) 설정
- 운영 준비 상태 검증

---

## 주요 특징

| 특징 | 설명 |
| :--- | :--- |
| **적응형 인텔리전스** | 특정 요청에 가치를 더하는 단계만 실행 |
| **컨텍스트 인식** | 기존 코드베이스와 복잡성 요구사항 분석 |
| **위험 기반** | 복잡한 변경은 포괄적으로 처리하고, 단순한 변경은 효율적으로 유지 |
| **질문 중심** | 채팅이 아닌 파일 내에서 구조화된 객관식 질문 제공 |
| **항상 제어 가능** | 실행 계획을 검토하고 각 단계를 승인 |
| **확장 가능** | 핵심 워크플로우 위에 보안, 규정 준수 및 조직별 규칙 등 커스텀 규칙 레이어링 가능 |

---

## 확장 기능

AI-DLC는 핵심 워크플로우 위에 추가 규칙을 레이어링할 수 있는 확장 시스템을 지원합니다. 확장 기능은 `aws-aidlc-rule-details/extensions/` 아래에 카테고리별(예: `security/`, `testing/`)로 정리된 마크다운 파일입니다.

### 확장 기능 작동 방식

각 확장 기능은 동일한 디렉토리에 있는 두 개의 파일로 구성됩니다:

- 확장의 규칙을 포함하는 **규칙 파일** (예: `security-baseline.md`).
- 요구사항 분석 중에 사용자에게 제시되는 구조화된 객관식 질문을 포함하는 **옵트인(Opt-in) 파일** (예: `security-baseline.opt-in.md`).

워크플로우 시작 시 AI-DLC는 `extensions/` 디렉토리를 스캔하고 `*.opt-in.md` 파일만 로드합니다. 요구사항 분석 중에 각 옵트인 프롬프트를 사용자에게 제시합니다. 사용자가 동의(Opt-in)하면 해당하는 규칙 파일이 로드됩니다 (명명 규칙에 따라 `.opt-in.md`를 제거하고 `.md`를 추가하여 유도). 사용자가 거부(Opt-out)하면 규칙 파일은 로드되지 않습니다. 일치하는 `*.opt-in.md` 파일이 없는 확장 기능은 항상 강제 적용됩니다.

일단 활성화되면 확장 규칙은 차단 제약 조건이 됩니다. 각 단계에서 모델은 다음 단계로 진행하기 전에 규정 준수 여부를 확인합니다.

### 내장 확장 기능

`extensions/` 디렉토리는 다음과 같은 기능을 제공합니다 (시간이 지남에 따라 새로운 확장이 추가될 수 있음):

```text
aws-aidlc-rule-details/
└── extensions/
    ├── security/                      # 확장 카테고리
    │   └── baseline/
    │       ├── security-baseline.md          # 기본 보안 규칙
    │       └── security-baseline.opt-in.md   # 옵트인 프롬프트
    └── testing/                       # 확장 카테고리
        └── property-based/
            ├── property-based-testing.md          # 속성 기반 테스트 규칙
            └── property-based-testing.opt-in.md   # 옵트인 프롬프트
```

> [!IMPORTANT]
> 보안 확장 규칙은 AI-DLC 워크플로우 내에서 효과적인 보안 규칙을 구축하기 위한 방향성 참고 자료로 제공됩니다. 각 조직은 프로덕션 워크플로우에 배포하기 전에 자체 보안 규칙을 구축, 사용자 지정 및 철저히 테스트해야 합니다.

### 자체 확장 기능 추가

기존 카테고리를 확장하거나 완전히 새로운 카테고리를 만들 수 있습니다.

1. `extensions/` 아래에 디렉토리를 생성합니다 (예: `security/compliance/` 또는 `performance/baseline/`).
2. **규칙 파일** (예: `compliance.md`)을 추가합니다. `security-baseline.md`와 동일한 구조를 따릅니다:
   - 각 규칙을 `## Rule <PREFIX-NN>: <Title>` 형식의 제목으로 정의합니다. 여기서 접두사(PREFIX)는 짧은 카테고리 식별자이고 NN은 일련번호입니다 (예: `COMPLIANCE-01`, `COMPLIANCE-02`). 이 ID는 감사 로그 및 규정 준수 요약에서 참조되므로 로드된 모든 확장 프로그램에서 고유해야 합니다.
   - 요구사항을 설명하는 **Rule** 섹션을 포함합니다.
   - 모델이 평가해야 할 구체적인 체크리스트가 포함된 **Verification** 섹션을 포함합니다.
3. `<name>.opt-in.md` 명명 규칙을 사용하여 일치하는 **옵트인 파일** (예: `compliance.opt-in.md`)을 추가합니다. 예상되는 형식은 `security-baseline.opt-in.md`를 참조하십시오. 이 파일을 생략하면 사용자의 선택 없이 확장이 항상 강제 적용됩니다.
4. 규칙은 기본적으로 차단 방식입니다. 검증 기준이 충족되지 않으면 발견 사항이 해결될 때까지 해당 단계를 진행할 수 없습니다.

---

## 원칙(Tenets)

의사 결정의 지침이 되는 핵심 원칙입니다.

- **중복 금지**. 진실의 소스(Source of Truth)는 한 곳에 존재합니다. 특정 파일이 필요한 새로운 도구나 형식에 대한 지원을 추가하는 경우, 별도의 복사본을 유지하는 대신 소스에서 생성합니다.

- **방법론 우선**. AI-DLC는 근본적으로 도구가 아닌 방법론입니다. 사용자는 시작하기 위해 아무것도 설치할 필요가 없습니다. 다만, 사용자가 방법론을 채택하거나 확장하는 데 도움이 된다면 향후 편의 도구(스크립트, CLI)를 제공할 수 있습니다.

- **재현 가능**. 규칙은 서로 다른 모델이 유사한 결과를 생성할 수 있을 만큼 명확해야 합니다. 모델마다 다르게 동작한다는 점을 알고 있지만, 방법론은 명시적인 지침을 통해 편차를 최소화해야 합니다.

- **독립적(Agnostic)**. 이 방법론은 모든 IDE, 에이전트 또는 모델과 함께 작동합니다. 특정 도구나 벤더에 종속되지 않습니다.

- **인간 중심(Human in the loop)**. 중요한 결정에는 사용자의 명시적인 확인이 필요합니다. 에이전트가 제안하고 인간이 승인합니다.

---

## 전제 조건

지원되는 AI 코딩 보조 플랫폼/도구 중 하나가 설치되어 있어야 합니다:

| 플랫폼 | 설치 링크 |
| :--- | :--- |
| Kiro | [설치](https://kiro.dev/) |
| Kiro CLI | [설치](https://kiro.dev/cli/) |
| Amazon Q Developer IDE 플러그인 | [설치](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/q-in-IDE.html) |
| Cursor IDE | [설치](https://cursor.com/) |
| Cline VS Code 확장 프로그램 | [설치](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev) |
| Claude Code CLI | [설치](https://github.com/anthropics/claude-code) |
| GitHub Copilot | [설치](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) + [Chat](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat) |

---

## 문제 해결

### 일반적인 문제

| 문제 | 해결 방법 |
| :--- | :--- |
| 규칙이 로드되지 않음 | 플랫폼에 맞는 올바른 위치에 파일이 있는지 확인 |
| 파일 인코딩 문제 | 파일이 UTF-8로 인코딩되어 있는지 확인 |
| 세션에 규칙이 적용되지 않음 | 파일 변경 후 새 채팅 세션 시작 |
| 규칙 세부 정보가 로드되지 않음 | 하위 디렉토리가 포함된 `.aidlc-rule-details/`가 존재하는지 확인 |

### 플랫폼별 문제

#### Kiro

- Kiro CLI에서 `/context show`를 사용하여 규칙이 로드되었는지 확인
- `.kiro/steering/` 디렉토리 구조 확인
- 참고: Kiro는 `.kiro/` 디렉토리 아래에서 ( `.aidlc-rule-details/`가 아닌) `aws-aidlc-rule-details`를 사용합니다.

#### Amazon Q Developer

- `.amazonq/rules/` 디렉토리 구조 확인
- Amazon Q 채팅 규칙 패널에 규칙이 나열되어 있는지 확인
- 참고: Amazon Q는 `.amazonq/` 디렉토리 아래에서 ( `.aidlc-rule-details/`가 아닌) `aws-aidlc-rule-details`를 사용합니다.

#### Cursor

- "Apply Intelligently"의 경우 frontmatter에 설명(description)이 정의되어 있는지 확인
- **Cursor Settings → Rules**에서 규칙이 활성화되어 있는지 확인
- 규칙이 너무 크면 (500행 초과) 여러 개의 집중된 규칙으로 분할

#### Cline

- 채팅 입력 필드 아래의 Rules 팝오버 확인
- 팝오버 UI를 사용하여 필요에 따라 규칙 파일을 켜거나 끔

#### Claude Code

- `/config` 명령을 사용하여 현재 구성 확인
- "What instructions are currently active in this project?"라고 질문

#### GitHub Copilot

- **Configure Chat** (톱니바퀴 아이콘) > **Chat Instructions**를 선택하여 지침이 로드되었는지 확인
- 채팅 입력창에 `/instructions`를 입력하여 활성화된 지침 파일 확인
- 워크스페이스 루트에 `.github/copilot-instructions.md`가 존재하는지 확인

### Windows의 파일 경로 문제

- 마크다운 파일 내의 파일 경로에는 슬래시(`/`)를 사용하십시오.
- 백슬래시(`\`)가 포함된 Windows 경로는 올바르게 작동하지 않을 수 있습니다.

---

## 버전 관리 권장 사항

**저장소에 커밋:**

```gitignore
# 아래 파일들은 버전 관리가 되어야 합니다.
CLAUDE.md
AGENTS.md
.amazonq/rules/
.amazonq/aws-aidlc-rule-details/
.kiro/steering/
.kiro/aws-aidlc-rule-details/
.cursor/rules/
.clinerules/
.github/copilot-instructions.md
.aidlc-rule-details/
```

**선택 사항 - `.gitignore`에 추가 (필요한 경우):**

```gitignore
# 로컬 전용 설정
.claude/settings.local.json
```

---

## 생성된 aidlc-docs/ 참조

AI-DLC 워크플로우에 의해 생성된 모든 문서 산출물에 대한 완전한 참조는 [docs/GENERATED_DOCS_REFERENCE.md](docs/GENERATED_DOCS_REFERENCE.md)를 참조하십시오.

---

## 실험적 기능: AI 보조 설정 (릴리스 다운로드)

> 파일을 수동으로 복사하는 대신 AI 에이전트가 설정을 처리하도록 하십시오. 이는 실험적인 워크플로우이며 현재 Kiro, Claude Code, Cursor, Antigravity에서 검증되었습니다.
>
> **참고:** 이 접근 방식은 에이전트가 셸(Shell) 액세스 권한을 가지고 있어야 합니다 (예: Kiro, Claude Code, Cline). 셸 액세스가 없는 에이전트의 경우 위의 [일반 사항](#일반-사항) 설정을 따르십시오.

AI 에이전트에 다음 프롬프트를 붙여넣으십시오:

```text
Set up AI-DLC in this project by doing the following:

1. Download the latest AI-DLC release:
   - Use the GitHub API to find the latest release asset URL:
     curl -sL https://api.github.com/repos/awslabs/aidlc-workflows/releases/latest \
       | grep -o '"browser_download_url": *"[^"]*"' \
       | head -1 \
       | cut -d'"' -f4
   - Download the zip from that URL to /tmp/aidlc-rules.zip
   - Extract it: unzip -o /tmp/aidlc-rules.zip -d /tmp/aidlc-release
   - Copy the aidlc-rules/ folder from the extracted contents into .aidlc at the project root
   - Clean up: rm -rf /tmp/aidlc-rules.zip /tmp/aidlc-release

2. Create the appropriate rules/steering file for your IDE using the options below.
   Pick the one that matches the agent you are running in:

   - Kiro IDE or Kiro CLI     → create `.kiro/steering/ai-dlc.md`
   - Amazon Q Developer       → create `.amazonq/rules/ai-dlc.md`
   - Antigravity              → create `.agent/rules/ai-dlc.md`
   - Cursor                   → create `.cursor/rules/ai-dlc.mdc` with frontmatter:
                                  ---
                                  description: "AI-DLC workflow"
                                  alwaysApply: true
                                  ---
   - Cline                    → create `.clinerules/ai-dlc.md`
   - Claude Code              → create `CLAUDE.md`
   - GitHub Copilot           → create `.github/copilot-instructions.md`
   - Any other agent          → create `AGENTS.md`

3. The file content should be:
   When the user invokes AI-DLC, read and follow
   `.aidlc/aidlc-rules/aws-aidlc-rules/core-workflow.md` to start the workflow.

4. Add `.aidlc` to `.gitignore` unless I explicitly ask you not to.

5. Confirm what file you created and that `.aidlc` is gitignored.
```

에이전트가 최신 릴리스를 다운로드하고, 사용 중인 IDE에 맞는 올바른 설정 파일을 생성하며, `.aidlc` 디렉토리를 자동으로 gitignore에 추가합니다.

**AI-DLC 업데이트** — 위의 프롬프트를 다시 실행하십시오. 에이전트가 최신 릴리스를 다운로드하고 기존 `.aidlc/` 폴더를 덮어씁니다.

---

## 추가 리소스

<!-- TODO: Replace this Amplify URL with a permanent/stable URL when available -->
| 리소스 | 링크 |
| :--- | :--- |
| AI-DLC 방법론 정의서 | [논문](https://prod.d13rzhkk8cj2z0.amplifyapp.com/) |
| AI-DLC 방법론 블로그 | [AWS 블로그](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/) |
| AI-DLC 오픈 소스 출시 블로그 | [AWS 블로그](https://aws.amazon.com/blogs/devops/open-sourcing-adaptive-workflows-for-ai-driven-development-life-cycle-ai-dlc/) |
| AI-DLC 예제 워크스루 블로그 | [AWS 블로그](https://aws.amazon.com/blogs/devops/building-with-ai-dlc-using-amazon-q-developer/) |
| Amazon Q Developer 문서 | [문서](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/q-in-IDE.html) |
| Kiro CLI 문서 | [문서](https://kiro.dev/docs/cli/steering/) |
| Cursor 규칙 문서 | [문서](https://cursor.com/docs/context/rules) |
| Claude Code 문서 | [GitHub](https://github.com/anthropics/claude-code) |
| GitHub Copilot 문서 | [문서](https://docs.github.com/en/copilot) |
| AI-DLC 작업하기 (상호작용 패턴 및 팁) | [docs/WORKING-WITH-AIDLC.md](docs/WORKING-WITH-AIDLC.md) |
| 기여 가이드라인 | [CONTRIBUTING.md](CONTRIBUTING.md) |
| 행동 강령 | [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) |

---

## 기여하기

자세한 내용은 [CONTRIBUTING](CONTRIBUTING.md#보안-문제-알림)을 참조하십시오.

## 라이선스

이 라이브러리는 MIT-0 라이선스에 따라 라이선스가 부여됩니다. [LICENSE](LICENSE) 파일을 참조하십시오.
