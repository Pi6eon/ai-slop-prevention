# Staff Engineer Analysis — Campaign Favorite Feature
## trueapp-commonbe-reward

> **Reference template (quality bar) — not a live document.** This is a complete
> worked example of a DESIGN-stage analysis, kept as the depth/quality bar for new
> features. To produce one for your own feature, follow `ARCHITECT-SPEC-CREATE.md`
> and save it under `features/<feature>/`; see the skills catalog in `README.md`.
> Reuse its structure, not its Campaign-Favorite specifics.

> **Created:** 2026-07-25  
> **Analyst:** Kiro (Staff Engineer from Silicon Valley)  
> **Feature:** Campaign Favorite  
> **Service:** trueapp-commonbe-reward  
> **Framework:** Spring Boot 3.5.8, Java 17, framework-core 1.3.26

---

## Executive Summary

This document provides a comprehensive analysis of the `trueapp-commonbe-reward` service to implement the **Campaign Favorite** feature. The analysis includes:

1. ✅ Source code architecture review
2. ✅ Spec-to-implementation gap analysis  
3. ✅ Impacted components identification
4. ✅ Configuration requirements (UAT/Preprod/Prod)
5. ✅ Unit test strategy
6. ✅ Bug investigation approach

### Critical Findings

| Priority | Finding | Impact |
|----------|---------|--------|
| 🔴 HIGH | No JPA entities exist yet — need to create all from scratch | Affects DB schema, repositories, services |
| 🟡 MEDIUM | Framework-core version 1.3.26 (spec requires 1.3.30) | May need upgrade for latest features |
| 🟢 LOW | Standard CommonBE patterns already established | Easy to follow existing controller→transaction→endpoint flow |

---

## 1. Source Code Architecture Analysis

### 1.1 Current Project Structure

```
trueapp-commonbe-reward/
├── src/main/java/th/co/truecorp/commonapi/reward/
│   ├── Application.java              # Spring Boot entry point
│   ├── aspect/                       # AOP aspects (if any)
│   ├── cache/                        # Cache utilities
│   ├── cms/                          # CMS-related logic
│   ├── common/                       # Common models/DTOs
│   ├── config/                       # Spring configurations
│   ├── constant/                     # Constants
│   ├── controller/                   # REST controllers (6 existing)
│   │   ├── ClearCacheController.java
│   │   ├── CustomerProfileController.java
│   │   ├── EarnController.java
│   │   ├── HistoryController.java
│   │   ├── RedeemController.java
│   │   └── ShelfController.java
│   ├── datasource/                   # DataSource configurations
│   ├── dto/                          # Data Transfer Objects
│   ├── endpoint/                     # External API wrappers
│   ├── jpa/                          # JPA layer
│   │   ├── entity/                   # ⚠️ EMPTY — need to create
│   │   └── repository/               # ⚠️ EMPTY — need to create
│   ├── model/                        # Request/Response models
│   ├── redis/                        # Redis services
│   ├── service/                      # Business services
│   ├── transaction/                  # Transaction orchestrators (6 existing)
│   │   ├── ClearCacheTransaction.java
│   │   ├── CustomerProfileTransaction.java
│   │   ├── EarnTransaction.java
│   │   ├── HistoryTransaction.java
│   │   ├── RedeemTransaction.java
│   │   └── ShelfTransaction.java
│   └── tempDataFile/                 # Temporary data files
└── src/main/resources/
    ├── application.properties        # Local config
    ├── application-uat.properties    # UAT environment
    ├── application-preprod.properties
    ├── application-production.properties
    └── logback-spring.xml            # Logging config
```


### 1.2 Existing Controller Pattern (RedeemController)

```java
@Validated
@RestController
@RequestMapping(value = "/v1/redeem")
public class RedeemController {
    
    @Autowired
    RedeemTransaction redeemTransaction;
    
    String host;
    
    @Autowired
    private NetworkService networkService;
    
    @PostConstruct
    public void getHost() {
        host = networkService.getHostName();
    }
    
    @GetMapping(path = "/detail", produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<GenericJsonResponse<RedeemDealDetailRsp>> getDetail(
            @RequestHeader(ComnConst.HEADER_AUTHORIZATION) String token,
            @RequestHeader(ComnConst.HEADER_SESSION_ID) String sessionId,
            @RequestHeader(ComnConst.HEADER_SOURCE_SYSTEM_ID) String sourceSystemId,
            @RequestHeader(Constant.HEADER_DEVICE_ID) String deviceId,
            @RequestHeader(Constant.HEADER_PLATFORM) String platform,
            @RequestHeader(Constant.HEADER_VERSION) String version,
            @RequestHeader(ComnConst.KEY_LANGUAGE) String language,
            @CustomerProfile AccessTokenJWTPayload customerProfile,
            @RequestParam(value = "campaignId") String campaignId,
            // ... more params
            HttpServletRequest httpRequest
    ) throws Exception {
        
        HashMap<String, Object> tv = new HashMap<String, Object>();
        TransactionValueUtil.initTransactionValue(tv, host, httpRequest, customerProfile);
        AccessTokenJWTPayload accessTokenJWTPayload = (AccessTokenJWTPayload) tv.get(ComnConst.HEADER_JWT_DECODE_KEY);
        
        // Extract customer data
        String brand = accessTokenJWTPayload.getCustomerInfo().getProductBrand();
        tv.put("digitalId", accessTokenJWTPayload.getCustomerInfo().getDigitalId());
        // ... more tv.put()
        
        TransactionResult transactionResult = redeemTransaction.getDetail(tv, httpRequest, brand);
        
        // Build response
        return ResponseEntity.status(transactionResult.getHttpStatus()).body(getGenericJsonResponse);
    }
}
```

