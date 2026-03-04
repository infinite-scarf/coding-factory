# SPEC.md — 범용 소프트웨어 팩토리 프레임워크 (USFF)

**버전**: 1.0.0
**상태**: 초안 — 구현 준비 완료
**분류**: 내부 기술 명세서

---

## 목차

1. [시스템 비전](#1-시스템-비전)
2. [입력 계약](#2-입력-계약)
3. [의사결정 엔진](#3-의사결정-엔진)
4. [에이전트 아키텍처](#4-에이전트-아키텍처)
5. [오케스트레이션 모델](#5-오케스트레이션-모델)
6. [테스트 및 검증 프레임워크](#6-테스트-및-검증-프레임워크)
7. [품질 관리 시스템](#7-품질-관리-시스템)
8. [지식 레이어](#8-지식-레이어)
9. [인프라 레이어](#9-인프라-레이어)
10. [확장성](#10-확장성)

---

## 1. 시스템 비전

### 1.1 팩토리 모델 정의

**범용 소프트웨어 팩토리 프레임워크(USFF)**는 구조화된 아이디어 입력을 받아 배포 가능한 프로덕션 수준의 소프트웨어 산출물을 생산하는 자율 소프트웨어 생산 시스템이다. 이 시스템은 단일 애플리케이션을 만드는 것이 아니라, 애플리케이션을 만드는 공장이다.

팩토리 모델의 정의:

> 중앙 오케스트레이터가 관리하고 엄격한 품질 게이트와 TDD 계약 하에 동작하는, 전문화된 자율 에이전트들의 구조화된 파이프라인. 사람이 읽을 수 있는 아이디어 명세를 완전히 배포 가능한 소프트웨어 제품으로 변환한다.

이 모델은 제조업 원칙에서 착안했다:
- **작업자** → 전문 AI 에이전트 (Spec, Architecture, Frontend, Backend, QA, DevOps, Review)
- **작업 지침** → 수용 기준이 포함된 구조화된 태스크 페이로드
- **품질 검사** → 필수 TDD 게이트 및 QA 에이전트 검증
- **공정 관리** → 병렬·순차 워크플로우를 조율하는 오케스트레이터
- **기록** → ADR, git 이력, 구조화된 로그, 문서 산출물

### 1.2 핵심 철학

1. **명세는 레버리지다.** 불명확한 입력은 규모에서 허용 불가능한 출력을 만든다. 모든 에이전트는 구조화되고 명확한 입력을 소비한다.
2. **TDD는 선택이 아닌 필수다.** Red/Green 테스트 사이클을 통과하지 못한 코드 산출물은 수용하지 않는다. 테스트는 구현보다 먼저 작성된다.
3. **병렬 실행이 기본이다.** 명시적인 의존성 그래프가 방해하지 않는 한 독립적인 에이전트는 동시에 실행된다.
4. **인간 에스컬레이션은 안전 밸브다.** 에이전트가 충돌을 해결하지 못하거나 신뢰도가 임계값 아래로 떨어지면 시스템은 인간 리뷰어에게 에스컬레이션한다.
5. **모든 결정은 기록된다.** 모든 아키텍처 및 기술 결정은 지식 레이어에 ADR로 기록된다.

### 1.3 고수준 아키텍처 개요

```mermaid
flowchart TD
    INPUT["아이디어 입력\n(JSON Schema)"] --> ORCHESTRATOR["오케스트레이터\n(팩토리 컨트롤러)"]

    ORCHESTRATOR --> SPEC_AGENT["Spec 에이전트\n(요구사항 분석)"]
    SPEC_AGENT --> ARCH_AGENT["Architecture 에이전트\n(기술 스택 + 시스템 설계)"]

    ARCH_AGENT --> DECISION_ENGINE["의사결정 엔진\n(스택 선택)"]
    DECISION_ENGINE --> TASK_QUEUE["태스크 큐\n(병렬화된 작업 단위)"]

    TASK_QUEUE --> FE_AGENT["Frontend 에이전트"]
    TASK_QUEUE --> BE_AGENT["Backend 에이전트"]
    TASK_QUEUE --> DEVOPS_AGENT["DevOps 에이전트"]

    FE_AGENT --> QA_AGENT["QA / Test 에이전트"]
    BE_AGENT --> QA_AGENT
    DEVOPS_AGENT --> QA_AGENT

    QA_AGENT --> REVIEW_AGENT["Review 에이전트\n(게이트 강제)"]
    REVIEW_AGENT -->|통과| ARTIFACT["배포 가능한 산출물"]
    REVIEW_AGENT -->|실패| TASK_QUEUE

    ARTIFACT --> KNOWLEDGE["지식 레이어\n(ADR + 문서 + 로그)"]
```

---

## 2. 입력 계약

### 2.1 아이디어 입력 스키마

모든 팩토리 실행은 반드시 다음 JSON 스키마를 따르는 구조화된 `IdeaInput` 객체로 시작해야 한다:

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "usff/idea-input/v1",
  "title": "IdeaInput",
  "type": "object",
  "required": ["idea", "product_type", "target_users", "core_features"],
  "properties": {
    "idea": {
      "type": "string",
      "minLength": 20,
      "maxLength": 2000,
      "description": "사람이 읽을 수 있는 제품 아이디어 설명."
    },
    "product_type": {
      "type": "string",
      "enum": ["web_app", "mobile_app", "api_service", "cli_tool", "data_pipeline", "embedded", "platform"]
    },
    "target_users": {
      "type": "array",
      "minItems": 1,
      "items": { "type": "string" },
      "description": "주요 사용자 페르소나 (예: 'B2B SaaS 고객', '개발자', '일반 소비자')."
    },
    "core_features": {
      "type": "array",
      "minItems": 1,
      "maxItems": 20,
      "items": { "type": "string" },
      "description": "제품이 반드시 제공해야 하는 핵심 기능 목록."
    }
  }
}
```

### 2.2 비즈니스 요구사항 스키마

```json
{
  "$id": "usff/business-requirements/v1",
  "title": "BusinessRequirements",
  "type": "object",
  "required": ["launch_timeline", "scale_expectation"],
  "properties": {
    "launch_timeline": {
      "type": "string",
      "enum": ["mvp_24h", "prototype_1w", "production_1m", "enterprise_3m"]
    },
    "scale_expectation": {
      "type": "object",
      "properties": {
        "initial_users": { "type": "integer", "minimum": 1 },
        "peak_users": { "type": "integer" },
        "requests_per_second": { "type": "integer" }
      }
    },
    "monetization": {
      "type": "string",
      "enum": ["none", "subscription", "pay_per_use", "freemium", "enterprise_license"]
    },
    "compliance": {
      "type": "array",
      "items": {
        "type": "string",
        "enum": ["gdpr", "hipaa", "sox", "pci_dss", "iso27001", "none"]
      }
    }
  }
}
```

### 2.3 비기능 요구사항 스키마

```json
{
  "$id": "usff/nfr/v1",
  "title": "NonFunctionalRequirements",
  "type": "object",
  "properties": {
    "latency": {
      "type": "object",
      "properties": {
        "p50_ms": { "type": "integer" },
        "p99_ms": { "type": "integer" }
      }
    },
    "availability": {
      "type": "string",
      "enum": ["99.0%", "99.9%", "99.95%", "99.99%"]
    },
    "real_time_required": { "type": "boolean" },
    "offline_support": { "type": "boolean" },
    "data_residency": {
      "type": "string",
      "enum": ["global", "us_only", "eu_only", "apac_only", "on_premise"]
    }
  }
}
```

### 2.4 제약 조건 스키마

```json
{
  "$id": "usff/constraints/v1",
  "title": "Constraints",
  "type": "object",
  "properties": {
    "preferred_languages": {
      "type": "array",
      "items": { "type": "string" }
    },
    "forbidden_licenses": {
      "type": "array",
      "items": { "type": "string", "enum": ["gpl", "agpl", "commercial_only"] }
    },
    "budget_tier": {
      "type": "string",
      "enum": ["free_tier", "startup", "growth", "enterprise"]
    },
    "team_size": { "type": "integer", "minimum": 1 },
    "existing_infrastructure": {
      "type": "array",
      "items": { "type": "string" }
    }
  }
}
```

---

## 3. 의사결정 엔진

의사결정 엔진은 검증된 입력 계약을 소비하여 `TechStackDecision` 객체를 생성하는 결정론적 규칙 기반 시스템이다. 확률적 결정을 내려서는 안 된다. 모든 규칙은 문서화된 근거를 반드시 가져야 한다.

### 3.1 언어 선택 매트릭스

| 제품 유형 | 실시간 | 규모 | 주 언어 | 근거 |
|---|---|---|---|---|
| web_app | 아니오 | < 10k RPS | TypeScript | 생태계 성숙도, 풀스택 공유 |
| web_app | 예 | 무관 | TypeScript + Go | TS: UI 레이어, Go: 실시간 서비스 |
| api_service | 아니오 | < 5k RPS | Python 또는 TypeScript | 빠른 이터레이션, 풍부한 라이브러리 |
| api_service | 아니오 | > 5k RPS | Go 또는 Rust | 성능, 낮은 GC 오버헤드 |
| api_service | 예 | 무관 | Go | 동시 연결을 위한 고루틴 |
| data_pipeline | 무관 | 무관 | Python | 생태계 (pandas, spark, dbt) |
| cli_tool | 무관 | 무관 | Go 또는 Rust | 단일 바이너리 배포 |
| embedded | 무관 | 무관 | Rust | 메모리 안전성, 런타임 없음 |

### 3.2 프레임워크 선택 매트릭스

| 언어 | 제품 유형 | 프레임워크 | 근거 |
|---|---|---|---|
| TypeScript | web_app (FE) | Next.js | SSR/SSG, App Router, Vercel 생태계 |
| TypeScript | web_app (FE) | React + Vite | SSR 불필요 시 SPA |
| TypeScript | api_service | Hono 또는 Fastify | 성능, 최소 오버헤드 |
| Python | api_service | FastAPI | 비동기, OpenAPI 자동 생성 |
| Go | api_service | Chi 또는 Gin | 경량, 관용적 |
| Rust | api_service | Axum | 타입 안전, 비동기 |

### 3.3 아키텍처 패턴 결정

```mermaid
flowchart TD
    A[시작] --> B{팀 규모 > 5명\nAND 최대 사용자 > 50k?}
    B -->|예| C{도메인별 독립\n스케일링 필요?}
    B -->|아니오| MONOLITH["모듈형 모놀리스\n(권장 기본값)"]
    C -->|예| MICRO["마이크로서비스\n(도메인 주도 분리)"]
    C -->|아니오| MODULAR_MONO["모듈형 모놀리스\n(명확한 모듈 경계)"]
    MICRO --> EVENT{실시간 필요?}
    EVENT -->|예| EVENT_DRIVEN["이벤트 드리븐\n(Kafka/NATS 백본)"]
    EVENT -->|아니오| REST_GRPC["REST 또는 gRPC\n(계약에 따라)"]
```

**규칙**: 다음 조건 중 두 가지 이상이 충족되지 않는 한 팩토리는 반드시 모듈형 모놀리스를 기본값으로 선택해야 한다:
- 최대 동시 사용자 50,000명 초과
- 팀 규모 5명 초과
- 도메인의 독립 배포가 명시된 요구사항

### 3.4 데이터베이스 선택 매트릭스

| 데이터 모델 | 일관성 | 규모 | 데이터베이스 | 근거 |
|---|---|---|---|---|
| 관계형 | 강 | 무관 | PostgreSQL | ACID, JSON 지원, 생태계 |
| 문서형 | 최종 | 높은 쓰기 | MongoDB | 유연한 스키마, 수평 확장 |
| 키-값 | 최종 | 매우 높음 | Redis | 밀리초 미만 지연, 캐싱 레이어 |
| 시계열 | 최종 | 높은 유입 | TimescaleDB | Postgres 확장, 친숙함 |
| 그래프 | 강 | 중간 | Neo4j | 관계 순회 |
| 검색 | 최종 | 무관 | Elasticsearch | 전문 검색, 분석 |

**규칙**: 문서화된 요구사항이 명시적으로 배제하지 않는 한 PostgreSQL을 반드시 기본값으로 사용해야 한다.

### 3.5 프론트엔드 프레임워크 선택

```mermaid
flowchart TD
    A[프론트엔드 필요?] -->|아니오| SKIP[FE 에이전트 건너뜀]
    A -->|예| B{product_type}
    B --> WEB[web_app]
    B --> MOBILE[mobile_app]
    WEB --> C{SEO 필요\n또는 오프라인 지원?}
    C -->|SSR 필요| NEXTJS[Next.js App Router]
    C -->|SPA 충분| VITE[React + Vite]
    MOBILE --> D{크로스 플랫폼?}
    D -->|예| RN[React Native + Expo]
    D -->|아니오| NATIVE[플랫폼 네이티브 명세 필요]
```

### 3.6 클라우드 공급자 선택 매트릭스

| 제약 조건 | 공급자 | 근거 |
|---|---|---|
| data_residency: eu_only | AWS eu-central-1 또는 GCP europe-west | GDPR 준수 |
| data_residency: on_premise | 베어메탈 위 Kubernetes | 완전한 제어 |
| budget_tier: free_tier | Vercel + Supabase + Railway | 인프라 비용 없음 |
| compliance: hipaa | AWS GovCloud | HIPAA 적격 서비스 |
| existing_infrastructure: gcp | GCP | 멀티클라우드 복잡성 회피 |
| 기본값 | AWS | 가장 광범위한 서비스 커버리지 |

---

## 4. 에이전트 아키텍처

각 에이전트는 정의된 인터페이스를 가진 자율 단위다. 에이전트는 오케스트레이터의 태스크 큐를 통해 구조화된 페이로드로 통신한다. 에이전트는 다른 에이전트를 직접 호출해서는 안 된다.

### 4.1 Spec 에이전트

**목적**: 원시 `IdeaInput`을 구조화된 `ProductSpec`으로 변환한다.

| 속성 | 정의 |
|---|---|
| **입력** | `IdeaInput`, `BusinessRequirements`, `NFR`, `Constraints` |
| **출력** | `ProductSpec` (사용자 스토리, 도메인 모델, API 표면 개요) |
| **도구** | LLM 완성, JSON 스키마 검증기, 중복 기능 탐지기 |
| **피드백 루프** | 출력 신뢰도 < 0.85이면 오케스트레이터에 `CLARIFICATION_REQUEST` 발행 |

**책임**:
- 모든 핵심 기능에 대해 INVEST 기준을 준수하는 사용자 스토리를 반드시 생성해야 한다
- 도메인 엔티티와 그 관계를 반드시 식별해야 한다
- 진행 전 모호하거나 충돌하는 요구사항을 반드시 플래그해야 한다
- 입력 스키마에서 필수 필드가 누락된 경우 진행해서는 안 된다

**출력 스키마** (`ProductSpec`):
```json
{
  "user_stories": [{ "id": "US-001", "as_a": "", "i_want": "", "so_that": "", "acceptance_criteria": [] }],
  "domain_model": { "entities": [], "relationships": [] },
  "api_surface": { "endpoints": [], "events": [] },
  "risks": [],
  "confidence_score": 0.95
}
```

### 4.2 Architecture 에이전트

**목적**: `ProductSpec` + `TechStackDecision`을 소비하여 `SystemDesign`을 생성한다.

| 속성 | 정의 |
|---|---|
| **입력** | `ProductSpec`, `TechStackDecision` |
| **출력** | `SystemDesign` (컴포넌트 다이어그램, 데이터 흐름, 서비스 계약) |
| **도구** | Mermaid 다이어그램 생성기, OpenAPI 스펙 생성기, ADR 작성기 |
| **피드백 루프** | Review 에이전트가 설계를 거부할 수 있음; 2회 이내에 수정해야 한다 |

**책임**:
- 모든 HTTP 표면에 대해 OpenAPI 3.1 계약을 반드시 생성해야 한다
- 이벤트가 있을 경우 AsyncAPI 계약을 반드시 생성해야 한다
- 주요 아키텍처 결정마다 ADR을 반드시 한 건씩 작성해야 한다
- 도메인별 서비스 경계와 데이터 소유권을 반드시 정의해야 한다

### 4.3 Frontend 에이전트

**목적**: 모든 UI 컴포넌트, 페이지, 클라이언트 사이드 로직을 구현한다.

| 속성 | 정의 |
|---|---|
| **입력** | `SystemDesign`, 선택된 프론트엔드 프레임워크, 컴포넌트 스펙 |
| **출력** | 단위 테스트가 통과하는 프론트엔드 소스 트리 |
| **도구** | 파일 작성기, 테스트 러너 (Vitest/Jest), 린터 (ESLint + Prettier) |
| **피드백 루프** | QA 에이전트가 E2E 실행; 실패는 구조화된 diff 리포트로 반환 |

**책임**:
- 각 컴포넌트 구현 전 반드시 실패하는 테스트(Red)를 먼저 작성해야 한다
- 테스트가 통과할 때까지 컴포넌트를 구현해야 한다(Green)
- 브랜치 커버리지 80% 미만인 컴포넌트를 배포해서는 안 된다
- Architecture 에이전트가 정의한 API 계약만 반드시 소비해야 한다
- `SystemDesign`에서 수립된 디자인 토큰 시스템을 반드시 따라야 한다

### 4.4 Backend 에이전트

**목적**: 모든 API 엔드포인트, 비즈니스 로직, 데이터 접근 레이어를 구현한다.

| 속성 | 정의 |
|---|---|
| **입력** | `SystemDesign`, OpenAPI 계약, 데이터베이스 스키마 |
| **출력** | 단위 및 통합 테스트가 통과하는 백엔드 소스 트리 |
| **도구** | 파일 작성기, 테스트 러너, 데이터베이스 마이그레이션 도구, 린터 |
| **피드백 루프** | QA 에이전트가 계약 테스트 실행; 실패는 구조화된 위반 사항으로 반환 |

**책임**:
- OpenAPI 계약을 벗어나지 않고 반드시 구현해야 한다
- 각 핸들러/서비스 구현 전 반드시 실패하는 단위 테스트를 먼저 작성해야 한다
- 모든 데이터베이스 상호작용에 대해 통합 테스트를 반드시 작성해야 한다
- 자격증명, 시크릿, 환경별 값을 하드코딩해서는 안 된다
- 모든 요청/응답 사이클에 구조화된 로깅을 반드시 구현해야 한다

### 4.5 QA / Test 에이전트

**목적**: 모든 테스트 스위트를 실행하고 모든 에이전트에 걸쳐 통과/실패 게이트를 강제한다.

| 속성 | 정의 |
|---|---|
| **입력** | FE, BE, DevOps 에이전트의 소스 산출물 |
| **출력** | 테스트 스위트별 통과/실패, 커버리지 지표가 포함된 `TestReport` |
| **도구** | 테스트 러너 오케스트레이터, 커버리지 리포터, 계약 테스트 러너 (Pact), 보안 스캐너 |
| **피드백 루프** | 실패 시 발신 에이전트에게 diff 맥락이 포함된 구조화된 `FailureReport` 발행 |

**책임**:
- 테스트 스위트가 실패를 보고하면 반드시 파이프라인을 차단해야 한다
- 모든 새 코드에 대해 최소 라인 커버리지 80%를 반드시 강제해야 한다
- 통합 테스트 전에 FE와 BE 사이의 계약 테스트를 반드시 먼저 실행해야 한다
- 모든 산출물에 대해 정적 보안 분석(Semgrep 또는 동등한 도구)을 반드시 실행해야 한다
- Review 에이전트를 위한 기계 판독 가능한 `TestReport`를 반드시 생성해야 한다

```json
{
  "$id": "usff/test-report/v1",
  "type": "object",
  "properties": {
    "suite": { "type": "string" },
    "total": { "type": "integer" },
    "passed": { "type": "integer" },
    "failed": { "type": "integer" },
    "coverage_pct": { "type": "number" },
    "failures": [{ "test_id": "", "reason": "", "file": "", "line": 0 }],
    "security_findings": [{ "severity": "", "rule": "", "location": "" }]
  }
}
```

### 4.6 DevOps 에이전트

**목적**: 인프라, CI/CD 파이프라인, 배포 구성을 프로비저닝한다.

| 속성 | 정의 |
|---|---|
| **입력** | `SystemDesign`, `TechStackDecision`, 클라우드 공급자 선택 |
| **출력** | IaC 파일 (Terraform/Pulumi), CI/CD 파이프라인 설정, 컨테이너 정의 |
| **도구** | Terraform 생성기, Dockerfile 작성기, GitHub Actions / GitLab CI 작성기 |
| **피드백 루프** | 플랜 검증 실패는 구조화된 오류로 반환 |

**책임**:
- 적용 전 `terraform plan` 또는 동등한 드라이런 출력을 반드시 생성해야 한다
- 오케스트레이터의 명시적 승인 플래그 없이 인프라 변경을 적용해서는 안 된다
- QA 에이전트 테스트 실행을 위한 임시 환경을 반드시 프로비저닝해야 한다
- 시크릿 관리(Vault, AWS Secrets Manager 또는 동등한 도구)를 반드시 구성해야 한다
- 배포 설정에 롤백 전략을 반드시 정의해야 한다

### 4.7 Review 에이전트

**목적**: 산출물이 프로덕션 준비 완료로 수용되기 전 최종 품질 게이트.

| 속성 | 정의 |
|---|---|
| **입력** | 모든 에이전트 출력 + `TestReport` |
| **출력** | `ReviewDecision` (정당성이 포함된 PASS / FAIL) |
| **도구** | Diff 분석기, 아키텍처 제약 검증기, 성능 임계값 검사기 |
| **피드백 루프** | FAIL 시 구조화된 diff와 함께 특정 산출물을 담당 에이전트로 라우팅 |

**책임**:
- 다른 신호와 무관하게 테스트가 실패한 산출물을 반드시 거부해야 한다
- FE와 BE 산출물 간 API 계약 준수를 반드시 검증해야 한다
- 감지된 모든 아키텍처 결정에 대해 ADR이 작성되었는지 반드시 확인해야 한다
- 소스 산출물에 시크릿이나 자격증명이 없는지 반드시 확인해야 한다
- 관찰가능성 계측이 존재하는지 반드시 검증해야 한다 (메트릭, 트레이스, 로그)

---

## 5. 오케스트레이션 모델

### 5.1 태스크 분해 규칙

오케스트레이터는 모든 팩토리 실행을 태스크의 방향성 비순환 그래프(DAG)로 반드시 분해해야 한다. 규칙:

1. 태스크는 반드시 정확히 하나의 담당 에이전트를 가져야 한다
2. 태스크는 반드시 명시적인 입력 및 출력 계약을 정의해야 한다
3. 태스크는 반드시 `depends_on` 참조를 통해 모든 의존성을 선언해야 한다
4. 태스크는 모호한 수용 기준을 포함해서는 안 된다

**태스크 스키마**:
```json
{
  "$id": "usff/task/v1",
  "type": "object",
  "required": ["task_id", "agent", "input", "acceptance_criteria", "depends_on"],
  "properties": {
    "task_id": { "type": "string", "pattern": "^TASK-[0-9]{4}$" },
    "agent": { "type": "string", "enum": ["spec", "architecture", "frontend", "backend", "qa", "devops", "review"] },
    "input": { "type": "object" },
    "acceptance_criteria": { "type": "array", "items": { "type": "string" } },
    "depends_on": { "type": "array", "items": { "type": "string" } },
    "max_retries": { "type": "integer", "default": 2 },
    "timeout_seconds": { "type": "integer" }
  }
}
```

### 5.2 병렬화 전략

```mermaid
gantt
    title 팩토리 실행 타임라인
    dateFormat  HH:mm
    axisFormat  %H:%M

    section 순차 게이트
    Spec 에이전트         :crit, spec, 00:00, 10m
    Architecture 에이전트 :crit, arch, after spec, 15m
    의사결정 엔진         :crit, de, after arch, 5m

    section 병렬 실행
    Frontend 에이전트     :fe, after de, 40m
    Backend 에이전트      :be, after de, 40m
    DevOps 에이전트       :do, after de, 30m

    section 품질 게이트
    QA 에이전트           :crit, qa, after fe be do, 20m
    Review 에이전트       :crit, rv, after qa, 10m
```

**규칙**:
- Spec → Architecture → 의사결정 엔진은 반드시 순차적으로 실행되어야 한다 (하드 의존성 체인)
- Frontend, Backend, DevOps는 의사결정 엔진 완료 후 반드시 병렬로 실행되어야 한다
- QA 에이전트는 세 병렬 에이전트가 모두 기본 산출물을 완료하기 전에 시작해서는 안 된다
- Review 에이전트는 QA 에이전트가 `TestReport`를 생성하기 전에 시작해서는 안 된다

### 5.3 실패 처리 전략

| 실패 유형 | 대응 |
|---|---|
| 에이전트 타임아웃 | `max_retries`까지 재시도; 소진 시 인간에게 에스컬레이션 |
| 테스트 실패 | 발신 에이전트에게 `FailureReport` 반환; 재시도 카운터 증가 |
| 스키마 검증 실패 | 즉시 태스크 거부; `SCHEMA_ERROR` 발행; 재시도 없음 |
| 신뢰도 점수 < 0.7 | `CLARIFICATION_REQUEST` 발행; 해당 브랜치에서 DAG 실행 일시 중지 |
| 보안 발견 (CRITICAL) | 즉시 파이프라인 차단; 인간에게 에스컬레이션; 진행 불가 |

### 5.4 재시도 로직

```mermaid
flowchart TD
    TASK[태스크 실행] --> RESULT{결과?}
    RESULT -->|통과| NEXT[다음 태스크]
    RESULT -->|실패| RETRY{retry_count\n< max_retries?}
    RETRY -->|예| INCREMENT[retry_count++] --> TASK
    RETRY -->|아니오| ESCALATE[에스컬레이션 큐]
    ESCALATE --> HUMAN{인간\n결정}
    HUMAN -->|통과 재정의| NEXT
    HUMAN -->|중단| ABORT[팩토리 실행 중단]
    HUMAN -->|수동 수정| TASK
```

### 5.5 에이전트 에스컬레이션 프로토콜

에이전트는 다음 상황에서 반드시 에스컬레이션해야 한다:
- `retry_count >= max_retries`
- 출력에서 신뢰도 점수가 0.70 아래로 떨어짐
- 사용 가능한 규칙으로 해결할 수 없는 충돌하는 요구사항 감지
- CRITICAL 심각도의 보안 발견

에스컬레이션 페이로드에는 반드시 다음이 포함되어야 한다:
```json
{
  "escalation_id": "ESC-0001",
  "task_id": "TASK-0012",
  "agent": "backend",
  "reason": "conflicting_requirements",
  "context": "...",
  "suggested_resolutions": [],
  "blocking_tasks": []
}
```

### 5.6 로깅 및 추적 가능성

- 모든 에이전트 실행은 반드시 JSON 형식의 구조화된 로그를 발행해야 한다
- 모든 로그 항목에는 반드시 `factory_run_id`, `task_id`, `agent`, `timestamp`, `level`이 포함되어야 한다
- 오케스트레이터는 전체 팩토리 실행에 대해 반드시 추가 전용(append-only) 이벤트 로그를 유지해야 한다
- 모든 에이전트 간 페이로드는 반드시 저장되고 `task_id`로 조회 가능해야 한다

---

## 6. 테스트 및 검증 프레임워크

### 6.1 필수 Red/Green TDD 정책

코드를 생성하는 모든 에이전트(Frontend, Backend)는 예외 없이 다음 사이클을 반드시 준수해야 한다:

1. **RED**: 원하는 동작을 정의하는 실패하는 테스트 작성
2. **RED 검증**: 테스트 러너가 반드시 예상된 이유로 테스트가 실패함을 확인해야 한다
3. **GREEN**: 테스트를 통과시키는 최소한의 코드 작성
4. **GREEN 검증**: 테스트 러너가 반드시 모든 테스트가 통과함을 확인해야 한다
5. **REFACTOR**: 동작을 변경하지 않고 코드 개선; 테스트는 반드시 계속 통과해야 한다

**강제**: QA 에이전트는 각 GREEN 커밋 이전에 git 커밋 이력에 최소 하나의 RED 커밋이 있는지 반드시 검증해야 한다. RED 단계를 건너뛴 에이전트의 출력은 반드시 거부되어야 한다.

### 6.2 테스트 커버리지 임계값

| 지표 | 최소 임계값 | 차단 여부 |
|---|---|---|
| 라인 커버리지 | 80% | 예 |
| 브랜치 커버리지 | 75% | 예 |
| 함수 커버리지 | 90% | 예 |
| 뮤테이션 점수 | 60% | 아니오 (경고) |

### 6.3 FE와 BE 간 계약 테스트

- Architecture 에이전트는 반드시 단일 진실 공급원으로 OpenAPI 3.1 계약을 생성해야 한다
- Backend 에이전트는 반드시 소비자 주도 계약 테스트(Pact 또는 동등한 도구)를 생성해야 한다
- Frontend 에이전트는 반드시 동일한 계약에 대한 공급자 테스트를 생성해야 한다
- QA 에이전트는 통합 테스트 전에 반드시 계약 검증을 먼저 실행해야 한다

```mermaid
sequenceDiagram
    participant ARCH as Architecture 에이전트
    participant BE as Backend 에이전트
    participant FE as Frontend 에이전트
    participant QA as QA 에이전트

    ARCH->>BE: OpenAPI 계약 (단일 진실 공급원)
    ARCH->>FE: OpenAPI 계약 (단일 진실 공급원)
    BE->>QA: 공급자 산출물 + 계약 테스트
    FE->>QA: 소비자 산출물 + 계약 테스트
    QA->>QA: Pact 검증 실행
    QA-->>BE: 계약 위반 리포트 (있는 경우)
    QA-->>FE: 계약 위반 리포트 (있는 경우)
```

### 6.4 통합 테스트

- 통합 테스트는 반드시 DevOps 에이전트가 프로비저닝한 임시 환경에서 실행되어야 한다
- 통합 테스트는 반드시 사용자 스토리의 모든 정상 경로와 정의된 오류 경로를 커버해야 한다
- 통합 테스트는 절대로 프로덕션 데이터나 프로덕션 인프라를 사용해서는 안 된다
- 데이터베이스 상태는 결정론적 시드 데이터를 사용하여 테스트 스위트 간에 반드시 초기화되어야 한다

### 6.5 산출물 수준 검증

Review 에이전트 수용 전, 모든 산출물은 반드시 다음을 통과해야 한다:
- 선언된 계약에 대한 모든 출력 파일의 스키마 검증
- 의존성 감사 (프로덕션 의존성에 MEDIUM 초과 CVE 없음)
- `forbidden_licenses` 제약 조건에 대한 라이선스 준수 확인
- 파일 크기 및 번들 분석 (프론트엔드 번들은 기본적으로 초기 로드 500KB gzip 미만이어야 한다)

### 6.6 정적 분석 및 보안 검사

| 도구 범주 | 필수 여부 | 트리거 |
|---|---|---|
| SAST (Semgrep / CodeQL) | 반드시 | 모든 산출물 |
| 시크릿 탐지 (Trufflehog / Gitleaks) | 반드시 | 모든 git 커밋 |
| 의존성 감사 (npm audit / Snyk) | 반드시 | 모든 산출물 |
| DAST (OWASP ZAP) | 권장 | 통합 환경 |
| 컨테이너 이미지 스캔 (Trivy) | 반드시 | 모든 Docker 이미지 |

---

## 7. 품질 관리 시스템

### 7.1 코드 리뷰 자동화

Review 에이전트는 모든 산출물을 다음 체크리스트에 대해 반드시 평가해야 한다:

- [ ] 모든 테스트 통과 (실패 무관용)
- [ ] 커버리지 임계값 충족
- [ ] 소스에 시크릿 또는 자격증명 없음
- [ ] 모든 I/O 경계에 구조화된 로깅 존재
- [ ] 출시 코드에 `TODO` 또는 `FIXME` 없음 (추적된 이슈로 전환)
- [ ] API 계약 준수 검증
- [ ] 감지된 모든 아키텍처 결정에 대해 ADR 작성

### 7.2 아키텍처 제약 강제

Review 에이전트는 다음을 반드시 검증해야 한다:
- 서비스 경계가 Architecture 에이전트가 정의한 `SystemDesign`과 일치함
- 교차 도메인 직접 데이터베이스 접근 없음 (도메인 A가 도메인 B의 테이블을 직접 쿼리해서는 안 된다)
- 의존성 방향이 정의된 레이어드 아키텍처와 일치함 (상향 의존성 없음)
- 모듈 그래프에 순환 의존성 없음

### 7.3 성능 임계값

| 지표 | 임계값 | 측정 방법 |
|---|---|---|
| API 응답 p50 | ≤ NFR.latency.p50_ms | 임시 환경 부하 테스트 |
| API 응답 p99 | ≤ NFR.latency.p99_ms | 임시 환경 부하 테스트 |
| 프론트엔드 초기 로드 (LCP) | ≤ 2.5초 | Lighthouse CI |
| 프론트엔드 번들 (초기) | ≤ 500KB gzip | 번들 분석기 |
| 데이터베이스 쿼리 p99 | ≤ 100ms | 쿼리 프로파일러 |

성능 임계값에 실패한 산출물은 반드시 프로파일링 데이터와 함께 담당 에이전트에게 반환되어야 한다.

### 7.4 보안 게이트

| 심각도 | 조치 |
|---|---|
| CRITICAL | 즉시 파이프라인 차단; 인간에게 에스컬레이션 |
| HIGH | 파이프라인 차단; 수정을 위한 에이전트 재시도 허용 |
| MEDIUM | 파이프라인 허용; 추적 이슈 생성 |
| LOW | 로깅; 추적 이슈 생성 |

### 7.5 관찰가능성 요구사항

출시되는 모든 산출물에는 반드시 다음이 포함되어야 한다:
- **메트릭**: Prometheus 호환 엔드포인트를 통해 노출된 요청률, 오류율, 지연시간 (RED 방법)
- **트레이싱**: OpenTelemetry SDK를 통한 분산 트레이싱 (서비스 경계를 넘어 트레이스 컨텍스트 전파)
- **로깅**: `trace_id`, `span_id`, `service`, `level`, `message`가 포함된 구조화된 JSON 로그
- **헬스체크**: 모든 HTTP 서비스의 `/health/live` 및 `/health/ready` 엔드포인트

---

## 8. 지식 레이어

### 8.1 Git 이력 사용 모델

- 모든 에이전트 커밋은 반드시 Conventional Commits 명세를 따라야 한다 (`feat:`, `fix:`, `test:`, `chore:`)
- RED 단계 테스트 커밋은 반드시 커밋 메시지에 `[red]`로 태그되어야 한다
- GREEN 단계 커밋은 반드시 커밋 메시지에 `[green]`으로 태그되어야 한다
- 에이전트는 RED/GREEN 이력을 스쿼시해서는 안 된다 — TDD 준수의 증거로 기능한다

### 8.2 문서화 표준

모든 팩토리 실행은 반드시 다음 문서 산출물을 생성해야 한다:

| 산출물 | 형식 | 담당 에이전트 |
|---|---|---|
| API 레퍼런스 | OpenAPI 3.1 | Architecture |
| 데이터 모델 | 엔티티-관계 다이어그램 (Mermaid) | Architecture |
| 배포 가이드 | Markdown | DevOps |
| ADR 인덱스 | `docs/adr/` 디렉토리 | Architecture, Review |
| 테스트 리포트 | JSON + Markdown 요약 | QA |
| 팩토리 실행 로그 | 추가 전용 JSONL | Orchestrator |

### 8.3 ADR 요구사항

다음 범주의 모든 결정에 대해 아키텍처 결정 기록(ADR)을 반드시 작성해야 한다:
- 기술 선택 (언어, 프레임워크, 데이터베이스, 클라우드 공급자)
- 아키텍처 패턴 (모놀리스 vs 마이크로서비스, 동기 vs 비동기)
- 보안 메커니즘 (인증 전략, 시크릿 관리 접근 방식)
- 데이터 영속성 전략

**ADR 템플릿**:
```markdown
# ADR-{id}: {제목}

**상태**: 제안됨 | 수용됨 | 폐기됨
**날짜**: {ISO-8601}
**에이전트**: {agent_name}

## 맥락
{이 결정이 필요했던 이유}

## 결정
{결정된 내용}

## 근거
{대안보다 이 옵션을 선택한 이유}

## 결과
{이로 인해 쉬워지거나 어려워지는 것}

## 검토된 대안
- {대안 1}: {거부 이유}
- {대안 2}: {거부 이유}
```

### 8.4 에이전트의 문서 컨텍스트 활용 방법

- 모든 에이전트 호출에는 반드시 현재 `SystemDesign` 문서가 컨텍스트로 포함되어야 한다
- 모든 에이전트는 결정을 내리기 전 현재 팩토리 실행에서 생성된 모든 ADR을 반드시 읽어야 한다
- 에이전트는 이전 ADR에 의해 결정이 제약된 경우 출력에 반드시 `ADR-{id}`를 참조해야 한다
- 오케스트레이터는 각 태스크 경계에서 에이전트 컨텍스트에 전체 ADR 인덱스를 반드시 주입해야 한다

---

## 9. 인프라 레이어

### 9.1 환경 프로비저닝

DevOps 에이전트는 다음 환경을 반드시 프로비저닝해야 한다:

| 환경 | 목적 | 수명 | 데이터 |
|---|---|---|---|
| `ephemeral-qa` | QA 에이전트 테스트 실행 | 팩토리 실행 기간 | 시드됨, 격리됨 |
| `staging` | 프로덕션 전 검증 | 영구 | 익명화된 프로덕션 유사 데이터 |
| `production` | 라이브 서비스 | 영구 | 실제 데이터 |

모든 환경은 반드시 Infrastructure-as-Code(IaC)를 통해 프로비저닝되어야 한다. 수동 콘솔 변경은 금지된다.

### 9.2 CI/CD 요구사항

DevOps 에이전트는 다음을 수행하는 CI/CD 파이프라인 설정을 반드시 생성해야 한다:
- main 브랜치의 모든 커밋에서 트리거
- 전체 테스트 스위트 실행 (단위 → 통합 → 계약 → E2E)
- 정적 분석 및 보안 스캔 실행
- 불변 태그(git SHA)로 컨테이너 이미지 빌드 및 게시
- 그린 파이프라인에서 스테이징에 자동 배포
- 프로덕션 배포 전 명시적 승인 게이트 필요
- 파이프라인 메트릭(소요시간, 성공률)을 관찰가능성 스택에 게시

### 9.3 에이전트를 위한 임시 환경

- QA 에이전트는 반드시 보안 주입(소스에 절대 포함하지 않음)을 통해 임시 환경 자격증명을 받아야 한다
- 임시 환경은 팩토리 실행 완료 후(통과 또는 실패) 반드시 자동으로 삭제되어야 한다
- 임시 환경은 반드시 스테이징 및 프로덕션과 네트워크 격리되어야 한다
- 임시 환경 프로비저닝은 반드시 5분 이내에 완료되어야 한다

### 9.4 리소스 격리

- 각 팩토리 실행은 반드시 격리된 네임스페이스(Kubernetes 네임스페이스 또는 동등한 것)에서 실행되어야 한다
- 에이전트는 팩토리 실행 간에 파일시스템 상태를 공유해서는 안 된다
- 에이전트 리소스 한도는 반드시 강제되어야 한다: 기본적으로 에이전트당 CPU ≤ 4코어, 메모리 ≤ 8GB

### 9.5 시크릿 관리

- 시크릿은 반드시 전용 시크릿 관리자(HashiCorp Vault, AWS Secrets Manager 또는 GCP Secret Manager)에 저장되어야 한다
- 에이전트는 반드시 런타임에 시크릿 관리자의 환경 변수 주입을 통해 시크릿을 가져와야 한다
- 시크릿은 절대로 로깅, git 커밋, 산출물 포함이 되어서는 안 된다
- 시크릿은 반드시 팩토리 실행의 환경 프로비저닝마다 교체되어야 한다

### 9.6 롤백 전략

- 모든 프로덕션 배포는 반드시 원자적이어야 한다 (블루/그린 또는 카나리)
- 데이터 마이그레이션 없이 5분 이내에 롤백을 실행할 수 있어야 한다
- DevOps 에이전트는 반드시 배포 가이드에 롤백 런북을 정의해야 한다
- 배포 후 10분 이내에 오류율이 1%를 초과하면 자동 롤백이 반드시 트리거되어야 한다

---

## 10. 확장성

### 10.1 새 에이전트 추가

팩토리에 새 에이전트 유형을 추가하려면:

1. 다음 인터페이스를 따르는 새 에이전트 스펙을 정의한다:
```typescript
interface AgentSpec {
  name: string;
  version: string;
  input_schema: JSONSchema;
  output_schema: JSONSchema;
  tools: ToolReference[];
  escalation_triggers: EscalationTrigger[];
  max_retries: number;
  timeout_seconds: number;
}
```
2. `agent-registry.json` 매니페스트에 에이전트를 등록한다
3. 의존성 선언을 통해 DAG에서 에이전트의 위치를 정의한다
4. 에이전트의 입력/출력 계약에 대한 통합 테스트를 작성한다
5. 새 ADR에 에이전트를 문서화한다

### 10.2 새 기술 스택 추가

새 기술 스택은 반드시 의사결정 엔진의 규칙 테이블을 통해 통합되어야 한다:

1. 언어, 프레임워크, 데이터베이스 선택 매트릭스에 새 행을 추가한다
2. 의사결정 엔진 설정에 결정 규칙을 작성한다 (YAML 형식)
3. QA 에이전트에 스택별 테스트 러너 설정을 추가한다
4. QA 에이전트에 스택별 린터 및 정적 분석 도구를 추가한다
5. 새 스택을 단대단으로 실행하는 팩토리 실행 통합 테스트를 최소 한 건 작성한다

### 10.3 플러그인 시스템 요구사항

팩토리는 핵심 에이전트 코드를 수정하지 않고 에이전트 동작을 확장하는 플러그인을 반드시 지원해야 한다:

- 플러그인은 반드시 `hook_points`를 선언해야 한다: `pre_task`, `post_task`, `on_failure`, `on_escalation`
- 플러그인은 반드시 샌드박스 처리되어야 하며 다른 에이전트의 내부 상태에 접근해서는 안 된다
- 플러그인 실행 실패는 메인 파이프라인을 차단해서는 안 된다 (명시적으로 게이트로 설정되지 않는 한 플러그인은 권고 사항)
- 플러그인은 반드시 버전이 지정되고 팩토리의 플러그인 레지스트리에 등록되어야 한다

**플러그인 인터페이스**:
```typescript
interface FactoryPlugin {
  name: string;
  version: string;
  hooks: {
    pre_task?: (task: Task, context: FactoryContext) => Promise<void>;
    post_task?: (task: Task, result: TaskResult, context: FactoryContext) => Promise<void>;
    on_failure?: (task: Task, error: FactoryError, context: FactoryContext) => Promise<void>;
    on_escalation?: (escalation: Escalation, context: FactoryContext) => Promise<void>;
  };
}
```

### 10.4 버전 관리 전략

- 팩토리 프레임워크 자체는 반드시 시맨틱 버저닝(MAJOR.MINOR.PATCH)을 따라야 한다
- MAJOR 버전 증가: 입력 계약 스키마 또는 에이전트 인터페이스의 브레이킹 체인지
- MINOR 버전 증가: 새 에이전트 유형, 새 결정 규칙, 새 기술 스택 지원
- PATCH 버전 증가: 버그 수정, 성능 개선, 규칙 개선
- 모든 에이전트 출력 산출물은 반드시 생성한 팩토리 버전을 포함해야 한다
- 입력 스키마는 반드시 동일한 MAJOR 버전 내에서 하위 호환성을 유지해야 한다

---

## 부록 A: 팩토리 실행 상태 머신

```mermaid
stateDiagram-v2
    [*] --> 대기중: 팩토리 실행 생성됨
    대기중 --> 검증중: 입력 수신
    검증중 --> 실패: 스키마 검증 오류
    검증중 --> 명세작성중: 스키마 유효
    명세작성중 --> 에스컬레이션됨: 신뢰도 < 0.70
    명세작성중 --> 설계중: ProductSpec 생성됨
    설계중 --> 선택중: SystemDesign 생성됨
    선택중 --> 빌드중: TechStackDecision 생성됨
    빌드중 --> 테스트중: 모든 에이전트 산출물 생성됨
    테스트중 --> 빌드중: 테스트 실패 (재시도)
    테스트중 --> 에스컬레이션됨: 최대 재시도 초과
    테스트중 --> 리뷰중: 모든 테스트 통과
    리뷰중 --> 빌드중: 리뷰 거부 (재시도)
    리뷰중 --> 에스컬레이션됨: 최대 재시도 초과
    리뷰중 --> 완료: 리뷰 통과
    에스컬레이션됨 --> 빌드중: 인간 해결
    에스컬레이션됨 --> 중단됨: 인간 중단
    완료 --> [*]
    실패 --> [*]
    중단됨 --> [*]
```

---

## 부록 B: 용어 사전

| 용어 | 정의 |
|---|---|
| **팩토리 실행** | 하나의 `IdeaInput`에 대한 USFF 파이프라인의 단일 단대단 실행 |
| **에이전트** | 소프트웨어 생산의 특정 단계를 담당하는 자율 단위 |
| **오케스트레이터** | 태스크의 DAG와 에이전트 조율을 관리하는 중앙 컨트롤러 |
| **DAG** | 방향성 비순환 그래프 — 팩토리 실행에서 태스크의 의존성 구조 |
| **ADR** | 아키텍처 결정 기록 — 중요한 아키텍처 선택을 기록하는 문서 |
| **TDD Red/Green** | 테스트 주도 개발 사이클: 실패하는 테스트 작성 → 테스트 통과시키기 |
| **계약 테스트** | 두 시스템(FE/BE) 간의 인터페이스가 공유 계약과 일치하는지 검증하는 테스트 |
| **임시 환경** | 단일 팩토리 실행을 위해 생성된 단기간의 격리된 인프라 환경 |
| **에스컬레이션** | 해결 불가능한 에이전트 실패를 인간 리뷰로 라우팅하는 프로세스 |
| **IaC** | Infrastructure-as-Code — 버전 관리된 설정 파일을 통해 정의되고 관리되는 인프라 |
