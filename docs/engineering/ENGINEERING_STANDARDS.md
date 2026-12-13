# Engineering Standards

## Purpose

These standards define the quality expected of software in SME AI Sales Toolkit, whether written by a human or generated with AI. They apply proportionately to the approved feature and its readiness level.

Mandatory agent behavior remains in [`AGENTS.md`](../../AGENTS.md). AI-supported development methods are defined in [`AI_NATIVE_DEVELOPMENT.md`](AI_NATIVE_DEVELOPMENT.md). Product sequencing follows [`ROADMAP.md`](../project/ROADMAP.md), and information handling follows [`PUBLIC_PRIVATE_BOUNDARIES.md`](../project/PUBLIC_PRIVATE_BOUNDARIES.md).

## 1. Engineering Philosophy

- Let verified business requirements drive engineering decisions.
- Prefer the simplest solution that satisfies current acceptance criteria.
- Write code for human understanding, review, operation, and change.
- Build small, independently testable vertical capabilities.
- Design for known production needs without engineering for imagined scale.
- Implement deterministic rules with deterministic code.
- Treat AI-generated code as unverified until reviewed and tested.
- Add abstractions only when they remove demonstrated duplication, isolate a real boundary, or improve testability and change safety.

## 2. Python Development Standards

- Target Python 3.11 or newer only after confirming compatibility with the development and deployment environments.
- Use descriptive `snake_case` names for functions and variables, `PascalCase` for classes, and `UPPER_CASE` for constants.
- Type public functions, data boundaries, and non-obvious internal values. Avoid `Any` unless the boundary genuinely requires it and validation follows.
- Keep functions focused, with explicit inputs, returned outputs, and limited side effects.
- Give each module a clear responsibility; split it when unrelated reasons to change emerge.
- Prefer a function when behavior is stateless and a simple input-to-output transformation. Use a class when state, lifecycle, invariants, polymorphism, or a replaceable interface makes it clearer.
- Define explicit contracts at module and integration boundaries. Do not pass unstructured dictionaries across important boundaries without justification.
- Raise or translate meaningful exceptions consistently; do not use exceptions for ordinary control flow.
- Use context managers for resources that require reliable cleanup.
- Prefer synchronous code for simple local work. Use asynchronous execution only for justified concurrent I/O and avoid blocking operations inside async paths.
- Write docstrings for public APIs and non-obvious contracts. Comments should explain why, constraints, or risks—not restate code.
- Declare direct dependencies and configuration explicitly, pin or lock versions according to the approved project setup, and remove unused dependencies.
- Apply an approved formatter, linter, and type checker consistently once the Python setup task selects them.

## 3. Architecture Principles

- Separate business rules, application coordination, and infrastructure concerns when that separation improves clarity or testability.
- Give components one coherent responsibility and apply SOLID principles where they solve an observed design problem.
- Prefer composition to deep or speculative inheritance.
- Inject network, storage, model, clock, and other external dependencies at useful boundaries so tests can replace them.
- Use explicit interfaces and contracts where multiple implementations, external integrations, or isolated tests justify them.
- Keep coupling low and dependencies directional; avoid circular imports and hidden global state.
- Keep domain decisions independent of web frameworks, provider SDKs, databases, and command-line interfaces where practical.
- Use provider-independent interfaces when provider replacement, testing, commercial risk, or resilience justifies the boundary.

Clean Architecture, Hexagonal Architecture, microservices, repositories, factories, and other patterns are options—not defaults. Adopt a pattern only when its benefit exceeds its code, cognitive, and maintenance cost.

## 4. AI Engineering Architecture

- Keep validation, calculations, pricing, filtering, permissions, and other deterministic rules outside prompts.
- Isolate model calls behind a narrow boundary when tests, provider replacement, routing, or failure handling require it.
- Store prompts as reviewable, versioned project assets once prompts affect application behavior; record the prompt version with evaluable outputs.
- Request structured outputs when downstream code needs a contract, then validate every response before use.
- Assemble context explicitly from authorised sources, with provenance, size limits, ordering, and clear separation between instructions and untrusted content.
- Set token and context budgets; reject or summarise excess input according to an approved policy rather than truncating silently.
- Allow tools through explicit schemas, narrow permissions, validation, execution limits, and observable results.
- Require human approval before consequential, external, financial, privacy-sensitive, or irreversible actions.
- Preserve source provenance and distinguish observed evidence, model inference, assumptions, missing information, and unknowns.
- Never invent business facts, customer details, citations, prices, or buying intent. Return an explicit incomplete or failed result when evidence is insufficient.

## 5. Data Models and Contracts

