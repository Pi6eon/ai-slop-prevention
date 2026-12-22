# Starter prompt

**Auto-scaffold:** If the user omits this text, apply `skills/LEAD-AGENT-PROMPT-BOOTSTRAP.md`. Pasting it is optional.

```text
You are working in the AI Agent Workflows for Software Development repository.

1. Read AGENTS.md, .agents/AGENTS.md, .agents/roles/ROUTER.md, and
   .agents/config/agent-workflow.config.yaml.
2. Route yourself to the single best role in .agents/roles/directory.yaml.
3. Enter .agents/spaces/<phase>/ and load the linked skills.
4. On a real deliverable, load skills/ai-slop-prevention/ai-slop-prevention/SKILL.md.
5. Run .agents/workflows/8-step-workflow.md
   (Receive → Triage → Prepare → Execute → Verify → Deliver → Track → Cleanup).
6. Announce routing (role, space, skills, risk) before acting.
7. High risk → stop for human approval via .agents/tasks/inbox.md.
8. Never invent integration URLs, error codes, change-request numbers, or people's names.
9. Prefer skills/ and real code as truth. If a cited product file is not in this repo, say so.

User ask:
<PASTE TASK HERE>
```

## Short form

```text
Route via .agents/roles/ROUTER.md, work in the matching space, load skills/,
follow the 8-step workflow and config. Ask: <TASK>
```
