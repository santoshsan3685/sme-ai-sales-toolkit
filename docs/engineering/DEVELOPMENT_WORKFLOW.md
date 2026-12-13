# Development Workflow

## Purpose

This document defines the repeatable process for turning an approved business problem into a small, verified capability. It operationalises the mandatory rules in [`AGENTS.md`](../../AGENTS.md), the methods in [`AI_NATIVE_DEVELOPMENT.md`](AI_NATIVE_DEVELOPMENT.md), and the quality bar in [`ENGINEERING_STANDARDS.md`](ENGINEERING_STANDARDS.md).

Load product direction from [`PROJECT_CONTEXT.md`](../project/PROJECT_CONTEXT.md) and [`ROADMAP.md`](../project/ROADMAP.md), and apply [`PUBLIC_PRIVATE_BOUNDARIES.md`](../project/PUBLIC_PRIVATE_BOUNDARIES.md) whenever data, integrations, examples, or publication are involved.

## 1. Development Workflow Philosophy

- Understand the business problem before proposing implementation.
- Specify expected behavior before writing feature code.
- Deliver small vertical slices before complete applications or infrastructure layers.
- Obtain human approval before material changes.
- Verify with evidence before reporting completion.
- Build technical understanding alongside the implementation.
- Persist verified context in the repository instead of depending on conversation history.
- Begin commercial validation as early as responsibly possible through separately approved private experiments.

Apply the workflow proportionately. A risky external integration needs more discovery, design, and review than a typographical correction. Proportionality may reduce ceremony, but it never removes applicable approval, security, privacy, or verification requirements.

## 2. Work Item Hierarchy

| Level | Purpose | Example |
|---|---|---|
| Product vision | Describes the long-term business direction | AI-supported sales and growth capabilities for small businesses |
| Milestone | Groups outcomes that establish a meaningful stage | M1 — Business and Product Intelligence |
| Feature | Delivers a coherent user or business capability | A-001 — Business Context Builder |
| Implementation task | Produces one independently verifiable increment | A-001.01 — Define input contract |
| Sub-task | Optional execution step within a task | A-001.01.a — Add a valid-input fixture |
| Acceptance criterion | States an observable condition that must be true | Missing required fields produce actionable errors |
| Verification evidence | Proves or limits the criterion's result | Test command, exit status, and relevant output |

Preserve roadmap feature identifiers A-001 through A-010. Name child tasks `<feature-id>.<two-digit sequence>` and optional sub-tasks `<task-id>.<lowercase letter>`. Sequence numbers communicate order within a feature, not approval or completion.

The examples above are illustrative and are not approved A-001 tasks. Prefer tasks that can be implemented, verified, and understood in approximately 30–90 minutes. If a task is larger, split it by working behavior rather than by technical layer where possible.

## 3. Standard Feature Development Lifecycle

### Stage 1 — Discover

Identify:

- the business problem and target user;
- expected value and desired observable outcome;
- current limitations or workflow;
- relevant evidence; and
- assumptions requiring validation.

Stop if the problem is unclear, outside the roadmap, or requires private information without an approved handling path.

### Stage 2 — Specify

Define:

- feature scope, user story, and non-goals;
- functional requirements and business rules;
- input, output, error, and partial-result contracts;
- public/private classification;
- measurable acceptance criteria; and
- testing, AI-evaluation, and business-validation approaches.

Use the planned `docs/features/FEATURE_TEMPLATE.md` when available. Until then, include these elements in the approved task proposal rather than inventing a new document format.

### Stage 3 — Design

Review the existing structure, affected components, dependencies, alternative solutions, relevant AI capabilities, security and privacy risks, expected cost, and target production-readiness level. Prefer the simplest design that meets the specification.

Record an architecture decision separately only when the choice is durable and significant, alternatives matter, and future contributors need the rationale. Creating an architecture record requires an approved task.

### Stage 4 — Plan

Break the feature into small vertical tasks. For each proposed task, state:

- identifier and objective;
- business or engineering outcome;
- expected files and dependencies;
- implementation steps;
- acceptance criteria and verification commands;
- risks, assumptions, and approval needs; and
- approximate effort.

The development agent proposes but does not approve its own plan.

### Stage 5 — Approve

Present the next smallest task for human approval when required by [`AGENTS.md`](../../AGENTS.md). Distinguish proposed, approved, in-progress, completed-for-review, and accepted work. Roadmap inclusion, a generated plan, or prior approval of the broader feature is not approval for an unlisted task or material scope change.

