**BRD, PRD, and FSD form a clear chain: Why → What → How.** A strong set of documents is structured, numbered, measurable, and traceable so an AI coding agent (or human team) can consume them with minimal ambiguity and generate correct, testable implementation.

Below are the recommended sections and expected details for high-quality versions of each document, optimized for clarity, completeness, and AI usability.

### 1. BRD – Business Requirements Document (Why)

**Purpose**: Justify the investment and create shared understanding of business goals and expected outcomes. Audience: executives, sponsors, business stakeholders.

**Core sections and expected details**:

- **Document control**: Version, author, date, status, approvers, change history.
- **Executive summary** (1 page max): Problem, proposed direction, expected business impact, and key stakeholders.
- **Business problem / opportunity / current state**: What is broken or missing today, who is affected, evidence (costs, time, volume of tickets, lost revenue, regulatory pressure), and cost of doing nothing. Include current workarounds.
- **Business objectives and success metrics**: 3–5 SMART goals (specific, measurable, achievable, relevant, time-bound). Each with baseline, target, measurement method, and date. Example: “Reduce average order-processing time from 6 hours to 1 hour by Q3, measured via system logs.”
- **Scope**: Explicit in-scope and out-of-scope lists (processes, user groups, channels, systems). This section prevents most later arguments.
- **Stakeholders and roles**: Named people/roles with RACI-style interest (approver, contributor, informed) and decision authority.
- **High-level business requirements**: Numbered (BR-001…), plain-language statements of what the business needs, with priority, rationale, and source. Keep technical “how” out.
- **Assumptions, constraints, dependencies, and risks**: What is assumed true, hard limits (budget, timeline, regulations, existing systems), external dependencies, and key risks with mitigation.
- **Benefits / cost-benefit / ROI**: Quantified expected value where possible.
- **Approval / sign-off**: Formal acceptance section.

**Quality markers for AI/human use**: Measurable outcomes, unique IDs, explicit boundaries, and business language only.

### 2. PRD – Product Requirements Document (What)

**Purpose**: Define what will be built to meet the BRD goals. Audience: product, design, engineering, and QA.

**Core sections and expected details**:

- **Document metadata**: Owner, status, version, date, target release, reviewers.
- **Problem statement and evidence**: User/business pain, who feels it, supporting data (tickets, analytics, interviews, quotes). Separate known facts from assumptions.
- **Goals and success metrics** (product-level): Outcomes this release should drive, with primary metrics, counter-metrics (what must not get worse), baselines, and targets. Trace back to BRD objectives.
- **Target users / personas**: Primary and secondary users with roles, goals, and context.
- **User stories / scenarios / jobs-to-be-done**: “As a [user], I want [action] so that [outcome].” Or short scenarios. Include prioritization (MoSCoW or similar).
- **Functional requirements**: Numbered (FR-001…), clear statements of system behavior from the user/product perspective. Each with priority, acceptance criteria (Given-When-Then preferred), and link to parent BRD item or story. Cover happy path + key alternate paths.
- **Non-functional requirements** (high-level): Performance, security, availability, scalability, accessibility, compliance targets that matter for the product.
- **Scope and non-goals**: Explicit in/out lists for this release or product increment.
- **Assumptions, dependencies, open questions, and risks**: What is still undecided or external.
- **Release / acceptance criteria**: Conditions that must be true before ship (including quality bars).

**Quality markers for AI/human use**: Testable acceptance criteria, unique IDs, explicit non-goals, user-focused language, and traceability to BRD.

### 3. FSD – Functional Specification Document (How)

**Purpose**: Turn PRD features into precise, implementable system behavior, data rules, interfaces, and workflows. Audience: engineering and QA. (Note: FSD often overlaps with detailed FRD or the functional portion of an SRS; some teams fold non-functionals here or keep a separate SRS.)

**Core sections and expected details**:

