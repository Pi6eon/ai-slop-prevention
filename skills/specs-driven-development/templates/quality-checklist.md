# Spec quality checklist

Use this after the small-feature BRD / PRD / FSD in `brd-prd-fsd.md`, or before calling a longer specification ready for an agent.

For a small change, baseline, cost, ROI, and persona lines are often not applicable. Mark them not applicable and say why. Do not invent the numbers.

## BRD

- The problem is supported by evidence (code, schema, ticket, or a named source).
- Objectives are measurable, time-bound, and owned, or explicitly not applicable.
- Scope, exclusions, constraints, and major risks are explicit.
- Business acceptance is distinct from post-launch benefit realization.

## PRD

- Users, problems, journeys, and product boundaries are clear.
- Every requirement is necessary and linked to a business requirement or an obligation.
- Acceptance criteria are observable and testable.
- Permissions, edge cases, and failure behavior are covered or marked open.
- Release priority and non-goals are explicit.

## FSD

- Workflows, rules, states, schemas, and interface contracts are precise enough to implement.
- Validation, concurrency, duplicates, and partial failure are addressed or marked open.
- Authorization and data-lifecycle behavior are specified where the change touches them.
- Non-functional requirements are measurable under stated conditions, or marked not applicable.
- QA can derive tests without inventing missing behavior.

## Agent readiness

- The agent is pointed at the approved version of the spec.
- Repository context, allowed changes, and verification commands are supplied, or the missing repo is named as a blocker.
- Consequential ambiguities are resolved or marked as blockers.
- Approval boundaries and stop conditions are explicit.
- The agent must show verification evidence, not only a claim.
- A human still accepts the draft and any production release.

A spec is ready when it is consistent, traceable, testable, versioned, and explicit about what is still open.
