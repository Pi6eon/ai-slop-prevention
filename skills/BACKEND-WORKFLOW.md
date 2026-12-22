# Backend Developer Workflow for Lunar Squad

9คู่มือนี้สรุปลำดับการทำงานของ **Backend Developer** สำหรับทีม **Squad** ภายใต้ TrueApp (Universe) ตั้งแต่รับ Specs จาก SA ไปจนถึงเตรียม deployment script สำหรับ **Pre-prod** และ support การขึ้น **Production** ในแต่ละ feature release ของแต่ละ EPIC

เอกสารนี้เหมาะใช้เป็น baseline workflow ร่วมกันระหว่าง SA, Developer, QA, AM และผู้เกี่ยวข้องใน release cycle เพื่อให้ลด missed step, ลด human error และทำให้ส่งมอบงานได้สม่ำเสมอ

# ภาพรวมบทบาท Backend Developer

| ช่วงงาน | บทบาทหลักของ Backend Developer | ผลลัพธ์ที่ต้องมี |
| --- | --- | --- |
| รับมอบงานจาก SA | ทำความเข้าใจ requirement, design, impact และ dependency | Development plan, clarified scope, open questions |
| พัฒนาและทดสอบ | เขียน code, unit test, integration preparation, config support | พร้อม deploy ใน environment ทดสอบ |
| เตรียม release | จัดทำ script, image/version, config list, rollback plan, sanity checklist | Deployment-ready package |
| Pre-prod / Production support | support SA/AM ระหว่าง deploy, validate logs และช่วย rollback ถ้าจำเป็น | deployment outcome, issue resolution, post-deploy confirmation |

# End-to-End Workflow ต่อ 1 Feature Release

**หลักคิดสำคัญ:** 1 feature release ควรมี artifact ครบตั้งแต่ code, config, DB/script, image version, sanity test, rollback plan และ deployment notes ก่อนถึงวัน release จริง

## 1. รับ Specs จาก SA

เมื่อ SA ส่งเอกสารจาก AI-SDLC หรือ detailed design มาให้ Backend Developer ต้องเริ่มจากการ review ให้ครบทั้งเชิง business และ technical impact

| สิ่งที่ต้องตรวจ | รายละเอียดที่ควรเช็ก | สิ่งที่ควรได้กลับไป |
| --- | --- | --- |
| Scope feature | API ใหม่/แก้ API เดิม, logic, validation, error code, downstream integration | ขอบเขตงานชัดเจน |
| Technical design | sequence, component impact, data flow, auth/authz, cache, retry, timeout | technical approach ที่ implement ได้จริง |
| Data/config impact | DB migration, SQL seed/config, Parameter Store, Secrets, endpoint table และ post-config API calls เช่น curl สำหรับ init process หรือ cleanup/reload cache ผ่าน API | รายการสิ่งที่ต้องเตรียมก่อน deploy |
| Non-functional | logging, monitoring, security, performance, backward compatibility | risk list และ mitigation |

* [ ] อ่าน requirement/design ให้ครบก่อน estimate
* [ ] รวบรวมคำถามหรือ gap ส่งกลับ SA ให้เคลียร์ก่อนเริ่ม dev
* [ ] ยืนยัน API contract, request/response, error code และ dependency กับระบบปลายทาง

หากพบว่า spec ยังไม่ชัด เช่น field definition, business rule, fallback behavior, rollback data strategy หรือ config ownership ต้องเคลียร์กับ SA ก่อนเริ่มลงมือพัฒนา เพื่อป้องกัน rework ช่วงท้าย release

## 2. แตกงานจาก EPIC เป็น Feature Tasks

หลังเข้าใจ spec แล้ว Developer ควรแตกงานจากระดับ EPIC ลงมาเป็น task ที่ deploy ได้จริงต่อ feature

| หมวดงาน | ตัวอย่างงานของ Backend Developer | หมายเหตุ |
| --- | --- | --- |
| Application code | controller, service, client, mapper, validation, exception handling | ควรแยก commit ตาม logical change |
| Database | DDL, DML, migration, index, backfill, verification SQL | ต้องมี rollback script คู่กัน |
| Configuration | application properties, parameter keys, secret references, endpoint registry | ห้าม hardcode ค่า sensitive |
| Infra/K8s | deployment values, config map, cronjob, service account หรือ manifest เพิ่มเติม | กรณีมี service ใหม่หรือ job ใหม่ |
| Testing | unit test, integration scenario, mock data, sanity test cases | ต้องรองรับ UAT และ post-deploy validation |

