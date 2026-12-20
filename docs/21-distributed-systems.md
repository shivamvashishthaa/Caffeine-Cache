# Chapter 21 – Caffeine in Distributed Systems

## 1. Introduction to Distributed Caching

Jab hum Spring Boot application ko single instance par run karte hain, toh Caffeine local cache ke roop mein kaafi useful hota hai.

Lekin production mein application ko multiple instances par deploy kiya ja sakta hai.

Example:

```text
                 Load Balancer
                       |
           +-----------+-----------+
           |           |           |
           v           v           v
        App-1        App-2       App-3
           |           |           |
           v           v           v
        Caffeine    Caffeine    Caffeine
         Cache       Cache       Cache
           |           |           |
           +-----------+-----------+
                       |
                       v
                    Database
```

Problem ye hai ki har application instance ka apna independent Caffeine cache hota hai.

Agar App-1 mein product update hota hai, toh App-2 aur App-3 ke caches automatically update nahi hote.

Isliye distributed systems mein humein cache synchronization aur invalidation ka proper design karna padta hai.

### Is Chapter Mein Kya Cover Karenge?

- Local Cache vs Distributed Cache.
- Caffeine vs Redis.
- L1 and L2 Cache Architecture.
- Cache-Aside with Multiple Layers.
- Multi-Instance Cache Invalidation.
- Kafka-Based Invalidation.
- Cache Consistency Models.
- Version-Based Cache Invalidation.
- Failure Handling.
- Production Architecture.

---

## 2. Local Cache vs Distributed Cache

### 2.1 Local Cache

Local cache application ke same JVM process mein run hota hai.

Caffeine iska example hai.

```text
+-------------------------+
|     Spring Boot App     |
|                         |
|   +-----------------+   |
|   | Caffeine Cache  |   |
|   +-----------------+   |
|                         |
+-------------------------+
```

Characteristics:

- Data JVM heap mein store hota hai.
- Network call required nahi hoti.
- Very low access latency.
- Har instance ka independent cache.
- Application restart par cache empty ho jata hai.
- Cache entries instances ke beech automatically synchronize nahi hoti.

### 2.2 Distributed Cache

Distributed cache application process se separate service ke roop mein run karta hai.

Redis iska common example hai.

```text
          +-----------+
          |   App-1   |
          +-----+-----+
                |
          +-----+-----+
          |   App-2   |
          +-----+-----+
                |
          +-----+-----+
          |   App-3   |
          +-----+-----+
                |
                v
        +---------------+
        |     Redis     |
        +---------------+
```

Characteristics:

- Application se separate service.
- Multiple instances shared cache access kar sakti hain.
- Network communication required.
- Local Caffeine ke comparison mein additional network latency.
- Redis availability aur connectivity par dependency.
- Persistence and replication capabilities configuration-dependent hain.

### 2.3 Comparison

| Feature | Caffeine | Redis |
|---|---|---|
| Type | Local cache | Distributed cache service |
| Storage | JVM memory | Redis server memory |
| Network call | No | Yes |
| Multiple instances sharing | No | Yes |
| Access latency | Very low | Network-dependent |
| Application restart | Cache lost | Configuration-dependent |
| Memory isolation | Application heap | Separate service |
| Centralized invalidation | No built-in mechanism | Shared data, still requires design |
| Best use | Frequently accessed local data | Shared application data |

**Architectural decision:** Caffeine aur Redis competitors hi nahi hain. Dono ko ek architecture mein different responsibilities ke liye combine bhi kiya ja sakta hai.

---

## 3. Why Do We Need Distributed Cache Synchronization?

Suppose humare paas three application instances hain.

Initially:

```text
Database:
Product 101
Price = 1000
```

Teeno instances ne product cache kar liya.

```text
App-1 Cache: Price = 1000
App-2 Cache: Price = 1000
App-3 Cache: Price = 1000
```

Ab App-1 se product update hota hai:

```text
Database:
Product 101
Price = 1500
```

App-1 apna cache update kar deta hai.

```text
App-1 Cache: Price = 1500
App-2 Cache: Price = 1000
App-3 Cache: Price = 1000
```

Ab different requests ko different prices mil sakti hain.

Is problem ko solve karne ke liye distributed invalidation ya synchronization mechanism chahiye.

### Important Concepts

| Concept | Meaning |
|---|---|
| Cache invalidation | Existing cached entry remove karna |
| Cache update | Cached value replace karna |
| Cache synchronization | Different cache instances ko consistent rakhne ka mechanism |
| Cache coherence | Cached copies ke beech consistency maintain karna |
| Cache propagation | Update/invalidation information ko instances tak pahunchana |

