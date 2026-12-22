# Skills Catalog — TrueApp CommonBE

> **Purpose:** The index for every "skill" (reusable playbook / agent prompt) in
> `trueapp-developments/skills/`. Skills are the repeatable **prompt → outcome**
> recipes a Kiro session follows to design, build, review, secure, ship, operate,
> test, and support the `trueapp-commonbe-*` services. Open the skill that matches
> your role and task.

Skills are **workflow playbooks**; the coding conventions themselves (framework-core
usage, package structure, tech stack, logging, scheduling) live in `.kiro/steering/`
and are the source of truth — skills *reference* steering, never restate it.

## Naming convention

Every skill file is **role-leading**: `{ROLE}-{DESCRIPTIVE-NAME}.md`. The role
prefix is the **primary** owner/consumer; many skills are useful cross-role.

| Prefix | Role |
|--------|------|
| `ARCHITECT-` | Enterprise Application Architecture / Spec-Driven Development — specs, analysis, system & standards knowledge |
| `BACKEND-` | Backend / Principal Java — implementation, review, defensive coding, performance |
| `FRONTEND-` | Frontend — the app ⇄ BFF contract |
| `DEVOPS-` | DevOps / SRE — source, build/deploy, observability, load, incidents |
| `SECURITY-` | Security — auth, secrets, crypto, PII, exposure |
| `QA-` | Quality Assurance — test planning, bug-ticket review |
| `SUPPORT-` | Customer Support / Service Desk / App Management |
| `LEAD-` | Delivery lead / PMO — planning, ownership, coordination, automation |

`README.md` (this file) is the unprefixed index. `confluences/`, `database/`,
`loadtest/` hold supporting assets.

---

## The delivery lifecycle

```
 SYNC ───▶ DESIGN (SDD) ───▶ BUILD ───▶ REVIEW ───────▶ SHIP ───▶ OPERATE
 DEVOPS-   ARCHITECT-SPEC-*   BACKEND-   BACKEND-CODE-    DEVOPS-   DEVOPS-
 CODECOMMIT ARCHITECT-*-      DEVELOPMENT REVIEW          DEPLOYMENT OBSERVABILITY
 -SYNC      ANALYSIS                     SECURITY-REVIEW            DEVOPS-LOADTEST
                                         QA-TEST-REVIEW            DEVOPS-INCIDENT-
                                                                   INVESTIGATION
 Cross-cutting: FRONTEND-API-CONTRACT · BACKEND-BUGS-PROTECTION ·
   BACKEND-{APPLICATION,DATABASE,CACHE}-TUNING · QA-BUG-REVIEW ·
   SUPPORT-SERVICE-CATALOGUE · plan any stage with LEAD-TASK-STEPPER
 Onboarding: ARCHITECT-SYSTEM-OVERVIEW · ARCHITECT-ERROR-CODE-STANDARD ·
   LEAD-SQUAD-OWNERSHIP · LEAD-SQUAD-UNIVERSE-MAP
```

## The AI-SDLC phase pipeline (3 → 4 → 5)

For features that run the full lifecycle from `/docs/ai-sdlc-process-flow.md`, the
BUILD→REVIEW→SHIP stages map to numbered phases whose **outputs land in
per-feature phase folders**, each carrying verified evidence to the next.
`LEAD-PHASE-PIPELINE.md` is the map.

```
 Phase 3 BUILD ─────────▶ Phase 4 REVIEW ─────────▶ Phase 5 DEPLOY
 BACKEND-DEVELOPMENT      ARCHITECT-DESIGN-ALIGNMENT  DEVOPS-RELEASE-PREP
 (+FRONTEND-API-CONTRACT) + BACKEND-CODE-REVIEW       (+DEVOPS-DEPLOYMENT)
                          (+SECURITY/QA reviews)
 ▼ writes                 ▼ writes                    ▼ writes
 phase3/                  phase4/                     phase5/deploy-scope.md
 PHASE3-VERIFIED-         code-review-report.md       phase5A/ (pre-prod, cloud)
 OUTPUT.md (+deliverables) design-alignment.md        phase5B/ (prod: hoto+mop+x-func)
 gate: build+tests green  gate: 🔴 Critical = 0        gate: preprod regression → CAB
```

**Output structure** under `features/{FULL_SQUAD_NAME}/{feature}/`:
`phase3/` (deliverables + `PHASE3-VERIFIED-OUTPUT.md`) · `phase4/` · `phase5/` · `phase5A/` · `phase5B/`
(mirrors `trueapp-documents-aidlc/{FULL_SQUAD_NAME}/{feature}`). Worked example:
`features/LUNAR/2026-06_reward_privilege-onelink-service/`.