**Key patterns observed:**
- ✅ Uses `@CustomerProfile` annotation for JWT extraction
- ✅ Delegates to Transaction layer
- ✅ Uses `TransactionValueUtil.initTransactionValue()`
- ✅ Returns `ResponseEntity<GenericJsonResponse<T>>`
- ✅ Extracts `digitalId` from JWT (not from request params)

---

## 2. Dependencies Analysis

### 2.1 pom.xml Overview

| Dependency | Version | Purpose |
|------------|---------|---------|
| Spring Boot | 3.5.8 | Framework |
| Java | 17 | Language |
| framework-core | **1.3.26** | ⚠️ Spec requires 1.3.30 |
| Lombok | 1.18.30 | Code generation |
| PostgreSQL | (Spring-managed) | Database |
| Redis | (Spring Boot Starter) | Cache |
| Hibernate | 6.4.0.Final | ORM |
| SpringDoc OpenAPI | 2.1.0 | API docs |
| JUnit | 5.10.0 | Testing |
| Mockito | 5.11.0 | Testing |
| AssertJ | 3.25.3 | Testing |

### 2.2 Framework-Core Version Gap

**Current:** 1.3.26  
**Required:** 1.3.30  

**Action required:** Upgrade framework-core to 1.3.30 before implementing Favorite feature to ensure access to latest APIs.

```xml
<!-- UPDATE THIS IN pom.xml -->
<framework-core.version>1.3.30</framework-core.version>
```


---

## 3. Database Analysis

### 3.1 Data Source Configuration

The service uses **multi-database setup**:

| Database | Purpose | Config Property | Environments |
|----------|---------|-----------------|--------------|
| **db1** (common) | Common tables (endpoints, configs) | `spring.datasource.db1.*` | All |
| **db2** (reward) | Reward-specific tables | `spring.datasource.db2.*` | UAT/Preprod/Prod only |
| **venus-master** | CMS write operations | `spring.datasource.venus-master.*` | All |
| **venus-replica** | CMS read operations (read replica) | `spring.datasource.venus-replica.*` | All |

### 3.2 Favorite Feature Database Requirements

**From design.md specs:**

```sql
-- Table: favorites (db2 - reward database)
CREATE TABLE favorites (
    id BIGSERIAL PRIMARY KEY,
    digital_id VARCHAR(255) NOT NULL,
    campaign_id VARCHAR(255) NOT NULL,
    status VARCHAR(10) NOT NULL, -- 'fav' or 'unfav'
    timestamp BIGINT NOT NULL,
    item_mapping VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT unq_digital_campaign UNIQUE (digital_id, campaign_id)
);

CREATE INDEX idx_favorites_digital_id ON favorites(digital_id);
CREATE INDEX idx_favorites_campaign_id ON favorites(campaign_id);
CREATE INDEX idx_favorites_status ON favorites(status);

-- Table: rwd_system_config (db1 - common database)
INSERT INTO rwd_system_config (
    config_code, config_group, description, value,
    created_by, created_date, modified_by, modified_date
) VALUES 
('FAV_MAX_LIMIT', 'FAVORITE', 'Maximum number of favorite campaigns per user', '100',
 'admin', NOW(), 'admin', NOW()),
('FAV_CLN_EXPIRED_CRON', 'FAVORITE', 'Cron for expired campaign cleanup', '0 2 * * *',
 'admin', NOW(), 'admin', NOW()),
('FAV_CLN_ALL_CRON', 'FAVORITE', 'Cron for all data cleanup before date', '0 3 1 * *',
 'admin', NOW(), 'admin', NOW()),
('FAV_CLN_BATCH_SIZE', 'FAVORITE', 'Batch size for cleanup job', '10000',
 'admin', NOW(), 'admin', NOW()),
('FAV_CLN_BATCH_DELAY', 'FAVORITE', 'Delay between batches (ms)', '2000',
 'admin', NOW(), 'admin', NOW()),
('FAV_CLN_BEFORE_DATE', 'FAVORITE', 'Delete all records before this date', '2027-01-31',
 'admin', NOW(), 'admin', NOW());
```

### 3.3 Missing JPA Entities

⚠️ **CRITICAL GAP:** No JPA entities exist yet. Need to create:

1. **`Favorite.java`** — maps to `favorites` table
2. **`RwdSystemConfig.java`** — if not exists in common (check db1)

---

## 4. Redis Cache Analysis

### 4.1 Current Redis Configuration

```properties
# Local
spring.data.redis.host=127.0.0.1
spring.data.redis.port=6379
spring.data.redis.password=
spring.redis.ssl=false

# UAT/Preprod/Prod
spring.data.redis.host=${REDIS_ENDPOINT}
spring.data.redis.port=${REDIS_PORT}
spring.data.redis.password=
spring.redis.ssl=true
```

### 4.2 Favorite Feature Redis Requirements

**Key patterns from design.md:**

