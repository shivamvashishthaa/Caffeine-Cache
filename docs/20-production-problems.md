# Chapter 20 – Caffeine Cache Production Problems and Failure Scenarios

## 1. Introduction

Development environment mein caching generally simple lagti hai:

```text
Request
   |
   v
Cache Lookup
   |
   +---- HIT ----> Return Data
   |
   +---- MISS ---> Database
                       |
                       v
                  Cache Store
                       |
                       v
                   Return Data
```

Lekin production mein multiple problems aa sakti hain:

- Bahut saari requests same time par cache miss kar dein.
- Database temporarily unavailable ho jaye.
- Cache mein stale data serve hone lage.
- Application restart ke baad cache empty ho jaye.
- Multiple application instances ke caches inconsistent ho jayein.
- Expiration ke baad ek saath bahut saari entries reload hon.
- Cache ke karan memory pressure increase ho jaye.

Is chapter mein hum in problems ko identify aur solve karna seekhenge.

---

# 2. Cache Stampede

## 2.1 What Is Cache Stampede?

Cache stampede tab hota hai jab ek popular cache entry expire ya invalidate ho jaati hai aur bahut saari requests simultaneously us data ko load karne ki koshish karti hain.

Example:

```text
Product ID = 101

Cache Entry Expires
       |
       v
  Cache MISS
       |
       +------ Request 1 ----> Database
       |
       +------ Request 2 ----> Database
       |
       +------ Request 3 ----> Database
       |
       +------ Request 4 ----> Database
       |
       +------ Request 5 ----> Database
```

Is situation mein database par unnecessary load aa sakta hai.

### Example Scenario

Suppose:

```text
Concurrent Requests = 1000
Same Cache Key       = Product 101
Cache Status         = Expired
Database Query Time  = 500 ms
```

Agar application cache loading ko coordinate nahi karti, toh same key ke liye multiple database queries execute ho sakti hain.

Result:

- Database CPU increase.
- Connection pool pressure.
- Response latency increase.
- Other API requests slow.
- Database overload ka risk.

## 2.2 How Caffeine Helps

Caffeine ka atomic loading mechanism same cache instance mein same key ke concurrent loads ko coordinate kar sakta hai.

Example:

```java
Product product = cache.get(101L, id -> {

    return productRepository.findById(id)
            .orElseThrow();

});
```

Same cache instance par same key ke concurrent requests ke liye mapping function ko coordinate kiya jaata hai.

Conceptually:

```text
             1000 Requests
                   |
                   v
             Caffeine Cache
                   |
                   v
             Cache MISS
                   |
                   v
          Same-Key Load Coordination
                   |
                   v
             One Load Operation
                   |
                   v
                Database
                   |
                   v
             Cache Population
                   |
                   v
             Waiting Requests
```

**Important:** Ye coordination ek cache instance/JVM ke andar hoti hai. Multiple application instances ke beech distributed coordination automatically provide nahi hoti.

## 2.3 Spring Cache Example

```java
@Service
public class ProductService {

    private final ProductRepository repository;

    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }

    @Cacheable(
        cacheNames = "products",
        key = "#productId",
        sync = true
    )
    public ProductResponse getProduct(Long productId) {

        return repository.findById(productId)
                .map(ProductResponse::from)
                .orElseThrow();
    }
}
```

`sync = true` Spring Cache ke supported provider ke through same-key concurrent loading synchronize karne ke liye use hota hai.

Provider support aur limitations verify karna zaroori hai. Caffeine integration mein is pattern ka use kiya ja sakta hai.

## 2.4 Production Solutions

| Solution | Purpose |
|---|---|
| Atomic loading | Same-key loads coordinate karna |
| Refresh ahead | Expiration se pehle data refresh karna |
| TTL jitter | Entries ki expiration spread karna |
| Request coalescing | Same-key requests combine karna |
| Distributed coordination | Multiple JVMs ke loads coordinate karna |

---

