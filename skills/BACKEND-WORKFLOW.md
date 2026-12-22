# Skills — Backend workflow

> **Purpose:** The path from a spec to a release for one feature. Use it with `BACKEND-DEVELOPMENT.md`. Do not copy ticket ids, image tags, or config keys from another feature.
>
> **Companions:** `ARCHITECT-SPEC-CREATE.md`, `BACKEND-CODE-REVIEW.md`, `DEVOPS-RELEASE-PREP.md`, `load-testing/DEVOPS-LOADTEST.md`.

One feature is not releasable until code, config, data changes, version, sanity checks, and a rollback note exist.

## Steps

1. **Read the spec.** List impact, dependencies, and open questions. Do not start coding on a guess.
2. **Split the work.** One card is one outcome. Trace each card to a requirement. Branch from the name the team already uses. Do not invent a ticket id.
3. **Implement.** Follow `BACKEND-DEVELOPMENT.md`. Match the patterns already in the target repository.
4. **Review.** `BACKEND-CODE-REVIEW.md` before the change is called ready. Security-sensitive changes also use `SECURITY-REVIEW.md`.
5. **Prepare the test environment.** Config keys, endpoint-registry rows, and secrets are named, not valued, in the notes. The real values stay in the secret store.
6. **Prepare the release package.** Image tag or build id, config diff, data scripts, rollback, and a sanity checklist. Scripts must be idempotent or say they are not.
7. **Load test** when the change is on a hot path. Use `load-testing/DEVOPS-LOADTEST.md`. Attach the dashboard, not a recollection of it.
8. **Demo** only what the tests or the running environment showed.
9. **Logs.** A failure log names the operation and a correlation id. It does not contain secrets or personal data.
10. **Hand off.** The release note lists what changed, how to tell it worked, and how to undo it. See `DEVOPS-RELEASE-PREP.md`.

## Pre-production script checklist

| Item | Done when |
| --- | --- |
| Config | Keys and which environment they belong to are listed. No secret value is in the doc. |
| Endpoint registry | New rows have a duplicate check and a way to verify them. |
| Data change | Forward and backward steps are written, or the change is marked irreversible with a human approval. |
| Version | The build id matches the commit that was reviewed. |
| Cache | If a cache must be cleared, the command and the expected result are written. |

## Definition of Done

- [ ] Open questions from step 1 are answered or still marked open.
- [ ] Tests the repository already has were run, and the result is recorded.
- [ ] Review is done, or the blocker is named.
- [ ] Release notes do not contain a secret, a personal identifier, or an invented host.

## Guardrails

- Do not put a secret value in source, a ticket, or this repository.
- Do not reuse another feature's sample ids, log lines, or SQL.
- If the spec and the code disagree, stop and record which one you read.