## 3. Templates สำหรับ Jira Card และ Branch Name

ก่อนเริ่ม development ควรสร้าง Jira card และ branch ให้มีรูปแบบมาตรฐานเดียวกัน เพื่อให้ง่ายต่อการ trace งานกลับไปยัง EPIC, feature, pull request, deployment package และ release note

### 3.1 Jira card name template

| ประเภทงาน | Template | ตัวอย่าง |
| --- | --- | --- |
| Feature / API implementation | `BE - [Feature name] - [Action / API / Scope]` | `BE - Reward OneLink - Generate OneLink API` |
| Configuration / Deployment preparation | `BE - [ENV] Configuration for [Feature name]` | `BE - PREPROD Configuration for Reward OneLink` |
| Performance / Load test | `BE - Load test [Feature name / service]` | `BE - Load test Reward OneLink service` |
| Bug fix | `BE - Fix [Issue summary] for [Feature name]` | `BE - Fix token validation for Reward OneLink` |

### 3.2 Jira card description template

| Section | รายละเอียดที่ควรใส่ |
| --- | --- |
| Background / Objective | อธิบายที่มาของงาน, business goal, EPIC ที่เกี่ยวข้อง และเหตุผลที่ต้องทำ card นี้ |
| Scope of Work | ระบุ service/repo, API, DB, config, dependency, environment และสิ่งที่ต้อง implement หรือปรับแก้ |
| Technical Details | สรุป request/response, table/config key, endpoint, error handling, cache behavior, downstream integration และ post-config API/curl ถ้ามี |
| Acceptance Criteria | ระบุเงื่อนไขที่ถือว่างานเสร็จ เช่น API ใช้งานได้, unit test ผ่าน, config verify สำเร็จ, load test ผ่าน หรือ sanity test ผ่าน |
| Deployment / Rollback Notes | ระบุ script, image tag, config, verification step, rollback step และผลกระทบหาก deploy ไม่สำเร็จ |

### 3.3 ตัวอย่าง Jira card description

```text
Background / Objective
- Support [Feature name] under EPIC [EPIC key/name]
- Objective: [short business/technical objective]

Scope of Work
- Service / Repo: [service-name]
- API / Job / Module: [endpoint or component]
- DB impact: [DDL/DML/table/index or N/A]
- Config impact: [Parameter Store / Secret Manager / application.properties or N/A]
- Dependency: [downstream service / external partner / cache / queue]

Technical Details
- Request / Response change: [summary]
- Error handling: [expected error codes / fallback]
- Cache behavior: [reload / cleanup / init process if required]
- Post-config API / curl: [required command or N/A]

Acceptance Criteria
- [ ] Code implemented and reviewed
- [ ] Unit test / integration test passed
- [ ] Config / DB verification passed
- [ ] Sanity test steps prepared
- [ ] Rollback plan prepared

Deployment / Rollback Notes
- Deploy order: [SQL -> config -> service deploy -> curl/cache reload -> verify]
- Rollback: [rollback image / rollback SQL / restore config / cleanup cache]
```

### 3.4 Branch name template

Branch name ควรอ่านแล้วรู้ว่าเป็นงานประเภทใด ผูกกับ Jira card ใด และเกี่ยวกับ feature ไหน โดยใช้ตัวพิมพ์เล็กและคั่นคำด้วย hyphen เพื่อลดปัญหาการใช้งานข้ามเครื่องมือ

| ประเภท Branch | Template | ตัวอย่าง |
| --- | --- | --- |
| Feature | `feature/[jira-key]-[short-feature-name]` | `feature/lnr-3578-reward-onelink-config` |
| Bug fix | `bugfix/[jira-key]-[short-issue-name]` | `bugfix/lnr-3601-fix-onelink-token-validation` |
| Hotfix | `hotfix/[jira-key]-[short-issue-name]` | `hotfix/lnr-3610-fix-production-cache-reload` |
| Config only | `config/[jira-key]-[env]-[short-config-name]` | `config/lnr-3578-preprod-reward-onelink` |
| Load test / Performance | `test/[jira-key]-loadtest-[service-or-feature]` | `test/lnr-3562-loadtest-reward-onelink` |

## 4. Development Implementation

ในช่วง implementation Backend Developer รับผิดชอบการทำ code ให้ตรงกับ design และต้องคำนึงถึง release readiness ตั้งแต่แรก ไม่ใช่รอปลายทาง

### แนวทางทำงานที่แนะนำ

