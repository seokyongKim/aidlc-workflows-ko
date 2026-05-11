# 생성된 aidlc-docs/ 참조 (Generated aidlc-docs/ Reference)

AI-DLC 워크플로우를 실행하면 모든 문서 산출물(Artifacts)이 워크스페이스 루트의 `aidlc-docs/` 디렉토리에 생성됩니다. 생성되는 구체적인 파일은 프로젝트 유형(신규 구축(Greenfield) vs 기존 환경(Brownfield)), 복잡성, 워크플로우가 실행하거나 건너뛰는 단계에 따라 달라집니다.

아래는 모든 단계와 스테이지에서 생성 가능한 모든 파일을 포함하는 구조입니다. 조건부 파일에는 표시되는 시점을 나타내는 참고 사항이 포함되어 있습니다.

```text
aidlc-docs/
├── aidlc-state.md                                          # 워크플로우 상태 추적기 — 프로젝트 정보, 단계별 진행 상황, 현재 상태
├── audit.md                                                # 전체 감사 기록 — 모든 사용자 입력, AI 응답 및 타임스탬프가 포함된 승인 기록
│
├── inception/                                              # 🔵 INCEPTION 단계 — 무엇(WHAT)을 구축하고 왜(WHY) 구축하는지 결정
│   ├── plans/
│   │   ├── execution-plan.md                               # 워크플로우 시각화 및 단계 실행 결정 (항상 생성됨)
│   │   ├── story-generation-plan.md                        # 사용자 스토리 개발 방법론 및 질문 (사용자 스토리 단계 실행 시)
│   │   ├── user-stories-assessment.md                      # 사용자 스토리가 가치를 더하는지에 대한 평가 (사용자 스토리 단계 실행 시)
│   │   ├── application-design-plan.md                      # 컴포넌트 및 서비스 설계 계획과 질문 (애플리케이션 설계 단계 실행 시)
│   │   └── unit-of-work-plan.md                            # 시스템 분해 계획과 질문 (작업 단위 생성 단계 실행 시)
│   │
│   ├── reverse-engineering/                                # 기존 코드베이스가 감지된 브라운필드(Brownfield) 프로젝트에서만 생성됨
│   │   ├── business-overview.md                            # 비즈니스 컨텍스트, 트랜잭션 및 용어 사전
│   │   ├── architecture.md                                 # 시스템 아키텍처 다이어그램, 컴포넌트 설명, 데이터 흐름
│   │   ├── code-structure.md                               # 빌드 시스템, 주요 클래스/모듈, 디자인 패턴, 파일 인벤토리
│   │   ├── api-documentation.md                            # REST API, 내부 API 및 데이터 모델
│   │   ├── component-inventory.md                          # 유형별 모든 패키지 인벤토리 (애플리케이션, 인프라, 공유, 테스트)
│   │   ├── technology-stack.md                             # 언어, 프레임워크, 인프라, 빌드 도구, 테스트 도구
│   │   ├── dependencies.md                                 # 내부 및 외부 종속성 그래프 및 관계
│   │   ├── code-quality-assessment.md                      # 테스트 커버리지, 코드 품질 지표, 기술 부채, 패턴
│   │   └── reverse-engineering-timestamp.md                # 분석 메타데이터 및 산출물 체크리스트
│   │
│   ├── requirements/
│   │   ├── requirements.md                                 # 의도 분석이 포함된 기능 및 비기능 요구사항 (항상 생성됨)
│   │   └── requirement-verification-questions.md           # 사용자 입력을 위한 [Answer]: 태그가 포함된 확인 질문 (항상 생성됨)
│   │
│   ├── user-stories/                                       # 사용자 스토리(User Stories) 단계 실행 시에만 생성됨
│   │   ├── stories.md                                      # INVEST 기준을 따르는 사용자 스토리 및 수락 기준
│   │   └── personas.md                                     # 사용자 아키타입, 특성 및 페르소나-스토리 매핑
│   │
│   └── application-design/                                 # 애플리케이션 설계 및/또는 작업 단위 생성 단계 실행 시 생성됨
│       ├── application-design.md                           # 통합 설계 문서 (애플리케이션 설계 단계 실행 시)
│       ├── components.md                                   # 컴포넌트 정의, 책임 및 인터페이스
│       ├── component-methods.md                            # 메서드 시그니처, 목적, 입력/출력 유형
│       ├── services.md                                     # 서비스 정의, 책임 및 오케스트레이션 패턴
│       ├── component-dependency.md                         # 컴포넌트 간 종속성 매트릭스 및 통신 패턴
│       ├── unit-of-work.md                                 # 작업 단위(Unit) 정의 및 책임 (작업 단위 생성 단계 실행 시)
│       ├── unit-of-work-dependency.md                      # 작업 단위 간 종속성 매트릭스 (작업 단위 생성 단계 실행 시)
│       └── unit-of-work-story-map.md                       # 사용자 스토리와 작업 단위 간의 매핑 (작업 단위 생성 단계 실행 시)
│
├── construction/                                           # 🟢 CONSTRUCTION 단계 — 어떻게(HOW) 구축할지 결정
│   ├── plans/
│   │   ├── {unit-name}-functional-design-plan.md           # 비즈니스 로직 설계 계획 및 질문 (작업 단위별, 기능 설계 실행 시)
│   │   ├── {unit-name}-nfr-requirements-plan.md            # NFR 평가 계획 및 질문 (작업 단위별, NFR 요구사항 실행 시)
│   │   ├── {unit-name}-nfr-design-plan.md                  # NFR 디자인 패턴 계획 및 질문 (작업 단위별, NFR 설계 실행 시)
│   │   ├── {unit-name}-infrastructure-design-plan.md       # 인프라 매핑 계획 및 질문 (작업 단위별, 인프라 설계 실행 시)
│   │   └── {unit-name}-code-generation-plan.md             # 체크박스가 포함된 세부 코드 생성 단계 (작업 단위별, 항상 생성됨)
│   │
│   ├── {unit-name}/                                        # 작업 단위별 산출물 — 작업 단위당 하나의 디렉토리
│   │   ├── functional-design/                              # 이 작업 단위에 대해 기능 설계(Functional Design) 실행 시에만 생성됨
│   │   │   ├── business-logic-model.md                     # 세부 비즈니스 로직 및 알고리즘
│   │   │   ├── business-rules.md                           # 비즈니스 규칙, 검증 로직 및 제약 조건
│   │   │   ├── domain-entities.md                          # 엔티티 및 관계를 포함한 도메인 모델
│   │   │   └── frontend-components.md                      # UI 컴포넌트 계층, Props, 상태, 상호작용 (프론트엔드 작업 단위인 경우)
│   │   │
│   │   ├── nfr-requirements/                               # 이 작업 단위에 대해 NFR 요구사항 실행 시에만 생성됨
│   │   │   ├── nfr-requirements.md                         # 확장성, 성능, 가용성, 보안 요구사항
│   │   │   └── tech-stack-decisions.md                     # 기술 선택 및 근거
│   │   │
│   │   ├── nfr-design/                                     # 이 작업 단위에 대해 NFR 설계 실행 시에만 생성됨
│   │   │   ├── nfr-design-patterns.md                      # 회복력, 확장성, 성능 및 보안 패턴
│   │   │   └── logical-components.md                       # 논리적 인프라 컴포넌트 (큐, 캐시 등)
│   │   │
│   │   ├── infrastructure-design/                          # 이 작업 단위에 대해 인프라 설계 실행 시에만 생성됨
│   │   │   ├── infrastructure-design.md                    # 클라우드 서비스 매핑 및 인프라 컴포넌트
│   │   │   └── deployment-architecture.md                  # 배포 모델, 네트워킹, 확장 구성
│   │   │
│   │   └── code/                                           # 생성된 코드의 마크다운 요약 (작업 단위별 항상 생성됨)
│   │       └── *.md                                        # 코드 생성 요약 (실제 코드는 워크스페이스 루트로 이동)
│   │
│   ├── shared-infrastructure.md                            # 작업 단위 간 공유되는 인프라 (해당하는 경우)
│   │
│   └── build-and-test/                                     # 모든 작업 단위의 코드 생성이 완료된 후 항상 생성됨
│       ├── build-instructions.md                           # 전제 조건, 빌드 단계, 문제 해결
│       ├── unit-test-instructions.md                       # 단위 테스트 실행 명령 및 예상 결과
│       ├── integration-test-instructions.md                # 통합 테스트 시나리오, 설정 및 실행
│       ├── performance-test-instructions.md                # 부하/스트레스 테스트 구성 및 실행 (성능 NFR이 존재하는 경우)
│       ├── contract-test-instructions.md                   # 서비스 간 API 계약 검증 (마이크로서비스인 경우)
│       ├── security-test-instructions.md                   # 취약점 스캔 및 보안 테스트 (보안 NFR이 존재하는 경우)
│       ├── e2e-test-instructions.md                        # 엔드 투 엔드 사용자 워크플로우 테스트 (해당하는 경우)
│       └── build-and-test-summary.md                       # 전반적인 빌드 상태, 테스트 결과 및 준비 상태 평가
│
└── operations/                                             # 🟡 OPERATIONS 단계 — 향후 확장을 위한 플레이스홀더
```