- **Overview and scope**: High-level system purpose, boundaries, and links to parent PRD/BRD items.
- **System context / architecture overview**: Main components, external systems, and high-level data/control flow (diagrams help).
- **User roles, permissions, and actors**: Who can do what; authentication/authorization rules.
- **Detailed functional requirements / use cases / workflows**: For each major function—triggers, preconditions, main flow, alternate flows, postconditions, and system responses. Numbered and traceable. Include sequence or flow diagrams where useful.
- **Data model, business rules, and validation**: Entities, key fields, relationships, constraints, calculations, and validation logic (formats, ranges, required vs optional, uniqueness).
- **Interfaces and integrations**: APIs (endpoints, methods, request/response schemas, auth), events, file formats, or third-party connections. Error responses and rate limits.
- **UI/UX behavior (where relevant)**: Screen flows, states, field-level behavior, validation messages, and navigation. Wireframes or annotated mocks are ideal.
- **Error handling, edge cases, and exceptions**: Explicit coverage of invalid inputs, failures, concurrency, empty states, timeouts, etc.
- **Non-functional requirements** (detailed): Measurable targets for performance (response times, throughput), security, availability, scalability, logging/monitoring, accessibility, etc.
- **Traceability matrix**: Mapping FSD items back to PRD functional requirements and BRD business requirements.
- **Open issues and assumptions**.

**Quality markers for AI coding agents**: Extreme explicitness on inputs/outputs/state changes, business rules, edge cases, data constraints, and testable acceptance criteria. Prefer “must” language, concrete examples, and structured formats (tables, numbered lists, schemas). Include current vs desired behavior when modifying existing systems. Mark unknowns rather than guessing.

### Cross-document best practices (especially for AI agents)

- **Traceability**: Every PRD item links to one or more BRD items; every FSD item links to PRD items. Unique stable IDs throughout.
- **Testability**: Prefer Given-When-Then or equivalent observable criteria. Vague words (“fast,” “user-friendly,” “easy”) are banned unless quantified.
- **Boundaries**: Explicit in-scope, out-of-scope, and “must not change” statements prevent agents from inventing scope.
- **Structure over prose**: Tables, numbered lists, and schemas are easier for both humans and AI to parse than long paragraphs.
- **Edge cases and failures**: AI agents perform better when these are stated rather than left implicit.
- **One coherent chain**: BRD sets measurable business outcomes → PRD defines user-facing features and acceptance → FSD specifies system behavior, data, and interfaces so implementation can be verified.

These outlines produce documents that align stakeholders, reduce rework, and give an AI coding agent (or human engineers) enough precision to implement correctly while remaining reviewable. Adapt length and formality to project size—startups often merge BRD+PRD; regulated or multi-team work usually keeps all three distinct.

If you share a specific product idea or domain, I can turn these outlines into filled example sections or a ready-to-use template.

**Sample project used throughout**: A mid-size retailer wants a mobile app to raise online sales by making buying and tracking orders more convenient. Target: +20% online sales within 6 months of launch.

Below are **ready-to-use templates** with **filled example sections**. Copy the structure, replace the bracketed or example text with your own content, and keep the numbered IDs and acceptance criteria.

---

### BRD Template (with filled example)

```markdown
# Business Requirements Document (BRD)
**Project**: Mobile Shopping App  
**Version**: 1.0  
**Date**: 2026-12-16  
**Owner**: Business Analyst  
**Status**: Draft  
**Approvers**: [Head of Sales, CFO, CIO]

## 1. Executive Summary
Customers currently buy mostly via the website. Mobile traffic is 55% of visits but only 28% of revenue. A native mobile app will make browsing, purchasing, and order tracking faster and more convenient, targeting a 20% increase in online sales within 6 months of launch.

## 2. Business Problem / Current State
- Mobile users abandon carts at 72% (vs 48% on desktop).
- Average order value on mobile is 35% lower.
- Support receives ~1,200 “where is my order” tickets per month.
- Cost of doing nothing: continued lost revenue and higher support cost estimated at $X per month.

## 3. Business Objectives and Success Metrics
| ID    | Objective                          | Baseline | Target          | Timeframe   | Measurement          |
|-------|------------------------------------|----------|-----------------|-------------|----------------------|
| BO-01 | Increase online sales              | Current  | +20%            | 6 months    | Revenue reports      |
| BO-02 | Raise mobile conversion rate       | 1.8%     | ≥ 3.0%          | 6 months    | Analytics            |
| BO-03 | Reduce order-status support tickets| 1,200/mo | ≤ 400/mo        | 6 months    | Ticket system        |

## 4. Scope
**In scope**: Product catalog, search, cart, checkout (card + wallet), order history, delivery tracking, push notifications for order status.  
**Out of scope**: Loyalty program, in-app chat, multi-language beyond English, returns management (phase 2).

## 5. Stakeholders
| Name / Role          | Interest                  | Authority          |
|----------------------|---------------------------|--------------------|
| Head of Sales        | Revenue growth            | Approver           |
| Customer Support Lead| Ticket reduction          | Contributor        |
| CIO                  | Technical feasibility     | Approver           |
| End customers        | Convenience               | Informed           |

## 6. High-level Business Requirements
| ID    | Requirement                                      | Priority | Rationale                     |
|-------|--------------------------------------------------|----------|-------------------------------|
| BR-01 | Customers must be able to complete a purchase on mobile in ≤ 3 minutes | Must     | Reduce abandonment            |
| BR-02 | Customers must see real-time delivery status     | Must     | Cut support tickets           |
| BR-03 | Marketing must be able to send targeted push offers | Should   | Support sales growth          |

## 7. Assumptions, Constraints, Risks
- **Assumptions**: Payment gateway already approved; existing product API can be reused.
- **Constraints**: Must launch before peak season; budget ≤ $Y.
- **Risks**: Low app adoption → mitigation via web-to-app incentives.

## 8. Benefits
Expected incremental revenue $Z and support-cost savings $W within 12 months.

## 9. Approval
| Role          | Name | Signature | Date |
|---------------|------|-----------|------|
| Head of Sales |      |           |      |
```

