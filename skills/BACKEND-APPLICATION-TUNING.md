# Skills — Application Tuning Playbook

> **Purpose:** Reusable skill for tuning the **application/runtime tier** of a
> `trueapp-commonbe-*` service — JVM & GC, container/pod sizing, the Tomcat web
> tier, outbound HTTP connection pools, thread pools & async, timeouts/resilience,
> serialization, and memory — so a Spring Boot BFF stays fast and stable under
> load. This is the layer **between** the request and the data stores; for the
> data stores themselves use `BACKEND-DATABASE-TUNING.md` and `BACKEND-CACHE-TUNING.md`.
>
> **Companions:**
> - `BACKEND-DATABASE-TUNING.md` / `BACKEND-CACHE-TUNING.md` — the persistence-tier halves.
> - `load-testing/DEVOPS-LOADTEST.md` — generates the load that reveals + validates tuning.
> - `DEVOPS-OBSERVABILITY.md` — where the metrics/GC/heap evidence comes from.
> - `DEVOPS-INCIDENT-INVESTIGATION.md` — when latency/OOM is an incident.
> - Source of truth: `steering/tech.md` (Java 17, Spring Boot 3.5.8, framework-core, Micrometer), `steering/framework-core-usage.md` (HTTP wrappers, `common_service_endpoint` pool knobs).

## Scope

**In scope:** JVM/GC, container CPU/memory, web threads, HTTP client pools,
executors/async, timeouts/circuit-breaking, Jackson/serialization, object
allocation, startup/warmup. **Out of scope (delegate):** SQL/index/JPA →
`BACKEND-DATABASE-TUNING.md`; Redis keys/TTL/stampede → `BACKEND-CACHE-TUNING.md`.

> A TrueApp BFF is **I/O-bound** (it fans out to APIGW / other CommonBE services /
> DB / Redis). The dominant app-tier bottleneck is almost always a **connection
> pool or a blocked thread**, not raw CPU — tune there first.

## The Tuning Contract

### 1. Measure first (baseline + target)
- Never tune blind. Capture a baseline under representative load (`load-testing/DEVOPS-LOADTEST.md`):
  P95/P99 latency, throughput (TPS), CPU%, heap usage, **GC pause time/frequency**,
  thread count, and error rate — from actuator + Grafana (`DEVOPS-OBSERVABILITY.md`).
- Endpoints: `…/actuator/metrics/{jvm.gc.pause,jvm.memory.used,http.server.requests,executor.*,hikaricp.connections.*}`, `…/actuator/prometheus`, `…/actuator/threaddump`, `…/actuator/heapdump`.
- Write down the **target** (e.g. "P99 < 800 ms at 150 VUs, GC pause < 50 ms, no CPU throttling"). Change **one** thing, re-measure.

### 2. JVM & garbage collection (container-aware)
- Java 17 is **container-aware** (`UseContainerSupport` on by default) — it reads cgroup limits. Size heap by **percentage**, not a fixed `-Xmx`, so it scales with the pod limit: `-XX:MaxRAMPercentage=75.0` (leave headroom for metaspace/threads/direct buffers/off-heap).
- **G1GC** is the sensible default for these services; only switch (ZGC/Shenandoah) with evidence of GC-pause pain. Enable GC logging when investigating: `-Xlog:gc*:file=...:time,uptime,level,tags`.
- Symptoms → action: frequent **full GCs / rising old gen** = leak or under-sized heap (heap dump, check for unbounded caches/collections); long **young pauses** = allocation churn (see §8/§9). Set `-XX:+ExitOnOutOfMemoryError` so K8s restarts a truly dead pod cleanly.

### 3. Container / pod sizing (EKS)
- Set CPU/memory **requests and limits** deliberately. Memory limit must exceed heap + metaspace + thread stacks + direct memory (the "-Xmx == limit" mistake → OOMKilled).
- **CPU throttling** is a silent latency killer: if `container_cpu_cfs_throttled` is high, the limit is too tight for the GC/threads — raise the limit or reduce concurrency. JVM sizes its GC/fork-join/common pools from available CPUs, so too-low a CPU limit shrinks parallelism.
- Scale **out** (more replicas / HPA on CPU or latency) for an I/O-bound BFF rather than scaling one giant pod up. Confirm the DB/Redis connection budget still holds across the new replica count (see §5, `BACKEND-DATABASE-TUNING.md`).

