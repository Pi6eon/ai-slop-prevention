When building software with **AI Agent Coders** (like Cursor, Claude Code, Devin, or LangGraph/multi-agent pipelines), traditional BRD, PRD, and FSD templates fail because they rely on implicit human context and ambiguous prose. AI agents require **deterministic boundaries, explicit schemas, verifiable acceptance criteria, and zero-ambiguity state machines** to avoid hallucinations, scope creep, and broken integrations.

Below is the complete blueprint of sections and expected details tailored specifically for AI-driven software engineering.

---

## 1. BRD (Business Requirements Document)

**Core Purpose for AI Agents:** Establishes the **hard constraints, guardrails, and optimization targets**. When an AI agent faces an architectural trade-off (e.g., latency vs. cost, strict consistency vs. eventual consistency), the BRD provides the decision-making heuristic.

| Section | Expected Details for AI Agent Execution |
| --- | --- |
| **1. Executive Summary & Problem Statement** | Concise definition of the business pain point, current baseline metrics, and the exact value proposition. |
| **2. Measurable Business Objectives (KPIs)** | Quantifiable targets with hard numbers and timeframes (e.g., *"Reduce checkout abandonment from 68% to 50% within 90 days"*). AI agents use these to prioritize performance and telemetry. |
| **3. Scope & Non-Goals (Anti-Scope)** | **Critical for AI:** Explicit bulleted list of what is **IN scope** and what is **strictly OUT of scope** (e.g., *"Do NOT build multi-currency support or custom admin dashboards in v1"*). Prevents AI agents from over-engineering. |
| **4. Target Personas & Roles** | Distinct user types with their permission tiers and core jobs-to-be-done (JTBD). |
| **5. Business Rules & Domain Logic** | Unambiguous mathematical formulas, pricing tiers, tax rules, compliance thresholds, and SLAs (e.g., *"Refunds > $500 require manual approval state"*). |
| **6. Budget, Cost & Resource Guardrails** | Cloud infrastructure caps, third-party API token/rate limits, and operational cost constraints that dictate architecture choices. |
| **7. Legal, Compliance & Security Mandates** | Regulatory frameworks (GDPR, PDPA, HIPAA, PCI-DSS), data residency requirements, and audit log retention rules. |
| **8. Assumptions & External Dependencies** | Third-party vendors, legacy systems, or existing databases the system must coexist with. |

---

## 2. PRD (Product Requirements Document)

**Core Purpose for AI Agents:** Translates business goals into **verifiable behavioral contracts**. Every feature must map directly to automated unit, integration, or end-to-end (E2E) tests that the AI agent can write and run itself.

| Section | Expected Details for AI Agent Execution |
| --- | --- |
| **1. Product Overview & Architecture Context** | How this product/feature fits into the existing ecosystem and user journey. |
| **2. User Stories & Product Backlog Items (PBIs)** | Structured in strict `As a [role], I want [action], so that [outcome]` format, tagged with priority (`P0`–`P3`) and dependency order. |
| **3. Acceptance Criteria (Gherkin / BDD)** | **Mandatory for AI:** Deterministic `Given / When / Then` scenarios covering happy paths, boundary conditions, and negative cases. AI agents convert these directly into test suites. |
| **4. Functional Requirements Matrix** | Granular capability breakdown grouped by module/epic with unique requirement IDs (`FR-001`, `FR-002`) for traceability in commit messages and code comments. |
| **5. Edge Cases & Error States** | Explicit behavior for network timeouts, empty states, concurrent edits, duplicate submissions, and partial failures. |
| **6. UI/UX Specifications & Wireframe Links** | Component hierarchy, responsive breakpoints, accessibility standards (WCAG AA), exact copy/microcopy, and Figma/design tokens. |
| **7. Non-Functional Requirements (NFRs)** | Concrete SLAs: p95/p99 API latency targets (e.g., `< 200ms`), concurrent user load, uptime (99.9%), and offline/retry behavior. |
| **8. Analytics & Telemetry Events** | Exact event names, trigger conditions, and payload properties required for product tracking (e.g., `checkout_completed { cart_value, item_count }`). |

---

## 3. FSD (Functional Specification Document)

**Core Purpose for AI Agents:** Serves as the **executable blueprint**. If the FSD leaves data types, folder structures, or error codes open to interpretation, the AI coder will guess—leading to integration mismatches across microservices or frontend/backend boundaries.

