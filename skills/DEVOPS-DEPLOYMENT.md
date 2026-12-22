# Skills — Deployment & Release Playbook

> **Purpose:** Reusable skill for shipping a `trueapp-commonbe-*` service through
> **DEV → UAT → PREPROD → PROD** on AWS EKS — build, image, config, rollout,
> approvals, and rollback — using the repo's own CI (`buildspec.yml`) and the
> `trueapp-k8s-manifests` / `trueapp-config` repositories. It turns the
> env-setup steps that live inside feature docs into one reusable procedure.
>
> **Companions:**
> - `BACKEND-CODE-REVIEW.md` + `SECURITY-REVIEW.md` — gates that must pass before PREPROD/PROD.
> - `DEVOPS-OBSERVABILITY.md` — how to verify a rollout and watch it after.
> - `load-testing/DEVOPS-LOADTEST.md` — performance sign-off (SIT) before a risky release.
> - Conventions: `steering/tech.md` (build/CI), `steering/structure.md` (trueapp-config, dual CI), `steering/aws-infra-database-resources-en.md`, `steering/aidlc-decisions-approval.md` (CAB).

## When to Use

- Promoting a change to any environment, or documenting the deploy-time
  prerequisites for a feature (endpoint-registry rows, config keys, DB migrations).

> ⚠️ **Blast radius.** UAT/PREPROD/PROD affect shared, live systems. PROD is
> CAB-gated and change-controlled — this playbook flags where human approval is
> mandatory. Never run destructive DB steps without a backup + rollback ready.

## Environment ladder

| Env | Profile | Purpose | Gate |
|-----|---------|---------|------|
| **local** | `local` | Dev laptop (Docker Postgres/Redis) | none |
| **DEV/SIT** | `develop` / `sit` | Integration + load test (`load-testing/DEVOPS-LOADTEST.md`) | none |
| **UAT** | `uat` | QA sign-off | team |
| **PREPROD** | `preprod` | Regression, prod-like | **Minor CAB** |
| **PROD** | `production` | Live | **CAB + HOTO + maintenance window** |

## The Release Contract

### 0. Pre-flight (gates)
- `BACKEND-CODE-REVIEW.md` passed; `SECURITY-REVIEW.md` PASS for sensitive changes.
- Deploy-time prerequisites written down (see §1). Rollback plan ready.
- For PREPROD: Minor CAB. For PROD: CAB approval + HOTO doc + maintenance window + DB snapshot.

### 1. Prerequisites the code needs at deploy time (the usual miss)
Routing here is **registry-based**, not property-based — confirm these exist per env:
- **`common_service_endpoint`** rows for any new outbound `(srcSystemId, srvName)` the change introduced (URL + timeouts + pool). See the feature's `*-CONFIGURATION-SCRIPTS.md`.
- **Config / secrets:** new `application-{env}.properties` keys are templated to env vars, and those vars exist in the K8s ConfigMap/Secret (values from AWS Secrets Manager / `trueapp-config/<ENV>/`).
- **DB migrations / seed rows** (schema, error-mapping, system-config) applied to the env's database, backup taken first.

### 2. Build & image
```bash
# from the service root, e.g. trueapp-commonbe-reward/
mvn -s settings.xml clean verify -U            # build + tests (CodeArtifact settings)
# image: eclipse-temurin:17-jre-alpine base (see the service Dockerfile)
docker build -t <ecr>/trueapp-commonbe-<svc>:<env>-<tag> .
```
On Windows, whether local or on a build agent, `clean verify` executes unit
tests: follow the mandatory temporary Surefire locale safeguard in
`BACKEND-DEVELOPMENT.md`, and remove only the temporary POM insertion before
building the image or recording the final diff. Non-Windows CI environments use
their checked-in POM unchanged.

In CI this is automatic: `buildspec.yml` builds `main`, `review.buildspec.yml` builds PRs (AWS CodeBuild).

### 3. Push & roll out (EKS, namespace `trueapp`)
```bash
aws ecr get-login-password --region ap-southeast-1 | docker login --username AWS --password-stdin <ecr>
docker push <ecr>/trueapp-commonbe-<svc>:<env>-<tag>
# deploy via the trueapp-k8s-manifests repo (GitOps/kubectl), e.g.:
kubectl set image deployment/trueapp-commonbe-<svc> trueapp-commonbe-<svc>=<ecr>/…:<env>-<tag> -n trueapp
kubectl rollout status deployment/trueapp-commonbe-<svc> -n trueapp --timeout=5m
```
> Prefer the manifest/GitOps change in `trueapp-k8s-manifests` over an ad-hoc
> `kubectl set image` where the pipeline owns the deploy.

### 4. Verify (see `DEVOPS-OBSERVABILITY.md`)
- `kubectl rollout status` green; pods Ready, no crash-loop/restarts.
- Health: `curl https://trueapp-commonapi-<env>.true.th/<svc>/actuator/health`.
- Smoke the changed endpoint(s) with a real token; assert `status.statusType`, not just HTTP 200.
- Watch logs + Grafana for the first minutes; confirm no new error spike.

### 5. Rollback (know it before you need it)
```bash
kubectl rollout undo deployment/trueapp-commonbe-<svc> -n trueapp
kubectl rollout status deployment/trueapp-commonbe-<svc> -n trueapp
```
- DB: restore from the pre-deploy snapshot; keep migrations backward-compatible so a code rollback doesn't strand the schema.
- Feature-flag off (config/Redis toggle) is the fastest mitigation when the change is flagged.

## Guardrails & lessons

- **Config/registry, not hardcode.** Missing `common_service_endpoint` rows or K8s env vars are the most common “works in UAT, 500s in PROD” cause — verify §1 every promotion.
- **Backward-compatible migrations.** Deploy schema changes so both old and new code run against them; enables safe rollback.
- **One env at a time; watch before promoting.** Bake in UAT/PREPROD before PROD.
- **PROD is change-controlled.** No PROD deploy without CAB + window; capture the CAB ticket and post-deploy monitoring notes.
- **Least-privilege creds.** Pull secrets from Secrets Manager at deploy; never bake them into an image or commit them.

## Definition of Done

- [ ] Review + security gates passed; rollback plan ready.
- [ ] `common_service_endpoint` rows, config/secret keys, and DB migrations applied for the target env (backup taken).
- [ ] Image built (`mvn -s settings.xml clean verify`) and pushed; rollout green.
- [ ] Health + smoke of changed endpoints pass; logs/Grafana clean.
- [ ] PREPROD = Minor CAB; PROD = CAB ticket + window + snapshot recorded.

## Quick reference

| Task | Command / place |
|------|-----------------|
| Build (CodeArtifact) | `mvn -s settings.xml clean verify -U` |
| Rollout status | `kubectl rollout status deployment/trueapp-commonbe-<svc> -n trueapp` |
| Health | `curl https://trueapp-commonapi-<env>.true.th/<svc>/actuator/health` |
| Rollback | `kubectl rollout undo deployment/trueapp-commonbe-<svc> -n trueapp` |
| Manifests / config | `trueapp-k8s-manifests` · `trueapp-config/<ENV>` |
| Env deep-dive | `ARCHITECT-DESIGN-ANALYSIS-EXAMPLE.md` §12 (worked env scripts) |