# 3. Cache Penetration

## 3.1 What Is Cache Penetration?

Cache penetration tab hota hai jab repeatedly aisi key request hoti hai jo database mein exist hi nahi karti.

Example:

```text
Request Product ID = 999999
       |
       v
Cache Lookup
       |
       v
Cache MISS
       |
       v
Database Lookup
       |
       v
Product Not Found
       |
       v
Response Not Found
```

Agar same nonexistent key repeatedly request hoti rahe, toh har request database tak ja sakti hai.

### Example

```text
Request 1 -> Product 999999 -> Database
Request 2 -> Product 999999 -> Database
Request 3 -> Product 999999 -> Database
Request 4 -> Product 999999 -> Database
```

Ye database load increase kar sakta hai.

## 3.2 Why Does It Happen?

Common reasons:

- Invalid product IDs.
- Random ID generation.
- Malicious repeated requests.
- Missing records.
- Negative results cache nahi karna.

## 3.3 Solution 1 – Negative Caching

Negative caching ka matlab hai nonexistent result ko bhi limited time ke liye cache karna.

Caffeine `null` values cache nahi karta.

Isliye `Optional` use kar sakte hain.

```java
Cache<Long, Optional<Product>> productCache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfterWrite(Duration.ofMinutes(2))
                .build();
```

Loading:

```java
public Optional<Product> getProduct(Long id) {

    return productCache.get(id, productId ->
            repository.findById(productId)
    );
}
```

Ab `Optional.empty()` bhi non-null cache value hai.

Iska matlab missing product ka result bhi configured expiration tak cache ho sakta hai.

### Important Consideration

Agar product baad mein create ho jata hai, toh negative cache entry invalidate karni hogi.

```java
productCache.invalidate(productId);
```

Otherwise application temporarily incorrect `Not Found` result serve kar sakti hai.

## 3.4 Solution 2 – Input Validation

Invalid identifiers ko database tak bhejne se pehle validate karo.

Example:

```java
public ProductResponse getProduct(Long id) {

    if (id == null || id <= 0) {
        throw new IllegalArgumentException(
                "Invalid product ID"
        );
    }

    // Cache/database lookup
}
```

## 3.5 Solution 3 – Rate Limiting

Repeated suspicious requests ko limit karo.

Rate limiting API Gateway ya application layer par implement ki ja sakti hai.

---

# 4. Cache Avalanche

## 4.1 What Is Cache Avalanche?

Cache avalanche tab hota hai jab bahut saari cache entries approximately same time par expire ho jaati hain.

Example:

```text
100,000 Cache Entries
          |
          v
 Same Expiration Time
          |
          v
 Entries Expire Together
          |
          v
 Large Number of Cache Misses
          |
          v
 Database Load Spike
```

### Example Scenario

```text
Cache Entries       = 100,000
Expiration Policy   = 10 Minutes
Entries Created     = Nearly Same Time
```

Agar bahut saari entries ek hi time window mein expire hoti hain, toh database par sudden load aa sakta hai.

## 4.2 Solution – TTL Jitter

TTL jitter ka matlab hai expiration time mein small randomness add karna.

Instead of:

```java
.expireAfterWrite(Duration.ofMinutes(10))
```

Different entries ko slightly different TTL assign kar sakte hain.

Example:

```java
Expiry<Long, Product> expiry =
        new Expiry<>() {

    @Override
    public long expireAfterCreate(
            Long key,
            Product value,
            long currentTime
    ) {

        long jitterSeconds =
                ThreadLocalRandom.current()
                        .nextLong(0, 121);

        return Duration.ofSeconds(
                600 + jitterSeconds
        ).toNanos();
    }

    @Override
    public long expireAfterUpdate(
            Long key,
            Product value,
            long currentTime,
            long currentDuration
    ) {
        return currentDuration;
    }

    @Override
    public long expireAfterRead(
            Long key,
            Product value,
            long currentTime,
            long currentDuration
    ) {
        return currentDuration;
    }
};
```

