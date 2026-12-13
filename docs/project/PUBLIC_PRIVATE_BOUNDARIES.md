# Public and Private Repository Boundaries

## Purpose

This document defines how SME AI Sales Toolkit can remain a valuable public engineering project while protecting customer privacy, restricted data, and commercial intellectual property. It governs source code, documentation, examples, prompts, datasets, tests, evaluations, logs, generated artefacts, and AI-agent context.

Mandatory approval and repository rules remain in [`AGENTS.md`](../../AGENTS.md). Product intent is defined in [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md), and planned capabilities are sequenced in [`ROADMAP.md`](ROADMAP.md).

When classification is uncertain, do not publish. Treat the material as private or restricted until a human approves a classification.

## 1. Repository Strategy

The proposed strategy is open-core: reusable engineering remains public, while customer-specific business execution and proprietary commercial capability remain private.

### Public repository: `sme-ai-sales-toolkit`

Purpose:

- reusable AI engineering components;
- reference implementations and demonstration applications;
- architecture and security patterns;
- synthetic datasets, fixtures, tests, and evaluations; and
- technical learning documentation.

Public components must be understandable, executable, and testable without private source code or private data.

### Planned private repository: `sme-ai-business-platform`

Intended purpose:

- commercial services and production integrations;
- customer-specific workflows and business execution;
- proprietary business intelligence and decision logic; and
- revenue-generating capabilities.

The private repository is a plan, not a verified current repository. This document does not create it, approve its architecture, or authorise transferring information into it. Until an approved private system exists, sensitive material must remain only in an approved secure location and must not enter this public repository.

## 2. Information Classification

| Classification | Meaning | Default handling |
|---|---|---|
| **PUBLIC** | Information or implementation explicitly approved for public distribution | May be committed after publication review |
| **PRIVATE** | Commercially sensitive information or implementation restricted to authorised private systems | Do not place in the public repository, public issues, or public AI context |
| **RESTRICTED** | Credentials, secrets, sensitive personal information, financial or contractual data, and material requiring additional security controls | Use only approved access-controlled storage and processing; minimise access and retention |
| **HYBRID** | A feature with a reusable public interface or reference implementation and a separate private commercial implementation | Publish only the approved public portion; review the boundary before every release |

`HYBRID` classifies a feature boundary. It never grants permission to publish private or restricted data, configuration, prompts, outputs, tests, or implementation details.

Classification applies to both content and combinations of content. Several individually public fields may become sensitive when combined. Public information collected for a private commercial purpose does not automatically make the resulting lead list, scoring, or analysis public.

## 3. Feature Classification

All classifications below are proposed defaults. A feature specification must refine the boundary before implementation or publication.

| Feature | Class | Public components | Private components | Sensitive-information risks | Publication requirements |
|---|---|---|---|---|---|
| A-001 Business Context Builder | Hybrid | Generic schemas, validation, context assembly, missing-field detection, synthetic examples | Actual business context, confidential product details, private positioning and constraints | Costs, margins, supplier information, formulations, strategy | Use synthetic inputs and outputs; inspect prompts, fixtures, and traces for business data |
| A-002 Target Customer Identifier | Hybrid | Generic segmentation interfaces, taxonomies, reasoning and evaluation methods | Customer strategy, target-account criteria, private market priorities | Proprietary segmentation, customer identities, inferred sensitive traits | Publish generic logic and synthetic segments; document limits and avoid sensitive-person targeting |
| A-003 Business Lead Discovery | Hybrid | Search-provider interfaces, mock adapters, query contracts, provenance and deduplication patterns | Live search strategy, paid-provider integration, customer-specific queries and lead lists | Contact data, provider credentials, terms-of-use violations, proprietary acquisition strategy | Use mocks or approved public demonstrations; verify source terms, licences, and data permissions |
| A-004 Lead Research and Qualification | Hybrid | Evidence schemas, generic qualification framework, source validation and synthetic cases | Proprietary weights, customer-specific scoring, actual research dossiers and shortlists | Personal data, unsupported inference, sensitive profiling, private scoring logic | Separate evidence from inference; use synthetic records; review bias, provenance, and re-identification risk |
| A-005 Personalised Sales Outreach | Hybrid | Grounded-drafting patterns, generic templates, safety checks and review states | Actual messages, campaigns, recipient data, response history and channel integrations | Personal contact data, confidential conversations, unsolicited outreach, reputation harm | Publish only synthetic drafts; prevent automatic sending; verify consent, grounding, tone, and privacy |
| A-006 Quotation Generator | Hybrid | Deterministic calculations, generic quotation schema, validation and synthetic price examples | Actual costs, margins, negotiated prices, tax configuration, customer quotations and approval rules | Financial and contractual exposure, incorrect commercial terms | Use fictional pricing; test calculations; exclude live terms and require human approval before issue |
| A-007 Sales Workflow Orchestration | Hybrid | Generic workflow contracts, synthetic tools, state-machine and recovery patterns | Production workflows, business rules, credentials, integrations and execution state | Unauthorised actions, leaked tool arguments, proprietary process logic | Use mock tools and bounded permissions; exclude production endpoints, state, and customer-specific logic |
| A-008 AI Evaluation Framework | Hybrid | Generic evaluators, synthetic datasets, scoring contracts and regression patterns | Customer-derived evaluation cases, proprietary benchmarks and commercial quality thresholds | Memorised customer content, provider outputs without rights, disclosure of competitive thresholds | Verify dataset provenance and redistribution rights; sanitise traces; publish only approved thresholds and cases |
| A-009 Human-in-the-Loop Workflows | Hybrid | Generic approval interfaces, states, audit-event schemas and synthetic examples | Approver identities, actual decisions, customer records and production audit logs | Personal data, confidential decisions, access-control leakage | Use fictional actors and records; publish no production audit trail; document authorisation boundaries |
| A-010 Observability and Monitoring | Hybrid | Redacted telemetry schemas, safe instrumentation patterns, dashboards using synthetic data | Production logs, traces, alerts, incident details, usage, revenue and customer metrics | Prompts, outputs, secrets, identifiers and commercial data in telemetry | Default to minimisation and redaction; use synthetic telemetry; test that sensitive fields are not recorded |

