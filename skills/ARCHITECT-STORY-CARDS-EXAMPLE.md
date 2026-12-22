# Story cards — depth bar

> **Purpose:** The bar for implementation cards. This is a checklist, not a backlog from another product.
>
> **Companions:** `ARCHITECT-SPEC-CREATE.md`, `ARCHITECT-DESIGN-ANALYSIS-EXAMPLE.md`, `QA-TEST-REVIEW.md`.

## Each card

| Field | Required |
| --- | --- |
| Title | One outcome, not a list of tasks |
| Trace | The requirement id it implements |
| Story | As a role, I want, so that |
| Acceptance | Given / When / Then, observable |
| Independent test | How to prove this card without the rest of the feature |
| Out of scope | What this card will not do |
| Dependencies | Other cards or systems it needs first |

## Rules

- Do not invent story points. If the team has a scale, use it and write the reason for the number. If it does not, leave points `open`.
- Do not invent a ticket id, a sprint, or an assignee.
- Cards, tests, and the spec must not contradict each other.

## Definition of Done

- [ ] Every Must requirement in the spec has at least one card.
- [ ] Every card traces back to a requirement.
- [ ] Acceptance checks can be executed without inventing behavior.