Builder:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfter(expiry)
                .build();
```

### Explanation

```text
Base TTL = 600 seconds

Entry A = 600 seconds
Entry B = 650 seconds
Entry C = 710 seconds
Entry D = 620 seconds
```

Ab saari entries ek hi time par expire nahi hongi.

**Important:** TTL jitter expiration ko spread karta hai, lekin database load ko completely eliminate nahi karta. Popular keys ke liye refresh aur load coordination bhi important hain.

---

# 5. Stale Cache Data

## 5.1 What Is Stale Data?

Stale data ka matlab hai cache mein stored data database ke latest data se different hai.

Example:

```text
Database:
Product Price = 1000

Cache:
Product Price = 1000
```

Ab database mein price update hota hai:

```text
Database:
Product Price = 1500

Cache:
Product Price = 1000
```

Application old price serve kar rahi hai.

Ye stale cache data hai.

## 5.2 Why Does It Happen?

- Database update ke baad cache invalidate nahi hui.
- TTL bahut long hai.
- Cache update operation fail ho gaya.
- Multiple application instances ke caches synchronize nahi hue.
- Event delivery fail ho gayi.

## 5.3 Solution 1 – Cache Invalidation

Database update ke baad cache entry invalidate karo.

```java
@Transactional
public Product updateProduct(
        Long productId,
        UpdateProductRequest request
) {

    Product product = repository.findById(productId)
            .orElseThrow();

    product.setPrice(request.price());

    Product updated = repository.save(product);

    productCache.invalidate(productId);

    return updated;
}
```

**Important transaction nuance:** Is simple example mein cache invalidation database transaction commit se pehle ho sakti hai. Agar transaction rollback ho jaye, toh cache/database behavior inconsistent ho sakta hai.

Production mein after-commit invalidation ya reliable event/outbox pattern consider karo.

## 5.4 Solution 2 – Cache Update

Alternative approach:

```java
Product updated = repository.save(product);

productCache.put(
        updated.getId(),
        updated
);
```

Is approach mein updated data directly cache mein put hota hai.

Lekin transaction commit, concurrent requests aur failure ordering ko carefully handle karna hoga.

## 5.5 Solution 3 – TTL

```java
Caffeine.newBuilder()
        .expireAfterWrite(Duration.ofMinutes(5))
        .build();
```

TTL stale data ki maximum retention window ko bound karne mein help karta hai, assuming successful reads and no unusual update path.

Lekin TTL strong consistency guarantee nahi deta.

---

# 6. Cache Invalidation Failure

## 6.1 Problem

Suppose database update successful ho gaya, lekin cache invalidation fail ho gayi.

```text
Update Request
      |
      v
Database Update SUCCESS
      |
      v
Cache Invalidation FAILURE
      |
      v
Old Cache Value Remains
```

Result: application stale data serve kar sakti hai.

## 6.2 Multiple Instance Problem

Suppose application ke 3 instances hain:

```text
          Load Balancer
                |
       +--------+--------+
       |        |        |
       v        v        v
     App 1    App 2    App 3
       |        |        |
       v        v        v
    Cache 1  Cache 2  Cache 3
```

App 1 par product update hua.

Agar sirf App 1 ka cache invalidate hua:

```text
App 1 Cache -> Updated
App 2 Cache -> Stale
App 3 Cache -> Stale
```

Ye local cache architecture ki fundamental limitation hai.

## 6.3 Solution – Event-Based Invalidation

Database update ke baad event publish karo.

```text
Product Update
      |
      v
Database Commit
      |
      v
ProductUpdated Event
      |
      v
     Kafka
      |
      +----------+----------+
      |          |          |
      v          v          v
   App 1      App 2      App 3
      |          |          |
      v          v          v
 Invalidate  Invalidate  Invalidate
