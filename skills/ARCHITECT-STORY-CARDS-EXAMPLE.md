# Campaign Favorite — Implementation Cards with Story Points
## trueapp-commonbe-reward

> **Reference template (quality bar) — not a live backlog.** A complete worked
> example of the JIRA-cards + story-points breakdown, kept as the bar for card
> quality and estimation. Generate your own via `ARCHITECT-SPEC-CREATE.md` (see the
> skills catalog in `README.md`). Reuse the shape/estimation style, not these
> Campaign-Favorite cards.

> **Created:** 2026-07-25  
> **Analyst:** Staff Engineer (Silicon Valley)  
> **Feature:** Campaign Favorite  
> **Total Estimated:** 55 Story Points  
> **Sprint Capacity:** Typically 3 sprints (assuming 20-25 points per sprint)

---

## Story Point Estimation Summary

| Category | Cards | Total Points | Complexity |
|----------|-------|--------------|------------|
| **Foundation & Setup** | 5 cards | 11 points | Low-Medium |
| **Data Layer** | 4 cards | 13 points | Medium |
| **Service Layer** | 6 cards | 18 points | Medium-High |
| **API Layer** | 3 cards | 8 points | Medium |
| **Testing & QA** | 2 cards | 5 points | Medium |
| **TOTAL** | **20 cards** | **55 points** | **~3 sprints** |

---

## 🎯 Sprint 1: Foundation (16 Points)

### CARD-001: Framework Upgrade & Dependencies ⚙️
**Story Points:** 1 (งานจิ๊บจ๊อย)  
**Type:** Technical Setup  
**Risk:** Low

**Description:**  
Upgrade framework-core from 1.3.26 to 1.3.30 to access latest features required by Favorite implementation.

**Tasks:**
- [ ] Update `<framework-core.version>` in pom.xml to 1.3.30
- [ ] Run `mvn clean install -U` to download new version
- [ ] Verify no breaking changes in existing controllers
- [ ] Update documentation if any API changes detected

**Acceptance Criteria:**
- ✅ pom.xml shows framework-core 1.3.30
- ✅ `mvn clean verify` passes all existing tests
- ✅ No compilation errors

**Configuration (All Environments):**
```xml
<!-- pom.xml -->
<framework-core.version>1.3.30</framework-core.version>
```

**Test Scenarios:**
```java
@Test
void existingEndpoints_afterFrameworkUpgrade_stillWork() {
    // Given: Existing redeem endpoint
    // When: Call GET /v1/redeem/detail
    // Then: Returns 200 OK (no regression)
}
```

**Bug Investigation:**
- If existing endpoints fail: Check framework-core CHANGELOG for breaking changes
- If tests fail: Update test mocks to match new framework APIs

---

### CARD-002: Database Schema Creation 🗄️
**Story Points:** 2 (งานระดับหน้าเดียว)  
**Type:** Database Migration  
**Risk:** Low (local/dev first)

**Description:**  
Create `favorites` table in reward database (db2) with proper indexes and constraints.

**Tasks:**
- [ ] Write `favorites_schema.sql` with table definition
- [ ] Add indexes: digital_id, campaign_id, status, updated_at
- [ ] Create UNIQUE constraint on (digital_id, campaign_id)
- [ ] Add auto-update trigger for updated_at column
- [ ] Test migration on local PostgreSQL
- [ ] Create rollback script

**Acceptance Criteria:**
- ✅ Table `favorites` exists with all columns
- ✅ UNIQUE constraint prevents duplicate (digitalId, campaignId)
- ✅ Indexes created for performance
- ✅ Trigger updates `updated_at` automatically

**Configuration Scripts:**

**Local/Dev Setup:**
```bash
# Run on local PostgreSQL
psql -U postgres -d postgres -f scripts/favorites_schema.sql

# Verify
psql -U postgres -d postgres -c "\d favorites"
psql -U postgres -d postgres -c "\di favorites*"
```

**UAT Setup:**
```bash
export PG_CLUSTER_ENDPOINT="commonbe-uat.cluster-xxx.ap-southeast-1.rds.amazonaws.com"
export PG_USERNAME=$(aws secretsmanager get-secret-value --secret-id trueapp/uat/postgres | jq -r .SecretString.username)
export PG_PASSWORD=$(aws secretsmanager get-secret-value --secret-id trueapp/uat/postgres | jq -r .SecretString.password)

psql -h ${PG_CLUSTER_ENDPOINT} -U ${PG_USERNAME} -d postgres -f scripts/favorites_schema.sql
```

**Preprod/Prod Setup:**
Same as UAT, but change secret path:
- Preprod: `trueapp/preprod/postgres`
- Prod: `trueapp/prod/postgres` (⚠️ requires CAB approval)

**Test Scenarios:**
```sql
-- Test UNIQUE constraint
INSERT INTO favorites (digital_id, campaign_id, status, timestamp) 
VALUES ('DIG001', 'CMP001', 'fav', 1000);

-- Should fail with duplicate key error
INSERT INTO favorites (digital_id, campaign_id, status, timestamp) 
VALUES ('DIG001', 'CMP001', 'fav', 2000);

-- Test auto-update trigger
UPDATE favorites SET status = 'unfav' WHERE digital_id = 'DIG001';
SELECT updated_at FROM favorites WHERE digital_id = 'DIG001'; 
-- Should be > created_at
```

**Bug Investigation:**
- **Issue:** Migration fails with "relation already exists"
  - **Fix:** Check if table exists: `\dt favorites`, drop if test environment
- **Issue:** UNIQUE constraint not working
  - **Fix:** Verify constraint: `\d favorites`, check for existing duplicates before creating

---


### CARD-003: System Configuration Setup 🔧
**Story Points:** 2 (งานระดับหน้าเดียว)  
**Type:** Database Configuration  
**Risk:** Low

**Description:**  
Insert Favorite feature configuration into `rwd_system_config` table (db1 - common database).

**Tasks:**
- [ ] Write `rwd_system_config_inserts.sql`
- [ ] Add 6 config records (FAV_MAX_LIMIT, cleanup crons, batch settings)
- [ ] Test on local database
- [ ] Verify config can be read via SystemConfigService

**Acceptance Criteria:**
- ✅ 6 config records inserted with config_group='FAVORITE'
- ✅ Default limit is 100
- ✅ Cron expressions are valid
- ✅ ON CONFLICT clause prevents duplicate inserts

**Configuration Scripts:**

**Local/Dev:**
```bash
psql -U postgres -d postgres -f scripts/rwd_system_config_inserts.sql

# Verify
psql -U postgres -d postgres -c "SELECT * FROM rwd_system_config WHERE config_group='FAVORITE';"
```

