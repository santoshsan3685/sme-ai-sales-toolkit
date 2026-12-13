# Testing and Evaluation

## Purpose

Testing verifies deterministic software behavior; evaluation measures whether nondeterministic AI behavior is useful, reliable, safe, and economical. Both begin with the first relevant vertical slice and produce evidence for acceptance criteria.

Mandatory completion rules remain in [`AGENTS.md`](../../AGENTS.md). Apply [`ENGINEERING_STANDARDS.md`](ENGINEERING_STANDARDS.md) for the quality bar, [`DEVELOPMENT_WORKFLOW.md`](DEVELOPMENT_WORKFLOW.md) for execution and reporting, and [`PUBLIC_PRIVATE_BOUNDARIES.md`](../project/PUBLIC_PRIVATE_BOUNDARIES.md) for data handling.

## 1. Core Principles

- Define verification with the feature specification, before or alongside implementation.
- Test behavior at the lowest useful level and add broader tests only for meaningful boundaries.
- Keep deterministic checks repeatable, isolated, and fast enough for routine use.
- Evaluate AI outputs across representative cases; one good response proves only that one response occurred.
- Separate technical correctness, AI quality, human usefulness, and commercial outcomes.
- Use synthetic data by default and never hide skipped, unavailable, or failed checks.
- Scale test and evaluation effort to feature risk and production-readiness target.

## 2. Verification Layers

| Layer | Purpose | Typical use |
|---|---|---|
| Unit tests | Verify a focused deterministic rule | Validation, transformation, scoring, calculations |
| Contract tests | Verify stable inputs, outputs, and replaceable boundaries | Provider adapters, schemas, serialisation |
| Integration tests | Verify approved components working together | Model adapter with parser, search adapter with provenance |
| End-to-end tests | Verify a critical user-visible path | Product input to reviewable business context |
| Regression tests | Prevent recurrence of an observed defect or quality failure | Invalid output, missing evidence, unsafe fallback |
| Security tests | Exercise applicable abuse and leakage cases | Injection, permissions, redaction, secrets, unsafe tools |
| AI evaluations | Measure nondeterministic quality and reliability | Grounding, completeness, relevance, uncertainty |
| Human review | Judge context-dependent usefulness and consequential output | Segment relevance, prospect report, outreach draft |

Prefer many focused tests and a small number of meaningful integration or end-to-end checks. Do not reproduce the same assertion at every layer.

## 3. Deterministic Test Standards

- Follow arrange–act–assert or an equally clear structure.
- Name tests by behavior and condition rather than implementation detail.
- Cover valid input, boundaries, missing or invalid input, and expected failure behavior.
- Control time, randomness, identifiers, and environment state when they affect results.
- Test public behavior rather than private implementation unless an internal rule has independent risk.
- Add a regression test before or with every defect fix when practical.
- Keep tests independent of order and production resources.
- Treat flaky tests as defects; fix, quarantine with an owner and reason, or remove only if obsolete.

Coverage can reveal untested code but is not proof of useful assertions. Set a coverage threshold only after the codebase and risk justify one.

## 4. External Integration Testing

Routine tests must use fakes, mocks, recorded synthetic responses, or local adapters for paid, rate-limited, private, destructive, or side-effecting services. Test:

- request construction and response validation;
- explicit timeouts and error translation;
- retryable versus permanent failures;
- rate limits, partial results, and unavailable dependencies;
- idempotency and duplicate execution where side effects exist; and
- cost, permission, and execution limits.

Live-provider tests require explicit approval, non-production credentials, bounded spend, safe data, and a clear reason the contract cannot be verified locally. They must be separately selectable and must not run implicitly during routine tests or public contributions.

## 5. AI Evaluation Design

Every AI-powered feature specification should define:

1. **Capability:** the behavior being measured and its business purpose.
2. **Cases:** representative normal, edge, ambiguous, adversarial, and failure inputs.
3. **Expected properties:** what must be present, absent, grounded, or explicitly unknown.
4. **Metrics:** measurable quality, safety, reliability, latency, and cost signals.
5. **Thresholds:** minimum acceptance and any critical zero-tolerance failures.
6. **Grading method:** deterministic checks, model grading, human review, or a justified combination.
7. **Execution controls:** model, prompt, configuration, repetitions, and budgets.
8. **Failure handling:** how regressions are investigated, recorded, and prevented.

Prefer deterministic graders for schema validity, required fields, forbidden claims, citation existence, calculation accuracy, and exact business rules. Use rubric-based human or model grading only for qualities that cannot be judged reliably with deterministic code.

Model-based graders must have a defined rubric, structured result, tested examples, and human calibration. They are fallible measurements, not ground truth.

## 6. Evaluation Case and Data Management

- Use synthetic, licensed, or explicitly approved non-sensitive cases in this public repository.
- Give cases stable identifiers and document their purpose, expected properties, and provenance.
- Include realistic variation without copying customer conversations or confidential business details.
- Separate development cases from a held-out regression set when tuning could overfit the evaluation.
- Version material prompt, model, rubric, schema, and dataset changes with the result.
- Review generated synthetic data for realism, bias, accidental sensitive content, and circular expectations.
- Store private real-business cases and outputs only in an approved private environment.

Public reports may include approved aggregate findings, but not identifiable inputs, raw private outputs, proprietary thresholds, or traceable commercial results.

## 7. Quality and Safety Dimensions

Select only dimensions relevant to the feature:

