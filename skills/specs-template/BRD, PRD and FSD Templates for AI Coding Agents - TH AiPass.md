## 1. How BRD, PRD, and FSD work together

For software built with an **AI coding agent**, these documents should form a connected, testable specification—not three independent descriptions of the project.

| Document | Primary question | Main audience | Expected result |
|---|---|---|---|
| **BRD — Business Requirements Document** | Why should we invest in this? | Sponsors, business owners, finance, product leadership | Agreement on the problem, business value, scope, constraints, and success measures |
| **PRD — Product Requirements Document** | What product capabilities and user experiences must we deliver? | Product, design, engineering, QA, stakeholders | Agreement on product behavior, priorities, requirements, and acceptance criteria |
| **FSD — Functional Specification Document** | How must the system behave in sufficient detail to implement and verify it? | Engineering, QA, security, operations, AI coding agents | Precise workflows, rules, contracts, state changes, and failure behavior |
| **TDD — Technical Design Document**, recommended companion | How will we implement the solution internally? | Engineering, architecture, security, operations | Architecture, technology choices, internal components, deployment design, and technical trade-offs |

**Important distinction:** An FSD does not universally own all technical design. API contracts and system interactions commonly belong in it, while framework selection, infrastructure topology, and internal implementation decisions often belong in a TDD. If your organization combines them, label the document **“FSD + Technical Design”** and clearly separate required behavior from implementation choices.

The traceability chain should be:

**Business objective → Product requirement → Functional specification → Implementation task → Code change → Test evidence → Business outcome**

---

## 2. Sections required in all three documents

Use a common control structure so humans and agents know which information is authoritative.

| Section | Expected details |
|---|---|
| **Document identity** | Title, document ID, project/product name, document type, version, status, owner, and last updated date |
| **Approval and accountability** | Author, reviewers, approvers, decision authority, and approval history |
| **Purpose and audience** | Why the document exists, who uses it, and which decisions it governs |
| **Scope and release applicability** | Product areas, platforms, markets, user groups, and releases covered |
| **Definitions and glossary** | Business terms, technical terms, abbreviations, and canonical entity names |
| **References** | Related documents, research, designs, contracts, policies, and architecture decisions |
| **Assumptions** | Assumption, supporting evidence, validation owner, due date, and consequences if false |
| **Dependencies** | External teams, systems, vendors, approvals, data, and delivery dependencies |
| **Open questions** | Question, impact, owner, decision deadline, and whether it blocks implementation |
| **Decision log** | Decision, rationale, alternatives, approver, date, and affected requirement IDs |
| **Change history** | What changed, why, who approved it, and downstream impact |
| **Traceability** | Links to upstream objectives and downstream requirements, specifications, tasks, and tests |
| **Appendices** | Supporting material that would interrupt the main document |

**Document rules:**
- Give every requirement a stable, unique ID.
- Define normative language: **MUST** is mandatory, **SHOULD** permits a documented exception, and **MAY** is optional.
- Distinguish **approved requirements**, **proposals**, **assumptions**, and **examples**.
- Never leave an unexplained “TBD.” Include an owner, decision date, and blocking status.
- Establish conflict-resolution rules; an agent must not silently choose between contradictory documents.
- Mark genuinely irrelevant sections **“Not applicable”** with a reason.

---

## 3. BRD: Complete recommended structure

The BRD establishes the business case and boundaries. It should avoid prescribing technical solutions unless they are genuine business constraints.