| Key Pattern | Type | TTL | Purpose |
|-------------|------|-----|---------|
| `favorite:list:{digitalId}` | Sorted Set | 7 days | List of fav'd campaigns (score=timestamp) |
| `favorite:{digitalId}:{campaignId}` | String | fav: 7d, unfav: 3d | Status cache (negative cache for unfav) |
| `{campaignId}:rawdata:getRedeemDetail:{brand}:{itemMapping}:{lang}` | String | 30 min | Campaign detail cache (shared) |
| `systemConfig:FAV_MAX_LIMIT:REDIS` | String | 30 days | Configurable limit |

**Operations:**
- `ZADD favorite:list:{digitalId} {timestamp} {campaignId}` — add to list
- `ZREM favorite:list:{digitalId} {campaignId}` — remove from list
- `ZCARD favorite:list:{digitalId}` — count (O(1) for limit check)
- `ZRANGE favorite:list:{digitalId} 0 -1 WITHSCORES REV` — get list sorted DESC


---

## 5. Implementation Gap Analysis

### 5.1 Spec vs. Current State

| Component | Spec Requirement | Current State | Gap | Priority |
|-----------|------------------|---------------|-----|----------|
| **Controller** | `FavoriteController` with 3 endpoints | ❌ Not exists | Create new | 🔴 HIGH |
| **Transaction** | `FavoriteTransaction` with 3 methods | ❌ Not exists | Create new | 🔴 HIGH |
| **JPA Entity** | `Favorite` entity | ❌ Not exists | Create new | 🔴 HIGH |
| **Repository** | `FavoriteRepository` with UPSERT | ❌ Not exists | Create new | 🔴 HIGH |
| **Redis Service** | Favorite-specific Redis ops | ⚠️ Partial (need extend) | Extend `RedisService` wrapper | 🟡 MEDIUM |
| **Endpoint** | Campaign Detail API client | ✅ May exist in `RedeemTransaction` | Reuse or adapt | 🟢 LOW |
| **System Config** | Read from `rwd_system_config` | ⚠️ Unknown if exists | Check/Create service | 🟡 MEDIUM |
| **Error Codes** | `S-RWD-11111`, `B-RWD-400xx`, `T-RWD-50001` | ⚠️ Check `Constant.java` | Add if missing | 🟡 MEDIUM |
| **Unit Tests** | Controller + Transaction + Service tests | ❌ Not exists | Create from scratch | 🟡 MEDIUM |

### 5.2 New Files to Create

```
src/main/java/th/co/truecorp/commonapi/reward/
├── controller/
│   └── FavoriteController.java               # NEW — 3 endpoints
├── transaction/
│   └── FavoriteTransaction.java              # NEW — business logic
├── jpa/
│   ├── entity/
│   │   ├── Favorite.java                     # NEW — @Entity for favorites table
│   │   └── RwdSystemConfig.java              # NEW (if not exists) — system config
│   ├── repository/
│   │   ├── FavoriteRepository.java           # NEW — Spring Data JPA
│   │   └── RwdSystemConfigRepository.java    # NEW (if not exists)
│   └── service/
│       ├── FavoriteService.java              # NEW — JPA operations wrapper
│       └── SystemConfigService.java          # NEW — config reader with Redis cache
├── redis/
│   └── FavoriteRedisService.java             # NEW — Sorted Set + status cache ops
├── endpoint/
│   └── CampaignDetailEndpoint.java           # NEW or REUSE — external API client
├── model/
│   ├── request/
│   │   └── FavoriteToggleRequest.java        # NEW — POST /favorites body
│   └── response/
│       ├── FavoriteStatusResponse.java       # NEW — GET /status response
│       └── FavoriteListResponse.java         # NEW — GET /list response
└── constant/
    └── FavoriteConstant.java                 # NEW — error codes, defaults

src/test/java/th/co/truecorp/commonapi/reward/
├── controller/
│   └── FavoriteControllerTest.java           # NEW
├── transaction/
│   └── FavoriteTransactionTest.java          # NEW
├── service/
│   └── FavoriteServiceTest.java              # NEW
└── redis/
    └── FavoriteRedisServiceTest.java         # NEW
```

---

## 6. Configuration Requirements

### 6.1 Environment Variables

**All environments (UAT/Preprod/Prod) require:**

| Variable | Purpose | Example | Source |
|----------|---------|---------|--------|
| `PG_CLUSTER_ENDPOINT` | PostgreSQL cluster endpoint | `commonbe.cluster-cxxx.ap-southeast-1.rds.amazonaws.com` | AWS RDS |
| `PG_READER_ENDPOINT` | PostgreSQL read replica | `commonbe.cluster-ro-cxxx.ap-southeast-1.rds.amazonaws.com` | AWS RDS |
| `PG_USERNAME` | Database username | `postgres` | AWS Secrets Manager |
| `PG_PASSWORD` | Database password | `***` | AWS Secrets Manager |
| `REDIS_ENDPOINT` | Redis cluster endpoint | `trueapp-redis-uat.xxx.cache.amazonaws.com` | AWS ElastiCache |
| `REDIS_PORT` | Redis port | `6379` | AWS ElastiCache |
| `APIGW_KEY` | APIGW encryption key | `***` | AWS Secrets Manager |
| `APP_KEY` | Application encryption key | `***` | AWS Secrets Manager |
| `APP_IV` | Application IV | `***` | AWS Secrets Manager |
| `FE_KEY` | Frontend encryption key | `***` | AWS Secrets Manager |
| `JWT_SIGN_KEY` | JWT signing secret | `***` | AWS Secrets Manager |
| `APIGW_CLIENT_ID` | APIGW OAuth client ID | `***` | AWS Secrets Manager |
| `APIGW_CLIENT_SECRET` | APIGW OAuth secret | `***` | AWS Secrets Manager |


