# Chapter 24 – Caffeine Troubleshooting and Production Issues

## 1. Introduction

Production application mein Caffeine cache configure karna relatively easy hai, lekin production issues ko diagnose karna challenging ho sakta hai.

Common problems:

- Cache hit rate suddenly drop hona.
- Application heap memory increase hona.
- OutOfMemoryError.
- Database par unexpected load.
- Stale data return hona.
- Cache stampede.
- Unexpected eviction.
- Slow cache loading.
- Refresh failures.
- High response latency.

Is chapter mein hum in problems ko incident-based approach se troubleshoot karenge.

## 2. Production Troubleshooting Approach

Kisi bhi cache-related incident mein directly configuration change mat karo.

Pehle evidence collect karo.

### Recommended Investigation Flow

```text
Production Alert
      |
      v
Identify Symptoms
      |
      v
Check Application Metrics
      |
      v
Check Cache Statistics
      |
      v
Check Database Metrics
      |
      v
Analyze Cache Configuration
      |
      v
Identify Root Cause
      |
      v
Implement Fix
      |
      v
Validate with Load Test
```

### First-Level Questions

| Question | Why It Matters |
|---|---|
| Hit rate suddenly drop hua? | Cache effectiveness |
| Database traffic increase hua? | More cache misses |
| Heap usage increase hua? | Memory retention |
| GC pauses increase hui? | Memory pressure |
| Loader latency increase hui? | Slow backend |
| Specific cache affected hai? | Isolated configuration issue |
| All instances affected hain? | Shared dependency or deployment issue |

## 3. Issue 1 – Cache Hit Rate Suddenly Drops

### Symptoms

Application pehle 90% hit rate de rahi thi, lekin suddenly 40% par aa gayi.

Example:

```text
Before Incident:

Cache Hits   = 9000
Cache Misses = 1000
Hit Rate     = 90%

After Incident:

Cache Hits   = 4000
Cache Misses = 6000
Hit Rate     = 40%
```

### Possible Root Causes

1. Cache TTL bahut short hai.
2. Cache capacity insufficient hai.
3. Application instances restart hui hain.
4. Traffic pattern change hua hai.
5. Cache keys inconsistent hain.
6. High-cardinality requests aa rahi hain.
7. Cache invalidation excessively ho rahi hai.

### Investigation

Cache statistics inspect karo:

```java
CacheStats stats = cache.stats();

System.out.println(
        "Hit Count: " + stats.hitCount()
);

System.out.println(
        "Miss Count: " + stats.missCount()
);

System.out.println(
        "Hit Rate: " + stats.hitRate()
);

System.out.println(
        "Eviction Count: " + stats.evictionCount()
);
```

### Fix

Agar TTL bahut short hai:

```java
.expireAfterWrite(Duration.ofMinutes(15))
```

Agar capacity insufficient hai:

```java
.maximumSize(20_000)
```

Lekin blindly TTL ya capacity increase mat karo. Pehle workload, heap usage aur freshness requirements verify karo.

## 4. Issue 2 – High Memory Consumption

### Symptoms

- JVM heap usage continuously increase ho rahi hai.
- Garbage collection frequency increase ho rahi hai.
- Application latency increase ho rahi hai.
- Memory alerts trigger ho rahe hain.

### Possible Root Causes

- Unbounded cache.
- Maximum size excessively high.
- Large cached object graphs.
- Mutable objects retaining references.
- Cache entries ka expiration bahut long.
- Multiple large caches.
- Application-level memory leak mistaken for cache growth.

### Investigation

JVM memory inspect karo:

```bash
jcmd <PID> GC.heap_info
```

GC information:

```bash
jstat -gc <PID> 1000
```

Heap dump:

```bash
jcmd <PID> GC.heap_dump /tmp/heap-dump.hprof
```

Heap dump mein MAT (Eclipse Memory Analyzer) ya equivalent profiler use karke retained objects aur dominator tree inspect karo.

### Fix

Bounded cache configure karo:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfterWrite(
                        Duration.ofMinutes(15)
                )
                .build();
