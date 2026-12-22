# Skills — Cache Tuning Playbook

> **Purpose:** Reusable skill for getting Redis caching right and fast in
> `trueapp-commonbe-*` services — key design, TTL strategy, cache-aside
> correctness, stampede/lock protection, invalidation, and hit-rate/memory
> health — using framework-core `RedisService` / `ProxyService`, not raw
> `RedisTemplate`.
>
> **Companions:**
> - `BACKEND-DATABASE-TUNING.md` — caching is often the fix for DB load; this is the other half.
> - `BACKEND-APPLICATION-TUNING.md` — the app/JVM tier (pools, threads, GC) that hosts the cache calls.
> - `BACKEND-BUGS-PROTECTION.md` — cache-aside + lock correctness rules.
> - `DEVOPS-INCIDENT-INVESTIGATION.md` — stale/wrong-data incidents.
> - Source of truth: `steering/framework-core-usage.md` (`RedisService`, `ProxyService`, `RedisConst`).

## When to Use

- Adding/tuning a cache, a hot endpoint hammering the DB/upstream, stale-data
  bugs, a thundering-herd on cache miss, or Redis memory/latency concerns.

## The Tuning Contract

### 1. Decide what (and whether) to cache
- Cache **read-heavy, expensive, tolerant-of-slight-staleness** data (campaign
  detail, config, profile lookups). Don't cache per-request-unique or
  must-be-fresh data (balances, auth decisions) unless with a very short TTL.
- Prefer `ProxyService.ciruitBreaker()` when you also want circuit-breaking +
  cache for a flaky upstream (cache key = XXH3 of the `mapHashKey`).

### 2. Key design
- Use `RedisService` — it auto-prefixes `{app.domain}-{app.zone}:` so keys are
  env/domain-scoped; don't hand-build that prefix.
- Namespaced, collision-free pattern: `<feature>:<entity>:{id}` (e.g.
  `onelink:campaign:{campaignId}`). Include every field that changes the value
  (**brand, lang, itemMapping**) or you'll serve one user's variant to another.
- Keep keys bounded/predictable so they can be found and invalidated.

### 3. TTL strategy
- Every key gets a **deliberate TTL** — never cache "forever". Size TTL to how
  stale the data may be vs regeneration cost.
- **Negative caching:** cache "not found"/"unfav" with a **shorter** TTL to blunt
  repeated misses without hiding new data for long.
- Set cache TTL **shorter than** the backing artifact's lifetime (e.g. link TTL
  730d, cache 700d) so the cache expires before the thing it points to.
- Add slight TTL jitter for large key families to avoid synchronized expiry.

### 4. Cache-aside correctness
- Read: cache hit → return; miss → load from source → **backfill** → return.
- A Redis failure **degrades to the source**, never throws to the client
  (`RedisService` calls wrapped; return null/skip cache on error).
- Write/update: update source, then invalidate or refresh the key — don't leave
  a stale value. Choose invalidate-on-write vs short-TTL per data.

### 5. Stampede / thundering herd
- For expensive regeneration on a hot key, guard the rebuild with
  `RedisService.setIfAbsent(lockKey, …, ttl)` (distributed lock) so one pod
  regenerates while others wait/serve stale — prevents a miss storm hammering
  the DB/upstream across pods.

### 6. Invalidation
- Provide a clear invalidation path (e.g. the service's `ClearCache` flow /
  `ClearCacheController`) keyed by the same pattern; document which events
  invalidate which keys.
- On config/reference data, prefer explicit invalidation over long guesswork TTLs.

### 7. Health & memory
- Watch **hit rate** (aim high for read-heavy paths; a low rate means wrong key
  or too-short TTL), evictions, and memory (`INFO memory`, `keyspace_hits/misses`).
- Ensure a sane eviction policy; don't let unbounded key growth (missing TTLs)
  fill memory. Big values → consider compression or store a reference.
- TLS on non-local (`spring.redis.ssl=true`); confirm connectivity in the env.

### 8. Verify the win
- Re-check hit rate, endpoint latency, and DB/upstream call volume dropped.
  Confirm no stale-data regression (update → read returns fresh).

## Guardrails & lessons

- **Cache-aside degrades, never breaks.** A cache/Redis outage must fall back to
  source transparently (house rule) — see `BACKEND-BUGS-PROTECTION.md`.
- **Key completeness = correctness.** Omitting a variant field (brand/lang) is a
  data-leak bug, not just a perf issue.
- **TTL everything.** A key without a TTL is a memory leak and a staleness trap.
- **One rebuild, not N.** Use `setIfAbsent` locks for hot-key regeneration across pods.
- **Don't cache the un-cacheable** — freshness-critical or auth data.
- Use `RedisService` (auto-prefix, safe ops), not raw `RedisTemplate`.

## Definition of Done

- [ ] Cacheability decision justified (read-heavy, staleness-tolerant).
- [ ] Keys via `RedisService`, namespaced, include all variant fields; TTL deliberate (incl. negative cache).
- [ ] Cache-aside with backfill; Redis failure degrades to source, never 5xx.
- [ ] Hot-key regeneration guarded (`setIfAbsent`); invalidation path documented.
- [ ] Hit rate / memory / evictions checked; latency + DB load improved, no staleness regression.

## Quick reference

- APIs: `steering/framework-core-usage.md` (`RedisService.setIfAbsent/checkKeyExist/getKeyWithoutDomainAndZone`, `ProxyService`).
- Inspect: `redis-cli --tls INFO memory | keyspace`, `TTL <key>`, `GET/ZRANGE <key>`.
- DB counterpart: `BACKEND-DATABASE-TUNING.md`. Incidents: `DEVOPS-INCIDENT-INVESTIGATION.md`.
