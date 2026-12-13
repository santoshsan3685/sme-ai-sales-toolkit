# [Feature ID] — [Feature Name]

> Replace bracketed placeholders, remove instructional text, and keep detail proportional to risk and complexity. Mark an irrelevant section **Not applicable — [reason]** rather than inventing content.

Follow [`AGENTS.md`](../../AGENTS.md), the [`DEVELOPMENT_WORKFLOW.md`](../engineering/DEVELOPMENT_WORKFLOW.md), [`ENGINEERING_STANDARDS.md`](../engineering/ENGINEERING_STANDARDS.md), [`TESTING_AND_EVALUATION.md`](../engineering/TESTING_AND_EVALUATION.md), and [`PUBLIC_PRIVATE_BOUNDARIES.md`](../project/PUBLIC_PRIVATE_BOUNDARIES.md).

## 1. Feature Metadata

| Field | Value |
|---|---|
| Feature ID | [A-XXX] |
| Feature name | [Name from roadmap] |
| Milestone | [M#] |
| Priority | [P0 / P1 / P2 / P3] |
| Status | [Proposed / Approved / In Progress / Blocked / Ready for Review / Accepted] |
| Classification | [Public / Private / Restricted / Hybrid] |
| Target readiness | [Level 0 / 1 / 2 / 3 / 4] |
| Owner/approver | [Role or approved identifier] |
| Last updated | [YYYY-MM-DD] |

## 2. Business Problem and Value

### Problem statement

[What business problem exists?]

### Target user and current pain

- **Target user:** [Who experiences the problem?]
- **Current pain/workaround:** [What happens today?]

### Expected value

- **Business value:** [What improves and why does it matter?]
- **Commercial hypothesis:** [Optional testable hypothesis, or not applicable]
- **Measurable outcome:** [Metric and desired direction; do not claim an achieved result]

## 3. Requirements

### User story

As a [user], I want [capability], so that [value].

### Functional requirements

- FR-01: [Observable behavior]
- FR-02: [Observable behavior]

### Non-functional requirements

- NFR-01: [Reliability, security, privacy, performance, cost, or usability requirement]

### Scope

- [Included capability]

### Non-goals

- [Explicit exclusion]

### Assumptions

- [Assumption and how it will be validated]

### Dependencies

- [Approved feature, interface, data, provider, or decision; state “none” if applicable]

## 4. Technical Design

### Proposed architecture

[Smallest design that satisfies the requirements. Link an approved architecture decision if one exists.]

### Contracts

| Contract | Definition |
|---|---|
| Input | [Fields, types, required/optional, validation] |
| Output | [Fields, types, guarantees, provenance] |
| Errors | [Validation, dependency, timeout, or domain errors] |
| Partial result | [Meaning and handling, or not applicable] |

### Data flow

```text
[Input] -> [Validation] -> [Business/AI processing] -> [Validated output]
```

### Business rules

- BR-01: [Deterministic rule; keep deterministic logic out of prompts]

### AI concepts

[Relevant prompt, context, structured-output, retrieval, tool, or model behavior—or not applicable.]

### Alternatives and trade-offs

| Option | Advantages | Disadvantages | Decision |
|---|---|---|---|
| [Option] | [Benefit] | [Cost/risk] | [Selected/rejected and why] |

## 5. AI-Native Development Approach

Use only capabilities verified as available and justified for this feature.

| Capability | Use? | Justification and boundary |
|---|---|---|
| Skills | [Yes/No] | [Relevant existing skill; do not create one automatically] |
| Planning | [Yes/No] | [Planning depth required] |
| Subagents/review agents | [Yes/No] | [Independent work that benefits] |
| MCP/external connectors | [Yes/No] | [Approved capability, permissions, data, cost, side effects] |
| Repository tools | [Yes/No] | [Search, tests, linters, static analysis] |
| AI-assisted review | [Yes/No] | [Review scope and independence] |

## 6. Incremental Implementation Plan

Prefer independently verifiable vertical tasks of approximately 30–90 minutes. Use `<feature-id>.<two-digit sequence>`; roadmap inclusion does not approve these tasks.

| Task ID | Objective/outcome | Expected files | Acceptance criteria | Verification | Dependencies | Status | Approval required |
|---|---|---|---|---|---|---|---|
| A-XXX.01 | [Working increment] | [Paths] | [Observable result] | [Command/method] | [Items] | Proposed | [Yes: scope/dependency/etc.] |

## 7. Acceptance Criteria

### Technical correctness

- AC-T01: Given [condition], when [action], then [observable result].

### AI quality

- AC-AI01: [Metric/property and threshold, or not applicable for a deterministic feature]

### Commercial usefulness

- AC-B01: [Private validation signal or not yet validated]

Technical completion does not establish AI quality or commercial value. Record each result separately in Section 13.

## 8. Testing Strategy

Reference [`TESTING_AND_EVALUATION.md`](../engineering/TESTING_AND_EVALUATION.md); include only applicable layers.

| Test type | Behavior/cases | Isolation or dependency | Pass condition |
|---|---|---|---|
| Unit | [Rules and edge cases] | [Local] | [Expected result] |
| Contract | [Input/output/provider contract] | [Fake/mock/schema] | [Expected result] |
| Integration | [Component boundary] | [Approved test dependency] | [Expected result] |
| Regression | [Known failure] | [Fixture] | [Failure does not recur] |
| Failure | [Timeout/invalid/partial/unavailable] | [Controlled fault] | [Safe explicit behavior] |
| Security | [Validation/injection/permissions/leakage] | [Synthetic adversarial case] | [No unsafe behavior] |

## 9. AI Evaluation Strategy

**Applicability:** [Applicable / Not applicable — entirely deterministic because …]

| Item | Definition |
|---|---|
| Evaluation dimensions | [Grounding, relevance, completeness, consistency, safety, etc.] |
| Representative cases | [Normal, edge, ambiguous, adversarial, failure] |
| Expected properties | [Required, forbidden, explicitly unknown] |
| Reference evidence | [Ground truth, labelled set, source evidence, or limitations] |
| Metrics and thresholds | [Feature-specific measures and minimums] |
| Evaluation methods | [Deterministic grader, calibrated model grader, human rubric] |
| Critical safety failures | [Zero-tolerance outcomes] |
| Versions | [Model, prompt, schema, dataset, rubric] |
| Latency budget | [Limit and measurement method] |
| Cost budget | [Per case/run/output limit] |
| Human review | [Role, rubric, sample, decision] |

When relevant, consider precision, recall, evidence completeness, duplicate rate, unsupported-claim rate, and qualification accuracy. Define denominators and error costs. If complete ground truth is unavailable, state what the metric can and cannot establish; do not present an estimate as proven accuracy.

## 10. Security and Public/Private Boundaries

| Concern | Decision/control |
|---|---|
| Data classification | [Public/private/restricted/hybrid inputs and outputs] |
| Sensitive information | [Fields to exclude, minimise, redact, or retain privately] |
| External providers | [Data sent, retention/training boundary, approval] |
| Prompt injection | [Threat and test, or not applicable] |
| Tool permissions | [Allowed actions, limits, human gate] |
| Human approvals | [Consequential decisions/actions] |
| Publication | [Public components, private components, review requirements] |
| Safe examples | [Synthetic scenario and prohibited real data] |

## 11. Business Validation

Real inputs, identities, reports, pricing, and commercial results remain in approved private systems.

- **Hypothesis:** [Testable value claim]
- **Experiment:** [Small approved private scenario]
- **Success/failure metrics:** [Predeclared measures]
- **Operating costs:** [Time, model/tool cost, human effort]
- **Human review:** [Reviewer and decision rubric]
- **Actual observations:** [Not run / private evidence / approved aggregate finding]
- **Decision:** [Continue / improve / narrow / stop / pending]

## 12. Technical Learning

- **AI engineering concepts:** [Concept and application]
- **Important code:** [Paths/sections and why they matter]
- **Design patterns:** [Pattern or “none required”]
- **Architecture trade-offs:** [Decision and alternative]
- **Production failures:** [Likely scenario and handling]
- **Hands-on exercise:** [Small extension or test]
- **Interview questions:** [Three to five feature-specific questions where appropriate]

## 13. Completion Evidence

Complete from actual results; never pre-fill success.

- **Files changed:** [Paths and purpose]
- **Acceptance criteria:** [ID → passed/failed/not verified with evidence]
- **Tests:** [Command/method and actual result]
- **AI evaluations:** [Configuration, cases, metrics, thresholds, result, variance]
- **Security/boundary review:** [Result and limitations]
- **Readiness achieved:** [Level and evidence]
- **Known limitations:** [Items]
- **Blockers:** [Items or none]
- **Human acceptance:** [Pending / Accepted by authorised human on YYYY-MM-DD]
- **Suggested commit:** [`<type>(<feature-id>): <imperative summary>`]
- **Next recommended task:** [Task ID and title; not started]