| Section | Expected details |
|---|---|
| **1. Executive summary** | The problem, proposed initiative, target beneficiaries, expected value, major constraints, and decision requested |
| **2. Business background** | Organizational context, market conditions, current services, strategic priorities, and relevant history |
| **3. Problem statement** | What is wrong today, who is affected, frequency, severity, and evidence of business impact |
| **4. Opportunity statement** | Benefits available if the problem is solved, including revenue, cost, risk reduction, experience, or operational capability |
| **5. Strategic alignment** | Connection to company objectives, portfolio priorities, contractual commitments, or mandated obligations |
| **6. Current-state assessment** | Existing processes, tools, manual work, bottlenecks, failure points, baseline performance, and workarounds |
| **7. Target business state** | Desired business capabilities, future operating model, and high-level changes to processes and responsibilities |
| **8. Business objectives** | Specific, measurable, time-bound objectives with accountable business owners |
| **9. Success metrics and benefits realization** | Baselines, targets, measurement periods, data sources, calculation rules, review cadence, and benefit owners |
| **10. Stakeholders and governance** | Sponsors, business owners, affected departments, decision rights, escalation process, and RACI where useful |
| **11. Business scope** | Included processes, business units, geographies, customer segments, channels, and boundaries |
| **12. Out of scope** | Explicit exclusions, deferred capabilities, and adjacent problems this initiative will not solve |
| **13. High-level business requirements** | Capabilities the business needs, each with an ID, rationale, priority, owner, and business acceptance condition |
| **14. Business policies and rules** | Commercial policies, eligibility, approval authorities, service commitments, and exceptions |
| **15. Options and alternatives** | Do nothing, improve the existing process, buy, build, or partner; compare benefits, costs, risks, and feasibility |
| **16. Business case and financial assessment** | Estimated delivery and operating costs, expected benefits, assumptions, calculation method, and uncertainty ranges |
| **17. Constraints** | Budget limits, delivery deadlines, contractual commitments, staffing, mandated systems, and market restrictions |
| **18. Compliance and business risk** | Applicable obligations, audit needs, privacy considerations, operational risks, and required specialist reviews |
| **19. Organizational impact** | Changes to roles, training, support, procedures, communications, and adoption requirements |
| **20. Delivery and rollout expectations** | Business milestones, sequencing, pilot expectations, blackout periods, and dependency dates |
| **21. Business acceptance and go/no-go criteria** | Conditions for business approval, launch authority, acceptable residual risks, and required evidence |
| **22. Post-launch evaluation** | When outcomes will be reviewed, who reviews them, and what happens if expected benefits do not materialize |

### BRD objective template

| Field | Expected content |
|---|---|
| **Objective ID** | `OBJ-001` |
| **Business problem** | Evidence-backed issue to address |
| **Objective** | Desired measurable business change |
| **Baseline** | Starting value and reference period |
| **Target** | Required value and deadline |
| **Measurement definition** | Formula, population, exclusions, and data source |
| **Accountable owner** | Person responsible for achieving the outcome |
| **Guardrails** | Outcomes that must not deteriorate |
| **Linked requirements** | Related business and product requirement IDs |

**Example:** “Increase online sales by 20% within six months” needs clarification: revenue or order count, compared with which baseline, which channels, and how seasonality or marketing changes will be considered.

**BRD approval gate:** Stakeholders agree that the problem is worth solving, expected benefits are measurable, and scope, ownership, constraints, and funding assumptions are explicit.

---

## 4. PRD: Complete recommended structure

The PRD converts business intent into product capabilities and user-visible behavior.

| Section | Expected details |
|---|---|
| **1. Product summary and vision** | Product purpose, value proposition, intended experience, and relationship to BRD objectives |
| **2. Product goals and non-goals** | Outcomes to achieve and explicit exclusions for the release |
| **3. Users, personas, and roles** | User groups, needs, expertise, environment, accessibility needs, and role distinctions |
| **4. Research and evidence** | Interviews, analytics, support findings, usability research, and known evidence gaps |
| **5. User problems and jobs to be done** | What users are trying to accomplish, current obstacles, and desired outcomes |
| **6. Product scope and release boundaries** | Included capabilities, supported platforms, markets, rollout segments, and deferred work |
| **7. User journeys** | End-to-end journeys covering entry points, main tasks, handoffs, completion, and recovery |
| **8. Use cases** | Actors, triggers, preconditions, main flow, alternative flows, exceptions, and postconditions |
| **9. Capability and feature inventory** | Feature descriptions, business value, users served, dependencies, priority, and release assignment |
| **10. Functional product requirements** | Atomic statements describing what users or external systems must be able to do |
| **11. User stories and PBIs** | Stories linked to requirements, with acceptance criteria, dependencies, and scope boundaries |
| **12. Business-rule application** | How business policies affect eligibility, calculations, approvals, and feature behavior |
| **13. UX and interaction requirements** | Navigation, interaction patterns, wireframes, responsive behavior, confirmation steps, and recovery paths |
| **14. UI states and content** | Loading, empty, success, validation, permission-denied, offline, partial-failure, and unavailable states |
| **15. Data and content requirements** | Information users provide or view, field meaning, ownership, sensitivity, and import/export needs |
| **16. Roles and permissions** | Capabilities by role, account state, ownership, organization, or tenant |
| **17. Integrations** | Required external services, product expectations, limitations, and user experience during outages |
| **18. Non-functional requirements** | Measurable performance, availability, accessibility, security, privacy, compatibility, and scalability expectations |
| **19. Analytics and experimentation** | Events, funnel definitions, success metrics, consent requirements, experiments, and exposure tracking |
| **20. Prioritization and sequencing** | Prioritization method, rationale, minimum release scope, dependencies, and trade-offs |
| **21. Product acceptance criteria** | Observable conditions for accepting individual features and the release as a whole |
| **22. Rollout and adoption** | Feature flags, pilot groups, onboarding, communications, support readiness, and fallback experience |
| **23. Risks and unresolved decisions** | Product risks, assumptions to validate, decision owners, and implementation blockers |

