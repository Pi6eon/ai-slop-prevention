# Skills — Agent Prompt Bootstrap

> **Purpose:** Auto-scaffold the `.agents/PROMPT.md` routing preamble for any
> prompt task when the user did **not** paste it. Ensures Grok / Cursor / Kiro
> still routes to a specialist role, space, skills, and the 8-step workflow.
>
> **Companions:**
> - `.agents/PROMPT.md` — canonical starter text (source of truth for the scaffold)
> - `.agents/AGENTS.md` — project context
> - `.agents/roles/ROUTER.md` — role selection
> - `.agents/workflows/8-step-workflow.md` — execution loop
> - `.cursor/skills/trueapp-agent-prompt-bootstrap/SKILL.md` — Cursor auto-invoke skill
> - `.cursor/rules/trueapp-agents-prompt-bootstrap.mdc` — always-on project rule

## When to Use

- **Every** prompt task in `trueapp-developments` unless the user already included
  the PROMPT.md / short-form routing text.
- Meta asks about `.agents` itself still bootstrap first, then answer.

## Detection — already scaffolded?

Treat the ask as **already scaffolded** if the user message clearly includes any of:

- Reference to `.agents/PROMPT.md` or “follow PROMPT.md”
- “Route via `.agents/roles/ROUTER.md`”
- The long-form steps from `.agents/PROMPT.md` (read AGENTS + ROUTER + config…)
- An explicit routed announce already present (`**Routed role:**` …)

Otherwise → **auto-scaffold** (do not ask the user to paste PROMPT.md).

## Contract (auto-scaffold)

1. Silently treat the user text as the `User ask:` body under `.agents/PROMPT.md`.
2. Read (in order): `.agents/PROMPT.md` → `.agents/AGENTS.md` →
   `.agents/roles/ROUTER.md` → `.agents/config/agent-workflow.config.yaml`.
3. Route to **one** primary role via `roles/directory.yaml` + `personas.md`.
4. Enter `.agents/spaces/<phase>/` and load linked `skills/` playbooks.
5. Announce routing before acting (ROUTER § D format).
6. Run the 8-step workflow; high risk → `tasks/inbox.md`.
7. Proceed with the user’s original ask — do not make them rephrase.

## Sample (what the agent does internally)

```text
[auto-scaffold applied from .agents/PROMPT.md]

**Routed role:** …
**Space:** .agents/spaces/<phase>/
**Skills:** …
**Risk:** …
**Plan:** …
```

## Guardrails

- Do **not** nag the user to copy/paste PROMPT.md when bootstrap can run.
- Do **not** skip bootstrap because the ask “looks simple”.
- Do **not** invent southbound URLs, error codes, CR numbers, or people’s names.
- If `.agents/PROMPT.md` is missing, stop and report (`prepare.on_missing`).

## Definition of Done

- [ ] Scaffold applied or correctly skipped (already present)
- [ ] Routing announce emitted
- [ ] Linked space + skills loaded before domain work
