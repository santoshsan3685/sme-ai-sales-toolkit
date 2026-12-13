# AI Development Guide

## Project purpose

SME AI Sales Toolkit is an open-source project exploring reliable, reusable, and human-supervised AI sales workflows for small and medium businesses. Build small features that solve a clear business problem, produce measurable value, and demonstrate production-grade AI engineering.

## Mandatory repository rules

- Work on one small, explicitly approved task at a time. Do not expand scope without human approval.
- Inspect relevant files and `git status` before editing. Preserve user changes and existing content.
- Do not install dependencies, change the technology stack, or make durable architecture decisions without approval.
- Do not commit, push, publish, deploy, contact third parties, or use real customer data without explicit approval.
- Never add credentials, production secrets, confidential business information, or personal data to the repository.
- Use synthetic or explicitly approved, non-sensitive examples. Treat discovered leads as possibilities, not confirmed purchase intent.
- Do not report work as complete unless the stated acceptance criteria have been verified.

## Progressive context loading

Load only the context needed for the current task:

1. At session start, read this file, `docs/planning/PROGRESS.md` when present, and inspect `git status`.
2. For product scope or priorities, read `docs/project/PROJECT_CONTEXT.md` and `docs/project/ROADMAP.md`.
3. For any data, example, integration, or publication decision, read `docs/project/PUBLIC_PRIVATE_BOUNDARIES.md`.
4. Read the current feature specification, relevant architecture decisions, affected code, and tests before planning implementation.
5. Load engineering documents only when applicable; do not read every document by default.

If a referenced document does not exist yet, rely on the repository's current contents and state the missing context instead of inventing policy or project status.

## Small feature development

- Begin with a written problem, user or business value, scope, non-goals, acceptance criteria, and verification plan.
- Prefer the smallest end-to-end change that can be reviewed and measured independently.
- Use plan-driven and spec-driven development for implementation work. Record assumptions and request approval when a choice materially changes scope, risk, cost, dependencies, public interfaces, or architecture.
- Reuse repository workflows and skills where they exist. Introduce a reusable skill only for a demonstrated recurring workflow.
- Keep AI-native development practices separate from AI capabilities implemented by the application.

## Human approval requirements

Obtain explicit approval before:

- starting a new feature or expanding an approved task;
- adding or upgrading dependencies or external services;
- changing public APIs, data models, architecture, security posture, or roadmap scope;
- using non-synthetic business or customer data;
- performing irreversible, external, financial, or production-impacting actions.

Escalate when requirements conflict, sensitive information may be exposed, or verification cannot be completed.

## Public/private boundary

This is a public repository. Public content may include reusable source code, documentation, permitted public data, and synthetic or approved non-sensitive examples. Keep personal financial or employment information, customer identities and contact details, actual customer conversations, confidential operating data, proprietary commercial strategies, private pricing agreements, credentials, and production secrets in approved private systems—not in repository files, fixtures, prompts, logs, issues, or commits.

Follow `docs/project/PUBLIC_PRIVATE_BOUNDARIES.md` when it is available.

## Testing and evaluation

- Define verification before implementation and test behavior at the lowest useful level.
- Add deterministic tests for deterministic behavior and regression risks.
- For AI behavior, define representative cases, measurable quality criteria, failure modes, safety checks, and human-review points. Do not treat a plausible sample output as an evaluation.
- Mock paid, destructive, private, or external side effects in routine tests unless an approved integration test requires them.
- Run the relevant checks and report what ran, what passed, and what could not be verified.

See `docs/engineering/TESTING_AND_EVALUATION.md` when present.

## Session workflow

At startup:

1. Read the mandatory context described above.
2. Confirm the approved task and its acceptance criteria.
3. Inspect applicable project, feature, engineering, and architecture context.
4. Propose a small plan when the work is not trivial.

At completion:

1. Review the diff for correctness, unintended changes, sensitive data, and scope creep.
2. Run checks proportional to the change and record any verification gaps.
3. Update the feature specification or architecture decision only if the approved work changed them.
4. Update `docs/planning/PROGRESS.md` for material work when that file exists.
5. Summarize changed files, verification evidence, risks, and the next proposed task. Do not commit or push unless explicitly requested.

## Definition of done

A task is done only when:

- its approved scope and acceptance criteria are satisfied;
- relevant tests, evaluations, linting, and documentation checks pass, or limitations are clearly reported;
- security, privacy, public-repository, and human-approval requirements are met;
- documentation and progress state accurately reflect verified reality;
- the diff contains no unrelated changes or sensitive information;
- no unresolved blocker is presented as completed work.

## Detailed documentation

Use these documents when present:

- Product context: `docs/project/PROJECT_CONTEXT.md`
- Vision and sequencing: `docs/project/ROADMAP.md`
- Public/private rules: `docs/project/PUBLIC_PRIVATE_BOUNDARIES.md`
- AI-native practices: `docs/engineering/AI_NATIVE_DEVELOPMENT.md`
- Engineering standards: `docs/engineering/ENGINEERING_STANDARDS.md`
- Development workflow: `docs/engineering/DEVELOPMENT_WORKFLOW.md`
- Testing and AI evaluation: `docs/engineering/TESTING_AND_EVALUATION.md`
- Feature specification template: `docs/features/FEATURE_TEMPLATE.md`
- Architecture decisions: `docs/architecture/README.md`
- Current progress and handover: `docs/planning/PROGRESS.md`
- Technical learning: `docs/learning/TECHNICAL_LEARNING.md`
