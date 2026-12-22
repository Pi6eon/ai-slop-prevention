# `.agents` — co-working space

Orchestration for AI Agent Workflows for Software Development. Predictable tasks, quality gates, tracing, and specialist roles. Not one mega-prompt.

Domain playbooks live in [`../skills/`](../skills/README.md). This folder routes and tracks. It does not duplicate them.

## Layout

```text
.agents/
├── AGENTS.md                 # project context
├── PROMPT.md                 # starter the bootstrap skill applies
├── config/agent-workflow.config.yaml
├── roles/                    # suitable roles: router, cards, personas
├── workflows/                # 8-step, phase map, handoff
├── knowledge/
├── registries/
├── tasks/
├── runs/                     # ephemeral checkpoints
├── artifacts/
├── scratchpad/
├── evals/
└── spaces/{think,design,analyze,plan,develop,test,deliver}/
```

## Quick start

Ask normally. If `.agents/PROMPT.md` was not pasted, `skills/LEAD-AGENT-PROMPT-BOOTSTRAP.md` still applies it.

Optional explicit paste:

```text
Read .agents/AGENTS.md and .agents/roles/ROUTER.md.
Route me to the best role for this ask, enter the matching
.agents/spaces/<phase>/, load the linked skills/, and run the
8-step workflow with .agents/config/agent-workflow.config.yaml.

Ask:
<paste your prompt>
```

## Relationship to `skills/`

| Layer | Responsibility |
| --- | --- |
| `.agents/` | Orchestration, role routing, config, task state, spaces |
| `skills/` | The six pillars and the role playbooks |

## Before trusting a path

- Task id, priority, and risk are set.
- High risk has a human approval in `tasks/inbox.md`.
- A quality gate ran before user-facing output.
- Each worker has a timeout and a bounded retry.
- Trace fields are filled and personal data is redacted.
- Temporary files are cleaned up after finish.
