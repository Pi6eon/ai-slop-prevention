# Skills — TrueApp Squad & Ownership Infos

> **Purpose:** A reusable reference for **who owns what** and **how work is
> governed** across the TrueApp CommonBE platform — the ownership-domain map,
> the roles at play, the RACI/escalation path, and the AI-SDLC/CAB governance
> gates. Use it to find the right owner/reviewer and the right approval for a
> change.
>
> **Important:** This file intentionally does **not** hardcode people's names.
> Per `steering/user-identity.md`, author/owner attribution comes from the user
> — if a name is needed and unknown, **ask** ("Who should I use as the owner /
> 'changed by'?"). Fill the **roster template** below for your team and keep the
> domain map (which is derived from the codebase) as the stable part.
>
> **Companions:**
> - `ARCHITECT-SYSTEM-OVERVIEW.md` — the system these squads own.
> - `DEVOPS-DEPLOYMENT.md` — the CAB gates referenced here.
> - Governance: `steering/ai-sdlc.md`, `steering/aidlc-decisions-approval.md`, `steering/aidlc-release-notes.md`, `steering/user-identity.md`.

## When to Use

- Deciding who should review/approve a change, or who to escalate an issue to.
- Onboarding: understanding how the service portfolio is divided.
- Filling release-note / changelog attribution (respecting `user-identity.md`).

## Ownership domains (derived from the codebase — stable)

Squads own **domains**, not single repos. The mapping below comes from the
service portfolio (`steering/structure.md`); assign a squad name per domain in
the roster.

| Domain | Services (repos) | Typical downstream |
|--------|------------------|--------------------|
| **Platform / Framework** | `framework-core`, `core`, `core-scheduler`, `proxy`, `authproxy`, `nginx`, `fluentd`, `mockup` | — (shared libs, gateways, infra) |
| **Identity & Profile** | `authen`, `profile`, `profile-management`, `webauth` | APIGW → CRM/INTX |
| **Rewards & Engagement** | `reward`, `campaign`, `cmpstatistics`, `gift`, `utility`, `waitingroom` | APIGW, AppsFlyer (utility) |
| **Packages & Subscription** | `package`, `querypackage`, `subscriptionpackage`, `category`, `nontel`, `nontelco` | APIGW → OM/ESB |
| **Payment** | `payment`, `promise2pay`, `cms-payment` | APIGW → payment rails |
| **Data & Insight** | `statistics`, `cust-segment`, `feedback`, `report` | — |
| **Channels (LINE)** | `lineoa`, `line-api`, `line-biz-open-api`, `line-worker`, `line-web` | LINE Messaging API |
| **CMS / Content** | `cms-api`, `cms-backend` | — |
| **Frontend / Web** | `web-package`, `web-insufficient`, `lite-web`, `line-web` | the BFF services above |

> Legacy `ESVAPI/upsell/*` is being migrated into the Packages/Payment domains
> (`steering/tech.md` migration map).

## Roles (the "co-working" model)

| Role | Focus | Primary skills |
|------|-------|----------------|
| Kiro Staff Engineer | Orchestration, cross-cutting quality | `README.md`, `CREATE-/ARCHITECT-SPEC-UPDATE.md` |
| Backend Staff Engineer | Service implementation & patterns | `BACKEND-DEVELOPMENT.md`, `BACKEND-CODE-REVIEW.md` |
| Frontend Staff Engineer | App ⇄ BFF contract, web/mobile | `FRONTEND-API-CONTRACT.md` |
| DevOps Staff Engineer | Build/deploy/observe/perf | `DEVOPS-DEPLOYMENT.md`, `DEVOPS-OBSERVABILITY.md`, `load-testing/DEVOPS-LOADTEST.md`, `DEVOPS-CODECOMMIT-SYNC.md` |
| Security Staff Engineer | Auth, secrets, PII, exposure | `SECURITY-REVIEW.md` |
| Tech Lead / SA / PO / BA | Design approval, scope, priorities | `steering/aidlc-decisions-approval.md` |

## RACI (per change) — template

| Activity | R (does) | A (accountable) | C (consulted) | I (informed) |
|----------|----------|------------------|----------------|--------------|
| Design / analysis | Backend SE | Tech Lead | SA, PO | Squad |
| Implementation | Backend SE | Tech Lead | — | QA |
| Code review | Peer SE | Tech Lead | — | — |
| Security review | Security SE | Security SE | Tech Lead | — |
| Deploy UAT/PREPROD/PROD | DevOps SE | Tech Lead / CAB | SA | Squad, Ops |

Fill R/A/C/I with real people via the roster; don't hardcode names here.

## Escalation path

```
Engineer → Squad Tech Lead → Solution Architect (SA) → Architecture Forum
                                   │
                             Product Owner (PO) → Business stakeholder (BA)
Production incident → on-call → Tech Lead → SA/Ops (see DEVOPS-INCIDENT-INVESTIGATION.md)
```

## Governance gates (AI-SDLC)

- **Design decisions & approval:** `steering/aidlc-decisions-approval.md`.
- **Release notes / attribution:** `steering/aidlc-release-notes.md` + `steering/user-identity.md` — "changed by" is always the real author, never a machine id or default; **ask if unknown**.
- **Change control (deploy):** UAT = team; PREPROD = Minor CAB; PROD = CAB + HOTO + maintenance window (`DEVOPS-DEPLOYMENT.md`).

## Roster template (fill per team — respects user-identity.md)

> Keep the *actual* current identity in `steering/user-identity.md` / your team
> wiki. This table is a shape to copy; leave `<…>` until a real name is provided.

| Domain | Squad name | Tech Lead | Backend SE | Frontend SE | DevOps SE | Security SE | PO | SA |
|--------|-----------|-----------|-----------|-------------|-----------|-------------|----|----|
| Platform / Framework | `<squad>` | `<name>` | … | … | … | … | … | … |
| Identity & Profile | `<squad>` | `<name>` | … | … | … | … | … | … |
| Rewards & Engagement | `<squad>` | `<name>` | … | … | … | … | … | … |
| Packages & Subscription | `<squad>` | `<name>` | … | … | … | … | … | … |
| Payment | `<squad>` | `<name>` | … | … | … | … | … | … |
| Data & Insight | `<squad>` | `<name>` | … | … | … | … | … | … |
| Channels (LINE) | `<squad>` | `<name>` | … | … | … | … | … | … |
| CMS / Content | `<squad>` | `<name>` | … | … | … | … | … | … |
| Frontend / Web | `<squad>` | `<name>` | … | … | … | … | … | … |

## Guardrails

- **Never fabricate a person's name or attribution.** Ask; then remember it for the session (`steering/user-identity.md`).
- The **domain map is code-derived** and stable; the **roster is team data** — keep them separate so the map stays correct even when people change.
- Ownership is by domain; a change spanning domains needs each affected Tech Lead in the loop.

## Quick reference

- Find the owner: match the touched repo → **domain** → roster row.
- Approvals: `steering/aidlc-decisions-approval.md`; deploy gates: `DEVOPS-DEPLOYMENT.md`.
- Identity rule: `steering/user-identity.md`.
