# Skills — Code Review Playbook

> **Purpose:** Reusable prompt/skill that drives Kiro to review a change to a
> `trueapp-commonbe-*` service the way a Staff Engineer would — organised by
> **concern, not by file** — checking correctness, fit with the repo's
> framework-core patterns, tests, and risk. This is **Phase 4 (Code Review &
> Design Alignment Validation)**; its deliverable is
> `phase4/code-review-report.md` (Release Note · Design Alignment Review ·
> Risks & Gaps), and its verdict + critical-risk count is the **gate** into
> Phase 5 (`DEVOPS-RELEASE-PREP.md`).
>
> **Companions:**
> - `BACKEND-DEVELOPMENT.md` — produced the change; its `PHASE3-VERIFIED-OUTPUT.md` is the input.
> - `ARCHITECT-DESIGN-ALIGNMENT.md` — the SA's design-vs-code pass; owns §2 of the report.
> - `SECURITY-REVIEW.md` — the deeper security gate (run for auth/secrets/PII changes).
> - `QA-TEST-REVIEW.md` / `QA-BUG-REVIEW.md` — the test-coverage judgement feeding §3.
> - `FRONTEND-API-CONTRACT.md` — the contract this change must not silently break.
> - `LEAD-PHASE-PIPELINE.md` — where this sits and what it gates.
> - Canonical format: `.kiro/skills/aidlc-code-review` (report + severity scheme + fixes + sync).
> - Conventions: `steering/framework-core-usage.md`, `steering/structure.md`, `steering/tech.md`.

## When to Use

- Reviewing a PR / local diff before merge, or self-reviewing before opening one.
- Sanity-checking a Kiro-generated implementation against the repo's real patterns.
- Deciding whether a change is safe to promote to UAT/PREPROD.

## Inputs

- The **Phase 3 hand-off**: `features/{SQUAD}/{feature}/phase3/PHASE3-VERIFIED-OUTPUT.md`
  (scope, change inventory, build/test evidence, deploy prerequisites) — the
  starting point that tells you what to verify.
- The diff (PR or local), the target service, and the deliverable/spec it implements
  (`features/{SQUAD}/{feature}/…` or `trueapp-documents-aidlc/…`).
- Additional context: `/docs`, `/skills`, `/steering`.

## Sample prompt

```text
Act as Backend Staff Engineer from Silicon Valley. Review this change to
trueapp-commonbe-<service> at the behavioral level, organised by concern (not by file).

For each concern give: what the change does, whether it fits the repo's patterns,
the risk, and a concrete fix if needed. Use /steering as the source of truth for
conventions and the real service code for signatures.

Cover: correctness & scope, framework-core fit, data & cache, error/degradation,
tests, security surface (hand off to SECURITY-REVIEW if auth/secret/PII), API
contract, performance, and observability. End with a verdict:
APPROVE / APPROVE-WITH-NITS / REQUEST-CHANGES + the must-fix list.
```

## The Review Contract (by concern)

Work top to bottom. Each item is pass/fail with evidence from the diff.

### 1. Correctness & scope
- Does it implement the deliverable/spec, and **only** that? No unrelated churn.
- Edge/empty/null paths handled; no obvious off-by-one or wrong-branch logic.
- Reconciles with the **real code** (right package/class/signature), not the doc's assumptions.

### 2. Framework-core fit (the big one — see `steering/framework-core-usage.md`)
- **Layering:** controller → `transaction/` → `service`/`endpoint`. Controllers don't call HTTP wrappers directly; endpoints wrap outbound calls.
- **HTTP:** correct wrapper for the target — `APIGWService` (APIGW, auto-token), `CommonBEService` (inter-CommonBE, forwards `Authorization`/context), `ExternalService` (3rd party), `ProxyService.ciruitBreaker()` (resilient+cache). No raw `RestTemplate`/`WebClient`.
- **Routing:** URL/timeouts from `common_service_endpoint` via `ConfigService.findEndpoint(...)` — **no hardcoded `base-url`** property.
- **Cache:** framework-core `RedisService` (not raw `RedisTemplate`), sensible key prefix + TTL.
- **Controllers:** extend `CommonApiController`; use `@CustomerProfile` / `@XAppMeta` rather than parsing JWT/headers by hand; call `TransactionValueUtil.initTransactionValue(...)`.
- **Config:** new keys have safe `@Value` defaults; behaviour-changing features sit behind a flag.

### 3. Data & cache
- JPA entity/column mapping matches the DDL; right datasource/transaction manager (services here use multiple: common vs service vs venus/cms).
- Correct `@Transactional` boundaries; `@Modifying` on delete/update `@Query`.
- Cache is **aside** (miss → source → backfill), degrades to source on Redis failure, and keys won't collide across users/brands.

### 4. Error handling & graceful degradation
- Failures return `null`/omit the optional field rather than breaking the primary response (the house rule).
- Error codes follow the `S/B/T-<SVC>-#####` contract and, where DB-mapped, the mapping rows exist (see `FRONTEND-API-CONTRACT.md`).
- No secrets, tokens, or PII in exception messages/logs.

