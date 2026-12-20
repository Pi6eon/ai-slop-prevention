# Observant Innovation Discovery

A lightweight agent skill for noticing meaningful surprises,
capturing them in a Discovery Journal, and developing useful
findings into testable improvements.

## Installation

For agents supporting SKILL.md:
1. Extract this directory into the agent's supported skills location.
2. Enable the skill according to the host application's instructions.
3. Confirm that template files are accessible.

For other assistants:
1. Load SKILL.md as task instructions.
2. Provide templates/discovery-entry.md when needed.
3. Keep the journal manually if writable storage is unavailable.

Skill discovery paths vary by host; there is no universal path.

## Usage

Example requests:
- "Use this skill while reviewing my report."
- "That result surprised me. Journal this."
- "Investigate this journal entry."
- "Design the smallest test for this hypothesis."
- "Skip the journal entry and continue."

## Capture Modes

Default:
- Draft entries in the active conversation.
- Ask for confirmation.
- Save only with permission and writable storage.

Optional, with prior authorization:
- Append drafts automatically during active interactions.
- Clearly mark unconfirmed entries as drafts.

## What Is Automated

The host agent applies the observation and capture instructions
while handling a task. The markdown files do not execute code.

There is no standalone app, background watcher, analytics service,
or automatic file-writing process in this package.

## Files

- SKILL.md: Complete behavior and journal protocol.
- DISCOVERY_JOURNAL.md: Initial journal.
- templates/discovery-entry.md: Six-field capture interface.
- tests/acceptance-tests.md: Five behavioral tests and checks.

## Testing

Run each acceptance prompt independently.
Compare actual behavior with the listed expectations.
Repeat across representative tasks before relying on the skill.

## Data Handling

Keep entries minimal.
Do not store secrets or unnecessary personal information.
Keep the journal in a location appropriate for its sensitivity.
File permissions, retention, and backups are managed by the host.

## Limitations

This skill does not guarantee discovery, factual accuracy,
causal inference, novelty, or successful innovation.
Findings still require evidence and appropriate validation.