**UAT/Preprod/Prod:**
```bash
# Same as CARD-002 but run rwd_system_config_inserts.sql
psql -h ${PG_CLUSTER_ENDPOINT} -U ${PG_USERNAME} -d postgres -f scripts/rwd_system_config_inserts.sql
```

**Test Scenarios:**
```sql
-- Test config exists
SELECT config_code, value FROM rwd_system_config WHERE config_code = 'FAV_MAX_LIMIT';
-- Expected: 1 row, value='100'

-- Test re-running script (idempotent)
\i scripts/rwd_system_config_inserts.sql
-- Should not create duplicates

-- Test config update
UPDATE rwd_system_config SET value = '50' WHERE config_code = 'FAV_MAX_LIMIT';
-- Later test: SystemConfigService should cache this
```

**Bug Investigation:**
- **Issue:** Config not found in application
  - **Fix:** Verify table name matches entity, check datasource routing (db1 vs db2)
- **Issue:** Values not updating
  - **Fix:** Clear Redis cache: `redis-cli DEL systemConfig:FAV_MAX_LIMIT:REDIS`

---

### CARD-004: JPA Entities Creation 📦
**Story Points:** 3 (งานมาตรฐาน)  
**Type:** Data Model  
**Risk:** Low (standard JPA patterns)

**Description:**  
Create JPA entities for `favorites` table and `rwd_system_config` table with proper mappings.

**Tasks:**
- [ ] Create `Favorite.java` entity with all fields
- [ ] Add Lombok annotations (@Entity, @Data, @Table)
- [ ] Add JPA audit fields (@CreatedDate, @LastModifiedDate)
- [ ] Create `RwdSystemConfig.java` entity (if not exists)
- [ ] Add proper column mappings and constraints
- [ ] Test entity mappings with Hibernate

**Acceptance Criteria:**
- ✅ `Favorite` entity maps to `favorites` table
- ✅ UNIQUE constraint reflected in @Table annotation
- ✅ Timestamp is stored as BIGINT
- ✅ Audit fields auto-populate on save/update

**Implementation:**

```java
// src/main/java/th/co/truecorp/commonapi/reward/jpa/entity/Favorite.java

package th.co.truecorp.commonapi.reward.jpa.entity;

import jakarta.persistence.*;
import lombok.*;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;
import java.io.Serializable;
import java.time.LocalDateTime;

@Entity
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@EqualsAndHashCode(callSuper = false)
@Table(name = "favorites", 
       uniqueConstraints = {
           @UniqueConstraint(name = "unq_digital_campaign", 
                           columnNames = {"digital_id", "campaign_id"})
       },
       indexes = {
           @Index(name = "idx_favorites_digital_id", columnList = "digital_id"),
           @Index(name = "idx_favorites_campaign_id", columnList = "campaign_id"),
           @Index(name = "idx_favorites_status", columnList = "status")
       })
@EntityListeners(AuditingEntityListener.class)
public class Favorite implements Serializable {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "digital_id", nullable = false, length = 255)
    private String digitalId;
    
    @Column(name = "campaign_id", nullable = false, length = 255)
    private String campaignId;
    
    @Column(name = "status", nullable = false, length = 10)
    private String status; // "fav" or "unfav"
    
    @Column(name = "timestamp", nullable = false)
    private Long timestamp; // Client timestamp in milliseconds
    
    @Column(name = "item_mapping", length = 50)
    private String itemMapping; // null or "711"
    
    @CreatedDate
    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt;
    
    @LastModifiedDate
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;
}
```

**Test Scenarios:**
```java
@SpringBootTest
@DataJpaTest
class FavoriteEntityTest {
    
    @Autowired
    private TestEntityManager entityManager;
    
    @Test
    void saveFavorite_withValidData_persists() {
        // Given
        Favorite favorite = Favorite.builder()
            .digitalId("DIG001")
            .campaignId("CMP001")
            .status("fav")
            .timestamp(System.currentTimeMillis())
            .build();
        
        // When
        Favorite saved = entityManager.persistAndFlush(favorite);
        
        // Then
        assertThat(saved.getId()).isNotNull();
        assertThat(saved.getCreatedAt()).isNotNull();
        assertThat(saved.getUpdatedAt()).isNotNull();
    }
    
    @Test
    void saveFavorite_duplicateKey_throwsException() {
        // Given
        Favorite favorite1 = Favorite.builder()
            .digitalId("DIG001").campaignId("CMP001")
            .status("fav").timestamp(1000L).build();
        entityManager.persistAndFlush(favorite1);
        
        // When/Then
        Favorite favorite2 = Favorite.builder()
            .digitalId("DIG001").campaignId("CMP001")
            .status("fav").timestamp(2000L).build();
        
        assertThatThrownBy(() -> entityManager.persistAndFlush(favorite2))
            .isInstanceOf(DataIntegrityViolationException.class);
    }
}
```

**Bug Investigation:**
- **Issue:** Audit fields not populating
  - **Fix:** Add `@EnableJpaAuditing` to config class
- **Issue:** UNIQUE constraint not enforced
  - **Fix:** Check DDL generation: `spring.jpa.show-sql=true`, verify constraint in DB

---


### CARD-005: JPA Repository Setup 📚
**Story Points:** 3 (งานมาตรฐาน)  
**Type:** Data Access Layer  
**Risk:** Low

**Description:**  
Create Spring Data JPA repositories with custom query methods for Favorite operations.

**Tasks:**
- [ ] Create `FavoriteRepository` interface extending JpaRepository
- [ ] Add custom query: findByDigitalIdAndCampaignId
- [ ] Add custom query: findByDigitalIdAndStatus with sorting
- [ ] Add custom query: countByDigitalIdAndStatus
- [ ] Create `RwdSystemConfigRepository` (if not exists)
- [ ] Write unit tests for all repository methods

**Acceptance Criteria:**
- ✅ Repository provides CRUD operations via JpaRepository
- ✅ Custom queries return correct results
- ✅ Count query works for limit checking
- ✅ All methods tested with in-memory H2 database

**Implementation:**

