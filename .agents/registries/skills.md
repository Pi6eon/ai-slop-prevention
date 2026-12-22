# Skill registry

Canonical playbooks live in `skills/` (role-prefixed). This registry only
**indexes** them for agents — do not fork content here.

| Prefix | Consumer roles (`.agents`) | Catalog |
|--------|----------------------------|---------|
| `ARCHITECT-` | Principal Architect, Enterprise/Solutions Architect, Systems Engineer | `skills/README.md` § ARCHITECT |
| `BACKEND-` | Principal Engineer, Staff Engineer, Solutions Architect | § BACKEND |
| `FRONTEND-` | Principal Designer, Principal Engineer | § FRONTEND |
| `DEVOPS-` | Principal SRE, Cloud/Infra, Build/Release | § DEVOPS |
| `SECURITY-` | Principal Security Engineer | § SECURITY |
| `QA-` | Principal SDET/Test Architect | § QA |
| `SUPPORT-` | Principal Technical Writer, Enterprise Architect | § SUPPORT |
| `LEAD-` | Principal TPM, Principal PM, Distinguished Engineer | § LEAD |

**Bootstrap (always first if PROMPT omitted):**
`skills/LEAD-AGENT-PROMPT-BOOTSTRAP.md` ·
`.cursor/skills/b6s-agent-prompt-bootstrap/SKILL.md` ·
`.cursor/rules/b6s-agents-prompt-bootstrap.mdc`

API-level micro-skills under `skills/b6ss/**` are **endpoint cards** for
analysis/implementation — load when the task names a controller/API.

**Evals:** when a skill fails in the wild, add a case under `evals/` and link it
here in a future revision.
