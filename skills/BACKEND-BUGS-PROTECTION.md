# Skills — Bugs Protection Playbook

> **Purpose:** The defensive-engineering patterns that stop bugs from entering
> the services code in the first place — and the regression tests that
> keep them out. It's the "what good looks like" checklist behind
> `BACKEND-CODE-REVIEW.md`, distilled from the recurring failure modes in this codebase.
>
> **Companions:**
> - `BACKEND-CODE-REVIEW.md` — where these checks are applied to a diff.
> - `ARCHITECT-STATE-MACHINE-ANALYSIS.md` — concurrency/idempotency for stateful flows.
> - `DEVOPS-INCIDENT-INVESTIGATION.md` — when a bug already escaped.
> - Source of truth: the target repository's conventions.

## When to Use

- While writing/refactoring code, and as the pre-merge self-check. Pair with
  `BACKEND-CODE-REVIEW.md` for the reviewer side.

## The protection patterns

### 1. Graceful degradation (house rule)
- An optional/enrichment step that fails returns `null` / omits its field — it
  **never breaks the primary response**. Catch at the boundary, log, degrade.
- The endpoint stays `2xx` with `status.statusType` reflecting reality; the
  client branches on the code (see `FRONTEND-API-CONTRACT.md`).

### 2. Null / empty / boundary safety
- Treat every external value (request field, JWT claim, upstream body, cache hit,
  DB row) as possibly null/blank; validate before use.
- Blank vs null vs missing are different — handle the one the contract specifies
  (for example a blank id returns the documented validation error, not a null pointer).

### 3. Use the framework, not raw substitutes
- HTTP via `the gateway client`/`the internal service client`/`ExternalService`/`ProxyService`
  (correct one for the target), **not** raw `RestTemplate`/`WebClient`.
- Cache via `the cache client`; JWT via `the token verifier`/`the platform's authenticated-caller binding`; crypto via
  `the platform crypto helper`. Rolling your own re-introduces solved bugs (token refresh, pooling,
  key prefixing, IV handling).
- Outbound URL/timeout from `the endpoint registry` — never hardcode a base URL.

### 4. Idempotency & stale-request handling
- Write operations tolerate replays: same request twice = same end state, not a
  double effect (check current state / natural key / unique constraint).
- Reject out-of-order updates (client timestamp older than stored) rather than
  clobbering newer data.

### 5. Concurrency & multi-pod safety
- Services run multiple pods. Shared-state mutation uses a guard:
  `setIfAbsent` (Redis distributed lock), `FOR UPDATE SKIP LOCKED`, optimistic
  `@Version`, or a compare-and-set `UPDATE … WHERE status=<expected>`.
- Never read-then-write a shared row without a guard.

### 6. Transaction & data integrity
- Correct `@Transactional` boundaries; `@Modifying` on delete/update `@Query`.
- Right datasource/transaction manager (common vs service vs venus/replica) — a
  write on a read-replica or wrong manager silently no-ops or errors.
- DB constraints (unique, not-null, check) back the invariant; don't rely on app
  code alone.

### 7. Cache correctness (see `BACKEND-CACHE-TUNING.md`)
- Cache-aside: miss → source → backfill; a cache/Redis failure degrades to source,
  never throws to the client.
- Keys can't collide across users/brands/lang; TTLs set intentionally (incl.
  negative caching), never "forever".

### 8. Timeouts, retries, resilience
- Every outbound call has a sane connect/request timeout (from the endpoint row);
  no unbounded waits. Use `ProxyService.ciruitBreaker()` where a flaky dependency
  warrants it. Retries are **bounded** and only on retryable errors.

### 9. Error mapping & no leakage
- Map to the `S/B/T-<SVC>-#####` contract; new codes have their mapping rows.
- No secrets, tokens, phone number, or stack traces in messages/logs (`SECURITY-REVIEW.md`).

### 10. Test-induced bugs (Mockito/JUnit)
- Matchers are consistent (all-matcher **or** all-raw) — the classic
  `InvalidUseOfMatchers`; overloaded methods resolved unambiguously.
- Assert on `status.statusType`/error code + real side effects, not just HTTP 200.
- Stub only what's used; avoid brittle `verify` on incidental calls.

## Regression protection

- **Every bug fix ships with a test that fails before the fix and passes after** —
  that test is the guard against reintroduction.
- New feature: cover **happy + degradation/error** paths (the error paths are
  where the bugs hide).
- Keep `mvn -o test` green for touched classes before merge (offline; the platform
  is a private artifact — build with `-o` against `~/.m2`). On Windows, follow
  the mandatory temporary Surefire locale procedure in `BACKEND-DEVELOPMENT.md`
  and verify its POM change is removed after the test run.

## Guardrails & lessons

- **Fail soft on the optional, fail loud on the contract.** Degrade enrichment;
  reject invalid input with the right business code.
- **Assume multi-pod + retries + out-of-order** by default; prove otherwise.
- **Match reality over the doc** — verify signatures in the real code
  (the target repository's conventions); content search can't see git-ignored source, so read files.
- **A fix without a regression test is unfinished.**

## Definition of Done

- [ ] Optional paths degrade to null/omit; primary response never broken.
- [ ] Inputs/claims/cache/DB values null-checked; correct blank/null/missing handling.
- [ ] Framework wrappers used (HTTP/cache/JWT/crypto); no hardcoded base URLs.
- [ ] Idempotent + concurrency-guarded where shared state changes.
- [ ] Timeouts bounded; retries bounded; error codes mapped; no secret/PII leakage.
- [ ] Happy + error tests present; regression test for any fix; touched-class build green.

## Quick reference

- Reviewer counterpart: `BACKEND-CODE-REVIEW.md`. Security depth: `SECURITY-REVIEW.md`.
- Patterns: the target repository's conventions.
