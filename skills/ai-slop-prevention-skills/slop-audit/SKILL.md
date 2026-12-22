---
name: slop-audit
description: >-
  Repairs an AI draft that is lazy, ignorant, or unwilling to recommend. The
  auditor checks the real artifact, edits every failed part into the draft,
  and recommends ship or one more pass. Use before accepting, shipping, or
  paying for AI-generated code, documents, reviews, or analysis.
---

# Slop Audit

Read the draft against the current request. Repair lazy, ignorant, and non-recommending spots in the deliverable. A score, a comment, or a list of edits for someone else to apply does not finish the audit.

Score sheet: [diagnostic-checklist.md](references/diagnostic-checklist.md).

## Procedure

1. Read the current request, including later changes, and list every required item.
2. Open the files, sources, tests, and numbers the draft relies on.
3. Repair each miss in the draft with the easier fix first. Patch the failing part. Re-produce the draft only after that patch is in place and the check fails:
   - Lazy: the item is missing, placeholder, or only described. Write it.
   - Ignorant: the claim was not opened, recomputed, or run. Check it, then correct the draft.
   - No recommendation: a choice was required and none was made. Add the winner, the reason for this case, and the one switch condition. Do the step that recommendation requires when the request includes it.
4. Verify the repaired draft as it is now. Interrogate the impacts of each repair and update any dependent part it made stale. Prove each repair by doing the same behavior the user does, with the same action and input. A different test, a re-read, or a check from before the repair does not cover the repair.
5. Recommend ship only when that verification result is in the draft and it passed. Otherwise keep the task open and run the missing check. One more pass is for a check you cannot run in this turn.
6. After delivery, keep the repaired draft where the work lives. Write the reflection and the feedback on that draft. A report in the chat, with no saved draft, is unfinished.

A critical miss stays open until the draft contains the repair: missing main requirement, wrong code or number, fabricated evidence, a false "done," or a serious safety, privacy, or security issue. Writing the repair in a comment leaves the miss open.

One model imitating three reviewers is one review. For a real panel, use `quorum-review`.

## Report after the repair

```text
Recommendation: ship | one more pass
Why: <one sentence>

Already in the draft:
- "<old line>" → <what the deliverable says now>

Impacts checked:
- <dependent part> → <unchanged, or what was updated>

Proved with the user's behavior:
- <same action and input> → <result>

Still open: <a check you cannot run in this turn, or none>

Kept at: <path of the saved draft>
Reflection: <playbook, what the behavior check showed, impacts, what would change the recommendation>
Feedback: <what to rely on, what is still open, the switch condition>
```

## Example

Old line: "I reviewed the tests and they pass."

The line had no command output. The repair runs the suite, or deletes the claim. The recommendation follows that result: ship when the run passed, one more pass when it failed.
