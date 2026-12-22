# Skills — Development Playbook

> **Purpose:** Reusable prompt template ("skill") that drives Kiro to turn a
> feature's design deliverables into **working code + unit tests** inside the
> real service repositories — configuration, refactor, coding, and tests.
>
> This is **Phase 3 (Development)** of the AI-SDLC (`/docs/ai-sdlc-process-flow.md`).
> Its exit artifact — the **verified hand-off** — is what Phase 4 (review) and
> Phase 5 (deploy) build on. See `LEAD-PHASE-PIPELINE.md` for the full chain.
>
> **Companions:**
> - `ARCHITECT-SPEC-CREATE.md` — create the design deliverables (analysis,
>   JIRA cards, use cases/tests, code specs) the first time.
> - `ARCHITECT-SPEC-UPDATE.md` — refresh/fix those deliverables.
> - `FRONTEND-API-CONTRACT.md` — the app⇄BFF contract the code must honour.
> - `LEAD-PHASE-PIPELINE.md` — where the Phase 3 output goes (Phase 4 → 5).
> - `BACKEND-CODE-REVIEW.md` — the Phase 4 review this hand-off feeds.
> - **This file** — implement them in the actual `trueapp-commonbe-*` services.

Where CREATE/UPDATE produce the `*-IMPLEMENTATION-CODE.md` / analysis specs,
this playbook takes those specs and lands real, compiling, tested changes in
the source repos under `trueapp-developments/`.

## Folder layout

```
.  (trueapp-developments/)
├── skills/
│   ├── ARCHITECT-SPEC-CREATE.md   # create the design deliverables
│   ├── ARCHITECT-SPEC-UPDATE.md   # update/fix the deliverables
│   └── BACKEND-DEVELOPMENT.md             # this file — implement them in the services
└── features/
    └── LUNAR/
        └── 2026-06_reward_privilege-onelink-service/
            └── phase3/   # the deliverables to implement (design + as-built)
```

---

## When to Use

- The design deliverables for a feature exist under
  `features/LUNAR/<feature>/` and you're ready to build it.
- You need to add configuration, refactor, write code, and add unit tests in
  one or more `trueapp-commonbe-*` services.

## Phase 3 coverage — every task lands somewhere, every benefit is earned

The Phase 3 tasks and benefits from the process flow map onto the contract below;
none is left implicit.

| Phase 3 task (`/docs`) | Where it happens here | Benefit it earns |
|---|---|---|
| Scaffold boilerplate from design (controller/transaction/endpoint/JPA) | Step 1 discover + Step 4 code, from the repo's own patterns | Less boilerplate time; consistent structure |
| Implement from design (sequence diagrams, API contracts, data models) | Step 4 code, traced to `*-IMPLEMENTATION-CODE.md` / design.md | Reduced gap between design intent and code |
| Generate unit tests from correctness properties / ACs | Step 5 tests (happy + degradation/error) | Tests aligned to the design's properties |
| Apply framework-core patterns automatically | Steps 1 & 4 (its HTTP wrappers, cache, `@TransactionLog`, `@CustomerProfile`) | Consistent framework-core usage across devs |
| Real-time design-alignment validation | Step 1 reconcile + Step 7 self-check | Deviations caught while coding, not at review |
| Debugging & framework-core problem solving | Step 6 build & verify (offline build, fix failures) | Faster onboarding; fewer stuck developers |
| **Commit & request approval** (design's Phase-3 exit) | **Step 7 hand-off** → `PHASE3-VERIFIED-OUTPUT.md` | Phase 4/5 start from verified evidence |

## The Development Contract

Follow these seven steps in order. Steps 1, 6, and 7 are what keep the change
safe and make it reviewable/deployable downstream.

1. **Discover & reconcile.** Map each target repo's *actual* structure — build
   (framework-core version, Java, Redis/test libs), package layout, the exact
   flow you're touching, the outbound-HTTP and cache patterns, and the test
   conventions. Treat the LUNAR docs as **intent**; the real code is the source
   of truth for packages, class names, and method signatures. Reconcile the two
   before writing anything.
2. **Configuration.** Add/adjust properties (with safe `@Value` defaults) and
   any constants. Prefer a feature flag so the behavior can be disabled.
3. **Refactor — only where it helps.** Reduce duplication or risk. Do **not**
   rewrite code that is already complete and covered by tests.
4. **Code.** Implement using the repo's *own* patterns (its framework-core HTTP
   wrapper, its cache service, its transaction/endpoint layering) — not generic
   substitutes the design doc might assume.
5. **Unit tests.** Match the repo's JUnit/Mockito conventions; cover the happy
   path and graceful-degradation/error paths.