---

## 4. Understanding L1 and L2 Cache

Distributed applications mein multi-level caching commonly use hoti hai.

### 4.1 What Is L1 Cache?

L1 cache application ke paas local memory mein hoti hai.

Caffeine ko L1 cache ke roop mein use kar sakte hain.

Benefits:

- Very fast lookup.
- No network round trip.
- Frequently accessed data ke liye useful.

### 4.2 What Is L2 Cache?

L2 cache application instances ke beech shared hoti hai.

Redis ko L2 cache ke roop mein use kar sakte hain.

Benefits:

- Shared cache data.
- Multiple instances access kar sakti hain.
- Database load reduce karne mein help.

### Architecture

```text
              Application Request
                       |
                       v
                L1: Caffeine
                       |
                +------+------+
                |             |
               HIT           MISS
                |             |
                v             v
             Return       L2: Redis
                             |
                       +-----+-----+
                       |           |
                      HIT         MISS
                       |           |
                       v           v
                    Return      Database
                                   |
                                   v
                              Redis SET
                                   |
                                   v
                              Caffeine PUT
                                   |
                                   v
                                 Return
```

### Request Flow

1. Request application par aati hai.
2. Caffeine mein lookup hota hai.
3. Agar hit milta hai toh response return hota hai.
4. Agar miss hota hai toh Redis check hota hai.
5. Redis hit hone par data Caffeine mein populate hota hai.
6. Redis miss hone par database query hoti hai.
7. Database result Redis aur Caffeine dono mein populate hota hai.

### Important

Is architecture mein Caffeine L1 aur Redis L2 hain.

Database phir bhi source of truth rahega.

---

## 5. Why Not Use Redis Alone?

Ek valid question hai:

Agar Redis already shared cache provide karta hai, toh Caffeine ki zaroorat kyun?

Example:

```text
Request
   |
   v
Redis
   |
   v
Return Data
```

Redis-only architecture simple ho sakti hai.

Lekin har request ko Redis tak network call karni padegi.

Agar same frequently accessed data repeatedly read hota hai, toh local Caffeine cache additional latency reduce kar sakti hai.

### Comparison

**Redis only:**

```text
Application
     |
     v
   Redis
     |
     v
  Response
```

**Caffeine + Redis:**

```text
Application
     |
     v
  Caffeine
     |
    MISS
     |
     v
   Redis
     |
    MISS
     |
     v
  Database
```

### Trade-Off

| Redis Only | Caffeine + Redis |
|---|---|
| Simpler architecture | More complex architecture |
| One cache layer | Two cache layers |
| Shared data | Shared L2 + local L1 |
| No L1 invalidation issue | L1 invalidation required |
| Network call on cache lookup | Local hit avoids network |
| Easier consistency management | More synchronization work |

**Recommendation:** Caffeine + Redis tab use karo jab local cache se measurable performance benefit ho aur L1 invalidation complexity manage kar sakte ho.

Sirf architecture ko fancy banane ke liye extra cache layer add mat karo.

---

## 6. Cache-Aside Pattern with L1 and L2

Cache-Aside pattern mein application cache lookup aur data loading manage karti hai.

L1 + L2 ke saath flow:

```text
Request
   |
   v
Caffeine Lookup
   |
   +---- HIT ----> Return
   |
   +---- MISS ---> Redis Lookup
                       |
                       +---- HIT ----> Populate Caffeine
                       |                    |
                       |                    v
                       |                  Return
                       |
                       +---- MISS ---> Database
                                            |
                                            v
                                       Redis SET
                                            |
                                            v
                                       Caffeine PUT
                                            |
                                            v
                                          Return
```

### Cache Population Order

Database miss ke baad:

1. Database se data read karo.
2. Redis mein data store karo.
3. Caffeine mein data store karo.
4. Response return karo.

Is order mein agar Redis write fail ho jaye, toh application policy decide karegi ki local cache populate karke response return karna acceptable hai ya request fail karni hai.

Read path ke failure behavior ko explicitly design karna zaroori hai.

---

## 7. Spring Boot Project Setup

Ab hum practical implementation ke liye required dependencies samjhenge.

Example stack:

- Java 21
- Spring Boot
- Spring Data Redis
- Caffeine
- PostgreSQL
- Kafka

### Maven Dependencies

