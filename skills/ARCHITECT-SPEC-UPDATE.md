# Skills — Update Implementation Playbook

> **Purpose:** Reusable prompt templates ("skills") that drive Kiro to
> **update and fix** deliverables that already exist — refreshing them against
> the latest specs/design/source code, correcting gaps found in review, and
> recording every change in a per-file change log.
>
> **Companion:** Use `ARCHITECT-SPEC-CREATE.md` to generate deliverables the
> first time. Use **this file** to revise them afterward.

This is the maintenance counterpart to the create playbook. It assumes the
`features/LUNAR/2026-06_reward_privilege-onelink-service/phase3/` documents already exist and need a
correction, refresh, or targeted fix — not a rewrite.

---

## When to Use

Reach for an update prompt when any of these happen:

- Specs or design under `trueapp-documents-aidlc/LUNAR/...` changed.
- Source code (`trueapp-commonbe-utility` / `trueapp-commonbe-reward`) changed.
- A review found a gap, error, or inconsistency in an existing deliverable.
- Cross-document drift: cards, tests, and code no longer agree.

> **Rule of thumb:** if the deliverable exists, **update** it (surgical edits +
> change log). Only fall back to `ARCHITECT-SPEC-CREATE.md` when starting a new
> feature or when a document is missing entirely.

---

## The Update Contract

Every update run should follow the same five steps:

1. **Re-baseline** — re-read the latest specs/design and relevant source code.
2. **Diff** — compare current deliverables against that baseline; list what is
   outdated, wrong, or missing (a mini gap analysis).
3. **Patch** — make **surgical edits** to only the affected sections. Preserve
   structure, headings, and anything still correct.
4. **Reconcile** — keep the set consistent: if cards change, sync tests, code,
   and summary so they still agree.
5. **Log** — append an entry to the matching file in `phase3/change-logs/` describing
   what changed and why (see format below).

### Guardrails

- Do **not** rewrite whole documents when a targeted edit will do.
- Keep version/date headers current; bump the doc version when content changes.
- Never silently drop content — if you remove something, record it in the log.
- If specs and code disagree, flag it in the analysis doc rather than guessing.

---

## Feature: `2026-06_reward_privilege-onelink-service`

### Inputs (prerequisites)

- Latest specs & design:
  `trueapp-documents-aidlc/LUNAR/2026-06_reward_privilege-onelink-service/`
- Source code:
  `trueapp-developments/trueapp-commonbe-utility` (OneLink service)
  `trueapp-developments/trueapp-commonbe-reward` (integrator)
- Existing deliverables + `change-logs/` in:
  `trueapp-developments/features/LUNAR/2026-06_reward_privilege-onelink-service/phase3/`

---

### Update Prompt A — Refresh/fix the OneLink service set (Set A)

Targets: `ONELINK-SERVICE-ANALYSIS.md`, `ONELINK-ARCHITECT-STORY-CARDS-EXAMPLE.md`,
`ONELINK-IMPLEMENTATION-CODE.md`, `ONELINK-SETUP-SCRIPTS.md`,
`ONELINK-USE-CASES-TESTS.md`.

```text
Act as Backend Staff Engineer from Silicon Valley.

UPDATE and FIX the existing "2026-06_reward_privilege-onelink-service"
deliverables for the OneLink service (trueapp-commonbe-utility). Do NOT rewrite
from scratch — make surgical edits and keep everything still-correct intact.

Steps:
1) Re-read the latest specs/design at
   trueapp-documents-aidlc/LUNAR/2026-06_reward_privilege-onelink-service
   and the source at trueapp-developments/trueapp-commonbe-utility.
2) Diff against the current docs and list what is outdated/wrong/missing.
3) Patch only the affected sections of:
   - ONELINK-SERVICE-ANALYSIS.md   (analysis + gaps)
   - ONELINK-ARCHITECT-STORY-CARDS-EXAMPLE.md (JIRA cards + points)
   - ONELINK-USE-CASES-TESTS.md    (use cases + tests)
   - ONELINK-IMPLEMENTATION-CODE.md (code)
   - ONELINK-SETUP-SCRIPTS.md      (setup/deploy scripts)
4) Keep the set consistent (cards <-> tests <-> code <-> scripts).
5) For each file changed, append an entry to its change log under
   change-logs/<FILE>-CHANGE-LOGS.md (version, date, what changed, why).

Report a short summary of what changed and any spec/code conflicts you found.
```

---

### Update Prompt B — Refresh/fix the reward integration set (Set B)

