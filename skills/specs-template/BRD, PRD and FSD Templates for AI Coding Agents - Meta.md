## The Complete Set: BRD → PRD → FSD for AI Agent Coder

The rule for AI Agent Coder is simple: **No section is complete if an agent still has to guess.**

Each document must answer one question completely, then hand off cleanly to the next:

- **BRD:** Why build it, and what success looks like?
- **PRD:** What exactly will be built, for whom, and in what priority?
- **FSD:** How will it work, technically, edge-case by edge-case?

Below is the best-practice structure for all three, with the expected detail for each section.

---

## 1. BRD - Business Requirements Document

**Owner:** Business Analyst / Product Manager
**Audience:** Executives, Stakeholders, Product, Finance, Legal
**Success test:** A non-technical stakeholder can approve funding and scope from this document alone.

### 1.1 Document Control
- **Document title, version, status:** Draft / Review / Approved
- **Owner, authors, approvers, reviewers**
- **Last updated date**
- **Change history:** Version, date, author, what changed, why
- **Related documents:** Links to PRD, FSD, market research, strategy docs

### 1.2 Executive Summary
- Problem in 3-5 sentences
- Proposed solution in 3-5 sentences
- Expected business outcome in numbers
- Investment required: budget range, timeline, team size
- Go / No-Go recommendation

> AI Agent rule: No vague goals like "improve UX." Must be measurable.

### 1.3 Business Context & Background
- Company / product background
- Current situation: What exists today?
- Why now? Market shift, customer complaint, regulation, competitor move, cost pressure
- What happens if we do nothing?

### 1.4 Problem Statement
- **Who** has the problem?
- **What** is the problem?
- **When / where** does it occur?
- **Impact:** Revenue lost, cost, churn, time wasted, risk
- **Evidence:** Data, interviews, support tickets, analytics, survey results

Use this format:
> [User segment] struggles to [task] because [root cause], resulting in [quantified impact].

### 1.5 Business Goals & Objectives
List 3-5 goals maximum. Each must be SMART.

| Goal | Baseline | Target | Deadline | Owner |
| --- | --- | --- | --- | --- |
| Increase online sales | ฿10M/month | ฿12M/month (+20%) | Within 6 months of launch | Product Manager |

### 1.6 Success Metrics / KPIs
- **Primary KPI:** The one number that decides success
- **Secondary KPIs:** Conversion, retention, NPS, AOV, CAC, LTV, support tickets
- **Guardrail metrics:** Things that must NOT get worse (e.g. page load time, refund rate)
- **Measurement method:** How will we measure? Which tool? Who reports?

### 1.7 Target Users & Stakeholders
- **Primary users:** Who will use it daily?
- **Secondary users:** Admin, support, partners
- **Stakeholders:** List with Role / Interest / Influence / Expectation
- **User segments:** Persona summary, not full persona detail - that belongs in PRD

### 1.8 Scope
- **In Scope:** Business capabilities included
- **Out of Scope:** Explicitly excluded - this prevents scope creep
- **Assumptions:** What we assume to be true
- **Constraints:** Budget, timeline, legal, platform, existing system
- **Dependencies:** Other teams, vendors, APIs, approvals

### 1.9 Business Requirements
High-level capabilities, NOT features yet. Number them for traceability: `BR-01`, `BR-02`.

Example:
- **BR-01:** Customer must be able to purchase products without creating an account.
- **BR-02:** Business must be able to track delivery status without calling logistics.

For each requirement:
- Description
- Business value
- Priority: Must / Should / Could / Won't - MoSCoW
- Source stakeholder

### 1.10 Business Process - As-Is vs To-Be
- **As-Is:** Current workflow, step by step, with pain points
- **To-Be:** Future workflow after this project
- **Gap:** What changes? What is removed, automated, or added?

### 1.11 Alternatives Considered
- Option A: Build new
- Option B: Buy / SaaS
- Option C: Enhance existing system
- Option D: Do nothing
- For each: Cost, time, risk, pros / cons, why rejected / selected

### 1.12 Risks, Issues & Mitigation

| Risk | Likelihood | Impact | Mitigation | Owner |
| --- | --- | --- | --- | --- |
| Low adoption | Medium | High | Beta with 100 power users, onboarding tour | PM |

### 1.13 Cost-Benefit & ROI
- Estimated development cost
- Operational cost per month / year
- Expected revenue / savings
- Break-even point
- Payback period

### 1.14 Timeline & Milestones
- Phase 1: Discovery
- Phase 2: MVP
- Phase 3: Full launch
- Phase 4: Optimization
- Key dates, dependencies, launch criteria

### 1.15 Approval & Sign-off
- Name, role, signature / date, decision: Approved / Approved with changes / Rejected

---

## 2. PRD - Product Requirements Document

**Owner:** Product Manager
**Audience:** Design, Engineering, QA, Product, Stakeholders
**Success test:** Engineering can estimate, design can prototype, and QA can write test cases from this document alone, without asking PM "what did you mean?"

### 2.1 Document Control
- Version, status, owner, approvers
- Change history
- Links to BRD, FSD, Figma, research, analytics