### 6.2 Setup Checklist by Environment

#### 📋 UAT Environment Setup

```bash
# 1. Database Setup
# Connect to UAT PostgreSQL cluster
psql -h ${PG_CLUSTER_ENDPOINT} -U ${PG_USERNAME} -d postgres

# Run schema creation scripts
\i scripts/favorites_schema.sql
\i scripts/rwd_system_config_inserts.sql

# Verify tables
SELECT * FROM rwd_system_config WHERE config_group = 'FAVORITE';

# 2. Redis Setup
# Test connection
redis-cli -h ${REDIS_ENDPOINT} -p ${REDIS_PORT} --tls ping

# 3. Application Deployment
# Build with UAT profile
mvn clean package -Dspring.profiles.active=uat -s settings.xml

# Deploy to EKS (via CodeBuild)
# buildspec.yml handles deployment automatically

# 4. Verify Environment Variables (K8s ConfigMap/Secret)
kubectl get secret trueapp-commonbe-reward-secrets -n trueapp -o yaml
kubectl get configmap trueapp-commonbe-reward-config -n trueapp -o yaml

# 5. Health Check
curl https://trueapp-commonapi-uat.true.th/reward/actuator/health
```

#### 📋 Preprod Environment Setup

Same as UAT, but use:
- `application-preprod.properties`
- Preprod endpoints
- Preprod secrets from AWS Secrets Manager

#### 📋 Production Environment Setup

Same as UAT, but:
- **REQUIRES CAB APPROVAL**
- Use `application-production.properties`
- Production endpoints
- Production secrets
- Deploy during maintenance window (typically midnight)
- Rollback plan ready

---

## 7. Unit Testing Strategy

### 7.1 Test Structure (Simple Input/Output/Exception Focus)

```java
// FavoriteControllerTest.java — Focus: Input validation, output format, exceptions

@WebMvcTest(FavoriteController.class)
class FavoriteControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private FavoriteTransaction favoriteTransaction;
    
    @Test
    void getStatus_validInput_returnsTrue() throws Exception {
        // Given
        String campaignId = "S202508-078";
        when(favoriteTransaction.checkStatus(...)).thenReturn(successResult);
        
        // When
        mockMvc.perform(get("/v1/favorites/status")
                .param("campaignId", campaignId)
                .header("Authorization", "Bearer token"))
        
        // Then
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.data.isFavorited").value(true));
    }
    
    @Test
    void getStatus_missingCampaignId_returns400() throws Exception {
        // When/Then
        mockMvc.perform(get("/v1/favorites/status")
                .header("Authorization", "Bearer token"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.status.errorCode").value("B-RWD-40001"));
    }
    
    @Test
    void toggleFavorite_invalidAction_returns400() throws Exception {
        // Given
        String invalidAction = "invalid";
        
        // When/Then
        mockMvc.perform(post("/v1/favorites")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"campaignId\":\"S202508-078\",\"action\":\"" + invalidAction + "\"}"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.status.errorCode").value("B-RWD-40002"));
    }
    
    @Test
    void toggleFavorite_limitExceeded_returns400() throws Exception {
        // Given
        when(favoriteTransaction.toggle(...))
            .thenThrow(new FavoriteListFullException());
        
        // When/Then
        mockMvc.perform(post("/v1/favorites")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"campaignId\":\"S202508-078\",\"action\":\"fav\"}"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.status.errorCode").value("B-RWD-40003"));
    }
}
```


### 7.2 Business Scenario Test Cases

| Scenario | Input | Expected Output | Exception Case |
|----------|-------|-----------------|----------------|
| **Check Status — Fav'd** | `campaignId=S202508-078`, user has fav'd | `{"isFavorited": true}` | N/A |
| **Check Status — Not Fav'd** | `campaignId=S202508-078`, user hasn't fav'd | `{"isFavorited": false}` | N/A |
| **Check Status — Cache Miss** | Campaign not in Redis, exists in DB with status=fav | `{"isFavorited": true}` + backfill Redis | N/A |
| **Toggle — Fav** | `action=fav`, count < 100 | `{"isFavorited": true}` + ZADD + DB UPSERT | N/A |
| **Toggle — Fav (Idempotent)** | `action=fav`, already fav'd | `{"isFavorited": true}` (no write) | N/A |
| **Toggle — Fav (Limit)** | `action=fav`, count >= 100 | N/A | `B-RWD-40003` Favorite list is full |
| **Toggle — Unfav** | `action=unfav`, currently fav'd | `{"isFavorited": false}` + ZREM + DB UPSERT | N/A |
| **Toggle — Invalid Action** | `action=delete` | N/A | `B-RWD-40002` Invalid action |
| **Toggle — Stale Request** | `clientTimestamp < stored` | Return current status (no update) | N/A |
| **Get List — Empty** | User has 0 favorites | `{"items": [], "total": 0}` | N/A |
| **Get List — Normal** | User has 5 favorites | `{"items": [5 campaigns], "total": 5}` | N/A |
| **Get List — Expired** | 1 campaign expired | Auto-unfav + skip + `total`: 4 | N/A |
| **Get List — API Fail** | Campaign Detail API down for 1 item | Skip failed item + return others | Graceful degradation |
| **Get List — Limit Reduced** | User had 70, limit now 50 | Trim 20 oldest + `limitReduced: "Y"` | N/A |
| **Missing Token** | No Authorization header | N/A | `B-RWD-40100` Unauthorized |
| **DB Down** | Database unreachable | N/A | `T-RWD-50001` Internal server error |

