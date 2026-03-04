# SPEC.md — Universal Software Factory Framework (USFF)

**Version**: 1.0.0
**Status**: Draft — Implementation-Ready
**Classification**: Internal Technical Specification

---

## Table of Contents

1. [System Vision](#1-system-vision)
2. [Input Contract](#2-input-contract)
3. [Decision Engine](#3-decision-engine)
4. [Agent Architecture](#4-agent-architecture)
5. [Orchestration Model](#5-orchestration-model)
6. [Testing & Verification Framework](#6-testing--verification-framework)
7. [Quality Control System](#7-quality-control-system)
8. [Knowledge Layer](#8-knowledge-layer)
9. [Infrastructure Layer](#9-infrastructure-layer)
10. [Extensibility](#10-extensibility)

---

## 1. System Vision

### 1.1 Definition of Factory Model

The **Universal Software Factory Framework (USFF)** is an autonomous software production system that accepts structured idea inputs and produces deployable, production-ready software artifacts. The system does not build a single application — it is a factory that builds applications.

The Factory Model is defined as:

> A structured pipeline of specialized autonomous agents, governed by a central orchestrator, operating under strict quality gates and TDD contracts, that transforms a human-readable idea specification into a fully deployable software product.

This model is inspired by manufacturing principles:
- **Workers** → Specialized AI agents (Spec, Architecture, Frontend, Backend, QA, DevOps, Review)
- **Work Instructions** → Structured task payloads with acceptance criteria
- **Quality Inspection** → Mandatory TDD gates and QA agent verification
- **Process Management** → Orchestrator coordinating parallel and sequential workflows
- **Records** → ADRs, git history, structured logs, and documentation artifacts

### 1.2 Core Philosophy

1. **Specification is leverage.** Vague inputs produce unacceptable outputs at scale. Every agent consumes structured, unambiguous inputs.
2. **TDD is mandatory, not optional.** No code artifact is accepted without a passing Red/Green test cycle. Tests are written before implementation.
3. **Parallelism is default.** Independent agents run concurrently unless an explicit dependency graph prevents it.
4. **Human escalation is a safety valve.** When agents cannot resolve conflict or confidence drops below threshold, the system escalates to a human reviewer.
5. **Every decision is recorded.** All architectural and technology decisions are captured as ADRs in the Knowledge Layer.

### 1.3 High-Level Architecture Overview

```mermaid
flowchart TD
    INPUT["Idea Input\n(JSON Schema)"] --> ORCHESTRATOR["Orchestrator\n(Factory Controller)"]

    ORCHESTRATOR --> SPEC_AGENT["Spec Agent\n(Requirements Analysis)"]
    SPEC_AGENT --> ARCH_AGENT["Architecture Agent\n(Tech Stack + System Design)"]

    ARCH_AGENT --> DECISION_ENGINE["Decision Engine\n(Stack Selection)"]
    DECISION_ENGINE --> TASK_QUEUE["Task Queue\n(Parallelized Work Units)"]

    TASK_QUEUE --> FE_AGENT["Frontend Agent"]
    TASK_QUEUE --> BE_AGENT["Backend Agent"]
    TASK_QUEUE --> DEVOPS_AGENT["DevOps Agent"]

    FE_AGENT --> QA_AGENT["QA / Test Agent"]
    BE_AGENT --> QA_AGENT
    DEVOPS_AGENT --> QA_AGENT

    QA_AGENT --> REVIEW_AGENT["Review Agent\n(Gate Enforcement)"]
    REVIEW_AGENT -->|PASS| ARTIFACT["Deployable Artifact"]
    REVIEW_AGENT -->|FAIL| TASK_QUEUE

    ARTIFACT --> KNOWLEDGE["Knowledge Layer\n(ADR + Docs + Logs)"]
```

---

## 2. Input Contract

### 2.1 Idea Input Schema

All factory invocations MUST begin with a structured `IdeaInput` object conforming to the following JSON Schema:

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
      "description": "Human-readable description of the product idea."
    },
    "product_type": {
      "type": "string",
      "enum": ["web_app", "mobile_app", "api_service", "cli_tool", "data_pipeline", "embedded", "platform"]
    },
    "target_users": {
      "type": "array",
      "minItems": 1,
      "items": { "type": "string" },
      "description": "Primary user personas (e.g., 'B2B SaaS customers', 'developers', 'end consumers')."
    },
    "core_features": {
      "type": "array",
      "minItems": 1,
      "maxItems": 20,
      "items": { "type": "string" },
      "description": "List of essential features the product must deliver."
    }
  }
}
```

### 2.2 Business Requirements Schema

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

### 2.3 Non-Functional Requirements Schema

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

### 2.4 Constraints Schema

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

## 3. Decision Engine

The Decision Engine is a deterministic rule-based system that consumes the validated Input Contract and produces a `TechStackDecision` object. It MUST NOT make stochastic decisions. Every rule MUST have a documented rationale.

### 3.1 Language Selection Matrix

| Product Type | Real-Time | Scale | Primary Language | Rationale |
|---|---|---|---|---|
| web_app | false | < 10k RPS | TypeScript | Ecosystem maturity, full-stack sharing |
| web_app | true | any | TypeScript + Go | TS for UI layer, Go for real-time service |
| api_service | false | < 5k RPS | Python or TypeScript | Rapid iteration, rich library support |
| api_service | false | > 5k RPS | Go or Rust | Performance, low GC overhead |
| api_service | true | any | Go | Goroutines for concurrent connections |
| data_pipeline | any | any | Python | Ecosystem (pandas, spark, dbt) |
| cli_tool | any | any | Go or Rust | Single binary distribution |
| embedded | any | any | Rust | Memory safety, no runtime |

### 3.2 Framework Selection Matrix

| Language | Product Type | Framework | Rationale |
|---|---|---|---|
| TypeScript | web_app (FE) | Next.js | SSR/SSG, App Router, Vercel ecosystem |
| TypeScript | web_app (FE) | React + Vite | SPA when SSR not required |
| TypeScript | api_service | Hono or Fastify | Performance, minimal overhead |
| Python | api_service | FastAPI | Async, OpenAPI auto-generation |
| Go | api_service | Chi or Gin | Lightweight, idiomatic |
| Rust | api_service | Axum | Type-safe, async |

### 3.3 Architecture Pattern Decision

```mermaid
flowchart TD
    A[Start] --> B{team_size > 5\nAND peak_users > 50k?}
    B -->|Yes| C{independent_scaling\nrequired per domain?}
    B -->|No| MONOLITH["Modular Monolith\n(recommended default)"]
    C -->|Yes| MICRO["Microservices\n(domain-driven split)"]
    C -->|No| MODULAR_MONO["Modular Monolith\n(clear module boundaries)"]
    MICRO --> EVENT{real_time_required?}
    EVENT -->|Yes| EVENT_DRIVEN["Event-Driven\n(Kafka/NATS backbone)"]
    EVENT -->|No| REST_GRPC["REST or gRPC\n(per contract)"]
```

**Rule**: The factory MUST default to modular monolith unless two or more of the following are true:
- Peak users exceed 50,000 concurrent
- Team size exceeds 5 engineers
- Independent deployment of domains is a stated requirement

### 3.4 Database Selection Matrix

| Data Model | Consistency | Scale | Database | Rationale |
|---|---|---|---|---|
| Relational | Strong | Any | PostgreSQL | ACID, JSON support, ecosystem |
| Document | Eventual | High write | MongoDB | Flexible schema, horizontal scale |
| Key-Value | Eventual | Very high | Redis | Sub-ms latency, caching layer |
| Time-Series | Eventual | High ingest | TimescaleDB | Postgres extension, familiar |
| Graph | Strong | Medium | Neo4j | Relationship traversal |
| Search | Eventual | Any | Elasticsearch | Full-text, analytics |

**Rule**: PostgreSQL MUST be the default unless a documented requirement explicitly disqualifies it.

### 3.5 Frontend Framework Selection

```mermaid
flowchart TD
    A[Frontend Required?] -->|No| SKIP[Skip FE Agent]
    A -->|Yes| B{product_type}
    B --> WEB[web_app]
    B --> MOBILE[mobile_app]
    WEB --> C{SEO required\nOR offline_support?}
    C -->|SSR needed| NEXTJS[Next.js App Router]
    C -->|SPA sufficient| VITE[React + Vite]
    MOBILE --> D{cross_platform?}
    D -->|Yes| RN[React Native + Expo]
    D -->|No| NATIVE[Platform-native spec required]
```

### 3.6 Cloud Provider Selection Matrix

| Constraint | Provider | Rationale |
|---|---|---|
| data_residency: eu_only | AWS eu-central-1 or GCP europe-west | GDPR compliance |
| data_residency: on_premise | Kubernetes on bare metal | Full control |
| budget_tier: free_tier | Vercel + Supabase + Railway | Zero infra cost |
| compliance: hipaa | AWS GovCloud | HIPAA-eligible services |
| existing_infrastructure: gcp | GCP | Avoid multi-cloud complexity |
| default | AWS | Broadest service coverage |

---

## 4. Agent Architecture

Each agent is an autonomous unit with a defined interface. Agents communicate via structured payloads through the Orchestrator's task queue. An agent MUST NOT directly call another agent.

### 4.1 Spec Agent

**Purpose**: Transforms raw `IdeaInput` into a structured `ProductSpec`.

| Attribute | Definition |
|---|---|
| **Input** | `IdeaInput`, `BusinessRequirements`, `NFR`, `Constraints` |
| **Output** | `ProductSpec` (user stories, domain model, API surface outline) |
| **Tools** | LLM completion, JSON schema validator, duplicate feature detector |
| **Feedback Loop** | If output confidence < 0.85, emit `CLARIFICATION_REQUEST` to orchestrator |

**Responsibilities**:
- MUST produce INVEST-compliant user stories for every core feature
- MUST identify domain entities and their relationships
- MUST flag ambiguous or conflicting requirements before proceeding
- MUST NOT proceed if required fields are missing from input schema

**Output Schema** (`ProductSpec`):
```json
{
  "user_stories": [{ "id": "US-001", "as_a": "", "i_want": "", "so_that": "", "acceptance_criteria": [] }],
  "domain_model": { "entities": [], "relationships": [] },
  "api_surface": { "endpoints": [], "events": [] },
  "risks": [],
  "confidence_score": 0.95
}
```

### 4.2 Architecture Agent

**Purpose**: Consumes `ProductSpec` + `TechStackDecision` to produce a `SystemDesign`.

| Attribute | Definition |
|---|---|
| **Input** | `ProductSpec`, `TechStackDecision` |
| **Output** | `SystemDesign` (component diagram, data flow, service contracts) |
| **Tools** | Mermaid diagram generator, OpenAPI spec generator, ADR writer |
| **Feedback Loop** | Review Agent may reject design; agent MUST revise within 2 retries |

**Responsibilities**:
- MUST produce an OpenAPI 3.1 contract for all HTTP surfaces
- MUST produce an AsyncAPI contract if events are present
- MUST write one ADR per major architectural decision
- MUST define service boundaries and data ownership per domain

### 4.3 Frontend Agent

**Purpose**: Implements all UI components, pages, and client-side logic.

| Attribute | Definition |
|---|---|
| **Input** | `SystemDesign`, selected frontend framework, component spec |
| **Output** | Frontend source tree with passing unit tests |
| **Tools** | File writer, test runner (Vitest/Jest), linter (ESLint + Prettier) |
| **Feedback Loop** | QA Agent runs E2E; failures are returned as structured diff reports |

**Responsibilities**:
- MUST write failing tests (Red) before implementing each component
- MUST implement component until tests pass (Green)
- MUST NOT ship a component with < 80% branch coverage
- MUST consume only the API contract defined by Architecture Agent
- MUST follow the design token system established in `SystemDesign`

### 4.4 Backend Agent

**Purpose**: Implements all API endpoints, business logic, and data access layers.

| Attribute | Definition |
|---|---|
| **Input** | `SystemDesign`, OpenAPI contract, database schema |
| **Output** | Backend source tree with passing unit and integration tests |
| **Tools** | File writer, test runner, database migration tool, linter |
| **Feedback Loop** | QA Agent runs contract tests; failures returned as structured violations |

**Responsibilities**:
- MUST implement against the OpenAPI contract without deviation
- MUST write failing unit tests before each handler/service implementation
- MUST write integration tests for all database interactions
- MUST NOT hardcode credentials, secrets, or environment-specific values
- MUST implement structured logging on every request/response cycle

### 4.5 QA / Test Agent

**Purpose**: Executes all test suites and enforces pass/fail gates across all agents.

| Attribute | Definition |
|---|---|
| **Input** | Source artifacts from FE, BE, DevOps agents |
| **Output** | `TestReport` with pass/fail per test suite, coverage metrics |
| **Tools** | Test runner orchestrator, coverage reporter, contract test runner (Pact), security scanner |
| **Feedback Loop** | On failure, emits structured `FailureReport` with diff context back to originating agent |

**Responsibilities**:
- MUST block pipeline if any test suite reports failure
- MUST enforce minimum 80% line coverage on all new code
- MUST run contract tests between FE and BE before integration tests
- MUST run static security analysis (Semgrep or equivalent) on every artifact
- MUST produce a machine-readable `TestReport` for the Review Agent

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

### 4.6 DevOps Agent

**Purpose**: Provisions infrastructure, CI/CD pipelines, and deployment configuration.

| Attribute | Definition |
|---|---|
| **Input** | `SystemDesign`, `TechStackDecision`, cloud provider selection |
| **Output** | IaC files (Terraform/Pulumi), CI/CD pipeline config, container definitions |
| **Tools** | Terraform generator, Dockerfile writer, GitHub Actions / GitLab CI writer |
| **Feedback Loop** | Plan validation failures returned as structured errors |

**Responsibilities**:
- MUST produce `terraform plan` or equivalent dry-run output before any apply
- MUST NOT apply infrastructure changes without explicit orchestrator approval flag
- MUST provision ephemeral environments for QA Agent test execution
- MUST configure secret management (Vault, AWS Secrets Manager, or equivalent)
- MUST define rollback strategy in deployment config

### 4.7 Review Agent

**Purpose**: Final quality gate before artifact is accepted as production-ready.

| Attribute | Definition |
|---|---|
| **Input** | All agent outputs + `TestReport` |
| **Output** | `ReviewDecision` (PASS / FAIL with justification) |
| **Tools** | Diff analyzer, architecture constraint validator, performance threshold checker |
| **Feedback Loop** | FAIL routes specific artifacts back to responsible agent with structured diff |

**Responsibilities**:
- MUST reject artifacts with failing tests regardless of other signals
- MUST verify API contract compliance between FE and BE artifacts
- MUST validate that all ADRs have been written for detected architectural decisions
- MUST check that no secret or credential appears in any source artifact
- MUST verify observability instrumentation is present (metrics, traces, logs)

---

## 5. Orchestration Model

### 5.1 Task Decomposition Rules

The Orchestrator MUST decompose every factory run into a directed acyclic graph (DAG) of tasks. Rules:

1. A task MUST have exactly one responsible agent
2. A task MUST define explicit input and output contracts
3. A task MUST declare all dependencies via `depends_on` references
4. A task MUST NOT contain ambiguous acceptance criteria

**Task Schema**:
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

### 5.2 Parallelization Strategy

```mermaid
gantt
    title Factory Execution Timeline
    dateFormat  HH:mm
    axisFormat  %H:%M

    section Sequential Gate
    Spec Agent         :crit, spec, 00:00, 10m
    Architecture Agent :crit, arch, after spec, 15m
    Decision Engine    :crit, de, after arch, 5m

    section Parallel Execution
    Frontend Agent     :fe, after de, 40m
    Backend Agent      :be, after de, 40m
    DevOps Agent       :do, after de, 30m

    section Quality Gate
    QA Agent           :crit, qa, after fe be do, 20m
    Review Agent       :crit, rv, after qa, 10m
```

**Rules**:
- Spec → Architecture → Decision Engine MUST run sequentially (hard dependency chain)
- Frontend, Backend, DevOps MUST run in parallel after Decision Engine completes
- QA Agent MUST NOT start until all three parallel agents have completed their primary artifact
- Review Agent MUST NOT start until QA Agent produces a `TestReport`

### 5.3 Failure Handling Strategy

| Failure Type | Response |
|---|---|
| Agent timeout | Retry up to `max_retries`; if exhausted, escalate to human |
| Test failure | Return `FailureReport` to originating agent; increment retry counter |
| Schema validation failure | Reject task immediately; emit `SCHEMA_ERROR`; do not retry |
| Confidence score < 0.7 | Emit `CLARIFICATION_REQUEST`; pause DAG execution at that branch |
| Security finding (CRITICAL) | Block pipeline immediately; escalate to human; do not proceed |

### 5.4 Retry Logic

```mermaid
flowchart TD
    TASK[Task Execution] --> RESULT{Result?}
    RESULT -->|PASS| NEXT[Next Task]
    RESULT -->|FAIL| RETRY{retry_count\n< max_retries?}
    RETRY -->|Yes| INCREMENT[retry_count++] --> TASK
    RETRY -->|No| ESCALATE[Escalation Queue]
    ESCALATE --> HUMAN{Human\nDecision}
    HUMAN -->|Override PASS| NEXT
    HUMAN -->|Abort| ABORT[Factory Run Aborted]
    HUMAN -->|Manual Fix| TASK
```

### 5.5 Agent Escalation Protocol

An agent MUST escalate when:
- `retry_count >= max_retries`
- Confidence score drops below 0.70 on any output
- Conflicting requirements detected that cannot be resolved by available rules
- Security finding of CRITICAL severity

Escalation payload MUST include:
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

### 5.6 Logging and Traceability

- Every agent execution MUST emit structured logs in JSON format
- Every log entry MUST include `factory_run_id`, `task_id`, `agent`, `timestamp`, `level`
- The Orchestrator MUST maintain an append-only event log for the entire factory run
- All inter-agent payloads MUST be stored and addressable by `task_id`

---

## 6. Testing & Verification Framework

### 6.1 Mandatory Red/Green TDD Policy

All code-generating agents (Frontend, Backend) MUST adhere to the following cycle without exception:

1. **RED**: Write a failing test that defines desired behavior
2. **Verify RED**: Test runner MUST confirm the test fails for the expected reason
3. **GREEN**: Write minimum code to make the test pass
4. **Verify GREEN**: Test runner MUST confirm all tests pass
5. **REFACTOR**: Improve code without changing behavior; tests MUST remain green

**Enforcement**: The QA Agent MUST verify the git commit history contains at least one RED commit before each GREEN commit. Agents that skip the RED phase MUST have their output rejected.

### 6.2 Test Coverage Thresholds

| Metric | Minimum Threshold | Blocking |
|---|---|---|
| Line coverage | 80% | Yes |
| Branch coverage | 75% | Yes |
| Function coverage | 90% | Yes |
| Mutation score | 60% | No (warning) |

### 6.3 Contract Testing Between FE and BE

- The Architecture Agent MUST produce an OpenAPI 3.1 contract as the single source of truth
- The Backend Agent MUST generate consumer-driven contract tests (Pact or equivalent)
- The Frontend Agent MUST generate provider tests against the same contract
- The QA Agent MUST run contract verification before any integration test

```mermaid
sequenceDiagram
    participant ARCH as Architecture Agent
    participant BE as Backend Agent
    participant FE as Frontend Agent
    participant QA as QA Agent

    ARCH->>BE: OpenAPI Contract (source of truth)
    ARCH->>FE: OpenAPI Contract (source of truth)
    BE->>QA: Provider artifact + contract tests
    FE->>QA: Consumer artifact + contract tests
    QA->>QA: Run Pact verification
    QA-->>BE: Contract violation report (if any)
    QA-->>FE: Contract violation report (if any)
```

### 6.4 Integration Testing

- Integration tests MUST run against ephemeral environments provisioned by the DevOps Agent
- Integration tests MUST cover all happy paths and defined error paths in user stories
- Integration tests MUST NOT use production data or production infrastructure
- Database state MUST be reset between test suites using deterministic seed data

### 6.5 Artifact-Level Validation

Before Review Agent acceptance, every artifact MUST pass:
- Schema validation of all output files against their declared contracts
- Dependency audit (no known CVE > MEDIUM in production dependencies)
- License compliance check against `forbidden_licenses` constraint
- File size and bundle analysis (frontend bundles MUST be < 500KB gzipped initial load by default)

### 6.6 Static Analysis and Security Checks

| Tool Category | Required | Trigger |
|---|---|---|
| SAST (Semgrep / CodeQL) | MUST | Every artifact |
| Secret detection (Trufflehog / Gitleaks) | MUST | Every git commit |
| Dependency audit (npm audit / Snyk) | MUST | Every artifact |
| DAST (OWASP ZAP) | SHOULD | Integration environment |
| Container image scan (Trivy) | MUST | Every Docker image |

---

## 7. Quality Control System

### 7.1 Code Review Automation

The Review Agent MUST evaluate every artifact against the following checklist:

- [ ] All tests pass (zero tolerance for failures)
- [ ] Coverage thresholds met
- [ ] No secrets or credentials in source
- [ ] Structured logging present on all I/O boundaries
- [ ] No `TODO` or `FIXME` in shipped code (converted to tracked issues)
- [ ] API contract compliance verified
- [ ] ADRs written for all detected architectural decisions

### 7.2 Architectural Constraint Enforcement

The Review Agent MUST verify:
- Service boundaries match the `SystemDesign` defined by Architecture Agent
- No cross-domain direct database access (domain A MUST NOT query domain B's tables directly)
- Dependency direction matches defined layered architecture (no upward dependencies)
- No circular dependencies in module graph

### 7.3 Performance Thresholds

| Metric | Threshold | Measurement Method |
|---|---|---|
| API response p50 | ≤ NFR.latency.p50_ms | Load test in ephemeral env |
| API response p99 | ≤ NFR.latency.p99_ms | Load test in ephemeral env |
| Frontend initial load (LCP) | ≤ 2.5s | Lighthouse CI |
| Frontend bundle (initial) | ≤ 500KB gzipped | Bundle analyzer |
| Database query p99 | ≤ 100ms | Query profiler |

Artifacts failing performance thresholds MUST be returned to the responsible agent with profiling data attached.

### 7.4 Security Gates

| Severity | Action |
|---|---|
| CRITICAL | Block pipeline immediately; escalate to human |
| HIGH | Block pipeline; allow agent retry with fix |
| MEDIUM | Allow pipeline; create tracked issue |
| LOW | Log; create tracked issue |

### 7.5 Observability Requirements

Every shipped artifact MUST include:
- **Metrics**: Request rate, error rate, latency (RED method) exposed via Prometheus-compatible endpoint
- **Tracing**: Distributed traces via OpenTelemetry SDK (trace context propagated across service boundaries)
- **Logging**: Structured JSON logs with `trace_id`, `span_id`, `service`, `level`, `message`
- **Health checks**: `/health/live` and `/health/ready` endpoints on all HTTP services

---

## 8. Knowledge Layer

### 8.1 Git History Usage Model

- Every agent commit MUST follow Conventional Commits specification (`feat:`, `fix:`, `test:`, `chore:`)
- The RED phase test commit MUST be tagged with `[red]` in the commit message
- The GREEN phase commit MUST be tagged with `[green]` in the commit message
- Agents MUST NOT squash RED/GREEN history — it serves as evidence of TDD compliance

### 8.2 Documentation Standards

Every factory run MUST produce the following documentation artifacts:

| Artifact | Format | Owner Agent |
|---|---|---|
| API Reference | OpenAPI 3.1 | Architecture |
| Data Model | Entity-Relationship Diagram (Mermaid) | Architecture |
| Deployment Guide | Markdown | DevOps |
| ADR Index | `docs/adr/` directory | Architecture, Review |
| Test Report | JSON + Markdown summary | QA |
| Factory Run Log | Append-only JSONL | Orchestrator |

### 8.3 ADR Requirements

An Architecture Decision Record MUST be created for every decision in the following categories:
- Technology selection (language, framework, database, cloud provider)
- Architecture pattern (monolith vs microservices, sync vs async)
- Security mechanism (auth strategy, secret management approach)
- Data persistence strategy

**ADR Template**:
```markdown
# ADR-{id}: {title}

**Status**: Proposed | Accepted | Deprecated
**Date**: {ISO-8601}
**Agent**: {agent_name}

## Context
{Why this decision was necessary}

## Decision
{What was decided}

## Rationale
{Why this option was chosen over alternatives}

## Consequences
{What becomes easier or harder as a result}

## Alternatives Considered
- {Alternative 1}: {why rejected}
- {Alternative 2}: {why rejected}
```

### 8.4 How Agents Use Documentation as Context

- Every agent invocation MUST include the current `SystemDesign` document as context
- Every agent MUST read all ADRs created in the current factory run before making decisions
- Agents MUST reference `ADR-{id}` in their output when a decision was constrained by a prior ADR
- The Orchestrator MUST inject the full ADR index into agent context at each task boundary

---

## 9. Infrastructure Layer

### 9.1 Environment Provisioning

The DevOps Agent MUST provision the following environments:

| Environment | Purpose | Lifetime | Data |
|---|---|---|---|
| `ephemeral-qa` | QA Agent test execution | Duration of factory run | Seeded, isolated |
| `staging` | Pre-production validation | Persistent | Anonymized production-like |
| `production` | Live service | Persistent | Real |

All environments MUST be provisioned via Infrastructure-as-Code (IaC). Manual console changes are prohibited.

### 9.2 CI/CD Requirements

The DevOps Agent MUST produce a CI/CD pipeline configuration that:
- Triggers on every commit to main branch
- Executes the full test suite (unit → integration → contract → E2E)
- Runs static analysis and security scans
- Builds and publishes container images with immutable tags (git SHA)
- Deploys to staging automatically on green pipeline
- Requires explicit approval gate before production deployment
- Publishes pipeline metrics (duration, success rate) to observability stack

### 9.3 Ephemeral Environments for Agents

- The QA Agent MUST receive ephemeral environment credentials via secure injection (never in source)
- Ephemeral environments MUST be torn down automatically after the factory run completes (pass or fail)
- Ephemeral environments MUST be network-isolated from staging and production
- Ephemeral environment provisioning MUST complete within 5 minutes

### 9.4 Resource Isolation

- Each factory run MUST execute in an isolated namespace (Kubernetes namespace or equivalent)
- Agents MUST NOT share filesystem state across factory runs
- Agent resource limits MUST be enforced: CPU ≤ 4 cores, Memory ≤ 8GB per agent by default

### 9.5 Secret Management

- Secrets MUST be stored in a dedicated secrets manager (HashiCorp Vault, AWS Secrets Manager, or GCP Secret Manager)
- Agents MUST retrieve secrets at runtime via environment variable injection from secrets manager
- Secrets MUST never be logged, committed to git, or included in artifacts
- Secrets MUST be rotated on every factory run's environment provisioning

### 9.6 Rollback Strategy

- Every production deployment MUST be atomic (blue/green or canary)
- A rollback MUST be executable within 5 minutes without data migration
- The DevOps Agent MUST define a rollback runbook in the Deployment Guide
- Automatic rollback MUST trigger if error rate exceeds 1% within 10 minutes of deployment

---

## 10. Extensibility

### 10.1 Adding New Agents

To add a new agent type to the factory:

1. Define a new agent spec conforming to the following interface:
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
2. Register the agent in the `agent-registry.json` manifest
3. Define the agent's position in the DAG via dependency declarations
4. Write integration tests for the agent's input/output contract
5. Document the agent in a new ADR

### 10.2 Adding New Tech Stacks

New technology stacks MUST be integrated via the Decision Engine's rule tables:

1. Add new rows to the Language, Framework, and Database selection matrices
2. Write decision rules in the Decision Engine configuration (YAML format)
3. Add stack-specific test runner configuration to the QA Agent
4. Add stack-specific linter and static analysis tooling to the QA Agent
5. Write at least one factory run integration test exercising the new stack end-to-end

### 10.3 Plugin System Requirements

The factory MUST support plugins that extend agent behavior without modifying core agent code:

- Plugins MUST declare their `hook_points`: `pre_task`, `post_task`, `on_failure`, `on_escalation`
- Plugins MUST be sandboxed and MUST NOT access other agents' internal state
- Plugin execution failures MUST NOT block the main pipeline (plugins are advisory unless explicitly configured as gates)
- Plugins MUST be versioned and listed in the factory's plugin registry

**Plugin Interface**:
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

### 10.4 Versioning Strategy

- The factory framework itself MUST follow Semantic Versioning (MAJOR.MINOR.PATCH)
- MAJOR version increment: breaking changes to Input Contract schema or agent interface
- MINOR version increment: new agent types, new decision rules, new tech stack support
- PATCH version increment: bug fixes, performance improvements, rule refinements
- All agent output artifacts MUST embed the factory version that produced them
- Input schemas MUST be backwards-compatible within the same MAJOR version

---

## Appendix A: Factory Run State Machine

```mermaid
stateDiagram-v2
    [*] --> PENDING: Factory run created
    PENDING --> VALIDATING: Input received
    VALIDATING --> FAILED: Schema validation error
    VALIDATING --> SPECIFYING: Schema valid
    SPECIFYING --> ESCALATED: Confidence < 0.70
    SPECIFYING --> DESIGNING: ProductSpec produced
    DESIGNING --> SELECTING: SystemDesign produced
    SELECTING --> BUILDING: TechStackDecision produced
    BUILDING --> TESTING: All agent artifacts produced
    TESTING --> BUILDING: Test failures (retry)
    TESTING --> ESCALATED: Max retries exceeded
    TESTING --> REVIEWING: All tests pass
    REVIEWING --> BUILDING: Review rejected (retry)
    REVIEWING --> ESCALATED: Max retries exceeded
    REVIEWING --> COMPLETED: Review passed
    ESCALATED --> BUILDING: Human resolution
    ESCALATED --> ABORTED: Human abort
    COMPLETED --> [*]
    FAILED --> [*]
    ABORTED --> [*]
```

---

## Appendix B: Glossary

| Term | Definition |
|---|---|
| **Factory Run** | A single end-to-end execution of the USFF pipeline for one `IdeaInput` |
| **Agent** | An autonomous unit responsible for a specific phase of software production |
| **Orchestrator** | The central controller that manages the DAG of tasks and agent coordination |
| **DAG** | Directed Acyclic Graph — the dependency structure of tasks in a factory run |
| **ADR** | Architecture Decision Record — a document capturing a significant architectural choice |
| **TDD Red/Green** | Test-Driven Development cycle: write failing test → make test pass |
| **Contract Test** | A test that verifies the interface between two systems (FE/BE) matches a shared contract |
| **Ephemeral Environment** | A short-lived, isolated infrastructure environment created for a single factory run |
| **Escalation** | The process of routing an unresolvable agent failure to human review |
| **IaC** | Infrastructure-as-Code — infrastructure defined and managed through version-controlled configuration files |