---

### PRD Template (with filled example)

```markdown
# Product Requirements Document (PRD)
**Feature / Release**: Mobile Shopping App v1.0  
**Owner**: Product Manager  
**Status**: Approved  
**Version**: 1.0  
**Target release**: Q2 2027  
**Links**: BRD v1.0

## 1. Problem Statement and Evidence
Mobile shoppers abandon carts because the website is slow and tracking requires email or phone calls. Evidence: 72% mobile cart abandonment, 1,200 monthly “where is my order” tickets, user interviews citing “I just want to buy quickly on my phone.”

## 2. Goals and Success Metrics
- Primary: Mobile conversion ≥ 3.0% and online sales +20% within 6 months (traces to BO-01, BO-02).
- Counter-metric: App crash rate < 1%; checkout error rate < 2%.
- Measurement: Analytics dashboard + support ticket volume.

## 3. Target Users
- **Primary**: Frequent mobile shoppers (age 25–45) who already buy on the website.
- **Secondary**: Occasional buyers and customer-support agents viewing order status.

## 4. User Stories
- US-01: As a shopper, I want to add items to a cart and check out with a saved card so that I can buy in under 3 minutes.
- US-02: As a shopper, I want to see live delivery status so that I don’t have to contact support.
- US-03: As a marketing manager, I want to send push offers so that I can drive repeat purchases.

## 5. Functional Requirements
| ID    | Requirement                                      | Priority | Acceptance Criteria (Given-When-Then)                  | Traces to |
|-------|--------------------------------------------------|----------|-------------------------------------------------------|-----------|
| FR-01 | Shopping cart persists across sessions           | Must     | Given I add an item, when I close and reopen the app, then the item is still in the cart | BR-01     |
| FR-02 | Credit-card and digital-wallet checkout          | Must     | Given valid payment details, when I confirm, then order is created and confirmation shown within 5 s | BR-01     |
| FR-03 | Real-time delivery tracking                      | Must     | Given an active order, when status changes, then the app shows the new status within 2 minutes | BR-02     |
| FR-04 | Push notification for status changes             | Should   | Given I opted in, when status changes, then I receive a push within 5 minutes | BR-03     |

## 6. Non-Functional Requirements (product level)
- Checkout page load < 2 s on 4G.
- App available 99.9% (excluding planned maintenance).
- WCAG 2.1 AA compliance for core flows.

## 7. Scope and Non-goals
**In**: Catalog, cart, checkout, order history, tracking, basic push.  
**Out**: Loyalty points, returns flow, social login, offline mode.

## 8. Assumptions, Dependencies, Open Questions
- Payment provider SDK available for iOS and Android.
- Existing order API can supply tracking events.
- Open: Exact push provider (Firebase vs alternative).

## 9. Release Criteria
All Must requirements pass acceptance tests; crash rate < 1% in beta; legal/privacy sign-off complete.
```

---

### FSD Template (with filled example)

