# Skills — Update implementation deliverables

> **Purpose:** Patch design deliverables that already exist. Refresh them against the current spec and source, and record every change in a change log.
>
> **Companion:** `ARCHITECT-SPEC-CREATE.md` creates the set. This file revises it.

If the deliverable does not exist, use the create playbook. Do not recreate a whole set to fix one section.

## When to Use

- The spec or the source changed.
- A review found a gap in an existing deliverable.
- Cards, tests, and the implementation note no longer agree.

## Contract

1. **Re-baseline.** Re-read the spec and the relevant source.
2. **Diff.** List what is outdated, wrong, or missing.
3. **Patch.** Edit only the affected sections. Keep headings and anything still correct.
4. **Reconcile.** If cards change, update tests and the implementation note so they still agree.
5. **Log.** Prepend an entry to `change-logs/<deliverable>-CHANGE-LOGS.md`.

## Guardrails

- Do not rewrite a document when a targeted edit will do.
- Bump the document version when the content changes.
- If you remove something, say so in the log.
- If the spec and the code disagree, record the disagreement. Do not guess which one wins.

## Prompt shape

```text
Update the existing deliverables for <feature> in <feature folder>.

1. Re-read <spec path> and <service repository>.
2. List what is outdated, wrong, or missing.
3. Patch only those sections of the analysis, cards, tests, and implementation note.
4. Prepend a change-log entry for each file you change.

Do not invent URLs, error codes, or owners.
```

## Change log

```markdown
## [1.1.0] — YYYY-MM-DD
### Changed
- <section and what changed>
### Fixed
- <what was wrong and the correction>
**Trigger:** spec update | source change | review finding
**Prompt:** ARCHITECT-SPEC-UPDATE.md
```

Patch is a typo or a clarification. Minor is added or revised content. Major is a structural rewrite or a scope change.

## Definition of Done

- [ ] The diff list is in the change log.
- [ ] Cards, tests, and the implementation note still agree.
- [ ] Nothing correct was rewritten without a reason in the log.
