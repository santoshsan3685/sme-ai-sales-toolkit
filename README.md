# SME AI Sales Toolkit

> **You manufacture. AI helps you sell.**

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-Apache%202.0-yellow.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Foundation%20in%20progress-lightgrey.svg)](#project-status)

An open-source AI engineering toolkit for helping small and medium businesses understand their products, identify potential customers, discover evidence-backed sales opportunities, and execute human-supervised sales workflows.

The project is built as a sequence of small, independently useful business capabilities. Advanced AI infrastructure is introduced only when a validated feature requires it.

## Table of Contents

- [Business Problem](#business-problem)
- [What Makes This Project Different](#what-makes-this-project-different)
- [First Product](#first-product)
- [Planned Capabilities](#planned-capabilities)
- [Architecture Direction](#architecture-direction)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Development Approach](#development-approach)
- [Testing and Evaluation](#testing-and-evaluation)
- [Responsible AI and Data Boundaries](#responsible-ai-and-data-boundaries)
- [Roadmap](#roadmap)
- [Project Status](#project-status)
- [License](#license)

## Business Problem

Many small businesses manufacture good products but struggle to reach suitable customers because they have limited customer networks, market intelligence, marketing resources, sales expertise, and distribution channels.

The fundamental problem is not generating more marketing text. It is helping a business:

1. understand and structure its product information;
2. identify relevant customer segments;
3. discover specific potential buyers or channel partners;
4. qualify prospects using traceable evidence;
5. prepare appropriate, human-reviewed sales actions; and
6. measure whether the workflow creates commercial value.

## What Makes This Project Different

SME AI Sales Toolkit is not intended to become a generic chatbot or content generator.

- **Business-first:** features begin with a measurable sales problem.
- **Evidence-backed:** discovered prospects require sources, provenance, and explicit uncertainty.
- **Human-supervised:** consequential sales actions remain under human control.
- **Incremental:** each vertical slice must produce a working, reviewable capability.
- **Evaluation-driven:** AI output quality, reliability, latency, and cost are measured.
- **Production-oriented:** security, testability, observability, and failure handling grow with real requirements.
- **Open-core:** reusable engineering remains public while customer data and proprietary commercial execution remain private.

A potential prospect is not proof of purchase intent, budget, authority, or consent to contact. The toolkit does not guarantee sales or revenue.

## First Product

The first planned micro-product is an **AI Lead Discovery and Qualification Engine**:

```text
Product information
  -> Structured business context
  -> Potential customer segments
  -> Business search strategy
  -> Prospect discovery
  -> Evidence collection
  -> Lead qualification
  -> Human review
  -> Sales action
```

Development begins with **A-001 — Business Context Builder**, which will validate product information, assemble structured business context, identify missing information, and later evaluate justified AI enrichment.

The first public demonstration will be added only after A-001 produces verified output using synthetic data.

## Planned Capabilities

| ID | Capability | Business outcome | Status |
|---|---|---|---|
| A-001 | Business Context Builder | Convert product information into structured business context | Planned |
| A-002 | Target Customer Identifier | Identify relevant potential customer segments | Planned |
| A-003 | Business Lead Discovery | Discover specific potential business prospects | Planned |
| A-004 | Lead Research and Qualification | Qualify prospects using supporting evidence | Planned |
| A-005 | Personalised Sales Outreach | Prepare grounded, reviewable sales approaches | Planned |
| A-006 | Quotation Generator | Produce deterministic, reviewable quotation drafts | Planned |
| A-007 | Sales Workflow Orchestration | Coordinate validated multi-step sales workflows | Planned |
| A-008 | AI Evaluation Framework | Measure AI quality, safety, reliability, latency, and cost | Planned |
| A-009 | Human-in-the-Loop Workflows | Gate consequential actions through human decisions | Planned |
| A-010 | Observability and Monitoring | Make runtime behavior and failures diagnosable | Planned |

Roadmap placement does not mean a feature has been implemented or approved for development.

## Architecture Direction

The architecture grows with validated capabilities rather than starting as a complete platform:

```text
CURRENT FOUNDATION
Repository instructions + project context + engineering standards
  -> Minimal Python package
  -> Tests and continuous integration

M1: BUSINESS AND PRODUCT INTELLIGENCE
Product input -> validation -> business context -> customer segments

M2: LEAD DISCOVERY AND QUALIFICATION
Search strategy -> provider interfaces -> prospects -> evidence -> qualification

M3-M4: COMMERCIALLY USEFUL SERVICE
Opportunity report -> human review -> approved private business validation

M5-M6: JUSTIFIED PRODUCTION CAPABILITIES
Workflow state -> tools -> approvals -> evaluation -> observability -> deployment
```

Potential technologies such as Pydantic, LLM APIs, retrieval-augmented generation, FastAPI, PostgreSQL, LangGraph, MCP, Docker, and cloud services are not current requirements. Each requires a feature-level justification and approval.

## Project Structure

```text
sme-ai-sales-toolkit/
├── AGENTS.md
├── README.md
├── LICENSE
├── pyproject.toml                 # Python metadata and tool configuration
├── .python-version               # Local Python minor version
├── uv.lock                       # Reproducible development dependency lockfile
├── docs/
│   ├── engineering/              # Development, quality, workflow, and evaluation guidance
│   ├── features/                 # Reusable feature specification template
│   ├── planning/                 # Verified progress and session handover
│   └── project/                  # Product context, roadmap, and repository boundaries
└── src/
    └── sme_ai_sales/             # Public Python package
        └── __init__.py
```

Future directories such as `tests`, `integrations`, `api`, `workflows`, `agents`, `memory`, or `deployment` will be created only when an approved capability needs them.

## Getting Started

### Prerequisites

- Python 3.11 or newer
- [`uv`](https://docs.astral.sh/uv/) for environment and dependency management

### Development setup

The minimal Python setup and lockfile have been verified locally. M0-11 remains pending human acceptance.

```bash
git clone https://github.com/santoshsan3685/sme-ai-sales-toolkit.git
cd sme-ai-sales-toolkit

uv sync --locked
uv run python -c "import sme_ai_sales"
uv run ruff check .
uv run ruff format --check .
```

The commands above were verified during M0-11.02. Pytest and continuous integration will be introduced separately in M0-12.

## Development Approach

Every meaningful feature follows the repository workflow:

```text
Discover
  -> Specify
  -> Design
  -> Plan
  -> Human approval
  -> Implement a small task
  -> Test and evaluate
  -> Review
  -> Learn
  -> Document
  -> Human acceptance
```

Implementation tasks should usually be understandable and verifiable within approximately 30–90 minutes. The repository does not automatically proceed from one task or feature to the next.

Start with:

- [`AGENTS.md`](AGENTS.md) — mandatory repository instructions
- [`PROJECT_CONTEXT.md`](docs/project/PROJECT_CONTEXT.md) — business and product context
- [`ROADMAP.md`](docs/project/ROADMAP.md) — business-first implementation sequence
- [`PROGRESS.md`](docs/planning/PROGRESS.md) — verified current state and next action
- [`DEVELOPMENT_WORKFLOW.md`](docs/engineering/DEVELOPMENT_WORKFLOW.md) — step-by-step execution workflow

## Testing and Evaluation

Deterministic behavior is tested with deterministic tests. AI-powered behavior additionally requires representative evaluation cases, measurable thresholds, failure scenarios, security checks, latency and cost budgets, and defined human-review points.

One plausible model response is a demonstration, not evidence of reliability.

See [`TESTING_AND_EVALUATION.md`](docs/engineering/TESTING_AND_EVALUATION.md).

## Responsible AI and Data Boundaries

This is a public repository. Public examples must use synthetic or explicitly approved non-sensitive data.

Do not publish:

- customer identities or contact details;
- actual customer conversations or lead lists;
- confidential product, pricing, cost, margin, or contract information;
- proprietary commercial strategies or private scoring logic;
- API credentials, tokens, secrets, or production configuration; or
- identifiable private evaluation or commercial results.

Real-world business experiments require separately approved private execution. See [`PUBLIC_PRIVATE_BOUNDARIES.md`](docs/project/PUBLIC_PRIVATE_BOUNDARIES.md).

## Roadmap

| Milestone | Outcome |
|---|---|
| M0 | AI-native repository and engineering foundation |
| M1 | Business and product intelligence |
| M2 | Evidence-backed lead discovery and qualification |
| M3 | Human-reviewable sales opportunity assistance |
| M4 | First commercially usable service |
| M5 | Justified agentic sales workflows |
| M6 | Production engineering and AI reliability |
| M7 | Validated future industry extensions |

Commercial learning begins with small private feature-level experiments; it does not wait for the entire platform. See the full [`ROADMAP.md`](docs/project/ROADMAP.md).

## Project Status

**Foundation in progress.**

Completed and accepted:

- Persistent project and engineering documentation
- Public/private repository boundaries
- Business-first roadmap and development workflow
- Testing and AI-evaluation strategy
- Reusable feature specification template

In progress:

- M0-11 — Minimal Python project setup

Not yet implemented:

- Application features A-001 through A-010
- Automated tests and CI
- LLM, search, API, database, agent, memory, or deployment integrations

Verified current state is maintained in [`PROGRESS.md`](docs/planning/PROGRESS.md).

## License

Licensed under the [Apache License 2.0](LICENSE).
