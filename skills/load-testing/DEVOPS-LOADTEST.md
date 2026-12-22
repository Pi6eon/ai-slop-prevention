# Skills — Load-Test Playbook (TrueApp)

> **Purpose:** Reusable playbook ("skill") for running **load / stress tests**
> against TrueApp `trueapp-commonbe-*` services in the **SIT** environment using
> **AWS EC2 + JMeter**, then uploading, sharing, and interpreting the results in
> a consistent, comparable format.
>
> **Companions:**
> - `../BACKEND-DEVELOPMENT.md` — implement a feature in the services (build + tests).
> - `../DEVOPS-CODECOMMIT-SYNC.md` — sync the source repos from CodeCommit.
> - `README.md` — how this file, `BACKEND-JMETER.md`, and `BACKEND-JMETER-FILES-UPLOAD.md` fit together.
> - **This file** — load-test a service once it's deployed to SIT.

Where `BACKEND-DEVELOPMENT.md` lands the code, this playbook **exercises it under load**
before it reaches production, and captures the evidence (JMeter dashboard +
Grafana CPU/memory) needed for a performance sign-off.

## Folder layout

```
skills/load-testing/
├── README.md                          # which suite to open
├── DEVOPS-LOADTEST.md                 # this file — the plan
├── BACKEND-JMETER.md                  # JMeter 5.6.3 functions
└── BACKEND-JMETER-FILES-UPLOAD.md     # upload mocks
```

---

## When to Use

- A service is deployed to **SIT** and you need to validate it under expected
  or peak concurrency **before production**, or reproduce a performance issue.
- You need a repeatable, comparable result (JMeter HTML dashboard + Grafana
  evidence) for an engineering / stakeholder sign-off.
- You want to stress a specific journey (e.g. OneLink `genLink`) with real
  TrueApp headers and auth, optionally with downstream dependencies mocked.

> **Why SIT (interim solution):** SIT reuses the **UAT** platform (image tag,
> Parameter Store, Secret Manager, RDS / Mongo / Redis) but runs in its own
> `sit` namespace against its own `postgres_sit` database. You can load-test in
> working hours **without impacting the UAT process** — as long as you don't
> recreate/patch shared data carelessly (see guardrails).

---

## Environment: SIT

| Item | Value |
|------|-------|
| Public endpoint | `https://trueapp-commonapi-uat.true.th/sit/` |
| Internal endpoint pattern | `http://{{service-name}}-sit-svc/sit` |
| Mockup endpoint | `http://trueapp-commonbe-mockup-sit-svc/mockup` |
| Common database | `postgres_sit` |
| Namespace | `sit` |
| Load-test host (EC2) | `deal_load_testing_1` (connect via **Session Manager**) |
| JMeter | `5.6.3` at `/home/ec2-user/jmeter5.6.3/apache-jmeter-5.6.3/bin/jmeter` |
| Result bucket (S3) | `s3://trueapp-cms-static-uat-667039408989/logs/{{path}}` |
| Result dashboard | `https://trueapp-static-uat.true.th/logs/{{path}}/index.html` |

> Every SIT request path is prefixed with `/sit` — e.g. the reward OneLink
> endpoint is `GET https://trueapp-commonapi-uat.true.th/sit/reward/v1/redeem/genLink?campaignId=...`.

---

## The Load-Test Contract

Follow these steps in order. Steps 0 and 8 are what keep the test **safe** and
its results **trustworthy**.

### 0. Plan the test (before touching anything)

Decide and write down, up front:
- **Target journey / endpoint(s)** and the SIT URL (with `/sit` prefix).
- **Concurrency model:** target VUs, ramp-up time, ramp-up step count, and hold
  duration. State the **forecast throughput (TPS)** and the **SLA** you'll judge
  against (usually P95/P99 response time + error%).
- **Auth:** a valid customer/guest **Bearer token** for the journey (passed at
  runtime, never hardcoded).
- **Downstream policy:** which dependencies to **mock** vs hit for real
  (see step 2). Rule of thumb: mock third parties (APIGW/AppsFlyer) and heavy
  upstreams so you measure *this* service, not the mock's provider.
- **Rate limits:** confirm any per-clientId throttle on the target
  (e.g. the OneLink utility endpoint is **60 req/min per clientId** via
  authproxy). Either keep VUs under the limit, spread clientIds, or test the
  **internal** `-sit-svc` endpoint to bypass authproxy.

### 1. Prepare the SIT environment / database (only if required)

Do this **once** after a fresh `postgres_sit`, or when you need UAT-fresh data.
Use **pgAdmin4 on AppStream**. **Back up first.**