---

## Catalog by role

### ARCHITECT — specs, analysis & standards
| Skill | What it does |
|-------|--------------|
| [`ARCHITECT-SPEC-DRIVEN-DEVELOPMENT.md`](ARCHITECT-SPEC-DRIVEN-DEVELOPMENT.md) | Turn raw requirements into a strict BDD `spec.md` (SDD method, traceability). |
| [`ARCHITECT-SPEC-CREATE.md`](ARCHITECT-SPEC-CREATE.md) | Create a feature's design deliverables under `features/<feature>/`. |
| [`ARCHITECT-SPEC-UPDATE.md`](ARCHITECT-SPEC-UPDATE.md) | Update/fix existing deliverables with a change-log discipline. |
| [`ARCHITECT-API-SPEC-TEMPLATE.md`](ARCHITECT-API-SPEC-TEMPLATE.md) | The per-API specification template (overview, request/response, errors, mappings). |
| [`ARCHITECT-WORKFLOW-ANALYSIS.md`](ARCHITECT-WORKFLOW-ANALYSIS.md) | Trace & document an end-to-end journey as a sequence diagram. |
| [`ARCHITECT-STATE-MACHINE-ANALYSIS.md`](ARCHITECT-STATE-MACHINE-ANALYSIS.md) | Model & verify status-driven flows (states/guards/multi-pod safety). |
| [`ARCHITECT-DESIGN-ANALYSIS-EXAMPLE.md`](ARCHITECT-DESIGN-ANALYSIS-EXAMPLE.md) | Reference-quality worked analysis (Campaign Favorite) — the depth bar. |
| [`ARCHITECT-STORY-CARDS-EXAMPLE.md`](ARCHITECT-STORY-CARDS-EXAMPLE.md) | Reference-quality JIRA cards + story points — the card bar. |
| [`ARCHITECT-SYSTEM-OVERVIEW.md`](ARCHITECT-SYSTEM-OVERVIEW.md) | System orientation map: services, request flow, data stores, envs. |
| [`ARCHITECT-ERROR-CODE-STANDARD.md`](ARCHITECT-ERROR-CODE-STANDARD.md) | The CommonBE error-code ranges & `S/B/T-<DOMAIN>-#####` standard. |
| [`ARCHITECT-DESIGN-ALIGNMENT.md`](ARCHITECT-DESIGN-ALIGNMENT.md) | Phase 4: validate shipped code vs design (API/data/sequence/integration); owns §2 of the code-review report. |

### BACKEND — implementation & performance
| Skill | What it does |
|-------|--------------|
| [`BACKEND-DEVELOPMENT.md`](BACKEND-DEVELOPMENT.md) | Turn deliverables into working, tested code in the services. |
| [`BACKEND-CODE-REVIEW.md`](BACKEND-CODE-REVIEW.md) | Review a change for correctness, framework-core fit, tests, risk. |
| [`BACKEND-BUGS-PROTECTION.md`](BACKEND-BUGS-PROTECTION.md) | Defensive patterns + regression tests that keep bugs out. |
| [`BACKEND-APPLICATION-TUNING.md`](BACKEND-APPLICATION-TUNING.md) | Tune the app/JVM tier (GC, pod sizing, HTTP pools, executors, timeouts). |
| [`BACKEND-DATABASE-TUNING.md`](BACKEND-DATABASE-TUNING.md) | Diagnose & fix DB performance (index, N+1, pool, replica, pagination). |
| [`BACKEND-CACHE-TUNING.md`](BACKEND-CACHE-TUNING.md) | Get Redis caching right & fast (keys, TTL, cache-aside, stampede). |

### FRONTEND — the boundary
| Skill | What it does |
|-------|--------------|
| [`FRONTEND-API-CONTRACT.md`](FRONTEND-API-CONTRACT.md) | App ⇄ BFF contract: headers, envelope, error codes, encryption, versioning. |

### DEVOPS — build, ship & operate
| Skill | What it does |
|-------|--------------|
| [`DEVOPS-CODECOMMIT-SYNC.md`](DEVOPS-CODECOMMIT-SYNC.md) | Clone/refresh the `trueapp-*` repos from AWS CodeCommit. |
| [`DEVOPS-RELEASE-PREP.md`](DEVOPS-RELEASE-PREP.md) | Phase 5A/5B deployment-prep artifacts (MOP, checklist, HOTO, x-func) with quality-gate re-check. |
| [`DEVOPS-DEPLOYMENT.md`](DEVOPS-DEPLOYMENT.md) | Build → image → EKS across DEV/UAT/PREPROD/PROD with CAB + rollback. |
| [`DEVOPS-OBSERVABILITY.md`](DEVOPS-OBSERVABILITY.md) | Logs, metrics, traces, and the debugging runbook. |
| [`DEVOPS-LOADTEST.md`](DEVOPS-LOADTEST.md) | Load/stress test a service in SIT (AWS EC2 + JMeter). |
| [`DEVOPS-INCIDENT-INVESTIGATION.md`](DEVOPS-INCIDENT-INVESTIGATION.md) | Triage → isolate → root-cause → mitigate an issue. |

