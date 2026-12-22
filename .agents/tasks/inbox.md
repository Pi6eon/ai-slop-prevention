# Human-in-the-loop inbox

Pending approvals, clarifications, and escalations. Agents **stop** high-risk
execution until a human marks an item approved.

| id | task_id | type | summary | blocking | requested_at | status | decided_by | decided_at |
|----|---------|------|---------|----------|--------------|--------|------------|------------|
| — | — | approval \| clarify \| escalate | — | — | — | open \| approved \| rejected \| answered | — | — |

## How to approve

1. Read the linked task + resume manifest.
2. Set `status` to `approved` or `rejected` and fill `decided_by`.
3. Agent continues only on `approved` (rejection → cancel / re-scope).
