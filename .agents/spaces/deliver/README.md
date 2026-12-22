# Space — deliver

**Purpose:** Release prep, deploy, operate, document (Phase 5 / ops).

**Primary roles:** Principal SRE · Principal Build/Release Engineer · Principal Cloud/Infrastructure Architect · Principal Technical Writer

## Load

- `skills/DEVOPS-RELEASE-PREP.md`
- `skills/DEVOPS-DEPLOYMENT.md`
- `skills/DEVOPS-OBSERVABILITY.md`
- `skills/DEVOPS-INCIDENT-INVESTIGATION.md`
- `skills/load-testing/DEVOPS-LOADTEST.md`
- `skills/SUPPORT-SERVICE-CATALOGUE.md` for support-facing docs

## Outputs

- Runbooks and load-test evidence under `artifacts/` when the target repo has no feature folder
- In a product repo that uses the phase pipeline: `phase5/`, `phase5A/`, `phase5B/`

## Gate

Human approval for production / CAB. Never invent CR numbers. Rollback path required.