### 7.3 Test File Checklist

- [ ] `FavoriteControllerTest.java` — Input validation, headers, auth
- [ ] `FavoriteTransactionTest.java` — Business logic, idempotency, stale detection
- [ ] `FavoriteServiceTest.java` — UPSERT, query operations
- [ ] `FavoriteRedisServiceTest.java` — Sorted Set ops, cache hit/miss, TTL
- [ ] `SystemConfigServiceTest.java` — Config read, Redis cache, DB fallback
- [ ] `CampaignDetailEndpointTest.java` — API client, timeout, error handling

---

## 8. Bug Investigation Approach

### 8.1 Common Issues & Debugging

| Symptom | Likely Cause | Investigation Steps |
|---------|--------------|---------------------|
| `isFavorited` always false | Redis key missing, cache miss not backfilling | 1. Check Redis: `GET favorite:{digitalId}:{campaignId}` <br> 2. Check DB: `SELECT * FROM favorites WHERE...` <br> 3. Check logs for backfill logic |
| Duplicate favorites in list | UNIQUE constraint not enforced | 1. Check DB schema: `\d favorites` <br> 2. Verify UNIQUE constraint on (digital_id, campaign_id) |
| Limit not enforced | ZCARD check bypassed or limit config missing | 1. Check Redis: `ZCARD favorite:list:{digitalId}` <br> 2. Check config: `SELECT * FROM rwd_system_config WHERE config_code='FAV_MAX_LIMIT'` |
| Fav not persisting | Transaction rollback, DB connection issue | 1. Check logs for SQLException <br> 2. Verify Hikari pool: `SELECT * FROM pg_stat_activity` <br> 3. Check transaction boundaries |
| Redis SSL error (UAT/Prod) | `spring.redis.ssl=false` in non-local env | 1. Verify `application-{env}.properties` has `spring.redis.ssl=true` <br> 2. Check K8s ConfigMap |
| Campaign detail always null | API timeout, wrong endpoint config | 1. Check `common_service_endpoint` table for Campaign Detail API <br> 2. Test API directly: `curl -X GET ...` <br> 3. Check logs for timeout |
| `X-Digital-Id` header missing | Sidecar not running, JWT decode fail | 1. Check sidecar logs <br> 2. Verify JWT format <br> 3. Test with valid token |

### 8.2 Debugging Commands

```bash
# Check Redis keys
redis-cli -h ${REDIS_ENDPOINT} -p ${REDIS_PORT} --tls
> KEYS favorite:*
> GET favorite:list:{digitalId}
> ZRANGE favorite:list:{digitalId} 0 -1 WITHSCORES

# Check Database
psql -h ${PG_CLUSTER_ENDPOINT} -U ${PG_USERNAME} -d postgres
SELECT * FROM favorites WHERE digital_id = 'xxx' ORDER BY updated_at DESC;
SELECT * FROM rwd_system_config WHERE config_group = 'FAVORITE';

# Check Logs (K8s)
kubectl logs -f deployment/trueapp-commonbe-reward -n trueapp | grep "FavoriteTransaction"

# Check Application Metrics
curl https://trueapp-commonapi-uat.true.th/reward/actuator/metrics/http.server.requests
```


---

## 9. Impacted Components Analysis

### 9.1 Direct Impacts (New Components)

| Component | File | Type | Lines (Est.) |
|-----------|------|------|--------------|
| Controller | `FavoriteController.java` | NEW | ~200 |
| Transaction | `FavoriteTransaction.java` | NEW | ~300 |
| JPA Entity | `Favorite.java` | NEW | ~80 |
| JPA Repository | `FavoriteRepository.java` | NEW | ~30 |
| JPA Service | `FavoriteService.java` | NEW | ~150 |
| Redis Service | `FavoriteRedisService.java` | NEW | ~200 |
| System Config Service | `SystemConfigService.java` | NEW | ~100 |
| Campaign Endpoint | `CampaignDetailEndpoint.java` | NEW or REUSE | ~150 |
| Request Model | `FavoriteToggleRequest.java` | NEW | ~40 |
| Response Models | `Favorite*Response.java` (3 files) | NEW | ~120 |
| Constants | `FavoriteConstant.java` | NEW | ~50 |
| Tests | 6 test files | NEW | ~800 |
| **TOTAL** | **13-14 files** | **NEW** | **~2,220 lines** |

### 9.2 Indirect Impacts (Existing Components)

| Component | File | Change Type | Reason |
|-----------|------|-------------|--------|
| pom.xml | `pom.xml` | MODIFY | Upgrade framework-core 1.3.26 → 1.3.30 |
| Clear Cache | `ClearCacheTransaction.java` | MODIFY | Add `type="favorite"` case |
| Constants | `Constant.java` or `RewardConstant.java` | MODIFY | Add new error codes if not exists |
| Application | `Application.java` | NO CHANGE | Already scans `th.co.truecorp.*` |
| Config | `application-*.properties` | NO CHANGE | All env vars already templated |

### 9.3 Database Schema Impacts

**New Tables:**
- `favorites` (in reward database — db2)

**Modified Tables:**
- `rwd_system_config` (in common database — db1) — 6 new config rows

**No Impact:**
- Existing tables (no schema changes)

---

## 10. Implementation Roadmap

