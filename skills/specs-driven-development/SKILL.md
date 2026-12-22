---
name: specs-driven-development
description: >-
  Writes or reviews a spec an AI coding agent can build: a small BRD/PRD/FSD,
  or a strict BDD spec.md. Use when the user asks for a feature spec, a
  business or functional specification, spec-driven development, or a readiness
  check before coding. Do not expand a small change into a business case, and
  do not invent ROI, baselines, or personas to fill unused sections.
---

# Specs-driven development

**Winner for a small feature:** one Markdown file in the shape of [`templates/brd-prd-fsd.md`](templates/brd-prd-fsd.md), then the checks in [`templates/quality-checklist.md`](templates/quality-checklist.md).

Switch to a long business case only when the change is a new product, a spend decision, or a compliance review. Those ask for ROI, baselines, and personas. Do not invent those numbers to fill the sections. Mark a section that does not apply as not applicable, with the reason.

## Which artifact

| Ask | Use |
| --- | --- |
| Small feature an agent will implement | `templates/brd-prd-fsd.md` (BRD, then PRD, then FSD, one file) |
| Raw requirements, a PDF, or a wiki page into a strict BDD `spec.md` | [`../ARCHITECT-SPEC-DRIVEN-DEVELOPMENT.md`](../ARCHITECT-SPEC-DRIVEN-DEVELOPMENT.md) |
| Create the design deliverable set for a feature | [`../ARCHITECT-SPEC-CREATE.md`](../ARCHITECT-SPEC-CREATE.md) |
| Patch an existing deliverable | [`../ARCHITECT-SPEC-UPDATE.md`](../ARCHITECT-SPEC-UPDATE.md) |
| Per-API contract inside that set | [`../ARCHITECT-API-SPEC-TEMPLATE.md`](../ARCHITECT-API-SPEC-TEMPLATE.md) |
| Shipped code versus the design | [`../ARCHITECT-DESIGN-ALIGNMENT.md`](../ARCHITECT-DESIGN-ALIGNMENT.md) |

Depth bar for a full design analysis and for story cards: `../ARCHITECT-DESIGN-ANALYSIS-EXAMPLE.md` and `../ARCHITECT-STORY-CARDS-EXAMPLE.md`. Copy the depth, not the product example content.

## Small-feature shape

Header: title, version, date, owner, status. Then BRD, PRD, FSD.

| Part | Required |
| --- | --- |
| BRD | Problem from code, schema, or a cited source, not a guessed metric. Objective with a measurement. In and out of scope. Must-level business requirements with IDs. |
| PRD | Functional requirements with Given / When / Then, each tracing to a business-requirement ID. |
| FSD | Current behavior, desired behavior, must-not-change, and a trace back to the functional-requirement IDs. Name files, methods, error codes, and columns that already exist. |

Rules:

- Stable IDs. One fact lives in one place.
- Out of scope is written down.
- An unknown is `open`, with what blocks development. Do not invent an error code, URL, or baseline.
- Every Must requirement has an observable acceptance check.
- The three parts do not contradict each other.

## Readiness

Run `templates/quality-checklist.md`. A draft is ready to develop when an agent can change the named code without inventing behavior. It is not ready when an open item blocks that change. Draft status still needs a human to accept it. Passing this check is not production approval.