6. **Build & verify.** Run the real Maven build and the new tests; fix
   failures; remove any temporary files. A change isn't done until it compiles
   and its tests pass. On Windows, follow the mandatory temporary Surefire
   procedure below before any Maven goal that executes unit tests.
7. **Hand off (the Phase 3 exit).** Write `PHASE3-VERIFIED-OUTPUT.md` in the
   feature's `phase3/` folder — the verified bridge into Phase 4/5. It records: scope built,
   per-repo change inventory (files/endpoints/entities/config/flags mapped to
   design & JIRA), **verification evidence** (paste the observed
   `mvn -o clean test` result + test count, not the intended one), a
   design-alignment self-check (matches / deliberate divergences / known gaps),
   **deploy-time prerequisites** (registry rows, config/secret keys, DB
   migrations & seed rows), and residual risk / follow-up tickets. This is the
   Phase 3 output the pipeline requires — see `LEAD-PHASE-PIPELINE.md`.

### Windows-only Maven unit-test locale safeguard (mandatory)

Apply this procedure when the current OS is Windows and a Maven command will
execute unit tests, including `test`, `package`, or `verify` unless tests are
explicitly skipped.

1. Read the target module's `pom.xml` before editing it. Search the module,
   its parent POMs, and the effective POM (when inheritance is involved) for
   `<artifactId>maven-surefire-plugin</artifactId>`. Treat the plugin as existing
   even when `groupId` is omitted, because `org.apache.maven.plugins` is Maven's
   default plugin group.
2. If the plugin already exists, do **not** add, modify, or remove it. Run the
   tests with the project's existing Surefire configuration.
3. If the plugin does not exist, temporarily add the exact block below inside
   the target module's `<build><plugins>` section. If those wrapper elements do
   not exist, create them only as part of the same tracked temporary change.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <configuration>
        <argLine>-Duser.timezone=UTC -Duser.language=en -Duser.country=US</argLine>
    </configuration>
</plugin>
```

4. Record the exact temporary POM change, then run the required Maven unit
   tests. Do not claim success unless the command and observed result are
   captured.
5. In cleanup that runs whether tests pass, fail, time out, or are interrupted,
   remove **only** the plugin block and any wrapper elements added in step 3.
   Never remove or rewrite a Surefire declaration that existed before the run.
6. Re-read `pom.xml` and inspect the diff to prove the temporary change is gone
   and all unrelated/user edits are preserved. Do not use `git checkout`,
   `git restore`, or `git reset` for cleanup because they can discard concurrent
   work.

This safeguard is temporary test infrastructure, not a production POM change;
it must never be committed or included in the implementation hand-off.

---

## The Phase 3 verified output (`PHASE3-VERIFIED-OUTPUT.md`)

Emit this at the end of every Phase 3 build; it is the artifact Phase 4 reviews
against and Phase 5 gates on. Keep every claim **verified, not asserted**.

```markdown
# Phase 3 Verified Output — {feature}

- **Squad / Feature**: {SQUAD} / {feature}
- **Repos touched**: {repo(s)}
- **Build/Test evidence**: `mvn -o clean test` → {BUILD SUCCESS/FAILURE}, {N} tests {passing}
- **Framework-core**: v{x.y.z} · patterns used: {HTTP wrapper(s), cache, annotations}

## 1. Scope built (in / out)
- In: {JIRA cards / design sections implemented}
- Out (deferred): {tracked ticket(s)}

## 2. Change inventory (per repo)
| Repo | New files | Modified files | Endpoints | Config keys / flags |
|------|-----------|----------------|-----------|---------------------|

## 3. Verification evidence
- Command: `mvn -o clean test` (offline — framework-core is a private artifact)
- Result: {BUILD SUCCESS}, {N} tests, {coverage if available}
- Notes: {what the tests assert — statusType/errorCode, happy + degradation}

## 4. Design-alignment self-check
- Matches: {…} · Deliberate divergences (+reason): {…} · Known gaps: {ticket(s)}
- (Authoritative pass is Phase 4 — `ARCHITECT-DESIGN-ALIGNMENT.md`.)

## 5. Deploy-time prerequisites (→ Phase 5 Pre-Activities)
- Endpoint registry rows: {common_service_endpoint (srcSystemId, srvName) → URL/timeout}
- Config / secrets: {keys + env}
- DB migrations / seed rows: {schema, error-mapping, system-config}