```

Example event:

```json
{
  "eventType": "PRODUCT_UPDATED",
  "productId": 101,
  "version": 2
}
```

Consumer:

```java
@KafkaListener(
        topics = "product-events",
        groupId = "product-cache-invalidation"
)
public void handleProductUpdated(
        ProductUpdatedEvent event
) {

    productCache.invalidate(event.productId());
}
```

**Important:** Ye simplified example hai. Production mein event serialization, schema evolution, retries, dead-letter handling, idempotency aur consumer error handling implement karna hoga.

---

# 7. Database and Cache Dual-Write Problem

## 7.1 What Is Dual Write?

Dual write ka matlab hai ek business operation ke liye do independent systems mein writes karna.

Example:

```java
repository.save(product);

productCache.put(product.getId(), product);
```

Database aur cache do independent operations hain.

Possible failures:

| Database | Cache | Result |
|---|---|---|
| Success | Success | Both updated |
| Success | Failure | Cache stale |
| Failure | Success | Cache may contain uncommitted data |
| Failure | Failure | Neither updated |

Isliye simple sequential writes strong consistency guarantee nahi dete.

## 7.2 Better Approach – Database First + Invalidation

Common approach:

1. Database transaction perform karo.
2. Transaction commit hone do.
3. Cache invalidate karo.
4. Agar distributed invalidation required hai, reliable event publish karo.

## 7.3 Transactional Outbox Pattern

Transactional Outbox dual-write reliability improve karne ke liye use hota hai.

```text
             Database Transaction
                     |
          +----------+----------+
          |                     |
          v                     v
      Product Table         Outbox Table
          |                     |
          +----------+----------+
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
                     v
           Cache Invalidation
```

Product update aur outbox event ek hi database transaction mein persist hote hain.

Publisher later event Kafka mein publish karta hai.

### Benefits

- Event loss ka risk reduce hota hai.
- Database update aur event record atomic transaction mein store hote hain.
- Failed publishing retry ho sakti hai.

### Limitations

- Outbox polling/CDC infrastructure required.
- Duplicate event delivery possible.
- Consumer idempotency required.
- Eventual consistency remain karti hai.

**Important:** Transactional outbox event publishing ko reliable banata hai, instantly strong consistency provide nahi karta.

---

# 8. Cold Cache Problem

## 8.1 What Is Cold Cache?

Jab application start hoti hai, Caffeine ka in-memory cache initially empty hota hai.

Is situation ko cold cache kehte hain.

Example:

```text
Application Restart
        |
        v
Caffeine Cache Empty
        |
        v
Incoming Requests
        |
        v
Cache Misses
        |
        v
Database Queries
```

## 8.2 Why Is It a Problem?

Application restart ke baad:

- Cache hit rate initially low hota hai.
- Database traffic increase hota hai.
- API latency temporarily increase ho sakti hai.
- Large workloads database par sudden pressure create kar sakte hain.

## 8.3 Solution 1 – Cache Warming

Application startup par selected frequently accessed data load kar sakte hain.

Example:

```java
@Component
public class ProductCacheWarmer {

    private final ProductRepository repository;

    private final Cache<Long, ProductSummary> cache;

    public ProductCacheWarmer(
            ProductRepository repository,
            Cache<Long, ProductSummary> cache
    ) {
        this.repository = repository;
        this.cache = cache;
    }

    @EventListener(ApplicationReadyEvent.class)
    public void warmCache() {

        repository.findTop100PopularProducts()
                .forEach(product ->
                        cache.put(product.id(), product)
                );
    }
}
```

### Important Considerations

- Sirf frequently accessed data preload karo.
- Large dataset ko blindly load mat karo.
- Startup time monitor karo.
- Database load ko control karo.
- Warm-up failure ko application startup policy ke according handle karo.

## 8.4 Solution 2 – Gradual Warm-Up

Instead of loading everything at once:

```text
Application Starts
       |
       v
Load Critical Data
       |
       v
Start Serving Traffic
       |
       v
