# Product and Engineering Roadmap

## Purpose

This roadmap defines the shortest responsible path from repository foundations to a commercially useful lead discovery and qualification service. It sequences small business capabilities rather than technologies. Detailed requirements belong in approved feature specifications; actual completion evidence belongs in the planned `docs/planning/PROGRESS.md`.

The roadmap is governed by [`AGENTS.md`](../../AGENTS.md) and the business direction in [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md).

## Roadmap Principles

1. Deliver business value before adding technology complexity.
2. Build small, independently useful features before complete platforms.
3. Prefer implementation tasks that can normally be completed and verified in approximately 30–90 minutes.
4. Introduce models, frameworks, services, and infrastructure only when an approved feature justifies them.
5. Give every feature measurable technical acceptance criteria.
6. Give every AI-powered feature representative evaluation cases and quality criteria.
7. Protect the public/private boundary throughout design, implementation, testing, and validation.
8. Validate commercial usefulness as early as responsibly possible.
9. Add only the infrastructure required for the next useful outcome.
10. Never infer implementation progress or business success from roadmap placement.
11. Develop in vertical slices: each approved increment must produce a demonstrable working capability that extends the previous end-to-end path.

Foundational testing, evaluation, security, privacy, logging, and cost awareness begin with the first feature to which they apply. M6 deepens these capabilities; it does not defer them.

## Vertical-Slice Delivery Sequence

Milestones describe business outcomes and decision points; they are not instructions to build application layers in isolation. Implementation should advance through the smallest usable end-to-end increments below. Each increment must accept a defined input, produce a reviewable output, handle expected failure or missing information, and pass its approved tests or evaluations before the next increment is treated as ready.

| Increment | Working capability | Primary milestone | Evidence of working behavior |
|---|---|---|---|
| 1 | Accept product information | M1 | Valid input is retained in a defined structure; invalid or missing input receives actionable feedback |
| 2 | Generate structured business context | M1 | A reviewable context output distinguishes supplied facts, derived information, and unknowns |
| 3 | Identify potential customers | M1 | Relevant customer segments are generated with reasons and evaluated against reference cases |
| 4 | Generate business search queries | M2 | Reviewable queries trace back to the approved product context and customer segments |
| 5 | Discover actual potential prospects | M2 | Candidate businesses are returned with source provenance and deduplication |
| 6 | Validate and qualify prospects | M2 | Evidence, inference, unknowns, and qualification results are clearly separated |
| 7 | Generate a sales opportunity report | M3 | A human-reviewable report combines qualified prospects, evidence, limitations, and recommended next actions |
| 8 | Prepare personalised outreach | M3 | An editable, grounded draft is produced without sending any external communication |
| 9 | Validate with an actual business | M4 | An approved private pilot produces documented usefulness, quality, cost, and workflow observations |
| 10 | Offer the service to an external customer | M4 | A human-approved service offer is made through private commercial execution, with any outcome recorded from evidence |

“Working” does not require production-scale infrastructure or a complete user interface. It requires a usable path through the increment, explicit boundaries, verification evidence, and no dependence on fabricated or manually hidden results. Early slices may use a command-line interface, fixtures, or controlled manual steps when those are sufficient to validate the business capability.

The sequence is directional rather than automatic approval. Each increment requires a separate specification and may be split into 30–90 minute tasks. Evaluation findings or business feedback may require revisiting an earlier slice before proceeding. Increment 9 must use approved private controls for real business information, and Increment 10 must not expose customer identity, terms, pricing, or commercial results in the public repository.

## Early Capability Validation

Commercial learning begins before M4. After each feature reaches its approved technical and evaluation criteria, a separately approved private experiment may test whether that individual capability is useful to a real business. M4 remains the first formal pilot of an integrated, repeatable service; it is not the first opportunity to collect business feedback.

| Completed feature | Example immediate private experiment | Learning objective |
|---|---|---|
| A-001 | Analyse an approved real product description | Determine whether the structured context is accurate, complete, and useful |
| A-002 | Propose customer segments for that product | Determine whether a business owner recognises relevant and actionable segments |
| A-003 | Discover a small, bounded set of businesses in an approved market | Measure prospect relevance, coverage, evidence availability, time, and cost |
| A-004 | Produce a human-reviewed prospect shortlist | Test whether qualification evidence improves prioritisation |
| A-005 | Prepare review-only approaches for selected prospects | Test relevance, grounding, tone, and required editing effort without sending messages |
| A-006 | Generate review-only wholesale quotation examples from approved inputs | Test calculation correctness, completeness, and practical usability without issuing a live quotation |

