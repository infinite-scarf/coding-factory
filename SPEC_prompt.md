# SPEC Prompt: Universal Software Factory Framework

## 1. Objective

You are to generate a complete and rigorous SPEC.md document 
for building a Universal Software Factory Framework.

This factory does NOT build a single service.
It builds services automatically.

The goal is to design a system that:
- Accepts an idea as input
- Selects the appropriate tech stack automatically
- Spawns specialized agents (frontend, backend, infra, QA, etc.)
- Orchestrates them in parallel
- Produces a deployable production-ready software artifact

This SPEC must define the factory itself — not an example app.

---

## 2. Constraints

1. The factory must be language-agnostic.
2. The factory must be stack-agnostic.
3. Technology decisions must be derived from:
   - Product type
   - Scalability needs
   - Latency sensitivity
   - Real-time requirements
   - Regulatory constraints
4. Frontend and backend must be handled by separate agents.
5. Agents must operate autonomously once given structured tasks.
6. TDD (Red/Green) must be mandatory across all code generation.
7. The system must support parallel agent execution.

---

## 3. Required Sections in SPEC.md

The generated SPEC.md must include the following sections:

### 3.1 System Vision
- Definition of "Factory Model"
- Core philosophy
- High-level architecture overview

### 3.2 Input Contract
Define:
- Idea input schema
- Business requirements schema
- Non-functional requirements schema
- Constraints schema

Must be structured (JSON schema style).

---

### 3.3 Decision Engine

Define:
- How the factory selects language
- How it selects frameworks
- When to choose monolith vs microservices
- When to choose relational vs NoSQL
- Frontend framework selection logic
- Cloud provider selection logic

This section must include decision matrices.

---

### 3.4 Agent Architecture

Define the following agents explicitly:

- Spec Agent
- Architecture Agent
- Frontend Agent
- Backend Agent
- QA/Test Agent
- DevOps Agent
- Review Agent

For each agent:
- Responsibilities
- Input
- Output
- Tools
- Feedback loop

---

### 3.5 Orchestration Model

Define:
- Task decomposition rules
- Parallelization strategy
- Failure handling strategy
- Retry logic
- Agent escalation protocol
- Logging and traceability

---

### 3.6 Testing & Verification Framework

Define:
- Mandatory Red/Green TDD policy
- Regression testing policy
- Contract testing between FE and BE
- Integration testing
- Artifact-level validation
- Static analysis and security checks

---

### 3.7 Quality Control System

Define:
- Code review automation
- Architectural constraint enforcement
- Performance thresholds
- Security gates
- Observability requirements

---

### 3.8 Knowledge Layer

Define:
- Git history usage model
- Documentation standards
- ADR (Architecture Decision Record) requirements
- How agents use documentation as context

---

### 3.9 Infrastructure Layer

Define:
- Environment provisioning
- CI/CD requirements
- Ephemeral environments for agents
- Resource isolation
- Secret management
- Rollback strategy

---

### 3.10 Extensibility

Define:
- How new agents can be added
- How new tech stacks can be integrated
- Plugin system requirements
- Versioning strategy

---

## 4. Behavioral Rules for SPEC Generation

When generating SPEC.md:

- Do NOT produce vague statements.
- Every requirement must be testable.
- Every architectural decision must include rationale.
- Include diagrams in Mermaid format.
- Use clear hierarchy and numbering.
- Use normative language (MUST, SHOULD, MAY).
- Avoid marketing tone.
- Write as if this document will guide a 50-engineer team.

---

## 5. Output Requirement

The output must be:

- A production-grade SPEC.md
- Minimum 2,000 words
- Structured and formal
- Implementation-ready
- No conversational explanation

Only output the SPEC.md document.