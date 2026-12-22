# Skills — Database Tuning Playbook

> **Purpose:** Reusable skill for diagnosing and fixing database performance in
> `trueapp-commonbe-*` services — PostgreSQL (RDS, multi-datasource incl.
> master/read-replica) and MongoDB — via indexing, query analysis, JPA fetch
> tuning, connection-pool sizing, and pagination/batching. Measure first, change
> one thing, re-measure.
>
> **Companions:**
> - `BACKEND-CACHE-TUNING.md` — often the right fix is "don't hit the DB" (cache).
> - `BACKEND-APPLICATION-TUNING.md` — the app/JVM tier (pools, threads, GC) around the DB calls.
> - `DEVOPS-INCIDENT-INVESTIGATION.md` — when a slow query is the incident.
> - `DEVOPS-OBSERVABILITY.md` — where latency/pool metrics come from.
> - Source of truth: `steering/tech.md` (JPA/Hibernate, datasources), `skills/database/*.sql` (DDL snapshots).

## When to Use

- An endpoint is slow and the `@EndpointLog(type=Database…)` timing or Grafana
  points at the DB; connection-pool exhaustion; a new query/entity before it
  ships; or a data-growth concern.

## The Tuning Contract

### 1. Measure before touching
- Confirm the DB is actually the bottleneck (endpoint DB timing, Grafana, slow-query logs) — not the network/upstream.
- Capture the offending query and a real parameter set. In Postgres:
  `EXPLAIN (ANALYZE, BUFFERS) <query>;` — look for Seq Scans on big tables,
  bad row estimates, sort/hash spills, and nested-loop blowups.

### 2. Indexing
- Index the columns used in `WHERE` / `JOIN` / `ORDER BY` for hot queries;
  composite index column order = equality first, then range/sort.
- Add a **unique** index/constraint to enforce natural keys (also prevents
  duplicate-row bugs — see `BACKEND-BUGS-PROTECTION.md`).
- Don't over-index write-heavy tables (each index costs on insert/update);
  drop unused indexes. Verify the planner actually uses the new index (`EXPLAIN`).
- MongoDB: create indexes matching query predicates + sort; watch `COLLSCAN` in `explain()`.

### 3. Kill N+1 (the most common JPA cause)
- A list endpoint issuing one query per row = N+1. Fix with a fetch join
  (`JOIN FETCH` / `@EntityGraph`), a batch fetch (`@BatchSize` /
  `hibernate.default_batch_fetch_size`), or a projection that selects only what's needed.
- Prefer **projections/DTOs** over loading full entities for read-only lists.
- Enable `spring.jpa.show-sql` (or datasource-proxy) in a scratch run to count queries.

### 4. Query & pagination hygiene
- Parameterized queries only (also a security rule); avoid `SELECT *` on wide tables.
- Paginate large results (`Pageable` / keyset pagination for deep pages) — never load unbounded lists into memory.
- Batch bulk writes (`saveAll` with batch size, or a single `@Modifying` statement) instead of row-by-row; add `@Modifying`+`@Transactional` to update/delete `@Query`.
- Push filtering/aggregation into SQL rather than filtering in Java.

### 5. Connection pool (HikariCP)
- Right-size `maximum-pool-size` to DB capacity and pod count (total connections
  across pods must stay under the RDS limit) — bigger is not better.
- Set sane `connection-timeout`; watch for pool-exhaustion (threads waiting) in
  metrics — usually a symptom of slow queries or a leak (unclosed transaction).
- Route reads to the **replica** datasource where the service provides one
  (e.g. venus-master vs venus-replica); keep writes on master. Don't write on a replica.

### 6. Right datasource & transaction scope
- Use the correct datasource/transaction manager (common vs service vs venus) —
  a query on the wrong one is slow or wrong.
- Keep transactions short; don't hold a DB transaction open across a remote HTTP call.

### 7. Data lifecycle (scale over time)
- Large/growing tables need archival/cleanup (batched, off-peak) — see
  `steering/schedule-jobs-maintenance.md`; unbounded growth degrades every query.

### 8. Verify the win
- Re-run `EXPLAIN (ANALYZE)` and the endpoint; confirm plan changed (index used,
  fewer rows/buffers) and latency dropped. Confirm no write-path regression from new indexes.

## Guardrails & lessons

- **Measure → change one thing → re-measure.** Don't stack speculative changes.
- **Indexes and schema changes are deploy-controlled** — migrations must be
  backward-compatible and applied per env with a backup (`DEVOPS-DEPLOYMENT.md`);
  building an index on a huge prod table can lock/load — use `CREATE INDEX CONCURRENTLY` and a maintenance window.
- **Often the best DB fix is caching** — check `BACKEND-CACHE-TUNING.md` before adding load.
- **Never test-tune against prod data casually** — use a representative dataset; `EXPLAIN ANALYZE` actually runs the query.
- Reproduce with real parameters — cardinality/skew changes the plan.

## Definition of Done

- [ ] Bottleneck confirmed to be the DB (evidence), offending query captured.
- [ ] `EXPLAIN (ANALYZE)` before/after shows the intended plan change.
- [ ] N+1 removed / index added / pagination or batching applied as appropriate.
- [ ] Pool sizing sane for pod count vs RDS limit; reads on replica where available.
- [ ] Schema/index change is a backward-compatible, env-applied migration (backup taken).
- [ ] Endpoint latency improved and no write-path regression; result recorded.

## Quick reference

- Plan analysis: `EXPLAIN (ANALYZE, BUFFERS) …`; Mongo `db.coll.find(…).explain("executionStats")`.
- DDL snapshots: `skills/database/*.sql`. Datasources/ORM: `steering/tech.md`.
- Cache alternative: `BACKEND-CACHE-TUNING.md`. Cleanup jobs: `steering/schedule-jobs-maintenance.md`.
