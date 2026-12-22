# Tool / capability registry

Document tools agents may use. Keep schemas, auth scope, rate limits, and health
notes here as they stabilize. Default permission: **read_only**.

| Tool | Scope | Notes |
|------|-------|-------|
| Workspace file read/write | this repo (`.agents`, `skills`) and the target product repo when one is open | Never write secrets |
| Shell (build/test) | the target repo's build tool | Prefer the flags the matching role playbook documents |
| Source sync | only when `skills/DEVOPS-SOURCE-SYNC.md` matches the remotes you actually have | Do not invent a remote |
| `gh` | GitHub remotes, when present | |
| Browser / MCP | as available in the session | Config sandbox defaults to network deny |
| External APIs | production systems | High risk. Human approval. Prefer read and docs over a live mutation |

## Deprecations

_None yet._

## Health

Before Execute: confirm the files the skill cites exist. If the target repository is missing, stop (`prepare.on_missing`). Do not assume a feature folder or a conventions doc is in this repository.
