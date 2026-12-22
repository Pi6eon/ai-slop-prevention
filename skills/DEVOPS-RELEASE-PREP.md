# Skills — Release Preparation (Phase 5A + 5B)

> **Purpose:** Reusable skill that turns an approved feature into the **Phase 5
> deployment-preparation artifacts** — Pre-Production (5A, cloud only) and
> Production (5B, always) — and lands them in the feature's `phase5/`,
> `phase5A/`, and `phase5B/` folders. It enforces the **quality gate** from
> Phase 4, detects the deploy target, and drives the canonical `aidlc-deploy`
> skill that owns the exact MOP/HOTO/checklist formats. This is *preparation*;
> the actual EKS build/rollout/rollback is `DEVOPS-DEPLOYMENT.md`.
>
> **Companions:**
> - `LEAD-PHASE-PIPELINE.md` — where this sits (Phase 5) and what gates it.
> - `BACKEND-CODE-REVIEW.md` — produces `phase4/code-review-report.md`, the gate this re-reads.
> - `SECURITY-REVIEW.md` — must be PASS for sensitive changes before PREPROD/PROD.
> - `DEVOPS-DEPLOYMENT.md` — the environment ladder + real rollout/rollback this prepares.
> - `SUPPORT-SERVICE-CATALOGUE.md` — feeds the 5B Cross-Functional (x-func) sheet.
> - Canonical engine + formats: `.kiro/skills/aidlc-deploy` (CR types, MOP/HOTO templates, MA calendar, Confluence, x-func).
> - Conventions: `steering/aidlc-decisions-approval.md` (CAB), `steering/structure.md` (trueapp-config), `steering/tech.md` (CI/build).

## When to Use

- A feature has passed Phase 4 (`phase4/code-review-report.md` with a verdict) and
  you're the SA/DevOps preparing it for deployment.
- You need the readiness package: 5A (pre-prod MOP + checklist + ITSM + CSV) and/or
  5B (prod HOTO + MOP + checklist + x-func), plus the release-scope summary.

> ⚠️ **Blast radius.** PREPROD/PROD are shared, live systems; PROD is CAB-gated.
> This skill *prepares and gates*; it never deploys. Never generate a prod package
> for a feature with unresolved 🔴 Critical risks without explicit SA acknowledgement.

## Inputs

- `phase4/code-review-report.md` (verdict + 🔴 Critical count) — the gate.
- `phase3/PHASE3-VERIFIED-OUTPUT.md` §5 — the deploy-time prerequisites (registry rows,
  config/secret keys, DB migrations/seeds) that become MOP Pre-Activities.
- Repos (main branch) + `trueapp-config` for the target envs; design docs for HOTO.
- SA-supplied CR facts: CR no./title, deploy date/time, image tags, JIRA tickets
  (the release bundle), config changes, squad.

## Deploy target detection (first, always)

| Target | Service patterns | 5A Pre-Prod? |
|--------|------------------|:---:|
| **Cloud (AWS/EKS)** | `trueapp-commonbe-*`, `trueapp-line-*`, `trueapp-cms-*`, `trueapp-web-*`, `trueapp-lite-*` | ✅ required |
| **On-Premise** | `ESVAPI/*`, `MOPAPI/*`, `ddchpackage/*` | ❌ skip → 5B directly |

Mixed CR → 5A required for the cloud services, N/A for the on-prem ones. Record the
decision in `phase5/deploy-scope.md`.

## The Release-Prep Contract

### 0. Quality gate (re-check — do not trust that it was done)
For each JIRA ticket that maps to a feature with aidlc docs, open
`phase4/code-review-report.md` → read the **Verdict** and 🔴 Critical list.
- **Unresolved criticals** → warn and block; offer `fix` (→ `BACKEND-CODE-REVIEW.md`),
  `acknowledge` (SA records it as a known-issue in the HOTO), or `stop`.
- **Bug-fix tickets without aidlc docs** → gate skipped (nothing to check); note
  "N/A (no aidlc docs)" in the checklist.
- Security-sensitive change → confirm `SECURITY-REVIEW.md` is PASS.

### 1. Phase 5 shared scope → `phase5/deploy-scope.md`
One file both sub-phases read. Capture: deploy target (from detection), the
**release bundle** (JIRA tickets → feature-with-docs / bug-fix), services + image
tags, config changes (`trueapp-config`), squad → module, and the **quality-gate
summary** (per item: ✅ passed / ⚠️ acknowledged / N/A).

