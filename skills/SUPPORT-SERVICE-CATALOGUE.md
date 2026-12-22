# Skills — Service catalogue

> **Purpose:** Turn a confirmed symptom into one catalogue row a support agent can use. Do not invent the owner, the workaround, or the system list.
>
> **Companions:** `DEVOPS-INCIDENT-INVESTIGATION.md`, `ARCHITECT-ERROR-CODE-STANDARD.md`, `LEAD-SQUAD-OWNERSHIP.md`.

## When to Use

- Support needs a row for a symptom that is already documented.
- You are looking up an existing row, not guessing one.

## Columns

| Column | Write |
| --- | --- |
| Symptom | What the user sees, including an error code only if the registry lists it |
| Support owner | The team that takes the case. `open` if unknown |
| User impact | What the user cannot do |
| System impact | Services involved, named from code or an existing runbook |
| Channel | Where the user hit it (app, web, admin, messaging) |
| Case type | Question, incident, or informational |
| Workaround for the user | Steps that are already documented. Otherwise `open` |
| Workaround for support | Steps that are already documented. Otherwise `open` |
| Workaround for operations | Steps that are already documented. Otherwise `open` |
| What to collect | The identifiers a real case needs (no sample personal data) |

## Rules

- Read the runbook, the error registry, or the service overview before filling a cell.
- Do not copy systems, squads, or scripts from a different product.
- Do not put personal data, tokens, or passwords in the row.
- An unknown cell is `open`, not a plausible team name.

## Definition of Done

- [ ] Every filled cell cites a source, or is `open`.
- [ ] The row does not contradict the error-code standard.
