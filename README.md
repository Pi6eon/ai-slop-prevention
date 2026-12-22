# AI Agent Workflows for Software Development

A co-working system for agents that design, build, review, test, and ship software. Work goes to one specialist role, through an 8-step workflow, and through a quality gate before it is called done.

## Pillars

| Pillar | Start here |
| --- | --- |
| AI slop prevention | [`skills/ai-slop-prevention/`](skills/ai-slop-prevention/README.md) |
| Discovery-driven innovation | [`skills/discovery-driven-innovation/`](skills/discovery-driven-innovation/SKILL.md) |
| Specs-driven development | [`skills/specs-driven-development/`](skills/specs-driven-development/SKILL.md) |
| Suitable roles for software development | [`.agents/roles/`](.agents/roles/ROUTER.md) and the `{ROLE}-*.md` playbooks in [`skills/`](skills/README.md) |
| Load-testing plan suites | [`skills/load-testing/`](skills/load-testing/README.md) |
| Canonical keyword vocabulary for data design | [`skills/canonical-keyword-vocabulary/SKILL.md`](skills/canonical-keyword-vocabulary/SKILL.md) |

## How an agent starts

1. Read [`AGENTS.md`](AGENTS.md), then [`.agents/AGENTS.md`](.agents/AGENTS.md) if the task is real work.
2. Pick one role with [`.agents/roles/ROUTER.md`](.agents/roles/ROUTER.md).
3. Enter the matching [`.agents/spaces/`](.agents/spaces/think/README.md) phase.
4. Load the pillar skill or the role playbook named by the router.
5. Run [`.agents/workflows/8-step-workflow.md`](.agents/workflows/8-step-workflow.md) with [`.agents/config/agent-workflow.config.yaml`](.agents/config/agent-workflow.config.yaml).

On any real deliverable, also load [`skills/ai-slop-prevention/ai-slop-prevention/SKILL.md`](skills/ai-slop-prevention/ai-slop-prevention/SKILL.md). High cost of being wrong uses [`quorum-review`](skills/ai-slop-prevention/quorum-review/SKILL.md).

## What this repository contains

This repository is the workflow, the roles, and the skills. It does not contain application source, steering docs, or per-feature phase folders.

The `{ROLE}-*.md` playbooks were written against a TrueApp CommonBE reference system. Treat them as the procedure. When you apply one in another product, substitute that product's repos, environments, and error-code standard. Do not invent paths, codes, or owners to fill the gap.

## Layout

```text
AGENTS.md                         entry rules
.agents/                          orchestration: roles, spaces, config, tasks
skills/ai-slop-prevention/        eager, diligent, recommender
skills/discovery-driven-innovation/
skills/specs-driven-development/  BRD / PRD / FSD plus the architect spec playbooks
skills/load-testing/              load-test plan, JMeter functions, upload mocks
skills/canonical-keyword-vocabulary/
skills/{ROLE}-*.md                role playbooks (architect, backend, devops, qa, …)
```