```sql
-- Recreate postgres_sit (first time, or to reset to a clean UAT-like structure)
DROP DATABASE IF EXISTS postgres_sit WITH (FORCE);
CREATE DATABASE postgres_sit
    WITH OWNER = postgres ENCODING = 'UTF8'
    CONNECTION LIMIT = -1 IS_TEMPLATE = False;
```

Restore data from the `postgres` DB (pgAdmin Backup → Restore), then point SIT
traffic at the SIT-suffixed internal services (**run once** after recreate):

```sql
UPDATE common_service_endpoint
SET srv_endpoint_url = REPLACE(srv_endpoint_url, '-svc/', '-sit-svc/sit/')
WHERE srv_endpoint_url LIKE 'http://trueapp-commonbe-%-svc/%';
```

**Expected result:** SIT resolves to SIT-compatible internal services.

### 2. Configure mock endpoints (only for journeys that need them)

Point selected `srv_name`s at the SIT mockup service so the test avoids real
downstreams, then **restart** the affected deployment in **Lens**
(Workloads → Deployments → namespace `trueapp` → find the service → restart →
watch Pods go green).

```sql
-- Turn ON mockup (example: token / profile / NBA / offering)
UPDATE common_service_endpoint
SET srv_endpoint_url =
    CASE
        WHEN srv_endpoint_url LIKE 'https://test-apigw.dtac.co.th%'
            THEN REPLACE(srv_endpoint_url, 'https://test-apigw.dtac.co.th', 'http://trueapp-commonbe-mockup-sit-svc/mockup/sun/apigw')
        WHEN srv_endpoint_url LIKE 'http://trueapp-commonbe-profile-sit-svc/profile%'
            THEN REPLACE(srv_endpoint_url, 'http://trueapp-commonbe-profile-sit-svc/profile', 'http://trueapp-commonbe-mockup-sit-svc/mockup/sun/profile')
        ELSE srv_endpoint_url
    END,
    updated_dttm = NOW()
WHERE status = 'A' AND srv_name IN (
    'GetToken', 'GetNBAStates', 'QueryPersonalizeProductOffering', 'GetProfileFromDigitalID'
);
```

Reverse the `REPLACE` direction to **turn mock OFF** after testing. Always
revert mocks once you're done.

**Expected result:** the target service calls the mock instead of the real
downstream during the run.

### 3. Build the JMeter test plan (`.jmx`)

Create one `.jmx` per API operation (HTTP method and route). Keep the operation fixed in the file; do not combine endpoints behind a job selector or multiple HTTP samplers. Host, credentials, load settings, and test data can still be supplied at runtime.

Include the operation in the service slug so each plan has a distinct name:

```
trueapp_testplan_{service}_{env}_{concurrency}.jmx
# e.g. trueapp_testplan_thematic_dealist_sit_180.jmx
```

Set concurrency explicitly (Thread Group or Concurrency Thread Group):
- **Target Concurrency** — max simulated users
- **Ramp-Up Time** — time to reach the target
- **Ramp-Up Step Count** — number of increments

> Team baseline example: **150 threads / 15-min ramp-up / 15 steps** → +10 users
> every 60s until 150 are active, then hold.

Every TrueApp request needs the standard headers (HTTP Header Manager):

| Header | Value |
|--------|-------|
| `Content-Type` | `application/json` |
| `Authorization` | `Bearer ${__P(token,CHANGE_ME)}` (pass at runtime with `-Jtoken=...`) |
| `sourceSystemId` | `trueapp` |
| `sessionId` | `${__UUID()}` |
| `deviceId` | `JMeter-SIT` |
| `platform` | `ANDROID` / `IOS` |
| `language` | `EN` / `TH` |
| `version` | app version, e.g. `10.5.0` |

Add a **ResponseAssertion** on HTTP `200`, set connect/response **timeouts to
8000 ms**, and a **Summary Report** writing to `trueapp-result.jtl`.

> A complete, ready-to-edit starter plan (`trueapp_api_testplan.jmx`) with all
> of the above is in
> `skills/loadtest/How to run TrueApp load tests on AWS JMeter in SIT.md` — copy
> it, then swap `API_PATH`/`BASE_HOST` for the endpoint under test.

### 4. Upload the plan to the EC2 host

Connect to `deal_load_testing_1` via AWS Console → **Session Manager**, then:

```bash
sudo su - ec2-user
mkdir loadtest1 && cd loadtest1
nano trueapp_testplan1.jmx      # paste the .jmx, Ctrl+X → y → Enter
```