```xml
<dependencies>

    <!-- Spring Boot Web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Spring Data Redis -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-redis</artifactId>
    </dependency>

    <!-- Caffeine -->
    <dependency>
        <groupId>com.github.ben-manes.caffeine</groupId>
        <artifactId>caffeine</artifactId>
    </dependency>

    <!-- Spring Data JPA -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- PostgreSQL -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- Kafka -->
    <dependency>
        <groupId>org.springframework.kafka</groupId>
        <artifactId>spring-kafka</artifactId>
    </dependency>

</dependencies>
```

Versions ko Spring Boot dependency management/BOM aur selected release ke according resolve karo.

### Redis Configuration

`application.yml`:

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      timeout: 2s
```

Redis credentials, TLS aur production connectivity settings environment-specific configuration se manage karo.

### Verify Redis

```bash
redis-cli ping
```

Expected:

```text
PONG
```

---

## 8. Configure Caffeine as L1 Cache

Hum yahan direct Caffeine API use karenge.

```java
@Configuration
public class LocalCacheConfiguration {

    @Bean
    public Cache<Long, ProductResponse> productLocalCache() {

        return Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfterWrite(Duration.ofMinutes(5))
                .recordStats()
                .build();
    }
}
```

### Explanation

| Configuration | Purpose |
|---|---|
| `maximumSize(10_000)` | Maximum entry count |
| `expireAfterWrite(5 min)` | Write ke baad expiration |
| `recordStats()` | Cache statistics |
| `build()` | Cache instance create karta hai |

Yahan five-minute TTL sirf example hai. Actual TTL data freshness requirements ke according choose karna hoga.

---

## 9. Configure Redis as L2 Cache

Redis access ke liye `StringRedisTemplate` use karenge.

Is example mein JSON serialization explicitly control karne ke liye Jackson `ObjectMapper` use hoga.

### Redis Configuration

```java
@Configuration
public class RedisConfiguration {

    @Bean
    public StringRedisTemplate stringRedisTemplate(
            RedisConnectionFactory connectionFactory
    ) {

        return new StringRedisTemplate(connectionFactory);
    }
}
```

### Product DTO

```java
public record ProductResponse(
        Long id,
        String name,
        double price,
        long version
) {}
```

Yahan `version` field data changes track karne mein help karegi.

### Redis Key Format

```text
product:101
product:102
product:103
```

Consistent key naming important hai.

---

## 10. Implement L1 + L2 Cache Service

Ab hum Caffeine aur Redis ko ek service mein combine karenge.

### ProductCacheService

```java
@Service
public class ProductCacheService {

    private final Cache<Long, ProductResponse> localCache;

    private final StringRedisTemplate redisTemplate;

    private final ObjectMapper objectMapper;

    private final ProductRepository repository;

    private static final String KEY_PREFIX = "product:";

    private static final Duration REDIS_TTL =
            Duration.ofMinutes(30);

    public ProductCacheService(
            Cache<Long, ProductResponse> localCache,
            StringRedisTemplate redisTemplate,
            ObjectMapper objectMapper,
            ProductRepository repository
    ) {
        this.localCache = localCache;
        this.redisTemplate = redisTemplate;
        this.objectMapper = objectMapper;
        this.repository = repository;
    }

    public ProductResponse getProduct(Long productId) {

        // L1: Caffeine lookup
        ProductResponse localValue =
                localCache.getIfPresent(productId);

        if (localValue != null) {
            return localValue;
        }

        // L2: Redis lookup
        String redisKey = KEY_PREFIX + productId;

        String redisValue =
                redisTemplate.opsForValue().get(redisKey);

        if (redisValue != null) {

            ProductResponse product =
                    deserialize(redisValue);

            // Populate L1
            localCache.put(productId, product);

            return product;
        }

        // L3: Database lookup
        ProductResponse product =
                repository.findProductResponseById(productId)
                        .orElseThrow();

        // Populate L2
        redisTemplate.opsForValue().set(
                redisKey,
                serialize(product),
                REDIS_TTL
        );

        // Populate L1
        localCache.put(productId, product);

        return product;
    }

    private ProductResponse deserialize(String value) {

        try {
            return objectMapper.readValue(
                    value,
                    ProductResponse.class
            );
        } catch (JsonProcessingException ex) {
            throw new IllegalStateException(
                    "Unable to deserialize cached product",
                    ex
            );
        }
    }

