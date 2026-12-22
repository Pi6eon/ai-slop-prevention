# Digest — Centralized resources for multi-agent workflows

## Mapped to `.agents`

### 1. Shared knowledge
- Curated docs → `skills/` + `knowledge/`
- Decision log → `knowledge/decision-log.md`
- Project context → `AGENTS.md`
- Provenance → cite repo/skill paths in outputs

### 2. Skills & capabilities
- Skill registry → `registries/skills.md` → `skills/`
- Tool / MCP registry → `registries/tools.md`
- Prompt / persona library → `roles/personas.md`
- Agent directory → `roles/directory.yaml`
- Workflows / playbooks → `workflows/` + `skills/*`
- Evals per skill → `evals/`
- Policies / guardrails → `registries/policies.md`

### 3. Task state
- Task ledger / queue → `tasks/ledger.md`
- Run store → `runs/`
- Event journal → append sections in task files
- Artifacts → `artifacts/`, or the feature folder in the target repository
- Scratchpad / blackboard → `scratchpad/`
- HITL inbox → `tasks/inbox.md`

### 4. Resuming pending work
- Durable checkpoints → `runs/<task_id>/`
- Resume manifest → see `workflows/8-step-workflow.md`
- Side-effect ledger → part of resume manifest
- Version pinning → role + skill + config version
- Compensation → stop + escalate (prod side effects need human)

### 5. Cross-cutting
- Identity / least privilege → prepare.default_permission
- Observability → tracking.* fields
- Audit → retention.audit_days
- Config / routing → `config/` + `roles/ROUTER.md`
- Open standards mindset → MCP tools, A2A cards, OTel-style traces

## Minimum viable set (shipped)

1. Task ledger + journal → `tasks/`
2. Checkpoint / resume → `runs/`
3. Artifact store → `artifacts/`
4. Skill + tool registry → `registries/`
5. Shared knowledge → `knowledge/` + `skills/`