| Section | Expected Details for AI Agent Execution |
| --- | --- |
| **1. Tech Stack & Environment Manifest** | Exact versions of languages, frameworks, libraries, package managers, and runtime environments (e.g., *Node 22, TypeScript 5.6, PostgreSQL 16, Redis 7*). |
| **2. Repository & Directory Structure** | Explicit file tree convention, naming patterns (e.g., `kebab-case` files, `PascalCase` classes), and module boundaries so generated files land in the right places. |
| **3. System Architecture & Sequence Flows** | Component interaction diagrams (Mermaid.js syntax works best for LLMs) showing synchronous vs. asynchronous flows, queues, and caching layers. |
| **4. Data Models & Database Schema** | Exact table/collection definitions: column names, SQL/NoSQL data types, primary/foreign keys, nullability, default values, indexes, and migration rules. |
| **5. API Contracts (OpenAPI / GraphQL / gRPC)** | Complete endpoint specs: HTTP methods, paths, headers, request/response JSON schemas, pagination formats, and exact HTTP status codes (`200`, `400`, `401`, `409`, `422`, `500`). |
| **6. State Machines & Lifecycle Transitions** | Formal state transition tables (e.g., `PENDING -> AUTHORIZED -> CAPTURED -> REFUNDED`), including allowed transitions, triggers, and invalid state guards. |
| **7. Authentication, Authorization & Security** | Auth mechanism (JWT, OAuth2, RBAC/ABAC matrix), token expiration, rate-limiting thresholds, input sanitization, and secret management rules. |
| **8. Third-Party Integrations & Webhooks** | External SDK configurations, retry policies (exponential backoff), idempotency key handling, and webhook signature verification. |
| **9. Testing & Verification Strategy** | Required test coverage thresholds, mocking strategy for external APIs, seed data fixtures, and CLI commands the AI agent must run to verify its work (`npm test`, `mvn verify`). |
| **10. Observability & Deployment Pipeline** | Structured logging format (JSON keys, correlation IDs), health check endpoints (`/healthz`), environment variables list (`.env.example`), and CI/CD build steps. |

---

## Key Rules for Writing AI-Ready Docs

* **Use Machine-Readable Formats Inside Markdown:** Embed **Mermaid diagrams**, **JSON Schemas**, **DDL SQL blocks**, and **Gherkin syntax** directly inside the documents rather than describing them in paragraphs.
* **Enforce Traceability IDs:** Link every FSD API endpoint and DB table back to a PRD `FR-xxx` ID and a BRD `KPI-xxx` ID so agents can verify alignment before writing code.
* **Eliminate Subjective Adjectives:** Never write *"fast," "scalable,"* or *"user-friendly."* Replace them with *"p95 latency under 150ms," "handles 1,000 RPS,"* and *"maximum 3 clicks to complete."*

I will generate a complete, copy-paste Markdown template pack containing the AI-optimized BRD, PRD, and FSD files, complete with embedded Mermaid diagrams, Gherkin acceptance criteria, SQL schemas, and OpenAPI JSON contracts.

---
doc_type: BRD
version: 1.0.0
status: APPROVED
owner: Product Management / Business Analyst
ai_agent_directives:
  - "Treat all items in Section 3.2 (Out of Scope) as hard negative constraints."
  - "Optimize architectural trade-offs according to Section 2 KPIs and Section 6 Cost Guardrails."
---

# Business Requirements Document (BRD): [Project / Feature Name]

## 1. Executive Summary & Problem Statement
* **Context:** [Brief 2–3 sentence background on the current system or market situation.]
* **Problem Statement:** [Specific operational bottleneck, user friction, or revenue leak supported by baseline data.]
* **Proposed Solution:** [High-level summary of what is being built and how it resolves the problem.]
* **Baseline Metrics (Current State):**
  * `[Metric Name, e.g., Checkout Conversion Rate]`: `[Current Value, e.g., 32%]`
  * `[Metric Name, e.g., Average Processing Time]`: `[Current Value, e.g., 4.5 minutes]`

---

## 2. Measurable Business Objectives (KPIs)
*AI Agents: Use these metrics to prioritize performance, caching, and instrumentation decisions.*