### Phase 1: Foundation (Week 1)

- [ ] 1.1 Upgrade framework-core to 1.3.30 in pom.xml
- [ ] 1.2 Create database schema scripts (favorites table + config inserts)
- [ ] 1.3 Create JPA entities (`Favorite.java`, `RwdSystemConfig.java`)
- [ ] 1.4 Create JPA repositories
- [ ] 1.5 Run schema migrations on local/dev database

### Phase 2: Core Services (Week 1-2)

- [ ] 2.1 Implement `FavoriteRedisService` (Sorted Set + status cache)
- [ ] 2.2 Implement `SystemConfigService` (config reader with Redis cache)
- [ ] 2.3 Implement `FavoriteService` (JPA operations wrapper)
- [ ] 2.4 Implement or adapt `CampaignDetailEndpoint`
- [ ] 2.5 Unit tests for all services

### Phase 3: Business Logic (Week 2)

- [ ] 3.1 Implement `FavoriteTransaction` (3 methods)
- [ ] 3.2 Implement idempotency logic
- [ ] 3.3 Implement timestamp-based ordering
- [ ] 3.4 Implement limit check via ZCARD
- [ ] 3.5 Implement auto-unfav for expired campaigns
- [ ] 3.6 Unit tests for transaction layer

### Phase 4: API Layer (Week 2)

- [ ] 4.1 Implement `FavoriteController` (3 endpoints)
- [ ] 4.2 Add error code constants
- [ ] 4.3 Integration with `@CustomerProfile` annotation
- [ ] 4.4 Request/Response DTOs
- [ ] 4.5 Unit tests for controller layer

### Phase 5: Integration Testing (Week 3)

- [ ] 5.1 Integration test: checkStatus → toggle → checkStatus
- [ ] 5.2 Integration test: Redis fallback on cache miss
- [ ] 5.3 Integration test: Limit enforcement
- [ ] 5.4 Integration test: Stale request handling
- [ ] 5.5 Integration test: Auto-unfav expired campaigns
- [ ] 5.6 Load testing preparation

### Phase 6: Deployment (Week 3-4)

- [ ] 6.1 Deploy to UAT
- [ ] 6.2 QA testing on UAT
- [ ] 6.3 Minor CAB + Deploy to Preprod
- [ ] 6.4 Regression testing on Preprod
- [ ] 6.5 HOTO + Pre-CAB + CAB approval
- [ ] 6.6 Production deployment (target: 3-4 Sep)

---

## 11. Risk Assessment

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Framework-core upgrade breaks existing features | LOW | HIGH | Test all existing endpoints after upgrade |
| Redis Sorted Set performance degrades at scale | LOW | MEDIUM | Load test with 100+ favs per user |
| Campaign Detail API timeout causes slow list loads | MEDIUM | MEDIUM | Implement graceful degradation + parallel fetch |
| Database migration fails in production | LOW | HIGH | Test migrations in Preprod, have rollback script |
| Stale timestamp logic has race condition | LOW | MEDIUM | Property-based testing for concurrent requests |
| System config not cached properly | MEDIUM | LOW | Monitor cache hit rate in UAT |


---

## 12. Configuration Scripts for Each Environment

### 12.1 UAT Configuration Script

```bash
#!/bin/bash
# setup-uat.sh — UAT Environment Setup

set -e

echo "=== TrueApp Reward Service — UAT Setup ==="
echo "Feature: Campaign Favorite"
echo "Environment: UAT"

# 1. Verify AWS Credentials
echo "Checking AWS credentials..."
aws sts get-caller-identity || { echo "AWS credentials not configured"; exit 1; }

# 2. Get Secrets from AWS Secrets Manager
echo "Fetching secrets from AWS Secrets Manager..."
export PG_USERNAME=$(aws secretsmanager get-secret-value --secret-id trueapp/uat/postgres --query SecretString --output text | jq -r .username)
export PG_PASSWORD=$(aws secretsmanager get-secret-value --secret-id trueapp/uat/postgres --query SecretString --output text | jq -r .password)
export REDIS_ENDPOINT=$(aws secretsmanager get-secret-value --secret-id trueapp/uat/redis --query SecretString --output text | jq -r .endpoint)
export REDIS_PORT=$(aws secretsmanager get-secret-value --secret-id trueapp/uat/redis --query SecretString --output text | jq -r .port)

# 3. Database Migration
echo "Running database migrations..."
psql -h ${PG_CLUSTER_ENDPOINT} -U ${PG_USERNAME} -d postgres -f scripts/favorites_schema.sql
psql -h ${PG_CLUSTER_ENDPOINT} -U ${PG_USERNAME} -d postgres -f scripts/rwd_system_config_inserts.sql

# 4. Verify Database
echo "Verifying database setup..."
psql -h ${PG_CLUSTER_ENDPOINT} -U ${PG_USERNAME} -d postgres -c "SELECT COUNT(*) FROM favorites;" || { echo "favorites table not created"; exit 1; }
psql -h ${PG_CLUSTER_ENDPOINT} -U ${PG_USERNAME} -d postgres -c "SELECT * FROM rwd_system_config WHERE config_group='FAVORITE';" || { echo "Config not inserted"; exit 1; }

# 5. Redis Verification
echo "Verifying Redis connection..."
redis-cli -h ${REDIS_ENDPOINT} -p ${REDIS_PORT} --tls ping || { echo "Redis connection failed"; exit 1; }

# 6. Build Application
echo "Building application with UAT profile..."
mvn clean package -Dspring.profiles.active=uat -s settings.xml -DskipTests=false

# 7. Docker Build
echo "Building Docker image..."
docker build -t trueapp-commonbe-reward:uat-$(date +%Y%m%d) .

# 8. Deploy to EKS (manual confirmation)
echo "=== Manual Steps Required ==="
echo "1. Push image to ECR: aws ecr get-login-password --region ap-southeast-1 | docker login --username AWS --password-stdin <ecr-url>"
echo "2. Tag and push: docker tag trueapp-commonbe-reward:uat-$(date +%Y%m%d) <ecr-url>/trueapp-commonbe-reward:uat-$(date +%Y%m%d)"
echo "3. Update K8s deployment: kubectl set image deployment/trueapp-commonbe-reward trueapp-commonbe-reward=<ecr-url>/trueapp-commonbe-reward:uat-$(date +%Y%m%d) -n trueapp"
echo "4. Verify deployment: kubectl rollout status deployment/trueapp-commonbe-reward -n trueapp"

echo "=== Setup Complete ==="
```

