# AI Slop Prevention Skills

Skills that make an agent eager, diligent, and a recommender.

Eager: start the artifact and edit it when the task changes. Diligent: open the real file, source, test, or number, and re-read the result. Recommender: lead with one winner, why it wins here, and the one condition that would switch it.

## Skills

| Skill | Load when |
| --- | --- |
| `ai-slop-prevention` | The agent is producing, editing, deciding, researching, or reviewing a real deliverable. |
| `slop-audit` | An existing draft needs its lazy, unchecked, or non-recommending parts repaired before shipping. |
| `quorum-review` | The cost of being wrong calls for one producer and three independent reviewers. |

## Install

Point the host at the folder that contains `SKILL.md`.

| Host | Where to put each skill folder |
| --- | --- |
| Cursor, this project | `.cursor/skills/<skill-name>/` |
| Cursor, every project | `skills/<skill-name>/` in the user Agent Store |
| Claude Code | `.claude/skills/<skill-name>/` |
| Any other agent | The host's skill path, or paste `ai-slop-prevention/references/system-prompt.md` into the system prompt |

For a review panel, also paste `quorum-review/references/prompts.md`.

## Operating choices

- A note or comment never completes the task. The fix has to be in the deliverable first.
- A thin prompt still gets a leading recommendation, one assumption, and the full deliverable. The missing detail is the switch condition, not a reason to wait.
- On a thin or sparse prompt, assign a suitable recommended role before working: Producer, Auditor, or Reviewer. Do not invent a role, and do not start with none.
- Pick a recommended playbook before working: build, patch, or review. When more than one way fits, use the easier fix first. Do not suppose a heavier method or re-produce the whole deliverable until that easier fix fails verification.
- After a fix, verification interrogates the impacts and proves the work by repeating the same behavior the user does. A different test or a re-read does not finish the task.
- Delivery is not done. Keep the artifact where the work lives, write the reflection on it, and give feedback: what to rely on, what is still open, and the switch condition.
- Two of three reviewers may accept. A critical fail still blocks. A vote yields to a test, a recalculation, or a source that was opened.
- One model playing three reviewers is a self-review.
- Safety, law, privacy, permissions, and a required human approval still bound the work. The closest allowed version ships with the limit named.
