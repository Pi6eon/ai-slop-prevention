# Policy & guardrail registry

Enforced centrally for all roles. Config keys live in
`config/agent-workflow.config.yaml`.

## Always

1. Least privilege — default read_only; request write only for the active step.
2. No secrets in prompts, scratchpads, traces, or commits.
3. Redact PII in logs (`tracking.redact_pii: true`).
4. Do not lower quality gates for deadlines.
5. High-risk triggers → wait for human (see triage.high_risk_triggers).
6. Do not invent downstream URLs, error codes, CR numbers, or owner names.
7. Memory off unless user consents.

## Forbidden actions (agent must refuse or escalate)

- Production deploy / CAB bypass
- Mass customer-data export
- Payment capture / refund without approval
- Disabling auth, encryption, or audit
- Force-push / destructive git on shared branches
- Storing credentials in repo files

## Approval thresholds

| Risk | Action |
|------|--------|
| low | Proceed with standard gate |
| medium | Gate + optional consulted Security if auth/PII touched |
| high | Stop → `tasks/inbox.md` → human approve → continue |

## Audit

Retain audit-oriented traces per `retention_days.audit` (default 365). Trace
fields listed in config `tracking.fields`.
