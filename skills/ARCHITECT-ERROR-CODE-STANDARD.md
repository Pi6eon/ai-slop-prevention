# Skills — Error-code standard

> **Purpose:** Keep error codes traceable to a registry that already exists. This file does not publish code ranges for any product.
>
> **Companions:** `ARCHITECT-API-SPEC-TEMPLATE.md`, `FRONTEND-API-CONTRACT.md`, `specs-driven-development/SKILL.md`.

## Rules

1. Use only a code that already exists in the target system's registry. Cite the file, table, or document the code came from.
2. If that registry is not in the workspace, mark the code `open` and name the missing source. Do not invent a prefix, a range, or a number.
3. One failure gets one code. Do not reuse a code for a different failure.
4. Keep business failures, technical failures, and validation failures distinct when the target system already distinguishes them.
5. The spec, the API contract, the implementation, and the tests must use the same code for the same failure.

## Definition of Done

- [ ] Every new or changed error cites a registry entry, or is marked `open` with what blocks it.
- [ ] No code was copied from an unrelated system.