## 참고 사항 (Notes)

- `{unit-name}`은 실제 작업 단위 이름(예: `api-service`, `frontend-app`, `data-processor`)으로 대체됩니다. 단일 작업 단위 프로젝트의 경우 일반적으로 `construction/` 아래에 하나의 유닛 디렉토리가 있습니다.
- 단순한 단일 작업 단위 프로젝트의 경우, 모델이 명명 규칙을 단순화할 수 있습니다. 예를 들어 `construction/plans/{unit-name}-code-generation-plan.md` 대신 `construction/plans/code-generation-plan.md`를 사용하거나, 개별 컴포넌트 파일 없이 `application-design.md`를 하나의 통합 파일로 배치할 수 있습니다.
- `build-and-test/` 디렉토리에는 항상 `build-and-test-summary.md`가 포함됩니다. 개별 지침 파일(`build-instructions.md`, `unit-test-instructions.md`, `integration-test-instructions.md` 등)은 프로젝트 복잡성과 테스트 요구사항에 따라 생성됩니다.
- `inception/plans/` 및 `construction/plans/`의 계획 파일에는 사용자가 입력을 제공하는 `[Answer]:` 태그와 실행 진행 상황을 추적하는 `[ ]`/`[x]` 체크박스가 포함되어 있습니다.
- 애플리케이션 코드는 결코 `aidlc-docs/` 안에 배치되지 않으며, 워크스페이스 루트로 이동합니다. 여기에는 마크다운 문서만 저장됩니다.
- `audit.md` 파일은 추가 전용(Append-only)이며 ISO 8601 타임스탬프와 함께 모든 상호작용을 캡처합니다.
- `aidlc-state.md` 파일은 어떤 단계가 완료되었는지, 건너뛰었는지 또는 진행 중인지와 확장 기능 구성을 추적합니다.
