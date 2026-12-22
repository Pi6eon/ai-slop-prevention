# Handoff protocol

Standard packet when passing work between agents, or agent → human.

## Packet template

```markdown
## Handoff
- task_id:
- from_role:
- to_role_or_human:
- space:
- risk: low|medium|high
- goal:
- done:
- remaining:
- blockers:
- assumptions:
- next_action:   # exact, single next step
- artifacts:     # paths under artifacts/ or the feature folder
- skills_used:
- config_version: 1.0.0
- needs_approval: true|false
```

## Rules

1. One **next_action** only — the receiver should not re-triage from scratch.
2. High-risk handoffs go through `tasks/inbox.md` before execution continues.
3. Side effects already taken (emails, tickets, deploys) must be listed with
   idempotency keys in the resume manifest (`runs/<task_id>/`).
4. Never hand off raw secrets; point to secret manager / env names only.