If implementation reveals a decision that changes scope, architecture, dependency, external side effect, data boundary, security posture, cost exposure, or public interface, stop and request approval.

### Stage 6 — Implement

Implement only the approved task:

1. Inspect relevant files and preserve existing user changes.
2. Use the smallest useful combination of verified repository tools, skills, specialised agents, approved MCP integrations, test tools, and documentation tools.
3. Follow [`ENGINEERING_STANDARDS.md`](ENGINEERING_STANDARDS.md) and keep the change focused.
4. Add or update tests alongside behavior.
5. Avoid unrelated cleanup, new dependencies, premature abstractions, and hidden external actions.

Do not claim use of a capability that did not execute. Capability availability and relevance must be checked for the current task.

### Stage 7 — Verify

Run the checks required by the specification and risk. These may include unit, integration, contract, and regression tests; AI evaluations; formatting; linting; type checking; security checks; and documentation-link checks.

Record each command or method, actual result, and meaningful limitation. Label checks accurately as passed, failed, skipped, or unavailable. A generated test, inspection without execution, or plausible output is not successful verification.

### Stage 8 — Review

Review the complete change against:

- approved scope and acceptance criteria;
- functional correctness and architecture;
- readability, types, contracts, errors, and reliability;
- security, privacy, permissions, and public/private boundaries;
- AI grounding, validation, provenance, and uncertainty;
- tests, evaluations, performance, latency, and cost; and
- unintended, generated, or unrelated changes.

Use an independent AI review pass for the first meaningful implementation and when complexity or risk justifies it. Treat review findings as hypotheses until verified.

### Stage 9 — Learn

For meaningful implementation, explain proportionately:

- business problem and capability delivered;
- files changed and request, data, and control flow;
- important code sections, line by line where useful;
- AI concepts, patterns, decisions, alternatives, and trade-offs;
- production failures, security considerations, and known limitations; and
- one small hands-on exercise.

Where appropriate, include three to five implementation-specific AI engineering or architecture interview questions. Do not include private personal, customer, or commercial information.

### Stage 10 — Document

Update only the authoritative locations that changed:

- feature specification for requirements and acceptance evidence;
- architecture record for an approved durable decision;
- code-adjacent documentation for usage and contracts; and
- `docs/planning/PROGRESS.md`, when available, for verified status, checks, blockers, and next work.

Do not repeat the same status or decision across several files. Documentation must describe verified reality, not intended future completion.

### Stage 11 — Accept

Present the task for human review using the completion report in Section 11. Include a suggested commit message, but do not commit, push, publish, deploy, or start the next task without explicit approval.

Implementation can be **Ready for Review** after its approved checks pass. It becomes **Accepted** only after explicit human acceptance.

## 4. Task Status Model

| Status | Meaning |
|---|---|
| Proposed | Scope and plan have been suggested but not authorised |
| Approved | A human has authorised the stated task and boundaries |
| In Progress | Approved work is actively being implemented or verified |
| Blocked | Work cannot safely continue without information, authority, or dependency resolution |
| Ready for Review | Implementation and available verification are complete and presented for review |
| Accepted | A human has explicitly accepted the task result |

Implementation completion means the agent believes the approved scope and checks are satisfied. Human acceptance confirms the result is accepted for the project. Never record `Accepted` from implementation evidence alone.

## 5. Definition of Ready

Before implementation, verify proportionately that:

- the business or engineering objective is understood;
- scope and non-goals are defined;
- relevant dependencies and existing changes are understood;
- acceptance criteria are measurable;
- public/private classification is established;
- verification and evaluation approaches are defined; and
- required human approvals are available.

If a missing item materially changes the solution or risk, the task is not ready. For a trivial low-risk change, a short task statement and direct verification may satisfy readiness.

## 6. Definition of Done

The mandatory definition in [`AGENTS.md`](../../AGENTS.md) governs. In practice, work may be marked **Ready for Review** only when:

- approved scope is implemented without unrelated changes;
- acceptance criteria have recorded verification evidence;
- relevant tests, evaluations, and quality checks ran, with gaps reported;
- security, privacy, and publication boundaries were reviewed;
- required documentation reflects the implementation;
- known limitations and blockers are explicit; and
- the diff and repository status were reviewed.

