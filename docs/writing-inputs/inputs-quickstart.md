# AI-DLC 빠른 시작 가이드 (Quick Start)

AI-DLC(AI-Driven Development Life Cycle)는 AI 어시스턴트가 소프트웨어를 계획, 설계 및 구축하는 과정을 안내하는 구조화된 워크플로우입니다. 프로젝트를 시작하기 전에 AI에게 **무엇을 구축할지(What to build)**와 **어떤 도구를 사용할지(What tools to use)**를 알려주는 두 가지 문서를 제공해야 합니다.

---

## 제공해야 할 문서

### 1. 비전(Vision) 문서 -- 무엇을 왜 구축하는지

| 섹션 | 작성 내용 | 분량 |
| :--- | :--- | :--- |
| **요약 (Executive Summary)** | 무엇인지, 누구를 위한 것인지, 왜 중요한지에 대한 한 단락 설명 | 3-5 문장 |
| **문제 정의 (Problem Statement)** | 이 프로젝트가 해결하려는 구체적인 비즈니스 문제 | 1-2 단락 |
| **대상 사용자 (Target Users)** | 누가 사용할 것인지, 각 사용자 유형별 필요 사항 | 사용자 유형당 한 행의 표 |
| **성공 지표 (Success Metrics)** | 프로젝트 성공 여부를 측정하는 방법 | 측정 가능한 목표치가 포함된 표 |
| **전체 범위 비전 (Full Scope Vision)** | 제품이 성숙기에 도달했을 때의 모습 (기능 영역별 정리) | 필요한 만큼의 기능 영역 |
| **MVP 범위 -- 포함 기능 (IN)** | 첫 번째 릴리스에 포함될 모든 기능과 그 근거 | 표 형식. 여기에 없으면 MVP 아님. |
| **MVP 범위 -- 제외 기능 (OUT)** | MVP에서 의도적으로 제외된 기능, 이유 및 목표 단계 | 표 형식. 범위 확장(Scope Creep) 방지. |
| **위험 요소 및 열린 질문** | 발생 가능한 문제, 아직 결정되지 않은 사항 | 표 또는 글머리 기호 목록 |

**핵심 원칙**: 전체 비전과 MVP를 분리하십시오. 전체 비전은 지향점이며, MVP는 가치를 제공하는 최소한의 결과물입니다.

전체 가이드: [vision-document-guide.md](vision-document-guide.md)
작성 예시: [example-vision-scientific-calculator-api.md](example-vision-scientific-calculator-api.md)

---

### 2. 기술 환경(Technical Environment) 문서 -- 어떤 도구를 사용하는지

| 섹션 | 작성 내용 | 분량 |
| :--- | :--- | :--- |
| **언어 (Languages)** | 필수, 허용 및 금지된 언어와 버전 | 카테고리별 표 |
| **프레임워크 및 라이브러리** | 필수, 권장 및 금지 사항과 근거 및 대안 | 카테고리별 표 |
| **클라우드 서비스** | 허용 및 금지된 클라우드 서비스 목록과 제약 조건 | 목록별 표 |
| **아키텍처 및 패턴** | API 스타일, 데이터 패턴, 메시징, 프로젝트 구조 | 표를 포함한 짧은 섹션들 |
| **보안 (Security)** | 인증 방식, 암호화, 입력 검증, 비밀 정보 관리 등 | 여러 하위 섹션 |
| **테스트 (Testing)** | 테스트 유형, 커버리지 목표, 도구, CI/CD 게이트 | 표 형식 |
| **예제 코드 (Example Code)** | 엔드포인트, 함수, 테스트, 인프라의 표준 패턴을 보여주는 코드 | `examples/` 디렉토리 내의 실제 코드 파일 |

**핵심 원칙**: 허용되는 것과 허용되지 않는 것을 명시하십시오. 허용/금지 목록은 AI가 임의로 가정하는 것을 방지합니다.

전체 가이드: [technical-environment-guide.md](technical-environment-guide.md)
작성 예시: [example-tech-env-scientific-calculator-api.md](example-tech-env-scientific-calculator-api.md)

---

## 최소 실행 가능 입력 (Minimum Viable Input)

빠르게 시작하고 나중에 세부 사항을 채우고 싶은 경우, 최소한 다음 내용을 제공하십시오:

### 비전 (최소 요구사항)

```text
1. 무엇을 누구를 위해 만드는지 설명하는 한 단락
2. MVP 기능 목록 (범위 내 포함 사항)
3. MVP에 포함되지 않는 사항 목록
4. 열린 질문 -- 이미 알고 있는 불확실하거나 미해결된 사항
```

열린 질문은 선택 사항이지만 가치가 큽니다. 이는 요구사항 분석 단계에서 사전에 선언된 모호성으로 직접 입력되어, 설계 중간에 예상치 못한 문제로 나타나는 대신 조기에 해결됩니다.

작성 예시: [example-minimal-vision-scientific-calculator-api.md](example-minimal-vision-scientific-calculator-api.md)

### 기술 환경 (최소 요구사항)

```text
1. 언어 및 버전
2. 패키지 매니저
3. 웹 프레임워크 (해당하는 경우)
4. 클라우드 제공업체 및 배포 모델 (또는 "로컬 전용")
5. 테스트 프레임워크
6. 금지된 라이브러리 및 서비스 -- 표 사용: 금지 항목 | 이유 | 대신 사용할 것
7. 보안 기본 사항 (인증 방식, 입력 검증 접근 방식, 비밀 정보 관리)
8. 예제 코드 패턴 -- 전형적인 엔드포인트, 함수, 테스트에 대해 각각 하나씩의 짧은 예제
```