| KPI ID | Objective Description | Target Metric | Timeframe | Measurement Source |
| :--- | :--- | :--- | :--- | :--- |
| `KPI-001` | Increase online order conversion | `+20%` (from `32%` to `38.4%`) | `90 days` post-launch | Analytics Event (`order_completed`) |
| `KPI-002` | Reduce API checkout latency | `p95 < 250ms` | At launch | APM / OpenTelemetry Traces |
| `KPI-003` | Minimize payment failure rate | `< 0.5%` system-induced errors | `30 days` post-launch | Payment Gateway Logs |

---

## 3. Scope & Non-Goals (Anti-Scope)
*AI Agents: Do NOT implement any functionality listed under Out of Scope, even if standard in similar applications.*

### 3.1 In Scope (v1.0)
* [ ] `[Capability 1, e.g., Guest and authenticated shopping cart management]`
* [ ] `[Capability 2, e.g., Credit/debit card processing via Stripe PaymentIntents]`
* [ ] `[Capability 3, e.g., Real-time order status tracking via webhook updates]`

### 3.2 Out of Scope (Anti-Scope / Strictly Excluded)
* [ ] **NO** `[Excluded Feature 1, e.g., Multi-currency conversion or crypto payments]`
* [ ] **NO** `[Excluded Feature 2, e.g., Custom admin dashboard UI (use database/CLI tools for v1)]`
* [ ] **NO** `[Excluded Feature 3, e.g., Native iOS/Android mobile apps (responsive web only)]`

---

## 4. Target Personas & Permission Roles

| Role ID | Persona Name | Description & Goals | Access Level |
| :--- | :--- | :--- | :--- |
| `ROLE-GUEST` | Unauthenticated Shopper | Browses catalog, manages local/session cart, initiates checkout. | Public read + session write |
| `ROLE-USER` | Registered Customer | Saves addresses, views order history, receives status notifications. | Authenticated (`user_id` scoped) |
| `ROLE-SYS` | Automated Worker / Webhook | Processes asynchronous payment callbacks and shipping updates. | Internal Service Token / HMAC |

---

## 5. Business Rules & Domain Logic
*AI Agents: Implement these exact formulas and rules as deterministic domain logic with unit tests.*

* **`BR-001` (Tax Calculation):** Apply flat `7%` VAT on subtotal after discounts (`tax = round((subtotal - discount) * 0.07, 2)`).
* **`BR-002` (Free Shipping Threshold):** Orders with `subtotal >= 50.00` (USD) qualify for `$0.00` standard shipping; otherwise, apply flat `$5.99` shipping fee.
* **`BR-003` (Cart Reservation):** Inventory is soft-locked for `15 minutes` once checkout begins. If payment is not confirmed within `900 seconds`, release stock automatically.
* **`BR-004` (High-Value Review):** Orders exceeding `$1,000.00` must enter `PENDING_REVIEW` status rather than auto-fulfilling.

---

## 6. Budget, Cost & Resource Guardrails
* **Monthly Infrastructure Ceiling:** `$[Amount, e.g., 500]/month` (avoid over-provisioned managed clusters; prefer serverless/containerized auto-scaling).
* **Third-Party API Limits:** Max `[X]` requests/second to external payment/shipping APIs; implement caching and exponential backoff.
* **AI/LLM Token Budget (if applicable):** Max `[X]` tokens per user request; cache identical prompts.

---

## 7. Legal, Compliance & Security Mandates
* **PCI-DSS Compliance:** Never store raw credit card numbers (PAN) or CVV in application databases or logs. Use tokenized payment intents only.
* **Data Privacy (GDPR / PDPA):** PII fields (`email`, `shipping_address`, `phone`) must be encrypted at rest and support hard deletion/anonymization within `30 days` of user request.
* **Auditability:** All financial state transitions (`AUTHORIZED`, `CAPTURED`, `REFUNDED`) must write immutable audit records retained for `7 years`.

---

## 8. Assumptions & External Dependencies
* **Dependency 1:** Existing Product Catalog Service (`v2.4`) exposes read-only REST endpoints for SKU pricing and stock levels.
* **Dependency 2:** Stripe API (`2024-06-20` or newer) is available with valid sandbox keys in `.env`.
* **Assumption 1:** Currency is strictly `USD` (`$`) stored as integer cents (`int64`) across all backend services to prevent floating-point rounding errors.

