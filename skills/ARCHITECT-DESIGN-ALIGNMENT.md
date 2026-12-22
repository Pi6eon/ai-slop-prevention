# Skills — Design Alignment Validation

> **Purpose:** Reusable skill that drives the **Solution Architect** through the
> *design-alignment* half of Phase 4 — proving that what shipped in the code
> matches what the design promised (components, data model, API contract,
> sequence flow, integration), and turning every gap into a classified,
> located finding. Its output is the **Design Alignment Review** section of
> `phase4/code-review-report.md`; the general code review (correctness, tests,
> risk) is `BACKEND-CODE-REVIEW.md`, and the two together are Phase 4.
>
> **Companions:**
> - `LEAD-PHASE-PIPELINE.md` — where this sits (Phase 4) and what feeds it (the Phase 3 hand-off).
> - `BACKEND-CODE-REVIEW.md` — the other half of Phase 4; owns the full report file.
> - `SECURITY-REVIEW.md` — the security gate for auth/secret/PII changes.
> - `ARCHITECT-WORKFLOW-ANALYSIS.md` / `ARCHITECT-STATE-MACHINE-ANALYSIS.md` — the sequence/state models you validate against.
> - Canonical format: `.kiro/skills/aidlc-code-review` (Design Alignment Review + Risks tables).
> - Conventions: `steering/framework-core-usage.md`, `steering/structure.md`, `steering/sequence-diagram-convention.md`, `steering/no-guessing.md`.

## When to Use

- A feature has a Phase 3 hand-off (`PHASE3-VERIFIED-OUTPUT.md`) and design docs,
  and you're the SA verifying the implementation before it can pass the Phase 4 gate.
- You need the *design-vs-code* verdict specifically — not a general quality pass.
- A `*-SPECS-VERIFY.md` exists and you want to promote it into the formal Phase 4
  Design Alignment Review with severity and gate impact.

## Inputs

- Design: `trueapp-documents-aidlc/{SQUAD}/{feature}/phase1-2/design.md` + `design/*`
  (API spec, data model, sequence diagrams, integration), architecture diagrams.
- The Phase 3 hand-off in `features/{SQUAD}/{feature}/phase3/`:
  `PHASE3-VERIFIED-OUTPUT.md` and the `*-IMPLEMENTATION-CODE.md` / `*-SPECS-VERIFY.md` deliverables.
- The **real code** in `trueapp-developments/trueapp-commonbe-*` — the source of
  truth for packages, class names, and signatures (docs describe intent).
- Additional context: `/docs`, `/skills`, `/steering`.

## Sample prompt

```text
Act as Solution Architect from Silicon Valley. Validate the implementation of
{feature} in trueapp-commonbe-<service> against its design.

Trace each design artifact (components, data model, API spec, sequence flow,
integration) to the actual class/field/endpoint that implements it. Use the real
code as source of truth and /steering for conventions. For every claim give a
verdict — ✅ MATCH / ⚠️ DIVERGE (with reason) / ❌ MISSING / ➕ EXTRA — with the
file and line. Classify each material gap by severity and its Phase-5 gate impact,
then produce the Design Alignment Review for phase4/code-review-report.md and,
if deep, phase4/design-alignment.md. End with an alignment verdict.
```

## The Alignment Contract (by design artifact)