### 12.2 Preprod Configuration Script

```bash
#!/bin/bash
# setup-preprod.sh — Preprod Environment Setup

set -e

echo "=== TrueApp Reward Service — Preprod Setup ==="
echo "⚠️  WARNING: Preprod deployment requires Minor CAB approval"

# Same as UAT but with preprod profile
export ENV=preprod

# ... (similar steps to UAT)

echo "=== Preprod Ready for Regression Testing ==="
```

### 12.3 Production Configuration Script

```bash
#!/bin/bash
# setup-prod.sh — Production Environment Setup

set -e

echo "=== TrueApp Reward Service — PRODUCTION Setup ==="
echo "🔴 CRITICAL: Production deployment"
echo "⚠️  Requires: CAB Approval, HOTO Document, Rollback Plan"

read -p "Have you completed Pre-CAB and received CAB approval? (yes/no): " approval
if [ "$approval" != "yes" ]; then
    echo "Cannot proceed without CAB approval"
    exit 1
fi

read -p "Is this being deployed during maintenance window? (yes/no): " maintenance
if [ "$maintenance" != "yes" ]; then
    echo "WARNING: Deploying outside maintenance window!"
    read -p "Continue anyway? (yes/no): " force
    [ "$force" != "yes" ] && exit 1
fi

export ENV=production

# Backup current production state
echo "Creating production backup..."
kubectl get deployment trueapp-commonbe-reward -n trueapp -o yaml > backup-deployment-$(date +%Y%m%d-%H%M%S).yaml

# ... (similar steps to UAT with production profile)

echo "=== Production Deployment Complete ==="
echo "Next Steps:"
echo "1. Monitor logs: kubectl logs -f deployment/trueapp-commonbe-reward -n trueapp"
echo "2. Check metrics: curl https://trueapp-commonapi.true.th/reward/actuator/metrics"
echo "3. Verify APIs: Run smoke tests from Postman collection"
echo "4. If issues occur, rollback: kubectl rollout undo deployment/trueapp-commonbe-reward -n trueapp"
```


---

## 13. Database Schema Scripts

### 13.1 favorites_schema.sql

```sql
-- favorites_schema.sql
-- Database: reward (db2)
-- Purpose: Campaign Favorite feature storage

-- Drop existing (for dev/uat re-runs only — NOT for production)
-- DROP TABLE IF EXISTS favorites CASCADE;

-- Create favorites table
CREATE TABLE IF NOT EXISTS favorites (
    id BIGSERIAL PRIMARY KEY,
    digital_id VARCHAR(255) NOT NULL,
    campaign_id VARCHAR(255) NOT NULL,
    status VARCHAR(10) NOT NULL CHECK (status IN ('fav', 'unfav')),
    timestamp BIGINT NOT NULL,
    item_mapping VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Unique constraint to prevent duplicates
    CONSTRAINT unq_digital_campaign UNIQUE (digital_id, campaign_id)
);

-- Create indexes for performance
CREATE INDEX IF NOT EXISTS idx_favorites_digital_id ON favorites(digital_id);
CREATE INDEX IF NOT EXISTS idx_favorites_campaign_id ON favorites(campaign_id);
CREATE INDEX IF NOT EXISTS idx_favorites_status ON favorites(status);
CREATE INDEX IF NOT EXISTS idx_favorites_updated_at ON favorites(updated_at);

-- Create trigger for auto-updating updated_at
CREATE OR REPLACE FUNCTION update_favorites_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_favorites_updated_at
    BEFORE UPDATE ON favorites
    FOR EACH ROW
    EXECUTE FUNCTION update_favorites_updated_at();

-- Grant permissions (adjust as needed)
-- GRANT SELECT, INSERT, UPDATE, DELETE ON favorites TO app_user;
-- GRANT USAGE, SELECT ON SEQUENCE favorites_id_seq TO app_user;

COMMENT ON TABLE favorites IS 'Campaign favorite data for TrueApp users';
COMMENT ON COLUMN favorites.digital_id IS 'User digital ID from JWT token';
COMMENT ON COLUMN favorites.campaign_id IS 'Campaign ID from Campaign Detail API';
COMMENT ON COLUMN favorites.status IS 'fav = favorited, unfav = unfavorited';
COMMENT ON COLUMN favorites.timestamp IS 'Client timestamp (ms) for ordering and stale detection';
COMMENT ON COLUMN favorites.item_mapping IS 'Campaign type mapping (null = default, 711 = 7-11 campaign)';
```

