# BRD, PRD, and FSD

Canonical template for a feature an agent will build. Operating rules: [`../SKILL.md`](../SKILL.md). Readiness check: [`quality-checklist.md`](quality-checklist.md).

Do not invent ROI, baselines, or personas to fill a section. Mark it not applicable and say why. A longer business case is only for a new product, a spend decision, or a compliance review.

## How to use these templates

| Document | Question | Owner | Approver | The agent uses it to |
| --- | --- | --- | --- | --- |
| BRD | Why build it? | Business Analyst or Product Manager | Sponsor | Judge trade-offs and stay in scope |
| PRD | What will we build? | Product Manager | Product and business leads | Know the expected behavior and when it is done |
| FSD | How will it work and be built? | Engineering lead | Tech lead, security, QA | Write code, tests and migrations |

Write them in that order. Keep each fact in one place and refer to it by ID elsewhere. In many organizations FSD means functional behavior only, with architecture in a separate technical design. This FSD combines both because a coding agent needs both.

### Rules that make a document agent-ready

- Give every item a stable ID: BG (business goal), FR (feature requirement), US (user story), AC (acceptance criterion), NFR (non-functional requirement), API, DM (data model), TASK.
- Use **must**, **should** and **may** consistently. Replace words such as "fast" or "user-friendly" with measurable values.
- State what is out of scope. Agents tend to fill gaps with guesses.
- Mark unknowns as `TBD(owner, due date)`. The agent must ask, not invent.
- Provide real examples: sample requests, responses, error messages and test data.
- Store the documents as Markdown in the repository, version them, and update them in the same pull request as the code.

### Document header (use on all three)

Title, document ID, version, status (Draft, In review, Approved), owner, approvers, last updated, related documents, change log, and glossary.

## BRD: Business Requirements Document

| # | Section | Expected details |
| --- | --- | --- |
| 1 | Executive summary | Problem, proposed solution, expected value and the decision requested, in under one page |
| 2 | Background and problem | Current situation, pain points, evidence (data, complaints, research), cost of doing nothing |
| 3 | Business objectives | BG IDs, each with a metric, baseline, target, deadline and data source |
| 4 | Stakeholders | Names or roles, interests, decision rights, who signs off |
| 5 | Target users and market | Customer segments, size, main needs, competitors or alternatives |
| 6 | Current and future process | As-is and to-be business workflows, and what changes for whom |
| 7 | Scope | In scope, out of scope, later phases |
| 8 | High-level business requirements | What the business needs, with priority, linked to BG IDs. No screens or technology |
| 9 | Business rules and compliance | Pricing, refunds, tax, privacy laws, industry standards, data residency, retention |
| 10 | Costs and benefits | Build and run costs (including AI agent and model usage), expected return, payback period, options considered |
| 11 | Assumptions, constraints, dependencies | Budget, deadline, team, existing systems, vendors |
| 12 | Risks | Likelihood, impact, mitigation, owner |
| 13 | Timeline and milestones | Phases, key dates, go/no-go points |
| 14 | Success review | When and how results are measured after launch, and who decides to continue, change or stop |

**Example**

> **BG-01:** Increase online sales by 20% within 6 months of launch. Baseline: average monthly online sales over the previous 6 months. Source: order database. Guardrail: the refund rate must not rise.

## PRD: Product Requirements Document