Each experiment must be defined in the applicable feature specification, use the minimum necessary private data, obtain required consent and approval, and record only non-sensitive aggregate learning in public documentation. An experiment must not contact prospects, issue quotations, or perform commercial actions unless those actions receive separate explicit approval.

Features may be validated and offered independently when they solve a coherent business problem. In particular, A-006 is not a prerequisite for validating or offering a standalone lead discovery and qualification service based on A-001 through A-004. A-005 is also optional when the service deliverable ends at a human-reviewed lead report.

## Priority Model

| Priority | Meaning |
|---|---|
| P0 | Required for the first useful lead discovery and qualification service |
| P1 | Important for reliability or near-term commercial usefulness |
| P2 | Future enhancement after the first service is validated |
| P3 | Optional or exploratory capability |

## Feature Sequence

| ID | Feature | Primary milestone | Priority | Status |
|---|---|---|---|---|
| A-001 | Business Context Builder | M1 | P0 | Planned |
| A-002 | Target Customer Identifier | M1 | P0 | Planned |
| A-003 | Business Lead Discovery | M2 | P0 | Planned |
| A-004 | Lead Research and Qualification | M2 | P0 | Planned |
| A-005 | Personalised Sales Outreach | M3 | P1 | Planned |
| A-006 | Quotation Generator | M3 | P1 | Planned |
| A-007 | Sales Workflow Orchestration | M5 | P2 | Planned |
| A-008 | AI Evaluation Framework | M6 | P1 | Planned |
| A-009 | Human-in-the-Loop Workflows | M5 | P1 | Planned |
| A-010 | Observability and Monitoring | M6 | P1 | Planned |

The A-001 through A-010 identifiers and names are preserved from the README. Assigning a primary milestone does not postpone essential feature-level tests, evaluations, human review, or observability until the broader framework feature is implemented.

## M0 — AI-Native Repository Foundation

**Business problem:** Development knowledge stored only in conversations is easy to lose, difficult to review, and unsafe to apply consistently.

**Expected business outcome:** A persistent, controlled development environment in which future work stays aligned with the product purpose, privacy constraints, and shortest path to useful business capabilities.

**Feature IDs:** None. M0 establishes the foundation for A-001 through A-010.

**Dependencies:** Existing public repository, README, and human approval of each documentation or configuration task.

**Relevant engineering concepts:** Persistent context, progressive context loading, spec-driven development, AI-native workflows, deterministic testing, evaluation planning, and human approval gates.

**Public/private classification:** Public documentation, reusable templates, minimal development configuration, and synthetic examples are public. Personal context, customer information, credentials, and proprietary commercial execution remain private.

**Technical acceptance criteria:**

- Repository instructions and project context are concise, internally consistent, and discoverable.
- Roadmap, boundary, engineering, workflow, testing, progress, and feature-template documents are introduced incrementally and cross-referenced accurately.
- Minimal Python and test configuration is added only through separately approved tasks.
- Documentation and configuration checks are repeatable.

**Business validation criteria:** Contributors can identify the next approved business-oriented task and its constraints without relying on conversation history. This is a workflow validation, not evidence of customer value.

**Risks and assumptions:** Documentation can become stale or over-prescriptive. The foundation assumes it will be maintained alongside implementation and kept smaller than the code and decisions it supports.

**Definition of milestone completion:** The approved repository foundation is present and verified, the progress record distinguishes completed from planned work, and the project is ready to specify the first narrow A-001 capability. Completion must be recorded from repository evidence, not inferred from this roadmap.

## M1 — Business and Product Intelligence

**Business problem:** A business cannot search for suitable customers effectively until its product, constraints, differentiators, and plausible buyers are expressed clearly.

**Expected business outcome:** Given product information, produce structured business context and relevant potential customer segments that a human can review and refine.

**Feature IDs:** A-001 Business Context Builder; A-002 Target Customer Identifier.

**Dependencies:** M0 foundation, approved feature specifications, synthetic reference cases, and explicit input/output contracts.

**Relevant AI engineering concepts:** Python data models, validation, context engineering, prompt design, structured outputs, missing-information detection, deterministic tests, and AI evaluations. Pydantic or an LLM is introduced only if the approved feature demonstrates the need.

**Public/private classification:** Schemas, reusable logic, synthetic inputs, and approved evaluations may be public. Real product economics, customer records, private positioning, and confidential strategy remain private.

**Technical acceptance criteria:**

