# AI-DLC 적응형 워크플로우 개요 (AI-DLC Adaptive Workflow Overview)

**목적**: 전체 워크플로우 구조를 이해하기 위한 AI 모델 및 개발자용 기술 참조 문서입니다.

**참고**: 유사한 내용이 welcome-message.md (사용자 환영 메시지) 및 README.md (문서)에도 존재합니다. 이러한 중복은 의도된 것입니다 - 각 파일은 서로 다른 목적을 수행합니다.
- **이 파일**: AI 모델의 컨텍스트 로딩을 위한 Mermaid 다이어그램을 포함한 상세 기술 참조
- **welcome-message.md**: ASCII 다이어그램을 포함한 사용자용 환영 메시지
- **README.md**: 리포지토리를 위한 사람이 읽기 좋은 문서

## 3단계 생명주기 (The Three-Phase Lifecycle):
• **INCEPTION PHASE (도입기)**: 계획 및 아키텍처 (작업 공간 탐지 + 조건부 단계 + 워크플로우 계획)
• **CONSTRUCTION PHASE (구축기)**: 설계, 구현, 빌드 및 테스트 (단위별 설계 + 코드 생성 + 빌드 및 테스트)
• **OPERATIONS PHASE (운영기)**: 향후 배포 및 모니터링 워크플로우를 위한 자리 표시자

## 적응형 워크플로우 (The Adaptive Workflow):
• **Workspace Detection** (항상 실행) → **Reverse Engineering** (기존 프로젝트만) → **Requirements Analysis** (항상 실행, 적응형 깊이) → **Conditional Phases** (필요시) → **Workflow Planning** (항상 실행) → **Code Generation** (항상 실행, 단위별) → **Build and Test** (항상 실행)

## 동작 방식:
• **AI가 분석**: 사용자의 요청, 작업 공간 및 복잡성을 분석하여 필요한 단계를 결정합니다.
• **항상 실행되는 단계**: Workspace Detection, Requirements Analysis (적응형 깊이), Workflow Planning, Code Generation (단위별), Build and Test
• **그 외 모든 단계는 조건부**: Reverse Engineering, User Stories, Application Design, Units Generation, 단위별 설계 단계 (Functional Design, NFR Requirements, NFR Design, Infrastructure Design)
• **고정된 순서 없음**: 각 특정 작업에 적합한 순서대로 단계가 실행됩니다.

## 팀의 역할:
• **질문에 답변**: 전용 질문 파일에서 [Answer]: 태그와 함께 선택지(A, B, C, D, E)를 사용하여 답변하십시오.
• **E 옵션 활용**: 제공된 옵션이 맞지 않는 경우 "Other"를 선택하고 직접 설명을 작성할 수 있습니다.
• **팀으로 협업**: 다음 단계로 진행하기 전에 각 단계를 검토하고 승인하십시오.
• **공동 결정**: 필요할 때 아키텍처 접근 방식을 집단적으로 결정하십시오.
• **중요**: 이것은 팀의 노력입니다 - 각 단계에서 관련 이해관계자를 참여시키십시오.

## AI-DLC 3단계 워크플로우:

