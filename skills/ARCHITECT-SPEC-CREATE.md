# Skills — Create implementation deliverables

> **Purpose:** Produce the first design package for a feature: analysis, cards, tests, and an implementation note. Save them in the feature folder the task names. If no folder is named, use `.agents/artifacts/<feature>/`.
>
> **Companions:** `ARCHITECT-SPEC-DRIVEN-DEVELOPMENT.md`, `specs-driven-development/SKILL.md`, `ARCHITECT-DESIGN-ANALYSIS-EXAMPLE.md`, `ARCHITECT-STORY-CARDS-EXAMPLE.md`, `ARCHITECT-SPEC-UPDATE.md`.

## When to Use

- A feature has a spec and does not yet have the design package.
- You are starting a feature, not patching one that already has deliverables. Updates go to `ARCHITECT-SPEC-UPDATE.md`.

## Inputs

Confirm these before writing. If one is missing, mark the sections that depend on it `open`. Do not invent the path.

- The spec (BRD / PRD / FSD or `spec.md`).
- The target service repository, checked out.
- Any existing API or data notes in that repository.

## Four outputs

Write these into the feature folder. Prefix them with the feature's short name.

| Output | File suffix | What it contains |
| --- | --- | --- |
| Analysis | `SERVICE-ANALYSIS.md` | Impact, current behavior, gaps. Depth bar: `ARCHITECT-DESIGN-ANALYSIS-EXAMPLE.md` |
| Cards | `IMPLEMENTATION-CARDS.md` | One outcome per card. Depth bar: `ARCHITECT-STORY-CARDS-EXAMPLE.md` |
| Tests | `USE-CASES-TESTS.md` | Cases that trace to the cards |
| Implementation note | `IMPLEMENTATION-CODE.md` | Files to change, and setup steps that the target repo already supports |

An integration into a second service uses a second set with the caller's name as the prefix: `INTEGRATION-ANALYSIS.md`, `JIRA-CARDS.md`, `USE-CASES-TESTS.md`, `IMPLEMENTATION-CODE.md`, and `SUMMARY.md`.

## Prompt shape

```text
Implement <feature> from <spec path> in <service repository>.

Produce:
1. Impact analysis and gaps. Cite files. Mark unknowns open.
2. Implementation cards with acceptance criteria. Do not invent story points or assignees.
3. Use cases and tests that trace to those cards.
4. An implementation note: files to change and how to run the tests the repo already has.

Save under <feature folder> using the names in ARCHITECT-SPEC-CREATE.md.
Match ARCHITECT-DESIGN-ANALYSIS-EXAMPLE.md and ARCHITECT-STORY-CARDS-EXAMPLE.md.
Do not invent URLs, error codes, or owners.
```

## Rules

- One feature, one folder.
- Ground every claim in the spec or the code you opened.
- Do not reuse another feature's file names, hosts, or sample data.

## Definition of Done

- [ ] The four outputs exist and do not contradict each other.
- [ ] Every open item names what it blocks.
- [ ] The implementation note does not claim tests were run unless they were.