Gradually Warm Remaining Cache
```

Ye startup load ko control karne mein help kar sakta hai.

---

# 9. Database Overload Due to Cache Failure

## 9.1 Scenario

Normally cache database traffic reduce kar rahi thi.

Lekin cache configuration issue ya sudden mass expiration ke baad miss rate increase ho gaya.

```text
Normal:
1000 Requests
800 Cache Hits
200 Cache Misses

Database Loads = Approximately 200
```

Ab cache issue:

```text
1000 Requests
100 Cache Hits
900 Cache Misses

Database Loads = Approximately 900
```

Database par load significantly increase ho sakta hai.

Note: Ye simplified illustration hai. Actual database query count loading strategy, concurrency, batch operations aur request behavior par depend karta hai.

## 9.2 Solutions

### A. Database Connection Pool Control

HikariCP jaise connection pool ka capacity control karo.

### B. Request Timeout

Database queries aur downstream operations ke liye sensible timeout configure karo.

### C. Bulkhead

Critical resources ko isolate karo, taaki ek workload poore application ko exhaust na kar de.

### D. Rate Limiting

Sudden traffic spikes control karo.

### E. Circuit Breaker

Dependency failures ke time repeated failing calls ko temporarily stop karne mein help karta hai.

**Important:** Circuit breaker cache replacement nahi hai. Ye database protection aur failure handling ka complementary mechanism hai.

---

# 10. Cache and Application Restart

Caffeine local in-memory cache hai.

Isliye application restart ke baad cache contents automatically persist nahi hote.

```text
Before Restart:

App 1
  |
  v
Caffeine Cache
  |
  v
1000 Entries


After Restart:

App 1
  |
  v
Caffeine Cache
  |
  v
Empty Cache
```

### Caffeine vs Redis

| Feature | Caffeine | Redis |
|---|---|---|
| Storage | JVM memory | Separate server memory |
| Restart persistence | No by default | Configuration-dependent |
| Shared across instances | No | Yes |
| Network call | No | Yes |
| Local access latency | Very low | Network dependent |
| Cross-instance consistency | Application-managed | Shared data, but consistency still needs design |

Redis ko use karne ka matlab ye nahi ki consistency automatically solve ho jaati hai. Data updates, invalidation, TTL aur concurrent writes ka design phir bhi zaroori hai.

---

# 11. Cache Refresh Failure

## 11.1 Scenario

Caffeine mein refresh configured hai:

```java
LoadingCache<Long, Product> cache =
        Caffeine.newBuilder()
                .refreshAfterWrite(Duration.ofMinutes(5))
                .build(this::loadProduct);
```

Ab refresh attempt fail ho jaati hai.

Important behavior:

- Refresh eligibility access ke through trigger hoti hai.
- Refresh background mein execute ho sakti hai, depending on loading implementation.
- Refresh in progress hone par existing value serve ho sakti hai.
- Failed refresh generally old value retain karti hai.
- Future access par refresh dobara eligible ho sakti hai.

## 11.2 Production Considerations

- Refresh failures monitor karo.
- Database timeout configure karo.
- Loader exceptions log karo.
- Old data kitni der tak acceptable hai, define karo.
- Expiration policy ke saath behavior evaluate karo.

**Important:** `refreshAfterWrite()` periodic scheduler nahi hai. Agar key access hi nahi hoti, toh refresh automatically scheduled interval par execute nahi hoti.

---

# 12. Multiple Instance Cache Inconsistency

## 12.1 Architecture

```text
                Load Balancer
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       App-1        App-2       App-3
          |           |           |
          v           v           v
       Cache-1      Cache-2     Cache-3
          |           |           |
          +-----------+-----------+
                      |
                      v
                  Database