## 4. Public Engineering Components

Subject to human approval, dependency licences, source terms, and data permissions, the public repository may contain:

- generic data models, public interfaces, and contracts;
- business-context assembly and generic customer segmentation;
- search-provider interfaces and mock search adapters;
- generic qualification frameworks and structured-output validation;
- tool-execution frameworks and bounded synthetic tools;
- retrieval-augmented generation reference patterns;
- agent-orchestration patterns where justified;
- generic Model Context Protocol implementations;
- deterministic quotation calculations using fictional values;
- generic human-approval mechanisms;
- evaluation frameworks and synthetic evaluation datasets;
- architecture documentation; and
- reusable security and observability patterns.

Public eligibility does not mean automatic publication. Every component must pass the publication review in this document.

## 5. Private Commercial Components

The following must remain in approved private systems:

- actual customer and prospect contact databases;
- customer conversations and response histories;
- commercial lead-acquisition strategies and confidential campaigns;
- proprietary scoring configurations, market priorities, and decision thresholds;
- private data-provider integrations and purchased datasets;
- actual business operating data;
- production costs, margins, negotiated prices, and live quotations;
- production WhatsApp or other communication-channel integrations;
- subscription, billing, and private CRM functionality or data;
- actual revenue, acquisition, conversion, and profitability datasets; and
- proprietary commercial-execution workflows.

Public documentation may describe a generic boundary or capability without revealing the configuration, data, or logic that creates commercial advantage.

## 6. Restricted Information

Restricted information includes:

- API keys, passwords, authentication tokens, and session credentials;
- private keys, certificates, signing material, and production credentials;
- sensitive personal information;
- customer or prospect identity and contact information; and
- non-public financial, payment, contractual, legal, or banking information.

Handling requirements:

1. Collect and retain only what an approved use requires.
2. Store secrets in approved environment-based or dedicated secret-management mechanisms, never in source code.
3. Apply least-privilege access and separate development, test, and production credentials.
4. Do not place restricted information in documentation, fixtures, prompts, outputs, logs, screenshots, issue trackers, AI-agent context, or Git history.
5. Redact or replace sensitive values before sharing diagnostic material.
6. Rotate or revoke exposed credentials; deleting the visible text is not sufficient remediation.

Environment variables can keep a value out of source code, but they do not by themselves provide secure storage, access control, rotation, or auditability.

## 7. AI-Specific Information Leakage

AI systems create additional copies and processing boundaries. Classification must cover:

- system, developer, and user prompts;
- model responses and conversation histories;
- retrieval documents, chunks, metadata, and citations;
- embeddings, vector databases, indexes, and caches;
- agent memory, checkpoints, and workflow state;
- tool arguments, results, errors, and retries;
- MCP requests, responses, resources, and connected services;
- evaluation inputs, expected outputs, grader feedback, and failure samples;
- application traces, debug logs, screenshots, and generated reports; and
- context supplied to AI coding agents.

Required controls:

- Classify data before sending it to a model, tool, provider, or connected service.
- Treat each external provider and tool as a separate data-handling boundary; review its terms, retention, training use, region, access, and deletion controls as appropriate.
- Minimise prompt context and tool payloads; do not provide entire files or datasets when a smaller approved subset is sufficient.
- Separate untrusted retrieved content from instructions and defend against prompt injection and data exfiltration.
- Apply access controls, retention limits, and deletion processes to memory, retrieval stores, traces, and evaluations.
- Test logging and error paths because rejected or failed requests may still contain sensitive payloads.
- Review model-generated content for reproduction of private input, secrets, personal data, unsupported claims, and proprietary logic before publication.

Removing names alone is not reliable anonymisation. Identity may be recovered from phone numbers, addresses, rare products, quotations, transaction patterns, locations, combinations of attributes, metadata, or quoted conversation text. Prefer synthetic data. Where real-derived data is proposed, assess re-identification risk and obtain explicit approval.

## 8. Public and Private Dependency Architecture

The intended dependency direction is:

