# Digest — AI Agent Workflows Handbook

**Core idea:** The agent need not be the smartest piece — the surrounding system
must be **predictable**: clear tasks, gates, traces, and exits on failure.

## Core components (map → this repo)

| Component | Here |
|-----------|------|
| Task | `tasks/` + template |
| Risk flag | triage in ROUTER + config |
| Preparation | role + space + skill load |
| Input validation | prepare.preflight |
| Worker | one role / one duty |
| Pipeline / DAG | `workflows/` + `spaces/` |
| Quality gate | gate.* in config; phase gates in skills |
| Timeout / deadline | worker.timeout_sec, timing.* |
| Backpressure | queue_overflow, rate_limit_ratio |
| Orchestrator | ROUTER + Staff Engineer persona |
| Handoff / checkpoint | `workflows/handoff-protocol.md`, `runs/` |
| Error handling | retry / fallback / escalate |
| Cleanup | cleanup.on_finish |
| Prompt / playbook | `skills/` + `roles/personas.md` |
| Evals | `evals/` |
| Memory | off by default (opt-in) |
| Policy / audit | `registries/policies.md`, tracing fields |

## Coder build order (follow)

1. Task schema + 1 agent + 1 quality gate  
2. Tracing from day one  
3. Risk paths: timeout, bounded retry, fallback, human  
4. Split workers when one agent mixes duties  
5. Eval set from past failures  
6. Memory / personalization last + consent  

## Production checklist

- [ ] Task id + priority  
- [ ] High risk → human  
- [ ] Quality gate before deliver  
- [ ] Timeout + bounded retry  
- [ ] Fallback for model/tool failure  
- [ ] Trace with token cost  
- [ ] Cleanup temps  
- [ ] Eval set from failures  
- [ ] Audit log retention  

Full narrative + pseudocode: `workflows/8-step-workflow.md`.