```java
// src/main/java/th/co/truecorp/commonapi/reward/jpa/repository/FavoriteRepository.java

package th.co.truecorp.commonapi.reward.jpa.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Repository;
import th.co.truecorp.commonapi.reward.jpa.entity.Favorite;
import java.util.List;
import java.util.Optional;

@Repository
public interface FavoriteRepository extends JpaRepository<Favorite, Long> {
    
    /**
     * Find favorite by digital ID and campaign ID
     * Used for: checkStatus, toggle (idempotent check)
     */
    Optional<Favorite> findByDigitalIdAndCampaignId(String digitalId, String campaignId);
    
    /**
     * Find all favorites for a user with specific status
     * Used for: getFavoriteList (get all fav records)
     * @param status "fav" or "unfav"
     * @return List sorted by updated_at DESC
     */
    List<Favorite> findByDigitalIdAndStatusOrderByUpdatedAtDesc(String digitalId, String status);
    
    /**
     * Count favorites with specific status
     * Used for: limit check before fav
     * @param status "fav"
     * @return count
     */
    Long countByDigitalIdAndStatus(String digitalId, String status);
    
    /**
     * Delete favorites for expired campaigns
     * Used by: Cleanup scheduler job
     */
    @Query("DELETE FROM Favorite f WHERE f.campaignId IN :campaignIds")
    void deleteByCampaignIdIn(List<String> campaignIds);
    
    /**
     * Delete old favorites by date
     * Used by: Cleanup scheduler job
     */
    @Query("DELETE FROM Favorite f WHERE f.createdAt < :beforeDate")
    void deleteByCreatedAtBefore(java.time.LocalDateTime beforeDate);
}
```

**Test Scenarios:**
```java
@DataJpaTest
class FavoriteRepositoryTest {
    
    @Autowired
    private FavoriteRepository favoriteRepository;
    
    @Test
    void findByDigitalIdAndCampaignId_exists_returnsOptionalPresent() {
        // Given
        Favorite favorite = Favorite.builder()
            .digitalId("DIG001").campaignId("CMP001")
            .status("fav").timestamp(1000L).build();
        favoriteRepository.save(favorite);
        
        // When
        Optional<Favorite> result = favoriteRepository
            .findByDigitalIdAndCampaignId("DIG001", "CMP001");
        
        // Then
        assertThat(result).isPresent();
        assertThat(result.get().getStatus()).isEqualTo("fav");
    }
    
    @Test
    void findByDigitalIdAndCampaignId_notExists_returnsEmpty() {
        // When
        Optional<Favorite> result = favoriteRepository
            .findByDigitalIdAndCampaignId("DIG999", "CMP999");
        
        // Then
        assertThat(result).isEmpty();
    }
    
    @Test
    void countByDigitalIdAndStatus_multipleFavs_returnsCorrectCount() {
        // Given
        favoriteRepository.save(Favorite.builder()
            .digitalId("DIG001").campaignId("CMP001")
            .status("fav").timestamp(1000L).build());
        favoriteRepository.save(Favorite.builder()
            .digitalId("DIG001").campaignId("CMP002")
            .status("fav").timestamp(2000L).build());
        favoriteRepository.save(Favorite.builder()
            .digitalId("DIG001").campaignId("CMP003")
            .status("unfav").timestamp(3000L).build());
        
        // When
        Long count = favoriteRepository.countByDigitalIdAndStatus("DIG001", "fav");
        
        // Then
        assertThat(count).isEqualTo(2L);
    }
    
    @Test
    void findByDigitalIdAndStatus_sortsByUpdatedAtDesc() {
        // Given
        Favorite old = favoriteRepository.save(Favorite.builder()
            .digitalId("DIG001").campaignId("CMP001")
            .status("fav").timestamp(1000L).build());
        
        Thread.sleep(10); // Ensure different updatedAt
        
        Favorite recent = favoriteRepository.save(Favorite.builder()
            .digitalId("DIG001").campaignId("CMP002")
            .status("fav").timestamp(2000L).build());
        
        // When
        List<Favorite> results = favoriteRepository
            .findByDigitalIdAndStatusOrderByUpdatedAtDesc("DIG001", "fav");
        
        // Then
        assertThat(results).hasSize(2);
        assertThat(results.get(0).getCampaignId()).isEqualTo("CMP002"); // Most recent first
        assertThat(results.get(1).getCampaignId()).isEqualTo("CMP001");
    }
}
```

**Configuration:**
No environment-specific config needed. Uses default datasource from `application-{env}.properties`.

**Bug Investigation:**
- **Issue:** findByDigitalIdAndCampaignId returns empty when data exists
  - **Fix:** Check entity field names match DB columns, verify datasource routing
- **Issue:** Count returns null instead of 0
  - **Fix:** Change return type from `Long` to `long` or handle null case
- **Issue:** @Query delete methods don't work
  - **Fix:** Add `@Modifying` and `@Transactional` annotations

---

## 🎯 Sprint 1 (Continued): Service Layer

### CARD-006: Redis Service for Favorites 🔴
**Story Points:** 5 (งานระดับฟีเจอร์)  
**Type:** Cache Layer  
**Risk:** Medium (Sorted Set operations)

**Description:**  
Create Redis service wrapper for Favorite-specific operations: Sorted Set management, status cache, and negative caching.

**Tasks:**
- [ ] Create `FavoriteRedisService` class
- [ ] Implement Sorted Set operations (ZADD, ZREM, ZCARD, ZRANGE)
- [ ] Implement status cache with TTL (fav: 7d, unfav: 3d)
- [ ] Implement campaign detail cache
- [ ] Implement system config cache
- [ ] Handle Redis connection failures gracefully
- [ ] Write unit tests with embedded Redis

**Acceptance Criteria:**
- ✅ ZADD adds to favorite list with timestamp score
- ✅ ZREM removes from list
- ✅ ZCARD returns count (O(1))
- ✅ ZRANGE returns sorted list by timestamp DESC
- ✅ Status cache respects different TTLs for fav/unfav
- ✅ Redis down doesn't crash application

**Implementation:**