    private String serialize(ProductResponse product) {

        try {
            return objectMapper.writeValueAsString(product);
        } catch (JsonProcessingException ex) {
            throw new IllegalStateException(
                    "Unable to serialize product",
                    ex
            );
        }
    }
}
```

### Flow Explanation

| Step | Operation | Cache Layer |
|---|---|---|
| 1 | `getIfPresent()` | Caffeine |
| 2 | Redis GET | Redis |
| 3 | Repository query | Database |
| 4 | Redis SET | Redis |
| 5 | Caffeine PUT | Caffeine |

### Important Production Limitations

Ye implementation learning ke liye hai. Production mein additional handling required hogi:

- Redis timeout and failure policy.
- Corrupt JSON cache entry handling.
- Negative caching.
- Same-key request coalescing.
- Cache invalidation race conditions.
- Database transaction ordering.
- Redis and local cache metrics.
- Retry and circuit breaker policies.

Redis failure par application ko database fallback karna chahiye ya request fail karni chahiye, ye business criticality aur database protection requirements ke according decide hoga.

---

## 11. Cache Invalidation Across Multiple Instances

Ab sabse important problem solve karte hain.

Suppose:

```text
             Load Balancer
                    |
        +-----------+-----------+
        |           |           |
        v           v           v
      App-1       App-2       App-3
        |           |           |
        v           v           v
     Caffeine    Caffeine    Caffeine
        |           |           |
        +-----------+-----------+
                    |
                    v
                  Redis
                    |
                    v
                 Database
```

Product update hone par:

- Redis entry invalidate honi chahiye.
- App-1 local cache invalidate honi chahiye.
- App-2 local cache invalidate honi chahiye.
- App-3 local cache invalidate honi chahiye.

Agar sirf Redis invalidate hui, toh App-2 aur App-3 ke local caches stale data serve kar sakte hain.

### Required Flow

```text
Product Update
      |
      v
Database Commit
      |
      v
Redis Invalidation
      |
      v
Invalidation Event
      |
      v
Kafka
      |
      +------------+------------+
      |            |            |
      v            v            v
    App-1        App-2        App-3
      |            |            |
      v            v            v
Invalidate    Invalidate    Invalidate
  Caffeine      Caffeine      Caffeine
```

---

## 12. Kafka-Based Cache Invalidation

Kafka ko event propagation mechanism ke roop mein use kar sakte hain.

### 12.1 Define Event

```java
public record ProductCacheInvalidationEvent(
        Long productId,
        long version,
        String eventType
) {}
```

Example event:

```json
{
  "productId": 101,
  "version": 2,
  "eventType": "PRODUCT_UPDATED"
}
```

### 12.2 Publish Event

Simplified publisher:

```java
@Service
public class ProductEventPublisher {

    private final KafkaTemplate<String,
            ProductCacheInvalidationEvent> kafkaTemplate;

    public ProductEventPublisher(
            KafkaTemplate<String,
                    ProductCacheInvalidationEvent> kafkaTemplate
    ) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void publish(ProductCacheInvalidationEvent event) {

        kafkaTemplate.send(
                "product-cache-invalidation",
                event.productId().toString(),
                event
        );
    }
}
```

### 12.3 Consume Event

```java
@Component
public class ProductCacheInvalidationConsumer {

    private final Cache<Long, ProductResponse> localCache;

    private final StringRedisTemplate redisTemplate;

    public ProductCacheInvalidationConsumer(
            Cache<Long, ProductResponse> localCache,
            StringRedisTemplate redisTemplate
    ) {
        this.localCache = localCache;
        this.redisTemplate = redisTemplate;
    }

    @KafkaListener(
            topics = "product-cache-invalidation",
            groupId = "${app.instance.consumer-group}"
    )
    public void handleInvalidation(
            ProductCacheInvalidationEvent event
    ) {

        Long productId = event.productId();

        // Invalidate local L1 cache
        localCache.invalidate(productId);

        // Invalidate shared L2 cache
        redisTemplate.delete("product:" + productId);
    }
}
```

### Important: Kafka Consumer Group Design

Yahan ek critical architectural detail samajhna zaroori hai.

Kafka same consumer group ke consumers ke beech messages distribute karta hai.

Agar App-1, App-2 aur App-3 same consumer group use karte hain, toh har event normally sirf ek consumer instance process karega, sabhi instances nahi.

Lekin local Caffeine invalidation ke liye har application instance ko event receive karna chahiye.

Isliye broadcast-style invalidation ke liye har application instance ko independent consumer group dena hoga, ya another broadcast/pub-sub mechanism use karna hoga.

Example:

```yaml
app:
  instance:
    consumer-group: product-cache-${INSTANCE_ID}
