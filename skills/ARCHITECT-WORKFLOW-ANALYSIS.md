# Skills — Workflow Analysis Playbook

> **Purpose:** Reusable skill that drives Kiro to reconstruct and document an
> **end-to-end workflow** (a user journey / business flow) across the
> `trueapp-commonbe-*` services — the controller→transaction→endpoint trace, the
> integration boundaries it crosses, the data/cache touchpoints, and the failure
> paths — and to render it as a sequence diagram that follows the house
> convention.
>
> **Companions:**
> - `ARCHITECT-STATE-MACHINE-ANALYSIS.md` — when the flow is driven by an entity's status.
> - `ARCHITECT-SYSTEM-OVERVIEW.md` — the system map the flow runs on.
> - `DEVOPS-INCIDENT-INVESTIGATION.md` — when the goal is diagnosing a broken flow.
> - Source of truth: `steering/sequence-diagram-convention.md`, `steering/apigw-southbound-mapping.md`, `steering/reverse-engineer-repo.md`.

## When to Use

- Documenting how an existing flow works (reverse engineering), designing a new
  flow, or explaining "what happens when the user does X" across services.

## Inputs

- The entry point (endpoint or trigger) and the service(s) involved; `/docs`,
  `/steering`, and the real code (the source of truth for signatures).

## Sample prompt

```text
Act as Backend Staff Engineer from Silicon Valley. Trace and document the
end-to-end workflow for <journey> starting at <service>.<endpoint>.

Follow the real code (controller -> transaction -> endpoint/service/jpa/redis),
expand every inter-service call inline, and reach APIGW -> southbound systems.
Produce: (1) a step list, (2) integration inventory, (3) a Mermaid sequence
diagram per steering/sequence-diagram-convention.md, (4) failure/degradation
paths. Use the real srv_endpoint_url paths on arrows; do not guess.
```

## The Analysis Contract

### 1. Establish the entry point & scope
- Which endpoint/trigger starts it; which client; auth mode (`@CustomerProfile` / guest).
- Define the boundary: one journey, start → terminal outcome(s).

### 2. Trace the layers (real code = truth)
- `controller` (headers, `TransactionValueUtil.initTransactionValue`, `@CustomerProfile`) →
  `transaction` (orchestration, order of calls, branching) →
  `endpoint`/`service`/`jpa`/`redis` (the actual integration calls).
- Record decision points, loops, and async/fire-and-forget steps.

### 3. Build the integration inventory
For each outbound boundary, capture:

| Boundary | Wrapper | `srvName` / target | Path (from `srv_endpoint_url`) | Sync? | Notes |
|----------|---------|--------------------|-------------------------------|-------|-------|
| APIGW / SB | `APIGWService` | e.g. `GetProfile` | `profile/api/v1/...` | yes | SB per `apigw-southbound-mapping.md` |
| Inter-CommonBE | `CommonBEService` | `commonbe-profile` | `profile/...` | yes | **expand its internals inline** |
| 3rd party | `ExternalService` | AppsFlyer/FCM | full path | yes | |
| DB | JPA | table | QUERY/INSERT/UPDATE/DELETE | yes | which datasource |
| Cache | `RedisService` | key pattern | GET/SET/DEL | often async | TTL |

### 4. Render the sequence diagram (house convention)
Follow `steering/sequence-diagram-convention.md` exactly:
- Participant order: `Client → box CommonBE (AWS){services + RDS + Redis + Mongo} → APIGW → SB systems`.
- **1 participant per system**; APIGW is one participant regardless of endpoint count.
- **Expand downstream CommonBE services inline** (don't stop at the inter-service arrow) — show their DB/APIGW/SB calls too.
- Mermaid rules: **English only, no emoji** inside the diagram (`[NEW]/[MOD]/[EXIST]` markers); arrow labels use the real URL **path** (strip domain); label DB ops (QUERY/INSERT/…); every `->>` has a `-->>` except async.
- New feature → High-Level + Low-Level with the New/Modified legend; existing flow (reverse engineering) → no legend, both levels.

### 5. Failure & degradation paths
- For each boundary: timeout, non-2xx, null/empty → what the transaction does
  (`srvStatus=false` in the log; returns fallback/`null` vs propagates error code).
- Show error branches as `alt/else` with the actual `S/B/T-<SVC>-#####` codes.

### 6. Summarize
- Happy path in N steps; the branch points; the systems touched; the
  degradation behavior; any gap/risk found vs the spec.

## Guardrails & lessons

- **Follow the code, not the doc.** Verify signatures/paths in the real service; docs describe intent (`steering/no-guessing.md`).
- **Integration-boundary focus** — internal method calls are not participants; only cross-protocol hops are.
- **End-to-end expansion is mandatory** — if service A calls service B, document B's internal integration in the same diagram.
- **Content search can't see git-ignored source** — read files directly.
- Keep diagram text ASCII/English; Thai breaks Confluence rendering.

## Definition of Done

- [ ] Entry point, scope, and auth mode stated.
- [ ] Layer trace complete (controller → transaction → integration calls).
- [ ] Integration inventory filled with real `srvName`/paths.
- [ ] Mermaid sequence diagram(s) per `sequence-diagram-convention.md`, downstream expanded.
- [ ] Failure/degradation branches with real error codes.
- [ ] Short summary + any spec/code gaps flagged.

## Quick reference

- Diagram rules: `steering/sequence-diagram-convention.md`.
- APIGW → SB mapping: `steering/apigw-southbound-mapping.md`.
- Reverse-engineering method: `steering/reverse-engineer-repo.md`.