```java
// src/main/java/th/co/truecorp/commonapi/reward/redis/FavoriteRedisService.java

package th.co.truecorp.commonapi.reward.redis;

import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.core.ZSetOperations;
import org.springframework.stereotype.Service;
import java.util.Set;
import java.util.concurrent.TimeUnit;

@Slf4j
@Service
public class FavoriteRedisService {
    
    @Autowired
    private RedisTemplate<String, String> redisTemplate;
    
    private static final String FAV_LIST_PREFIX = "favorite:list:";
    private static final String FAV_STATUS_PREFIX = "favorite:";
    private static final long FAV_TTL_DAYS = 7;
    private static final long UNFAV_TTL_DAYS = 3;
    
    /**
     * Add campaign to favorite list (Sorted Set)
     * @param digitalId User digital ID
     * @param timestamp Client timestamp (score for sorting)
     * @param campaignId Campaign ID (member)
     */
    public void addToFavoriteList(String digitalId, Long timestamp, String campaignId) {
        try {
            String key = FAV_LIST_PREFIX + digitalId;
            redisTemplate.opsForZSet().add(key, campaignId, timestamp.doubleValue());
            redisTemplate.expire(key, FAV_TTL_DAYS, TimeUnit.DAYS);
            log.debug("Added {} to favorite list for {}", campaignId, digitalId);
        } catch (Exception e) {
            log.error("Failed to add to favorite list: {}", e.getMessage());
            throw new RuntimeException("Redis operation failed", e);
        }
    }
    
    /**
     * Remove campaign from favorite list
     */
    public void removeFromFavoriteList(String digitalId, String campaignId) {
        try {
            String key = FAV_LIST_PREFIX + digitalId;
            redisTemplate.opsForZSet().remove(key, campaignId);
            log.debug("Removed {} from favorite list for {}", campaignId, digitalId);
        } catch (Exception e) {
            log.error("Failed to remove from favorite list: {}", e.getMessage());
            throw new RuntimeException("Redis operation failed", e);
        }
    }
    
    /**
     * Get count of favorites (O(1) operation)
     */
    public Long getFavoriteCount(String digitalId) {
        try {
            String key = FAV_LIST_PREFIX + digitalId;
            return redisTemplate.opsForZSet().zCard(key);
        } catch (Exception e) {
            log.error("Failed to get favorite count: {}", e.getMessage());
            return 0L; // Graceful degradation
        }
    }
    
    /**
     * Get favorite list sorted by timestamp DESC
     */
    public Set<ZSetOperations.TypedTuple<String>> getFavoriteList(String digitalId) {
        try {
            String key = FAV_LIST_PREFIX + digitalId;
            // ZREVRANGE: get all with scores, sorted DESC
            return redisTemplate.opsForZSet().reverseRangeWithScores(key, 0, -1);
        } catch (Exception e) {
            log.error("Failed to get favorite list: {}", e.getMessage());
            return null; // Trigger DB fallback
        }
    }
    
    /**
     * Cache favorite status
     */
    public void cacheFavoriteStatus(String digitalId, String campaignId, 
                                    String status, Long timestamp) {
        try {
            String key = FAV_STATUS_PREFIX + digitalId + ":" + campaignId;
            String value = status + ":" + timestamp;
            long ttl = status.equals("fav") ? FAV_TTL_DAYS : UNFAV_TTL_DAYS;
            redisTemplate.opsForValue().set(key, value, ttl, TimeUnit.DAYS);
        } catch (Exception e) {
            log.error("Failed to cache status: {}", e.getMessage());
        }
    }
    
    /**
     * Get cached favorite status
     * @return "fav:timestamp" or "unfav:timestamp" or null if not cached
     */
    public String getCachedStatus(String digitalId, String campaignId) {
        try {
            String key = FAV_STATUS_PREFIX + digitalId + ":" + campaignId;
            return redisTemplate.opsForValue().get(key);
        } catch (Exception e) {
            log.error("Failed to get cached status: {}", e.getMessage());
            return null; // Cache miss, will fallback to DB
        }
    }
}
```


**Test Scenarios:**
```java
@SpringBootTest
@Testcontainers
class FavoriteRedisServiceTest {
    
    @Container
    static GenericContainer<?> redis = new GenericContainer<>("redis:7-alpine")
        .withExposedPorts(6379);
    
    @Autowired
    private FavoriteRedisService favoriteRedisService;
    
    @Test
    void addToFavoriteList_validInput_addsToSortedSet() {
        // Given
        String digitalId = "DIG001";
        Long timestamp = 1000L;
        String campaignId = "CMP001";
        
        // When
        favoriteRedisService.addToFavoriteList(digitalId, timestamp, campaignId);
        
        // Then
        Long count = favoriteRedisService.getFavoriteCount(digitalId);
        assertThat(count).isEqualTo(1L);
    }
    
    @Test
    void getFavoriteCount_emptyList_returnsZero() {
        // When
        Long count = favoriteRedisService.getFavoriteCount("DIG999");
        
        // Then
        assertThat(count).isEqualTo(0L);
    }
    
    @Test
    void getFavoriteList_multipleFavs_returnsSortedByTimestampDesc() {
        // Given
        String digitalId = "DIG001";
        favoriteRedisService.addToFavoriteList(digitalId, 1000L, "CMP001");
        favoriteRedisService.addToFavoriteList(digitalId, 3000L, "CMP003");
        favoriteRedisService.addToFavoriteList(digitalId, 2000L, "CMP002");
        
        // When
        Set<ZSetOperations.TypedTuple<String>> results = 
            favoriteRedisService.getFavoriteList(digitalId);
        
        // Then
        assertThat(results).hasSize(3);
        List<String> campaignIds = results.stream()
            .map(ZSetOperations.TypedTuple::getValue)
            .collect(Collectors.toList());
        assertThat(campaignIds).containsExactly("CMP003", "CMP002", "CMP001"); // DESC
    }
    
    @Test
    void cacheFavoriteStatus_fav_uses7DayTTL() {
        // Given
        String digitalId = "DIG001";
        String campaignId = "CMP001";
        
        // When
        favoriteRedisService.cacheFavoriteStatus(digitalId, campaignId, "fav", 1000L);
        
        // Then
        String cached = favoriteRedisService.getCachedStatus(digitalId, campaignId);
        assertThat(cached).isEqualTo("fav:1000");
        
        // Verify TTL (approximately 7 days = 604800 seconds)
        String key = "favorite:" + digitalId + ":" + campaignId;
        Long ttl = redisTemplate.getExpire(key, TimeUnit.SECONDS);
        assertThat(ttl).isBetween(604700L, 604900L);
    }
    
    @Test
    void cacheFavoriteStatus_unfav_uses3DayTTL() {
        // Given
        String digitalId = "DIG001";
        String campaignId = "CMP001";
        
        // When
        favoriteRedisService.cacheFavoriteStatus(digitalId, campaignId, "unfav", 2000L);
        
        // Then
        Long ttl = redisTemplate.getExpire("favorite:" + digitalId + ":" + campaignId, TimeUnit.SECONDS);
        assertThat(ttl).isBetween(259100L, 259300L); // ~3 days
    }
    
    @Test
    void removeFromFavoriteList_existingItem_removesIt() {
        // Given
        String digitalId = "DIG001";
        favoriteRedisService.addToFavoriteList(digitalId, 1000L, "CMP001");
        
        // When
        favoriteRedisService.removeFromFavoriteList(digitalId, "CMP001");
        
        // Then
        Long count = favoriteRedisService.getFavoriteCount(digitalId);
        assertThat(count).isEqualTo(0L);
    }
}
```

