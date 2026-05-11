# 변경 이력 (Changelog)

이 프로젝트의 모든 주목할 만한 변경 사항은 이 파일에 기록됩니다.

## [0.1.8] - 2026-04-20

### 버그 수정 (Bug Fixes)

- #172 머지 과정에서 누락된 PR 헤드 브랜치 감지 기능 복구 (#173)
- tag-on-merge 워크플로우의 태그 생성 프로세스 수정 (#174)
- CodeBuild 액션 버전 업데이트 및 트리거 추가 (#175)
- 포크(Fork)된 저장소의 CodeBuild 실행 건너뛰기 (#178)
- 확장 프로그램 옵트인 프롬프트를 사용자의 대화 언어로 표시 (#177)
- README 소규모 업데이트 (#192)

### CI/CD

- 마크다운 린트(markdownlint) 인프라 추가 (#159)

### 주요 기능 (Features)

- PR 댓글로 트렌드 보고서 요약 게시 (#172)
- 보안 스캐너 워크플로우 추가 (#161)
- 에이전트 기반 설정 도입 — 수동 단계 제거 (#109)

### 기타 (Miscellaneous)

- /scripts/aidlc-evaluator의 cryptography 버전 업그레이드 (#179)
- /scripts/aidlc-evaluator의 pytest 버전 업그레이드 (#184)
- /scripts/aidlc-evaluator의 pillow 버전 업그레이드 (#183)
- 워크플로우의 CodeQL 액션 버전 수정 (#191)
- /scripts/aidlc-evaluator의 python-multipart 버전 업그레이드 (#186)

## [0.1.7] - 2026-04-02

### 버그 수정 (Bug Fixes)

- 필수 환경 변수인 github 토큰 추가 (#137)
- 보안 확장 프로그램 면책 조항 추가 (#134)
- 릴리스 워크플로우의 오류 처리 및 PR 생성 리팩토링 (#140)
- 릴리스 워크플로우에 대한 PR #140 리뷰 피드백 반영 (#141)
- CodeBuild 워크플로우 산출물의 보존 기간 제한 제거 (#149)
- 읽기 전용 GITHUB_TOKEN을 사용하는 포크 PR에 대한 PR 댓글 단계 건너뛰기 (#154)
- 레이블 알림 댓글 삭제를 위한 GitHub API 경로 수정 (#157)
- report-bundle CodeBuild 보조 산출물 제거 및 --local-run-dir 지원 추가 (#162)
- rules-ref에 머지 참조 대신 PR 헤드 브랜치 사용 (#168)
- CodeBuild 트리거를 위해 릴리스 PR에 aidlc-rules/VERSION 작성 (#169)

### 문서 (Documentation)

- 로컬에서 CodeBuild를 실행하기 위한 개발자 가이드 추가 (#94)
- working-with-aidlc 상호작용 가이드 및 입력 작성 문서 추가 (#121)
- 포괄적인 문서 검토 및 보완 (#113)

### 주요 기능 (Features)

- 코드 오너(Code Owners) 추가 (#112)
- 드래프트 릴리스 시 빌드 산출물을 포함하는 변경 이력 우선 릴리스 흐름 도입 (#125)
- AIDLC 평가 및 보고 프레임워크 추가 (#115)
- 풀 리퀘스트(PR) 린팅 조건 업데이트 (#131)
- 크로스 릴리스 트렌드 보고 패키지 추가 (#136)
- 현재 평가자 CLI와 CodeBuild 워크플로우 정렬 및 트렌드 보고 파이프라인 추가 (#147)
- 'codebuild' 레이블 및 aidlc-rules 경로에 따른 CodeBuild 게이트 설정 (#150)
- aidlc-rules/를 수정하는 PR에 codebuild 레이블 자동 지정 (#158)

### 기타 (Miscellaneous)

- /scripts/aidlc-evaluator의 pyjwt 버전 업그레이드 (#129)
- /scripts/aidlc-evaluator의 pillow 버전 업그레이드 (#130)
- /scripts/aidlc-evaluator의 requests 버전 업그레이드 (#146)
- /scripts/aidlc-evaluator의 cryptography 버전 업그레이드 (#148)
- /scripts/aidlc-evaluator의 pygments 버전 업그레이드 (#151)
- /scripts/aidlc-evaluator의 aiohttp 버전 업그레이드 (#163)

## [0.1.6] - 2026-03-05

### 버그 수정 (Bug Fixes)

- CodeBuild 캐시 및 다운로드 수정 (#93)
- error-handling.md의 복사-붙여넣기 오류 수정 (#96)

### 주요 기능 (Features)

- CodeBuild 워크플로우 추가 (#92)

### 기타 (Miscellaneous)

- GitHub 이슈용 템플릿 추가 (#97)

## [0.1.4] - 2026-02-24

### 버그 수정 (Bug Fixes)

- GitHub Copilot 지침 및 Kiro CLI 규칙 세부 정보 경로 확인 로직 수정 (#82, #84) (#87)

## [0.1.3] - 2026-02-11

### 버그 수정 (Bug Fixes)

- 감사(Audit) 타임스탬프에 실제 시스템 시간 사용 요구 (#56)

### 문서 (Documentation)

- ZIP 다운로드 위치 명확화 및 참고 사항 통합 (#70)

## [0.1.2] - 2026-02-08

### 버그 수정 (Bug Fixes)

- core-workflow.md 오타 수정
- 규칙 이름 변경 및 Critical Rules 섹션 하단으로 이동

### 문서 (Documentation)

- GitHub 릴리스로 사용자를 안내하도록 README 업데이트 (#61)
- Windows CMD 설정 지침 및 ZIP 참고 사항 추가 (#68)

### 주요 기능 (Features)

- 테스트 자동화 친화적인 코드 생성 규칙 추가
- 구축(Construction) 단계에 프론트엔드 디자인 범위 추가

## [0.1.1] - 2026-01-22

### 주요 기능 (Features)

- Claude, OpenCode 등 IDE와 함께 작동하기 위한 AIDLC 기술(Skill) 추가
- leo 파일 추가

### 기타 (Miscellaneous)

- 잘못된 파일 제거
- 잘못된 파일 제거

## [0.1.0] - 2026-01-22

### 주요 기능 (Features)

- Kiro CLI 지원 및 멀티 플랫폼 아키텍처 추가