Trace **every** design claim to the code that implements it. Verdicts:
**✅ MATCH** · **⚠️ DIVERGE** (implemented differently — say why; intentional vs
accidental) · **❌ MISSING** (design claim not implemented) · **➕ EXTRA** (code
beyond the design — confirm it's wanted).

### 1. API contract
- Path, method, and version match the API spec (`/<svc>/v1/…`; breaking shape → new `v2/v3`, not silent change).
- Request/response fields match names, types, and the `GenericJsonResponse<T>` envelope.
- Status/error codes match the `S/B/T-<SVC>-#####` scheme the design declared; DB-mapped codes have seed rows (flag as a deploy prerequisite if not).
- Auth model matches (`@CustomerProfile`, guest handling) — identity from the token, not the body.

### 2. Data model
- Entities/columns/types/relationships/indexes match `design/data-model.md`.
- Correct datasource + transaction manager (these services use several); `@Transactional`/`@Modifying` boundaries match the design's intent.

### 3. Sequence flow
- The runtime call order matches the design sequence diagram (controller → transaction → service/endpoint), including cache-aside, fallback, and error branches.
- Integration-boundary hops use the wrapper the design assumed (`APIGWService` / `CommonBEService` / `ExternalService` / `ProxyService`), and routing is registry-based (`common_service_endpoint`), not a hardcoded base-url.
- Highlighted (🔴/🟡) integrations from the design are actually present.

### 4. Components & structure
- Package/class layering matches `design/components.md` and `steering/structure.md`; no layer skipped (e.g. controller calling an HTTP wrapper directly).
- Framework-core patterns applied where the design relies on them (`@TransactionLog`, `@EndpointLog`, `RedisService`).

### 5. Integration & config
- External dependencies, timeouts, and feature flags match the design; new config keys have safe defaults.
- Behaviour-changing features sit behind a flag the design named (or note the divergence).

### 6. Divergence adjudication (the SA's real job)
For each ⚠️/❌/➕, decide and record:
- **Accept** — functionally equivalent / a deliberate improvement (e.g. registry routing instead of a base-url property). Note it so the **spec is updated**, not the code.
- **Fix** — a real gap that changes observable behaviour or risk → hand to `BACKEND-CODE-REVIEW.md` as a classified risk.
- **Defer** — minor/known, tracked as a follow-up ticket and surfaced to the Phase 5 gate.

## Severity & gate impact

Map each material gap the same way the code review does, so the two halves compose
into one report and one gate:
- 🔴 **Critical** — observable contract broken, data/authz risk, or a missing
  deploy prerequisite that will 500 in prod. **Blocks Phase 5.**
- 🟡 **Major** — divergence that risks correctness/perf or contradicts the design
  intent; should fix before next sprint.
- 🟢 **Minor** — naming/structure/doc drift; align spec or code opportunistically.

## Output

Produce the **Design Alignment Review** for `phase4/code-review-report.md` §2
(the code-review skill assembles the full file). Structure:

```markdown
## 2. Design Alignment Review

### Design Compliance Summary
| Design Artifact | Status | Gaps Found |
|---|---|---|
| API Spec | ✅ / ⚠️ | {notes} |
| Data Model | ✅ / ⚠️ | {notes} |
| Sequence Flow | ✅ / ⚠️ | {notes} |
| Components | ✅ / ⚠️ | {notes} |
| Integration | ✅ / ⚠️ | {notes} |

### Deviations from Design
#### DEV-{N}: {title}
**Design says**: {…}  **Code does**: {…}
**File**: `{path}` (lines {a}-{b})
**Adjudication**: Accept (update spec) / Fix (→ RISK-{n}) / Defer ({ticket})
**Severity**: 🔴/🟡/🟢  **Gate impact**: blocks / non-blocking
```

For a heavy validation (many artifacts, a formal audit), also write the full
traceability matrix to `phase4/design-alignment.md` and reference it from §2 —
this is the promoted, severity-annotated form of `*-SPECS-VERIFY.md`.

## Guardrails & lessons

- **Code is truth; design is intent.** When they disagree, decide which is right —
  don't rubber-stamp either. Most ⚠️ DIVERGE items are *accept + update the spec*.
- **A divergence isn't automatically a defect.** Registry routing instead of a
  `base-url` property, `ttl-seconds` vs `ttl-days`, transaction-layer splits — all
  functionally equivalent. Classify by *observable* impact, not by surface shape.
- **Missing DB seed rows are a Critical prerequisite,** not a nit — an unseeded
  error code silently degrades to a generic one in prod.
- **Read the real files.** Content search can't see git-ignored source; open the
  classes to confirm signatures before asserting MATCH/MISSING.
- **Compose, don't collide.** Your DEV-{N} items and the reviewer's RISK-{n} items
  share one severity scale and one gate — cross-reference them.

## Definition of Done

- [ ] Every design artifact (API, data, sequence, components, integration) traced to code with a verdict.
- [ ] Each ⚠️/❌/➕ adjudicated: Accept (spec update) / Fix (→ risk) / Defer (ticket).
- [ ] Material gaps severity-classified with explicit Phase-5 gate impact.
- [ ] Design Alignment Review written into `phase4/code-review-report.md` §2 (+ `design-alignment.md` if deep).
- [ ] Alignment verdict stated: ALIGNED / ALIGNED-WITH-DIVERGENCES / NOT-ALIGNED.

## Quick reference

- Full Phase 4 report + risks: `BACKEND-CODE-REVIEW.md` → `phase4/code-review-report.md`.
- Sequence/state models: `ARCHITECT-WORKFLOW-ANALYSIS.md`, `ARCHITECT-STATE-MACHINE-ANALYSIS.md`.
- Conventions: `steering/framework-core-usage.md`, `steering/structure.md`, `steering/sequence-diagram-convention.md`.
- Canonical format: `.kiro/skills/aidlc-code-review` (§2 Design Alignment Review).
- Pipeline & gates: `LEAD-PHASE-PIPELINE.md`.
