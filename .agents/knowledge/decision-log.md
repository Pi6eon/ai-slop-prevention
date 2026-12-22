# Decision log

Append-only. Newest first.

| Date | Decision | Why | By | Rejected alternatives |
|------|----------|-----|----|------------------------|
| 2026-12-22 | Remove product-specific names, hosts, remotes, and example backlogs from the workflow repo | The playbooks still pointed at a system that is not in this repository | cleanup | Leaving them as a "reference system" |
| 2026-12-22 | This repo is the AI Agent Workflows library, with one canonical skill per pillar | The tree had mixed drafts of the same skills | cleanup | Keeping every draft |
| 2026-11-25 | Auto-scaffold `.agents/PROMPT.md` via the lead skill | Routing still has to run when the starter is not pasted | agent bootstrap | Requiring a manual paste every time |
| 2026-11-25 | Keep `.agents/` separate from `skills/` | Orchestration is not a domain playbook | agent bootstrap | Merging task state into `skills/` |
| 2026-11-25 | Route each task to one principal or distinguished role | One worker, one duty | agent bootstrap | One generic persona for every prompt |
| 2026-11-25 | Memory disabled by default | Personal data does not belong in agent memory unless the user opts in | config defaults | Opt-out memory |