| # | Section | Expected details |
| --- | --- | --- |
| 1 | Product overview | Vision, problem summary, linked BG IDs |
| 2 | Goals and non-goals | What this release will and will not achieve |
| 3 | Personas and roles | Needs, context, permissions for each role |
| 4 | User journeys | Main flows from start to finish, including failure and return paths |
| 5 | Feature list | FR IDs, description, priority (Must, Should, Could, Won't), release, linked BG |
| 6 | User stories | "As a \[role\], I want \[action\], so that \[benefit\]" |
| 7 | Acceptance criteria | Given / When / Then, covering success, errors and edge cases |
| 8 | Use cases | Actor, preconditions, main flow, alternate flows, exceptions, postconditions |
| 9 | UX and UI | Wireframes or design links, screen list, empty, loading, error and success states, content and tone |
| 10 | Platforms and accessibility | Devices, browsers, OS versions, languages, currencies, accessibility level such as WCAG 2.2 AA |
| 11 | Non-functional requirements | User-facing targets for speed, availability, security, privacy and scale |
| 12 | Analytics | Events to track, properties, dashboards, link to BG metrics |
| 13 | Release plan | MVP boundary, phases, feature flags, beta group, launch criteria |
| 14 | Dependencies, risks, open questions | Each with an owner and due date |

**Example**

> **FR-03: Shopping cart** (Must, supports BG-01)
>
> **US-07:** As a shopper, I want to change item quantities so that I can adjust my order before paying.
>
> **AC-07.1:** Given an item with 5 units in stock, when the shopper sets quantity to 3, then the line total and cart total update.
>
> **AC-07.2:** Given the same item, when the shopper sets quantity to 6, then the quantity stays unchanged and "Only 5 left" is shown.
>
> **AC-07.3:** Given an item in the cart, when the quantity is set to 0, then the item is removed.

## FSD: Functional Specification Document

| # | Section | Expected details |
| --- | --- | --- |
| 1 | Overview | Purpose, linked FR IDs, technical scope and exclusions |
| 2 | Architecture | System context and component diagrams, responsibilities, data flow, key decisions with reasons |
| 3 | Technology stack | Languages, frameworks, libraries and services with exact versions |
| 4 | Repository structure | Folders, module boundaries, naming rules, where new code goes |
| 5 | Functional behavior | Per feature: inputs, validation, processing rules, outputs, side effects |
| 6 | Workflows and states | Sequence diagrams, state machines, allowed and forbidden transitions |
| 7 | Data model | DM IDs, entities, fields, types, constraints, relations, indexes, migrations, seed data |
| 8 | API specification | Method, path, authentication, request, response, status codes, error format, idempotency, rate limits, pagination. Prefer OpenAPI |
| 9 | Integrations | Third-party APIs, sandbox access, timeouts, retries, webhooks, fallback behavior |
| 10 | Authentication and authorization | Login method, token lifetime, role and permission matrix, ownership checks |
| 11 | Security and privacy | Input validation, encryption, secrets handling, audit logs, personal data, threat list |
| 12 | Error handling and concurrency | Error codes, user messages, race conditions, transactions, duplicate requests |
| 13 | Non-functional design | Performance budgets, caching, scaling, availability, backup and recovery |
| 14 | Observability | Logs, metrics, traces, alerts, what must never be logged |
| 15 | Testing strategy | Unit, integration, end-to-end, security and load tests, test data, coverage target, mapping to AC IDs |
| 16 | Deployment and operations | Environments, environment variables, CI/CD gates, feature flags, rollout and rollback |

**Example**

> **API-05:** `PATCH /api/v1/cart/items/{itemId}` (implements FR-03)
>
> Auth: JWT bearer token. The cart must belong to the caller, otherwise 404.
>
> Request: `{ "quantity": 3 }` as an integer of 0 or more. A value of 0 removes the item.
>
> Success: 200 with the updated cart. Money is stored as integers in the smallest currency unit.
>
> Errors: 400 `INVALID_QUANTITY`, 401 `UNAUTHENTICATED`, 404 `ITEM_NOT_FOUND`, 409 `INSUFFICIENT_STOCK` with `available`.

## AI agent execution pack

These details tell the agent how to work. Add them as an FSD appendix or as an instruction file in the repository, such as AGENTS.md or CLAUDE.md.

| Section | Expected details |
| --- | --- |
| Project commands | Exact commands to install, run, test, lint, type-check and build |
| Coding standards | Style rules, patterns to follow, example files to copy, patterns to avoid |
| Permissions | **Always:** run tests before finishing. **Ask first:** new dependencies, schema changes, public API changes. **Never:** commit secrets, touch production data, delete or weaken tests to pass |
| Task breakdown | Small, independently testable TASK IDs in dependency order |
| Definition of done | Acceptance criteria pass, tests and lint pass, docs updated, no unresolved TBD in scope |
| Escalation | When to stop and ask: conflicting requirements, missing information, repeated test failure, risky action |
| Reporting | What changed, which IDs are covered, test results, assumptions, remaining issues |
| Human review | Who reviews, and which changes need extra approval (payments, authentication, data migration) |

**Example task**

> **TASK-012:** Implement API-05.
>
> Depends on: TASK-009 (cart tables). Covers: AC-07.1 to AC-07.3.
>
> Allowed to change: the cart module and its tests.
>
> Done when: the three criteria have passing integration tests, plus tests for the 401 and 404 cases, and lint and type checks pass.

## Traceability and readiness check

Traceability shows that every requirement serves a goal and is tested.

| Business goal | Feature | Story and criteria | Design | Task | Test |
| --- | --- | --- | --- | --- | --- |
| BG-01 | FR-03 | US-07, AC-07.1 to 07.3 | API-05 | TASK-012 | Cart integration tests |

Before handing work to the agent, confirm that:

- [ ] Every FR links to a BG, and every Must FR has acceptance criteria.
- [ ] Out-of-scope items are written down.
- [ ] Data models, API contracts and error cases are defined.
- [ ] No open TBD blocks the current task.
- [ ] The build and test commands work on a clean copy of the repository.
- [ ] Permissions and approval points are stated.
- [ ] The documents do not contradict each other. If they do, the owner resolves it before coding starts.

For a small feature, do not fill in everything. A short goal, the stories with acceptance criteria, the contract changes and the task list are often enough.