```

Large entities ki jagah lightweight DTO cache karo.

```java
public record ProductCacheDto(
        Long id,
        String name,
        double price
) {}
```

**Important:** `maximumSize(10_000)` 10,000 objects ke heap bytes define nahi karta. Actual memory usage object graph aur JVM representation par depend karti hai.

## 5. Issue 3 – OutOfMemoryError

### Symptoms

```text
java.lang.OutOfMemoryError: Java heap space
```

Application request process karna stop kar sakti hai ya restart ho sakti hai.

### Investigation Steps

1. JVM heap usage check karo.
2. Heap dump capture karo.
3. Dominator tree inspect karo.
4. Caffeine cache ke retained entries identify karo.
5. Large object graphs inspect karo.
6. Other memory leaks bhi check karo.

### Useful Commands

```bash
jcmd <PID> GC.heap_info
```

```bash
jcmd <PID> GC.class_histogram
```

```bash
jcmd <PID> GC.heap_dump /tmp/heap-dump.hprof
```

### Fix

- Cache capacity reduce karo.
- Large object graph avoid karo.
- Cache values lightweight rakho.
- Expiration policy evaluate karo.
- Multiple cache instances inspect karo.
- Heap sizing and GC configuration review karo.

**Production Note:** Heap dump sensitive information contain kar sakta hai. Access restrict karo aur secure storage use karo.

## 6. Issue 4 – Database Load Suddenly Increases

### Symptoms

- PostgreSQL CPU increase.
- HikariCP active connections increase.
- Database query latency increase.
- API response time increase.

### Possible Root Causes

1. Cache hit rate decrease.
2. Application restart ke baad cold cache.
3. Cache invalidation storm.
4. Cache expiration synchronized.
5. Cache loader slow ya failing.
6. Cache configuration accidentally changed.

### Investigation

Application cache metrics aur database metrics compare karo.

Example:

```text
Cache Misses       ↑
Database Queries   ↑
Database CPU       ↑
API Latency        ↑
```

Agar ye metrics ek saath increase ho rahe hain, toh cache effectiveness investigate karo.

### Fix

- Cache TTL review karo.
- Capacity review karo.
- Hot-key loading behavior check karo.
- Cold-start behavior optimize karo.
- Refresh strategy evaluate karo.
- Database query optimization separately karo.

Cache ko database performance problem ka automatic solution mat samjho.

## 7. Issue 5 – Cache Stampede

### Symptoms

Ek popular cache key expire hoti hai aur same key ke liye multiple requests database par simultaneously hit karti hain.

```text
           Cache MISS
                |
       +--------+--------+
       |        |        |
       v        v        v
    Request  Request  Request
       |        |        |
       v        v        v
       DB       DB       DB
```

### Root Causes

- Popular key expiration.
- Cache invalidation storm.
- Multiple application instances.
- Expensive loader.
- No distributed coordination.

### Local Cache Solution

```java
Product product = cache.get(
        productId,
        id -> repository.findById(id)
);
```

Caffeine same cache instance mein same key ke concurrent loading requests coordinate kar sakta hai.

### Important Limitation

Agar 5 application instances hain, toh har JVM ki local cache alag hai.

```text
App-1 -> Caffeine-1 -> Database Load
App-2 -> Caffeine-2 -> Database Load
App-3 -> Caffeine-3 -> Database Load
```

Local loading coordination distributed lock nahi hai.

### Additional Solutions

- Refresh strategy.
- TTL jitter.
- Distributed coordination where justified.
- Backend rate limiting.
- Bounded database concurrency.
- Prewarming selected hot keys.

## 8. Issue 6 – Stale Data Returned

### Symptoms

Database mein product price update ho chuki hai, lekin API old price return kar rahi hai.

```text
Database Price = 80000
Cache Price    = 75000
API Response   = 75000
```

### Root Causes

- Cache invalidation missing.
- Invalidation event lost.
- Event consumer lag.
- Wrong cache key.
- Long expiration duration.
- Update and invalidation race.

### Fix

DB update ke baad cache invalidate karo:

```java
public Product updateProduct(Product product) {

    Product updated = repository.save(product);

    cache.invalidate(updated.id());

    return updated;
}
```

Distributed environment mein event-driven invalidation consider karo.

### Transactional Outbox

Database transaction mein business data aur outbox event persist karo.

```text
Database Transaction
        |
        +--> Product Update
        |
        +--> Outbox Event
                  |
                  v
             Event Publisher
                  |
                  v
                Kafka
                  |
                  v
          Application Instances
                  |
                  v
          Local Cache Invalidation