```

Har application instance ka apna independent Caffeine cache hai.

### Problem

App-1 product update karta hai.

App-2 aur App-3 ke local caches old data serve kar sakte hain.

## 12.2 Solutions

| Strategy | Explanation |
|---|---|
| Event-based invalidation | Kafka events se local caches invalidate |
| Short TTL | Stale window limit karna |
| Version-based validation | Data version compare karna |
| Shared Redis cache | Shared cache storage |
| Cache bypass | Sensitive/critical operations mein direct DB read |

### Choosing a Strategy

Agar data:

- Frequently read hota hai.
- Relatively less frequently update hota hai.
- Small local cache latency benefit deta hai.

Toh Caffeine useful hai.

Agar data:

- Multiple instances ke beech shared hona chahiye.
- Centralized cache state demand karta hai.
- Larger dataset hai.

Toh Redis jaise distributed cache ko evaluate karo.

Hybrid architecture mein Caffeine L1 aur Redis L2 cache bhi use kar sakte hain.

---

# 13. L1 + L2 Cache Architecture

Production systems mein local aur distributed cache combine ki ja sakti hain.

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
                           Populate Redis
                                 |
                                 v
                           Populate Caffeine
```

### Responsibilities

| Layer | Responsibility |
|---|---|
| Caffeine | Fast local access |
| Redis | Shared cache across instances |
| Database | Source of truth |

### Important Challenges

- L1 invalidation.
- L2 invalidation.
- Cache stampede.
- TTL synchronization.
- Version management.
- Partial failure.
- Cache population ordering.

Hybrid cache architecture performance improve kar sakti hai, lekin consistency complexity bhi increase karti hai.

---

# 14. Production Failure Matrix

| Problem | Root Cause | Primary Mitigation |
|---|---|---|
| Cache Stampede | Same-key concurrent misses | Atomic loading / request coalescing |
| Cache Penetration | Repeated nonexistent keys | Negative caching / validation |
| Cache Avalanche | Many entries expire together | TTL jitter / controlled refresh |
| Stale Data | Failed or delayed invalidation | Reliable invalidation |
| Dual Write | DB and cache updates independent | After-commit strategy / outbox |
| Cold Cache | Restart or new instance | Controlled warm-up |
| Database Overload | Cache misses increase | DB protection and traffic controls |
| Refresh Failure | Loader/dependency failure | Retry strategy and monitoring |
| Multi-Instance Inconsistency | Independent local caches | Event-based invalidation |
| Memory Pressure | Oversized cache values | Capacity planning and profiling |

---

# 15. Production Observability for Cache Failures

Cache failure troubleshoot karne ke liye sirf hit rate monitor karna sufficient nahi hai.

Important metrics:

| Metric | What It Helps Identify |
|---|---|
| Cache hit rate | Cache effectiveness |
| Cache miss rate | Database fallback frequency |
| Cache eviction count | Capacity pressure |
| Cache size | Current entry population |
| Load success count | Successful loads |
| Load failure count | Loading problems |
| Load duration | Database/loading latency |
| Database query latency | Backend impact |
| Hikari active connections | Connection pool pressure |
| JVM heap usage | Memory pressure |
| GC pause time | Garbage collection impact |
| API latency | User-facing impact |

### Example Incident

Suppose production mein API latency increase ho gayi.

Observations:

```text
Cache Hit Rate      = 90% -> 20%
Database Latency    = 20ms -> 800ms
Hikari Active       = Near Maximum
API P95 Latency     = Increased
```

Possible investigation:

1. Cache hit rate sudden drop kyun hua?
2. Kya cache entries expire hui?
3. Kya application restart hua?
4. Kya invalidation event repeatedly publish hua?
5. Kya database slow hone ke karan cache loads block ho rahe hain?
6. Kya Hikari connection pool saturated hai?

Is tarah metrics ko correlate karke root cause identify karna chahiye.

---

# 16. Production Troubleshooting Playbook

## Scenario 1 – API Latency Suddenly Increased

Check:

```text
API Latency
    |
    v
Cache Hit/Miss Rate
    |
    v
Database Query Latency
    |
    v
Hikari Connection Pool
    |
    v
JVM Heap and GC
```