```

Har instance ka `INSTANCE_ID` unique hona chahiye.

Example:

```text
App-1 -> product-cache-app-1
App-2 -> product-cache-app-2
App-3 -> product-cache-app-3
```

Ab har consumer group independently event receive kar sakta hai.

**Production warning:** Dynamic replicas, consumer-group lifecycle, topic retention aur offset management ko carefully design karo. Large fleets mein har instance ke liye separate group operational overhead create kar sakta hai.

Alternative options:

- Redis Pub/Sub.
- Dedicated invalidation messaging service.
- Shared cache with short-lived L1.
- Other broadcast-capable messaging architecture.

Redis Pub/Sub aur Kafka ki delivery guarantees same nahi hoti. Redis Pub/Sub disconnected subscriber ke liye messages persist nahi karta; Kafka retained events aur offsets provide karta hai.

---

## 13. Important: Redis Invalidation and Kafka Ordering

Ek aur subtle problem hai.

Suppose product update hota hai:

```text
Database Update
      |
      v
Kafka Event Publish
      |
      v
Redis Invalidate
```

Agar event publish aur Redis invalidation independent operations hain, toh failures aur ordering issues aa sakte hain.

Better sequence ko clearly define karo.

A common approach:

1. Database transaction mein product update karo.
2. Same transaction mein outbox event insert karo.
3. Transaction commit hone do.
4. Outbox publisher event Kafka mein publish kare.
5. Consumers local Caffeine entries invalidate karein.
6. Redis invalidation ko reliable workflow ke through execute karo.

Redis invalidation ko event consumer mein execute kar sakte hain, lekin event retries aur idempotency ensure karni hogi.

### Transactional Outbox Architecture

```text
             Database Transaction
                      |
             +--------+--------+
             |                 |
             v                 v
        Product Table      Outbox Table
             |                 |
             +--------+--------+
                      |
                      v
                  DB Commit
                      |
                      v
               Outbox Publisher
                      |
                      v
                    Kafka
                      |
             +--------+--------+
             |                 |
             v                 v
        App-1 Consumer     App-2 Consumer
             |                 |
             v                 v
       Caffeine Invalidate Caffeine Invalidate
```

Redis invalidation ko bhi reliably coordinate karne ke liye consumer workflow mein include karo.

**Important:** Outbox at-least-once publishing scenarios mein duplicate events possible hain. Consumers idempotent hone chahiye.

---

## 14. Cache Consistency Models

Distributed cache architecture design karte waqt consistency model samajhna important hai.

### 14.1 Strong Consistency

Strong consistency ka objective hai ki update ke baad readers ko latest committed value mile.

Local Caffeine caches aur asynchronous Kafka invalidation ke combination mein strict strong consistency automatically guarantee nahi hoti.

Agar business operation ko latest value hi chahiye, toh authoritative database read ya stronger coordination strategy use karni pad sakti hai.

### 14.2 Eventual Consistency

Eventual consistency mein update ke baad caches ko synchronize hone mein time lag sakta hai.

Example:

```text
Time T1:
Database = 1500
App-1 Cache = 1500
App-2 Cache = 1000

Time T2:
Invalidation Event Delivered

App-1 Cache = Empty
App-2 Cache = Empty
```

Next read par updated value load ho sakti hai.

### 14.3 TTL-Based Consistency

TTL old data ko bounded time ke baad expire karne mein help karta hai.

Lekin TTL alone strong consistency provide nahi karta.

### Comparison

| Strategy | Consistency Behavior |
|---|---|
| Async Kafka invalidation | Eventual consistency |
| Short TTL | Bounded cache lifetime |
| Database read for critical operations | Latest committed source read, subject to DB isolation |
| Version-based validation | Detects older cached versions |
| Shared Redis cache | Shared data, but update consistency still needs design |

---

## 15. Version-Based Cache Invalidation

Cache invalidation mein ek problem duplicate ya out-of-order events ki ho sakti hai.

Example:

```text
Event 1: Product Version 2
Event 2: Product Version 3
```

Agar events out of order process ho gaye, toh older event newer data ko overwrite kar sakta hai.

Version field is problem ko detect karne mein help karti hai.

### Example

Database:

```text
Product ID = 101
Version = 3
Price = 1500
```

Cache:

```text
Product ID = 101
Version = 2
Price = 1200
```

Application compare kar sakti hai:

```java
if (cachedProduct.version() < latestVersion) {
    localCache.invalidate(productId);
}
```

### Version-Based Strategy

- Database row mein version maintain karo.
- Update ke time version increment karo.
- Event mein new version publish karo.
- Consumer older event ko ignore kar sakta hai.
- Cache population ke time version validate karo.

### Important

Versioning stale writes detect karne mein help karti hai, lekin complete distributed consistency solution nahi hai.

Concurrent read/write races, event delivery aur cache population ordering ko separately handle karna hoga.

---

## 16. Cache Invalidation Race Condition

Ek subtle race condition samjho.

```text
Request A:
Cache MISS
   |
   v
