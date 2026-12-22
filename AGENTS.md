# AGENTS.md

Operating rules for this repository: **AI Agent Workflows for Software Development**.

Full context, constraints, and the phase map live in [`.agents/AGENTS.md`](.agents/AGENTS.md). Role selection is [`.agents/roles/ROUTER.md`](.agents/roles/ROUTER.md). Defaults are [`.agents/config/agent-workflow.config.yaml`](.agents/config/agent-workflow.config.yaml).

## On every task

1. If the user did not paste [`.agents/PROMPT.md`](.agents/PROMPT.md), apply [`skills/LEAD-AGENT-PROMPT-BOOTSTRAP.md`](skills/LEAD-AGENT-PROMPT-BOOTSTRAP.md) and do not ask them to paste it.
2. Route to **one** primary role. Announce role, space, skills, and risk before acting.
3. Load the matching pillar or role skill. Do not blend several roles into one voice.
4. Run the 8-step workflow: Receive, Triage, Prepare, Execute, Verify, Deliver, Track, Cleanup.
5. On a real deliverable, load `skills/ai-slop-prevention/ai-slop-prevention/SKILL.md`.
6. High risk stops for a human via `.agents/tasks/inbox.md`.

## Pillar skills

| When the task is about | Load |
| --- | --- |
| Producing, editing, or reviewing a deliverable | `skills/ai-slop-prevention/ai-slop-prevention/SKILL.md` |
| A lazy or unchecked draft | `skills/ai-slop-prevention/slop-audit/SKILL.md` |
| High cost of being wrong | `skills/ai-slop-prevention/quorum-review/SKILL.md` |
| Surprising facts, anomalies, or innovation while working | `skills/discovery-driven-innovation/SKILL.md` |
| A BRD, PRD, FSD, or feature spec | `skills/specs-driven-development/SKILL.md` |
| Who should do the work | `.agents/roles/ROUTER.md` and `.agents/roles/directory.yaml` |
| Load, stress, or a JMeter plan | `skills/load-testing/README.md` |
| Naming an API, job, table operation, or method | `skills/canonical-keyword-vocabulary/SKILL.md` |

## Do not

- Invent integration URLs, error codes, change-request numbers, or people's names.
- Lower a quality gate to meet a deadline.
- Write secrets, credentials, or personal data into prompts, logs, or scratchpads.
- Treat a missing product repo, steering file, or feature folder as present. Stop and say what is missing.
- Enable long-term memory without explicit consent.