---
doc_type: PRD
version: 1.0.0
parent_brd: 01_BRD_Business_Requirements.md
status: APPROVED
owner: Product Manager
ai_agent_directives:
  - "Every FR-xxx requirement must trace to at least one Gherkin scenario in Section 3."
  - "Generate automated E2E/integration tests directly from Section 3 Given/When/Then blocks."
---

# Product Requirements Document (PRD): [Project / Feature Name]

## 1. Product Overview & User Journey
[Describe the end-to-end user flow from entry point to completion.]

```mermaid
flowchart LR
    A[Browse Catalog] --> B[Add Item to Cart]
    B --> C{Authenticated?}
    C -- No --> D[Guest Checkout / Login]
    C -- Yes --> E[Select Saved Address]
    D --> F[Review Order & Tax]
    E --> F
    F --> G[Submit Payment]
    G -- Success --> H[Order Confirmation & Tracking]
    G -- Failure --> I[Display Actionable Error & Retain Cart]
```

---

## 2. User Stories & Product Backlog Items (PBIs)

| Story ID | Priority | Role | User Story | Linked KPI |
| :--- | :--- | :--- | :--- | :--- |
| `US-001` | `P0` | `ROLE-GUEST` | As a shopper, I want to add/remove items and update quantities in my cart so that I can prepare my purchase. | `KPI-001` |
| `US-002` | `P0` | `ROLE-USER` | As a customer, I want to pay securely via credit card so that my order is confirmed immediately. | `KPI-001`, `KPI-003` |
| `US-003` | `P1` | `ROLE-USER` | As a customer, I want to view real-time delivery status updates so that I know when my package will arrive. | `KPI-001` |

---

## 3. Acceptance Criteria (Gherkin / BDD)
*AI Agents: Translate these scenarios directly into automated test cases.*

### `FR-001`: Cart Item Addition & Inventory Validation
```gherkin
Feature: Shopping Cart Management

  Scenario: Successfully add an in-stock item to cart
    Given SKU "ITEM-101" exists with price 2500 cents and available_stock 10
    And the user has an active empty cart
    When the user sends a request to add quantity 2 of "ITEM-101"
    Then the cart should contain 1 line item for "ITEM-101" with quantity 2
    And the cart subtotal should equal 5000 cents

  Scenario: Reject addition when requested quantity exceeds available stock
    Given SKU "ITEM-101" exists with available_stock 3
    When the user attempts to add quantity 5 of "ITEM-101"
    Then the system must reject the request with error code "INSUFFICIENT_STOCK"
    And the cart state must remain unchanged
```

### `FR-002`: Idempotent Checkout & Payment Execution
```gherkin
Feature: Checkout and Payment

  Scenario: Successful payment creates confirmed order
    Given a valid cart with subtotal 5000 cents (qualifying for free shipping per BR-002)
    And a valid payment token "tok_visa_success"
    When the user submits checkout with Idempotency-Key "idem-uuid-123"
    Then an order is created with total_amount 5350 cents (including 7% VAT per BR-001)
    And the order status transitions to "CONFIRMED"

  Scenario: Duplicate checkout submission with same Idempotency-Key
    Given an order was already processed with Idempotency-Key "idem-uuid-123"
    When the client retries checkout with Idempotency-Key "idem-uuid-123"
    Then the system returns the existing order response without charging the card twice
```

---

## 4. Functional Requirements Matrix

| Req ID | Module | Requirement Specification | Linked BR / Story |
| :--- | :--- | :--- | :--- |
| `FR-001` | Cart | Support `ADD`, `UPDATE_QTY`, `REMOVE`, and `CLEAR` operations on cart items. Validate stock availability synchronously on every mutation. | `US-001` |
| `FR-002` | Checkout | Calculate subtotal, discount, shipping (`BR-002`), and VAT (`BR-001`) server-side. Never trust client-submitted totals. | `US-002`, `BR-001`, `BR-002` |
| `FR-003` | Payment | Integrate Stripe PaymentIntents. Require `Idempotency-Key` header on all payment mutations. | `US-002` |
| `FR-004` | Tracking | Expose order timeline endpoint returning chronological status events (`CONFIRMED`, `PACKED`, `SHIPPED`, `DELIVERED`). | `US-003` |

---

## 5. Edge Cases & Error States

