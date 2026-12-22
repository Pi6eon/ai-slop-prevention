# Skills — Problem / Issue Investigation Playbook

> **Purpose:** A disciplined method for investigating a reported problem in a
> the services service — triage, reproduce, isolate the failing layer,
> find root cause with evidence, mitigate, and capture the follow-up — so issues
> are resolved by diagnosis, not guesswork. `DEVOPS-OBSERVABILITY.md` is the toolbox;
> this is the method that uses it.
>
> **Companions:**
> - `DEVOPS-OBSERVABILITY.md` — the logs/metrics/kubectl commands used here.
> - `ARCHITECT-WORKFLOW-ANALYSIS.md` / `ARCHITECT-STATE-MACHINE-ANALYSIS.md` — to reason about the broken flow/state.
> - `BACKEND-BUGS-PROTECTION.md` — the fix + regression test once root cause is known.
> - `DEVOPS-DEPLOYMENT.md` — rollback/feature-flag mitigation.

## When to Use

- A production/UAT incident, a QA-reported defect, a support escalation, or
  "service X is doing something wrong". Especially when the cause isn't obvious.

## The Investigation Contract

### 1. Triage & frame
- **Severity:** customer-facing outage / data-integrity? (high) vs degraded / edge (lower). Set urgency accordingly.
- **Facts:** which env, service, endpoint, when it started, how often, who's affected, what changed recently (deploy/config/data). Grab any `x-tx-id`, request/response sample, and error code.
- **One-line problem statement:** "Since <time>, <endpoint> in <env> returns <symptom> for <who>."

### 2. Reproduce (or capture)
- Reproduce with a real request (right headers/token) and observe the actual
  `status`/error code. If not reproducible on demand, pin a real occurrence via
  logs (`x-tx-id`) instead of guessing.

### 3. Isolate the layer (binary-search the flow)
Walk the `WORKFLOW-ANALYSIS` path and ask "is it broken **here** or downstream?":
- **App up?** pods Ready / no crash-loop; `actuator/health`.
- **Transaction log** (`@TransactionLog`): `srvStatus=false` points at a failing
  endpoint call → open the matching `@EndpointLog` (URL, timing, status).
- **Dependency:** the gateway or a downstream (timeout/non-2xx?), Redis (miss/down?),
  DB (error/slow/lock?), config/secret (env var missing?).
- Narrow to a single layer before theorizing about cause.

### 4. Root cause (evidence, not hunch)
- State the cause with the log line / metric / query that proves it.
- Common classes: bad/missing config or `the endpoint registry` row; upstream
  degradation; cache staleness/collision; illegal state transition / race (multi-pod);
  null/blank not handled; wrong datasource; recent deploy regression.
- Distinguish **trigger** (what set it off) from **root cause** (why the code allowed it).

### 5. Mitigate (stop the bleeding)
- Fastest safe lever first: **feature-flag off**, **rollback** (`kubectl rollout undo`),
  fix a config/registry row, or clear a poisoned cache key — see `DEVOPS-DEPLOYMENT.md`.
- Confirm the mitigation actually restored the symptom to normal (re-check metrics/logs).
- For data integrity issues, contain before correcting; back up before any data fix.

### 6. Fix & prevent
- Implement the real fix per `BACKEND-BUGS-PROTECTION.md` with a **regression test** that
  fails before / passes after.
- If it's a gap the doc missed, note the spec/code conflict.

### 7. Write it up
- Short record: timeline, symptom, root cause (with evidence), mitigation, fix,
  and prevention/follow-ups. Redact PII. Keep BKK time.

## Decision aids

| Symptom | Look first | Likely causes |
|---------|-----------|---------------|
| 5xx spike after deploy | recent change + transaction logs | regression; missing env var / `the endpoint registry` row |
| Slow endpoint | `@EndpointLog` timings, Grafana, DB | upstream timeout; N+1 / missing index (`BACKEND-DATABASE-TUNING.md`); pool exhaustion |
| Wrong/stale data | cache keys + DB row | cache collision/stale TTL (`BACKEND-CACHE-TUNING.md`); missing invalidation |
| Intermittent / only under load | metrics + concurrency | race / missing lock (multi-pod); pool limits |
| 401/403 | the auth gateway + token | token/scope; endpoint exposed wrong; JWT validation (`SECURITY-REVIEW.md`) |
| Stuck status | state machine | missing transition/guard, no stuck-state recovery (`ARCHITECT-STATE-MACHINE-ANALYSIS.md`) |

## Guardrails & lessons

- **Evidence before edits.** Don't change code until a log/metric/query proves the cause — the target repository's conventions.
- **Mitigate first for high-sev**, root-cause second; a fast rollback/flag beats a slow perfect fix during an incident.
- **Degraded ≠ down.** A fallback/`null` under upstream stress may be by design — confirm against the contract before escalating.
- **Change one thing at a time** and re-measure; don't shotgun fixes.
- **Long/interactive commands** (log tails, watches) are for a human terminal; snapshot evidence rather than blocking an automated run.
- Redact phone number/tokens/PII from any pasted evidence.

## Definition of Done

- [ ] Problem framed (sev, env, endpoint, since-when, what-changed, one-liner).
- [ ] Reproduced or a real occurrence pinned via `x-tx-id`.
- [ ] Failing layer isolated; root cause stated **with evidence**.
- [ ] Mitigation applied and verified (symptom back to normal).
- [ ] Fix + regression test landed (or ticketed); write-up with timeline recorded.

## Quick reference

- Tooling & commands: `DEVOPS-OBSERVABILITY.md`.
- Mitigation levers: `DEVOPS-DEPLOYMENT.md` (rollback/flag).
- Tuning deep-dives: `BACKEND-DATABASE-TUNING.md`, `BACKEND-CACHE-TUNING.md`.
