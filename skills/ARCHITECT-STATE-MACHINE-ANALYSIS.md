# Skills — State Machine Analysis Playbook

> **Purpose:** Reusable skill that drives Kiro to model and verify the
> **state machines** behind status-driven flows in `trueapp-commonbe-*` —
> task-polling (`task_box`), payment/subscription/redeem statuses, favorite
> fav/unfav, SIM/termination flows, etc. Produce the states, events,
> transitions, guards, and invariants, then check the **code actually enforces
> them** (no illegal transitions, idempotency, multi-pod safety).
>
> **Companions:**
> - `ARCHITECT-WORKFLOW-ANALYSIS.md` — the flow that drives the transitions.
> - `BACKEND-BUGS-PROTECTION.md` — the concurrency/idempotency rules a state machine relies on.
> - `steering/schedule-jobs-maintenance.md` — task polling states + cron docs.
> - `steering/framework-core-usage.md` — `TaskPollingService`, `setIfAbsent` lock, `FOR UPDATE SKIP LOCKED`.

## When to Use

- Any entity with a `status`/`state` column and rules about how it may change.
- Designing a new stateful flow, or auditing an existing one for illegal
  transitions, stuck states, or race conditions across pods.

## Reference model — framework-core task polling

The clearest in-repo example (use as the shape). `TaskPollingService` selects
tasks with `FOR UPDATE SKIP LOCKED`, takes a Redis `setIfAbsent` lock per task
(multi-pod safe), runs a `TaskHandler`, and records a `TaskResult`:

```
 PENDING ──(picked, locked)──► PROCESSING ──success──► SUCCESS
    ▲                              │
    │                              ├─ retryableFailure ──► PENDING (retry, bounded)
    └──────────────────────────────┘
                                   └─ failure ──────────► FAILURE
```
Guards: only one pod processes a task (skip-locked + 30s Redis lock); retries
are **bounded**; terminal states (`SUCCESS`/`FAILURE`) never transition back.

## The Analysis Contract

### 1. Identify the machine
- The entity + its `status` field; where states are defined (enum/constants) and
  persisted (DB column, Redis, task_box). One machine per entity/lifecycle.

### 2. Enumerate states
- List every state incl. **initial** and **terminal** ones. Flag any string
  status not backed by a constant/enum (a bug magnet).

### 3. Map events → transitions
Build the transition table; every allowed change is a row, everything else is
implicitly **forbidden**:

| From | Event / trigger | Guard (precondition) | To | Side effects |
|------|-----------------|----------------------|----|--------------|
| PENDING | poll picks task | lock acquired | PROCESSING | Redis lock set |
| PROCESSING | handler success | — | SUCCESS | result written, lock released |
| PROCESSING | retryable failure | attempts < max | PENDING | attempt++ |
| PROCESSING | failure / attempts≥max | — | FAILURE | error recorded |

### 4. State invariants
- Terminal states are absorbing (no outgoing transitions).
- No transition skips a required intermediate state.
- Exactly one actor can transition a given instance at a time (lock/version).
- Timestamps monotonic; `updated_at`/attempt counters consistent with the state.
- Idempotency: replaying the same event from a terminal/duplicate state is a no-op, not a double-effect.

### 5. Verify the code enforces it
- **Illegal transitions blocked?** Transition code checks current state before writing (e.g. `UPDATE … WHERE id=? AND status=?`), not a blind `SET status`.
- **Concurrency:** multi-pod flows use `FOR UPDATE SKIP LOCKED` and/or `setIfAbsent` lock (framework-core), or optimistic `@Version` — otherwise two pods can both transition.
- **Idempotency & stale events:** out-of-order/duplicate events (e.g. client timestamp older than stored) are rejected or no-op (the favorite "stale request" rule).
- **Timeouts/stuck states:** is there recovery for an instance stuck in a non-terminal state (e.g. PROCESSING after a crash)? cron/cleanup? (`steering/schedule-jobs-maintenance.md`)
- **Retry bounds:** retries capped; no infinite requeue.

### 6. Diagram + report
- Render a Mermaid `stateDiagram-v2` (states + labeled transitions + guards).
- Report: the transition table, invariants, and any **gap** (missing guard,
  possible race, unreachable/stuck state, illegal transition the code allows).

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> PROCESSING: poll (locked)
    PROCESSING --> SUCCESS: handler ok
    PROCESSING --> PENDING: retryable (attempts<max)
    PROCESSING --> FAILURE: failure / attempts>=max
    SUCCESS --> [*]
    FAILURE --> [*]
```

## Guardrails & lessons

- **Enumerate the forbidden set.** The value of the table is the transitions it *excludes* — audit the code for any path that performs an excluded one.
- **Guard the write.** Prefer conditional `UPDATE … WHERE status = <expected>` (compare-and-set) over read-then-write.
- **Multi-pod is the default here.** Any status change without a lock/version is a race until proven otherwise (`BACKEND-BUGS-PROTECTION.md`).
- **Terminal is terminal.** Reopening a terminal state usually means a new instance, not a back-transition.
- If cron/interval or task states change, update `trueapp_all_schudule_jobs.md` (`steering/schedule-jobs-maintenance.md`).

## Definition of Done

- [ ] States enumerated (initial + terminal); backed by enum/constants.
- [ ] Transition table complete; forbidden transitions implied.
- [ ] Invariants listed (terminal absorbing, single-writer, idempotent, bounded retries).
- [ ] Code verified to enforce guards + concurrency; gaps flagged.
- [ ] `stateDiagram-v2` rendered; report delivered.

## Quick reference

- Task model: `steering/framework-core-usage.md` (TaskPollingService/TaskHandler/TaskResult).
- Concurrency rules: `BACKEND-BUGS-PROTECTION.md`.
- Schedule/cron docs: `steering/schedule-jobs-maintenance.md`.