**Configuration (All Environments):**

**Local:**
```properties
spring.data.redis.host=127.0.0.1
spring.data.redis.port=6379
spring.data.redis.password=
spring.redis.ssl=false
```

**UAT/Preprod/Prod:**
```properties
spring.data.redis.host=${REDIS_ENDPOINT}
spring.data.redis.port=${REDIS_PORT}
spring.data.redis.password=
spring.redis.ssl=true
```

**Setup Script:**
```bash
# Verify Redis connection
redis-cli -h ${REDIS_ENDPOINT} -p ${REDIS_PORT} --tls ping

# Test Sorted Set operations
redis-cli -h ${REDIS_ENDPOINT} -p ${REDIS_PORT} --tls
> ZADD favorite:list:TEST001 1000 CMP001
> ZADD favorite:list:TEST001 2000 CMP002
> ZCARD favorite:list:TEST001
> ZREVRANGE favorite:list:TEST001 0 -1 WITHSCORES
> DEL favorite:list:TEST001
```

**Bug Investigation:**
- **Issue:** ZADD not working
  - **Fix:** Check Redis version supports Sorted Sets, verify RedisTemplate bean config
- **Issue:** TTL not expiring
  - **Fix:** Verify expire() call after operations, check Redis eviction policy
- **Issue:** getFavoriteCount returns null
  - **Fix:** Handle zCard() null case, return 0L for graceful degradation
- **Issue:** SSL connection fails in UAT/Prod
  - **Fix:** Verify `spring.redis.ssl=true` in application-{env}.properties

---

### CARD-007: System Config Service 🔧
**Story Points:** 3 (งานมาตรฐาน)  
**Type:** Configuration Service  
**Risk:** Low

**Description:**  
Create service to read system configurations from `rwd_system_config` table with Redis caching (TTL 30 days).

**Tasks:**
- [ ] Create `SystemConfigService` class
- [ ] Implement config reader with cache-aside pattern
- [ ] Cache miss → query DB → backfill Redis
- [ ] Handle config not found exception
- [ ] Support config reload/invalidation
- [ ] Write unit tests with mocked Redis + DB

**Acceptance Criteria:**
- ✅ Config read from Redis first (cache hit)
- ✅ On cache miss, read from DB and cache it
- ✅ TTL is 30 days
- ✅ Throws clear exception if config not found
- ✅ Supports manual cache invalidation

**Implementation:**

```java
// src/main/java/th/co/truecorp/commonapi/reward/service/SystemConfigService.java

package th.co.truecorp.commonapi.reward.service;

import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.stereotype.Service;
import th.co.truecorp.commonapi.reward.jpa.entity.RwdSystemConfig;
import th.co.truecorp.commonapi.reward.jpa.repository.RwdSystemConfigRepository;
import java.util.concurrent.TimeUnit;

@Slf4j
@Service
public class SystemConfigService {
    
    @Autowired
    private RwdSystemConfigRepository configRepository;
    
    @Autowired
    private RedisTemplate<String, String> redisTemplate;
    
    private static final String CONFIG_KEY_PREFIX = "systemConfig:";
    private static final String CONFIG_KEY_SUFFIX = ":REDIS";
    private static final long CONFIG_CACHE_TTL_DAYS = 30;
    
    /**
     * Get config value by code (Redis cache-aside pattern)
     * @param configCode Config code (e.g., "FAV_MAX_LIMIT")
     * @return Config value as String
     * @throws RuntimeException if config not found
     */
    public String getConfigValue(String configCode) {
        // 1. Try Redis first
        String cacheKey = CONFIG_KEY_PREFIX + configCode + CONFIG_KEY_SUFFIX;
        String cachedValue = redisTemplate.opsForValue().get(cacheKey);
        
        if (cachedValue != null) {
            log.debug("Config cache hit: {}", configCode);
            return cachedValue;
        }
        
        // 2. Cache miss - query DB
        log.debug("Config cache miss: {}, querying DB", configCode);
        RwdSystemConfig config = configRepository.findByConfigCode(configCode)
            .orElseThrow(() -> new RuntimeException("Config not found: " + configCode));
        
        // 3. Backfill Redis
        redisTemplate.opsForValue().set(cacheKey, config.getValue(), 
                                       CONFIG_CACHE_TTL_DAYS, TimeUnit.DAYS);
        log.debug("Config cached: {} = {}", configCode, config.getValue());
        
        return config.getValue();
    }
    
    /**
     * Get config as Integer
     */
    public Integer getConfigValueAsInt(String configCode) {
        try {
            return Integer.parseInt(getConfigValue(configCode));
        } catch (NumberFormatException e) {
            log.error("Config {} is not a valid integer", configCode);
            throw new RuntimeException("Invalid config format: " + configCode, e);
        }
    }
    
    /**
     * Invalidate config cache (for ClearCacheController)
     */
    public void invalidateConfig(String configCode) {
        String cacheKey = CONFIG_KEY_PREFIX + configCode + CONFIG_KEY_SUFFIX;
        redisTemplate.delete(cacheKey);
        log.info("Invalidated config cache: {}", configCode);
    }
    
    /**
     * Invalidate all Favorite config caches
     */
    public void invalidateAllFavoriteConfigs() {
        String[] favoriteConfigs = {
            "FAV_MAX_LIMIT", "FAV_CLN_EXPIRED_CRON", "FAV_CLN_ALL_CRON",
            "FAV_CLN_BATCH_SIZE", "FAV_CLN_BATCH_DELAY", "FAV_CLN_BEFORE_DATE"
        };
        
        for (String configCode : favoriteConfigs) {
            invalidateConfig(configCode);
        }
        log.info("Invalidated all Favorite config caches");
    }
}
```