| Scenario | Expected System Behavior | User-Facing Message / UI State |
| :--- | :--- | :--- |
| **Stock sells out during checkout** | Abort payment capture; release inventory lock; return HTTP `409 Conflict`. | *"One or more items in your cart just sold out. Please review your updated cart."* |
| **Payment gateway timeout (> 10s)** | Mark payment as `PENDING_RECONCILIATION`; do not show failure immediately; poll or wait for webhook. | *"Payment is processing. We will confirm your order via email shortly."* |
| **Browser refresh during payment** | Client re-fetches order status via `Idempotency-Key` or `cart_id` before allowing re-submission. | Disable "Pay Now" button immediately upon click; show spinner. |
| **Empty cart access** | Return empty array `[]` with `0` totals (HTTP `200`, not `404`). | Render empty cart illustration with "Continue Shopping" CTA. |

---

## 6. UI/UX Specifications
* **Design System / Tokens:** `[e.g., Tailwind CSS v4 / Shadcn UI components]`
* **Responsive Breakpoints:** Mobile (`375px`), Tablet (`768px`), Desktop (`1280px`).
* **Accessibility:** WCAG 2.1 AA compliant; all form inputs must have explicit `<label>` elements and `aria-live="polite"` regions for cart total updates.
* **Key Components:**
  1. `CartDrawer`: Slide-over panel showing line items, quantity steppers (`-` / `+`), real-time subtotal, and "Proceed to Checkout" button.
  2. `CheckoutForm`: Single-page layout with Shipping Address form, Order Summary breakdown, and embedded Payment Element.

---

## 7. Non-Functional Requirements (NFRs)
* **Latency:** Cart mutations `p95 < 150ms`; Checkout initiation `p95 < 400ms`.
* **Throughput:** Support `200 concurrent checkouts/sec` during flash sales without database lock contention.
* **Availability:** `99.9%` uptime for catalog and cart services.
* **Data Integrity:** Zero orphaned inventory locks; background sweeper must release expired locks every `60 seconds`.

---

## 8. Analytics & Telemetry Events

| Event Name | Trigger Condition | Required Payload Properties |
| :--- | :--- | :--- |
| `cart_item_added` | HTTP `200` on add-to-cart endpoint | `{ user_id, session_id, sku, quantity, unit_price_cents }` |
| `checkout_started` | User lands on checkout page | `{ user_id, cart_id, item_count, subtotal_cents }` |
| `order_completed` | Payment webhook `payment_intent.succeeded` | `{ order_id, user_id, total_cents, tax_cents, shipping_cents, payment_method }` |
| `payment_failed` | Payment gateway returns decline/error | `{ cart_id, error_code, decline_reason }` |

---
doc_type: FSD
version: 1.0.0
parent_prd: 02_PRD_Product_Requirements.md
status: APPROVED
owner: Engineering Lead / System Architect
ai_agent_directives:
  - "Strictly adhere to the directory structure in Section 2 and schemas in Sections 4 & 5."
  - "Do NOT introduce unlisted third-party libraries without updating Section 1."
  - "Run all verification commands in Section 9 before marking any task complete."
---

# Functional Specification Document (FSD): [Project / Feature Name]

## 1. Tech Stack & Environment Manifest
* **Runtime:** Node.js `v22.11.0` (LTS)
* **Language:** TypeScript `v5.6.3` (`strict: true`, `noUncheckedIndexedAccess: true`)
* **Backend Framework:** Fastify `v5.1.0` (or Express/NestJS)
* **Database & ORM:** PostgreSQL `v16.4` + Drizzle ORM `v0.36.0` (or Prisma)
* **Cache / Locking:** Redis `v7.4` (for distributed inventory locks & idempotency keys)
* **Validation:** Zod `v3.23.8`
* **Testing:** Vitest `v2.1.4` + Supertest + Testcontainers

---

## 2. Repository & Directory Structure
*AI Agents: Place all newly generated files strictly within this modular structure.*

```text
src/
├── config/               # Env validation (Zod) and constants
│   └── env.ts
├── db/
│   ├── schema/           # Drizzle table definitions (carts.ts, orders.ts)
│   └── migrations/       # Auto-generated SQL migrations
├── modules/
│   ├── cart/
│   │   ├── cart.controller.ts
│   │   ├── cart.service.ts
│   │   ├── cart.schema.ts    # Zod request/response DTOs
│   │   └── cart.test.ts
│   ├── checkout/
│   │   ├── checkout.controller.ts
│   │   ├── checkout.service.ts
│   │   ├── pricing.engine.ts # Pure functions for BR-001 & BR-002
│   │   └── checkout.test.ts
│   └── webhooks/
│       └── stripe.handler.ts
├── shared/
│   ├── errors/           # Custom AppError classes & HTTP error mapper
│   ├── middleware/       # Auth (JWT), Idempotency, RequestLogger
│   └── types/
└── app.ts                # Fastify server initialization
```

