# Skills catalog

Playbooks for [AI Agent Workflows for Software Development](../README.md). Agents route in `.agents/`, then execute a skill from this folder. Do not copy playbook text into `.agents/`. Link it.

This repository does not contain application source, `.kiro/steering/`, or `features/`. Several role playbooks name a TrueApp CommonBE reference system. Follow the procedure, and stop when a path, error code, or repo is not in the workspace you are actually changing.

## Pillars

| Pillar | Path |
| --- | --- |
| AI slop prevention | [`ai-slop-prevention/`](ai-slop-prevention/README.md) — eager, diligent, recommender. Audit with `slop-audit`. High cost of being wrong uses `quorum-review`. |
| Discovery-driven innovation | [`discovery-driven-innovation/SKILL.md`](discovery-driven-innovation/SKILL.md) — notice a surprise, verify it, then decide whether it is an innovation. The main task finishes first. |
| Specs-driven development | [`specs-driven-development/SKILL.md`](specs-driven-development/SKILL.md) — small BRD/PRD/FSD, or a strict BDD `spec.md` via the `ARCHITECT-SPEC-*` playbooks. |
| Suitable roles | [`.agents/roles/ROUTER.md`](../.agents/roles/ROUTER.md) plus the `{ROLE}-*.md` files below. |
| Load-testing plan suites | [`load-testing/`](load-testing/README.md) |
| Canonical keyword vocabulary | [`canonical-keyword-vocabulary/SKILL.md`](canonical-keyword-vocabulary/SKILL.md) — naming grammar NAM-001 to NAM-017 for APIs, jobs, and data operations. |

## Naming convention for role playbooks

`{ROLE}-{DESCRIPTIVE-NAME}.md` at the `skills/` root so companion links stay in one directory. The role prefix is the primary owner. Many skills are useful across roles.

| Prefix | Role |
| --- | --- |
| `ARCHITECT-` | Spec-driven design, analysis, standards |
| `BACKEND-` | Implementation, review, defensive coding, performance |
| `FRONTEND-` | App-to-BFF contract |
| `DEVOPS-` | Source, build, deploy, observability, incidents |
| `SECURITY-` | Auth, secrets, crypto, personal data, exposure |
| `QA-` | Test planning, bug-ticket review |
| `SUPPORT-` | Service desk / service catalogue |
| `LEAD-` | Planning, ownership, phase pipeline, agent bootstrap |

Load-test and JMeter playbooks live under `load-testing/` and keep their role prefixes in the filename.

## Delivery lifecycle

```text
SYNC ───▶ DESIGN (SDD) ───▶ BUILD ───▶ REVIEW ───────▶ SHIP ───▶ OPERATE
DEVOPS-   ARCHITECT-SPEC-*   BACKEND-   BACKEND-CODE-    DEVOPS-   DEVOPS-
CODECOMMIT ARCHITECT-*-      DEVELOPMENT REVIEW          DEPLOYMENT OBSERVABILITY
-SYNC      ANALYSIS                     SECURITY-REVIEW   load-testing/
                                         QA-TEST-REVIEW    DEVOPS-INCIDENT-
                                                           INVESTIGATION
```

Cross-cutting: `FRONTEND-API-CONTRACT`, `BACKEND-BUGS-PROTECTION`, the three tuning playbooks, `QA-BUG-REVIEW`, `SUPPORT-SERVICE-CATALOGUE`. Plan any stage with `LEAD-TASK-STEPPER`. On a real deliverable, also apply `ai-slop-prevention/`.

`LEAD-PHASE-PIPELINE.md` is the Phase 3 build → Phase 4 review → Phase 5 deploy map. Phase folders (`phase3/` through `phase5B/`) belong in the target product repo, not in this one.

## Catalog by role

### ARCHITECT