- สร้าง branch ตาม convention ของทีมและผูกกับงาน/EPIC ให้ชัด
- เขียน code ให้สอดคล้องกับ existing architecture และ coding pattern ของ service
- เพิ่ม unit test และกรณี error path ที่สำคัญ
- เพิ่ม structured logs ให้เพียงพอสำหรับ debug หลัง deploy
- หลีกเลี่ยง breaking change ถ้า API เดิมยังมี consumer เดิมใช้งานอยู่
- แยก config ออกจาก code และเตรียมค่าผ่าน trueapp-config / Parameter Store / Secrets ตามประเภท

## 5. Code Review และ Technical Validation

ก่อน merge ต้องมีการ review เทียบกับ design และมาตรฐานของทีม

| หัวข้อ review | สิ่งที่ควรตรวจ | ผลกระทบถ้าพลาด |
| --- | --- | --- |
| Business correctness | logic ตรง requirement, edge case ครบ | UAT fail หรือ behavior ผิด |
| API contract | field, status code, error code, backward compatibility | consumer integration พัง |
| Performance | N+1, unnecessary calls, query efficiency, caching | latency สูงหรือโหลดระบบมากเกินไป |
| Security | secret handling, auth, PII masking, log sensitivity | ข้อมูลรั่วหรือไม่ผ่าน security review |
| Operability | log, monitor point, feature toggle/config readiness, rollback friendliness | แก้ปัญหาหน้างานยาก |

## 6. เตรียมสิ่งที่ต้องใช้สำหรับ UAT / Release

เมื่อ code พร้อมแล้ว Developer ไม่ควรหยุดแค่ merge แต่ต้องแพ็กข้อมูลสำหรับใช้งานต่อใน release flow ด้วย

### สิ่งที่ต้องเตรียม

- รายการ service ที่ได้รับผลกระทบ
- image tag / artifact version ที่จะใช้ deploy
- SQL scripts แยกตามลำดับรัน
- verification SQL
- rollback SQL
- parameter / secret / config list
- sanity test scenario หลัง deploy
- known limitations / risk notes

### รูปแบบที่ควรสื่อสารกับ SA

- สิ่งที่ต้องทำก่อน deploy
- สิ่งที่ deploy ระหว่าง implementation window
- สิ่งที่ต้อง verify หลัง deploy
- เงื่อนไข GO / NO-GO
- เงื่อนไข rollback

## 7. การเตรียม Deployment Scripts สำหรับ Pre-prod

ช่วงนี้เป็นจุดที่ Backend Developer มีบทบาทสำคัญมาก เพราะ script ที่ดีจะช่วยให้ SA/AM deploy ได้เร็วและปลอดภัยขึ้น

**เป้าหมาย:** script ต้อง **run ได้จริง, verify ได้จริง, rollback ได้จริง** และต้องเรียงลำดับชัดเจน

| ประเภท script / item | สิ่งที่ Backend Developer ต้องเตรียม | Best practice | ตัวอย่างจากงานจริง |
| --- | --- | --- | --- |
| DB Migration | CREATE/ALTER/INDEX/INSERT script | แยกไฟล์ตาม step และทดสอบกับ schema ใกล้เคียง preprod | สร้าง table, index, config rows |
| Verification SQL | SELECT ตรวจ object/data หลังรัน | ต้องตอบคำถามได้ว่า deploy สำเร็จหรือยัง | ตรวจ srv\_id, srvauth\_id, row count, expected config |
| Rollback SQL | DELETE/UPDATE/restore script | เขียนย้อนตามลำดับ dependency | ลบ child rows ก่อน parent rows |
| Secret Manager | ระบุ secret name/key ที่ต้องสร้างหรือแก้ เช่น OneLink ID, AppsFlyer API key, FE key และ owner ผู้ใส่ค่าจริง | ห้ามใส่ secret value ลง code หรือเอกสาร public; ใช้ placeholder และยืนยันว่า service อ้างอิงผ่าน environment variable ถูกต้อง | LNR-3578: เตรียม ONELINK\_ID, APPSFLYER\_API\_KEY, FE\_KEY\_TRUEAPPWEB สำหรับ Reward/Utility OneLink |
| Parameter Store / application properties | กำหนด path, branch ใน trueapp-config, property ที่เพิ่ม/แก้ และ mapping ไปยัง Secret Manager | แยกตาม service และ environment, review diff ก่อน merge และให้มี checklist ตรวจ key/path ไม่ผิด environment | LNR-3578: เพิ่ม onelink.\* ใน RWD และสร้าง config path ใหม่ของ Utility เช่น /trueapp-commonbe/XXXX/trueapp-commonbe-utilty/conf/application.properties |
| Endpoint / authorize config | เตรียม DML สำหรับ common\_service\_endpoint, common\_requestor\_srv\_authorize, common\_api\_inventory และ common\_group\_api\_authorize รวมถึง curl/API call หลัง config สำหรับ init process หรือ cleanup/reload cache ตามที่ feature ต้องใช้ | มี pre-check กัน duplicate, วิธีหา next ID, verification SQL, ระบุ curl command พร้อม expected response และลำดับการ call API หลังแก้ authorize/config ให้ชัดเจน | LNR-3578: เพิ่ม GenerateOneLink, GenerateDeeplink, GetTokenGuest และรัน curl เพื่อ reload authorizeCache หรือ init/cleanup cache หลัง insert authorize config |
| Service version / image tag | ระบุ service, image tag, branch/commit และ dependency ระหว่าง service | ผูก version กับ release note และยืนยันว่า source code merge ครบก่อน freeze package | LNR-3578: Reward 1.4.0, Utility 1.0.0, trueapp-config branch EPIC/LNR-2875-True-App-Lite-Dtac-web-version |
| Deploy Notes | service name, image tag, replica concern, startup dependency | ระบุ checkpoint หลัง deploy เช่น pods healthy, no ERROR logs | deploy microservice + verify Splunk + sanity |

