# Skills — Ownership

> **Purpose:** Decide who reviews a change without hardcoding people or another company's service list. Domains below are a shape. Rename them to match the target system, and fill names only when the user gives them.
>
> **Companions:** `ARCHITECT-SYSTEM-OVERVIEW.md`, `DEVOPS-DEPLOYMENT.md`, `LEAD-SQUAD-UNIVERSE-MAP.md`.

## When to Use

- A change needs an owner, a reviewer, or an approval.
- A release note needs an author and nobody has been named.

## Domain map

Replace these rows with the target system's domains. Do not leave another product's repositories in the table.

| Domain | What belongs here |
| --- | --- |
| Platform | Shared libraries, gateways, jobs, proxies |
| Identity | Authentication and profile |
| Commerce | Catalog, orders, payments |
| Engagement | Campaigns and rewards, if the product has them |
| Channels | Client apps and messaging |
| Content | CMS and editorial tools |
| Data | Reporting and segmentation |

## Roles

| Role | Focus | Primary skills |
| --- | --- | --- |
| Staff Engineer | Cross-cutting quality | `README.md`, `ARCHITECT-SPEC-CREATE.md`, `ARCHITECT-SPEC-UPDATE.md` |
| Backend engineer | Implementation | `BACKEND-DEVELOPMENT.md`, `BACKEND-CODE-REVIEW.md` |
| Frontend engineer | Client-to-server contract | `FRONTEND-API-CONTRACT.md` |
| DevOps engineer | Build, deploy, observe, load | `DEVOPS-DEPLOYMENT.md`, `DEVOPS-OBSERVABILITY.md`, `load-testing/DEVOPS-LOADTEST.md`, `DEVOPS-SOURCE-SYNC.md` |
| Security engineer | Auth, secrets, personal data | `SECURITY-REVIEW.md` |
| Tech lead / product owner | Scope and approval | `LEAD-PHASE-PIPELINE.md` |

## RACI

| Activity | Responsible | Accountable | Consulted | Informed |
| --- | --- | --- | --- | --- |
| Design | Implementing engineer | Tech lead | Product owner | The squad |
| Implementation | Implementing engineer | Tech lead | — | QA |
| Code review | Peer | Tech lead | — | — |
| Security review | Security engineer | Security engineer | Tech lead | — |
| Deploy | DevOps engineer | Tech lead or change board | Architect | Operations |

Do not type a person's name into this file. Ask who the owner is, then use that answer for the session.

## Escalation

```text
Engineer → tech lead → architect
                │
          product owner → business owner
Production incident → on-call → tech lead → operations
(see DEVOPS-INCIDENT-INVESTIGATION.md)
```

## Gates

- Design approval is a named person, not an implied one.
- "Changed by" is the human author. If unknown, ask. Do not invent a name.
- Environment promotion follows `DEVOPS-DEPLOYMENT.md`. Production needs a human approval.

## Roster

Copy this out of the repo into the team wiki. Leave the angle brackets until a name is confirmed.

| Domain | Squad | Tech lead | Engineers | DevOps | Security | Product |
| --- | --- | --- | --- | --- | --- | --- |
| | `<squad>` | `<name>` | | | | |

## Guardrails

- Never fabricate a name.
- Keep the domain map and the roster separate so people can change without rewriting the map.
- A change that crosses domains needs each affected tech lead.

## Definition of Done

- [ ] The change names an owner, or the owner is `open`.
- [ ] No name in the deliverable was guessed.
