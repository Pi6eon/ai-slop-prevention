# Skills — TrueApp System Infos (Onboarding Map)

> **Purpose:** A one-page orientation to the TrueApp CommonBE platform — what it
> is, the service catalog, how a request flows end-to-end, the data stores, the
> environments, and the cross-cutting concerns. Read this first when you're new
> to a service or need to place a change in the bigger picture. It **maps and
> links**; the authoritative detail lives in `.kiro/steering/`.
>
> **Companions:**
> - `LEAD-SQUAD-OWNERSHIP.md` — who owns what.
> - `FRONTEND-API-CONTRACT.md` — the app ⇄ BFF boundary.
> - `ARCHITECT-WORKFLOW-ANALYSIS.md` — trace a specific journey through this map.
> - Source of truth: `steering/product.md`, `steering/tech.md`, `steering/structure.md`.

## What TrueApp is

TrueApp is True Corporation's (Thailand) mobile/web **telecom self-service**
platform: account & SIM management, usage/billing, package & subscription
purchase, payment, rewards/campaigns/gamification, shopping, LINE OA engagement,
and an internal CMS. Prepaid + postpaid, with convergence across True services.
(`steering/product.md`)

## Request flow (the mental model)

```
 Mobile / Web / LINE client
        │  HTTPS + Bearer JWT, standard headers (see FRONTEND-API-CONTRACT.md)
        ▼
   authproxy  ── validates token, injects x-customer-profile, rate-limits
        │
        ▼
  trueapp-commonbe-<service>  (the BFF)
   controller → transaction → { service | endpoint | jpa | redis | mongo }
        │                 │            │
        │                 │            └─ PostgreSQL / MongoDB / Redis (AWS-internal)
        │                 └─ CommonBEService → another commonbe-* service
        ▼
     APIGW (Apigee) ──► Southbound / legacy systems (D-OM, T-INTX, T-CRM, ESB/CBS…)
```

- **Layering (Java):** `controller` (entry) → `transaction` (orchestrate) →
  `endpoint` (wrap outbound HTTP) / `service` / `jpa` / `redis`. Controllers never
  call HTTP wrappers directly. (`steering/structure.md`)
- **Outbound routing** is registry-based: URL/timeouts come from
  `common_service_endpoint` via `ConfigService`, keyed by `(srcSystemId, srvName)` —
  not hardcoded base URLs. (`steering/framework-core-usage.md`)
- **APIGW southbound** targets are mapped in `steering/apigw-southbound-mapping.md`.

## Service catalog (by domain)

Java `trueapp-commonbe-*` (Spring Boot 3.5.8 / Java 17 / framework-core 1.3.30):

| Domain | Services |
|--------|----------|
| Platform / framework | `framework-core`, `core`, `core-scheduler`, `proxy`, `authproxy`, `nginx`, `fluentd`, `mockup` |
| Identity & profile | `authen`, `profile`, `profile-management` |
| Rewards & engagement | `reward`, `campaign`, `cmpstatistics`, `gift`, `utility` (OneLink/deeplink), `waitingroom` |
| Packages & subscription | `package`, `querypackage`, `subscriptionpackage`, `category`, `nontel`, `nontelco` |
| Payment | `payment`, `promise2pay` |
| Data & insight | `statistics`, `cust-segment`, `feedback`, `report` |
| Channels | `lineoa` |

Other stacks (see `steering/tech.md` for full details):
- **PHP:** `cms-api`, `webauth` (Slim 4); `cms-backend` (Laravel 8), `cms-payment` (Laravel 10).
- **Node/TS (NestJS 11):** `line-api`, `line-biz-open-api`, `line-worker`.
- **Frontend:** `line-web` (Next 16), `web-package` (Next 14), `web-insufficient` (Next); `lite-web` (Flutter web).
- **Legacy (migrating):** `ESVAPI/upsell/*` (Java 8, Spring Boot 1.5, on-prem).

## Data stores

| Store | Used for | Notes |
|-------|----------|-------|
| PostgreSQL (RDS) | relational domain data + `common_*` config/registry | services often use multiple datasources (common vs service vs venus/CMS, master/replica) |
| MongoDB | document data (profile, content) | Spring Data MongoDB |
| Redis (ElastiCache) | cache, distributed locks, negative cache | `RedisService` auto-prefixes `{app.domain}-{app.zone}:`; TLS on non-local |

## Environments

| Env | Profile | Public base | Config source |
|-----|---------|-------------|---------------|
| local | `local` | `localhost:<port>/<svc>` | `application-local.properties` |
| DEV/SIT | `develop`/`sit` | `…-uat.true.th/sit/<svc>` (SIT reuses UAT infra) | `trueapp-config/DEV` |
| UAT | `uat` | `trueapp-commonapi-uat.true.th/<svc>` | `trueapp-config/UAT` |
| PREPROD | `preprod` | `…-preprod.true.th/<svc>` | `trueapp-config/PREPROD` |
| PROD | `production` | `trueapp-commonapi.true.th/<svc>` | `trueapp-config/PROD` |

Deploy = Docker (eclipse-temurin:17-jre-alpine) → ECR → EKS (namespace `trueapp`)
via `trueapp-k8s-manifests`; CI is AWS CodeBuild (`buildspec.yml` + `review.buildspec.yml`).
See `DEVOPS-DEPLOYMENT.md`.

## Cross-cutting (all via framework-core)

| Concern | Mechanism | Skill / steering |
|---------|-----------|------------------|
| Auth | authproxy + JWT; `@CustomerProfile` | `FRONTEND-API-CONTRACT.md`, `SECURITY-REVIEW.md` |
| Outbound HTTP | `APIGWService` / `CommonBEService` / `ExternalService` / `ProxyService` | `steering/framework-core-usage.md` |
| Cache | `RedisService` (cache-aside, locks) | `BACKEND-CACHE-TUNING.md` |
| Logging | `@TransactionLog` / `@EndpointLog` → Kafka/Fluentd | `DEVOPS-OBSERVABILITY.md`, `steering/log-standard-maintenance.md` |
| Metrics | Micrometer → Prometheus → Grafana | `DEVOPS-OBSERVABILITY.md` |
| Scheduled work | `@Scheduled`, TaskPolling (`task_box`, leader-elected, multi-pod safe) | `steering/schedule-jobs-maintenance.md`, `ARCHITECT-STATE-MACHINE-ANALYSIS.md` |
| Errors | `S/B/T-<SVC>-#####` + `ResponseExceptionHandler` | `FRONTEND-API-CONTRACT.md` |

## How to use this

- New to a service? Locate its **domain** above → open its repo → confirm the
  `controller → transaction → endpoint` flow → read its `application-*.properties`
  and `common_service_endpoint` rows.
- Planning a change? Place it on the **request flow**, then pick the skill:
  build (`DEVELOPMENT`), review (`CODE-REVIEW`/`SECURITY-REVIEW`), ship (`DEPLOYMENT`),
  operate (`OBSERVABILITY`).

## Quick reference

- Stack & framework APIs: `steering/tech.md`, `steering/framework-core-usage.md`.
- Layout: `steering/structure.md`. Product scope: `steering/product.md`.
- Catalog of all skills: `README.md`.
