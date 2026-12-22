# Skills — Tasks: Bullet / Number Stepper

> **Purpose:** A convention for breaking any piece of work into an **ordered,
> checkable stepper** — numbered phases, bulleted sub-steps, explicit
> dependencies, and a per-step done-check — so execution is trackable, resumable
> after interruption, and reviewable. It's the format the other playbooks
> (`DEVELOPMENT`, `DEPLOYMENT`, analyses) plug their steps into.
>
> **Companions:**
> - `ARCHITECT-STORY-CARDS-EXAMPLE.md` — the story-point/card breakdown this refines into steps.
> - `BACKEND-DEVELOPMENT.md` / `DEVOPS-DEPLOYMENT.md` — contracts whose steps use this format.
> - `ARCHITECT-SPEC-CREATE.md` — produces the plan this decomposes.

## When to Use

- Any task that takes more than a couple of steps: a feature, a refactor, a
  migration, a deploy, an investigation. Make the stepper **before** executing.

## The format

**Numbered phases (`1, 2, 3…`)** for ordered stages that must happen in
sequence. **Bulleted sub-steps (`-`)** for the concrete actions inside a phase.
**Checkboxes (`- [ ]`)** for anything you will tick off as you go.

```markdown
## <Goal in one line>

### 1. <Phase name>  — depends on: none
- [ ] <atomic action — verb + object>
- [ ] <atomic action>
  - note: <constraint / file / command>
- ✅ Done when: <observable check>

### 2. <Phase name>  — depends on: #1
- [ ] <action>
- ✅ Done when: <observable check>
```

Rules:
- **One action per bullet**, phrased as verb + object ("Add `@Value` default for `x`", not "config").
- **Number only what is ordered**; use bullets for parallel/unordered sub-steps.
- **Declare dependencies** on each phase (`depends on: #n`) so parallelizable work is visible.
- **Every phase ends with a `Done when:`** — an observable check (build green, endpoint returns S, row exists), not "looks done".
- **Keep steps atomic and resumable** — each should be completable and verifiable on its own so an interrupted run can pick up mid-stepper.
- Mark steps complete **as you finish them**, never in a batch at the end.

## Decomposition contract

1. **State the goal** in one line and its definition of done.
2. **Slice into phases** along natural checkpoints (setup → data → logic → API → tests → verify → ship). Reuse the `BACKEND-DEVELOPMENT.md` contract as default phases for a code change.
3. **Expand each phase** into atomic, verifiable bullets.
4. **Add dependencies + parallelism** so order is explicit and independent work can run concurrently.
5. **Attach a `Done when:`** check to every phase.
6. **Right-size:** if a bullet hides real complexity, promote it to its own phase; if a phase has one trivial bullet, fold it up. Aim for phases that are independently reviewable.

## Worked example (a small feature)

```markdown
## Add GET /v1/items/{id}

### 1. Config — depends on: none
- [ ] Add configuration defaults and a feature flag
- ✅ Done when: the service starts with the flag off and behavior is unchanged

### 2. Endpoint layer — depends on: #1
- [ ] Call the downstream through the platform HTTP client
- [ ] Register the route in the endpoint registry (deploy note)
- ✅ Done when: a unit test stubs the call and returns a URL

### 3. Transaction and controller — depends on: #2
- [ ] Read-through cache, then the downstream, then the documented fallback
- [ ] The response uses the platform envelope and covers the fallback
- ✅ Done when: the success path and the fallback path have tests

### 4. Verify — depends on: #3
- [ ] Run the repository's tests for the touched classes
- [ ] On Windows, follow the temporary Surefire locale safeguard in
      `BACKEND-DEVELOPMENT.md` and prove the build file is restored afterward
- [ ] Remove temp files
- ✅ Done when: the build is green and no stray artifacts remain
```

## Relationship to the todo tool

When running in Kiro, mirror the stepper into the session task list (one entry
per phase) and tick phases off as they complete — the written stepper is the
plan of record; the task list is the live tracker. Keep them in sync.

## Guardrails & lessons

- **Plan before doing.** Write the stepper first; it catches missing dependencies and hidden work early.
- **Verifiable > vague.** A step without a `Done when:` isn't a step, it's a wish.
- **Don't pre-check.** A box is ticked only when its check actually passes.
- **Resumability is the point** — after an interruption you should be able to re-read the stepper and know exactly the next unchecked, dependency-satisfied step.
- Keep it lightweight — the stepper serves the work, not the other way around.

## Definition of Done (a stepper)

- [ ] Goal + overall done-definition stated.
- [ ] Ordered phases numbered; unordered sub-steps bulleted.
- [ ] Dependencies declared; parallelizable work visible.
- [ ] Every phase has an observable `Done when:`.
- [ ] Steps are atomic and resumable; mirrored into the live task list.

## Quick reference

- Default code-change phases: `BACKEND-DEVELOPMENT.md` (discover → config → refactor → code → tests → verify).
- Card-level sizing/estimation: `ARCHITECT-STORY-CARDS-EXAMPLE.md`.