```mermaid
flowchart TD
    Start(["사용자 요청"])
    
    subgraph INCEPTION["🔵 INCEPTION PHASE (도입기)"]
        WD["Workspace Detection<br/><b>항상 실행</b>"]
        RE["Reverse Engineering<br/><b>조건부</b>"]
        RA["Requirements Analysis<br/><b>항상 실행</b>"]
        Stories["User Stories<br/><b>조건부</b>"]
        WP["Workflow Planning<br/><b>항상 실행</b>"]
        AppDesign["Application Design<br/><b>조건부</b>"]
        UnitsG["Units Generation<br/><b>조건부</b>"]
    end
    
    subgraph CONSTRUCTION["🟢 CONSTRUCTION PHASE (구축기)"]
        FD["Functional Design<br/><b>조건부</b>"]
        NFRA["NFR Requirements<br/><b>조건부</b>"]
        NFRD["NFR Design<br/><b>조건부</b>"]
        ID["Infrastructure Design<br/><b>조건부</b>"]
        CG["Code Generation<br/><b>항상 실행</b>"]
        BT["Build and Test<br/><b>항상 실행</b>"]
    end
    
    subgraph OPERATIONS["🟡 OPERATIONS PHASE (운영기)"]
        OPS["Operations<br/><b>자리 표시자</b>"]
    end
    
    Start --> WD
    WD -.-> RE
    WD --> RA
    RE --> RA
    
    RA -.-> Stories
    RA --> WP
    Stories --> WP
    
    WP -.-> AppDesign
    WP -.-> UnitsG
    AppDesign -.-> UnitsG
    UnitsG --> FD
    FD -.-> NFRA
    NFRA -.-> NFRD
    NFRD -.-> ID
    
    WP --> CG
    FD --> CG
    NFRA --> CG
    NFRD --> CG
    ID --> CG
    CG -.->|다음 단위| FD
    CG --> BT
    BT -.-> OPS
    BT --> End(["완료"])
    
    style WD fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RA fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style WP fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff

    style CG fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style BT fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style OPS fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style RE fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style Stories fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style AppDesign fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000

    style UnitsG fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style FD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRA fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style ID fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style INCEPTION fill:#BBDEFB,stroke:#1565C0,stroke-width:3px, color:#000
    style CONSTRUCTION fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px, color:#000
    style OPERATIONS fill:#FFF59D,stroke:#F57F17,stroke-width:3px, color:#000
    style Start fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style End fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    
    linkStyle default stroke:#333,stroke-width:2px
```

**단계별 설명:**

**🔵 INCEPTION PHASE (도입기)** - 계획 및 아키텍처
- Workspace Detection: 작업 공간 상태 및 프로젝트 유형 분석 (항상 실행)
- Reverse Engineering: 기존 코드베이스 분석 (조건부 - 기존 프로젝트만)
- Requirements Analysis: 요구사항 수집 및 검증 (항상 실행 - 적응형 깊이)
- User Stories: 사용자 스토리 및 페르소나 생성 (조건부)
- Workflow Planning: 실행 계획 수립 (항상 실행)
- Application Design: 상위 수준의 컴포넌트 식별 및 서비스 레이어 설계 (조건부)
- Units Generation: 작업 단위로 분해 (조건부)

**🟢 CONSTRUCTION PHASE (구축기)** - 설계, 구현, 빌드 및 테스트
- Functional Design: 단위별 상세 비즈니스 로직 설계 (조건부, 단위별)
- NFR Requirements: 비기능적 요구사항(NFR) 결정 및 기술 스택 선택 (조건부, 단위별)
- NFR Design: NFR 패턴 및 논리적 컴포넌트 통합 (조건부, 단위별)
- Infrastructure Design: 실제 인프라 서비스로의 매핑 (조건부, 단위별)
- Code Generation: 코드 생성, Part 1 - 계획 및 Part 2 - 생성 포함 (항상 실행, 단위별)
- Build and Test: 모든 단위를 빌드하고 포괄적인 테스트 실행 (항상 실행)

**🟡 OPERATIONS PHASE (운영기)** - 자리 표시자
- Operations: 향후 배포 및 모니터링 워크플로우를 위한 자리 표시자 (자리 표시자)

**핵심 원칙:**
- 가치를 더하는 경우에만 단계가 실행됨
- 각 단계는 독립적으로 평가됨
- INCEPTION은 "무엇을(what)"과 "왜(why)"에 집중
- CONSTRUCTION은 "어떻게(how)"와 "빌드 및 테스트"에 집중
- OPERATIONS는 향후 확장을 위한 자리 표시자
- 단순한 변경은 조건부 INCEPTION 단계를 건너뛸 수 있음
- 복잡한 변경은 INCEPTION 및 CONSTRUCTION 전체 과정을 거침