### SECURITY
| Skill | What it does |
|-------|--------------|
| [`SECURITY-REVIEW.md`](SECURITY-REVIEW.md) | Audit auth, secrets, crypto, injection, PII, and exposure; gate to PREPROD/PROD. |

### QA — quality assurance
| Skill | What it does |
|-------|--------------|
| [`QA-TEST-REVIEW.md`](QA-TEST-REVIEW.md) | Analyze a spec/design into a test plan, effort, and high-level cases. |
| [`QA-BUG-REVIEW.md`](QA-BUG-REVIEW.md) | Review a bug ticket for completeness, suggested tests, effort, and preliminary RCA. |

### SUPPORT — service desk
| Skill | What it does |
|-------|--------------|
| [`SUPPORT-SERVICE-CATALOGUE.md`](SUPPORT-SERVICE-CATALOGUE.md) | Generate/lookup Service Catalogue rows (symptom → owner → workaround). |

### LEAD — delivery & coordination
| Skill | What it does |
|-------|--------------|
| [`LEAD-AGENT-PROMPT-BOOTSTRAP.md`](LEAD-AGENT-PROMPT-BOOTSTRAP.md) | Auto-scaffold `.agents/PROMPT.md` when the user omits it; route → space → skills → 8-step workflow. |
| [`LEAD-PHASE-PIPELINE.md`](LEAD-PHASE-PIPELINE.md) | The Phase 3→4→5 hand-off map: output structure (`phase4/phase5/phase5A/phase5B`), verified-output contract, gates. |
| [`LEAD-TASK-STEPPER.md`](LEAD-TASK-STEPPER.md) | Break work into an ordered, checkable numbered/bulleted stepper. |
| [`LEAD-WORKING-HOURS-CALC.md`](LEAD-WORKING-HOURS-CALC.md) | Compute working time between two timestamps (BKK, Mon–Fri, 09:00–18:00). |
| [`LEAD-SQUAD-OWNERSHIP.md`](LEAD-SQUAD-OWNERSHIP.md) | Ownership-domain map, roles, RACI/escalation, governance gates. |
| [`LEAD-SQUAD-UNIVERSE-MAP.md`](LEAD-SQUAD-UNIVERSE-MAP.md) | Program/squad map (Sun/Earth/Lunar/Mars/… JIRA & Confluence). |

### Agent behavior — eager, diligent, recommender

Source of truth is `ai-slop-prevention/`. Do not fork the playbooks into `.agents/`.

| Skill | What it does |
|-------|--------------|
| [`ai-slop-prevention/ai-slop-prevention/SKILL.md`](ai-slop-prevention/ai-slop-prevention/SKILL.md) | On any real deliverable: assign Producer, Auditor, or Reviewer; pick build, patch, or review; finish the artifact and verify the user's behavior. |
| [`ai-slop-prevention/slop-audit/SKILL.md`](ai-slop-prevention/slop-audit/SKILL.md) | Repair a lazy, ignorant, or non-recommending draft in the draft itself. |
| [`ai-slop-prevention/quorum-review/SKILL.md`](ai-slop-prevention/quorum-review/SKILL.md) | One producer and three reviewers. Two of three may accept. A critical fail still blocks. |
| [`specs-template/SKILL.md`](specs-template/SKILL.md) | Write or review a small BRD/PRD/FSD. Use the Claude small-feature rule. Do not fill the long templates with invented ROI or baselines. |

### Assets
| Path | What it is |
|------|------------|
| `loadtest/` | Source how-tos folded into `DEVOPS-LOADTEST.md`. |
| `database/` | Reference DDL snapshots for local/dev schema. |
| `confluences/` | Imported Confluence reference pages. |
| `../features/{SQUAD}/<feature>/` | Phase folders: `phase3/` (deliverables from `ARCHITECT-SPEC-*` + `PHASE3-VERIFIED-OUTPUT.md`), `phase4/`, `phase5/`, `phase5A/`, `phase5B/`, plus `specs/`. |

---

## By role (quick start)

