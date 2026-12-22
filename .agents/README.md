# `.agents` — AI Agent Workflows co-working space

Co-working hub for Grok (and other agents) on **b6s-developments**. Built
from the AI Agent Workflows Handbook: predictable tasks, quality gates, tracing,
and specialist roles — not one mega-prompt.

## Layout

```
.agents/
├── AGENTS.md                 # Project context (start here)
├── README.md                 # This file
├── config/
│   └── agent-workflow.config.yaml
├── roles/
│   ├── ROUTER.md             # How Grok picks a role
│   ├── directory.yaml        # Agent cards (A2A-style)
│   └── personas.md           # Compact persona playbooks
├── workflows/
│   ├── 8-step-workflow.md
│   ├── phase-map.md          # Map to skills/ AI-SDLC phases
│   └── handoff-protocol.md
├── knowledge/                # Shared knowledge + handbook digests
├── registries/               # Skills, tools, policies
├── tasks/                    # Task ledger + HITL inbox
├── runs/                     # Checkpoints / resume manifests (ephemeral)
├── artifacts/                # Versioned outputs (ephemeral by default)
├── scratchpad/               # Shared blackboard (ephemeral)
├── evals/                    # Failure cases → regression set
└── spaces/{think,design,analyze,plan,develop,test,deliver}/
```

## Quick start

**Default:** just ask — agents auto-scaffold `.agents/PROMPT.md` via
`skills/LEAD-AGENT-PROMPT-BOOTSTRAP.md` (+ Cursor skill/rule) when you omit it.

**Optional explicit paste** (from `PROMPT.md`):

```text
Read .agents/AGENTS.md and .agents/roles/ROUTER.md.
Route me to the best principal/distinguished role for this ask,
enter the matching .agents/spaces/<phase>/, load the linked skills/,
and run the 8-step agent workflow with .agents/config/agent-workflow.config.yaml.

Ask:
<paste your prompt>
```

## Relationship to `skills/`

| Layer | Responsibility |
|-------|----------------|
| `.agents/` | Orchestration, role routing, config, task state, co-working spaces |
| `skills/` | Domain playbooks (what a Backend / Architect / DevOps worker *does*) |

Agents **route in `.agents`**, then **execute via `skills/`**. Do not duplicate
playbook content here — link it.

## Production checklist (short)

See digests under `knowledge/handbooks/`. Before trusting an agent path in prod:

- [ ] Task id + priority + risk
- [ ] High-risk → human approval
- [ ] Quality gate before user-facing output
- [ ] Timeout + bounded retry per worker
- [ ] Trace fields filled; PII redacted
- [ ] Cleanup after finish