Database Read (Old Value)
```

Meanwhile:

```text
Request B:
Database Update
   |
   v
Cache Invalidation
```

Ab Request A ka old database result late return karta hai aur cache mein populate ho jata hai.

```text
Request A:
Old Value
   |
   v
Cache PUT
```

Result: Invalidation ke baad bhi stale data cache mein aa sakta hai.

### Timeline

```text
T1: Request A starts database read
T2: Request B updates database
T3: Request B invalidates cache
T4: Request A receives old database result
T5: Request A writes old result into cache
```

### Possible Solutions

- Version validation.
- Write-through coordination.
- Cache population ordering controls.
- Short TTL.
- Critical reads ke liye database bypass.
- More sophisticated per-key synchronization.

**Important:** Sirf cache invalidate karna har concurrency race ko solve nahi karta.

---

## 17. Failure Handling in L1 + L2 Architecture

Production mein Redis ya Kafka temporarily unavailable ho sakte hain.

Humein decide karna hoga ki application ka behavior kya hoga.

### Scenario 1 – Redis Unavailable

```text
Request
   |
   v
Caffeine MISS
   |
   v
Redis UNAVAILABLE
   |
   v
Database
```

Possible strategy:

- Redis failure ko detect karo.
- Controlled database fallback karo.
- Database connection pool protection use karo.
- Redis recovery ke baad normal path resume karo.

Lekin database par sudden load badhne ka risk hai.

### Scenario 2 – Kafka Unavailable

```text
Product Update
      |
      v
Database Commit
      |
      v
Event Publish FAILURE
```

Agar event only in-memory publish attempt par dependent tha, toh invalidation lost ho sakti hai.

Transactional outbox is risk ko reduce kar sakta hai.

### Scenario 3 – Local Cache Invalidation Failure

Caffeine ka local `invalidate()` normally local operation hai. Lekin application-level event processing fail ho sakti hai.

Consumer retries aur idempotent processing design karo.

### Failure Matrix

| Failure | Risk | Mitigation |
|---|---|---|
| Caffeine miss | Redis/DB lookup | L2 fallback |
| Redis unavailable | Database load increase | Fallback + DB protection |
| Kafka unavailable | Stale L1 entries | Outbox and retry |
| Consumer failure | Invalidation delayed | Retry and monitoring |
| Duplicate event | Repeated invalidation | Idempotent consumer |
| Out-of-order event | Stale overwrite | Version checking |
| App restart | Cold local cache | Controlled warm-up |
| Redis data expired | Database fallback | TTL and load protection |

---

## 18. Production Architecture – Caffeine + Redis + Kafka + PostgreSQL

Ab complete architecture ko combine karte hain.

```text
                       Client
                         |
                         v
                   Load Balancer
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
           App-1       App-2       App-3
             |           |           |
             v           v           v
          Caffeine    Caffeine    Caffeine
             |           |           |
             +-----------+-----------+
                         |
                         v
                       Redis
                         |
                         v
                     PostgreSQL


       Product Update / Write Flow
       ---------------------------

                Application
                     |
                     v
                PostgreSQL
                     |
             +-------+-------+
             |               |
             v               v
        Product Table    Outbox Table
                             |
                             v
                      Outbox Publisher
                             |
                             v
                           Kafka
                             |
                 +-----------+-----------+
                 |           |           |
                 v           v           v
               App-1       App-2       App-3
                 |           |           |
                 v           v           v
              Invalidate  Invalidate  Invalidate
               Caffeine    Caffeine    Caffeine