---

## 3. System Architecture & Sequence Flows

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API as Checkout API
    participant Redis as Redis (Locks/Idem)
    participant DB as PostgreSQL
    participant Stripe as Stripe API

    Client->>API: POST /api/v1/checkout (Idempotency-Key)
    API->>Redis: SETNX idem:{key} (TTL 24h)
    alt Key Already Exists
        Redis-->>API: Return cached response
        API-->>Client: 200 OK (Cached Order)
    end
    API->>DB: BEGIN TRANSACTION
    API->>DB: SELECT items FOR UPDATE (Verify Stock)
    API->>API: Calculate Tax & Shipping (BR-001, BR-002)
    API->>DB: INSERT order (status = PAYMENT_PENDING)
    API->>Stripe: Create PaymentIntent (amount, idempotency_key)
    Stripe-->>API: { client_secret, payment_intent_id }
    API->>DB: COMMIT
    API-->>Client: 201 Created { order_id, client_secret }
```

---

## 4. Data Models & Database Schema
*AI Agents: All monetary amounts MUST use `BIGINT` or `INTEGER` representing minor currency units (cents).*

```sql
-- Linked to FR-001
CREATE TABLE carts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NULL, -- Null for guest sessions
    session_token VARCHAR(128) NOT NULL UNIQUE,
    status VARCHAR(24) NOT NULL DEFAULT 'ACTIVE' CHECK (status IN ('ACTIVE', 'CONVERTED', 'EXPIRED')),
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE cart_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cart_id UUID NOT NULL REFERENCES carts(id) ON DELETE CASCADE,
    sku VARCHAR(64) NOT NULL,
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    unit_price_cents INTEGER NOT NULL CHECK (unit_price_cents >= 0),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (cart_id, sku)
);

-- Linked to FR-002, FR-003, FR-004
CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_number VARCHAR(32) NOT NULL UNIQUE,
    user_id UUID NULL,
    idempotency_key VARCHAR(128) NOT NULL UNIQUE,
    status VARCHAR(32) NOT NULL DEFAULT 'PAYMENT_PENDING',
    subtotal_cents INTEGER NOT NULL,
    shipping_cents INTEGER NOT NULL,
    tax_cents INTEGER NOT NULL,
    total_cents INTEGER NOT NULL,
    stripe_payment_intent_id VARCHAR(128) UNIQUE,
    shipping_address_encrypted TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_carts_session_token ON carts(session_token);