### 2. Phase 5A — Pre-Production (cloud only) → `phase5A/`
Run the canonical `aidlc-deploy` **Pre-Production flow** (it owns CR-type rules,
MA-calendar validation, MOP-type detection, and the Excel template). Land the
feature-scoped copies here:
- `checklist.md` — pre-prod readiness (Standard / Normal Minor; window + pre-approved ref).
- `mop.md` — Pre-Activities (from `phase3/PHASE3-VERIFIED-OUTPUT.md` §5) → Implementation → Go/No-Go → Rollback.
- `ITSM_CR{no}.txt` — copy-paste fields for ITSM registration.
- `DeploymentSummary_CR{no}.csv` — SharePoint tracking row.
Then SA self-deploys + runs sanity/regression (`DEVOPS-DEPLOYMENT.md`). **5A→5B gate:
regression validated on pre-prod.** On-prem features skip this whole step.

### 3. Phase 5B — Production (always) → `phase5B/`
Run the canonical `aidlc-deploy` **Production flow**. Land here:
- `checklist.md` — prod readiness (cloud vs on-prem variant; item #4 regression = Required for cloud / N/A on-prem).
- `hoto.md` — the **20-item HOTO** (auto-generate 1.1–1.6, 1.8–1.10, 1.12, 1.14, 1.16, 1.18; mark manual 1.7, 1.11, 1.15, 1.17, 1.19, 1.20; 1.13 → mop.md).
- `mop.md` — full production MOP (RFC readiness 15-item, Pre/Implementation/Rollback, SPOC).
- `x-func.md` — Cross-Functional Support (per error scenario; see `SUPPORT-SERVICE-CATALOGUE.md`).

### 4. Publish + sessions (SA, with Kiro assist)
- Publish `hoto.md` to the **squad's** Confluence HOTO folder (title `{deploy-date} {CR} {title}`).
- Prepare HOTO session (handover to AM), Internal CAB (readiness evidence: gate + manifest), CAB session (MOP + HOTO).

## Feature-scoped ⟷ CR-scoped

These `phase5A/`/`phase5B/` folders are the **feature's** readiness working set.
The canonical `aidlc-deploy` also writes the **CR-scoped** release bundle to
`.kiro/trueapp-documents-deployment/trueapp-documents-{preprod|prod}/{date}_{CR}_[TrueApp][{module}]_{title}/`.
Keep them consistent: a CR often bundles several features + bug fixes, so the CR
folder is the union; each feature folder is one contributor. Cross-link both ways.

## Guardrails & lessons

- **The gate is real.** Re-read `phase4/code-review-report.md` at *both* 5A and 5B —
  don't assume the earlier pass still holds. Acknowledgement is an SA decision, in writing.
- **Prerequisites first.** The top cause of "green in UAT, 500 in PROD" is a missing
  `common_service_endpoint` row / config key / seed row. Pull them from
  `phase3/PHASE3-VERIFIED-OUTPUT.md` §5 into the MOP **Pre-Activities** every time.
- **Every deploy step has a rollback step.** Backward-compatible migrations so a code
  rollback doesn't strand the schema; feature-flag off is the fastest mitigation.
- **Right variant.** Cloud = regression-on-preprod required; on-prem = N/A and no 5A.
- **Don't reinvent formats.** CR types, windows, MA calendar, MOP/HOTO layouts, and
  Confluence routing all live in `.kiro/skills/aidlc-deploy` — call it, don't restate it.
- **No secrets in artifacts.** Reference secret *keys*, never values; pull from Secrets Manager at deploy.

## Definition of Done

- [ ] Deploy target detected; `phase5/deploy-scope.md` written (bundle + gate summary).
- [ ] Quality gate re-checked against `phase4/code-review-report.md`; criticals resolved or acknowledged.
- [ ] Cloud: `phase5A/{checklist,mop,ITSM,CSV}` generated; regression validated before 5B. On-prem: 5A marked N/A.
- [ ] `phase5B/{checklist,hoto,mop,x-func}` generated; MOP Pre-Activities include every prerequisite.
- [ ] HOTO ready to publish to the squad Confluence space; CAB evidence assembled.
- [ ] Feature-scoped folders reconciled with the CR-scoped deployment package.

## Quick reference

| Task | Where |
|------|-------|
| CR types / windows / MA calendar / templates | `.kiro/skills/aidlc-deploy` |
| Gate source | `phase4/code-review-report.md` (`BACKEND-CODE-REVIEW.md`) |
| Prerequisites source | `phase3/PHASE3-VERIFIED-OUTPUT.md` §5 |
| Actual rollout / rollback | `DEVOPS-DEPLOYMENT.md` |
| x-func rows | `SUPPORT-SERVICE-CATALOGUE.md` |
| Outputs | `phase5/deploy-scope.md`, `phase5A/*`, `phase5B/*` |
| CR-scoped package | `trueapp-documents-deployment/trueapp-documents-{preprod\|prod}/…` |
| Pipeline & gates | `LEAD-PHASE-PIPELINE.md` |