### 2.2 Product Overview
- Product vision in 1 paragraph
- Problem restated from BRD in 2-3 sentences
- Solution summary
- Target release: MVP vs V1 vs V2

### 2.3 Goals & Success Metrics - Product Level
Map directly to BRD:

| BRD ID | PRD Goal | Metric | Target |
| --- | --- | --- | --- |
| BR-01 | Reduce checkout friction | Checkout conversion | From 2.1% to 3.5% |

### 2.4 Target Users & Personas
For each persona:
- Name, role, age range / context
- Goals, motivations
- Frustrations / pain points
- Tech proficiency
- Devices / environment
- Key jobs-to-be-done: "When I..., I want..., so I can..."

### 2.5 User Journey & User Flows
- End-to-end journey map: Discover → Sign up → Browse → Buy → Track → Support
- For each major flow: Entry point, steps, decision points, exit points, error paths
- Flow diagrams or links to Figma / Mermaid

### 2.6 Functional Requirements - Features
This is the core of the PRD. Every feature gets a unique ID: `FR-01`, `FR-02`.

For **each** feature, specify:

- **Feature ID & Name:** e.g. `FR-01 - Shopping Cart`
- **Linked BRD:** BR-01, BR-02
- **Priority:** P0 Must-have for MVP / P1 / P2
- **User Story:** As a [user], I want [action], so that [benefit]
- **Acceptance Criteria:** Given / When / Then format
- **User Interface:** Wireframe link, layout description, states: Empty, Loading, Error, Success
- **Business Rules:** Limits, validations, calculations
- **Edge Cases:** What if cart is empty? What if product goes out of stock mid-checkout?
- **Analytics:** Events to track
- **Out of Scope for this feature:** What it will NOT do

### 2.7 User Stories / Product Backlog Items (PBIs)
Full backlog table:

| ID | User Story | Priority | Effort Estimate | Acceptance Criteria | Status |
| --- | --- | --- | --- | --- | --- |
| US-01 | As a guest, I want to add to cart without login... | P0 | M | ... | Ready |

### 2.8 Use Cases
For each major use case:
- **Actor:** Customer, Admin, System
- **Preconditions:** User is logged in, cart has items
- **Main Flow:** Step 1, 2, 3...
- **Alternative Flows:** Guest checkout, promo code fails
- **Exception Flows:** Payment fails, network timeout
- **Postconditions:** Order created, email sent, inventory reduced

### 2.9 Non-Functional Requirements - Product Level
- **Performance:** Page load < 2s on 4G, checkout < 3s
- **Usability:** Mobile-first, WCAG 2.1 AA, Thai + English
- **Accessibility:** Keyboard navigation, screen reader, contrast
- **Security & Privacy:** PDPA / GDPR, data retention, consent
- **Compatibility:** Browsers, iOS / Android versions, screen sizes
- **Scalability:** Support 10k concurrent users, 100k orders/day
- **Reliability:** 99.9% uptime, RTO / RPO

### 2.10 Information Architecture & Navigation
- Sitemap / app map
- Navigation structure
- Content hierarchy

### 2.11 UI / UX Requirements
- Design system / brand guidelines
- Key screens list with links
- Interaction rules: Gestures, modals, toasts, confirmations
- Empty / error / loading states for every screen
- Copy / microcopy: Exact button labels, error messages

### 2.12 Data & Content Requirements
- What data must be collected? What is optional?
- Data validation rules
- Content management: Who can edit what?
- Localization: Languages, currency, date/time format, timezone

### 2.13 Integrations & Dependencies - Product View
- Payment gateway, logistics, CRM, email/SMS, analytics
- What happens if integration fails?

### 2.14 Release Plan & Phasing
- **MVP:** Only P0 features
- **V1:** P0 + P1
- **V2 / Future:** P2, ideas parked
- Feature flag plan
- Rollout strategy: Beta 5% → 25% → 100%, rollback plan

### 2.15 Open Questions & Assumptions
- Question, owner, due date, decision
- Assumption and what happens if wrong

### 2.16 Traceability Matrix

| BRD ID | PRD Feature ID | User Story | FSD Section | Test Case |
| --- | --- | --- | --- | --- |
| BR-01 | FR-01 | US-01 | FSD 3.2 | TC-01 |

This matrix is what makes AI Agent Coder reliable. Without it, agents hallucinate missing links.

---

## 3. FSD - Functional Specification Document

**Owner:** Engineering Team / Tech Lead / Solution Architect
**Audience:** Developers, QA, DevOps, Security
**Success test:** A developer can build the feature without asking for clarification, and QA can write automated tests from this document alone.

### 3.1 Document Control
- Version, status, owner, reviewers
- Change history
- Links to BRD, PRD, API docs, repo, Figma

### 3.2 System Overview & Architecture
- System context diagram: User → Frontend → Backend → DB → 3rd-party
- Tech stack: Language, framework, DB, cache, queue, hosting
- Architecture pattern: Monolith / Microservices / Serverless
- Key design decisions and trade-offs

### 3.3 Functional Specifications - Per Feature
Mirror PRD feature IDs 1:1. For each `FR-xx`:

