---
name: specs-template
description: >-
  Creates or reviews a small TrueApp BRD, PRD, and FSD an agent can build.
  Use when writing a feature spec, or when deciding whether a draft in specs/
  is ready to develop. Do not expand a small change into a full business case.
---

# Specs template

**Winner:** the small-feature rule in `BRD, PRD and FSD Templates for AI Coding Agents - Cluade.md`, checked with section 10 of `BRD, PRD and FSD Templates for AI Coding Agents - TH AiPass.md`.

Switch to the long structures in the ChatGPT, Copilot, Meta, or full TH AiPass templates only when the change is a new product, a spend decision, or a compliance review. Those templates ask for ROI, baselines, and personas. Do not invent those numbers to fill the sections.

## Small-feature shape

Write one Markdown file. Header: title, version, date, owner, status. Then BRD, PRD, FSD.

| Part | Required |
| --- | --- |
| BRD | Problem from code or schema, not a guessed metric. Objective with a measurement. In and out of scope. Must-level business requirements with IDs. |
| PRD | Functional requirements with Given / When / Then, each tracing to a BR ID. |
| FSD | Current behavior, desired behavior, must-not-change, and a trace back to the FR IDs. Name files, methods, error codes, and columns that already exist. |

Rules, from the Claude template and TH AiPass section 10:

- Stable IDs. One fact lives in one place.
- Out of scope is written down.
- An unknown is `open`, with what blocks development. Do not invent an error code, URL, or baseline.
- Mark a section that does not apply as not applicable, with the reason. Do not paste empty ROI, stakeholder, or WCAG sections.
- Every Must requirement has an observable acceptance check.
- The three parts do not contradict each other.

## Readiness

A draft is ready to develop when an agent can change the named code without inventing behavior. It is not ready when an open item blocks that change. Draft status still needs a human to accept it. Passing this check is not production approval.

Directory review of `specs/`: `specs/REVIEW.md`.