- A-001 validates product input and produces structured business context with unknown or missing facts clearly identified.
- A-002 produces relevant, explainable customer segments grounded only in supplied or approved context.
- Deterministic behavior is unit tested; AI behavior has representative evaluation cases and unsupported claims are measurable.
- Outputs are reviewable, serialisable, and usable by later features without copying free-form conversation state.

**Business validation criteria:** A business reviewer judges the context accurate enough to edit and the proposed segments relevant enough to guide discovery. The first working context builder and first relevant customer-segment output are recorded as separate checkpoints.

**Risks and assumptions:** Sparse or ambiguous product data may cause weak segmentation. Segment plausibility does not establish reachable customers or buying intent.

**Definition of milestone completion:** Approved A-001 and A-002 specifications are satisfied for synthetic cases, evaluation results meet their thresholds, and a human reviewer accepts at least one end-to-end context-and-segmentation output for discovery use.

## M2 — Lead Discovery and Qualification

**Business problem:** Broad customer segments do not give a seller a trustworthy list of specific businesses to investigate or contact.

**Expected business outcome:** Produce a reviewable list of relevant potential business prospects with supporting evidence, provenance, and qualification limitations.

**Feature IDs:** A-003 Business Lead Discovery; A-004 Lead Research and Qualification.

**Dependencies:** Validated M1 outputs, approved data sources and terms of use, search strategy, evidence schema, qualification rubric, and human-review process.

**Relevant AI engineering concepts:** Provider-independent search interfaces, tool calling, external API integration, evidence extraction, source provenance, deduplication, structured extraction, evidence-backed scoring, hallucination controls, and prompt-injection defence.

**Public/private classification:** Reusable interfaces, evidence schemas, synthetic fixtures, and approved public-source demonstrations may be public. Customer-specific searches, private lead lists, purchased data, credentials, and live commercial research remain private.

**Technical acceptance criteria:**

- A-003 returns candidates through an approved interface with provenance and reproducible query context.
- A-004 separates observed evidence, inference, unknowns, and qualification scores.
- Duplicate entities and unsupported claims are detected or surfaced for review.
- Untrusted retrieved content is isolated from system instructions and tested for prompt-injection risks.
- Evaluations measure relevance, evidence completeness, citation validity, qualification accuracy, and failure behavior.

**Business validation criteria:** A human reviewer considers an agreed proportion of candidates relevant and can verify the supporting evidence efficiently. The first evidence-backed prospect report is recorded; no prospect is labelled as having confirmed buying intent without direct evidence.

**Risks and assumptions:** Search coverage, stale sources, entity ambiguity, provider cost, legal restrictions, and biased qualification can reduce usefulness. Public evidence may indicate fit but not demand, authority, budget, or intent.

**Definition of milestone completion:** A-003 and A-004 produce an approved synthetic evidence-backed prospect report that meets specified quality, safety, cost, and reviewability thresholds.

## M3 — Sales Opportunity Assistant

**Business problem:** Even a qualified prospect list requires careful prioritisation and a relevant, accurate sales approach before a human can act.

**Expected business outcome:** Generate actionable, human-reviewable opportunity reports, personalised approach drafts, and deterministic quotation support without sending communications automatically.

**Feature IDs:** A-005 Personalised Sales Outreach; A-006 Quotation Generator.

**Dependencies:** Reviewable M2 evidence, approved business rules, product facts, pricing inputs, communication policy, and human approval.

**Relevant AI engineering concepts:** Context assembly, grounded generation, prompt templates, deterministic pricing calculations, business rules, structured sales outputs, and human review.

**Public/private classification:** Generic templates, schemas, deterministic calculation examples, and synthetic reports may be public. Actual prospect communication, negotiated pricing, margins, customer details, and live quotations remain private.

**Technical acceptance criteria:**

- A-005 uses only approved context and evidence, distinguishes facts from suggestions, and produces editable drafts.
- A-006 calculates totals deterministically from explicit inputs and does not invent commercial terms.
- Opportunity reports retain evidence provenance and expose missing information.
- Tests cover calculations and business rules; evaluations cover grounding, relevance, tone, privacy, and unsafe claims.
- No external message or quotation is sent without explicit human action outside the public demonstration.

**Business validation criteria:** A human reviewer considers the opportunity report useful for deciding a next sales action and can approve, edit, or reject every generated artefact. The first human-reviewed sales opportunity report is recorded.

**Risks and assumptions:** Personalisation can become intrusive or inaccurate, and quotation errors can cause commercial harm. Relevant drafts do not demonstrate that outreach will receive a response.