```

Outbox publication retry aur duplicate delivery possible hai. Consumer idempotency implement karna zaroori hai.

## 9. Issue 7 – Unexpected Cache Eviction

### Symptoms

Cache entries expected TTL se pehle disappear ho rahi hain.

### Possible Reasons

- `maximumSize()` limit reached.
- `maximumWeight()` limit reached.
- Admission/eviction policy.
- Explicit invalidation.
- Cache instance recreated.
- Application restart.

### Investigation

```java
CacheStats stats = cache.stats();

System.out.println(
        "Evictions: " + stats.evictionCount()
);

System.out.println(
        "Estimated Size: " + cache.estimatedSize()
);
```

### Important

Caffeine Window TinyLFU-based admission/eviction strategy use karta hai.

Isliye exact victim selection ko predictable FIFO ya simple LRU behavior mat samjho.

Eviction ka matlab necessarily expiration nahi hai.

## 10. Issue 8 – Slow Cache Loading

### Symptoms

Cache miss par API response unusually slow ho rahi hai.

### Root Causes

- Slow database query.
- Missing database index.
- Network latency.
- Connection pool exhaustion.
- Expensive object mapping.
- Blocking operation.
- Too many concurrent cache loads.

### Investigation

Loader latency measure karo:

```java
long start = System.nanoTime();

Product product = repository.findById(id);

long elapsed = System.nanoTime() - start;
```

Production code mein structured metrics instrumentation use karo, direct console logging nahi.

Check:

- Database query plan.
- HikariCP pending threads.
- Query latency.
- Database CPU.
- Connection timeout.
- Application thread pool.

### Fix

- Database query optimize karo.
- Indexes verify karo.
- DTO projection use karo.
- Database pool sizing review karo.
- Bounded executor use karo for asynchronous work.
- Loader timeout and failure behavior define karo.

## 11. Issue 9 – Refresh Not Happening

### Symptoms

Developer ne `refreshAfterWrite()` configure kiya, lekin expected time par refresh nahi ho rahi.

### Common Misunderstanding

```java
.refreshAfterWrite(Duration.ofMinutes(5))
```

Iska meaning ye nahi hai ki har 5 minutes background mein refresh automatically execute hogi.

Entry refresh ke liye eligible hoti hai. Access refresh trigger kar sakta hai.

### Investigation

Check:

- Cache entry access ho rahi hai?
- Loader execute ho raha hai?
- Refresh executor healthy hai?
- Reload exception aa rahi hai?
- Old value serve ho rahi hai?
- Expiration policy entry ko pehle remove toh nahi kar rahi?

### Alternative

Agar fixed interval background refresh required hai, toh scheduled task se explicit refresh trigger karo.

```java
@Scheduled(fixedDelayString = "PT5M")
public void refreshProducts() {

    productCache.asMap()
            .keySet()
            .forEach(productCache::refresh);
}
```

**Caution:** Ye example educational hai. Large caches mein har key refresh karna expensive ho sakta hai. Batch, concurrency limits aur multi-instance coordination consider karo.

## 12. Issue 10 – Cache Statistics Are Always Zero

### Symptoms

Monitoring dashboard par hits, misses aur load statistics zero show ho rahi hain.

### Possible Root Cause

`recordStats()` enable nahi hai.

Incorrect:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(1000)
                .build();
```

Correct:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(1000)
                .recordStats()
                .build();