```markdown
# Functional Specification Document (FSD)
**Project**: Mobile Shopping App v1.0  
**Owner**: Engineering Lead  
**Version**: 1.0  
**Traces to**: PRD v1.0

## 1. Overview and Scope
Implements the mobile shopping experience defined in the PRD: catalog browsing, cart, checkout, order history, and delivery tracking.  
**In scope**: iOS and Android native apps + supporting backend endpoints.  
**Out of scope**: Admin portal changes, loyalty engine.

## 2. System Context
App → API Gateway → Order Service, Payment Service, Catalog Service, Notification Service.  
Existing product database and payment gateway are reused.

## 3. User Roles and Permissions
- Guest: Browse, add to cart (local only).
- Registered customer: Full cart, checkout, order history, tracking, push opt-in.
- Support agent: Read-only order status (separate internal tool).

## 4. Detailed Functional Requirements / Workflows

### FR-01 Shopping Cart
**Trigger**: User taps “Add to cart”.  
**Main flow**:
1. App validates stock via Catalog API.
2. Item added to server-side cart (user ID) or local storage (guest).
3. Cart count badge updates.  
**Alternate**: Out of stock → show message “Only X left” or “Unavailable”.  
**Acceptance**: Given authenticated user adds item, when app is force-closed and reopened, then cart still contains the item.

### FR-02 Checkout
**Trigger**: User taps “Checkout”.  
**Main flow**:
1. Display shipping address and saved payment methods.
2. User selects or enters payment (card tokenized via SDK or wallet).
3. App calls POST /orders with cart ID + payment token.
4. On 201, clear cart and show confirmation screen with order number.  
**Error cases**:
- Payment declined → show specific message, keep cart.
- Network timeout → retry once, then “Please try again”.  
**Acceptance**: Given valid card, when confirm is tapped, then order is created and confirmation appears within 5 seconds.

### FR-03 Delivery Tracking
**Trigger**: User opens Order Detail or receives push.  
**Behavior**: App polls or receives webhook-driven update; displays status (Processing, Shipped, Out for delivery, Delivered) plus carrier tracking link.  
**Acceptance**: Status change in backend appears in app within 2 minutes.

## 5. Data Model and Business Rules (excerpt)
**CartItem**: productId (required), quantity (1–99), priceAtAdd (immutable).  
**Order**: orderId, userId, status (enum), totalAmount, paymentToken (never store full card), createdAt.  
**Validation**: Quantity cannot exceed available stock at checkout time; price re-validated server-side.

## 6. Interfaces / APIs (excerpt)
**POST /cart/items**  
Request: `{ "productId": "string", "quantity": number }`  
Response 201: updated cart object  
Auth: Bearer JWT  

**POST /orders**  
Request: `{ "cartId": "string", "paymentToken": "string", "addressId": "string" }`  
Response 201: `{ "orderId": "string", "status": "Processing" }`  
Errors: 402 payment failed, 409 stock conflict.

## 7. UI Behavior (key screens)
- Cart screen: list items, quantity steppers, subtotal, “Checkout” button (disabled if empty).
- Tracking screen: status timeline + map pin when “Out for delivery”.
- Empty states and error toasts defined for each screen.

## 8. Error Handling and Edge Cases
- Concurrent cart edit from two devices: last-write-wins with user notification.
- Payment timeout after authorization: order marked “Payment pending”, support alerted.
- Guest-to-user merge: local cart merged on login (duplicates summed).

## 9. Non-Functional Requirements
- API response p95 < 300 ms for cart and catalog.
- All payment data tokenized; PCI scope minimized.
- Structured logs for every order state change.

## 10. Traceability
| FSD section | PRD ID | BRD ID |
|-------------|--------|--------|
| Cart        | FR-01  | BR-01  |
| Checkout    | FR-02  | BR-01  |
| Tracking    | FR-03  | BR-02  |
```

---

### How to use these templates
1. Copy the markdown into your preferred tool (Notion, Confluence, Google Docs, or a repo).
2. Replace the example project text with your real problem, metrics, and features.
3. Keep unique IDs (BR-xx, FR-xx, etc.) and the Given-When-Then acceptance criteria — they make the documents AI-agent friendly.
4. Maintain traceability links so every “How” item can be traced back to a business goal.
5. For pure AI coding-agent hand-off, the FSD (or a sliced PRD + FSD) is usually the most useful input; keep each requirement small, explicit about edge cases, and testable.

These templates are complete enough to start a real project while remaining concise. If you provide your actual product idea, domain, or a few key features, I can generate fully customized filled versions for all three documents.