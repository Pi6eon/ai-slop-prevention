# Digest — Default values & configurations

## Five principles

1. **Strict first, relax later** — risk, permission, memory start tight.
2. **Every value has an owner and reason** — else use handbook defaults.
3. **One value, one source** — `config/agent-workflow.config.yaml` only.
4. **Per environment** — dev / staging / prod blocks in that file.
5. **Config change = code change** — review, eval, changelog.

## Where numbers live

Do not copy timeouts/retries into prompts. Read:

` .agents/config/agent-workflow.config.yaml `

Notable safe defaults already applied:

| Area | Default |
|------|---------|
| clarify ambiguous | true |
| unsure triage | round_up |
| high risk | wait_for_human (24h then cancel) |
| default permission | read_only |
| LLM / tool timeout | 60s / 30s |
| max parallel / steps | 4 / 10 |
| temperature | 0.2 |
| gate max tries | 3 |
| lower standard on deadline | **false** |
| retry | 3, exp backoff, only timeout/429/5xx |
| circuit breaker | 5 fails → open 60s |
| memory | **disabled**, consent required |
| redact PII in logs | true |
| eval min cases | 20 |
| rollout | shadow → 5% → 25% → 100% |

Tune from **2–4 weeks of traces**, not intuition.
