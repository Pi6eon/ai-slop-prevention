# Skill registry

Canonical playbooks live in `skills/`. This file only indexes them.

## Pillars

| Pillar | Path |
| --- | --- |
| AI slop prevention | `skills/ai-slop-prevention/` |
| Discovery-driven innovation | `skills/discovery-driven-innovation/SKILL.md` |
| Specs-driven development | `skills/specs-driven-development/SKILL.md` |
| Load-testing plan suites | `skills/load-testing/` |
| Canonical keyword vocabulary | `skills/canonical-keyword-vocabulary/SKILL.md` |

## Role playbooks

| Prefix | Consumer roles | Catalog |
| --- | --- | --- |
| `ARCHITECT-` | Principal Architect, Enterprise/Solutions Architect, Systems Engineer | `skills/README.md` § ARCHITECT |
| `BACKEND-` | Principal Engineer, Staff Engineer, Solutions Architect | § BACKEND |
| `FRONTEND-` | Principal Designer, Principal Engineer | § FRONTEND |
| `DEVOPS-` | Principal SRE, Cloud/Infra, Build/Release | § DEVOPS. Load tests are under `skills/load-testing/` |
| `SECURITY-` | Principal Security Engineer | § SECURITY |
| `QA-` | Principal SDET/Test Architect | § QA |
| `SUPPORT-` | Principal Technical Writer, Enterprise Architect | § SUPPORT |
| `LEAD-` | Principal TPM, Principal PM, Distinguished Engineer | § LEAD |

**Bootstrap** when `PROMPT.md` was not pasted: `skills/LEAD-AGENT-PROMPT-BOOTSTRAP.md`.

**Evals:** when a skill fails in the wild, add a case under `evals/` and link it here.