- **New here?** `ARCHITECT-SYSTEM-OVERVIEW` (system map) · `LEAD-SQUAD-OWNERSHIP` + `LEAD-SQUAD-UNIVERSE-MAP` (who owns what) · `ARCHITECT-ERROR-CODE-STANDARD` · `LEAD-PHASE-PIPELINE` (how phases 3→4→5 hand off).
- **Running the full lifecycle?** Start at `LEAD-PHASE-PIPELINE` — it maps every phase to its owner skill and output folder.
- **Architect (SDD):** `ARCHITECT-SPEC-DRIVEN-DEVELOPMENT` → `ARCHITECT-SPEC-CREATE`/`-UPDATE` → `ARCHITECT-WORKFLOW-ANALYSIS` / `ARCHITECT-STATE-MACHINE-ANALYSIS`; Phase 4 → `ARCHITECT-DESIGN-ALIGNMENT`.
- **Backend / Principal Java:** `BACKEND-DEVELOPMENT` (→ `PHASE3-VERIFIED-OUTPUT.md`) → `BACKEND-CODE-REVIEW` + `BACKEND-BUGS-PROTECTION`; tune via `BACKEND-APPLICATION-/DATABASE-/CACHE-TUNING`.
- **Frontend:** `FRONTEND-API-CONTRACT`, then `BACKEND-CODE-REVIEW` for BFF contract checks.
- **DevOps:** `DEVOPS-CODECOMMIT-SYNC` → `DEVOPS-RELEASE-PREP` (Phase 5A/5B prep) → `DEVOPS-DEPLOYMENT` → `DEVOPS-OBSERVABILITY` → `DEVOPS-LOADTEST`; incidents via `DEVOPS-INCIDENT-INVESTIGATION`.
- **Security:** `SECURITY-REVIEW` (gate before PREPROD/PROD).
- **QA:** `QA-TEST-REVIEW` (plan) · `QA-BUG-REVIEW` (triage).
- **Support:** `SUPPORT-SERVICE-CATALOGUE`.
- **Lead / PMO:** `LEAD-AGENT-PROMPT-BOOTSTRAP` (auto PROMPT scaffold) · `LEAD-PHASE-PIPELINE` (the 3→4→5 map) · `LEAD-TASK-STEPPER` (plan) · `LEAD-WORKING-HOURS-CALC` (track) · `LEAD-SQUAD-*` (org).
- **Any agent session:** if the user did not paste `.agents/PROMPT.md`, apply `LEAD-AGENT-PROMPT-BOOTSTRAP` first. On a real deliverable, also apply `ai-slop-prevention/` (audit a draft with `slop-audit`, high cost of being wrong with `quorum-review`).

---

## Conventions

- **Where things live:** playbooks → `skills/`; per-feature deliverables → `features/<feature>/`; project conventions → `.kiro/steering/`; specs/design → `trueapp-documents-aidlc/`; service source → `trueapp-developments/trueapp-commonbe-*`.
- **Skill file shape:** `# Skills — <Name>` → `> **Purpose:**` → **Companions** → **When to Use** → a numbered contract/checklist → **Guardrails & lessons** → **Definition of Done** → **Quick reference / References**. Plain Markdown, no YAML frontmatter. (Some agent-prompt skills are just the prompt body.)
- **Reference, don't duplicate:** link to the relevant `steering/*.md` instead of restating stack, framework-core APIs, package layout, logging, or scheduling rules.
- **Ground in the real code:** the services are the source of truth for packages and signatures; docs describe intent (`steering/no-guessing.md`).
- **Windows Maven unit tests:** every skill that runs Maven tests on Windows must follow the mandatory temporary Surefire locale safeguard in `BACKEND-DEVELOPMENT.md`; never commit the temporary POM insertion or remove a pre-existing plugin.

## Add a new skill

1. Pick the **primary role** and name it `{ROLE}-{DESCRIPTIVE-NAME}.md`.
2. Copy the shape of an existing playbook (`BACKEND-DEVELOPMENT.md` / `DEVOPS-LOADTEST.md` are good models).
3. Keep it a **workflow** (prompt → steps → verification), not a restatement of steering.
4. Add a row to the **Catalog by role** and, if it fits the pipeline, the **lifecycle**.
5. Cross-link it from the skills it hands off to/from (**Companions** block).

## Related steering (source of truth)

`framework-core-usage.md` · `tech.md` · `structure.md` · `apigw-southbound-mapping.md` ·
`log-standard-maintenance.md` · `schedule-jobs-maintenance.md` · `sequence-diagram-convention.md` ·
`user-identity.md` · `no-guessing.md` · `product.md`
