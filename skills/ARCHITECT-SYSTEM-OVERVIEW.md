# Skills — System overview

> **Purpose:** Write an orientation map for the system the task is actually about. Fill every section from that system's code or docs. If a fact is not in the workspace, write `open` and name the missing source. Do not paste another product's catalog in to fill the gap.
>
> **Companions:** `ARCHITECT-WORKFLOW-ANALYSIS.md`, `LEAD-SQUAD-OWNERSHIP.md`.

## When to Use

- Someone new needs to see services, request flow, data stores, and environments before designing or changing code.
- A later skill needs a map and none exists for this system.

## Write these sections

| Section | What to record | Source |
| --- | --- | --- |
| Purpose | What the system does for a user, in a few sentences | Product doc or README in the target repo |
| Services | Name, responsibility, and owner for each service you will touch | Code layout or service catalog in the target repo |
| Request flow | Caller → edge → service → data store or downstream, for one representative call | Code, not a slide |
| Data stores | Engine, what it holds, and which service writes it | Schema or config in the target repo |
| Environments | Name, what it is for, and how a deploy reaches it | Deploy docs in the target repo |
| Cross-cutting | Auth, logging, jobs, and caches the change must respect | The conventions in the target repo |

## Rules

- Cite the file you read for each non-obvious claim.
- Do not invent hosts, accounts, namespaces, or downstream system names.
- Do not copy a map from a different product.
- Stop when the target repository is not available. Say which path is missing.

## Definition of Done

- [ ] Each section is filled from the target system, or marked `open`.
- [ ] A reader can point at the service and store a change will touch.