```

---

## 5. API Contracts

### 5.1 Add / Update Cart Item (`FR-001`)
* **Endpoint:** `POST /api/v1/cart/items`
* **Headers:**
  * `Authorization: Bearer <jwt>` (Optional if `x-session-token` provided)
  * `x-session-token: <string>` (Required for guests)
* **Request Body (`application/json`):**
```json
{
  "sku": "ITEM-101",
  "quantity": 2
}
```
* **Response `200 OK`:**
```json
{
  "cart_id": "550e8400-e29b-41d4-a716-446655440000",
  "items": [
    {
      "sku": "ITEM-101",
      "quantity": 2,
      "unit_price_cents": 2500,
      "line_total_cents": 5000
    }
  ],
  "summary": {
    "subtotal_cents": 5000,
    "estimated_shipping_cents": 0,
    "estimated_tax_cents": 350,
    "estimated_total_cents": 5350
  }
}
```
* **Error Responses:**
  * `400 Bad Request`: `{ "code": "VALIDATION_ERROR", "message": "quantity must be >= 1" }`
  * `409 Conflict`: `{ "code": "INSUFFICIENT_STOCK", "message": "Only 3 units available", "available_qty": 3 }`

### 5.2 Initiate Checkout (`FR-002`, `FR-003`)
* **Endpoint:** `POST /api/v1/checkout`
* **Headers:**
  * `Idempotency-Key: <uuid-v4>` (**Required**)
* **Request Body (`application/json`):**
```json
{
  "cart_id": "550e8400-e29b-41d4-a716-446655440000",
  "customer_email": "buyer@example.com",
  "shipping_address": {
    "line1": "123 Main St",
    "city": "Bangkok",
    "postal_code": "10900",
    "country": "TH"
  }
}
```
* **Response `201 Created`:**
```json
{
  "order_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "order_number": "ORD-2026-000192",
  "status": "PAYMENT_PENDING",
  "total_cents": 5350,
  "client_secret": "pi_3Qxyz_secret_12345"
}
```

---

## 6. State Machines & Lifecycle Transitions
*AI Agents: Enforce state transitions via a strict state-guard function. Reject invalid transitions with `INVALID_STATE_TRANSITION`.*

| Current State | Event / Trigger | Next State | Side Effects |
| :--- | :--- | :--- | :--- |
| `PAYMENT_PENDING` | Webhook `payment_intent.succeeded` (total <= $1,000) | `CONFIRMED` | Deduct permanent stock; emit `order_completed`. |
| `PAYMENT_PENDING` | Webhook `payment_intent.succeeded` (total > $1,000) | `PENDING_REVIEW` | Flag for manual fraud review (`BR-004`). |
| `PAYMENT_PENDING` | Webhook `payment_intent.payment_failed` or 15m timeout | `CANCELLED` | Release soft-locked inventory (`BR-003`). |
| `CONFIRMED` | Warehouse fulfillment webhook `shipment.created` | `SHIPPED` | Store tracking number; send customer notification. |
| `SHIPPED` | Carrier webhook `shipment.delivered` | `DELIVERED` | Mark order lifecycle complete. |

---

## 7. Authentication, Authorization & Security
* **JWT Verification:** Verify `RS256` signature using public JWKS endpoint; extract `sub` as `user_id`.
* **Ownership Checks:** Queries for `/api/v1/orders/:id` MUST include `WHERE id = :id AND (user_id = :auth_user_id OR session_token = :session_token)` to prevent IDOR vulnerabilities.
* **Encryption at Rest:** Encrypt `shipping_address` JSON using `AES-256-GCM` with `ENCRYPTION_KEY` from environment variables before database insertion.
* **Rate Limiting:** `60 requests/min` per IP on `/api/v1/cart/*`; `10 requests/min` per IP on `/api/v1/checkout`.

---

## 8. Third-Party Integrations & Webhooks
* **Stripe Webhook Endpoint:** `POST /api/v1/webhooks/stripe`
* **Signature Verification:** Must validate `Stripe-Signature` header using raw request buffer (`stripe.webhooks.constructEvent`) BEFORE parsing JSON.
* **Webhook Idempotency:** Store processed `event.id` in Redis (`SET stripe_evt:{id} 1 EX 604800 NX`) to ignore duplicate webhook deliveries safely.

---

## 9. Testing & Verification Strategy
*AI Agents: Execute these commands in order and ensure 0 errors before finishing.*

1. **Typecheck & Lint:**
   ```bash
   npm run typecheck && npm run lint
   ```
2. **Unit Tests (Pricing Engine & State Guards):**
   ```bash
   npm run test:unit
   ```
   *Required coverage: `100%` branch coverage on `pricing.engine.ts` (`BR-001`, `BR-002`).*
3. **Integration Tests (DB + Redis + Mocked Stripe):**
   ```bash
   npm run test:integration
   ```
   *Must execute every Gherkin scenario defined in `02_PRD_Product_Requirements.md` Section 3.*

---

## 10. Observability & Deployment Pipeline
* **Structured Logging:** Use `pino` emitting JSON logs with mandatory fields: `timestamp`, `level`, `correlation_id` (from `x-request-id` header), `user_id`, and `duration_ms`. Redact `authorization`, `client_secret`, and `shipping_address`.
* **Health Check:** `GET /healthz` returns `200 OK` only if both PostgreSQL (`SELECT 1`) and Redis (`PING`) respond within `500ms`.
* **Required `.env.example` Variables:**
  ```env
  NODE_ENV=development
  PORT=3000
  DATABASE_URL=postgresql://user:pass@localhost:5432/app_db
  REDIS_URL=redis://localhost:6379
  JWT_PUBLIC_KEY=...
  ENCRYPTION_KEY=...
  STRIPE_SECRET_KEY=sk_test_...
  STRIPE_WEBHOOK_SECRET=whsec_...
  ```