**Test Scenarios:**
```java
@SpringBootTest
class SystemConfigServiceTest {
    
    @Autowired
    private SystemConfigService systemConfigService;
    
    @MockBean
    private RwdSystemConfigRepository configRepository;
    
    @MockBean
    private RedisTemplate<String, String> redisTemplate;
    
    @Test
    void getConfigValue_cacheHit_returnsFromRedis() {
        // Given
        when(redisTemplate.opsForValue().get("systemConfig:FAV_MAX_LIMIT:REDIS"))
            .thenReturn("100");
        
        // When
        String value = systemConfigService.getConfigValue("FAV_MAX_LIMIT");
        
        // Then
        assertThat(value).isEqualTo("100");
        verify(configRepository, never()).findByConfigCode(any()); // DB not called
    }
    
    @Test
    void getConfigValue_cacheMiss_queriesDBAndCaches() {
        // Given
        when(redisTemplate.opsForValue().get("systemConfig:FAV_MAX_LIMIT:REDIS"))
            .thenReturn(null); // Cache miss
        
        RwdSystemConfig config = new RwdSystemConfig();
        config.setConfigCode("FAV_MAX_LIMIT");
        config.setValue("100");
        when(configRepository.findByConfigCode("FAV_MAX_LIMIT"))
            .thenReturn(Optional.of(config));
        
        // When
        String value = systemConfigService.getConfigValue("FAV_MAX_LIMIT");
        
        // Then
        assertThat(value).isEqualTo("100");
        verify(redisTemplate.opsForValue()).set(
            eq("systemConfig:FAV_MAX_LIMIT:REDIS"), 
            eq("100"), 
            eq(30L), 
            eq(TimeUnit.DAYS)
        );
    }
    
    @Test
    void getConfigValue_notFound_throwsException() {
        // Given
        when(redisTemplate.opsForValue().get(anyString())).thenReturn(null);
        when(configRepository.findByConfigCode("INVALID_CONFIG"))
            .thenReturn(Optional.empty());
        
        // When/Then
        assertThatThrownBy(() -> systemConfigService.getConfigValue("INVALID_CONFIG"))
            .isInstanceOf(RuntimeException.class)
            .hasMessageContaining("Config not found");
    }
    
    @Test
    void getConfigValueAsInt_validInteger_returnsInt() {
        // Given
        when(redisTemplate.opsForValue().get("systemConfig:FAV_MAX_LIMIT:REDIS"))
            .thenReturn("100");
        
        // When
        Integer value = systemConfigService.getConfigValueAsInt("FAV_MAX_LIMIT");
        
        // Then
        assertThat(value).isEqualTo(100);
    }
    
    @Test
    void getConfigValueAsInt_invalidFormat_throwsException() {
        // Given
        when(redisTemplate.opsForValue().get(anyString())).thenReturn("not-a-number");
        
        // When/Then
        assertThatThrownBy(() -> systemConfigService.getConfigValueAsInt("BAD_CONFIG"))
            .isInstanceOf(RuntimeException.class)
            .hasMessageContaining("Invalid config format");
    }
}
```

**Configuration:**
Uses same Redis config as CARD-006. No additional setup needed.

**Bug Investigation:**
- **Issue:** Config always reads from DB (cache not working)
  - **Fix:** Verify RedisTemplate bean, check Redis connection, enable debug logs
- **Issue:** Config value is null but exists in DB
  - **Fix:** Check column name mapping in entity, verify datasource routing
- **Issue:** TTL not applied
  - **Fix:** Verify expire() parameters, check Redis INFO for default-ttl setting

---


---

## 📊 Remaining Implementation Cards (Sprint 2-3)

### Sprint 2: Business Logic & API (24 Points)

| Card | Title | Points | Type | Key Deliverables |
|------|-------|--------|------|------------------|
| **CARD-008** | Campaign Detail Endpoint Client | 5 | Integration | HTTP client for Campaign Detail API with timeout/retry |
| **CARD-009** | Favorite Service (UPSERT Logic) | 5 | Business | JPA service wrapper with transaction management |
| **CARD-010** | Favorite Transaction - Check Status | 3 | Business | Cache-first logic + DB fallback + backfill |
| **CARD-011** | Favorite Transaction - Toggle Fav/Unfav | 8 | Business | Idempotency + timestamp ordering + limit check |
| **CARD-012** | Favorite Transaction - Get List | 3 | Business | Parallel fetch + auto-unfav expired + limit reduction |

### Sprint 3: API Layer & Testing (15 Points)

| Card | Title | Points | Type | Key Deliverables |
|------|-------|--------|------|------------------|
| **CARD-013** | Favorite Controller (3 endpoints) | 5 | API | GET /status, POST /favorites, GET /list with validation |
| **CARD-014** | Error Codes & Constants | 1 | Support | S-RWD-11111, B-RWD-400xx, T-RWD-50001 |
| **CARD-015** | Clear Cache Integration | 2 | Support | Add type="favorite" to ClearCacheTransaction |
| **CARD-016** | Integration Tests | 3 | Testing | Redis fallback, limit check, concurrent requests |
| **CARD-017** | Load Testing Preparation | 2 | Testing | JMeter scripts, performance baseline |
| **CARD-018** | UAT Deployment | 2 | DevOps | Deploy to UAT + smoke tests |

---

## 🎯 Complete Environment Setup Guide

### Local Development Environment

```bash
#!/bin/bash
# setup-local-dev.sh

echo "=== Setting up Local Development Environment ==="

# 1. Start PostgreSQL (Docker)
docker run --name postgres-dev -e POSTGRES_PASSWORD=password1 -p 5432:5432 -d postgres:14

# 2. Start Redis (Docker)
docker run --name redis-dev -p 6379:6379 -d redis:7-alpine

# 3. Wait for services
echo "Waiting for services to start..."
sleep 5

# 4. Create database schema
psql -h localhost -U postgres -d postgres -f scripts/favorites_schema.sql
psql -h localhost -U postgres -d postgres -f scripts/rwd_system_config_inserts.sql

# 5. Verify setup
psql -h localhost -U postgres -d postgres -c "SELECT COUNT(*) FROM favorites;"
redis-cli ping

# 6. Build and run
mvn clean install -DskipTests
mvn spring-boot:run -Dspring.profiles.active=local

echo "✅ Local development environment ready!"
echo "API: http://localhost:8082/reward"
echo "Swagger: http://localhost:8082/reward/swagger-ui.html"
```

### UAT Environment Setup