- contract and schema validity;
- factual grounding and source provenance;
- completeness and missing-information detection;
- relevance and actionability;
- unsupported-claim and hallucination rate;
- correct separation of evidence, inference, and uncertainty;
- consistency across repeated runs;
- privacy and sensitive-data leakage;
- prompt-injection resistance and instruction hierarchy;
- tool selection, argument validity, permissions, and side effects;
- fairness or harmful profiling risks;
- human-review effort; and
- graceful failure when evidence or dependencies are insufficient.

For lead-related features, prospect relevance must never be scored as confirmed buying intent unless direct, appropriately obtained evidence supports that conclusion.

## 8. Reliability, Latency, and Cost

For each approved model or paid-tool integration, measure where available:

- success, validation-failure, provider-failure, and timeout rates;
- latency distribution, including a percentile appropriate to expected usage;
- input, cached, reasoning, and output token usage when exposed;
- model and tool calls per task;
- retries and fallback use;
- estimated and observed cost per case and useful output; and
- quality-versus-cost trade-offs across approved configurations.

Set budgets in the feature specification before broad evaluation. Bound repetitions, concurrency, retries, output size, and total spend. Optimise only after measurement, and do not improve cost by silently weakening accepted quality or safety.

## 9. Security Evaluation

Add applicable cases when the corresponding capability appears:

- malformed, oversized, and unexpected inputs;
- attempts to expose secrets, private context, system instructions, or other users' data;
- prompt injection and indirect injection for retrieval and lead discovery;
- unauthorised tools, arguments, files, network targets, or external actions;
- unsafe retries or duplicate consequential operations;
- sensitive content in logs, traces, caches, errors, or evaluation artefacts;
- dependency and secret scanning when CI is introduced; and
- redaction behavior at the first approved LLM integration.

Security evaluation supplements threat analysis and code review; a passing test set does not prove absence of vulnerabilities.

## 10. Human Evaluation

Use human review when quality depends on business context, judgement, tone, or consequence. Define:

- reviewer role and required context;
- a short rubric with observable rating anchors;
- blind or randomised comparison where useful;
- how disagreements and uncertain ratings are handled; and
- the decision supported by the review.

Measure reviewer effort as well as output quality. A feature that produces acceptable output only after excessive correction may not deliver useful business value.

Human acceptance of a feature is distinct from a human quality rating for an evaluation case.

## 11. Regression and Release Gates

- Add stable failure cases to the regression set after defects or evaluation regressions.
- Compare results using the same case set and recorded configuration.
- Block acceptance for failed deterministic tests, invalid contracts, critical safety failures, or feature-specific threshold violations.
- Investigate changed results before updating expected outputs or lowering thresholds.
- Require explicit approval for accepted quality regressions or changed safety criteria.
- Keep live evaluations opt-in and use deterministic and synthetic checks as the default CI gate.

Introduce automated evaluation regression testing with the first AI-powered feature. Statistical variation must be reported; do not describe a small score difference as an improvement without sufficient evidence.

## 12. Test Organisation and Execution

The minimal Python and CI setup tasks will define exact directories, commands, and tools. Until then:

- keep tests close to the behavior they verify through clear naming and structure;
- separate routine deterministic tests from approved live-provider evaluations;
- tag or otherwise select slow, integration, security, and live tests once tooling exists;
- ensure a new contributor can discover the standard local command; and
- make CI run the stable, non-secret, non-destructive checks required for each change.

Do not add a runner, plugin, coverage service, evaluation framework, or hosted platform without a demonstrated requirement and approval.

## 13. Results and Completion Evidence

Report:

- command or evaluation method and configuration;
- cases run, passed, failed, skipped, and unavailable;
- metric results against predeclared thresholds;
- important failures, variance, and limitations;
- model, prompt, dataset, and rubric versions where applicable;
- measured latency and cost where applicable; and
- links or paths to safe, reproducible artefacts.

Never report an unexecuted test as passed, suppress a failing result, expose private evaluation data, or use commercial outcomes as technical test evidence. Follow the task completion format in [`DEVELOPMENT_WORKFLOW.md`](DEVELOPMENT_WORKFLOW.md).

## 14. Proportional Minimums

| Change | Minimum expected evidence |
|---|---|
| Documentation-only | Formatting, links, scope, and sensitive-information review |
| Deterministic component | Unit tests for main behavior, boundaries, and failures |
| External adapter | Contract tests plus timeout, error, and mock behavior |
| AI-powered feature | Contract validation, representative evaluation set, safety cases, latency and cost measurement |
| Controlled business pilot | Prior levels plus human rubric, operating-cost measurement, privacy review, and approved private observations |
| Production service | Prior levels plus integration, recovery, security, monitoring, and release-gate evidence |

These are minimums, not exhaustive checklists. Feature risk, data sensitivity, and readiness target determine additional evidence.

## 15. Anti-Patterns

Avoid:

- testing only the happy path;
- asserting implementation details instead of behavior;
- using live paid services in routine unit tests;
- hiding skipped, flaky, or unavailable checks;
- treating snapshots as sufficient semantic validation;
- tuning prompts only against the evaluation set;
- changing rubrics or thresholds to make a regression pass;
- using a model grader without calibration;
- reporting a single response as an evaluation;
- ignoring latency, cost, or human correction effort;
- placing private business data in public fixtures or reports; and
- fabricating test, evaluation, or commercial evidence.