### 4. Web tier (Tomcat / Spring MVC — blocking)
- Spring MVC here is **thread-per-request (blocking)**. Under fan-out, request threads spend most time *waiting* on downstream calls, so the pool must be large enough to cover in-flight waits: tune `server.tomcat.threads.max` (default 200), `threads.min-spare`, `accept-count`, `max-connections`, and `connection-timeout`.
- But more threads only help if downstream **pools + timeouts** allow it (§5, §6) — otherwise you just move the queue. If a few slow upstreams starve the pool, isolate them (bulkhead / separate executor / circuit breaker, §7).
- Keep-alive and compression: enable `server.compression` for large JSON responses; reuse keep-alive to downstreams.

### 5. Outbound HTTP connection pools (the usual #1 bottleneck)
- framework-core HTTP wrappers (`APIGWService`/`CommonBEService`/`ExternalService`/`ProxyService`) use a **pooled** Apache HttpClient whose limits come from the **`common_service_endpoint`** row per `(srcSystemId, srvName)`:
  - `srv_max_total_con` — total connections for that client.
  - `srv_max_per_route_con` — per-target-host cap (**the one that throttles a single hot upstream**).
  - `srv_pool_timeout_ms` — how long a caller waits for a free connection (too low → `ConnectionPoolTimeoutException`; too high → threads pile up).
  - `srv_con_timeout_ms` / `srv_req_timeout_ms` — connect / read timeouts.