Targets: `REWARD-ONELINK-INTEGRATION-ANALYSIS.md`, `REWARD-ONELINK-JIRA-CARDS.md`,
`REWARD-ONELINK-USE-CASES-TESTS.md`, `REWARD-ONELINK-IMPLEMENTATION-CODE.md`,
`REWARD-ONELINK-SUMMARY.md`.

```text
Act as Backend Staff Engineer from Silicon Valley.

UPDATE and FIX the existing integration deliverables that wire the OneLink
service into trueapp-commonbe-reward. Make surgical edits only; preserve
anything still correct.

Steps:
1) Re-read the latest specs at
   trueapp-documents-aidlc/LUNAR/2026-06_reward_privilege-onelink-service/phase1-2
   and the source at trueapp-developments/trueapp-commonbe-utility and
   trueapp-developments/trueapp-commonbe-reward.
2) Diff against the current docs; list what is outdated/wrong/missing.
3) Patch only the affected sections of:
   - REWARD-ONELINK-INTEGRATION-ANALYSIS.md (analysis + gaps)
   - REWARD-ONELINK-JIRA-CARDS.md           (cards + points)
   - REWARD-ONELINK-USE-CASES-TESTS.md      (use cases + tests)
   - REWARD-ONELINK-IMPLEMENTATION-CODE.md  (code)
4) Refresh REWARD-ONELINK-SUMMARY.md so the executive summary matches.
5) For each file changed, append an entry to its change log under
   change-logs/<FILE>-CHANGE-LOGS.md (version, date, what changed, why).

Report a short summary of what changed and any spec/code conflicts you found.
```

> **Tip:** To fix a single document, keep the same 5-step structure but name
> just that one file in step 3 and its one change log in step 5.

---

## Change-Log Requirement

Every deliverable has a matching log in `change-logs/`:

| Deliverable | Change log |
|-------------|-----------|
| `ONELINK-SERVICE-ANALYSIS.md` | `change-logs/ONELINK-SERVICE-ANALYSIS-CHANGE-LOGS.md` |
| `ONELINK-ARCHITECT-STORY-CARDS-EXAMPLE.md` | `change-logs/ONELINK-IMPLEMENTATION-CARDS-CHANGE-LOGS.md` |
| `ONELINK-IMPLEMENTATION-CODE.md` | `change-logs/ONELINK-IMPLEMENTATION-CODE-CHANGE-LOGS.md` |
| `ONELINK-SETUP-SCRIPTS.md` | `change-logs/ONELINK-SETUP-SCRIPTS-CHANGE-LOGS.md` |
| `ONELINK-USE-CASES-TESTS.md` | `change-logs/ONELINK-USE-CASES-TESTS-CHANGE-LOGS.md` |
| `REWARD-ONELINK-INTEGRATION-ANALYSIS.md` | `change-logs/REWARD-ONELINK-INTEGRATION-ANALYSIS-CHANGE-LOGS.md` |
| `REWARD-ONELINK-JIRA-CARDS.md` | `change-logs/REWARD-ONELINK-JIRA-CARDS-CHANGE-LOGS.md` |
| `REWARD-ONELINK-IMPLEMENTATION-CODE.md` | `change-logs/REWARD-ONELINK-IMPLEMENTATION-CODE-CHANGE-LOGS.md` |
| `REWARD-ONELINK-USE-CASES-TESTS.md` | `change-logs/REWARD-ONELINK-USE-CASES-TESTS-CHANGE-LOGS.md` |
| `REWARD-ONELINK-SUMMARY.md` | `change-logs/REWARD-ONELINK-SUMMARY-CHANGE-LOGS.md` |

### Entry format (Keep a Changelog + SemVer)

Prepend new entries to the top, under the latest version:

```markdown
## [1.1.0] — YYYY-MM-DD (by <author>)
### Changed
- <what section changed and how>
### Fixed
- <what was wrong and the correction>
**Trigger:** spec update | source change | review finding
**Prompt:** ARCHITECT-SPEC-UPDATE.md — Update Prompt A/B
```

**Versioning:** patch = typo/clarity fix, minor = content added/revised,
major = structural rewrite or scope change.

---

## Quick Reference

- **Create new** deliverables → `ARCHITECT-SPEC-CREATE.md`
- **Update/fix** existing deliverables → this file (`ARCHITECT-SPEC-UPDATE.md`)
- **History** of any deliverable → its `change-logs/*-CHANGE-LOGS.md`