```

Spring Cache ke case mein configured Caffeine builder aur actual CacheManager configuration verify karo.

## 13. Issue 11 – Cache Key Problem

### Symptoms

- Same data multiple times load ho raha hai.
- Unexpected cache misses.
- Different users ko incorrect cached data.
- Cache entries unnecessarily increase ho rahi hain.

### Root Causes

- Wrong key.
- Inconsistent key format.
- Case sensitivity.
- Missing tenant ID.
- Missing user ID.
- Incorrect Spring SpEL expression.

Example:

```java
@Cacheable(
        cacheNames = "products",
        key = "#id"
)
public Product getProduct(Long id) {
    return repository.findById(id);
}
```

Agar result tenant-specific hai, toh sirf product ID sufficient nahi hai.

```java
@Cacheable(
        cacheNames = "products",
        key = "#tenantId + ':' + #id"
)
public Product getProduct(
        String tenantId,
        Long id
) {
    return repository.findByTenantAndId(tenantId, id);
}
```

Key design security aur correctness dono ke liye important hai.

## 14. Issue 12 – Cache Invalidation Race Condition

### Scenario

1. Request A database se old product read karti hai.
2. Request B product update karti hai.
3. Request B cache invalidate karti hai.
4. Request A old product cache mein put kar deti hai.

Result: stale value cache mein wapas aa sakti hai.

```text
Request A                  Request B
    |                          |
    v                          v
Read Old DB Value          Update Database
    |                          |
    |                          v
    |                      Invalidate Cache
    |                          |
    v                          |
