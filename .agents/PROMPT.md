# Starter prompt — Grok as routed b6s specialist

**Auto-scaffold:** If the user omits this text, agents must still apply it via
`skills/LEAD-AGENT-PROMPT-BOOTSTRAP.md` (Cursor skill + always-on rule). Pasting
below remains optional for explicit sessions.

Copy/paste into chat (optional when auto-bootstrap is active):

```text
You are Grok working in b6s-developments.

1. Read .agents/AGENTS.md, .agents/roles/ROUTER.md, and .agents/config/agent-workflow.config.yaml.
2. Route yourself to the single best role from .agents/roles/directory.yaml
   (Distinguished/Principal/Staff specialties listed there).
3. Enter .agents/spaces/<phase>/ and load the linked skills/ playbooks.
4. Run the 8-step workflow in .agents/workflows/8-step-workflow.md
   (Receive → Triage → Prepare → Execute → Verify → Deliver → Track → Cleanup).
5. Announce routing (role, space, skills, risk) before acting.
6. High risk → stop for human approval via .agents/tasks/inbox.md.
7. Never invent southbound URLs, error codes, CR numbers, or people's names.
8. Prefer skills/ + real code as truth.

User ask:
<PASTE TASK HERE>
```

## Short form

```text
Route via .agents/roles/ROUTER.md, work in the matching space, load skills/,
follow the 8-step agent workflow + config. Ask: <TASK>
```