**Definition of milestone completion:** Approved A-005 and A-006 scopes meet their technical and evaluation thresholds, and a human accepts an end-to-end synthetic opportunity package as usable preparation for a sales decision.

## M4 — First Commercially Usable Service

**Business problem:** Isolated components do not establish whether the combined workflow produces a deliverable valuable enough for a real business to use or pay for.

**Expected business outcome:** Package the minimum necessary M1–M3 capabilities as an AI Lead Discovery and Qualification service that produces an actionable, human-reviewed lead report and can be tested with real businesses under private controls.

**Feature IDs:** Integrates the minimum approved subset of A-001 through A-006 required by the chosen service contract; it does not expand those feature definitions automatically. A lead discovery and qualification service may use A-001 through A-004 without requiring A-005 or A-006.

**Dependencies:** Sufficiently validated capabilities required by the chosen service contract, defined service input and deliverable, evidence-quality threshold, review process, consent and data-handling controls, cost model, and approved pilot design. Capabilities outside that contract are not prerequisites.

**Relevant AI engineering concepts:** End-to-end evaluation, service boundaries, reproducible report generation, human quality assurance, cost and latency measurement, and experiment design.

**Public/private classification:** The public repository retains reusable components, synthetic demonstrations, and non-sensitive evaluation methods. Real customer information, actual reports, commercial terms, integrations, delivery, and business execution remain in approved private systems.

**Technical acceptance criteria:**

- The service contract defines required inputs, outputs, exclusions, evidence standards, and review states.
- An end-to-end synthetic report can be reproduced and traced to its sources and configuration.
- Quality, security, privacy, latency, and per-report cost are measured against approved thresholds.
- Failure states prevent incomplete or unsafe reports from being presented as approved deliverables.

**Business validation criteria:** Conduct a separately approved real-world pilot and measure reviewer usefulness, meaningful conversations, trial-order opportunities, acquisition cost, and incremental gross profit where data is available. Record the first real-world business pilot and first paying external customer only after verifiable evidence; both are currently unvalidated.

**Risks and assumptions:** A technically strong report may have low commercial value, manual review may be expensive, and pilots may expose workflow or data-handling gaps. Payment does not by itself prove repeatability or profitability.

**Definition of milestone completion:** At least one approved pilot has produced a reviewed deliverable, technical and commercial observations are recorded without sensitive public details, and a human decides whether to iterate, narrow, scale, or stop. A paying customer is a desired checkpoint, not a prerequisite that may be claimed without evidence.

## M5 — Agentic Sales Workflows

**Business problem:** After the core service proves useful, repeated multi-step execution may become slow or inconsistent without durable state and controlled automation.

**Expected business outcome:** Reduce safe, repetitive coordination work while preserving human authority over consequential sales actions.

**Feature IDs:** A-007 Sales Workflow Orchestration; A-009 Human-in-the-Loop Workflows.

**Dependencies:** Evidence that M4 workflow repetition justifies orchestration, stable component contracts, approved state model, failure policy, and human decision points.

**Relevant AI engineering concepts:** Tool execution, persistent workflow state, bounded retries, checkpointing, failure recovery, MCP integrations where justified, and agent orchestration only where deterministic workflows are insufficient.

**Public/private classification:** Generic orchestration patterns, synthetic tools, and approval-state examples may be public. Customer-specific tools, credentials, workflow state, communications, and commercial execution remain private.

**Technical acceptance criteria:**

- A-007 persists explicit state, supports idempotent recovery, and bounds retries, cost, time, and tool permissions.
- A-009 records approval, rejection, edits, actor, and decision context at defined gates.
- Deterministic orchestration is preferred when it meets the requirement; agent or multi-agent design requires evidence of added value.
- Tests cover interruption, duplicate execution, tool failure, recovery, and unauthorised-action prevention.

**Business validation criteria:** Demonstrate reduced manual coordination time or improved consistency without lowering report quality, increasing unacceptable risk, or removing necessary human control.

**Risks and assumptions:** Automation can amplify bad data, repeat costly calls, obscure responsibility, or perform unintended actions. Complexity is justified only by measured workflow needs.

**Definition of milestone completion:** Approved workflows recover safely from expected failures, all consequential actions remain gated as specified, and measured operational benefit exceeds the added complexity and cost.

## M6 — Production Engineering and AI Reliability

**Business problem:** A validated service cannot operate dependably at broader usage without systematic evaluation, observability, security, privacy, performance, and cost controls.

**Expected business outcome:** Make the validated service reliable, supportable, secure, and economically observable enough for its approved operating scale.