**Expected result:** the `.jmx` is on the host in its working directory and uses
the SIT endpoint.

### 5. Run the test (immediate)

```bash
/home/ec2-user/jmeter5.6.3/apache-jmeter-5.6.3/bin/./jmeter -n \
  -t /home/ec2-user/loadtest1/trueapp_testplan1.jmx \
  -l /home/ec2-user/loadtest1/trueapp-result.jtl \
  -e -o /home/ec2-user/loadtest1/result \
  -Jtoken=<access-token>
```

`-n` non-GUI · `-t` test plan · `-l` raw JTL · `-e -o` generate HTML dashboard ·
`-Jtoken` injects the Bearer token.

**Expected result:** JMeter finishes and produces the JTL + HTML dashboard.

### 6. Or schedule it for a specific Bangkok time

Runs JMeter then uploads the result to S3 in one queued `at` job:

```bash
echo "/bin/sh -c '/home/ec2-user/jmeter5.6.3/apache-jmeter-5.6.3/bin/./jmeter -n \
  -t {{path-of-jmx-file}} -l {{path-of-jtl-file}} -e -o {{result-path}} \
  && aws s3 cp {{result-path}} s3://trueapp-cms-static-uat-667039408989/logs/{{s3-result-path}} --recursive' \
  > {{path-of-logs-txt-file}} 2>&1" \
  | at $(TZ='UTC' date -d '{{YYYY-MM-DD HH:MM}} +07:00' +'%I:%M %p %m%d%y')
```

Alternative team wrapper (where available on the host):
- `./cli.sh --all` — prompts for date, jmx filename, start time, interval, pod
  filter, token, and extra log duration.
- `./cli.sh -l` — list queued jobs · `./cli.sh -r {pod id}` — remove one.

**Expected result:** the job is queued and starts at the planned Bangkok time.

### 7. Upload & share the result

```bash
aws s3 cp /home/ec2-user/loadtest1/result \
  s3://trueapp-cms-static-uat-667039408989/logs/loadtest1/result --recursive
```

Open the dashboard:
`https://trueapp-static-uat.true.th/logs/loadtest1/result/index.html`

### 8. Record results + verify infra (the sign-off)

**a) JMeter dashboard** — capture the same sections every time so runs are
comparable:

| Metric group | Record | Judge by |
|---|---|---|
| Test window | actual start/end (local time) | correlate with Grafana |
| APDEX | score + thresholds | ~1.0 = strong UX |
| Request summary | PASS / FAIL ratio | ~100% PASS |
| Statistics | samples, fails, error % | high volume + ~0% error = stable |
| Response times | avg, min, max, median, **P90 / P95 / P99** | avg ≪ SLA; watch **P99** |
| Throughput | transactions/sec | meets the planned forecast |
| Network | recv / sent KB/sec | spot payload-heavy calls |

**b) Grafana** — open the deployment dashboard (e.g.
`trueapp-commonbe-reward-sit-deploy`), set `pod_name=All` and
`container_name=All`, and **match the time range to the test window**. Capture
CPU% and memory% (current + trend) and note any spikes, instability, or pod
restarts. A healthy run shows stable CPU/memory with no sustained exhaustion.

**Expected result:** a standard, reviewable record where the JMeter dashboard
and Grafana evidence agree.

---

## Worked example: OneLink `genLink` (feature `2026-06_reward_privilege-onelink-service`)

A realistic TrueApp journey to load-test, using this repo's OneLink feature.

- **Endpoint (reward BFF):**
  `GET https://trueapp-commonapi-uat.true.th/sit/reward/v1/redeem/genLink?campaignId={id}`
  Headers: `Authorization: Bearer <customer JWT>`, `platform`, `sourceSystemId`,
  `sessionId`, `language`, `version` (brand dtac/trueyou is derived from the JWT).
- **Cache behavior → two scenarios worth measuring separately:**
  - **Warm cache** (Redis `onelink:campaign:{id}` hit): reuse **one** `campaignId`
    across all VUs → measures the fast in-memory path.
  - **Cold cache** (miss → utility → AppsFlyer): use a **CSV Data Set** of unique
    `campaignId`s → measures the full generation path and the utility hop.
- **Mock the third party.** The utility calls AppsFlyer via the endpoint registry
  (`TRUEAPP.GenerateOneLink`). For load tests, point that `common_service_endpoint`
  row at the SIT **mockup** so you don't hammer (or get throttled by) real
  AppsFlyer — and measure *our* latency, not theirs.