```

### Responsibilities

| Component | Responsibility |
|---|---|
| PostgreSQL | Source of truth |
| Redis | Shared L2 cache |
| Caffeine | Local L1 cache |
| Kafka | Invalidation event distribution |
| Outbox | Reliable event publishing |
| Spring Boot | Business logic and orchestration |
| Load Balancer | Traffic distribution |

### Architecture Benefits

- Local cache se low-latency reads.
- Redis se shared cache.
- Kafka se invalidation propagation.
- Outbox se reliable event publication.
- PostgreSQL as source of truth.

### Architecture Costs

- More infrastructure.
- More operational complexity.
- Eventual consistency window.
- More monitoring requirements.
- Failure recovery complexity.
- Duplicate and out-of-order event handling.

---

## 19. Monitoring Distributed Cache

Is architecture mein monitoring multiple layers par honi chahiye.

### Caffeine Metrics

- Hit count.
- Miss count.
- Eviction count.
- Cache size.
- Load failure.
- Load latency.

### Redis Metrics

- Memory usage.
- Key count.
- Hit/miss statistics.
- Command latency.
- Connection count.
- Eviction behavior.
- Availability.

### Kafka Metrics

- Consumer lag.
- Processing failures.
- Retry count.
- Event throughput.
- Dead-letter events.
- Consumer availability.

### Database Metrics

- Query latency.
- Connection pool usage.
- CPU utilization.
- Transaction failures.
- Slow queries.

### Application Metrics

- API P95/P99 latency.
- Error rate.
- Throughput.
- JVM heap.
- GC pauses.

### Monitoring Principle

Agar Caffeine hit rate high hai lekin Kafka consumer lag increase ho raha hai, toh local caches stale reh sakti hain.

Isliye distributed cache monitoring mein cache metrics ke saath event pipeline metrics bhi monitor karna zaroori hai.

---

## 20. Common Distributed Caching Mistakes

| Mistake | Problem | Better Approach |
|---|---|---|
| Assuming Caffeine is shared | Each instance has independent cache | Explicit synchronization |
| Using Redis without TTL | Unwanted long retention | Suitable TTL/invalidation |
| Same Kafka group for broadcast | Events distributed, not broadcast | Independent groups or broadcast mechanism |
| Publishing only after DB save without reliability | Lost invalidation event | Transactional outbox |
| Ignoring duplicate events | Repeated or incorrect processing | Idempotency |
| Ignoring event ordering | Old event can affect newer state | Versioning |
| Assuming TTL guarantees consistency | Stale window remains | Explicit consistency strategy |
| Adding L1 without measurement | More complexity without benefit | Benchmark first |
| Ignoring Redis failure | Database overload | Fallback and bulkhead |
| Caching large objects | Memory pressure | Lightweight DTOs |

---

## 21. Practical Lab – Distributed Caching

### Lab 1 – Local Caffeine Cache

Goal: Verify local cache behavior.

1. Spring Boot application start karo.
2. Caffeine cache configure karo.
3. Same product multiple times request karo.
4. Hit/miss statistics inspect karo.

### Lab 2 – Redis L2 Cache

Goal: Caffeine miss ke baad Redis lookup implement karna.

1. Redis start karo.
2. `StringRedisTemplate` configure karo.
3. Product response serialize karo.
4. Redis mein value store karo.
5. Application restart karke Redis hit verify karo.

### Lab 3 – Two Application Instances

Goal: Independent local cache behavior observe karna.

1. Same Spring Boot application ke two instances run karo.
2. Dono mein same product load karo.
3. Database product update karo.
4. Ek instance ka cache invalidate karo.
5. Second instance par stale data observe karo.

### Lab 4 – Kafka Invalidation

Goal: Multiple local caches invalidate karna.

1. Kafka topic create karo.
2. Invalidation event define karo.
3. Event publisher implement karo.
4. Each instance ke liye broadcast-compatible consumer group configure karo.
5. Product update karo.
6. Dono instances par local cache invalidation verify karo.

### Lab 5 – Duplicate Event

Goal: Idempotency verify karna.

1. Same invalidation event multiple times publish karo.
2. Consumer process karne do.
3. Verify karo ki repeated invalidation safe hai.
4. Event processing logs inspect karo.

### Lab 6 – Out-of-Order Events

Goal: Version checking verify karna.

1. Product version 2 ka event publish karo.
2. Product version 3 ka event publish karo.
3. Event processing order control karke reverse scenario test karo.
4. Older version event ko ignore karne ka behavior implement karo.

### Lab 7 – Redis Failure

Goal: L2 failure handling test karna.

1. Application aur Caffeine start karo.
2. Redis stop karo.
3. Cache miss request bhejo.
4. Database fallback verify karo.
5. Database load aur response latency monitor karo.

---

## 22. Interview Questions

### Q1. What is the difference between local and distributed caching?

Local caching stores data within the application process, whereas distributed caching stores data in a separate service accessible by multiple application instances.

### Q2. Why is Caffeine not shared between application instances?

Because each Caffeine cache belongs to its own JVM process and maintains independent in-memory state.

### Q3. What is L1 and L2 caching?

L1 is the closest, typically local cache. L2 is a second-level cache, commonly shared across application instances.

### Q4. Why combine Caffeine and Redis?

Caffeine provides very fast local reads, while Redis provides shared cache storage.

### Q5. What is the biggest challenge with L1 + L2 caching?

Maintaining consistency between local caches and shared cache.

### Q6. How do you invalidate Caffeine caches across multiple instances?

Use a broadcast-capable invalidation mechanism such as Kafka with independently receiving consumer groups, or a suitable pub/sub mechanism.

### Q7. Why should every application instance not use the same Kafka consumer group for broadcast invalidation?

Because Kafka distributes partitions and records among consumers within the same group. It does not deliver every record to every consumer in that group.

### Q8. What is eventual consistency?

A model where replicas or caches may temporarily differ but are expected to converge after updates propagate.

### Q9. What is the Transactional Outbox Pattern?

It stores the business update and event record in the same database transaction, enabling reliable asynchronous event publishing.

### Q10. Does Redis guarantee strong consistency for the entire application?

No. Shared storage does not automatically solve application-level update ordering, stale L1 entries or concurrent writes.

### Q11. What is cache coherence?

It is the mechanism or property of maintaining compatible cached copies across different cache locations.

### Q12. What happens when Redis is unavailable?

The application needs an explicit failure policy, such as controlled database fallback, request failure or serving permitted local data.

### Q13. How do you handle duplicate invalidation events?

Make consumers idempotent and use versions or event identifiers where required.

### Q14. Why is version-based invalidation useful?

It helps detect stale cached values and out-of-order updates.

### Q15. When should you avoid Caffeine + Redis?

When a simple shared cache is sufficient, the local cache benefit is negligible or the consistency and operational complexity outweigh the performance improvement.

---

## 23. Chapter 21 – Practical Checklist

### Fundamentals

- [ ] Understand local caching.
- [ ] Understand distributed caching.
- [ ] Compare Caffeine and Redis.
- [ ] Understand L1 and L2 architecture.
- [ ] Understand Cache-Aside flow.

### Implementation

- [ ] Configure Caffeine L1.
- [ ] Configure Redis L2.
- [ ] Implement L1 lookup.
- [ ] Implement L2 lookup.
- [ ] Implement database fallback.
- [ ] Implement cache population.
- [ ] Implement invalidation.

### Kafka

- [ ] Define invalidation event.
- [ ] Publish event.
- [ ] Configure broadcast-compatible consumption.
- [ ] Understand consumer groups.
- [ ] Implement idempotent consumer.
- [ ] Handle duplicate events.
- [ ] Handle event ordering.
- [ ] Understand transactional outbox.

### Consistency

- [ ] Understand eventual consistency.
- [ ] Understand stale cache behavior.
- [ ] Implement version-based validation.
- [ ] Understand invalidation race conditions.
- [ ] Define critical-read behavior.

### Production

- [ ] Monitor Caffeine.
- [ ] Monitor Redis.
- [ ] Monitor Kafka consumer lag.
- [ ] Monitor database.
- [ ] Handle Redis failure.
- [ ] Handle Kafka failure.
- [ ] Test multiple instances.
- [ ] Test application restart.

---

## 24. References

1. [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
2. [Caffeine Population](https://github.com/ben-manes/caffeine/wiki/Population)
3. [Caffeine Eviction](https://github.com/ben-manes/caffeine/wiki/Eviction)
4. [Spring Data Redis Documentation](https://docs.spring.io/spring-data/redis/reference/)
5. [Redis Documentation](https://redis.io/docs/latest/)
6. [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
7. [Spring for Apache Kafka](https://docs.spring.io/spring-kafka/reference/)
8. [Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)

---

## 25. Next Chapter

# Chapter 22 – Testing Caffeine Cache

Next chapter mein hum Caffeine cache ki proper testing seekhenge:

- Unit Testing.
- Integration Testing.
- Testing Cache Hits and Misses.
- Testing Expiration.
- Testing Eviction.
- Testing Loading.
- Testing Concurrent Access.
- Testing Refresh.
- Testing Spring Cache Annotations.
- Testing Redis Integration.
- Testcontainers.
- Deterministic Cache Testing.
- Production-Oriented Test Scenarios.