### Product requirement / PBI template

| Field | Expected content |
|---|---|
| **Requirement ID and title** | `PRD-CART-001 — Change item quantity` |
| **Upstream link** | Related BRD objective or business requirement |
| **User problem and rationale** | Why this capability matters |
| **Actor** | User or external system performing the action |
| **Requirement statement** | One clear, observable behavior |
| **User story** | “As a …, I want …, so that …” where useful |
| **Priority and release** | Required priority and target increment |
| **Preconditions and trigger** | Conditions and event that start the behavior |
| **Expected behavior** | Normal user-visible result |
| **Rules and exceptions** | Limits, invalid states, and exceptional outcomes |
| **Acceptance criteria** | Positive, negative, boundary, and permission cases |
| **UX references** | Applicable screens, flows, and content |
| **Dependencies** | Other capabilities or decisions required |
| **Measurement** | Analytics needed to assess usage and outcomes |

### Example acceptance criteria

```gherkin
Feature: Change cart quantity

  Scenario: Set a valid quantity
    Given an active cart contains an item with quantity 1
    And the item has 5 units available
    When the customer changes the quantity to 3
    Then the cart shows quantity 3
    And the displayed subtotal uses the accepted quantity and applicable price

  Scenario: Request more than available stock
    Given an active cart contains an item with quantity 1
    And the item has 5 units available
    When the customer requests quantity 6
    Then the system rejects the change
    And the stored quantity remains 1
    And the customer sees an explanation of the stock limit
```

This example still requires decisions about stock reservation, concurrent changes, and price validity. Those belong in the detailed specification rather than being guessed by the agent.

**PRD approval gate:** Engineering and QA can explain what must be delivered, who can use it, which cases must work, and how acceptance will be demonstrated.

---

## 5. FSD: Complete recommended structure

The FSD must remove implementation-relevant ambiguity without unnecessarily restricting how engineers solve internal design problems.