**3.3.1 Business Logic & Rules**
- Exact logic in pseudocode or decision tables
- Calculations with formulas and examples
- Validation rules: Field, type, required, min/max, regex, error message
- State machine: e.g. Order: `CREATED → PAID → SHIPPED → DELIVERED → COMPLETED`, plus `CANCELLED`, `REFUNDED`

**3.3.2 Workflows & Sequence Diagrams**
- Happy path sequence: Frontend → API → Service → DB → External API
- Error path sequence
- Async jobs: Email, inventory update, webhook

**3.3.3 UI Behavior Specification**
- For each screen / component: Inputs, outputs, actions, validations
- Field-level spec table:

| Field | Type | Required | Validation | Default | Error Message |
| --- | --- | --- | --- | --- | --- |
| email | string | Yes | Email format | - | "Please enter a valid email" |

- Button behavior: Enabled / disabled conditions, loading state
- Navigation: Where does each action go?

### 3.4 API Specifications
For **every** endpoint:

- **Method + Path:** `POST /api/v1/orders`
- **Purpose**
- **Auth:** JWT / API Key / Role required
- **Request Headers, Query Params, Path Params, Body:** Name, type, required, example
- **Response:** Success 200/201 with full JSON example, Error codes with JSON example
- **Error Codes Table:**

| Code | Meaning | When it happens | Client action |
| --- | --- | --- | --- |
| 400 | Bad Request | Invalid email format | Show field error |
| 401 | Unauthorized | Token expired | Redirect to login |
| 409 | Conflict | Product out of stock | Show out-of-stock modal |

- Rate limiting, pagination, sorting, filtering rules
- Idempotency: For payment / order creation, how to prevent duplicates?
- Webhooks: Event, payload, retry policy, signature verification

### 3.5 Data Model & Database Design
- ERD diagram
- For each table / collection:

| Table: `orders` | Column | Type | Constraints | Description |
| --- | --- | --- | --- | --- |
| id | UUID | PK | - | Order ID |
| user_id | UUID | FK → users.id | - | Buyer |
| status | enum | NOT NULL | CREATED, PAID... | Current status |
| total_amount | decimal(10,2) | NOT NULL | >= 0 | Total in THB |

- Indexes, unique constraints
- Data retention, soft delete vs hard delete
- Migration plan

### 3.6 Security Specifications
- Authentication: Login flow, JWT expiry, refresh token rotation, MFA
- Authorization: RBAC matrix - Role × Resource × Action

| Role | Can View Orders | Can Cancel Orders | Can Refund |
| --- | --- | --- | --- |
| Customer | Own only | Own only | No |
| Admin | All | All | Yes |

- Input sanitization, XSS, SQL injection prevention
- Secrets management, encryption at rest / in transit
- Audit logs: Who did what, when
- PDPA: PII handling, consent, data export / deletion

### 3.7 Performance & Scalability Specs
- Expected load: RPS, concurrent users, data volume
- Caching strategy: What is cached, TTL, invalidation
- Query optimization: N+1 prevention, pagination
- Background jobs: Queue, retry, dead-letter queue

### 3.8 Error Handling & Logging
- Global error format
- Frontend error display rules: Toast vs inline vs modal
- Logging: What to log, log levels, what NOT to log (passwords, tokens, PII)
- Monitoring & alerts: Metrics, thresholds, owner

### 3.9 Integration Specifications
For each 3rd-party:
- Provider, purpose, API version, docs link
- Auth method, sandbox vs production
- Request / response examples
- Timeout, retry, circuit breaker
- Fallback behavior if provider is down

### 3.10 Testing Specifications
- Unit test scope: What must be covered, coverage target (e.g. 80% for business logic)
- Integration test cases
- E2E test scenarios mapped to PRD acceptance criteria
- Test data: Seed data, mock data
- Performance / load test scenarios
- Security test checklist

### 3.11 Deployment & Operations
- Environments: Dev / Staging / Prod
- CI/CD pipeline steps
- Environment variables list
- Feature flags
- Rollback plan
- Backup & restore

### 3.12 Assumptions, Constraints & Open Technical Questions
- Technical assumptions
- Known limitations
- TODOs with owner and date - no vague TODOs allowed

---

## How AI Agent Coder Should Use These Three Documents

**1. Input Order:** BRD → PRD → FSD. Never skip.
**2. Traceability is mandatory:** Every FSD API must trace to a PRD feature, every PRD feature must trace to a BRD requirement. If it doesn't trace, don't build it.
**3. No guessing rule:** If a section is missing (e.g. no error code, no validation rule), the agent must list it as an Open Question and propose a default, not silently invent behavior.
**4. Acceptance Criteria = Test Cases:** PRD acceptance criteria must be directly convertible to FSD test cases. If they can't be tested, rewrite them.
**5. One source of truth:** If BRD and PRD conflict, BRD wins on *why*, PRD wins on *what*. If PRD and FSD conflict, PRD wins on *what*, FSD wins on *how*.

Want me to turn this into a ready-to-use template pack - BRD.docx + PRD.docx + FSD.docx with all these sections pre-filled with tables, IDs, and prompt instructions for an AI Agent Coder?