### Checklist สำหรับ Pre-prod script package

* [ ] มี script หลักครบทุกไฟล์และเรียงลำดับการรัน
* [ ] มี verification script หลังแต่ละ step สำคัญ
* [ ] มี rollback script ที่ทดสอบ logic แล้ว
* [ ] มีรายการ parameter/secrets/config ที่ต้องเพิ่มหรือแก้ไข
* [ ] มี image tag ที่ถูกต้องสำหรับ service ที่เกี่ยวข้อง
* [ ] มี sanity test steps แบบสั้น ชัด และวัดผลได้
* [ ] มี post-config curl/API call ที่ต้องรันหลัง DML/config change พร้อม endpoint, header/auth, payload, expected response และ rollback/cleanup step ถ้าจำเป็น

## 8. Performance / Load Test Readiness

สำหรับ feature ที่มี traffic สูง, มี downstream integration ใหม่ หรือเป็น critical API เช่น Reward OneLink Backend Developer ต้องเตรียมและ support load test ก่อนเข้าสู่ pre-prod / production release decision

| ขั้นตอน | สิ่งที่ Backend Developer ต้องทำ | Output / Evidence | ตัวอย่างจากงานจริง |
| --- | --- | --- | --- |
| กำหนด scope load test | ระบุ API, environment, dependency, mock endpoint และ token/test data ที่ต้องใช้ | Load test scope และ prerequisite ชัดเจน | LNR-3562: load test ที่ SIT สำหรับ /sit/reward/v1/redeem/genLink?campaignId=112317 และ mock /sit/utility/v1/deeplink/gen |
| เตรียม test data / auth | เตรียม customer token, request headers, campaignId และ mock response ให้ตรงกับ scenario จริง | curl หรือ JMeter variables ที่ reproduce ได้ | Get customer token จาก authen/v1/login แล้วใช้ยิง Reward genLink API |
| ออกแบบ profile การยิง | ตกลง concurrent users, ramp-up, initial delay, pass test และ burst test | Test plan ที่ระบุ load profile และ acceptance criteria | LNR-3562: concurrent 150, 300, 450, 1500, 3000, 4500 พร้อม ramp-up 15 และ init 15 |
| Monitor ระหว่างทดสอบ | ดู application logs, pod usage, DB/Aurora/RDS, Redis/Valkey และ Grafana metrics | หลักฐานว่า service และ dependency รับโหลดได้ | ตรวจ EC2 loadtest job, pod usage, Aurora/RDS dashboard, ElastiCache/Valkey และ Grafana sidecar/main |
| สรุปผลและ decision | รวบรวม dashboard, screenshot, error rate, latency, resource usage และข้อเสนอ tuning หรือ go/no-go | Load test report / evidence links สำหรับแนบ release package | แนบ JMeter Pass Dashboard, Burst Dashboard, pod usage logs และ excel load test detail |

### Checklist สำหรับ Load Test

* [ ] มี API endpoint, request headers, token และ test data ครบ
* [ ] มี mock/stub สำหรับ downstream ที่จำเป็น และยืนยันว่า behavior ใกล้เคียง scenario จริง
* [ ] มี load profile แยก pass และ burst พร้อม acceptance criteria
* [ ] เก็บผล JMeter dashboard, pod usage, DB, Redis/Valkey และ Grafana ครบ
* [ ] สรุป bottleneck, tuning action, risk และ decision สำหรับ release