```text
Public: sme-ai-sales-toolkit
  interfaces + reusable components + synthetic implementations
                       ^
                       | consumes
                       |
Private: planned sme-ai-business-platform
  customer adapters + proprietary logic + production execution
```

Principles:

- Private applications may consume public components.
- Public components must not import, require, or fetch private source code or private data.
- Define clean interfaces and use dependency injection where it improves boundary enforcement and testability.
- Supply synthetic or mock implementations for public tests and demonstrations.
- Keep a single reusable public implementation rather than copying it into private code.
- Place genuinely proprietary implementation behind the public contract instead of encoding it in public configuration, tests, examples, comments, or documentation.
- Ensure the public repository remains independently understandable, executable, and testable.
- Do not publish private package names, endpoints, schemas, or internal topology unless explicitly approved.

This is boundary guidance, not approval of a specific package structure, deployment topology, framework, or cross-repository integration. Durable architecture choices require separate review and approval.

## 9. Real-World Business Validation

Reusable public features may be evaluated against real business scenarios only through separately approved private execution.

The public repository may contain:

- fictional businesses and products;
- synthetic prospect and evidence records;
- generic validation methods and experiment templates; and
- approved non-sensitive aggregate outcomes that cannot identify a business, person, strategy, or commercial arrangement.

An approved private environment may contain:

- actual products and business context;
- actual leads and qualification records;
- customer outreach and conversations;
- conversion tracking; and
- commercial outcomes.

Feature-level experiments described in the roadmap do not authorise publishing their inputs or outputs. Public learnings should state general findings without customer identity, exact private metrics, strategy, pricing, or traceable combinations of facts.

A potential prospect is a business that appears relevant based on available evidence. It is not evidence of purchase intent, authority, budget, consent to contact, or a confirmed opportunity. Buying intent must be supported by direct, appropriately obtained evidence and human review.

## 10. Publication and Git Safety

Before committing, opening a pull request, publishing a release, sharing a demonstration, or supplying repository content to an external system, review:

- [ ] Git status, complete diffs, staged files, untracked files, and generated artefacts
- [ ] Credentials, tokens, private endpoints, account identifiers, and environment values
- [ ] Proprietary source code, configuration, scoring, prompts, and commercial logic
- [ ] Customer, prospect, employee, partner, and other personal data
- [ ] Third-party data terms, collection permissions, and redistribution rights
- [ ] Dependency, code, content, model-output, and dataset licensing
- [ ] Test fixtures, snapshots, caches, notebooks, databases, and evaluation failures
- [ ] Prompt examples, model responses, conversation exports, RAG documents, and agent memory
- [ ] Logs, traces, stack traces, tool calls, analytics, and generated documentation
- [ ] Screenshots, recordings, metadata, filenames, demonstration outputs, and hidden fields
- [ ] Whether aggregation or anonymisation still permits re-identification
- [ ] Whether a human has approved any uncertain or hybrid boundary

`.gitignore` reduces accidental inclusion of known file patterns; it is not a security boundary. It does not protect tracked content, arbitrary filenames, copied output, staged files, Git objects, remote caches, screenshots, or data already shared with a provider.

Removing exposed information in a later commit does not automatically remove it from Git history, forks, clones, caches, releases, logs, or provider retention. If accidental exposure is suspected:

1. Stop publication, sharing, and further propagation.
2. Do not repeat the sensitive value in a public issue, commit, or chat.
3. Report the exposure privately to the authorised owner.
4. Revoke or rotate affected secrets and restrict access where applicable.
5. Preserve only the minimum evidence needed for an approved investigation.
6. Seek approval for history remediation, provider deletion requests, notifications, and other response actions.

## 11. Classification Decision Process

For every new feature, dataset, integration, example, or generated artefact:

1. Identify the reusable engineering functionality.
2. Identify commercially sensitive functionality and competitive value.
3. Identify data categories, provenance, external integrations, provider boundaries, and terms.
4. Classify the material as public, private, restricted, or hybrid.
5. Define the public interface and private implementation boundary.
6. Identify safe synthetic examples, mocks, and evaluation cases.
7. Review licensing, privacy, security, re-identification, and publication risks.
8. Obtain human approval when required or when classification remains uncertain.

Record the resulting classification and publication criteria in the feature specification. Reassess it when data, providers, integrations, outputs, or business use changes.

## 12. Licensing Considerations

The public repository currently uses the Apache License 2.0. Published project code may be used commercially subject to that licence's terms, including applicable notice, attribution, and patent provisions. This document is operational guidance, not legal advice.

Open-source publication does not protect the underlying business idea, prevent competition, guarantee ownership of third-party material, or make confidential information recoverable after disclosure. Protect commercial advantage through careful boundary design and private execution, not by assuming the licence prevents reuse.

Before publication:

- confirm compatibility and notice requirements for dependencies and copied code;
- confirm redistribution rights for datasets, web content, prompts, model outputs, images, and documentation;
- comply with data-source and provider terms; and
- exclude material whose licence, ownership, provenance, or permission is unclear.

Do not change the repository licence or add third-party material without the required approval and rights review.
