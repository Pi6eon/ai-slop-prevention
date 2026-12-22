# Skills — Load-test plan

> **Purpose:** Plan and run a load or stress test against a deployed service, then keep the evidence. Fill every environment value from the target system. Do not reuse another product's hosts, buckets, tokens, or database names.
>
> **Companions:**
> - `../BACKEND-DEVELOPMENT.md` — the change under test.
> - `../DEVOPS-OBSERVABILITY.md` — host metrics for the same window.
> - `README.md` — this plan, plus `BACKEND-JMETER.md` and `BACKEND-JMETER-FILES-UPLOAD.md`.

## When to Use

- A build is in a non-production environment and needs a repeatable concurrency check before release.
- You are reproducing a performance incident at a stated load.

Do not point a load test at production unless a human has approved that in `.agents/tasks/inbox.md`.

## Environment record

Write this down before the first thread starts. Leave a cell blank until the target environment's docs or the user confirm it.

| Item | Value |
| --- | --- |
| Environment name | |
| Base URL | |
| Namespace or equivalent | |
| Auth | How the token is supplied at runtime. Never stored in the plan file |
| Data store the test may write | A database dedicated to the test, not a shared one, unless a human approved it |
| Load generator | Host, JMeter version, and the path to the `jmeter` binary |
| Result location | Where the HTML dashboard and host metrics will be stored |

## Contract

### 0. Plan

- Target journey: method, path, and the success status.
- Virtual users, ramp, hold, and the forecast throughput.
- The SLA you will judge: usually P95 or P99 latency and the error rate.
- Which downstreams are real and which are mocked, and why.
- The rate limit on the target. Stay under it, or the test measures the limiter instead of the service.
- Pass secrets with the tool's runtime property (`-J`), not a hardcoded header.

### 1. Isolate data

Use a dataset the test is allowed to spoil. If preparing that data means copying from a shared environment, get approval first and do not run destructive SQL you found in an old playbook.

### 2. Mock only what you decided to mock

Point the test's downstreams at the mock in the endpoint registry or test config the service already has. Restart only the deployment you named. Record the previous values so you can restore them.

### 3. One plan file per operation

Keep one HTTP method and path in the file. Supply host, token, and load settings at runtime.

Name the file for the service, environment, and concurrency. Do not embed a product prefix from another system.

Headers are whatever that API requires. A typical set:

| Header | Value |
| --- | --- |
| `Content-Type` | The API's real content type |
| `Authorization` | `Bearer ${__P(token)}` |
| Correlation id | `${__UUID()}` |

Assert the expected status. Set connect and response timeouts. Write a JTL and an HTML report (`-e -o`).

For body fields and upload parts, use `BACKEND-JMETER.md` and `BACKEND-JMETER-FILES-UPLOAD.md`.

### 4. Run from the load generator

```bash
jmeter -n \
  -t <plan>.jmx \
  -l <result>.jtl \
  -e -o <dashboard-dir> \
  -Jtoken=<token>
```

Use the binary path from the environment record. Do not copy a home-directory path from another account.

### 5. Store the evidence

Copy the dashboard to the result location from the environment record. Capture, for the same time window:

- Samples, error %, throughput, P95, P99.
- CPU, memory, and pool saturation for the service under test.

### 6. Restore

Put mocked endpoints back. Say so in the result note. A test that leaves a shared environment pointed at a mock is not done.

## Reading the result

Compare the run to the SLA from step 0. A pass is the SLA met at the planned concurrency with the error rate at or under the limit. Anything else is a fail with the limiting resource named (app pool, database, downstream, or the limiter).

Two useful splits when the journey caches:

- One id reused by all threads measures the warm path.
- A unique id per thread measures the cold path.

Use those only when the service actually caches. Do not invent a cache key.

## Guardrails

- No production run without human approval.
- No token, password, or customer identifier in the plan file or this repository.
- No host, bucket, or account id copied from a different system.
- Do not tune from a laptop result. Tune from this run, then confirm with `BACKEND-APPLICATION-TUNING.md`.

## Definition of Done

- [ ] The environment record is filled from the target system.
- [ ] The dashboard and the host metrics cover the same window.
- [ ] The SLA verdict is pass or fail, with the limiting resource if it failed.
- [ ] Mocks are restored, or the leftover change is written down.
