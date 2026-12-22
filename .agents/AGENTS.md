# AGENTS.md — AI Agent Workflows for Software Development

> Project context for multi-agent co-working. A session starts at the repository
> [`AGENTS.md`](../AGENTS.md), then here, then a role, a space, and a skill.

## What this workspace is

This repository holds the **workflow**: orchestration under `.agents/`, and the six pillars under `skills/`.

| Path | Owns |
| --- | --- |
| `skills/ai-slop-prevention/` | Eager, diligent, recommender behavior, plus audit and quorum review |
| `skills/discovery-driven-innovation/` | Observe, verify, and only then propose an innovation |
| `skills/specs-driven-development/` | BRD / PRD / FSD and the link into `ARCHITECT-SPEC-*` |
| `skills/{ROLE}-*.md` | Role playbooks. What a specialist does |
| `skills/load-testing/` | Load-test plan, JMeter functions, upload mocks |
| `skills/canonical-keyword-vocabulary/` | Naming grammar for APIs, jobs, and data operations |
| `.agents/` | Routing, config, task ledger, spaces, evals |

It does **not** contain application source or per-feature phase folders. Role playbooks often name a TrueApp CommonBE reference layout (`trueapp-developments/`, `features/{squad}/{feature}/`, `steering/`). Those paths are the reference, not files in this repo. If the task is about another product, use that product's tree. If a cited file is missing, stop and report it.

## Goals

- Make agent work predictable: Task → Triage → Prepare → Execute → Quality gate → Deliver → Track → Cleanup.
- Prefer one specialist worker per duty. Escalate high-risk work to a human.
- Never invent integration URLs, error codes, or ownership.

## Constraints

- Do not hardcode people's names. Use the ownership skill or ask.
- Do not lower quality-gate standards to meet a deadline.
- Do not write secrets, personal data, or credentials into prompts, logs, or scratchpads.
- Do not guess API gateway or downstream URLs. Read code and steering in the target repo, or mark the fact open.
- Do not enable long-term memory without explicit user consent.
- Do not treat duplicate drafts as extra skills. Each pillar has one canonical entry. See `skills/README.md`.

## How to start a task

0. **Auto-scaffold** — if the user did not paste `.agents/PROMPT.md`, apply `skills/LEAD-AGENT-PROMPT-BOOTSTRAP.md`. Do not ask them to paste it.
1. **Receive** — turn the ask into a task (`tasks/_template.md`).
2. **Route** — one role via `roles/ROUTER.md`.
3. **Enter space** — `spaces/{phase}/`.
4. **Load skill** — the pillar skill, the role playbook, or both when the router says so.
5. **Slop check** — on a real deliverable, load `skills/ai-slop-prevention/ai-slop-prevention/SKILL.md`.
6. **Run the 8-step workflow** — `workflows/8-step-workflow.md` plus `config/agent-workflow.config.yaml`.
7. **Gate** — fail closed. Retry with a reason, at most `gate.max_tries`.
8. **Deliver and checkpoint** — artifacts and a resume manifest, then cleanup.

## Role to phase

| Phase space | Primary roles | Skills |
| --- | --- | --- |
| `think` | Distinguished Engineer, Distinguished Scientist | `LEAD-*`, `ARCHITECT-SYSTEM-OVERVIEW`, discovery when a surprise appears |
| `design` | Principal Architect, Enterprise/Solutions Architect, Principal Designer, Principal UX Researcher | `specs-driven-development`, `ARCHITECT-SPEC-*`, `ARCHITECT-*-ANALYSIS` |
| `analyze` | Principal Data Scientist, Principal ML Engineer, Principal Systems Engineer | Workflow and state-machine analysis, tuning playbooks, keyword vocabulary when naming data |
| `plan` | Principal Product Manager, Principal Technical Program Manager | `LEAD-PHASE-PIPELINE`, `LEAD-TASK-STEPPER`, `LEAD-SQUAD-*` |
| `develop` | Staff Engineer, Principal Engineer, Principal Solutions Architect | `BACKEND-DEVELOPMENT`, `FRONTEND-API-CONTRACT` |
| `test` | Principal SDET/Test Architect, Principal Security Engineer | `QA-*`, `SECURITY-REVIEW`, `BACKEND-CODE-REVIEW` |
| `deliver` | Principal SRE, Principal Cloud/Infra Architect, Principal Build/Release, Principal Technical Writer | `DEVOPS-*`, `load-testing/`, `SUPPORT-*` |

Agent cards: `roles/directory.yaml`. Selection rules: `roles/ROUTER.md`.

## Shared resources

1. Task ledger and inbox → `tasks/`
2. Checkpoint / resume → `runs/` (ephemeral; gitignored except the README)
3. Artifact store → `artifacts/`
4. Skill and tool registry → `registries/` and `skills/`
5. Shared knowledge → `knowledge/`

## Config

Single source of defaults: `config/agent-workflow.config.yaml`. Change it like code: a reason, a review, and an eval note.