| Section | Expected details |
|---|---|
| **1. Purpose, coverage, and references** | PRD requirements covered, exclusions, approved versions, and intended implementation scope |
| **2. System context and boundaries** | Actors, external systems, trust boundaries, system responsibilities, and ownership boundaries |
| **3. Functional decomposition** | Modules or functional areas, responsibilities, and requirement mappings |
| **4. Detailed feature specifications** | Inputs, processing rules, outputs, preconditions, postconditions, side effects, and acceptance links |
| **5. Detailed workflows** | Ordered steps, branches, approvals, asynchronous steps, cancellations, timeouts, and recovery paths |
| **6. State models** | States, allowed transitions, triggers, guards, transition permissions, side effects, and terminal states |
| **7. Business-rule catalog** | Formulas, conditions, precedence, thresholds, exceptions, effective dates, and worked examples |
| **8. Data definitions and logical model** | Entities, relationships, keys, field meaning, types, nullability, uniqueness, and invariants |
| **9. Input validation and normalization** | Required values, ranges, lengths, formats, whitespace, case handling, canonicalization, and validation order |
| **10. API and interface contracts** | Operations, methods, paths, schemas, authentication, authorization, responses, errors, and compatibility rules |
| **11. Events, messages, and background jobs** | Schemas, producers, consumers, triggers, ordering needs, retry behavior, deduplication, and failure handling |
| **12. Screen and interaction specifications** | Fields, controls, visibility rules, enabled states, navigation, validations, and error presentation |
| **13. Authentication and session behavior** | Sign-in methods, session lifecycle, expiry, logout, recovery, and step-up authentication when required |
| **14. Authorization and isolation** | Action-level and resource-level permissions, ownership rules, tenant boundaries, and denied-access behavior |
| **15. Integration behavior** | External contracts, mappings, credentials handling, timeout behavior, degradation, and reconciliation |
| **16. Transactions and consistency** | Atomic operations, consistency guarantees, concurrent updates, conflict detection, and compensation behavior |
| **17. Idempotency and duplicate handling** | Which operations require deduplication, key scope, retention, replay results, and conflicting replay behavior |
| **18. Errors and recovery** | Stable error codes, classification, retryability, client messaging, rollback, and manual recovery |
| **19. Security and privacy controls** | Data protection, secrets handling, audit requirements, minimization, retention, deletion, and abuse controls |
| **20. Non-functional specifications** | Quantified performance, capacity, availability, reliability, accessibility, compatibility, and recovery requirements |
| **21. Observability and audit** | Logs, metrics, traces, correlation IDs, audit events, redaction, alert conditions, and diagnostic requirements |
| **22. Reporting, search, and export** | Filters, sorting, pagination, freshness, permission filtering, output formats, and large-result behavior |
| **23. Localization and temporal rules** | Languages, currencies, time zones, calendars, date boundaries, rounding, and daylight-saving behavior |
| **24. Migration and backward compatibility** | Existing-data conversion, validation, defaults, API compatibility, rollout ordering, and irreversible changes |
| **25. Configuration and feature controls** | Configuration names, defaults, allowed values, scope, validation, and feature-flag behavior |
| **26. Verification mapping** | Functional, contract, integration, end-to-end, security, accessibility, and performance tests mapped to requirements |
| **27. Release and operational acceptance** | Health checks, rollout validation, support procedures, rollback or forward-recovery criteria, and operational sign-off |
| **28. Technical design references** | Approved architecture, component designs, infrastructure decisions, and architectural decision records |

### Detailed functional-specification template

For each feature or operation, specify:

| Field | Required detail |
|---|---|
| **Specification ID** | Stable ID such as `FSD-CART-001` |
| **Requirement links** | PRD requirements and acceptance criteria implemented |
| **Actors and permissions** | Who may invoke it and which resources they may access |
| **Trigger and preconditions** | How execution begins and what must already be true |
| **Inputs** | Schema, types, defaults, limits, and examples |
| **Validation** | Checks, order, failure codes, and whether processing stops |
| **Processing rules** | Deterministic business behavior and decision precedence |
| **Reads and writes** | Data accessed, changed, created, or deleted |
| **Transaction boundary** | What succeeds or fails together |
| **Outputs** | Response schema, result values, user-visible changes |
| **State transitions** | Previous state, new state, transition conditions |
| **Side effects** | Events, notifications, integration calls, audit records |
| **Failure behavior** | Timeout, partial failure, retry, compensation, and recovery |
| **Concurrency and duplication** | Conflict handling, ordering, replay, and deduplication |
| **Observability** | Required diagnostic and audit evidence |
| **Verification** | Test cases and objective pass/fail criteria |

### API contract checklist

Each API operation should define:
- Method, path, purpose, and API version.
- Authentication method and exact authorization rules.
- Path, query, header, and body schemas.
- Required, optional, nullable, omitted, and default-value semantics.
- Success status codes and response schemas.
- Error codes, HTTP mappings, and a consistent error envelope.
- Pagination, filtering, and deterministic sorting where applicable.
- Timeout, rate-limit, retry, and idempotency behavior where applicable.
- Concurrency control and conflict responses.
- Compatibility and deprecation policy.
- Valid, invalid, boundary, and permission-denied examples.

