# 기여 가이드라인 (Contributing Guidelines)

AI-DLC에 관심을 가져주셔서 감사합니다. 버그 보고, 새로운 규칙 제안, 오류 수정 또는 문서 개선 등 커뮤니티의 모든 피드백과 기여를 소중하게 생각합니다.

이슈 또는 풀 리퀘스트(Pull Request)를 제출하기 전에 이 문서를 자세히 읽어보시기 바랍니다.

## 원칙 (Tenets)

기여하기 전에 우리의 [원칙](README.md#원칙tenet)을 숙지하시기 바랍니다.

## 기여 규칙

AI-DLC 규칙은 `aidlc-rules/aws-aidlc-rule-details/`에 위치합니다. 기여 시 다음 사항을 준수하십시오:

- **재현 가능해야 함**: 변경 사항은 테스트 케이스나 일련의 단계를 통해 일관되게 재현 가능해야 합니다.
- **단일 진실 공급원 (Single Source of Truth)**: 내용을 중복해서 작성하지 마십시오. 여러 단계에 적용되는 지침인 경우 `common/`에 작성하고 이를 참조하십시오.
- **독립성 유지 (Keep it agnostic)**: 핵심 방법론은 특정 IDE, 에이전트 또는 모델을 가정해서는 안 됩니다. 도구별 파일은 소스에서 생성됩니다.

### 디렉토리 구조 — 이름 변경 및 이동 금지

`aidlc-rules/` 아래의 `aws-aidlc-rules/` 및 `aws-aidlc-rule-details/` 폴더 이름은 공개 계약의 일부입니다. 워크숍, 테스트 및 `core-workflow.md`의 경로 해석 로직이 모두 이 정확한 이름에 의존합니다. 이 폴더들을 평탄화하거나, 이름을 바꾸거나, 재구성하지 마십시오.

```text
aidlc-rules/
├── aws-aidlc-rules/            # 핵심 워크플로우 진입점
│   └── core-workflow.md
└── aws-aidlc-rule-details/     # 워크플로우에서 참조하는 세부 규칙
    ├── common/
    ├── inception/
    ├── construction/
    ├── extensions/
    └── operations/
```

### 규칙 구조

규칙은 단계별로 구성됩니다:

- `common/` - 모든 단계에서 공유되는 지침
- `inception/` - 계획 및 아키텍처 규칙
- `construction/` - 설계 및 구현 규칙
- `operations/` - 배포 및 모니터링 규칙
- `extensions/` - 선택적인 횡단 제약 규칙

### 변경 사항 테스트

제출하기 전에 최소 하나 이상의 지원 플랫폼(Amazon Q Developer, Kiro 또는 기타 도구)에서 규칙 변경 사항을 테스트하십시오. PR에 테스트한 내용을 설명하십시오.

설치 지침을 추가하거나 업데이트하는 경우 Mac, Windows CMD 및 Windows PowerShell에서 테스트했는지 확인하십시오.

## 버그 보고/기능 요청

버그를 보고하거나 기능을 제안하려면 GitHub 이슈(Issues)를 사용하십시오. 제출하기 전에 중복을 피하기 위해 기존 이슈를 확인하십시오.

포함할 내용:

- 영향을 받는 규칙 또는 단계
- 예상되는 동작 vs 실제 동작
- 테스트에 사용한 플랫폼/모델

## 풀 리퀘스트(PR)를 통한 기여

### 이슈부터 시작하기

PR을 작업하기 전에 이슈를 먼저 생성하는 것을 권장합니다. 이는 저희와 커뮤니티가 귀하의 의도를 이해하고, 접근 방식을 논의하며, 코드를 작성하기 전에 범위에 대해 합의하는 데 도움이 됩니다. 오타 수정이나 린트(Lint) 수정과 같은 작은 수정의 경우 바로 PR을 보내셔도 됩니다.

### AI 생성 기여

AI 코딩 에이전트가 생성한 PR도 환영하며 동일한 프로세스를 따릅니다. 이슈부터 시작하여 범위를 맞추고 품질 기준을 충족하십시오.

### PR 제출하기

1. 최신 `main` 브랜치를 기준으로 작업하십시오.
2. 기존의 열려 있거나 최근에 머지된 PR을 확인하십시오.
3. 저장소를 포크(Fork)하십시오.
4. 변경 사항을 만드십시오 (집중된 변경 유지).
5. [Conventional Commits](https://www.conventionalcommits.org/)를 따라 명확한 커밋 메시지를 사용하십시오 (예: `feat:`, `fix:`, `docs:`).
6. PR을 제출하고 피드백에 응답하십시오.

### PR 종결

저희는 모든 PR을 검토하며 기여가 반영될 수 있도록 돕고자 합니다. 프로젝트 품질을 유지하기 위해 범위를 벗어나거나 이 가이드라인을 따르지 않는 PR은 닫힐 수 있습니다. 이 경우 언제든지 이슈를 열고 다시 시도해 주십시오.

## 행동 강령 (Code of Conduct)

이 프로젝트는 [Amazon 오픈 소스 행동 강령](https://aws.github.io/code-of-conduct)을 채택했습니다.

자세한 내용은 [행동 강령 FAQ](https://aws.github.io/code-of-conduct-faq)를 참조하거나 <opensource-codeofconduct@amazon.com>으로 문의하십시오.

## 보안 문제 알림

잠재적인 보안 문제를 발견한 경우, [취약성 보고 페이지](http://aws.amazon.com/security/vulnerability-reporting/)를 통해 AWS/Amazon 보안 팀에 알리십시오. 공개 GitHub 이슈를 생성하지 마십시오.

## 라이선스

프로젝트 라이선스는 [LICENSE](LICENSE) 파일을 참조하십시오. 귀하의 기여에 대한 라이선스 확인을 요청할 것입니다.