## 9. Demo Sprint / Sprint Review Readiness

ก่อนปิด sprint หรือส่งมอบ feature สำคัญ Backend Developer ควรเตรียม Demo Sprint / Sprint Review ให้เห็นทั้ง business outcome, technical behavior, evidence จาก environment จริง และประเด็นที่ต้อง follow-up ต่อ

| หัวข้อ Demo | สิ่งที่ต้องเตรียม | Output / Evidence | ตัวอย่างจากงานจริง |
| --- | --- | --- | --- |
| Demo scope | สรุป feature/job/API ที่จะ demo, repository ที่เกี่ยวข้อง และ scenario ที่จะโชว์ | Agenda และ scope ที่ PO/SA/QA เข้าใจตรงกัน | BE Demo: Batch Favorite Cleanup Expired and Cleanup All |
| Demo data | เตรียม mock data, SQL setup, expected before/after result และ rollback/cleanup data หลัง demo | ข้อมูลทดสอบที่ reproduce ได้ | เตรียม scenarios: expired campaign confirmed, campaign renewed, expired 5xx retry, cleanup all by retention duration |
| Execution steps | เตรียม curl/API call, job trigger, request headers, payload และ expected response ให้ครบ | Runbook สำหรับ demo และ QA retest | Trigger CronJob endpoint `/favorite-cleanup/expired` และ `/favorite-cleanup/all` |
| Validation evidence | เตรียม verification SQL, logs query, screenshot/dashboard และผลลัพธ์ที่ยืนยันว่า behavior ถูกต้อง | หลักฐานประกอบ Sprint Review และใช้ investigate ย้อนหลังได้ | Athena logs query เพื่อดู cleanup progress, complete result, request header/body และ error path |
| Q&A / Decision | เตรียม talking points, known limitation, risk, operational note และ follow-up item | สรุปคำถาม/คำตอบและ action item หลัง review | อธิบายเหตุผลเรื่อง Redis lock, TTL, scheduler service แยก repo และ config ใน `rwd_system_config` |