- Symptom: high latency with **low CPU** and threads stuck acquiring connections → raise `max-per-route`/`max-total` for that endpoint (within the upstream's capacity) and set a **bounded** pool timeout. Size per-route to the concurrency you actually need, not infinity.
- These are **config, not code** — tuning them is a `common_service_endpoint` change per env (`DEVOPS-DEPLOYMENT.md`), no redeploy.

### 6. Thread pools & async
- Don't do slow/parallel work on the request thread. Use a **bounded** `ThreadPoolTaskExecutor` (core/max/queue) for `@Async` / parallel fan-out; name the threads; monitor via `executor.*` metrics.
- **Never use an unbounded queue with a small pool** (work piles up, latency + memory grow) or an unbounded pool (thread explosion). Pick a bounded queue + a sensible rejection policy (`CallerRuns` applies backpressure).
- `@Scheduled` uses a single-thread scheduler by default — give scheduled/task-polling work its own pool so a long job doesn't block the next tick (`steering/schedule-jobs-maintenance.md`). Parallel streams share the common ForkJoinPool — avoid for blocking I/O.

### 7. Timeouts & resilience
- **Every** outbound call has bounded connect + read timeouts (from the endpoint row) — no unbounded waits that exhaust the web pool.
- Use `ProxyService.ciruitBreaker()` for flaky/slow dependencies so a failing upstream **fails fast** instead of saturating threads; combine with cache where staleness is acceptable (`BACKEND-CACHE-TUNING.md`).
- Set the caller-facing budget above the sum of downstream timeouts you actually wait on; degrade gracefully (return `null`/fallback) rather than hanging (`BACKEND-BUGS-PROTECTION.md`).

### 8. Serialization & payload
- Reuse the Spring-managed **`ObjectMapper`** (don't `new` one per call — expensive). Prefer DTO **projections** over serializing full entities.
- Trim payloads: `@JsonInclude(NON_NULL)`, avoid returning giant lists (paginate — `BACKEND-DATABASE-TUNING.md`), stream large responses, and enable gzip. Smaller payloads = less GC, less network, faster P99.

### 9. Memory & allocation
- Avoid loading unbounded result sets / building large in-memory collections; page and stream. Watch for allocation churn in tight loops (young-gen pressure).
- Guard against leaks: unbounded in-memory caches/maps, `ThreadLocal`s not cleared, growing static collections. A steadily climbing heap across a steady load = leak → heap dump, dominator tree.
- Prefer primitives/streams over boxing in hot paths; but don't micro-optimize before §5–§7 (they dominate here).

### 10. Startup & warmup
- Slow cold start hurts autoscaling/rollout. Keep bean graph lean; use `spring.jpa.open-in-view=false`; be deliberate with `spring.main.lazy-initialization` (faster start, first-hit latency cost).
- Set **readiness** probe so K8s only routes traffic once pools/caches are warm; keep **liveness** lenient enough to survive a GC pause. Consider a small warmup hit to prime JIT + connection pools before load.

### 11. Verify the win
- Re-run the same `load-testing/DEVOPS-LOADTEST.md` profile; compare against the baseline: P99, TPS,
  CPU% (+ throttling), heap/GC-pause, thread/pool saturation, error rate.
- Confirm **no regression** elsewhere (a bigger pool upstream must not blow the
  DB/Redis connection budget). Record before/after numbers and the single change set.

## Guardrails & lessons

- **Measure → one change → re-measure.** Stacking speculative JVM flags/pool bumps hides which one helped (or hurt).
- **It's usually a pool or a blocked thread, not CPU.** Low CPU + high latency = connection-pool/timeout starvation; chase §5/§6 before GC flags.
- **Percentage heap, not fixed `-Xmx`,** in containers; memory limit > heap + overhead or you'll get OOMKilled.
- **Bound everything** — pools, queues, timeouts. Unbounded is a latent outage under load.
- **Config-tier knobs are per-env** — `common_service_endpoint` pool/timeout changes go through `DEVOPS-DEPLOYMENT.md`, verified in UAT/PREPROD before PROD.
- **Don't tune on a laptop.** Validate in SIT/UAT with representative concurrency (`load-testing/DEVOPS-LOADTEST.md`); dev boxes hide throttling and pool effects.
- Scaling **out** beats scaling **up** for an I/O-bound BFF — but re-check the shared DB/Redis budget.

## Definition of Done

- [ ] Baseline captured (P99/TPS/CPU/GC/heap/threads/pool) under representative load; target stated.
- [ ] JVM sized by `MaxRAMPercentage`; GC appropriate; no OOMKilled / full-GC churn.
- [ ] Pod requests/limits set; no sustained CPU throttling; replica/HPA plan sane.
- [ ] Web threads, **outbound pools (`common_service_endpoint`)**, and executors sized + bounded; timeouts/circuit-breaker in place.
- [ ] Serialization/payload + allocation checked; no leak (stable heap under steady load).
- [ ] Re-tested vs baseline: improvement confirmed, no regression, DB/Redis budget intact; change set + numbers recorded.

## Quick reference

| Concern | Lever | Where |
|---------|-------|-------|
| Heap | `-XX:MaxRAMPercentage=75.0` | JVM args / Dockerfile / manifest |
| GC insight | `-Xlog:gc*`, `jvm.gc.pause` metric | args / actuator |
| Web threads | `server.tomcat.threads.max`, `accept-count` | `application-{env}.properties` |
| Outbound pool | `srv_max_total_con`, `srv_max_per_route_con`, `srv_pool_timeout_ms`, `srv_*_timeout_ms` | `common_service_endpoint` (per env) |
| Async | bounded `ThreadPoolTaskExecutor` (core/max/queue) | config + `@Async`/`@Scheduled` |
| Resilience | `ProxyService.ciruitBreaker()`, endpoint timeouts | `steering/framework-core-usage.md` |
| Evidence | `actuator/metrics|prometheus|threaddump|heapdump`, Grafana | `DEVOPS-OBSERVABILITY.md` |
| Right-sizing | representative load test | `load-testing/DEVOPS-LOADTEST.md` |

- Persistence tiers: `BACKEND-DATABASE-TUNING.md`, `BACKEND-CACHE-TUNING.md`. Incidents: `DEVOPS-INCIDENT-INVESTIGATION.md`.
- Stack/APIs: `steering/tech.md`, `steering/framework-core-usage.md`.
