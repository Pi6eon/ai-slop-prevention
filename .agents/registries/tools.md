# Tool / capability registry

Document tools agents may use. Keep schemas, auth scope, rate limits, and health
notes here as they stabilize. Default permission: **read_only**.

| Tool | Scope | Notes |
|------|-------|-------|
| Workspace file read/write | local `.agents`, `skills`, `features`, checked-out `b6s-*` | Never write secrets |
| Shell (build/test) | per-repo `mvn` / scripts | Prefer offline/`-o` when documented by BACKEND-DEVELOPMENT |
| CodeCommit pull scripts | `codecommit-pull.cmd` / `.sh` | Config in `skills/DEVOPS-CODECOMMIT-SYNC.md` |
| `gh` | GitHub only if remotes exist | Most product repos are CodeCommit |
| Browser / MCP | as available in Cursor session | Sandbox network deny by default in config |
| External APIs (APIGW, LINE, payment) | production systems | High risk — human approval; prefer read/docs over live mutate |

## Deprecations

_None yet._

## Health

Before Execute: confirm required repos exist locally; if missing, run sync skill
or stop (`prepare.on_missing`).