**Feature IDs:** A-008 AI Evaluation Framework; A-010 Observability and Monitoring.

**Dependencies:** Stable use cases and quality baselines from earlier milestones, approved service-level objectives, threat assessment, deployment needs, and operational ownership.

**Relevant AI engineering concepts:** Evaluation datasets and regression gates, API reliability, security, privacy, model routing, cost optimisation, performance, deployment, CI/CD, tracing, alerting, and runbooks.

**Public/private classification:** Reusable evaluation tooling, redacted telemetry schemas, deployment examples, and operational patterns may be public. Production telemetry, customer data, incident details, credentials, infrastructure configuration, and proprietary routing policies remain private.

**Technical acceptance criteria:**

- A-008 provides repeatable quality, safety, reliability, latency, and cost regression checks for relevant AI features.
- A-010 records useful operational signals without leaking sensitive inputs or outputs.
- Security controls, retention, access, failure handling, deployment, rollback, and incident response match the approved risk and scale.
- Provider failures and model changes degrade safely and are observable.

**Business validation criteria:** Reliability and cost support the approved service level and unit economics, while operational effort and incidents remain within explicitly agreed limits.

**Risks and assumptions:** Premature scaling wastes effort; insufficient controls create privacy, security, quality, and cost exposure. Production requirements must follow demonstrated usage rather than imagined scale.

**Definition of milestone completion:** Approved operational objectives are met with repeatable evidence, failure and rollback procedures are tested, and responsible owners can monitor and support the service.

## M7 — Future Industry Extensions

**Business problem:** Businesses in other industries may share discovery and qualification needs but also require specialised data, terminology, safety controls, and workflows.

**Expected business outcome:** Reuse validated components in additional industries without weakening domain-specific accuracy, safety, or commercial fit.

**Feature IDs:** None assigned. New identifiers require separate approval and must not conflict with A-001 through A-010.

**Dependencies:** Evidence that the core service is reusable, selection of a validated industry problem, domain expertise, safety review, and a separate roadmap or specification.

**Relevant AI engineering concepts:** Configurable domain models, domain-specific evaluation, extension interfaces, specialised retrieval, and policy controls.

**Public/private classification:** Generic extension mechanisms and synthetic examples may be public. Industry partner data, customer workflows, proprietary datasets, and commercial execution remain private.

**Technical acceptance criteria:** An extension reuses stable core contracts, isolates domain-specific logic, and passes domain-specific quality, safety, and privacy evaluations.

**Business validation criteria:** A target industry demonstrates a credible problem, user, adoption path, and measurable value before significant implementation. Agricultural buyer discovery and farmer productivity are exploratory examples only.

**Risks and assumptions:** Premature expansion can dilute the core product; domain transfer may fail; agriculture introduces distinct operational, data, and safety considerations.

**Definition of milestone completion:** A separately approved industry extension meets its own technical and commercial criteria. M7 remains future scope and does not expand current implementation.

## Commercial Validation Checkpoints

| Checkpoint | Earliest milestone | Evidence required | Current state |
|---|---|---|---|
| First working product context builder | M1 | Accepted A-001 output meeting its tests and evaluations | Unvalidated |
| First relevant customer segment output | M1 | Human-reviewed A-002 output meeting relevance criteria | Unvalidated |
| First evidence-backed prospect report | M2 | Reviewable candidates with valid supporting provenance | Unvalidated |
| First human-reviewed sales opportunity report | M3 | Recorded human acceptance or actionable revision feedback | Unvalidated |
| First real-world business pilot | M4 | Approved private pilot with a delivered, reviewed report | Unvalidated |
| First paying external customer | M4 or later | Verifiable payment for an approved service, recorded privately | Unvalidated |

These checkpoints must be updated from evidence in the progress record. The public roadmap must not contain customer identities, confidential targets, private pricing, or sensitive pilot results.

## Roadmap Governance

- Plan and approve one small task at a time; roadmap inclusion is not implementation approval.
- Keep detailed requirements, datasets, test cases, evaluation thresholds, and implementation plans in feature specifications.
- Record verified completion and blockers in `docs/planning/PROGRESS.md` when it exists.
- Require human approval for dependency, architecture, public-interface, data-boundary, security, and roadmap changes as defined in [`AGENTS.md`](../../AGENTS.md).
- Revisit priority after each meaningful validation result. A failed hypothesis may justify narrowing or stopping work rather than advancing automatically.
- Do not mark a milestone or checkpoint complete without reproducible technical evidence and, where applicable, documented business validation.
