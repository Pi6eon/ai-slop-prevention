# Skills — Phase 3→4→5 Delivery Pipeline

> **Purpose:** The **hand-off contract** that carries a feature from Phase 3
> (Development) through Phase 4 (Code Review & Design Alignment) to Phase 5
> (Deployment Preparation — 5A Pre-Production, 5B Production). It defines *what
> each phase must produce*, *where those outputs live*, and *which role/skill
> owns each step* — so a feature moves downstream with **verified evidence**,
> not hope. This is the map; the per-phase mechanics live in the phase skills it
> links to.
>
> **Companions (the pipeline, in order):**
> - `BACKEND-DEVELOPMENT.md` — Phase 3: build + test + **verified output**.
> - `FRONTEND-API-CONTRACT.md` — Phase 3: the app⇄BFF boundary the code must honour.
> - `ARCHITECT-DESIGN-ALIGNMENT.md` — Phase 4: code-vs-design validation (SA).
> - `BACKEND-CODE-REVIEW.md` — Phase 4: the review + `code-review-report.md`.
> - `SECURITY-REVIEW.md` — Phase 4: the deeper security gate (auth/secret/PII).
> - `QA-TEST-REVIEW.md` / `QA-BUG-REVIEW.md` — Phase 4: test-coverage judgement.
> - `DEVOPS-RELEASE-PREP.md` — Phase 5A/5B: MOP, checklist, HOTO, x-func.
> - `DEVOPS-DEPLOYMENT.md` — Phase 5: the actual EKS build/rollout/rollback.
> - Canonical skills (source of the artifact formats): `.kiro/skills/aidlc-implement`,
>   `.kiro/skills/aidlc-code-review`, `.kiro/skills/aidlc-deploy`.
> - Process spec: `/docs/ai-sdlc-process-flow.md`; conventions: `/steering`.

## When to Use

- Kicking off, coordinating, or auditing a feature that runs Development → Review
  → Deploy, and you need every phase to leave a **traceable, verified artifact**
  in a predictable place.
- Deciding whether a feature is allowed to cross a phase boundary (the gates below).
- Onboarding: understanding how the role skills chain together end-to-end.

---

## The output structure (per feature)

Every feature owns a folder under its squad; each downstream phase writes into
its **own sibling sub-folder**. `{FULL_SQUAD_NAME}` is the squad (e.g. `LUNAR`);
`{feature}` is the exact feature folder name mirrored from
`trueapp-documents-aidlc/{FULL_SQUAD_NAME}/{feature}`.

```
trueapp-developments/features/{FULL_SQUAD_NAME}/{feature}/
├── phase3/                     # Phase 3 — Development (the as-built working set)
│   ├── *-ANALYSIS.md · *-JIRA-CARDS.md · *-USE-CASES-TESTS.md      # design deliverables
│   ├── *-IMPLEMENTATION-CODE.md · *-SPECS-VERIFY.md · *-SUMMARY.md  # build record (as-built)
│   ├── *-CONFIGURATION-SCRIPTS.md · *-SETUP-SCRIPTS.md · *-LOADTEST-SCRIPTS.md
│   ├── change-logs/            #   per-file change history
│   └── PHASE3-VERIFIED-OUTPUT.md   # the verified hand-off (build/tests/prereqs) — feeds ▼
├── phase4/                     # Phase 4 — Code Review & Design Alignment Validation
│   ├── code-review-report.md   #   Release Note · Design Alignment Review · Risks & Gaps
│   └── design-alignment.md     #   (optional) SA's deep code-vs-design matrix
├── phase5/                     # Phase 5 — shared release scoping (5A + 5B)
│   └── deploy-scope.md         #   deploy-target detection · release bundle · quality-gate summary
├── phase5A/                    # Phase 5A — Pre-Production (cloud only)
│   ├── checklist.md · mop.md
│   └── ITSM_CR{no}.txt · DeploymentSummary_CR{no}.csv
├── phase5B/                    # Phase 5B — Production (always)
│   └── checklist.md · hoto.md · mop.md · x-func.md
└── specs/                      # canonical design docs (mirrors trueapp-documents-aidlc)
```