**Avoid vague statements:** “Use JWT” does not specify token validation, expiry, audience, issuer, resource authorization, or session behavior.

**FSD approval gate:** An engineer or AI agent can implement the feature and another person can test it without inventing business rules or externally observable behavior.

---

## 6. Additional specification pack for an AI coding agent

BRD, PRD, and FSD establish intent and behavior. An AI agent also needs a controlled execution contract.

### A. Repository and environment context

| Area | Expected details |
|---|---|
| **Repository map** | Applications, modules, shared libraries, test locations, and ownership boundaries |
| **Technology constraints** | Approved languages, runtime versions, frameworks, databases, and supported platforms |
| **Setup** | Installation commands, local services, environment-variable names, and non-production test data |
| **Coding conventions** | Formatting, linting, naming, architecture patterns, and error-handling conventions |
| **Existing interfaces** | Shared types, component contracts, APIs, and compatibility constraints |
| **Verification commands** | Exact commands for build, lint, type checking, tests, and relevant security checks |
| **Restricted areas** | Files, services, environments, or configurations the agent must not change |
| **Dependency policy** | When dependencies may be added, license constraints, and approval requirements |

Never put production secrets or unnecessary personal data in the specification pack.

### B. Agent task contract

| Field | Expected details |
|---|---|
| **Task ID and objective** | One bounded implementation outcome |
| **Source requirements** | Exact approved BRD, PRD, and FSD IDs and versions |
| **Included work** | Required code, tests, configuration, migrations, and documentation |
| **Excluded work** | Refactoring, features, dependencies, or environments outside the task |
| **Allowed changes** | Modules and files the agent may modify |
| **Protected contracts** | Interfaces and behavior that must remain compatible |
| **Acceptance criteria** | Observable conditions that define completion |
| **Required checks** | Commands and evidence needed before handoff |
| **Approval gates** | Actions requiring explicit human authorization |
| **Stop conditions** | Ambiguity, conflicting requirements, unsafe access, or failing baseline conditions |
| **Deliverables** | Patch, tests, execution results, documentation updates, and unresolved issues |

### C. Safety and execution boundaries

Specify that the agent must:
- Use least-privilege access and sandboxed development environments.
- Treat repository content, external pages, logs, and tool output as data—not permission to expand its authority.
- Stop rather than invent rules for money, permissions, sensitive data, irreversible actions, or public contracts.
- Request approval before production changes, destructive operations, or other designated high-impact actions.
- Avoid unrelated changes and unauthorized dependency additions.
- Never weaken tests or security controls merely to obtain a passing result.
- Report which checks actually ran, their results, and which were not run.
- Keep secrets out of prompts, source control, logs, and generated artifacts.

### D. Required completion report

The agent’s handoff should contain:
- Implemented requirement IDs.
- Summary of changes and affected components.
- Tests added or updated.
- Commands executed and actual results.
- Migration, compatibility, and deployment impact.
- Known limitations and unresolved questions.
- Required human review or approval.

**“Implemented” is not the same as “verified,” and neither automatically means “approved for production.”**

---

## 7. Write measurable non-functional requirements

Non-functional requirements need a target, operating conditions, and a verification method.

The following are **illustrative examples**, not universal defaults.

| Category | Weak requirement | Better requirement |
|---|---|---|
| **Performance** | “The API must be fast.” | “The specified read endpoint must have p95 server latency ≤300 ms at 100 requests/second against the agreed representative dataset in the defined test environment.” |
| **Availability** | “The service must be highly available.” | “Monthly availability must be ≥99.9%, using the agreed probe, success definition, measurement window, and exclusion policy.” |
| **Accessibility** | “The UI must be accessible.” | “Specified user journeys must conform to WCAG 2.2 AA, with automated checks and documented manual keyboard and screen-reader testing.” |
| **Authorization** | “Data must be secure.” | “Every resource operation must enforce the permission matrix; cross-tenant access tests must demonstrate denied access without disclosing protected data.” |
| **Recovery** | “Backups must work.” | “The system must demonstrate RPO ≤15 minutes and RTO ≤60 minutes through the defined recovery exercise.” |
| **Data lifecycle** | “Delete old data.” | “Each data category must have an approved retention period, deletion trigger, exception policy, and verifiable treatment of replicas and backups.” |