## Scenario 2 – Database CPU Increased

Check:

- Cache miss rate.
- Cache expiration patterns.
- Traffic increase.
- Negative caching.
- Same-key load coordination.
- Database query execution plan.

## Scenario 3 – Old Data Is Being Returned

Check:

- Cache invalidation path.
- Database transaction commit.
- Kafka event delivery.
- Consumer failures.
- Multiple application instances.
- TTL configuration.

## Scenario 4 – Application OOM

Check:

- Heap dump.
- Cache entry count.
- Object graph retained size.
- Maximum cache capacity.
- Other memory-heavy application objects.
- Container memory and native usage.

## Scenario 5 – Cache Hit Rate Is Low After Deployment

Check:

- New instance cache is cold.
- Application restarted.
- Cache name/configuration changed.
- Cache warm-up behavior.
- Traffic distribution.
- Cache key generation.

---

# 17. Production Best Practices

1. Cache capacity explicitly configure karo.
2. Cache values lightweight aur immutable rakho.
3. Suitable expiration policy choose karo.
4. Same-key load coordination use karo.
5. TTL jitter consider karo.
6. Negative caching carefully implement karo.
7. Database update ke baad cache invalidation reliable banao.
8. Multi-instance invalidation architecture design karo.
9. Cache warm-up controlled rakho.
10. Database connection pool monitor karo.
11. Cache metrics ko application latency ke saath correlate karo.
12. Actuator endpoints secure rakho.
13. Failure scenarios load test karo.
14. Cache ko source of truth mat banao.
15. Strong consistency requirements ke liye local cache ko blindly use mat karo.

---

# 18. Practical Lab – Production Failure Simulation

Is chapter mein kuch controlled experiments perform karne hain.

## Lab 1 – Cache Stampede

**Goal:** Same key par concurrent requests ka behavior observe karna.

1. Ek cache entry configure karo.
2. Entry invalidate karo.
3. Same key par multiple concurrent requests bhejo.
4. Loader invocation count observe karo.
5. Caffeine ke `Cache.get(key, mappingFunction)` ke behavior ko verify karo.

## Lab 2 – Cache Penetration

**Goal:** Nonexistent IDs par database query behavior observe karna.

1. Nonexistent product ID request karo.
2. Same ID multiple times request karo.
3. Database query count observe karo.
4. `Optional.empty()` negative caching add karo.
5. Same test repeat karo.

## Lab 3 – Cache Avalanche

**Goal:** Multiple entries ki expiration observe karna.

1. Same time par multiple entries populate karo.
2. Same expiration duration configure karo.
3. Expiration ke baad request traffic generate karo.
4. Database query rate observe karo.
5. Variable TTL strategy implement karo.

## Lab 4 – Stale Data

**Goal:** Database aur cache inconsistency demonstrate karna.

1. Product cache mein load karo.
2. Database price update karo.
3. Cache invalidate mat karo.
4. Old value observe karo.
5. Invalidation add karo.
6. Updated behavior verify karo.

## Lab 5 – Cold Cache

**Goal:** Application restart ke baad cache behavior observe karna.

1. Cache populate karo.
2. Application restart karo.
3. Same product request karo.
4. First request ka miss observe karo.
5. Controlled cache warming implement karo.

## Lab 6 – Multi-Instance Invalidation

**Goal:** Independent Caffeine caches ki inconsistency demonstrate karna.

1. Do Spring Boot instances start karo.
2. Dono instances par same product cache karo.
3. Instance A se product update karo.
4. Instance B se read karo.
5. Stale value observe karo.
6. Kafka-based invalidation event implement karo.
7. Event consumer se local cache invalidate karo.

---

# 19. Interview Questions

### Q1. What is cache stampede?

Cache stampede occurs when multiple concurrent requests attempt to load the same expired or missing cache entry, potentially generating excessive database load.

### Q2. How does Caffeine prevent same-key cache stampede?

