# AGENTS.md — b6s-developments

> Project context file for multi-agent co-working. Every Grok / Cursor / Kiro
> session that works this monorepo-of-repos **starts here**, then routes to a
> role, a space, and a skill.

## What this workspace is

`b6s-developments/` is the **local working set** for b6s CommonBE and
related services: cloned `b6s-*` CodeCommit repos, reusable `skills/`
playbooks, feature phase folders under `features/`, and this `.agents/`
co-working space for AI Agent Workflows.

**Do not treat cloned `b6s-*/` trees as the source of process docs** — they
are product code. Process, prompts, and agent state live in:

| Path | Owns |
|------|------|
| `skills/` | Role-leading playbooks (ARCHITECT / BACKEND / DEVOPS / …) |
| `.agents/` | Orchestration, roles, config, task ledger, spaces, evals |
| `features/` | Per-feature AI-SDLC phase outputs (phase3 → phase5B) |

## Goals

- Make agent work **predictable**: clear Task → Triage → Prepare → Execute →
  Quality gate → Deliver → Track → Cleanup.
- Prefer **one specialist worker per duty**; escalate high-risk work to a human.
- Never invent southbound paths, error codes, or ownership — use code + skills.

## Constraints ("do not")

- Do **not** hardcode people's names (see squad ownership skill).
- Do **not** lower quality-gate standards to meet a deadline.
- Do **not** write secrets, PII, or credentials into prompts, logs, or scratchpads.
- Do **not** guess APIGW / southbound URLs — read code and steering.
- Do **not** commit cloned `b6s-*/` repos into this parent folder's git.
- Do **not** enable long-term memory without explicit user consent.

## How Grok should start every prompt task

0. **Auto-scaffold PROMPT** — if the user did **not** paste `.agents/PROMPT.md`
   (or its short form), apply it automatically per
   `skills/LEAD-AGENT-PROMPT-BOOTSTRAP.md` (also
   `.cursor/skills/b6s-agent-prompt-bootstrap/` + always-on rule). Do not nag
   them to re-paste.
1. **Receive** — turn the raw ask into a Task (`tasks/_template.md`).
2. **Route** — pick the best role via `roles/ROUTER.md` (phase × risk × domain).
3. **Enter space** — work inside the matching `spaces/{phase}/`.
4. **Load skill** — open the linked skill(s) under `skills/`.
5. **Run 8-step workflow** — `workflows/8-step-workflow.md` + config.
6. **Gate** — fail closed; retry with reason ≤ `gate.max_tries`.
7. **Deliver + checkpoint** — write artifacts / resume manifest; cleanup.

## Role → phase map (quick)

| Phase space | Primary roles | Existing skills prefix |
|-------------|---------------|------------------------|
| `think` | Distinguished Engineer, Distinguished Scientist | LEAD-, ARCHITECT-SYSTEM-OVERVIEW |
| `design` | Principal Architect, Enterprise/Solutions Architect, Principal Designer, Principal UX Researcher | ARCHITECT-SPEC-*, ARCHITECT-*-ANALYSIS |
| `analyze` | Principal Data Scientist, Principal ML Engineer, Principal Systems Engineer | ARCHITECT-WORKFLOW/STATE-MACHINE, BACKEND-*-TUNING |
| `plan` | Principal Product Manager, Principal Technical Program Manager | LEAD-PHASE-PIPELINE, LEAD-TASK-STEPPER, LEAD-SQUAD-* |
| `develop` | Staff Engineer, Principal Engineer, Principal Solutions Architect | BACKEND-DEVELOPMENT, FRONTEND-API-CONTRACT |
| `test` | Principal SDET/Test Architect, Principal Security Engineer | QA-*, SECURITY-REVIEW, BACKEND-CODE-REVIEW |
| `deliver` | Principal SRE, Principal Cloud/Infra Architect, Principal Build/Release, Principal Technical Writer | DEVOPS-*, SUPPORT-* |

Full agent cards: `roles/directory.yaml`. Selection rules: `roles/ROUTER.md`.

## Minimum viable shared resources

1. Task ledger + event journal → `tasks/`
2. Checkpoint / resume → `runs/`
3. Artifact store → `artifacts/`
4. Skill + tool registry → `registries/` + `skills/`
5. Shared knowledge → `knowledge/` (+ curated skills docs)

## Config

Single source of defaults: `config/agent-workflow.config.yaml`.
Change config = treat like a code change (reason, review, eval).
