# Workflow — 8 steps (framework-agnostic)

Canonical loop for every task in `.agents`. Config:
`config/agent-workflow.config.yaml`. Pseudocode mirrors the AI Agent Workflows
Handbook.

## Steps

1. **Receive** — `make_task(request)` → id, goal, deadline, priority. Ambiguous?
   Clarify now.
2. **Triage** — priority + risk flag. High risk → human approval (`tasks/inbox.md`).
3. **Prepare** — load role, space, skills, tools, permissions, budget. Missing →
   stop and report (no guessing).
4. **Execute** — one worker duty; parallelize only independent parts; per-worker
   timeout.
5. **Verify (quality gate)** — schema → rules → content → safety. Fail → return
   with reason; retry ≤ `gate.max_tries`.
6. **Deliver** — assemble; say what was done and what was not.
7. **Track** — every step: start/end, tokens, cost, gate, errors (redact PII).
8. **Cleanup & review** — clear scratch context; log failures into `evals/`.

## Pseudocode

```python
def run_workflow(request):
    task = make_task(request)
    task.priority, task.risk = triage(task)
    try:
        if task.risk == "high" and not human_approved(task):
            return escalate(task)
        ctx = prepare(task)  # role + space + skills
        if not ctx.ready:
            return report_missing(ctx)
        for attempt in range(MAX_TRIES):
            parts = run_workers(task, ctx, timeout=STEP_TIMEOUT)
            verdict = quality_gate(parts, task)
            trace(task, attempt, parts, verdict)
            if verdict.ok:
                return deliver(assemble(parts))
            task.feedback = verdict.reason
        return fallback_or_escalate(task)
    except Exception as err:
        return handle_incident(task, err)
    finally:
        cleanup(task)
```

## Risk path (always available)

| Event | Action |
|-------|--------|
| High-risk request | Flag + wait for human |
| Bad input | Reject / ask; never invent |
| Slow step | Timeout + status update |
| Overflow | Drop low priority first |
| Repeated agent fail | Reset context / switch model / escalate |
| Tool down | Fallback tool/model |
| Crash mid-run | Resume from last checkpoint in `runs/` |
| Severe incident | Stop actions, notify human, log, add eval |
| Gate fail under time pressure | Still do not ship; do not lower standard |

## Checkpoint

After each meaningful worker finish, write `runs/<task_id>/resume.md` with:
goal, done, remaining, blockers, assumptions, next action, artifact pointers,
version pins (role, skills, config).
