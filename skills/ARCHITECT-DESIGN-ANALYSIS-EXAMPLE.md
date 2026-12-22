# Design analysis — depth bar

> **Purpose:** The bar for a design analysis. This is a checklist, not a worked example from another product. Write the analysis in the feature folder from the spec and the code you can open.
>
> **Companions:** `ARCHITECT-SPEC-CREATE.md`, `ARCHITECT-WORKFLOW-ANALYSIS.md`, `ARCHITECT-STATE-MACHINE-ANALYSIS.md`.

An analysis is deep enough to build from when every row below is present or marked `open` with the missing source.

| Section | Required |
| --- | --- |
| Problem and scope | In scope and out of scope, taken from the spec |
| Current behavior | Cited from a file and a method, or `open` |
| Desired behavior | What changes, and what must not change |
| Journey | The sequence, including the failure paths |
| Data | Tables, caches, and fields that already exist. New fields called out as new |
| API | Method, path, request, response, and errors that trace to the error-code standard |
| Concurrency | What happens with two callers, a retry, or a crash midway |
| Dependencies | Other services this change calls, each named from code |
| Open items | Anything that blocks implementation, with who can close it |

## Rules

- One fact lives in one place. Later docs link to it.
- Do not invent a URL, an error code, a metric, or an owner.
- Do not import an example from a different system to make the document look finished.

## Definition of Done

- [ ] An engineer can change the named code without guessing behavior.
- [ ] Every open item says what it blocks.