> **Feature-scoped vs CR-scoped.** These `phase5A/`/`phase5B/` folders are the
> **feature's** deployment-readiness working set. When a CR is assembled, the
> canonical `aidlc-deploy` skill emits the **CR-scoped** package under
> `.kiro/trueapp-documents-deployment/trueapp-documents-{preprod|prod}/{date}_{CR}_…/`.
> Keep them consistent — the feature folder is the source, the CR folder is the
> release bundle. See `DEVOPS-RELEASE-PREP.md`.

---

## The pipeline (inputs → owner → verified output)

| Phase | Input (from) | Role → Skill | Output (to) | Gate to pass |
|-------|--------------|--------------|-------------|--------------|
| **3 Development** | design.md + tasks.md + specs | Backend/Frontend Dev → `BACKEND-DEVELOPMENT` (+`FRONTEND-API-CONTRACT`) | code + tests in repo · `phase3/PHASE3-VERIFIED-OUTPUT.md` | build green + tests pass |
| **4 Review & Alignment** | `phase3/PHASE3-VERIFIED-OUTPUT.md` + code + design | SA + BE Dev Lead → `ARCHITECT-DESIGN-ALIGNMENT` + `BACKEND-CODE-REVIEW` (+`SECURITY-REVIEW`, `QA-TEST-REVIEW`) | `phase4/code-review-report.md` | verdict + **0 unresolved 🔴 Critical** |
| **5 Deploy scope** | `phase4/` verdict + repos + config | SA → `DEVOPS-RELEASE-PREP` | `phase5/deploy-scope.md` | target detected, bundle listed |
| **5A Pre-Prod** (cloud) | `phase5/deploy-scope.md` | SA → `DEVOPS-RELEASE-PREP` §5A → `DEVOPS-DEPLOYMENT` | `phase5A/{checklist,mop,…}` | preprod validated (regression) |
| **5B Production** (all) | `phase5A` result (cloud) / scope (on-prem) | SA + DevOps → `DEVOPS-RELEASE-PREP` §5B | `phase5B/{checklist,hoto,mop,x-func}` | HOTO approved + CAB |

Phase-3 tasks & benefits (scaffold, design-driven code, framework-core patterns,
unit tests from correctness properties, real-time design validation) are owned by
`BACKEND-DEVELOPMENT`; this skill only requires that Phase 3 **ends** with the
verified output below.

---

## The Phase 3 → Phase 4/5 hand-off contract (`phase3/PHASE3-VERIFIED-OUTPUT.md`)

Phase 3 is "done" only when it emits this, and every claim is **verified, not
asserted**. It is the single artifact Phase 4 and Phase 5 build on.

1. **Scope built** — the feature/JIRA cards implemented; what is in vs. out of this cut.
2. **Change inventory (per repo)** — new/modified files, endpoints, entities,
   config keys, feature flags. Map each back to a design section / JIRA card.
3. **Verification evidence** — the exact build/test command and its result
   (`mvn -o clean test` → BUILD SUCCESS, N tests), coverage where available.
   Paste the *observed* result, not the intended one. For Windows runs,
   apply and clean up the mandatory temporary Surefire locale safeguard in
   `BACKEND-DEVELOPMENT.md` before recording the evidence.
4. **Design-alignment self-check** — a first pass of code-vs-design (the
   authoritative pass is Phase 4): matches, deliberate divergences (with reason),
   known gaps. Reference the `*-SPECS-VERIFY.md` if one exists.
5. **Deploy-time prerequisites** — everything the code needs at deploy that isn't
   in the jar: endpoint-registry rows (`common_service_endpoint`), config/secret
   keys, DB migrations / seed rows (error-mapping, system-config). This becomes
   Phase 5's Pre-Activities.
6. **Residual risk / follow-ups** — tracked tickets for anything deferred, so
   Phase 4 can weigh them and Phase 5 can gate on them.