## 6. Residual risk / follow-ups
- {ticket}: {what & why deferred}
```

---

## Feature: `2026-06_reward_privilege-onelink-service`

### Inputs / context sources

- Deliverables (what to build):
  `trueapp-developments/features/LUNAR/2026-06_reward_privilege-onelink-service/phase3/`
- Target source repos (where to build it):
  `trueapp-developments/trueapp-commonbe-utility` (OneLink service)
  `trueapp-developments/trueapp-commonbe-reward` (integrator)
- Additional context: `/docs`, `/skills`, and `/steering`.

### Sample Prompt

```text
Act as Backend Staff Engineer from Silicon Valley.

Develop (configuration, refactor, coding, unit tests) in:
- trueapp-developments/trueapp-commonbe-utility
- trueapp-developments/trueapp-commonbe-reward

based on the implementation details in
trueapp-developments/features/LUNAR/2026-06_reward_privilege-onelink-service/phase3,
using /docs, /skills, and /steering as additional context.

Before writing code:
1) Map each target repo's ACTUAL structure (build, packages, the affected
   flow end-to-end, outbound-HTTP + Redis/cache patterns, and test
   conventions) and reconcile it with the LUNAR docs. The docs describe
   intent; the real code is the source of truth for packages and signatures.

Then:
2) Configuration: add/adjust properties (safe defaults) and a feature flag.
3) Refactor only where it reduces risk or duplication; do NOT rewrite code
   that is already complete and covered by tests.
4) Coding: implement the integration using each repo's own patterns
   (framework-core HTTP wrapper, cache service, transaction/endpoint layers).
5) Unit tests: match the repo's JUnit/Mockito conventions; cover happy path
   and graceful-degradation/error paths.
6) Build & verify: run the Maven build + the new tests, fix failures, and
   remove any temporary files.

Report what changed per repo, what compiles/passes, and any deploy-time
prerequisites.
```

> **Tip:** Run this after the deliverables are stable (via
> `ARCHITECT-SPEC-CREATE.md`). If a service is already complete and tested,
> verify its build instead of re-writing it.

---

## Guardrails & lessons (from the OneLink build)

- **Match reality, not the doc's assumptions.** Route outbound calls through
  the repo's framework-core wrappers (`ExternalService` / `CommonBEService` /
  `APIGWService`, whose `execute(...)` takes the request body as the last arg)
  and cache through the repo's `RedisCacheService` — not a raw `RestTemplate`
  or `RedisTemplate`.
- **Internal routing is registry-based.** There is no `base-url` property; the
  URL is resolved from `(sourceSystemId, serviceName)` in the endpoint-config
  registry. Add a `serviceName` constant in code and register the mapping
  (e.g. `GenerateDeeplink` -> `POST {utility}/utility/v1/deeplink/gen`) at
  deploy time. Call this out as a prerequisite.
- **Degrade gracefully.** On any failure return `null` / omit the optional
  field (e.g. `genlink`); never break the primary response.
- **Don't touch a finished service.** The utility OneLink service already met
  the spec with 30 passing tests — it was verified, not refactored.
- **Verify with the real build (offline).** framework-core is a private
  artifact; build with `-o` against the cached `~/.m2`. In this workspace,
  long `mvn` runs get cut off in the foreground — run them as a **background
  process** and read a Maven `-l <logfile>` (then delete the log). Note that
  content search can't see git-ignored source, so read files directly.

## Prompt → outcome

| Ask | Concrete outcome per repo |
|-----|---------------------------|
| Configuration | properties + constants + feature flag |
| Refactor | targeted, low-risk only (skip complete/tested code) |
| Coding | new/changed classes matching existing patterns |
| Unit tests | JUnit/Mockito tests, happy + error paths, all green |

## Definition of Done

- [ ] Both repos compile (`mvn -o test-compile`).
- [ ] New unit tests pass (`mvn -o -Dtest=... test`).
- [ ] On Windows, any temporarily added Surefire locale plugin (and temporary
      wrappers) is removed; the original `pom.xml` plus unrelated user changes
      is preserved.
- [ ] No gratuitous changes to already-complete, tested code.
- [ ] Temp build artifacts removed.
- [ ] Deploy-time prerequisites (e.g. endpoint-registry entries) documented.
- [ ] `PHASE3-VERIFIED-OUTPUT.md` written with pasted build/test evidence — the
      Phase 4/5 hand-off is present, not just the code.

## Quick reference

- **Create** design deliverables -> `ARCHITECT-SPEC-CREATE.md`
- **Update/fix** deliverables -> `ARCHITECT-SPEC-UPDATE.md`
- **Implement** them in the services -> this file (`BACKEND-DEVELOPMENT.md`)
- **Hand off** to Phase 4/5 -> `phase3/PHASE3-VERIFIED-OUTPUT.md` (see `LEAD-PHASE-PIPELINE.md`)
- **Review** the hand-off -> `BACKEND-CODE-REVIEW.md` → `phase4/code-review-report.md`
