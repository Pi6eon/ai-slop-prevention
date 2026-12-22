---
name: quorum-review
description: >-
  Runs an eager producer and three diligent reviewers, then recommends ship or
  a specific repair under a 2-of-3 rule with a critical-fail veto. Use for
  production code, money, safety, legal, medical, irreversible decisions,
  customer-facing delivery, or any deliverable whose cost of being wrong
  exceeds three extra reviews.
---

# Quorum Review

The producer does the work and recommends one result. Three reviewers check that result independently. Two of three may accept a claim. A critical fail still blocks it. A majority is a recommendation to the producer, and shared model family or shared sources can share the same error.

One model playing three roles is a self-review. Say so. Use `slop-audit` for a single-model repair. Use this panel when the cost of being wrong is high.

Role prompts: [prompts.md](references/prompts.md). Orchestrators may validate payloads with [task-contract.schema.json](schemas/task-contract.schema.json), [review-result.schema.json](schemas/review-result.schema.json), and [completion-report.schema.json](schemas/completion-report.schema.json).

## Roles

| Role | Eager work |
| --- | --- |
| Producer | Deliver the artifact. Lead with the recommendation, the reason, and the one switch condition. |
| Fact reviewer | Open the sources and recompute the numbers. Recommend ship, or the exact correction. |
| Completeness reviewer | Match every requested item, including the latest task change. Recommend the missing edit. |
| Red-team reviewer | Test the recommendation against the strongest countercase. Recommend keep, or name the switch. |

Prefer three model families. With one family, use separate sessions and the three prompts. Round one hides the other verdicts. On an A/B choice, swap the order. If the winner flips, decide from the evidence.

A calculator, a test, or a primary source settles a measurable claim. The vote records that check.

## Workflow

1. Lock the request before drafting: objective, deliverables, acceptance criteria, and critical-fail conditions. Include later user changes in that request.
2. Give every role the same evidence. Include the sources, not only the producer's conclusion.
3. The producer drafts alone and leads with the recommendation.
4. Each reviewer returns PASS, FAIL, or UNCERTAIN per material claim, plus the exact edit.
5. The producer writes that edit into the deliverable for every failed claim and every accepted task change. A review note, dissent appendix, or fix list that leaves the artifact unchanged is unfinished. Cap ordinary revisions at two.
6. Verify the edited deliverable again. Interrogate the impacts of the edit and update any dependent part it made stale. Prove the edit by doing the same behavior the user does. A PASS from before the edit, a different test, or a vote without that behavior's result does not finish the task.
7. If a claim is still open, run one decisive test or open one decisive source, write the result into the deliverable, then recommend.
8. After delivery, keep that artifact where the work lives. Write the reflection and the feedback on it. A vote with no saved artifact is unfinished.

## Decision

| Reviewer result | Producer does this |
| --- | --- |
| PASS 3–0, and the latest edit has a new check result | Ship the claim. |
| PASS 2–1, no critical fail | Repair the dissent in the artifact, or show evidence the finding is wrong. Ship only after a new check result on that edit. |
| PASS 1–2 or 0–3 | Revise that claim in the artifact, then verify the revision. |
| Any critical fail | Repair it, or show evidence the finding is wrong. Verify the result before shipping. |
| Two or more UNCERTAIN | Run one decisive test or open one source, then recommend. |
| Empty or "it depends" | Ask that reviewer once for a ship-or-edit recommendation. A second empty review counts as FAIL. |
| Style split | Use the locked criteria and recommend one version. |

## Critical fails

A vote cannot wave these through:

- A serious safety, legal, privacy, or security violation.
- An unauthorized action.
- Fabricated or materially misrepresented evidence, citation, or test.
- A material factual or numerical error.
- A missing mandatory human approval.
- An unresolved critical defect.
- A completion claim with no artifact.

ABSTAIN is not a PASS. Fewer than two usable PASS reviews means revise or escalate.

## After the gates

Score only claims that passed the gates. Points do not repair a critical fail.

| Gate | Weight |
| --- | --- |
| Correctness | 40 |
| Completeness | 25 |
| Evidence | 20 |
| Usability | 15 |

Code ships when its tests pass. Money figures ship when they recalculate. Safety-critical claims ship with no critical fail.

## When to change course

- Two revisions produced no decisive test or source: escalate with the dissent, and include the closest finished version.
- All three reviewers FAIL: change the approach and produce a new recommendation.
- The request itself is the problem: return it to the owner with one recommended restatement. Leave the old goal unreplaced until the owner accepts it.