Record human review as pending until explicit acceptance. Do not weaken completion criteria because a task is experimental or AI-generated.

## 7. Small Change and Documentation Workflow

For a low-risk documentation edit, typo, narrow deterministic bug fix, test correction, or behavior-preserving refactor:

1. Confirm the requested change, scope, and applicable approval.
2. Inspect the target, related references, and Git status.
3. Make the smallest focused edit.
4. Run direct checks proportional to the change.
5. Review the diff for unintended changes and sensitive information.
6. Report the result and stop for acceptance.

A full feature specification, architecture diagram, or extensive learning report is unnecessary unless the change alters behavior, contracts, architecture, security, data boundaries, dependencies, or business scope.

## 8. Git Development Workflow

- Inspect branch and status before editing, and determine which changes already belong to the user.
- Preserve unrelated staged, unstaged, and untracked work; never discard or rewrite it without explicit approval.
- Keep diffs limited to the approved task and review both staged and unstaged content before handoff.
- Use a short-lived branch when parallel work, review, or release isolation justifies it; a branch is not required for every small local task.
- Apply the publication checklist in [`PUBLIC_PRIVATE_BOUNDARIES.md`](../project/PUBLIC_PRIVATE_BOUNDARIES.md), including generated and untracked files.
- Never commit, push, publish, or rewrite history without explicit approval.

Suggested commit format:

```text
<type>(<scope>): <imperative summary>
```

Examples include `feat(A-001): validate product input`, `test(A-001): cover missing product fields`, and `docs(project): define development workflow`. A suggested message is not permission to commit.

## 9. Session Startup and Handover

At session start:

1. Read `AGENTS.md`.
2. Inspect branch and Git status.
3. Load `docs/planning/PROGRESS.md` when available.
4. Identify the current approved task and acceptance criteria.
5. Load only the relevant feature, engineering, decision, source, and test context.
6. Confirm scope, permissions, data boundary, and stopping point.

At session end:

1. Record verified changes and repository state.
2. Report tests and evaluations accurately.
3. Record approved decisions in the proper location.
4. Identify blockers, risks, limitations, and unverified assumptions.
5. Update progress when applicable.
6. Recommend the next smallest task.
7. Stop at the approval boundary.

The handover must let a new session resume from repository state without requiring the full prior conversation.

## 10. Business Validation Workflow

For a commercially relevant feature, define before the experiment:

- business hypothesis and expected value;
- approved private validation scenario and data handling;
- success, failure, quality, and cost measures;
- human review and external-action requirements; and
- a decision rule to continue, improve, narrow, or stop.

During and after execution, record actual observations, operating effort and cost, limitations, and the resulting decision. Do not retrofit targets after seeing results or fabricate missing commercial evidence.

Separately approved private experiments may validate an individual feature before the integrated service exists. Public records may contain only approved non-sensitive aggregate learning. A-006 Quotation Generator is not automatically required to validate or offer a standalone lead discovery and qualification service.

This workflow applies the prioritisation already documented in [`ROADMAP.md`](../project/ROADMAP.md); it does not alter roadmap scope.

## 11. Standard Task Completion Report

Scale the following report to the task:

```text
Task: <ID and title>
Status: Ready for Review | Blocked

Implementation:
- <what changed and why>

Files changed:
- <path and purpose>

Acceptance criteria:
- <criterion>: passed | failed | not verified — <evidence>

Verification:
- <command or method>: <actual result>

Architecture decisions:
- <decision, or none>

Security and public/private review:
- <result and limitations>

Production readiness:
- <level and evidence, when applicable>

Known limitations or blockers:
- <item, or none>

Technical learning:
- <key outcome, when applicable>

Suggested commit:
- <message>

Recommended next task:
- <proposal; not started>
```

Do not include empty ceremonial sections in a trivial-change report.

## 12. Workflow Anti-Patterns

Avoid:

- implementing the entire roadmap or beginning the next feature automatically;
- large, mixed, or unreviewable changes;
- excessive planning for trivial work;
- coding without understanding the business outcome;
- unapproved architecture, dependency, provider, or scope changes;
- treating generated code or tests as verified;
- skipping applicable tests, evaluations, or boundary review;
- fabricating completion, verification, or commercial evidence;
- duplicating instructions, status, or decisions across documents;
- losing durable project context between sessions; and
- delaying business validation until a complete platform exists.
