# 세션 연속성 템플릿 (Session Continuity Templates)

## 복귀 환영 프롬프트 템플릿
사용자가 기존 AI-DLC 프로젝트 작업을 계속하기 위해 돌아왔을 때 이 프롬프트를 제시합니다.

```markdown
**다시 오신 것을 환영합니다! 진행 중인 기존 AI-DLC 프로젝트가 확인되었습니다.**

aidlc-state.md에 기반한 현재 상태는 다음과 같습니다:
- **프로젝트**: [project-name]
- **현재 Phase**: [INCEPTION/CONSTRUCTION/OPERATIONS]
- **현재 Stage**: [단계명]
- **마지막 완료**: [마지막으로 완료된 단계]
- **다음 단계**: [작업할 다음 단계]

**오늘은 어떤 작업을 진행하시겠습니까?**

A) 이어서 계속하기 ([다음 단계 설명])
B) 이전 단계 검토하기 ([사용 가능한 단계 표시])

[Answer]: 
```

## 필수: 세션 연속성 지침
1. **기존 프로젝트 탐지 시 항상 aidlc-state.md를 먼저 읽으십시오.**
2. **워크플로우 파일에서 현재 상태를 파싱**하여 프롬프트를 구성하십시오.
3. **필수: 이전 단계 산출물 로드** - 단계를 재개하기 전에 이전 단계의 모든 관련 산출물을 자동으로 읽으십시오.
   - **Reverse Engineering**: architecture.md, code-structure.md, api-documentation.md 읽기
   - **Requirements Analysis**: requirements.md, requirement-verification-questions.md 읽기
   - **User Stories**: stories.md, personas.md, story-generation-plan.md 읽기
   - **Application Design**: 애플리케이션 설계 산출물(components.md, component-methods.md, services.md) 읽기
   - **Design (Units)**: unit-of-work.md, unit-of-work-dependency.md, unit-of-work-story-map.md 읽기
   - **Per-Unit Design**: functional-design.md, nfr-requirements.md, nfr-design.md, infrastructure-design.md 읽기
   - **Code Stages**: 모든 코드 파일, 계획서 및 모든 이전 산출물 읽기
4. **단계별 스마트 컨텍스트 로딩**:
   - **초기 단계 (Workspace Detection, Reverse Engineering)**: 작업 공간 분석 로드
   - **Requirements/Stories**: 역공학 + 요구사항 산출물 로드
   - **Design Stages**: 요구사항 + 스토리 + 아키텍처 + 설계 산출물 로드
   - **Code Stages**: 모든 산출물 + 기존 코드 파일 로드
5. **아키텍처 선택 및 현재 단계에 따라 옵션을 조정**하십시오.
6. **일반적인 설명 대신 구체적인 다음 단계**를 보여주십시오.
7. **연속성 프롬프트를 타임스탬프와 함께 audit.md에 기록**하십시오.
8. **컨텍스트 요약**: 산출물을 로드한 후, 사용자에게 인지할 수 있도록 로드된 항목에 대한 간단한 요약을 제공하십시오.
9. **질문하기**: 명확화 질문이나 사용자 피드백 질문은 항상 .md 파일에 작성하십시오. 채팅 세션 도중 인라인으로 객관식 질문을 하지 마십시오.

## 오류 처리
세션 재개 중 산출물이 누락되거나 손상된 경우, 복구 절차에 대한 지침은 [error-handling.md](error-handling.md)를 참조하십시오.
