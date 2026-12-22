# BRD, PRD, and FSD: A Complete Guide for Software Development

The three documents form a **cascade of increasing specificity**: BRD (why) → PRD (what) → FSD (how). Each one should trace back to the one above it, so every technical decision ultimately ties to a business goal. Below is a practical breakdown of each document's purpose, owner, and expected contents.

---

## 1. BRD — Business Requirements Document

**Question answered:** *Why do we need to build this?*
**Owner:** Business Analyst or Product Manager
**Audience:** Executives, sponsors, stakeholders, finance

### Expected Sections

| Section | Contents |
|---|---|
| **Document Control** | Version, author, date, approval status, change log |
| **Executive Summary** | 1–2 paragraph overview of the business problem and proposed solution |
| **Business Background / Problem Statement** | Current state, pain points, market context, why now |
| **Business Objectives & Goals** | Measurable outcomes (e.g., "increase online sales by 20% in 6 months") — SMART goals |
| **Scope** | In-scope and explicitly out-of-scope items |
| **Stakeholders** | Sponsors, owners, affected teams, roles and responsibilities |
| **Business Requirements** | Numbered, prioritized list (e.g., BR-001) of high-level business needs |
| **Success Criteria / KPIs** | How success will be measured; baseline vs. target metrics |
| **Assumptions & Constraints** | Budget, timeline, regulatory, technical, and organizational constraints |
| **Risks & Mitigation** | Business-level risks and proposed responses |
| **Cost-Benefit / ROI Analysis** | Estimated investment vs. expected return |
| **High-Level Timeline** | Milestones and phases |
| **Approvals** | Sign-off block from key stakeholders |

**Key characteristic:** Stays at the *business* level. Avoids feature detail and technical implementation — those belong in the PRD and FSD.

---

## 2. PRD — Product Requirements Document

**Question answered:** *What are we going to build?*
**Owner:** Product Manager
**Audience:** Design, engineering, QA, marketing, sales

### Expected Sections

| Section | Contents |
|---|---|
| **Document Control** | Version, author, date, change log |
| **Overview & Objectives** | Product vision, link back to BRD goals |
| **Target Users / Personas** | User segments, characteristics, needs |
| **User Stories / PBIs** | "As a [user], I want [feature] so that [benefit]" — with acceptance criteria |
| **Use Cases** | Actor, preconditions, main flow, alternate flows, postconditions |
| **Functional Requirements** | Numbered, prioritized (MoSCoW: Must/Should/Could/Won't) feature list |
| **Non-Functional Requirements** | Performance, security, usability, scalability, accessibility, compliance targets |
| **User Experience / Wireframes** | User flows, mockups, interaction descriptions (may link to design artifacts) |
| **Dependencies & Integrations** | External systems, third-party services, cross-team dependencies |
| **Release Criteria / Definition of Done** | What must be true before launch |
| **Out of Scope** | Explicit exclusions to prevent scope creep |
| **Open Questions & Decisions** | Log of unresolved items and decisions made |
| **Metrics & Analytics** | What will be instrumented and tracked post-launch |
| **Approvals** | Sign-off block |

**Key characteristic:** Describes *observable product behavior* from the user's perspective — the shopping cart, payment system, and delivery tracking in the example — without prescribing how it's built.

---

## 3. FSD — Functional Specification Document

**Question answered:** *How are we going to build it?*
**Owner:** Engineering Team (Tech Lead / Architect)
**Audience:** Developers, QA, DevOps, security

### Expected Sections

| Section | Contents |
|---|---|
| **Document Control** | Version, author, date, change log |
| **Overview & Architecture** | System context, high-level architecture diagram, technology stack |
| **System Components** | Modules/services, responsibilities, interactions |
| **Data Model** | Entities, relationships, schemas, data dictionary, storage strategy |
| **API Specifications** | Endpoints, methods, request/response formats, auth (e.g., JWT), error codes, rate limits |
| **Workflows / Sequence Diagrams** | Step-by-step system flows for each key feature (e.g., cart → checkout → payment) |
| **Functional Specifications (per feature)** | Detailed behavior: inputs, processing logic, outputs, edge cases, validation rules |
| **Authentication & Authorization** | Auth mechanism, roles, permissions, session handling |
| **Integrations** | Third-party APIs, webhooks, contracts, failure handling |
| **Non-Functional Implementation** | How performance, security, scalability, and reliability targets are met |
| **Error Handling & Logging** | Error taxonomy, retry strategy, logging/monitoring/alerting |
| **Security Considerations** | Threat model, encryption, data privacy, compliance controls |
| **Deployment & Environment** | Environments, CI/CD pipeline, configuration management |
| **Test Strategy / Traceability Matrix** | Mapping of PRD requirements → FSD specs → test cases |
| **Open Technical Issues & Decisions** | ADR-style log of technical choices and rationale |

**Key characteristic:** Prescribes *implementation* — REST APIs, database choices, authentication mechanisms, sequence flows — giving developers an actionable build manual.

---

## How the Three Documents Connect

```
BRD  →  "Increase online sales 20% in 6 months"
          │
          ▼
PRD  →  "App must have cart, credit card payment, delivery tracking"
          │
          ▼
FSD  →  "Cart uses REST API to product DB; JWT for authentication"
```

**Traceability rule:** Every PRD requirement should trace to a BRD objective; every FSD specification should trace to a PRD requirement. This is typically maintained in a **requirements traceability matrix** in the FSD.

---

## Practical Tips for Each Document

- **BRD:** Keep it short (5–15 pages). If you're describing UI or APIs, you've gone too far.
- **PRD:** Write acceptance criteria for every user story — QA and engineers depend on it. Use MoSCoW to manage scope.
- **FSD:** Include sequence diagrams and API contracts; they resolve 80% of developer questions. Maintain a decision log so future engineers understand *why* choices were made.
- **Cross-cutting:** Version all three, get formal sign-off at each stage, and update upstream documents when downstream discoveries change scope — with a change log noting the impact.