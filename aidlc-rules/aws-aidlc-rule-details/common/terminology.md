# AI-DLC 용어 사전 (AI-DLC Terminology Glossary)

## 핵심 용어

### Phase vs Stage

**Phase (단계/기)**: AI-DLC 생명주기 내의 세 가지 상위 레벨 단계
- 🔵 **INCEPTION PHASE (도입기)** - 계획 및 아키텍처 (무엇을 왜 만드는가 - WHAT and WHY)
- 🟢 **CONSTRUCTION PHASE (구축기)** - 설계, 구현 및 테스트 (어떻게 만드는가 - HOW)
- 🟡 **OPERATIONS PHASE (운영기)** - 배포 및 모니터링 (향후 확장 예정)

**Stage (세부 단계)**: Phase 내의 개별 워크플로우 활동
- 예: 작업 공간 탐지(Workspace Detection) 단계, 요구사항 평가(Requirements Assessment) 단계, 코드 생성(Code Generation) 단계
- 각 단계는 특정 전제 조건, 단계 및 출력을 가집니다.
- 단계는 항상 실행(ALWAYS-EXECUTE)되거나 조건부(CONDITIONAL)일 수 있습니다.

**사용 예시**:
- ✅ "CONSTRUCTION phase는 7개의 stage를 포함합니다."
- ✅ "Code Generation stage는 항상 실행됩니다."
- ✅ "현재 INCEPTION phase에서 Requirements Assessment stage를 실행 중입니다."
- ❌ "Requirements Assessment phase" ("stage"가 맞음)
- ❌ "CONSTRUCTION stage" ("phase"가 맞음)

## 3단계 생명주기 (Three-Phase Lifecycle)

### INCEPTION PHASE (도입기)
**목적**: 계획 및 아키텍처 결정
**중점**: 무엇을(WHAT) 빌드할지, 그리고 왜(WHY) 빌드할지 결정
**위치**: `inception/` 디렉토리

**Stages**:
- Workspace Detection (항상 실행)
- Reverse Engineering (조건부 - 기존 프로젝트(Brownfield)만 해당)
- Requirements Analysis (항상 실행 - 적응형 깊이)
- User Stories (조건부)
- Workflow Planning (항상 실행)
- Application Design (조건부)
- Units Generation (조건부)

**출력물**: 요구사항, 사용자 스토리, 아키텍처 결정 사항, 작업 단위(Unit) 정의

### CONSTRUCTION PHASE (구축기)
**목적**: 세부 설계 및 구현
**중점**: 어떻게(HOW) 빌드할지 결정
**위치**: `construction/` 디렉토리

**Stages**:
- Functional Design (조건부, 단위별)
- NFR Requirements (조건부, 단위별)
- NFR Design (조건부, 단위별)
- Infrastructure Design (조건부, 단위별)
- Code Generation (항상 실행) — Part 1: 계획 및 Part 2: 생성을 포함
- Build and Test (항상 실행)

**출력물**: 설계 산출물, NFR 구현체, 코드, 테스트

### OPERATIONS PHASE (운영기)
**목적**: 배포 및 운영 준비
**중점**: 어떻게 배포(DEPLOY)하고 실행(RUN)할지 결정
**위치**: `operations/` 디렉토리

**Stages**:
- Operations (자리 표시자)

**출력물**: 빌드 지침, 배포 가이드, 모니터링 설정, 검증 절차

---

## 워크플로우 단계 (Workflow Stages)

### 항상 실행되는 단계 (Always-Execute Stages)
- **Workspace Detection**: 작업 공간 상태 및 프로젝트 유형의 초기 분석
- **Requirements Analysis**: 요구사항 수집 (복잡성에 따라 깊이가 달라짐)
- **Workflow Planning**: 실행할 단계를 결정하는 실행 계획 수립
- **Code Generation**: 단일 단계로 두 부분으로 구성 — Part 1(Planning)은 상세 구현 계획 생성, Part 2(Generation)는 계획 및 이전 산출물을 기반으로 실제 코드 생성
- **Build and Test**: 모든 단위를 빌드하고 포괄적인 테스트 실행

### 조건부 단계 (Conditional Stages)
- **Reverse Engineering**: 기존 코드베이스 분석 (Brownfield 프로젝트 전용)
- **User Stories**: 사용자 스토리 및 페르소나 생성 (스토리 계획 및 스토리 생성 포함)
- **Application Design**: 애플리케이션 컴포넌트, 메서드, 비즈니스 규칙 및 서비스 설계
- **Units Generation**: 시스템을 작업 단위(Units of Work)로 분해 (내부 계획 및 생성 하위 단계와 단위별 설계 포함)
- **Functional Design**: 기술 중립적인 비즈니스 로직 설계 (단위별)
- **NFR Requirements**: 비기능적 요구사항 결정 및 기술 스택 선택 (단위별)
- **NFR Design**: NFR 패턴 및 논리적 컴포넌트 통합 (단위별)
- **Infrastructure Design**: 실제 인프라 서비스로의 매핑 (단위별)

## 애플리케이션 설계 용어