- **Respect the rate limit.** The utility endpoint (`POST /sit/utility/v1/deeplink/gen`)
  is **60 req/min per clientId** via authproxy. To push higher throughput, load
  the reward endpoint (warm-cache path avoids the utility hop entirely), rotate
  clientIds, or target the **internal** `-sit-svc` endpoint to bypass authproxy.
- **Graceful degradation is a valid result.** If the utility/AppsFlyer path is
  saturated, the reward service returns the home-privilege fallback
  (`isFallback:true`) or omits `genlink` — the run should still show low error%
  because the API degrades rather than 5xx-ing. Assert on `status.statusType`,
  not just HTTP 200.

---

## Guardrails & lessons

- **Back up before you touch `postgres_sit`.** Recreate/restore and the
  `common_service_endpoint` rewrite are destructive to SIT data — back up first,
  and only run the rewrite **once** after a recreate.
- **SIT shares UAT infra.** Don't run heavy stress during active UAT windows;
  schedule off-peak (step 6). SIT DB/cache instances are UAT-class — a runaway
  test can affect UAT.
- **Mocks are opt-in and must be reverted.** Turn mocks on only for the journey
  that needs them, restart the deployment in Lens, and turn them **off** after.
- **Never hardcode tokens.** Pass with `-Jtoken=...`; tokens expire — refresh
  before a long/scheduled run.
- **Measure the service, not the mock provider.** Mock third parties (APIGW,
  AppsFlyer) so results reflect TrueApp code.
- **Correlate immediately.** Grab the JMeter window + Grafana screenshots right
  after the run while timestamps are easy to line up.
- **Internal vs public endpoint.** The public `/sit/` path goes through
  authproxy (auth + rate limit); the internal `-sit-svc/sit` path does not. Pick
  deliberately based on what you're testing.
- **Routing is registry-based.** Endpoints resolve from `common_service_endpoint`
  (`sourceSystemId`, `srv_name`) — there is no per-service `base-url`. See
  `steering/framework-core-usage.md` and `steering/apigw-southbound-mapping.md`.

---

## Definition of Done

- [ ] Test plan committed with the standard name (`trueapp_testplan_{service}_{env}_{concurrency}.jmx`).
- [ ] Ran on `deal_load_testing_1` against the correct **SIT** endpoint (`/sit`).
- [ ] Any mocks enabled were **reverted**; any recreated DB was restored from backup.
- [ ] HTML dashboard uploaded to S3 and reachable at the static URL.
- [ ] Result summary recorded (APDEX, PASS/FAIL, response times incl. **P99**, throughput, network).
- [ ] Grafana CPU/memory captured for the **same time window**; no instability.
- [ ] Verdict stated vs the SLA/forecast set in step 0 (pass / needs tuning), with evidence links.

---

## Quick reference

| Task | Command / location |
|------|--------------------|
| Connect to host | AWS Console → Session Manager → `deal_load_testing_1` → `sudo su - ec2-user` |
| Run now | `jmeter -n -t <jmx> -l <jtl> -e -o <result> -Jtoken=<token>` |
| Schedule | `... | at $(TZ='UTC' date -d '<YYYY-MM-DD HH:MM> +07:00' +'%I:%M %p %m%d%y')` |
| Upload | `aws s3 cp <result> s3://trueapp-cms-static-uat-667039408989/logs/<path> --recursive` |
| View dashboard | `https://trueapp-static-uat.true.th/logs/<path>/index.html` |
| SIT public base | `https://trueapp-commonapi-uat.true.th/sit/` |

## References

- Source runbooks (folded into this skill): `skills/loadtest/How to loadtest on AWS EC2 Staging-UAT-SIT.md`, `skills/loadtest/How to run TrueApp load tests on AWS JMeter in SIT.md`
- Confluence: *How to loadtest on AWS EC2 Staging/UAT/SIT* (page `3777298570`) · *Loadtest [Lunar]* (page `4824563749`) · *pgAdmin4 on AppStream* (`3717169297`) · *How to use Lens* (`3696591192`) · *How to Access AWS Console* (`3742695724`) · Monitoring (`/wiki/x/AgDnBgE`)
- Repo context: `steering/framework-core-usage.md`, `steering/apigw-southbound-mapping.md`, `steering/schedule-jobs-maintenance.md`, `docs/aws-infra-database-resources-en.md`, `docs/trueapp-manual-en.md`
- Related skills: `BACKEND-DEVELOPMENT.md` (build the feature), `features/LUNAR/2026-06_reward_privilege-onelink-service/phase3/` (OneLink deliverables used in the worked example)