> Framework-core is a private artifact — verify with the **offline** build
> (`mvn -o …`); see `BACKEND-DEVELOPMENT.md`. Content search can't see
> git-ignored source, so read files directly to confirm signatures.

---

## Quality gates (what blocks a boundary)

- **3 → 4:** no build, no review. The offline build compiles and the touched-class
  tests pass, recorded in `phase3/PHASE3-VERIFIED-OUTPUT.md`.
- **4 → 5:** `code-review-report.md` exists with a **verdict**, and **every 🔴
  Critical risk is resolved** (or explicitly acknowledged by the SA and carried
  forward as a documented known-issue). Security-sensitive changes carry a
  `SECURITY-REVIEW` PASS. This gate is re-checked automatically inside Phase 5.
- **5A → 5B (cloud):** pre-production deployed and **regression validated**; on-prem
  services skip 5A and go straight to 5B.
- **→ Production:** HOTO approved by AM, CAB approval recorded, deploy date valid
  against the MA calendar.

The gate **propagates**: `DEVOPS-RELEASE-PREP` re-reads `phase4/code-review-report.md`
at both 5A and 5B and refuses (or requires acknowledgement) if critical risks are
open. Bug-fix JIRA tickets with no aidlc docs skip the review gate (nothing to check)
— note that explicitly in `deploy-scope.md`.

---

## Guardrails & lessons

- **Evidence over assertion.** Every phase output states *what was checked and
  observed*. "Tests pass" without the command + count is not evidence.
- **Reference, don't duplicate.** The artifact **formats** are owned by the
  canonical skills (`aidlc-code-review`, `aidlc-deploy`) and the conventions live
  in `/steering`. This pipeline links to them; it doesn't restate them.
- **One feature, one trail.** `{feature}` is identical across
  `trueapp-documents-aidlc/{SQUAD}/` and `features/{SQUAD}/` — never fork the name.
- **Prerequisites are first-class.** The most common "green in UAT, 500 in PROD"
  cause is a missing registry row / config key. If Phase 3 found one, it lands in
  §5 of the hand-off and again in the Phase 5 MOP Pre-Activities.
- **Don't re-open finished, tested code** to make the trail look tidy. Scope every
  downstream comment to the change.
- **The gate is not paperwork.** A blocked critical risk means *stop*, not
  *reformat*. Acknowledgement is an SA decision, recorded in writing.

## Definition of Done (a feature through the pipeline)

- [ ] `phase3/PHASE3-VERIFIED-OUTPUT.md` present with all 6 sections; build/test evidence pasted.
- [ ] `phase4/code-review-report.md` present with a verdict; 🔴 Critical = 0 open (or acknowledged).
- [ ] `phase5/deploy-scope.md` present: target detected, release bundle listed, gate summarised.
- [ ] Cloud: `phase5A/` complete and regression-validated. On-prem: marked N/A.
- [ ] `phase5B/` complete (checklist + hoto + mop + x-func); HOTO ready to publish.
- [ ] Folder names mirror `trueapp-documents-aidlc/{SQUAD}/{feature}` exactly.

## Quick reference

| Need | Go to |
|------|-------|
| Build the feature (Phase 3) | `BACKEND-DEVELOPMENT.md` |
| App⇄BFF contract | `FRONTEND-API-CONTRACT.md` |
| Validate code vs design (Phase 4) | `ARCHITECT-DESIGN-ALIGNMENT.md` |
| Review + report (Phase 4) | `BACKEND-CODE-REVIEW.md` → `phase4/code-review-report.md` |
| Security gate (Phase 4) | `SECURITY-REVIEW.md` |
| Deploy prep 5A/5B | `DEVOPS-RELEASE-PREP.md` → `phase5A/`, `phase5B/` |
| Actual EKS rollout | `DEVOPS-DEPLOYMENT.md` |
| Plan the steps | `LEAD-TASK-STEPPER.md` |
| Canonical formats | `.kiro/skills/aidlc-{implement,code-review,deploy}` |
| Process spec | `/docs/ai-sdlc-process-flow.md` |