```bash
#!/bin/bash
# setup-uat-complete.sh

set -e

echo "=== UAT Environment Setup ==="

# 1. Get secrets
export AWS_REGION="ap-southeast-1"
export PG_CLUSTER_ENDPOINT=$(aws secretsmanager get-secret-value \
    --secret-id trueapp/uat/postgres --query SecretString | jq -r .cluster_endpoint)
export PG_USERNAME=$(aws secretsmanager get-secret-value \
    --secret-id trueapp/uat/postgres --query SecretString | jq -r .username)
export PG_PASSWORD=$(aws secretsmanager get-secret-value \
    --secret-id trueapp/uat/postgres --query SecretString | jq -r .password)
export REDIS_ENDPOINT=$(aws secretsmanager get-secret-value \
    --secret-id trueapp/uat/redis --query SecretString | jq -r .endpoint)
export REDIS_PORT=$(aws secretsmanager get-secret-value \
    --secret-id trueapp/uat/redis --query SecretString | jq -r .port)

# 2. Run database migrations
echo "Running database migrations..."
PGPASSWORD=${PG_PASSWORD} psql -h ${PG_CLUSTER_ENDPOINT} -U ${PG_USERNAME} \
    -d postgres -f scripts/favorites_schema.sql

PGPASSWORD=${PG_PASSWORD} psql -h ${PG_CLUSTER_ENDPOINT} -U ${PG_USERNAME} \
    -d postgres -f scripts/rwd_system_config_inserts.sql

# 3. Verify database
echo "Verifying database..."
PGPASSWORD=${PG_PASSWORD} psql -h ${PG_CLUSTER_ENDPOINT} -U ${PG_USERNAME} \
    -d postgres -c "SELECT * FROM rwd_system_config WHERE config_group='FAVORITE';"

# 4. Verify Redis
echo "Verifying Redis..."
redis-cli -h ${REDIS_ENDPOINT} -p ${REDIS_PORT} --tls ping

# 5. Build Docker image
echo "Building Docker image..."
mvn clean package -Dspring.profiles.active=uat -s settings.xml
docker build -t trueapp-commonbe-reward:uat-$(date +%Y%m%d) .

# 6. Push to ECR
echo "Pushing to ECR..."
aws ecr get-login-password --region ${AWS_REGION} | \
    docker login --username AWS --password-stdin \
    037548085579.dkr.ecr.${AWS_REGION}.amazonaws.com

docker tag trueapp-commonbe-reward:uat-$(date +%Y%m%d) \
    037548085579.dkr.ecr.${AWS_REGION}.amazonaws.com/trueapp-commonbe-reward:uat-$(date +%Y%m%d)

docker push 037548085579.dkr.ecr.${AWS_REGION}.amazonaws.com/trueapp-commonbe-reward:uat-$(date +%Y%m%d)

# 7. Update K8s deployment
echo "Updating Kubernetes deployment..."
kubectl set image deployment/trueapp-commonbe-reward \
    trueapp-commonbe-reward=037548085579.dkr.ecr.${AWS_REGION}.amazonaws.com/trueapp-commonbe-reward:uat-$(date +%Y%m%d) \
    -n trueapp

# 8. Wait for rollout
kubectl rollout status deployment/trueapp-commonbe-reward -n trueapp --timeout=5m

# 9. Verify deployment
echo "Running smoke tests..."
curl -f https://trueapp-commonapi-uat.true.th/reward/actuator/health || exit 1

echo "✅ UAT deployment complete!"
echo "API: https://trueapp-commonapi-uat.true.th/reward"
```

### Preprod Environment Setup

```bash
#!/bin/bash
# setup-preprod-complete.sh

# ⚠️  WARNING: Requires Minor CAB approval before running

echo "=== Preprod Environment Setup ==="
echo "⚠️  This requires Minor CAB approval"
read -p "Have you received Minor CAB approval? (yes/no): " approval

if [ "$approval" != "yes" ]; then
    echo "Cannot proceed without Minor CAB approval"
    exit 1
fi

# Same steps as UAT but with preprod secrets
export AWS_REGION="ap-southeast-1"

# ... (same as UAT but replace 'uat' with 'preprod' in secret paths)

# Additional: Create rollback script
cat > rollback-preprod.sh << 'EOF'
#!/bin/bash
kubectl rollout undo deployment/trueapp-commonbe-reward -n trueapp
kubectl rollout status deployment/trueapp-commonbe-reward -n trueapp
echo "✅ Rollback complete"
EOF

chmod +x rollback-preprod.sh

echo "✅ Preprod deployment complete!"
echo "✅ Rollback script created: ./rollback-preprod.sh"
```

### Production Environment Setup

```bash
#!/bin/bash
# setup-prod-complete.sh

# 🔴 CRITICAL: Production deployment

echo "========================================="
echo "🔴 PRODUCTION DEPLOYMENT"
echo "========================================="
echo ""
echo "PRE-FLIGHT CHECKS:"
echo "☐ HOTO document approved"
echo "☐ Pre-CAB completed"
echo "☐ CAB approval received"
echo "☐ Maintenance window confirmed"
echo "☐ Rollback plan reviewed"
echo "☐ Team on standby"
echo ""
read -p "All checks passed? (yes/no): " checks

if [ "$checks" != "yes" ]; then
    echo "❌ Pre-flight checks not complete"
    exit 1
fi

read -p "Enter CAB ticket number: " cab_ticket
read -p "Deploying during maintenance window? (yes/no): " maintenance

if [ "$maintenance" != "yes" ]; then
    echo "⚠️  WARNING: Deploying outside maintenance window!"
    read -p "Acknowledge and continue? (yes/no): " ack
    [ "$ack" != "yes" ] && exit 1
fi

# Backup current production
echo "Creating production backup..."
kubectl get deployment trueapp-commonbe-reward -n trueapp -o yaml > \
    backup-prod-deployment-$(date +%Y%m%d-%H%M%S).yaml

kubectl get configmap trueapp-commonbe-reward-config -n trueapp -o yaml > \
    backup-prod-configmap-$(date +%Y%m%d-%H%M%S).yaml

# Take DB snapshot
echo "Creating database snapshot..."
aws rds create-db-cluster-snapshot \
    --db-cluster-snapshot-identifier trueapp-prod-before-favorite-$(date +%Y%m%d) \
    --db-cluster-identifier trueapp-prod-cluster

# Same deployment steps as UAT/Preprod but with production secrets
export AWS_REGION="ap-southeast-1"

# ... (production deployment)

# Post-deployment verification
echo "Running production smoke tests..."
curl -f https://trueapp-commonapi.true.th/reward/actuator/health || {
    echo "❌ Health check failed!"
    echo "Run rollback: kubectl rollout undo deployment/trueapp-commonbe-reward -n trueapp"
    exit 1
}

# Test Favorite APIs
curl -f -H "Authorization: Bearer $TEST_TOKEN" \
    "https://trueapp-commonapi.true.th/reward/v1/favorites/status?campaignId=TEST001" || {
    echo "⚠️  Favorite API not responding"
    exit 1
}

echo ""
echo "========================================="
echo "✅ PRODUCTION DEPLOYMENT SUCCESSFUL"
echo "========================================="
echo ""
echo "CAB Ticket: $cab_ticket"
echo "Deployed: $(date)"
echo ""
echo "Post-Deployment Actions:"
echo "1. Monitor logs: kubectl logs -f deployment/trueapp-commonbe-reward -n trueapp"
echo "2. Check metrics: https://trueapp-commonapi.true.th/reward/actuator/metrics"
echo "3. Monitor for 30 minutes"
echo "4. Update CAB ticket with deployment status"
echo ""
echo "If issues occur:"
echo "- Rollback: kubectl rollout undo deployment/trueapp-commonbe-reward -n trueapp"
echo "- Restore DB: aws rds restore-db-cluster-from-snapshot"
```