**6번 항목**: 이유와 권장 대안을 포함하는 것이 중요합니다. 이것이 없으면 AI-DLC가 금지 사항은 지키더라도 의도를 충분히 이해하지 못해 부적절한 대체 결정을 내릴 수 있습니다.

**8번 항목**: 한두 개의 짧은 예제만으로도 AI-DLC가 코드를 생성할 때 스스로 발명하는 대신 따를 수 있는 구체적인 패턴을 제공합니다. 이는 기본 사항 외에 가장 효과적인 추가 사항입니다.

작성 예시: [example-minimal-tech-env-scientific-calculator-api.md](example-minimal-tech-env-scientific-calculator-api.md)

나머지 모든 사항은 시작(Inception) 단계의 확인 질문을 통해 답변할 수 있습니다. 처음에 더 많이 제공할수록 AI가 묻는 질문이 줄어듭니다.

---

## 브라운필드(Brownfield) 프로젝트

기존 코드베이스에 기능을 추가하거나 수정하는 경우, 입력 문서는 다른 질문들에 답해야 합니다. 전체 가이드에서 자세히 다루고 있지만, 최소 요구사항은 다음과 같습니다:

### 비전 (브라운필드 최소 요구사항)

```text
1. 현재 상태 -- 현재 시스템이 수행하는 작업에 대한 한 단락 설명
2. 추가 또는 변경하려는 사항 -- 변경 사항에 대한 명확한 설명
3. 이번 반복 작업의 범위 내(IN) 기능
4. 이번 반복 작업의 범위 밖(OUT) 기능
5. 변경 금지 사항 -- 새 작업이 건드리지 말아야 할 기존 컴포넌트, API 또는 데이터
6. 열린 질문
```

"변경 금지 사항" 섹션이 매우 중요합니다. AI-DLC는 기존 코드베이스를 분석하기 위해 역공학(Reverse Engineering) 단계를 실행하지만, 경계를 명시적으로 정해주면 시스템의 작동 중인 부분을 불안정하게 만드는 변경 제안을 방지할 수 있습니다.

작성 예시: [example-minimal-vision-brownfield.md](example-minimal-vision-brownfield.md)

### 기술 환경 (브라운필드 최소 요구사항)

```text
1. 기존 스택 -- 언어, 프레임워크, 데이터베이스, 인프라 (버전 포함)
2. 추가할 사항 (새로운 서비스, 테이블, 컴포넌트)
3. 변경 없이 유지할 사항 -- 건드리지 말아야 할 서비스, 스키마, 계약, 설정
4. 금지된 패턴 -- 기존 코드베이스와 충돌하는 라이브러리 또는 접근 방식
5. 보안 기본 사항 -- 기존 시스템에서 인증 및 비밀 정보가 작동하는 방식
6. 기존 코드베이스에서 가져온 예제 코드 패턴
```

예제 코드 패턴은 브라운필드 프로젝트에서 특히 중요합니다. AI-DLC는 기존 컨벤션과 어울리지 않는 새로운 방식을 도입하는 대신, 기존 코드베이스의 일부처럼 보이는 코드를 생성해야 합니다. 실제 기존 파일에서 예제를 가져오십시오.

작성 예시: [example-minimal-tech-env-brownfield.md](example-minimal-tech-env-brownfield.md)

---

## 문서 제공 후 진행 과정

AI-DLC는 크게 두 가지 단계를 거칩니다:

**시작 (Inception)** -- 이해 및 계획

1. 워크스페이스 감지 (새 프로젝트 또는 기존 코드)
2. 요구사항 분석 (불분명한 사항에 대해 확인 질문 수행)
3. 사용자 스토리 생성 (프로젝트에서 필요한 경우)
4. 실행 계획 수립 (어떤 단계를 실행하고 건너뛸지 결정)
5. 컴포넌트 및 작업 단위 설계 (복잡한 경우)

**구축 (Construction)** -- 설계 및 구축 (작업 단위별 실행)

1. 기능 설계 (비즈니스 로직, 도메인 모델)
2. NFR 요구사항 및 설계 (성능, 보안, 확장성)
3. 인프라 설계 (실제 클라우드 서비스로 매핑)
4. 코드 생성 (코드, 테스트 및 배포 산출물 작성)
5. 빌드 및 테스트 (빌드 지침, 테스트 실행, 검증)

모든 단계는 다음으로 진행하기 전에 사용자의 승인을 필요로 합니다. 어느 게이트에서든 변경을 요청하거나, 건너뛴 단계를 추가하거나, 방향을 수정할 수 있습니다.

---

## 파일 개요

```text
docs/writing-inputs/
  inputs-quickstart.md                               <-- 현재 위치
  vision-document-guide.md                           <-- 비전 문서 작성 방법
  technical-environment-guide.md                     <-- 기술 환경 문서 작성 방법

  -- 신규 구축(Greenfield) 예시 (처음부터 시작하는 프로젝트) --
  example-vision-scientific-calculator-api.md        <-- 전체 예시: CalcEngine 비전
  example-tech-env-scientific-calculator-api.md      <-- 전체 예시: CalcEngine 기술 환경
  example-minimal-vision-scientific-calculator-api.md<-- 최소 예시: CalcEngine 비전
  example-minimal-tech-env-scientific-calculator-api.md<-- 최소 예시: CalcEngine 기술 환경

  -- 브라운필드(Brownfield) 예시 (기존 시스템에 추가) --
  example-minimal-vision-brownfield.md               <-- 최소 예시: 기존 플랫폼의 반품 모듈
  example-minimal-tech-env-brownfield.md             <-- 최소 예시: 기존 플랫폼의 반품 모듈
```
