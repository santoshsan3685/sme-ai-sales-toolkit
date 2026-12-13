# Project Context

## 1. Project Identity

| Attribute | Value |
|---|---|
| Project name | SME AI Sales Toolkit |
| Repository | `sme-ai-sales-toolkit` |
| Visibility | Public |
| Tagline | You manufacture. AI helps you sell. |
| Project type | Reusable AI engineering toolkit for small business sales and customer acquisition |

SME AI Sales Toolkit explores how reliable, reusable, and human-supervised AI workflows can help small businesses find and act on relevant sales opportunities. It is both a practical toolkit and a reference project for production-oriented AI engineering.

## 2. Core Business Problem

Small businesses may manufacture good products yet struggle to sell them because they have limited customer networks, marketing resources, market intelligence, sales expertise, and distribution channels.

The fundamental problem is to help these businesses discover relevant potential customers and convert credible sales opportunities into profitable business. Technology is useful only when it improves this business process responsibly and measurably.

## 3. Product Objectives

The project intends to help users:

- understand and structure business and product information;
- identify relevant customer segments;
- discover potential sales opportunities;
- qualify business leads using evidence;
- prepare personalised sales communication;
- support human-supervised sales execution; and
- measure actual business outcomes.

These are product objectives, not claims about currently implemented functionality.

## 4. Target Users

The intended users include:

- small manufacturers;
- micro-enterprises;
- local businesses;
- home-based businesses;
- product distributors;
- artisans;
- custom product manufacturers; and
- small business sales teams.

Specific user needs and willingness to adopt the toolkit remain subject to validation.

## 5. Core Product Differentiation

This project must not become another generic chatbot or marketing content generator. Its primary focus is actionable customer discovery, evidence-backed lead qualification, credible sales opportunities, and measurable business value.

Generated text may support a workflow, but it is not the product outcome. The useful outcome is a better-informed, human-approved sales action backed by traceable evidence.

## 6. First Micro-Product

The first planned micro-product is the **AI Lead Discovery and Qualification Engine**. Its intended workflow is:

```text
Product information
  -> Business context
  -> Customer segmentation
  -> Search strategy
  -> Business discovery
  -> Evidence collection
  -> Lead qualification
  -> Human review
  -> Sales action
```

The engine should transform product information into a reviewable set of potential prospects, supporting evidence, and qualification reasoning. A discovered or highly ranked prospect is not proof of current demand, purchase authority, budget, or buying intent. Confirmed buying intent requires direct, appropriately obtained evidence and human interpretation.

This micro-product is planned; it has not yet been implemented or commercially validated.

## 7. Reference Business Use Cases

The repository may use sanitised scenarios to develop and evaluate reusable workflows. All examples must be synthetic or explicitly approved and non-sensitive.

### Natural beverage manufacturer

A fictional small manufacturer offers shelf-stable natural beverages and wants to identify potentially relevant independent retailers, wellness businesses, and corporate buyers. The toolkit could structure the product context, define prospect segments, collect public evidence, and prepare candidates for human review. It must not infer confirmed demand from a business category alone.

### Custom product manufacturer

A fictional manufacturer produces custom-branded products and wants to explore corporate gifting and bulk-order opportunities. The toolkit could identify organisations with relevant public signals, record evidence, and help a human prioritise outreach. It must not expose or rely on real customer lists, private order history, production costs, negotiated prices, or confidential sales strategies.

## 8. Business Success Metrics

Technical quality supports business value but does not prove it. The two categories must be assessed separately.

### Technical and workflow metrics

- Number and proportion of relevant prospects discovered
- Evidence completeness and source traceability
- Lead qualification accuracy against a reviewed reference set
- False-positive, false-negative, and unsupported-claim rates
- Human-review effort required per qualified lead
- Workflow reliability, latency, and operating cost where applicable

### Commercial outcome metrics

- Meaningful business conversations
- Trial-order opportunities
- Customer conversion
- Customer acquisition cost
- Incremental gross profit after acquisition costs

No business result has yet been demonstrated by this repository. Commercial metrics are proposed measures for future validation, and results may depend on product quality, pricing, market conditions, sales execution, and other factors outside the toolkit.

## 9. Development Principles

Development follows these principles:

- small, independently useful features;
- business-first development;
- AI-native software development;
- spec-driven implementation;
- deliberate context engineering;
- testing and evaluation;
- human-in-the-loop decisions;
- production-oriented engineering; and
- incremental commercial validation.

Mandatory repository rules, approvals, context loading, and the definition of done are maintained in [`AGENTS.md`](../../AGENTS.md) and are not repeated here.

## 10. Public and Private Product Relationship

The public toolkit is intended to provide reusable engineering components, demonstrations, reference implementations, and synthetic evaluation examples. It should make the engineering approach understandable and reusable without exposing sensitive commercial information.

A future private platform may contain customer-specific integrations, customer data, business execution workflows, proprietary functionality, and other confidential assets. Public code must not depend on access to private information to be understandable or testable.

Detailed classification, sanitisation, and approval rules will be maintained in the planned `PUBLIC_PRIVATE_BOUNDARIES.md`. Until that document exists, follow [`AGENTS.md`](../../AGENTS.md) and use only synthetic or explicitly approved non-sensitive information.

## 11. Long-Term Direction

The long-term vision is an AI-powered sales and growth platform built from reusable components that can support multiple industries. Possible capabilities include business-context modelling, customer segmentation, evidence-backed discovery, qualification, human-supervised outreach preparation, workflow orchestration, evaluation, and outcome measurement.

Agricultural buyer discovery and farmer productivity may become a future industry-specific extension. Agriculture is not part of the current implementation scope; adding it would require separate product validation, specifications, safety review, and approval.

## 12. Non-Goals for Initial Development

Initial development does not aim to deliver:

- a complete software-as-a-service platform;
- a complex multi-agent architecture;
- automated unsolicited outreach;
- a large-scale marketplace;
- a full customer relationship management system;
- infrastructure without a demonstrated requirement; or
- guaranteed sales, customers, or revenue.

## 13. Current Project Status

### Verified completed work

- The public repository exists with an Apache License 2.0 licence and an initial README.
- The README records the business problem, high-level objectives, planned modules, and intended engineering direction.
- A root `AGENTS.md` establishes mandatory instructions for AI-assisted repository work.
- This project-context document records persistent business and product context.

### Planned capabilities

The README lists business-context building, customer identification, lead discovery, lead research and qualification, personalised outreach, quotation generation, workflow orchestration, AI evaluation, human-in-the-loop workflows, and observability as planned modules. None should be treated as implemented solely because it appears in that roadmap.

### Working assumptions

- Small businesses will benefit from better-structured prospect discovery and qualification.
- Publicly available evidence can support useful lead prioritisation when its provenance and limitations are retained.
- Human review is necessary before consequential sales action.
- Reusable components can serve multiple industries without erasing industry-specific requirements.

### Unvalidated commercial hypotheses

- The toolkit can generate prospect lists that users judge sufficiently relevant and evidence-backed.
- Its workflows can increase meaningful business conversations or trial-order opportunities.
- Benefits can exceed acquisition, model, data, review, and operating costs.
- Users will adopt and consistently operate a human-supervised workflow.

These hypotheses require controlled validation. They are not statements of achieved value or guaranteed future performance.