| Skill | What it does |
| --- | --- |
| [`ARCHITECT-SPEC-DRIVEN-DEVELOPMENT.md`](ARCHITECT-SPEC-DRIVEN-DEVELOPMENT.md) | Turn raw requirements into a strict BDD `spec.md`. |
| [`ARCHITECT-SPEC-CREATE.md`](ARCHITECT-SPEC-CREATE.md) | Create a feature's design deliverables. |
| [`ARCHITECT-SPEC-UPDATE.md`](ARCHITECT-SPEC-UPDATE.md) | Update existing deliverables with a change log. |
| [`ARCHITECT-API-SPEC-TEMPLATE.md`](ARCHITECT-API-SPEC-TEMPLATE.md) | Per-API specification template. |
| [`ARCHITECT-WORKFLOW-ANALYSIS.md`](ARCHITECT-WORKFLOW-ANALYSIS.md) | End-to-end journey as a sequence. |
| [`ARCHITECT-STATE-MACHINE-ANALYSIS.md`](ARCHITECT-STATE-MACHINE-ANALYSIS.md) | Status-driven flows, guards, multi-instance safety. |
| [`ARCHITECT-DESIGN-ANALYSIS-EXAMPLE.md`](ARCHITECT-DESIGN-ANALYSIS-EXAMPLE.md) | Worked analysis. The depth bar, not a template to copy verbatim. |
| [`ARCHITECT-STORY-CARDS-EXAMPLE.md`](ARCHITECT-STORY-CARDS-EXAMPLE.md) | Worked story cards. The card bar. |
| [`ARCHITECT-SYSTEM-OVERVIEW.md`](ARCHITECT-SYSTEM-OVERVIEW.md) | System orientation: services, request flow, data stores, environments. |
| [`ARCHITECT-ERROR-CODE-STANDARD.md`](ARCHITECT-ERROR-CODE-STANDARD.md) | Reference error-code ranges. Do not invent codes for another product. |
| [`ARCHITECT-DESIGN-ALIGNMENT.md`](ARCHITECT-DESIGN-ALIGNMENT.md) | Phase 4: shipped code versus design. |

### BACKEND

| Skill | What it does |
| --- | --- |
| [`BACKEND-DEVELOPMENT.md`](BACKEND-DEVELOPMENT.md) | Turn deliverables into working, tested code. |
| [`BACKEND-WORKFLOW.md`](BACKEND-WORKFLOW.md) | Backend workflow companion to development. |
| [`BACKEND-CODE-REVIEW.md`](BACKEND-CODE-REVIEW.md) | Review a change for correctness, fit, tests, and risk. |
| [`BACKEND-BUGS-PROTECTION.md`](BACKEND-BUGS-PROTECTION.md) | Defensive patterns and regression tests. |
| [`BACKEND-APPLICATION-TUNING.md`](BACKEND-APPLICATION-TUNING.md) | App and runtime tuning. |
| [`BACKEND-DATABASE-TUNING.md`](BACKEND-DATABASE-TUNING.md) | Database performance. |
| [`BACKEND-CACHE-TUNING.md`](BACKEND-CACHE-TUNING.md) | Cache keys, TTL, stampede. |

JMeter scripting is under [`load-testing/`](load-testing/README.md).

### FRONTEND

| Skill | What it does |
| --- | --- |
| [`FRONTEND-API-CONTRACT.md`](FRONTEND-API-CONTRACT.md) | App-to-BFF contract: headers, envelope, errors, versioning. |

### DEVOPS

| Skill | What it does |
| --- | --- |
| [`DEVOPS-CODECOMMIT-SYNC.md`](DEVOPS-CODECOMMIT-SYNC.md) | Clone or refresh source repos. |
| [`DEVOPS-RELEASE-PREP.md`](DEVOPS-RELEASE-PREP.md) | Release-prep artifacts and a quality-gate re-check. |
| [`DEVOPS-DEPLOYMENT.md`](DEVOPS-DEPLOYMENT.md) | Build, image, deploy, rollback. |
| [`DEVOPS-OBSERVABILITY.md`](DEVOPS-OBSERVABILITY.md) | Logs, metrics, traces, debugging. |
| [`load-testing/DEVOPS-LOADTEST.md`](load-testing/DEVOPS-LOADTEST.md) | Load and stress test plan. |
| [`DEVOPS-INCIDENT-INVESTIGATION.md`](DEVOPS-INCIDENT-INVESTIGATION.md) | Triage, isolate, root cause, mitigate. |

### SECURITY

| Skill | What it does |
| --- | --- |
| [`SECURITY-REVIEW.md`](SECURITY-REVIEW.md) | Auth, secrets, crypto, injection, personal data, exposure. |