- **Component (컴포넌트)**: 특정 책임을 가진 기능 단위
- **Method (메서드)**: 정의된 비즈니스 규칙을 가진 컴포넌트 내의 함수 또는 작업
- **Business Rule (비즈니스 규칙)**: 메서드의 동작 및 검증을 제어하는 로직
- **Service (서비스)**: 여러 컴포넌트에 걸쳐 비즈니스 로직을 조정하는 오케스트레이션 레이어
- **Component Dependency (컴포넌트 의존성)**: 컴포넌트 간의 관계 및 통신 패턴

## 아키텍처 용어 (인프라)

### Unit of Work (작업 단위)
개발 목적으로 사용자 스토리를 논리적으로 그룹화한 것. 계획 및 분해 단계에서 사용되는 용어입니다.

**사용 예시**: "시스템을 작업 단위(Units of Work)로 분해해야 합니다."

### Service (서비스)
마이크로서비스 아키텍처에서 독립적으로 배포 가능한 컴포넌트. 각 서비스는 별개의 작업 단위가 됩니다.

**사용 예시**: "결제 서비스(Payment Service)가 모든 결제 처리를 담당합니다."

### Module (모듈)
단일 서비스 또는 모놀리스 내의 논리적인 기능 그룹화. 모듈은 독립적으로 배포할 수 없습니다.

**사용 예시**: "사용자 서비스 내의 인증 모듈(Authentication module)"

### Component (컴포넌트)
서비스 또는 모듈 내의 재사용 가능한 빌딩 블록. 컴포넌트는 특정 기능을 제공하는 클래스, 함수 또는 패키지입니다.

**사용 예시**: "EmailValidator 컴포넌트가 이메일 주소를 검증합니다."

## 용어 가이드라인

### 각 용어의 사용 시점

**Unit of Work**:
- Units Generation 단계 동안
- 시스템 분해를 논의할 때
- 계획 문서 및 논의 시
- 예: "이것을 어떻게 작업 단위로 분해해야 할까요?"

**Service**:
- 독립적으로 배포 가능한 컴포넌트를 지칭할 때
- 마이크로서비스 아키텍처 맥락에서
- 배포 및 인프라 논의 시
- 예: "주문 서비스(Order Service)는 ECS에 배포될 것입니다."

**Module**:
- 서비스 내의 논리적 그룹화를 지칭할 때
- 모놀리스 아키텍처 맥락에서
- 내부 조직에 대해 논의할 때
- 예: "보고 모듈(Reporting module)이 모든 보고서를 생성합니다."

**Component**:
- 특정 클래스, 함수 또는 패키지를 지칭할 때
- 설계 및 구현 논의 시
- 재사용 가능한 빌딩 블록에 대해 논의할 때
- 예: "DatabaseConnection 컴포넌트가 연결을 관리합니다."

## 단계 관련 용어

### 계획(Planning) vs 생성(Generation)
- **Planning (계획)**: 실행을 위한 질문과 체크리스트가 포함된 계획 수립
- **Generation (생성)**: 계획을 실행하여 산출물을 생성

예시 (이들은 단일 단계 내의 내부 하위 단계이며 별개의 단계가 아닙니다):
- 스토리 계획(Story Planning) → 스토리 생성(Story Generation) (User Stories 단계 내)
- 단위 계획(Units Planning) → 단위 생성(Units Generation) (Units Generation 단계 내)
- 단위 설계 계획(Unit Design Planning) → 단위 설계 생성(Unit Design Generation) (단위별 설계 내)
- NFR 계획(NFR Planning) → NFR 생성(NFR Generation) (NFR Requirements 단계 내)
- 코드 생성 Part 1 (계획) → 코드 생성 Part 2 (생성)

### 깊이 수준 (Depth Levels)
- **Minimal (최소)**: 단순한 변경을 위한 빠르고 집중적인 실행
- **Standard (표준)**: 일반적인 프로젝트를 위한 표준 산출물을 포함하는 일반적인 깊이
- **Comprehensive (포괄)**: 복잡하거나 위험도가 높은 프로젝트를 위해 모든 산출물을 포함하는 전체 깊이

## 산출물 유형 (Artifact Types)

### Plans (계획서)
실행을 가이드하는 체크리스트와 질문이 포함된 문서.
- `aidlc-docs/plans/`에 위치
- 예: `story-generation-plan.md`, `unit-of-work-plan.md`

### Artifacts (산출물)
계획 실행을 통해 생성된 출력물.
- 다양한 `aidlc-docs/` 하위 디렉토리에 위치
- 예: `requirements.md`, `stories.md`, `design.md`

### State Files (상태 파일)
워크플로우 진행 상황 및 상태를 추적하는 파일.
- `aidlc-state.md`: 전체 워크플로우 상태
- `audit.md`: 모든 상호작용의 전체 감사 추적(Audit trail)

## 주요 약어

- **AI-DLC**: AI-Driven Development Life Cycle (AI 기반 개발 생명주기)
- **NFR**: Non-Functional Requirements (비기능적 요구사항)
- **UOW**: Unit of Work (작업 단위)
- **API**: Application Programming Interface
- **CDK**: Cloud Development Kit (AWS)
