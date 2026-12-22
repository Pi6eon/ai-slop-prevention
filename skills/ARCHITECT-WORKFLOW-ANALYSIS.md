# Skills — Workflow Analysis Playbook

> **Purpose:** Reusable skill that drives Kiro to reconstruct and document an
> **end-to-end workflow** (a user journey / business flow) across the
> services — the controller→transaction→endpoint trace, the
> integration boundaries it crosses, the data/cache touchpoints, and the failure
> paths — and to render it as a sequence diagram that follows the house
> convention.
>
> **Companions:**
> - `ARCHITECT-STATE-MACHINE-ANALYSIS.md` — when the flow is driven by an entity's status.
> - `ARCHITECT-SYSTEM-OVERVIEW.md` — the system map the flow runs on.
> - `DEVOPS-INCIDENT-INVESTIGATION.md` — when the goal is diagnosing a broken flow.
> - Source of truth: the target repository's conventions, the target repository's conventions.

## When to Use

- Documenting how an existing flow works (reverse engineering), designing a new
  flow, or explaining "what happens when the user does X" across services.

## Inputs

- The entry point (endpoint or trigger) and the service(s) involved; `/docs`,
  the target repository's conventions, and the real code (the source of truth for signatures).

## Sample prompt

```text
Trace and document the
end-to-end workflow for <journey> starting at <service>.<endpoint>.

Follow the real code (controller -> transaction -> endpoint/service/jpa/redis),
expand every inter-service call inline, and reach the gateway and downstream systems.
Produce: (1) a step list, (2) integration inventory, (3) a Mermaid sequence
diagram per the target repository's conventions, (4) failure/degradation
paths. Use the registered endpoint path on arrows; do not guess.
```

## The Analysis Contract

### 1. Establish the entry point & scope
- Which endpoint/trigger starts it; which client; auth mode (`the platform's authenticated-caller binding` / guest).
- Define the boundary: one journey, start → terminal outcome(s).

### 2. Trace the layers (real code = truth)
- `controller` (headers, `the platform's request-context initializer`, `the platform's authenticated-caller binding`) →
  `transaction` (orchestration, order of calls, branching) →
  `endpoint`/`service`/`jpa`/`redis` (the actual integration calls).
- Record decision points, loops, and async/fire-and-forget steps.

### 3. Build the integration inventory
For each outbound boundary, capture:

| Boundary | Wrapper | `srvName` / target | Path (from `the registered endpoint path`) | Sync? | Notes |
|----------|---------|--------------------|-------------------------------|-------|-------|
| Gateway / downstream | `the gateway client` | target operation | path from the endpoint registry | yes | cite the gateway map |
| Another service | `the internal service client` | the downstream service | path from the endpoint registry | yes | **expand its internals inline** |
| 3rd party | `ExternalService` | a third-party service | full path | yes | |
| DB | JPA | table | QUERY/INSERT/UPDATE/DELETE | yes | which datasource |
| Cache | `the cache client` | key pattern | GET/SET/DEL | often async | TTL |

### 4. Render the sequence diagram (house convention)
Follow the target repository's conventions exactly:
- Participant order: `Client → services and data stores → the gateway → downstream systems`.
- **1 participant per system**; the gateway is one participant regardless of endpoint count.
- **Expand each downstream service inline** (don't stop at the inter-service arrow). Show that service's database, gateway, and downstream calls too.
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

- **Follow the code, not the doc.** Verify signatures/paths in the real service; docs describe intent (the target repository's conventions).
- **Integration-boundary focus** — internal method calls are not participants; only cross-protocol hops are.
- **End-to-end expansion is mandatory** — if service A calls service B, document B's internal integration in the same diagram.
- **Content search can't see git-ignored source** — read files directly.
- Keep diagram text ASCII/English; Thai breaks the team wiki rendering.

## Definition of Done

- [ ] Entry point, scope, and auth mode stated.
- [ ] Layer trace complete (controller → transaction → integration calls).
- [ ] Integration inventory filled with real `srvName`/paths.
- [ ] Mermaid sequence diagram(s) per `sequence-diagram-convention.md`, downstream expanded.
- [ ] Failure/degradation branches with real error codes.
- [ ] Short summary + any spec/code gaps flagged.

## Quick reference

- Diagram rules: the target repository's conventions.
- Gateway to downstream mapping: the target repository's conventions.
- Reverse-engineering method: the target repository's conventions.