### QA

| Skill | What it does |
| --- | --- |
| [`QA-TEST-REVIEW.md`](QA-TEST-REVIEW.md) | Spec or design into a test plan and high-level cases. |
| [`QA-BUG-REVIEW.md`](QA-BUG-REVIEW.md) | Bug ticket completeness, tests, effort, preliminary cause. |

### SUPPORT

| Skill | What it does |
| --- | --- |
| [`SUPPORT-SERVICE-CATALOGUE.md`](SUPPORT-SERVICE-CATALOGUE.md) | Symptom, owner, workaround. |

### LEAD

| Skill | What it does |
| --- | --- |
| [`LEAD-AGENT-PROMPT-BOOTSTRAP.md`](LEAD-AGENT-PROMPT-BOOTSTRAP.md) | Apply `.agents/PROMPT.md` when the user did not paste it. |
| [`LEAD-PHASE-PIPELINE.md`](LEAD-PHASE-PIPELINE.md) | Phase 3 → 4 → 5 hand-off, outputs, and gates. |
| [`LEAD-TASK-STEPPER.md`](LEAD-TASK-STEPPER.md) | Ordered, checkable steps. |
| [`LEAD-WORKING-HOURS-CALC.md`](LEAD-WORKING-HOURS-CALC.md) | Working time between two timestamps. |
| [`LEAD-SQUAD-OWNERSHIP.md`](LEAD-SQUAD-OWNERSHIP.md) | Ownership, RACI, escalation, gates. |
| [`LEAD-SQUAD-UNIVERSE-MAP.md`](LEAD-SQUAD-UNIVERSE-MAP.md) | Program and squad map for the reference system. |

## Quick start by role

- **New:** `ARCHITECT-SYSTEM-OVERVIEW`, `LEAD-SQUAD-OWNERSHIP`, `LEAD-SQUAD-UNIVERSE-MAP`, `ARCHITECT-ERROR-CODE-STANDARD`, `LEAD-PHASE-PIPELINE`.
- **Full lifecycle:** `LEAD-PHASE-PIPELINE`.
- **Architect:** `specs-driven-development` → `ARCHITECT-SPEC-DRIVEN-DEVELOPMENT` → `ARCHITECT-SPEC-CREATE` or `ARCHITECT-SPEC-UPDATE`. Phase 4 uses `ARCHITECT-DESIGN-ALIGNMENT`.
- **Backend:** `BACKEND-DEVELOPMENT` → `BACKEND-CODE-REVIEW` and `BACKEND-BUGS-PROTECTION`. Tune with the three tuning playbooks, then `load-testing/`.
- **Frontend:** `FRONTEND-API-CONTRACT`, then `BACKEND-CODE-REVIEW` for the contract.
- **DevOps:** `DEVOPS-CODECOMMIT-SYNC` → `DEVOPS-RELEASE-PREP` → `DEVOPS-DEPLOYMENT` → `DEVOPS-OBSERVABILITY` → `load-testing/DEVOPS-LOADTEST.md`. Incidents: `DEVOPS-INCIDENT-INVESTIGATION`.
- **Security:** `SECURITY-REVIEW` before a production-like environment.
- **QA:** `QA-TEST-REVIEW` and `QA-BUG-REVIEW`.
- **Support:** `SUPPORT-SERVICE-CATALOGUE`.
- **Lead:** `LEAD-AGENT-PROMPT-BOOTSTRAP`, `LEAD-PHASE-PIPELINE`, `LEAD-TASK-STEPPER`.
- **Naming data or APIs:** `canonical-keyword-vocabulary/SKILL.md`.
- **Any deliverable:** `ai-slop-prevention/`. While working, `discovery-driven-innovation/` if something surprising shows up. Do not let discovery replace the requested task.

## Add a skill

1. If it is a new pillar, give it a directory with `SKILL.md` and a row in the pillar table.
2. If it is a role procedure, name it `{ROLE}-{DESCRIPTIVE-NAME}.md` in this directory.
3. Keep it a workflow (when to use, steps, verification), not a second copy of product conventions.
4. Add a catalog row and a companion link from the skills it hands off to.
