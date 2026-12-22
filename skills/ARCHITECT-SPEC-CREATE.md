# Skills — Create Implementation Playbook

> **Purpose:** Reusable prompt templates ("skills") that drive Kiro to produce
> Staff-Engineer-grade analysis, JIRA cards, test designs, and implementation
> code for a feature — from either a spec/design set or an existing codebase.
>
> **Companion:** This file **creates** deliverables the first time. To refresh
> or fix deliverables that already exist, use `ARCHITECT-SPEC-UPDATE.md`.

This folder captures the **prompt → output** recipes used to generate the
feature workpackages under `features/LUNAR/`. Re-run the prompts below to reproduce (or
refresh) the documents whenever specs or source code change.

---

## Directory Structure

```
trueapp-developments/
├── skills/
│   ├── ARCHITECT-SPEC-CREATE.md        # this file — recipes to CREATE outputs
│   ├── ARCHITECT-SPEC-UPDATE.md        # recipes to UPDATE/FIX existing outputs
│   ├── ARCHITECT-DESIGN-ANALYSIS-EXAMPLE.md      # Reference example (Campaign Favorite)
│   └── ARCHITECT-STORY-CARDS-EXAMPLE.md         # Reference example (Campaign Favorite)
└── features/
    └── LUNAR/
        └── 2026-06_reward_privilege-onelink-service/
            └── phase3/                                   # Phase 3 working deliverables
                ├── ONELINK-SERVICE-ANALYSIS.md          # Set A — build utility svc
                ├── ONELINK-ARCHITECT-STORY-CARDS-EXAMPLE.md      # Set A
                ├── ONELINK-IMPLEMENTATION-CODE.md       # Set A
                ├── ONELINK-SETUP-SCRIPTS.md             # Set A
                ├── ONELINK-USE-CASES-TESTS.md           # Set A
                ├── REWARD-ONELINK-INTEGRATION-ANALYSIS.md   # Set B — integrate
                ├── REWARD-ONELINK-JIRA-CARDS.md             # Set B
                ├── REWARD-ONELINK-USE-CASES-TESTS.md        # Set B
                ├── REWARD-ONELINK-IMPLEMENTATION-CODE.md    # Set B
                ├── REWARD-ONELINK-SUMMARY.md                # Set B
                └── change-logs/                             # per-file change history
```

- **Reference examples** (root): prior Campaign Favorite outputs kept as a
  style/quality bar for new work.
- **Set A (`ONELINK-*`)**: designs and builds the OneLink service itself
  (`trueapp-commonbe-utility`) from the LUNAR specs/design.
- **Set B (`REWARD-ONELINK-*`)**: integrates the shipped OneLink service into
  `trueapp-commonbe-reward`.

---

## How to Use

1. Open a Kiro session in this workspace (Autopilot mode recommended).
2. Make sure the **inputs** for the feature are present (see each recipe).
3. Paste the matching **sample prompt** below.
4. Kiro produces the four deliverables; review, then commit into
   `features/LUNAR/<feature>/`.

Each recipe follows the same 4-output contract:

| # | Deliverable | What it contains |
|---|-------------|------------------|
| 1 | **Analysis + gaps** | Spec-vs-reality review, mystery/missed gaps, impact |
| 2 | **JIRA cards** | Stories with detail, acceptance criteria, story points |
| 3 | **Use cases + unit tests** | Scenarios + test specs with coverage targets |
| 4 | **Code + refactor** | Production-ready implementation and changes |

---

## Feature: `2026-06_reward_privilege-onelink-service`

### Inputs (prerequisites)

Place/confirm these before prompting:

- Specs & design:
  `trueapp-documents-aidlc/LUNAR/2026-06_reward_privilege-onelink-service/`
- Reverse-engineer references (optional but recommended):
  `trueapp-documents-*/{...}/reverse-engineer`
- Source code:
  `trueapp-developments/trueapp-commonbe-utility` (the OneLink service)
  `trueapp-developments/trueapp-commonbe-reward` (the caller/integrator)
- Style bar (optional): the two reference examples in this folder.

---

### Sample Prompt A — Build the OneLink service (Set A)

Produces: `ONELINK-SERVICE-ANALYSIS.md`, `ONELINK-ARCHITECT-STORY-CARDS-EXAMPLE.md`,
`ONELINK-IMPLEMENTATION-CODE.md`, `ONELINK-SETUP-SCRIPTS.md`,
`ONELINK-USE-CASES-TESTS.md`.

