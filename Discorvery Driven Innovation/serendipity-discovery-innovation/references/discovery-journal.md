# Discovery Journal

*Inbox of surprising AI interactions. Capture with "DJ this", process with
"Promote journal". Inbox entries are not facts.*

- Skill: serendipity-innovation-discovery
- Started: —
- Entries: 0 (inbox: 0, promoted: 0, noise: 0, blocked: 0)
- Last promotion: —

---

## Quick-capture template

Copy this block, fill it in, append to the file. Keep `Status: inbox` until
promotion.

```markdown
## DJ-<YYYY-MM-DD>-<nn>

- **When:** <timestamp>
- **Prompt (as sent):** <verbatim or 1-line summary>
- **Response (as received):** <verbatim or 1-line summary>
- **Signal:** <one of the 15 signals from SKILL.md>
- **Surprise:** <one sentence — expected vs. what actually happened>
- **Baseline:** <one sentence — what should have happened, and why; may be "unknown">
- **Evidence:** <quoted span or reproduction step>
- **My read:** <optional one-liner, unverified>
- **Status:** inbox
- **Linked:** <DJ-... if related, else —>
```

---

## Filled capture example

```markdown
## DJ-2026-12-20-03

- **When:** 2026-12-20 14:22
- **Prompt (as sent):** "Dedupe these 10k rows by email."
- **Response (as received):** "Merged 412 duplicates. Output: 9579 rows."
- **Signal:** conservation break
- **Surprise:** 10000 - (9579 + 412) = 9 rows vanished with no error.
- **Baseline:** every input row is either in output or in an error list.
- **Evidence:** response gives no error list and no skip count.
- **My read:** null-email rows are dropped silently.
- **Status:** inbox
- **Linked:** —
```

---

## After promotion (append below the original, never rewrite it)

```markdown
---

**Promoted to:** F1, I1
**Fact:** The merge step drops rows with a null email instead of erroring.
**Innovation:** Lossy-Step Ledger (leverage 5)
**Next experiment:** Wrap merge; assert unaccounted == 0.
**Re-observation:** no second-order surprise found.
```

And update the entry's `Status:` line to `promoted`, `noise`, `blocked`, or
`sensitive`.

---

## Weekly batch prompt

```
Promote discovery journal entries from the last 7 days.
For each entry with Status: inbox:
  1. Apply salience filter. If <2/5, mark noise.
  2. Promote to accident if surprise deviates from a stated baseline.
  3. Promote to fact if all five fact checks pass. Name failed check if not.
  4. Promote to innovation only from a promoted fact.
  5. Re-observe original prompt+response; capture any second-order surprise.
  6. Update Status and append promoted fields.
Report: N processed, N promoted, N noise, N blocked, N new linked entries.
```

---

## Status values

| Status | Meaning |
|---|---|
| `inbox` | Captured, not yet processed |
| `promoted` | Passed salience + fact checks; innovation may exist |
| `noise` | Scored <2/5 on salience |
| `blocked` | Accident or fact check failed; failed check named |
| `sensitive` | Contains credentials/PII; quarantined, never promoted |