### 13.2 rwd_system_config_inserts.sql

```sql
-- rwd_system_config_inserts.sql
-- Database: postgres (db1 — common database)
-- Purpose: System configuration for Favorite feature

-- Insert Favorite configuration records
INSERT INTO rwd_system_config (
    config_code, 
    config_group, 
    description, 
    value,
    created_by, 
    created_date, 
    modified_by, 
    modified_date
) VALUES 
-- Maximum favorite limit per user
('FAV_MAX_LIMIT', 'FAVORITE', 'Maximum number of favorite campaigns per user', '100',
 'system', CURRENT_TIMESTAMP, 'system', CURRENT_TIMESTAMP),

-- Cleanup job cron expressions
('FAV_CLN_EXPIRED_CRON', 'FAVORITE', 'Cron expression for expired campaign cleanup job', '0 2 * * *',
 'system', CURRENT_TIMESTAMP, 'system', CURRENT_TIMESTAMP),
 
('FAV_CLN_ALL_CRON', 'FAVORITE', 'Cron expression for cleanup all data before date job', '0 3 1 * *',
 'system', CURRENT_TIMESTAMP, 'system', CURRENT_TIMESTAMP),

-- Cleanup job batch processing
('FAV_CLN_BATCH_SIZE', 'FAVORITE', 'Number of records to delete per batch in cleanup jobs', '10000',
 'system', CURRENT_TIMESTAMP, 'system', CURRENT_TIMESTAMP),
 
('FAV_CLN_BATCH_DELAY', 'FAVORITE', 'Delay in milliseconds between batch deletions', '2000',
 'system', CURRENT_TIMESTAMP, 'system', CURRENT_TIMESTAMP),

-- Date-based cleanup
('FAV_CLN_BEFORE_DATE', 'FAVORITE', 'Delete all favorite records created before this date (YYYY-MM-DD)', '2027-01-31',
 'system', CURRENT_TIMESTAMP, 'system', CURRENT_TIMESTAMP)

ON CONFLICT (config_code) DO UPDATE SET
    description = EXCLUDED.description,
    value = EXCLUDED.value,
    modified_by = EXCLUDED.modified_by,
    modified_date = EXCLUDED.modified_date;

-- Verify inserts
SELECT 
    config_code, 
    config_group, 
    description, 
    value, 
    created_date 
FROM rwd_system_config 
WHERE config_group = 'FAVORITE'
ORDER BY config_code;
```

### 13.3 rollback_schema.sql (for emergencies)

```sql
-- rollback_schema.sql
-- WARNING: This will DELETE ALL FAVORITE DATA
-- Use only in case of critical production issues

-- Backup data first
CREATE TABLE favorites_backup_$(date +%Y%m%d) AS SELECT * FROM favorites;

-- Remove indexes
DROP INDEX IF EXISTS idx_favorites_digital_id;
DROP INDEX IF EXISTS idx_favorites_campaign_id;
DROP INDEX IF EXISTS idx_favorites_status;
DROP INDEX IF EXISTS idx_favorites_updated_at;

-- Remove trigger
DROP TRIGGER IF EXISTS trg_favorites_updated_at ON favorites;
DROP FUNCTION IF EXISTS update_favorites_updated_at();

-- Remove table
DROP TABLE IF EXISTS favorites CASCADE;

-- Remove config
DELETE FROM rwd_system_config WHERE config_group = 'FAVORITE';

-- Verify cleanup
SELECT COUNT(*) FROM favorites; -- Should error: relation does not exist
SELECT * FROM rwd_system_config WHERE config_group = 'FAVORITE'; -- Should return 0 rows
```

---

## 14. Summary & Next Steps

### 14.1 Key Takeaways

✅ **Architecture is solid** — Existing CommonBE patterns are well-established and documented  
✅ **Configuration is ready** — Environment variables are templated, just need values from Secrets Manager  
⚠️ **Implementation gap is clear** — Need ~2,220 lines of new code across 13-14 files  
⚠️ **Framework upgrade required** — Must upgrade framework-core 1.3.26 → 1.3.30 first  
✅ **Testing strategy is defined** — Focus on input/output/exception, simple business scenarios  

### 14.2 Immediate Actions (This Week)

1. **Upgrade framework-core** in pom.xml to version 1.3.30
2. **Create database schema scripts** and test on local PostgreSQL
3. **Create JPA entities** (`Favorite.java`, `RwdSystemConfig.java`)
4. **Set up local dev environment** with Redis + PostgreSQL

### 14.3 Questions for Product Owner / Tech Lead

1. Who should be listed as "changed by" in Release Notes?
2. When is the UAT database maintenance window for schema migration?
3. Are there any existing Favorite-related tables in production we should be aware of?
4. What's the expected load (requests/sec) for the Favorite APIs?
5. Should we implement rate limiting at the API level or rely on authproxy?

---

## 15. Contact & Escalation

| Role | Name | Contact | Escalation Path |
|------|------|---------|-----------------|
| Staff Engineer | (TBD — per user-identity.md) | — | → Tech Lead → SA |
| Tech Lead | Palm | — | → SA → BA |
| Solution Architect | — | — | → Architecture Forum |
| Product Owner | — | — | → Business Stakeholder |

---

**Document Version:** 1.0  
**Last Updated:** 2026-07-25  
**Status:** ✅ Ready for Implementation