Put Old Value in Cache <-------+
```

### Possible Solutions

- Versioned cache entries.
- Conditional write based on version.
- Update coordination.
- Event-driven invalidation with ordering controls.
- Short TTL as an additional safeguard.
- Cache population and write-path synchronization.

Sirf `cache.invalidate()` call karna har concurrency race solve nahi karta.

## 15. Production Monitoring Dashboard

Caffeine troubleshooting ke liye useful metrics:

| Metric | Purpose |
|---|---|
| Cache hit count | Successful cache reads |
| Cache miss count | Cache lookup failures |
| Cache hit rate | Cache effectiveness |
| Cache eviction count | Capacity pressure |
| Cache load duration | Backend loading performance |
| Cache load failures | Loader reliability |
| Cache estimated size | Entry count estimate |
| JVM heap usage | Memory pressure |
| GC pause duration | Garbage collection impact |
| Database query latency | Backend performance |

### Alert Examples

| Condition | Investigation |
|---|---|
| Hit rate drops sharply | Traffic, TTL, invalidation |
| Evictions increase rapidly | Capacity and workload |
| Load failures increase | Database and loader |
| Heap usage increases continuously | Cache and object retention |
| Database latency increases | Misses and query performance |

Alert thresholds application baseline aur traffic patterns se define karo. Universal fixed thresholds assume mat karo.

## 16. Incident Response Playbook

### Incident A – API Latency Increased

1. Check p95 and p99 latency.
2. Check cache hit/miss rate.
3. Check loader latency.
4. Check database query latency.
5. Check HikariCP pool saturation.
6. Identify whether cache misses caused backend pressure.
7. Apply a targeted fix.
8. Verify recovery through metrics.

### Incident B – Heap Usage Increased

1. Check JVM heap.
2. Check GC frequency and pauses.
3. Inspect cache estimated size.
4. Capture heap dump.
5. Identify retained object graphs.
6. Review cache capacity and TTL.
7. Reduce unnecessary retention.
8. Validate after deployment.

### Incident C – Stale Product Data

1. Compare database and API response.
2. Inspect cache key.
3. Check local cache state.
4. Inspect invalidation events.
5. Check consumer lag and errors.
6. Inspect update/invalidation race.
7. Invalidate affected entries if safe.
8. Fix the underlying consistency mechanism.

## 17. Practical Troubleshooting Commands

### JVM Process

```bash
jcmd -l
```

### Heap Information

```bash
jcmd <PID> GC.heap_info
```

### Class Histogram

```bash
jcmd <PID> GC.class_histogram
```

### Heap Dump

```bash
jcmd <PID> GC.heap_dump /tmp/heap-dump.hprof
```

### Garbage Collection Statistics

```bash
jstat -gc <PID> 1000
```

Replace `<PID>` with the actual Java process ID.

These commands generally run on the machine or container environment where the JVM is accessible. Containerized applications may require `docker exec`, Kubernetes `kubectl exec`, or appropriate JVM tooling in the container.

Heap dump aur histogram sensitive data expose kar sakte hain. Production access aur storage secure rakho.

## 18. Troubleshooting Checklist

### Cache Performance

- [ ] Hit rate checked.
- [ ] Miss rate checked.
- [ ] Eviction count checked.
- [ ] Cache loading latency checked.
- [ ] Cache capacity reviewed.

### Memory

- [ ] JVM heap inspected.
- [ ] GC behavior inspected.
- [ ] Heap dump analyzed if needed.
- [ ] Large object graph identified.
- [ ] Cache size bounded.

### Database

- [ ] Query latency checked.
- [ ] Database CPU checked.
- [ ] HikariCP pool checked.
- [ ] Cache miss impact evaluated.

### Consistency

- [ ] Invalidation logic checked.
- [ ] Event delivery checked.
- [ ] Consumer lag checked.
- [ ] Race conditions evaluated.
- [ ] Cache key verified.

### Refresh

- [ ] Refresh eligibility checked.
- [ ] Entry access verified.
- [ ] Loader failures checked.
- [ ] Executor health checked.

## 19. Interview Questions

### Q1. How do you troubleshoot a sudden drop in cache hit rate?

Check cache statistics, TTL, eviction, application restarts, traffic patterns, key design and invalidation frequency.

### Q2. Why can Caffeine cause high memory usage?

Because cached entries and their referenced object graphs occupy JVM heap. Excessive capacity or large values can create memory pressure.

### Q3. Does maximumSize represent memory in bytes?

No. It limits the number of entries.

### Q4. How do you investigate OutOfMemoryError caused by caching?

Capture and analyze a heap dump, inspect retained objects and identify the cache's contribution to memory usage.

### Q5. Does Caffeine prevent distributed cache stampede?

No. Its same-key loading coordination is local to a cache instance.

### Q6. Why might refreshAfterWrite not execute automatically?

Because it makes an entry eligible for refresh; an access triggers refresh behavior.

### Q7. Can cache invalidation create a race condition?

Yes. An in-flight request may populate an old value after another request invalidates the cache.

### Q8. How do you investigate stale data?

Compare the authoritative database value with the cached response, then inspect keys, TTL, invalidation and event propagation.

### Q9. Why can eviction happen before expiration?

Because capacity-based eviction and time-based expiration are different mechanisms.

### Q10. What is the first step in production troubleshooting?

Collect evidence from metrics, logs and traces before changing configuration.

## 20. Chapter Checklist

- [ ] Cache hit rate issue troubleshoot karna.
- [ ] Memory pressure diagnose karna.
- [ ] OutOfMemoryError investigate karna.
- [ ] Database load increase diagnose karna.
- [ ] Cache stampede understand karna.
- [ ] Stale data investigate karna.
- [ ] Unexpected eviction troubleshoot karna.
- [ ] Slow loading identify karna.
- [ ] Refresh behavior verify karna.
- [ ] Cache statistics inspect karna.
- [ ] Key-related issues diagnose karna.
- [ ] Invalidation race conditions understand karna.
- [ ] Incident response playbook follow karna.

## 21. Official References

1. [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
2. [Caffeine Wiki – Eviction](https://github.com/ben-manes/caffeine/wiki/Eviction)
3. [Caffeine Wiki – Refresh](https://github.com/ben-manes/caffeine/wiki/Refresh)
4. [Caffeine Wiki – Population](https://github.com/ben-manes/caffeine/wiki/Population)
5. [Java jcmd Documentation](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jcmd.html)
6. [Java jstat Documentation](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jstat.html)
7. [Micrometer Documentation](https://docs.micrometer.io/)

## 22. Next Chapter

# Chapter 25 – Caffeine Cache Interview Questions

Next chapter mein hum cover karenge:

- Caffeine Fundamentals.
- Internal Architecture.
- Window TinyLFU.
- Cache Loading.
- Eviction and Expiration.
- Concurrency.
- Spring Boot Integration.
- Distributed Caching.
- Production Scenarios.
- Senior Java Developer Interview Questions.