- Use typed models for important inputs, outputs, stored records, tool calls, and external responses.
- Validate data at trust boundaries and validate generated outputs before business logic consumes them.
- Define stable serialisation formats and test round trips where data crosses processes or persists.
- Mark fields as required or optional intentionally. Do not use an empty string, zero, or fabricated default to represent missing data.
- Distinguish **missing** (not provided), **unknown** (known not to be established), and **not applicable** where the domain needs it.
- Evolve schemas deliberately: document compatibility expectations, provide migrations or versioning when required, and avoid silent semantic changes.
- Retain provenance for externally sourced and model-derived values where later verification matters.

Pydantic may be introduced when runtime validation, serialisation, or structured model output justifies the dependency. Plain dataclasses, typed dictionaries, or functions may be sufficient for simpler internal contracts.

## 6. External Integrations

For model providers, search providers, APIs, databases, MCP servers, and communication platforms:

- set explicit connection and operation timeouts;
- bound retries and use backoff with jitter where appropriate;
- classify retryable, permanent, authentication, validation, rate-limit, and provider failures;
- honour provider rate limits and expose controlled backpressure;
- keep authentication and credentials at the adapter boundary;
- make side-effecting operations idempotent where possible and use idempotency keys when supported;
- define request, token, time, tool, and cost limits;
- fail safely without fabricating success or partial data;
- provide mocks or fakes for routine tests and narrowly scoped integration tests for the real contract; and
- record third-party terms, permissions, data handling, and failure assumptions in the feature specification.

Do not retry permanent errors, authentication failures, invalid requests, or consequential actions blindly. MCP and communication tools require explicit permission controls and human approval appropriate to their side effects.

## 7. Configuration and Secrets

- Load environment-specific configuration from approved external configuration, not hardcoded values.
- Separate development, test, and production settings and resources.
- Choose safe defaults that cannot accidentally enable external actions, production access, or expensive execution.
- Validate required configuration at startup and fail with an actionable, non-sensitive message.
- Store secrets through approved environment-based or dedicated secret-management mechanisms.
- Never include real credentials in source, examples, fixtures, logs, exceptions, screenshots, or documentation.
- Provide sanitised examples with unmistakably fictional values.
- Restrict sensitive configuration to the components and people that require it.

Apply the classification and publication rules in [`PUBLIC_PRIVATE_BOUNDARIES.md`](../project/PUBLIC_PRIVATE_BOUNDARIES.md).

## 8. Error Handling and Reliability

- Define meaningful domain, validation, integration, and output-validation error types where callers need different responses.
- Make error messages actionable while excluding secrets and sensitive payloads.
- Reject invalid inputs before costly or external work begins.
- Translate provider-specific failures at integration boundaries without discarding useful diagnostic context.
- Treat invalid model output as a validation failure, not as a usable partial success.
- Handle timeouts, dependency unavailability, and partial results explicitly.
- Degrade gracefully only when the reduced behavior is defined, safe, visible, and useful.
- Do not catch and ignore errors or return empty data that appears successful.
- Make recovery bounded, observable, and safe to repeat.

Result contracts must distinguish successful, partial, rejected, and failed execution. If a model or provider fails, report the failure or approved partial result—never a fabricated substitute.

## 9. Security and Privacy

- Validate and constrain untrusted input before it reaches interpreters, queries, prompts, tools, or output channels.
- Grant least-privilege access to files, networks, data, providers, and tools.
- Treat retrieved content, webpages, documents, model output, and tool output as untrusted.
- Separate instructions from retrieved content and test prompt-injection defenses when retrieval or tool use begins.
- Minimise sensitive data, redact it before model use where approved, and define retention before persistent storage.
- Log safe metadata rather than confidential payloads.
- Review dependencies and introduce vulnerability and secret scanning with the approved development and CI setup.
- Keep external actions disabled by default and require the human gates defined by the feature.
- Apply the repository boundary and pre-publication review in [`PUBLIC_PRIVATE_BOUNDARIES.md`](../project/PUBLIC_PRIVATE_BOUNDARIES.md).

Security controls must match the feature's actual threats. Their absence must not be hidden behind a prototype label when real data or external effects are involved.

## 10. Logging and Observability

Start with simple structured logging when a feature needs operational insight. As applicable, record:

- execution status and safe request or workflow identifiers;
- error category and retry count;
- latency and external dependency status;
- model and prompt version identifiers;
- token usage and estimated model or tool cost;
- safe tool-execution metadata; and
- evaluation version and result.

Do not log confidential prompts, model responses containing private data, customer conversations, credentials, private documents, full tool payloads, or personal identifiers by default. Redact before emission, test redaction, and define access and retention.