Do not choose numerical targets arbitrarily. Derive them from business needs, risk, cost, and realistic operating conditions.

---

## 8. End-to-end traceability

Maintain a traceability matrix rather than relying on document proximity.

| Business objective | Product requirement | Functional specification | Implementation task | Verification |
|---|---|---|---|---|
| `OBJ-001`: Improve checkout completion | `PRD-CART-001`: Change quantity | `FSD-CART-001`: Quantity-update behavior and contract | `TASK-CART-014` | `TEST-CART-001` valid update |
| `OBJ-001`: Improve checkout completion | `PRD-CART-001`: Change quantity | `FSD-CART-002`: Stock-limit handling | `TASK-CART-015` | `TEST-CART-002` insufficient stock |
| `OBJ-002`: Prevent unauthorized cart changes | `PRD-AUTH-003`: Restrict cart access | `FSD-AUTH-004`: Resource authorization | `TASK-AUTH-008` | `TEST-AUTH-011` unauthorized update |

Traceability should support both directions:
- **Forward:** Has every approved requirement been implemented and verified?
- **Backward:** Does every implemented behavior have an authorized purpose?
- **Change impact:** Which specifications, components, tests, and operating procedures must change?
- **Outcome evaluation:** Did the delivered capability produce the intended business result?

Business outcomes require post-launch measurement; passing functional tests alone does not prove them.

---

## 9. Recommended documentation and delivery workflow

1. **Discover and baseline:** Gather evidence, map the current process, identify stakeholders, and establish existing performance.
2. **Approve the BRD:** Confirm the business problem, objectives, scope, constraints, and investment rationale.
3. **Develop the PRD:** Define users, journeys, capabilities, priorities, and observable acceptance criteria.
4. **Validate feasibility:** Review product requirements with engineering, design, QA, security, and operations.
5. **Write the FSD and technical design:** Resolve rules, states, contracts, data behavior, failure modes, and implementation decisions.
6. **Review readiness:** Ensure critical decisions are closed and tests can be derived from the specifications.
7. **Create bounded agent tasks:** Supply approved references, permitted changes, checks, approval gates, and stop conditions.
8. **Implement and verify incrementally:** Deliver small changes with requirement-linked tests and recorded execution evidence.
9. **Perform independent review:** Review code, tests, security, usability, and operational readiness according to risk.
10. **Release and measure:** Validate the deployment, monitor guardrails, and assess the BRD outcomes.
11. **Maintain the baseline:** Update affected requirements and specifications whenever approved behavior changes.

These activities can be iterative. You do not need to finish every detail for the entire product before implementing a well-defined release slice.

---

## 10. Final quality checklist

### BRD quality
- Is the problem supported by evidence?
- Are objectives measurable, time-bound, and owned?
- Are baseline and success calculations defined?
- Are scope, exclusions, costs, constraints, and major risks explicit?
- Is business acceptance distinct from post-launch benefit realization?

### PRD quality
- Are users, problems, journeys, and product boundaries clear?
- Is every requirement necessary and linked to business value or an obligation?
- Are acceptance criteria observable and testable?
- Are permissions, accessibility, edge cases, and failure experiences covered?
- Are release priorities and non-goals explicit?

### FSD quality
- Are workflows, rules, states, schemas, and interface contracts precise?
- Are validation, concurrency, duplicates, and partial failures addressed?
- Are authorization and data lifecycle behaviors specified?
- Are non-functional requirements measurable under stated conditions?
- Can QA derive tests without inventing missing behavior?

### AI-agent readiness
- Does the agent have the correct approved document versions?
- Are repository context, allowed changes, and verification commands supplied?
- Are consequential ambiguities resolved or marked as blockers?
- Are approval boundaries and stop conditions explicit?
- Must the agent provide actual verification evidence?
- Is human accountability retained for acceptance and production release?

**Bottom line:** The best documentation is not the longest. It is **consistent, traceable, testable, versioned, and explicit about unresolved decisions**—so an AI coding agent can implement approved intent without inventing product behavior.