```text
Act as Backend Staff Engineer from Silicon Valley.

Help me implement "2026-06_reward_privilege-onelink-service" and produce:
1) Analysis of impact and any mystery/missed gaps for this spec & design
2) JIRA card list (include detail + acceptance criteria + story points)
3) Use cases and unit tests
4) Coding and refactor if needed

Base everything on:
- trueapp-documents-aidlc/LUNAR/2026-06_reward_privilege-onelink-service
- trueapp-documents-*/{all directories}/reverse-engineer
- trueapp-developments/trueapp-commonbe-utility (target service)

Also generate environment setup/deploy scripts (local, UAT, preprod, prod).
Match the quality bar of skills/ARCHITECT-DESIGN-ANALYSIS-EXAMPLE.md and
skills/ARCHITECT-STORY-CARDS-EXAMPLE.md. Save outputs under
features/LUNAR/2026-06_reward_privilege-onelink-service/ using the ONELINK-* names.
```

---

### Sample Prompt B — Integrate OneLink into reward (Set B)

Produces: `REWARD-ONELINK-INTEGRATION-ANALYSIS.md`,
`REWARD-ONELINK-JIRA-CARDS.md`, `REWARD-ONELINK-USE-CASES-TESTS.md`,
`REWARD-ONELINK-IMPLEMENTATION-CODE.md`, `REWARD-ONELINK-SUMMARY.md`.

```text
Act as Backend Staff Engineer from Silicon Valley.

Review the current trueapp-commonbe-utility OneLink service and implement its
integration into trueapp-commonbe-reward. Produce:
1) Impact analysis + mystery/missed gaps vs the latest specs
2) JIRA card list (include detail + acceptance criteria + story points)
3) Use cases and unit tests
4) Coding and refactor if needed

Base everything on the latest specs at:
- trueapp-documents-aidlc/LUNAR/2026-06_reward_privilege-onelink-service/phase1-2
and the latest source code at:
- trueapp-developments/trueapp-commonbe-utility
- trueapp-developments/trueapp-commonbe-reward

Finish with an executive REWARD-ONELINK-SUMMARY.md. Save outputs under
features/LUNAR/2026-06_reward_privilege-onelink-service/ using the REWARD-ONELINK-* names.
```

> **Tip:** Run Prompt A first (design/build the service), then Prompt B
> (integrate it). Set B assumes the utility service already exists.

---

## Prompt → Output Map

| Prompt | Output file | Deliverable |
|--------|-------------|-------------|
| A | `ONELINK-SERVICE-ANALYSIS.md` | 1 — Analysis + gaps |
| A | `ONELINK-ARCHITECT-STORY-CARDS-EXAMPLE.md` | 2 — JIRA cards |
| A | `ONELINK-USE-CASES-TESTS.md` | 3 — Use cases + tests |
| A | `ONELINK-IMPLEMENTATION-CODE.md` | 4 — Code |
| A | `ONELINK-SETUP-SCRIPTS.md` | 4 — Deploy/setup scripts |
| B | `REWARD-ONELINK-INTEGRATION-ANALYSIS.md` | 1 — Analysis + gaps |
| B | `REWARD-ONELINK-JIRA-CARDS.md` | 2 — JIRA cards |
| B | `REWARD-ONELINK-USE-CASES-TESTS.md` | 3 — Use cases + tests |
| B | `REWARD-ONELINK-IMPLEMENTATION-CODE.md` | 4 — Code |
| B | `REWARD-ONELINK-SUMMARY.md` | Executive summary |

---

## Reusing These Recipes for a New Feature

1. Create `features/LUNAR/<new-feature>/` (e.g. `features/LUNAR/2026-09_gift-sharing/`).
2. Copy a sample prompt above and swap:
   - the feature name / spec path,
   - the target `trueapp-commonbe-*` service(s),
   - the output file prefix (e.g. `GIFT-*`, `REWARD-GIFT-*`).
3. Keep the 4-output contract (analysis, cards, tests, code) so every feature
   folder stays consistent and reviewable.

### Naming conventions

- **Service-build set:** `<FEATURE>-{SERVICE-ANALYSIS,IMPLEMENTATION-CARDS,
  IMPLEMENTATION-CODE,SETUP-SCRIPTS,USE-CASES-TESTS}.md`
- **Integration set:** `<CALLER>-<FEATURE>-{INTEGRATION-ANALYSIS,JIRA-CARDS,
  USE-CASES-TESTS,IMPLEMENTATION-CODE,SUMMARY}.md`
- One feature = one folder under `features/LUNAR/`.