Add traces, metrics platforms, dashboards, and alerts only when runtime complexity or service objectives justify their operating cost.

## 11. Performance and Cost Awareness

- Measure latency, throughput, memory, token use, and cost before optimising.
- Bound model calls, retries, tools, output size, and workflow duration.
- Avoid repeated context and unnecessary model calls; use deterministic pre- and post-processing where possible.
- Select models from measured quality, capability, latency, privacy, and cost requirements—not reputation alone.
- Cache only stable, safe-to-retain results with explicit keys, expiry, invalidation, and privacy controls.
- Use async execution for real concurrent I/O needs and batching when measurements show a benefit.
- Avoid premature concurrency, queues, distributed storage, microservices, and scaling infrastructure.
- Identify pricing, rate limits, lock-in, and expected usage before approving a paid service.

## 12. Testing and Evaluation Standards

Every functional implementation requires relevant tests from its first usable slice:

- unit tests for deterministic business behavior and edge cases;
- integration tests for approved boundaries;
- regression tests for corrected defects and stable behavior;
- contract tests for replaceable providers and serialised interfaces;
- mocks or fakes for routine external-side-effect testing;
- schema and structured-output validation tests;
- representative AI evaluations for nondeterministic behavior;
- security tests for applicable permissions, injection, validation, secrets, and data exposure; and
- failure tests for timeouts, invalid responses, partial results, and unavailable dependencies.

Tests must be deterministic where the behavior is deterministic, isolated from production resources, and explicit about skipped external checks. Detailed datasets, thresholds, commands, and review procedures belong in the planned `TESTING_AND_EVALUATION.md`.

## 13. Code Review Standards

Review each meaningful change for:

- acceptance criteria and functional correctness;
- readability, naming, cohesion, and architectural simplicity;
- type and contract safety;
- errors, timeouts, retries, and partial failures;
- security, privacy, permissions, and sensitive logging;
- AI grounding, provenance, output validation, and uncertainty;
- relevant test and evaluation coverage;
- performance, token use, latency, and external cost;
- public/private information leakage and third-party rights;
- unnecessary dependencies or abstractions; and
- unrelated changes or scope expansion.

Use an independent AI review pass for the first meaningful implementation and later when risk or complexity justifies it. Review findings are hypotheses until confirmed against code, tests, and requirements.

## 14. Documentation Standards

Meaningful implementations should document, in the most appropriate existing location:

- the business problem and capability delivered;
- module responsibility and input/output contracts;
- important design decisions and trade-offs;
- a safe usage example;
- failure and partial-result behavior;
- tests and AI evaluations; and
- production limitations, security assumptions, and operating constraints.

Do not duplicate source code in prose, comment obvious statements, or create documents without a maintenance purpose. Keep learning material concise and consistent with verified implementation.

## 15. Production Readiness Levels

| Level | Meaning | Proportionate evidence required |
|---|---|---|
| **0 — Exploratory experiment** | Disposable learning with synthetic or approved data and no external side effects | Stated hypothesis and limits; basic validation; secrets excluded; results clearly non-production |
| **1 — Working local implementation** | A usable local vertical slice | Defined contract; happy-path and key failure tests; actionable errors; local usage and limitations documented |
| **2 — Tested reusable component** | A stable component usable by another module | Unit, contract, regression, and relevant AI evaluations; replaceable boundaries; security review; version and compatibility expectations |
| **3 — Integrated human-reviewed pilot capability** | An end-to-end capability used in an approved controlled pilot | Integration and failure tests; human gates; privacy and retention controls; structured logs; latency and cost measurements; pilot runbook |
| **4 — Operationally validated production service** | A supported service meeting approved operational objectives | Tested deployment and rollback; access controls; monitoring and alerts; incident and recovery procedures; service and quality objectives; evidence from operation |

Readiness is feature-specific and evidence-based. Code execution, a successful demonstration, deployment, or use of production frameworks does not by itself establish production readiness.

## 16. Engineering Anti-Patterns

Avoid:

- overengineering and premature microservices;
- unnecessary multi-agent architectures;
- abstractions, classes, or interfaces without a demonstrated need;
- hardcoded credentials or sensitive configuration;
- business logic encoded entirely in prompts;
- silent exception handling or ambiguous empty results;
- unbounded retries, tool calls, model calls, or costs;
- unvalidated model outputs or fabricated citations;
- unrestricted tool execution or automatic external communication;
- unjustified tight coupling to a provider;
- large unrelated changes and hidden scope expansion;
- dependencies introduced without a clear requirement; and
- blind acceptance of AI-generated code, tests, or documentation.