Caffeine's atomic loading APIs coordinate concurrent loading for the same key within a cache instance.

### Q3. What is cache penetration?

Repeated requests for nonexistent keys bypass the cache and repeatedly reach the database.

### Q4. How do you prevent cache penetration?

Input validation, negative caching and rate limiting can help.

### Q5. What is cache avalanche?

A large number of cache entries expire around the same time, causing a sudden increase in cache misses.

### Q6. What is TTL jitter?

TTL jitter adds controlled variation to expiration durations to spread expiration across time.

### Q7. What is stale cache data?

Stale data is cached information that no longer matches the current source-of-truth data.

### Q8. How do you handle cache invalidation across multiple instances?

Use event-driven invalidation, versioning or a shared cache strategy.

### Q9. Why is Caffeine cache empty after application restart?

Caffeine is an in-memory cache. Its entries are not persisted by default.

### Q10. What is cache warming?

Cache warming preloads frequently accessed data before or during traffic serving to reduce cold-cache misses.

### Q11. Does TTL guarantee consistency?

No. TTL bounds how long an entry can remain valid under the configured expiration behavior, but it does not guarantee strong consistency.

### Q12. What is the Transactional Outbox Pattern?

It stores business data changes and corresponding event records in the same database transaction, enabling reliable asynchronous event publishing.

### Q13. Can Redis solve all cache consistency problems?

No. Redis provides shared cache storage, but update ordering, invalidation, TTL and concurrent-write problems still need explicit design.

### Q14. What is the difference between Caffeine L1 and Redis L2?

Caffeine is a local in-process cache, whereas Redis is a separate shared cache service commonly accessed over a network.

### Q15. Should cache be the source of truth?

Generally no. The primary database or authoritative data store should remain the source of truth.

---

# 20. Chapter 20 – Practical Checklist

## Failure Scenarios

- [ ] Understand cache stampede.
- [ ] Understand cache penetration.
- [ ] Understand cache avalanche.
- [ ] Understand stale data.
- [ ] Understand dual-write problems.
- [ ] Understand cold cache.
- [ ] Understand refresh failure.
- [ ] Understand multi-instance inconsistency.

## Solutions

- [ ] Implement atomic cache loading.
- [ ] Implement negative caching.
- [ ] Implement input validation.
- [ ] Implement TTL jitter.
- [ ] Implement cache invalidation.
- [ ] Understand transactional outbox.
- [ ] Implement controlled cache warming.
- [ ] Understand L1/L2 architecture.

## Production Monitoring

- [ ] Monitor cache hit/miss rates.
- [ ] Monitor eviction count.
- [ ] Monitor load failures.
- [ ] Monitor database latency.
- [ ] Monitor Hikari connection pool.
- [ ] Monitor JVM heap.
- [ ] Monitor GC pauses.
- [ ] Monitor API latency.

## Practical Verification

- [ ] Simulate concurrent same-key requests.
- [ ] Simulate nonexistent product requests.
- [ ] Simulate mass expiration.
- [ ] Simulate stale cache data.
- [ ] Test application restart.
- [ ] Test two application instances.
- [ ] Test event-driven invalidation.

---

# 21. References

1. [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
2. [Caffeine Population](https://github.com/ben-manes/caffeine/wiki/Population)
3. [Caffeine Refresh](https://github.com/ben-manes/caffeine/wiki/Refresh)
4. [Caffeine Eviction](https://github.com/ben-manes/caffeine/wiki/Eviction)
5. [Spring Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)
6. [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
7. [Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)

---

# 22. Next Chapter

# Chapter 21 – Caffeine in Distributed Systems

Next chapter mein hum deeply understand karenge:

- Local cache vs distributed cache.
- Caffeine vs Redis.
- Multi-instance cache architecture.
- L1 and L2 caching.
- Cache synchronization.
- Event-driven invalidation.
- Kafka-based cache invalidation.
- Cache consistency models.
- Version-based invalidation.
- Distributed cache design decisions.