**ตัวอย่าง Demo Sprint / Sprint Review:** [BE Demo: Batch Favorite Cleanup Expired and Cleanup All \[Published\]](https://trueomx.atlassian.net/wiki/spaces/Lunar/pages/5619875897/BE+Demo+Batch+Favorite+Cleanup+Expired+and+Cleanup+All+Published)

### Checklist สำหรับ Demo Sprint / Sprint Review

* [ ] มี agenda, scope และ expected outcome ของ demo ชัดเจน
* [ ] มี demo data / SQL setup / verification SQL ที่รันซ้ำได้
* [ ] มี curl/API/job trigger พร้อม headers, payload และ expected response
* [ ] มี logs query หรือ dashboard สำหรับยืนยัน success/error path
* [ ] สรุป Q&A, limitation, risk และ follow-up item หลัง Sprint Review

## 10. Logs Message Design & Investigation Readiness

นอกจากการเขียน code แล้ว Backend Developer ควรออกแบบ logs message ตั้งแต่ก่อนเริ่มพัฒนา และสรุป logs message หลังพัฒนาเสร็จ เพื่อให้ QA, SA และทีม support ใช้ investigate BUG/ISSUE, UAT และ production incident ได้เร็วขึ้น

| ช่วงงาน | สิ่งที่ต้องทำ | แนวทาง / Best practice | Output ที่ต้องมี |
| --- | --- | --- | --- |
| ก่อนพัฒนา | Design logs message ตาม critical flow, success path, error path, config switch, cache, downstream call และ async/job process | กำหนด keyword ให้ search ได้ง่าย, มี correlation/txId, ไม่ log secret/PII และแยก Info/Success/Error ให้ชัด | Logs message design หรือ Jira task สำหรับ investigation |
| ระหว่างพัฒนา | Implement structured logs ให้ครบตาม design และทดสอบว่า query/filter ใช้งานได้จริง | ใช้ wording คงที่, ใส่ key field เช่น campaignId, brand, jobName, config value state, status/error code เท่าที่ปลอดภัย | Code + unit/integration evidence ที่ logs ครอบคลุม flow สำคัญ |
| หลังพัฒนา | สรุป logs message และ Athena/Splunk query แยกตาม Info, Success, Error และ scenario ที่ QA ต้อง verify | แนบตัวอย่าง query ที่ copy ไปใช้ได้ และระบุ service, year/month/day, endpoint, transaction keyword หรือ job keyword | Investigation guide สำหรับ QA Testing, BUG/ISSUE และ post-deploy monitoring |

### ตัวอย่าง Logs Message สำหรับ Reward OneLink

อ้างอิง task  ซึ่งสรุป Athena query logs message สำหรับ Reward OneLink เพื่อใช้ investigate API `/redeem/genLink`, Startup Logs และ Scheduler Logs

```sql
-- API Logs for /redeem/genLink
AND (log_content LIKE '%_en_ink %' OR log_content LIKE '%_ne_ink %') -- Show all

-- Info
AND log_content LIKE '%getGenLink % campaignId: %, brand: %' -- Request values of campaignId and brand
AND log_content LIKE '%genLink % onelink.genlink.endpoint.enabled=false%' -- Turn-OFF deepLink url
AND log_content LIKE '%OneLink % onelink.enabled=false%' -- Turn-OFF genLink service
AND log_content LIKE '%OneLink cache hit for campaignId %' -- DeepLink cache hit
AND log_content LIKE '%OneLink cache miss for campaignId %' -- DeepLink cache missed
AND log_content LIKE '%End Get Redeem GenLink :*' -- genLink response

-- Success
AND log_content LIKE '%Generated OneLink share url for %' -- New deepLink from Utility service
AND log_content LIKE '%genLink resolved for campaignId %' -- genLink success

-- Error
AND log_content LIKE '%genLink % campaignId % 400%' -- Blank campaignId, return T-RWD-40001
AND log_content LIKE '%genLink % campaignId % 500%' -- Utility Service and fallbackLink Cache fail, return T-RWD-50001
AND log_content LIKE '%OnelinkCacheService getShareUrl error for campaignId %'
AND log_content LIKE '%OneLink deal-link generation failed for campaignId %'
AND log_content LIKE '%Error in getGenLink for campaignId %'

-- Startup Logs for OneLink
AND log_content LIKE '%renew_fallback_link% startup seed %' -- Show all
AND log_content LIKE '%Skipping OneLink fallback startup seed (enabled=%, initOnStartup=%)%' -- Check config
AND log_content LIKE '%OneLink renew fallback link % succeeded%' -- Generate fallbackLink success
AND log_content LIKE '%OneLink renew fallback link % failed%'
AND log_content LIKE '%OneLink renew fallback link % error%'

-- Scheduler Logs for OneLink
AND log_content LIKE '%renew_fallback_link% scheduled renewal %' -- Show all
AND log_content LIKE '%OneLink disabled; skipping fallback renewal%' -- Check config
AND log_content LIKE '%OneLink renew fallback link % succeeded%' -- Generate fallbackLink success
AND log_content LIKE '%OneLink renew fallback link % failed%'
AND log_content LIKE '%OneLink renew fallback link % error%'
```

### Checklist สำหรับ Logs Message

* [ ] มี logs design ก่อนเริ่ม dev ครอบคลุม request, response, config, cache, downstream, success และ error
* [ ] ระบุ keyword/correlation ที่ search ได้จริงใน Athena/Splunk/Grafana Loki
* [ ] ตรวจว่า logs ไม่เปิดเผย secret, token, PII หรือ payload sensitive
* [ ] มี query ตัวอย่างสำหรับ QA Testing และ BUG/ISSUE investigation
* [ ] แนบ logs summary ใน Jira/Confluence หลังพัฒนาเสร็จ และส่งต่อให้ QA/SA ใช้งาน

## 11. Support การจัดทำ MOP / HOTO กับ SA

โดยทั่วไป SA จะเป็น owner เอกสาร MOP หรือ HOTO แต่ Backend Developer ต้องส่งข้อมูลเชิงเทคนิคให้ครบ เพื่อให้เอกสาร deploy ใช้งานได้จริง

| ข้อมูลที่ Dev ควรส่งให้ SA | เหตุผล | ตัวอย่าง |
| --- | --- | --- |
| ลำดับ deployment activities | ช่วยวาง timing ใน MOP | Run SQL → update params/secrets → deploy image → run post-config curl/API call สำหรับ init process หรือ cleanup/reload cache → verify logs |
| เวลาประมาณต่อ step | ช่วยประเมิน release window | DB 10 นาที, config 10 นาที, deploy 10 นาที, sanity 15 นาที |
| checkpoint และ go/no-go criteria | ใช้ตัดสินใจระหว่าง deploy | pods ready, no ERROR, sanity pass, OneLink generate ได้, cache reload สำเร็จ |
| rollback procedure | ลดเวลาเมื่อเกิด incident | rollback image, rollback SQL, restore params/secrets, clear/reload cache ตาม dependency |
| risk/dependency | ใช้วางแผน contingency | AppsFlyer/OneLink timeout, BZB dependency, auth token, Redis cache, endpoint authorize config |
| performance evidence | ใช้ประกอบ release decision สำหรับ API ที่รับ traffic สูง | แนบ JMeter pass/burst dashboard, pod usage, DB/RDS, Redis/Valkey และ Grafana จาก load test เช่น LNR-3562 |

## 12. Support การ Deploy บน Pre-prod

ในวัน deploy pre-prod Backend Developer ควรพร้อม support แบบ active ไม่ใช่รอถูกเรียกเมื่อมีปัญหา

1. ตรวจยืนยันว่า image, branch/commit และ scripts เป็น version สุดท้ายที่ approved แล้ว
2. อยู่พร้อมระหว่างช่วงรัน SQL, config update และ service deployment
3. ช่วยตรวจ startup logs, application logs, DB result และ dependency connectivity
4. ช่วย run หรือ guide sanity test ในส่วนที่เป็น backend behavior
5. หากพบ issue ให้ช่วยวิเคราะห์ว่าเป็น config issue, code issue, data issue หรือ environment issue
6. เสนอ decision กับ SA/AM ว่าควร fix-forward หรือ rollback

หาก feature มีผลกับหลาย service หรือมี DB/config change หลายจุด ห้ามพึ่งความจำหน้างาน ควรมี step-by-step runbook ที่อ้างอิงไฟล์จริงทุกครั้ง

## 13. Support Production Deployment

Production เป็นช่วงที่ Backend Developer ต้องช่วยลด risk และทำให้ decision เร็วที่สุดเมื่อเกิดสิ่งผิดปกติ

| ช่วง | สิ่งที่ Dev ควรทำ | ผลลัพธ์ที่คาดหวัง |
| --- | --- | --- |
| ก่อน deploy | re-check production-ready image, diff จาก preprod, final scripts, known issues | มั่นใจว่า artifact พร้อม |
| ระหว่าง deploy | support SA/AM, monitor logs/health, confirm each checkpoint | deploy เป็นไปตาม MOP |
| หลัง deploy | ช่วย validate critical flow, log anomalies, latency, error spikes | ตัดสินใจ GO หรือ rollback ได้เร็ว |
| กรณี incident | root cause เบื้องต้น, เสนอ workaround/rollback, สื่อสาร impact ให้ชัด | ลด MTTR และ business impact |

## 14. Workflow แบบย่อที่ใช้ได้กับทุก EPIC

1. รับ spec และ review impact จาก SA
2. clarify requirement / edge cases / dependency
3. แตกงานเป็น code, DB, config, infra, test, logs design และ non-functional/performance task ถ้ามี critical flow
4. ออกแบบ logs message ก่อนเริ่ม development ให้ครอบคลุม success/error path, config, cache, downstream และ keyword สำหรับ investigation
5. พัฒนา feature, เขียน unit test และ implement structured logs ตาม design
6. review code เทียบกับ design, logs coverage และ non-functional concerns
7. เตรียม image version และ release artifacts
8. จัดทำ deployment scripts: main, verify, rollback รวมถึง Parameter Store, Secret Manager, endpoint/authorize config, cache reload step และ post-config curl/API call สำหรับ init process หรือ cleanup cache
9. ทำหรือ support load test สำหรับ API ที่มี traffic สูง พร้อมเก็บ evidence เช่น JMeter dashboard, pod usage, DB/Redis/Grafana metrics
10. เตรียม Demo Sprint / Sprint Review package เช่น demo data, execution runbook, verification SQL, logs query และ Q&A talking points
11. สรุป logs message / Athena หรือ Splunk query หลัง development เพื่อใช้ใน QA Testing, BUG/ISSUE investigation และ post-deploy monitoring
12. ส่ง technical details ให้ SA เพื่อจัดทำ MOP/HOTO
13. support pre-prod deployment และ sanity test
14. แก้ defect/adjust config จากผล pre-prod, UAT, logs investigation หรือ load test
15. freeze production-ready package พร้อม demo evidence, logs investigation guide, performance evidence และ rollback plan
16. support production deployment, monitor, validate, rollback ถ้าจำเป็น

## 15. Definition of Done สำหรับ Backend Developer ก่อนขึ้น Release

**ถือว่างานพร้อม release เมื่อมีครบทั้ง 6 ด้าน**

- Code ผ่าน review และ merge แล้ว
- Unit/integration validation ผ่านตาม scope
- DB/config/integration impact ถูกระบุครบ
- Deployment scripts + verification + rollback พร้อม
- Image/artifact version ชัดเจน
- Demo Sprint / Sprint Review package พร้อม เช่น demo data, runbook, verification evidence และ Q&A notes
- Logs message design และ logs summary/query พร้อมใช้สำหรับ QA Testing และ BUG/ISSUE investigation
- Sanity test และ go/no-go criteria พร้อมใช้งาน

## 16. ความเสี่ยงที่พบบ่อย และวิธีลดความเสี่ยง

| ความเสี่ยง | สาเหตุที่พบบ่อย | วิธีป้องกัน | เจ้าของหลัก |
| --- | --- | --- | --- |
| Spec ไม่ครบ | edge case ไม่ถูกคุยตั้งแต่ต้น | review กับ SA ก่อนเริ่ม dev และจด decision ชัดเจน | SA + Dev |
| Deploy script ใช้ไม่ได้ | ไม่ได้ลองรันหรือไม่มี verify/rollback | ทดสอบ script ล่วงหน้าและแยกไฟล์ตามลำดับ | Dev |
| Config ผิด environment | key/path ไม่ตรง, hardcode, mapping ไม่ครบ | ทำ config checklist ต่อ environment | Dev + SA |
| Demo Sprint ไม่ชัดเจน | ไม่มี demo data, runbook, expected result หรือ evidence ที่ยืนยัน behavior | เตรียม Demo Sprint / Sprint Review package ล่วงหน้า พร้อมตัวอย่าง scenario, SQL, curl, logs query และ Q&A | Dev + QA + SA |
| Investigate BUG/ISSUE ยาก | ไม่ได้ออกแบบ logs message ก่อน dev หรือไม่มี query summary หลัง dev | ทำ logs design ก่อนเริ่มพัฒนา และสรุป logs message/query หลังพัฒนาเสร็จเพื่อให้ QA/support ใช้ตรวจสอบต่อได้ | Dev |
| Production issue หลัง deploy | log ไม่พอ, sanity ไม่ครอบคลุม, dependency behavior ต่างจาก preprod | เพิ่ม observability, logs investigation guide และ critical-flow sanity test | Dev |
| Rollback ทำไม่ได้จริง | มี data side effect หรือ script ย้อนกลับไม่ครบ | ออกแบบ rollback ตั้งแต่ตอนเขียน change | Dev + SA |

## 17. Practical Handoff ที่ควรส่งให้ SA ทุกครั้งก่อน Release

- feature summary 1 ย่อหน้า
- service/repo ที่เปลี่ยน
- commit / PR / image tag ที่จะใช้
- DB scripts: deploy + verify + rollback
- config list: parameter / secret / endpoint / property
- deployment order
- expected checkpoints
- sanity test steps
- known risks และ rollback trigger

**สรุป:** บทบาทของ Backend Developer ในแต่ละ feature release ไม่ได้จบที่การเขียน code แต่ต้องรับผิดชอบให้ feature **deploy ได้จริง, verify ได้จริง, rollback ได้จริง** และต้อง support ทั้งช่วง Pre-prod และ Production อย่างมีระบบ

## References

- [trueapp-manual-en](https://trueomx.atlassian.net/wiki/spaces/Universe/pages/5658902749/trueapp-manual-en)
- [SA Process & Workflow](https://trueomx.atlassian.net/wiki/spaces/~63033aa39a460a36a1ed3e33/pages/5664079937/06.+SA+Process+Workflow)
- [MOP (Pre-Production) Example](https://trueomx.atlassian.net/wiki/spaces/Lunar/pages/5519245690/MOP+Pre-Production+standard+trueapp+CommonBE+Deployment+on+Pre-Production+LUNAR+2026-06_reward_provisioning-dtac-profile-bzb+deploy)
- [MOP PreProd Example](https://trueomx.atlassian.net/wiki/spaces/Lunar/pages/5578588163/MOP+PreProd+CR-XXXXX+TrueApp+Privilege+Campaign+Favorite+Feature+LUNAR+2026-06_reward_campaign-favorite+deploy)
- [TrueApp SA Onboarding Guide](https://trueomx.atlassian.net/wiki/spaces/~63033aa39a460a36a1ed3e33/pages/5637275741/TrueApp+SA+Onboarding+Guide)
