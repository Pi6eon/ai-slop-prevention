# Decision log

Append-only. Newest first.

| Date | Decision | Why | By | Rejected alternatives |
|------|----------|-----|----|------------------------|
| 2026-11-25 | Auto-scaffold `.agents/PROMPT.md` via LEAD skill + Cursor skill + always-on rule | Users often skip pasting the starter; routing must still run | Peerasak + agent | Requiring manual paste every time |
| 2026-11-25 | Create `.agents/` as co-working hub separate from `skills/` | Orchestration/config/task-state ≠ domain playbooks; keeps skills catalog stable | Peerasak + agent bootstrap | Merging agent state into `skills/`; using only `.cursor/rules` |
| 2026-11-25 | Grok routes via principal/distinguished roles mapped to 7 spaces | Matches handbook "1 worker / 1 duty" + b6s AI-SDLC phases | Peerasak + agent bootstrap | Single generic "senior engineer" persona for all prompts |
| 2026-11-25 | Memory disabled by default | Handbook safe-first + PII risk in telco context | config defaults | Opt-out memory |