---

## 🔍 Bug Investigation Playbook

### Common Issues & Solutions

| Bug ID | Symptom | Root Cause | Investigation | Fix |
|--------|---------|------------|---------------|-----|
| **BUG-001** | `isFavorited` always returns false | Redis key not found, cache not backfilling | `redis-cli GET favorite:{digitalId}:{campaignId}` | Check backfill logic in `checkStatus()` |
| **BUG-002** | Duplicate favorites in list | UNIQUE constraint not enforced | `SELECT digital_id, campaign_id, COUNT(*) FROM favorites GROUP BY 1,2 HAVING COUNT(*) > 1` | Verify constraint in DB: `\d favorites` |
| **BUG-003** | Limit not enforced (can fav > 100) | ZCARD check bypassed | Enable debug logs, check `ZCARD favorite:list:{digitalId}` | Verify limit check before ZADD |
| **BUG-004** | Toggle not persisting | DB transaction rollback | Check logs for SQLException, verify Hikari pool | Add `@Transactional` to service method |
| **BUG-005** | Redis SSL error in UAT/Prod | Wrong SSL config | Check `application-{env}.properties` | Set `spring.redis.ssl=true` |
| **BUG-006** | Campaign detail always null | API timeout or wrong endpoint | Test API: `curl -X GET {campaign_api}` | Check `common_service_endpoint` table |
| **BUG-007** | `X-Digital-Id` header missing | Sidecar not injecting header | Check sidecar logs, verify JWT format | Verify sidecar deployment in K8s |
| **BUG-008** | Stale request not detected | Timestamp comparison logic wrong | Add debug logs for timestamp values | Fix comparison: `clientTimestamp > stored` |
| **BUG-009** | Auto-unfav not working | Expired check wrong or API fail | Check campaign API response, verify expireDate parsing | Add null check for expireDate |
| **BUG-010** | Limit reduction not triggering | ZCARD > limit not checked | Check `limitReduced` flag in response | Add trim logic in `getList()` |

### Debug Commands Cheat Sheet

```bash
# Redis Debugging
redis-cli -h ${REDIS_ENDPOINT} -p ${REDIS_PORT} --tls

# Check favorite list
ZRANGE favorite:list:{digitalId} 0 -1 WITHSCORES

# Check count
ZCARD favorite:list:{digitalId}

# Check status cache
GET favorite:{digitalId}:{campaignId}

# Check config cache
GET systemConfig:FAV_MAX_LIMIT:REDIS

# Clear cache for testing
DEL favorite:list:{digitalId}
DEL favorite:{digitalId}:{campaignId}

# Database Debugging
psql -h ${PG_CLUSTER_ENDPOINT} -U ${PG_USERNAME} -d postgres

# Check favorites
SELECT * FROM favorites WHERE digital_id = '{digitalId}' ORDER BY updated_at DESC;

# Check duplicates
SELECT digital_id, campaign_id, COUNT(*) 
FROM favorites 
GROUP BY digital_id, campaign_id 
HAVING COUNT(*) > 1;

# Check config
SELECT * FROM rwd_system_config WHERE config_group = 'FAVORITE';

# Check table structure
\d favorites

# Kubernetes Debugging
# View logs
kubectl logs -f deployment/trueapp-commonbe-reward -n trueapp | grep "FavoriteTransaction"

# Check pod status
kubectl get pods -n trueapp | grep reward

# Check environment variables
kubectl exec -it deployment/trueapp-commonbe-reward -n trueapp -- env | grep -E "PG_|REDIS_"

# Check resource usage
kubectl top pod -n trueapp | grep reward

# Application Debugging
# Check health
curl https://trueapp-commonapi-{env}.true.th/reward/actuator/health

# Check metrics
curl https://trueapp-commonapi-{env}.true.th/reward/actuator/metrics/http.server.requests

# Test API manually
curl -H "Authorization: Bearer {token}" \
     -H "sessionId: test" \
     -H "sourceSystemId: trueapp" \
     -H "deviceId: test" \
     -H "platform: IOS" \
     -H "version: 1.0" \
     -H "language: EN" \
     "https://trueapp-commonapi-{env}.true.th/reward/v1/favorites/status?campaignId=TEST001"
```

---

## 📈 Story Point Summary & Timeline

| Sprint | Cards | Points | Duration | Key Milestones |
|--------|-------|--------|----------|----------------|
| **Sprint 1** | CARD-001 to CARD-007 | 21 | 2 weeks | Foundation + Service Layer complete |
| **Sprint 2** | CARD-008 to CARD-012 | 24 | 2 weeks | Business Logic + Transactions complete |
| **Sprint 3** | CARD-013 to CARD-018 | 10 | 1.5 weeks | API Layer + Testing + UAT Deployment |
| **TOTAL** | 18 cards | **55 points** | **5.5 weeks** | **PROD: 3-4 Sep 2026** |

---

## ✅ Final Checklist Before Production

### Code Quality
- [ ] All unit tests passing (>80% coverage)
- [ ] Integration tests passing
- [ ] No critical SonarQube issues
- [ ] Code review approved by Tech Lead

### Database
- [ ] Schema tested in Preprod
- [ ] Migration script validated
- [ ] Rollback script tested
- [ ] Database snapshot taken

### Configuration
- [ ] All environment variables documented
- [ ] Secrets rotated in AWS Secrets Manager
- [ ] K8s ConfigMap/Secrets updated
- [ ] Redis connection tested

### Performance
- [ ] Load test passed (target: 100 req/s)
- [ ] No memory leaks detected
- [ ] Response time < 500ms (p95)
- [ ] Database connection pool sized correctly

### Documentation
- [ ] API documentation updated (Swagger)
- [ ] HOTO document completed
- [ ] Runbook created
- [ ] Rollback procedure documented

### Approvals
- [ ] Architecture Forum (if applicable)
- [ ] Minor CAB (for Preprod)
- [ ] Pre-CAB presentation done
- [ ] CAB approval received

---

**Document Version:** 1.0  
**Created:** 2026-07-25  
**Total Cards:** 18  
**Total Story Points:** 55  
**Estimated Duration:** 5.5 weeks (3 sprints)

