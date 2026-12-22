# Skills — Observability & Debugging Playbook

> **Purpose:** Reusable skill for seeing what a the services service is
> doing in an environment and diagnosing issues — structured logs (Logback →
> Kafka/Fluentd), metrics (Micrometer → Prometheus → Grafana), Spring Boot
> actuator, and `kubectl`/Lens. Turns the scattered debug commands in the
> reference examples into one runbook.
>
> **Companions:**
> - `DEVOPS-DEPLOYMENT.md` — uses this to verify a rollout and watch it after.
> - `BACKEND-CODE-REVIEW.md` — checks that changes are properly instrumented.
> - `load-testing/DEVOPS-LOADTEST.md` — correlates JMeter results with Grafana CPU/memory.
> - Conventions: the target repository's conventions.

## When to Use

- Verifying a deploy, investigating an incident (5xx spike, latency, bad data),
  or confirming a change emits the right logs/metrics before release.

## The three signals (and where they live)

| Signal | Emitted by | Where to look |
|--------|-----------|---------------|
| **Logs** | The service's log pipeline and `kubectl logs`. Follow the target repository's log standard. |
| **Metrics** | Micrometer → Prometheus | Grafana dashboards (per `*-sit-deploy` / env deployment) |
| **Health/info** | Spring Boot actuator | `…/<svc>/actuator/health`, `/metrics`, `/prometheus` |

## Debugging runbook

### 1. Frame the question
- Which env, which service, which endpoint, what time window, what's the symptom
  (5xx? slow? wrong data? degraded/fallback?). Get the `x-tx-id` if the client has one —
  it threads the transaction + endpoint logs together.

### 2. Is it up?
```bash
kubectl get pods -n the product | grep <svc>            # Ready? restarts? crash-loop?
kubectl rollout status deployment/the service -n the product
curl <service-base-url>/actuator/health
```

### 3. Read the logs (transaction → endpoint)
```bash
kubectl logs -f deployment/the service -n the product | grep -i "<Transaction|x-tx-id|ERROR>"
```
- `@TransactionLog` line shows funcName, timing, and `srvStatus=false` if **any**
  endpoint call in the transaction failed — start there, then find the matching
  `@EndpointLog` line for the failing outbound call (URL, response time, pool stats).
- Don't expect content search to see git-ignored source; read the class directly to map a log line to code.

### 4. Metrics / resource (Grafana)
- Open the service's deployment dashboard (e.g. `the service-sit-deploy`),
  set `pod_name=All`, match the time window. Check CPU%/mem% (spikes, sustained
  exhaustion, GC), `http.server.requests` rate/latency/error, and HTTP client pool saturation.
```bash
curl <service-base-url>/actuator/metrics/http.server.requests
```

### 5. Check the dependencies the symptom points to
- **Outbound HTTP:** the `@EndpointLog` timing + the `the endpoint registry` row (URL/timeouts). A slow/failing upstream shows as endpoint timeouts and `srvStatus=false`.
- **Redis:** connectivity + key presence (`redis-cli --tls -h $REDIS_ENDPOINT -p $REDIS_PORT ping`, then `GET/ZRANGE` the key); confirm cache-aside is backfilling.
- **DB:** connectivity + the row in question; watch Hikari pool / `pg_stat_activity` for saturation.
- **Config/secrets:** `kubectl exec … -- env` and look for the database, cache, and gateway variables the deploy docs name to confirm the env vars landed.

### 6. Correlate & conclude
- Line up the log window, the Grafana window, and any deploy/config change time.
  State the root cause and whether the service **degraded gracefully** (returned
  fallback/`null`) or actually broke.

## Instrumentation review (for changes)

- Transaction methods annotated `@TransactionLog(name="funcName.METHOD")`; outbound calls `@EndpointLog(name="SrvType.Name")`; DB/cache calls use the `@EndpointLog(type=…)` variants.
- No `System.out`/`printStackTrace`; no per-item log spam in loops; no secrets/PII in log fields (see `SECURITY-REVIEW.md`).
- **If log fields/format changed**, update the log standard doc — required by the target repository's conventions.

## Guardrails & lessons

- **Match the window.** Logs, metrics, and the deploy timeline must line up or you'll chase ghosts.
- **`srvStatus=false` is the thread to pull** — it flags which transaction had a failing endpoint.
- **Long/interactive commands** (`kubectl logs -f`, watches) are for a human terminal — don't block an automated run on them; snapshot instead.
- **Degraded ≠ broken.** A fallback/`null` response under upstream stress is by design; read `isFallback`/status before declaring an incident.
- Redact PII when pasting logs into tickets.

## Definition of Done (an investigation)

- [ ] Symptom, env, service, endpoint, and time window stated.
- [ ] Pods/health checked; transaction + endpoint logs read for the window.
- [ ] Grafana CPU/mem/latency correlated to the window.
- [ ] Failing dependency (HTTP/Redis/DB/config) identified or ruled out.
- [ ] Root cause + graceful-degradation status + fix/mitigation recorded.

## Quick reference

| Task | Command |
|------|---------|
| Pods | `kubectl get pods -n the product | grep <svc>` |
| Logs | `kubectl logs -f deployment/the service -n the product` |
| Health | `curl …/<svc>/actuator/health` |
| Metrics | `curl …/<svc>/actuator/metrics/http.server.requests` |
| Env vars | The variables the deploy docs name, read from the running workload. Do not print secrets into the notes. |
| Log standard | The target repository's log standard |