### 5. Tests (see `BACKEND-DEVELOPMENT.md`)
- New/changed logic has JUnit 5 + Mockito tests covering **happy + degradation/error** paths.
- Tests assert on `status.statusType`/error code, not just HTTP 200.
- Mockito matchers are consistent (all-matcher or all-raw); no brittle over-stubbing.
- `mvn -o test` for the touched classes is green (offline; framework-core is a private artifact). On Windows, apply and clean up the mandatory temporary Surefire locale configuration in `BACKEND-DEVELOPMENT.md`; never leave that temporary POM change in the review diff.

### 6. API contract & compatibility
- Response envelope stays `GenericJsonResponse<T>`; field names/JSON stable; breaking shape changes go behind a new `v2/`/`v3/` path.
- New/changed headers align with `FRONTEND-API-CONTRACT.md`.

### 7. Performance
- No N+1 queries or per-request heavy work that belongs in cache; connection-pool/timeout settings sane for the call.
- Loops over remote calls are bounded / parallelised where it matters.

### 8. Observability (see `DEVOPS-OBSERVABILITY.md`)
- Transaction methods carry `@TransactionLog`, outbound calls `@EndpointLog`; no `System.out`, no noisy per-item logging.
- If logging **fields/format** changed, the log standard doc is updated (`steering/log-standard-maintenance.md`).

## Output — the Phase 4 report (`phase4/code-review-report.md`)

The concerns above are your *working method*; the deliverable is one file at
`features/{SQUAD}/{feature}/phase4/code-review-report.md` with three sections.
The canonical template + finding IDs live in `.kiro/skills/aidlc-code-review`;
reuse it rather than inventing a layout.

1. **Release Note** — feature, review date, reviewer (SA / BE Dev Lead), scope,
   files reviewed, dependencies/impact, and a **Verdict**: *Ready for Release /
   Needs Fixes Before Release / Not Ready*.
2. **Design Alignment Review** — the compliance summary + deviations from
   `ARCHITECT-DESIGN-ALIGNMENT.md` (that skill owns this section; paste/merge its
   output here so the report is self-contained).
3. **Risks & Gaps** — a severity-classified table then detailed findings. Each
   finding: `RISK-{n}`, severity, category, **file:line**, description, impact
   if not fixed, suggested fix, effort. Include test-coverage gaps.

**Severity → gate (matches the process flow):**
- 🔴 **Critical** — security, data loss, or crash potential. **Must fix before release** (blocks Phase 5).
- 🟡 **Major** — missing error handling, perf, test-coverage gaps. Should fix before next sprint.
- 🟢 **Minor** — style, naming, docs. Consider later.

**Pre-release gate:** the report is not "done" until it carries a verdict and
**every 🔴 Critical is resolved** — or explicitly acknowledged by the SA and
carried forward as a documented known-issue. `DEVOPS-RELEASE-PREP.md` re-reads
this file at 5A and 5B; unresolved criticals warn-and-block there too.

**After approval → sync.** Run the `"sync"` flow (canonical `aidlc-code-review`)
to update `.aidlc/reverse-engineer/` and `trueapp-documents-all/` so the docs
reflect the shipped code. Follow-ups: `"fix RISK-00N"` / `"fix all critical"`
apply the report's suggested fixes.

## Guardrails & lessons

- **Review behaviour, not lines.** Reconstruct *what changes for a user/caller*, then check the code supports it.
- **Match reality over the doc.** If the spec and code disagree, flag it — don't rubber-stamp either.
- **Don't ask for a rewrite of finished, tested code.** Scope comments to the change.
- **Content search can't see git-ignored source** — read files directly to verify signatures.
- Keep feedback actionable: every REQUEST-CHANGES item names the file, the risk, and the fix.

## Definition of Done

- [ ] Every concern above triaged with evidence from the diff.
- [ ] Framework-core fit + API-contract compatibility explicitly confirmed.
- [ ] Tests present for happy + error paths; touched-class build is green.
- [ ] Security-sensitive changes handed to `SECURITY-REVIEW.md`.
- [ ] Design Alignment Review (§2) incorporated from `ARCHITECT-DESIGN-ALIGNMENT.md`.
- [ ] `phase4/code-review-report.md` written (3 sections, RISK-IDs, file:line, verdict).
- [ ] Pre-release gate honoured: 🔴 Critical = 0 open (or SA-acknowledged in writing).
- [ ] Verdict stated: APPROVE / APPROVE-WITH-NITS / REQUEST-CHANGES + must-fix list; on approval, `"sync"` run.

## Quick reference

- Build/verify: `mvn -o -Dtest=<Class> test` (offline), see `BACKEND-DEVELOPMENT.md`.
- Patterns: `steering/framework-core-usage.md`; layout: `steering/structure.md`.
- Report format + fixes + sync: `.kiro/skills/aidlc-code-review`.
- Design-alignment half: `ARCHITECT-DESIGN-ALIGNMENT.md` (owns §2).
- Output: `features/{SQUAD}/{feature}/phase4/code-review-report.md`.
- Next stage: `SECURITY-REVIEW.md` → `DEVOPS-RELEASE-PREP.md` (Phase 5) → `DEVOPS-DEPLOYMENT.md`.
