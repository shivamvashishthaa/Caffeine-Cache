# Chapter 25 – Caffeine Cache Interview Questions and Answers

## 1. Introduction

Caffeine Cache Java ecosystem ki high-performance in-memory caching library hai.

Senior Java Developer interview mein Caffeine se related questions generally in areas se aate hain:

1. Caching fundamentals.
2. Caffeine architecture.
3. Window TinyLFU eviction.
4. Expiration and refresh.
5. Cache loading.
6. Concurrency and thread safety.
7. Spring Boot integration.
8. Distributed caching.
9. Performance and memory management.
10. Production troubleshooting.

---

# Part 1 – Caching Fundamentals

## Q1. What is caching?

Caching ek technique hai jisme frequently accessed ya expensive-to-compute data ko faster storage layer mein temporarily store kiya jata hai.

Example:

```text
Client Request
      |
      v
   Cache
      |
   +--+--+
   |     |
  HIT   MISS
   |     |
   v     v
Return Database
       |
       v
     Cache
```

**Benefits:**
- Reduced database load.
- Lower response latency.
- Better throughput.
- Reduced repeated computation.

**Follow-up:** Is caching always beneficial?

No. Cache lookup, memory consumption, invalidation complexity aur stale-data risk bhi consider karna hota hai.

## Q2. What is Caffeine Cache?

Caffeine Java ke liye high-performance, in-memory caching library hai.

Important features:

- Automatic eviction.
- Time-based expiration.
- Asynchronous loading.
- Refresh support.
- Statistics.
- Concurrent access support.
- Bounded cache capacity.

Example:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfterWrite(Duration.ofMinutes(10))
                .recordStats()
                .build();
```

## Q3. What is the difference between HashMap, ConcurrentHashMap and Caffeine?

| Feature | HashMap | ConcurrentHashMap | Caffeine |
|---|---|---|---|
| Thread-safe | No | Yes | Yes |
| Automatic eviction | No | No | Yes |
| TTL support | No | No | Yes |
| Cache statistics | No | No | Yes |
| Loading support | Manual | Manual | Built-in APIs |
| Capacity policies | No | No | Yes |

**Interview point:** ConcurrentHashMap thread-safe map hai, caching library nahi. Caffeine caching-specific capabilities provide karta hai.

## Q4. What is Cache-Aside pattern?

Cache-Aside mein application cache aur database dono ko manage karti hai.

```java
public Product getProduct(Long id) {

    Product cached = cache.getIfPresent(id);

    if (cached != null) {
        return cached;
    }

    Product product = repository.findById(id);

    if (product != null) {
        cache.put(id, product);
    }

    return product;
}
```

Production code mein `null` handling, not-found behavior aur concurrent loading carefully implement karna chahiye.

Alternative:

```java
Product product = cache.get(
        id,
        repository::findById
);
```

Loader ko non-null result return karna chahiye.

## Q5. What is the difference between Cache-Aside and Read-Through?

| Cache-Aside | Read-Through |
|---|---|
| Application manages cache loading | Cache loading mechanism manages data retrieval |
| Application checks cache | Application requests cache |
| Application handles miss | Configured loader handles miss |

Caffeine `LoadingCache` Read-Through style loading provide kar sakta hai.

## Q6. What is cache invalidation?

Cache invalidation ka matlab outdated ya unwanted cache entry remove karna.

```java
cache.invalidate(productId);
```

Update ke baad:

```java
public Product updateProduct(Product product) {

    Product updated = repository.save(product);

    cache.invalidate(updated.id());

    return updated;
}
```

Distributed system mein local cache invalidation aur event delivery consistency separately handle karni hoti hai.

## Q7. What is cache stampede?

Cache stampede tab hota hai jab ek popular key missing ya expired hone par multiple concurrent requests same backend resource ko load karne lagti hain.

Solutions:

- Same-key loading coordination.
- Refresh strategies.
- TTL jitter.
- Distributed coordination where required.
- Backend concurrency limits.

Caffeine same cache instance ke andar same-key loading coordinate kar sakta hai, lekin multiple JVMs ke beech nahi.

---

# Part 2 – Caffeine Architecture

## Q8. Which eviction policy does Caffeine use?

Caffeine Window TinyLFU-based admission and eviction design use karta hai.

Iska objective cache hit ratio improve karna hai, especially skewed access workloads mein.

Isme broadly:

- Window segment.
- Main cache region.
- Frequency estimation.
- Admission decision.
- Segmented LRU organization.

## Q9. What is Window TinyLFU?

Window TinyLFU ek admission and eviction strategy hai.

Basic idea:

- Recently accessed entries ko window region mein chance milta hai.
- Main region mein existing entries maintain hoti hain.
- Frequency estimator candidate aur victim ke usage ko compare karne mein help karta hai.
- Better candidate ko admission mil sakta hai.

Ye simple FIFO, pure LRU ya pure LFU nahi hai.

## Q10. What is the difference between admission and eviction?

**Admission:** Decide karna ki new entry cache mein aani chahiye ya nahi.

**Eviction:** Capacity pressure ke karan existing entry remove karna.

Example:

```text
New Entry
    |
    v
Admission Decision
    |
 +--+--+
 |     |
Yes    No
 |     |
 v     v
Cache  Reject
```

Admission policy cache pollution reduce karne mein help karti hai.

## Q11. What is cache pollution?

Cache pollution tab hota hai jab rarely useful data cache mein space occupy kar leta hai aur frequently accessed data ko displace kar deta hai.

Example:

Agar ek product sirf ek baar access hua aur popular products ki jagah occupy kar le, toh cache effectiveness reduce ho sakti hai.

---

# Part 3 – Expiration and Refresh

## Q12. What is expireAfterWrite?

Entry create ya update hone ke baad configured duration par expire hoti hai.

```java
.expireAfterWrite(Duration.ofMinutes(10))
```

Read operation expiration timer ko reset nahi karti.

Use case: Product details jahan data maximum age ke andar refresh hona chahiye.

## Q13. What is expireAfterAccess?

Last access ke baad configured duration tak entry access nahi hoti toh expire ho jati hai.

```java
.expireAfterAccess(Duration.ofMinutes(30))
```

Frequently accessed entries alive reh sakti hain.

Use case: Idle temporary entries.

## Q14. What is the difference between expireAfterWrite and expireAfterAccess?

| expireAfterWrite | expireAfterAccess |
|---|---|
| Write ke baad timer start/reset | Access ke baad timer reset |
| Reads timer reset nahi karti | Reads timer reset karti hain |
| Maximum age control ke liye useful | Idle entries remove karne ke liye useful |

## Q15. What is refreshAfterWrite?

`refreshAfterWrite()` entry ko configured duration ke baad refresh-eligible banata hai.

```java
LoadingCache<Long, Product> cache =
        Caffeine.newBuilder()
                .refreshAfterWrite(Duration.ofMinutes(5))
                .build(repository::findById);
```

Important:

- Ye fixed-interval background scheduler nahi hai.
- Refresh access-triggered hota hai.
- Refresh ke dauran old value serve ho sakti hai.
- Failed refresh generally old value ko retain karti hai.

## Q16. Difference between expiration and refresh?

| Expiration | Refresh |
|---|---|
| Entry unavailable ho jati hai | Existing entry update karne ki koshish |
| Miss ke baad reload ho sakta hai | Refresh ke dauran old value serve ho sakti hai |
| Data remove karne ka mechanism | Data reload karne ka mechanism |

## Q17. Can we combine refreshAfterWrite and expireAfterWrite?

Yes, compatible Caffeine configurations mein dono use kar sakte hain.

```java
Caffeine.newBuilder()
        .refreshAfterWrite(Duration.ofMinutes(5))
        .expireAfterWrite(Duration.ofMinutes(15));
```

Refresh aur expiration different concerns handle karte hain.

Selected Caffeine version ke API behavior verify karo.

## Q18. Does Caffeine immediately remove expired entries from memory?

Not necessarily.

Expired entries logically unavailable ho sakti hain, lekin physical cleanup maintenance ke through hoti hai.

Testing ya inspection ke liye:

```java
cache.cleanUp();
```

---

# Part 4 – Cache Size and Memory

## Q19. What is maximumSize?

`maximumSize()` cache mein entries ki maximum count limit karta hai.

```java
.maximumSize(10_000)
```

Ye memory bytes define nahi karta.

## Q20. What is maximumWeight?

`maximumWeight()` application-defined aggregate entry weight limit karta hai.

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumWeight(100_000)
                .weigher((Long id, Product product) ->
                        product.name().length() + 1
                )
                .build();
```

Weight actual JVM heap size nahi hota.

## Q21. Difference between maximumSize and maximumWeight?

| maximumSize | maximumWeight |
|---|---|
| Entry count limit | Logical weight limit |
| Har entry count mein one | Entries ka weight different ho sakta hai |
| Simple sizing | Variable-sized entries ke liye useful |

Dono competing capacity policies ko ek saath configure nahi karna chahiye.

## Q22. Can Caffeine cause OutOfMemoryError?

Yes.

Possible reasons:

- Unbounded cache.
- Excessive maximumSize.
- Large cached object graphs.
- Long expiration duration.
- Multiple large caches.
- Other application memory leaks.

Solution:

- Bounded cache.
- Heap profiling.
- Lightweight immutable DTOs.
- Appropriate expiration.
- JVM memory monitoring.

---

# Part 5 – Loading and Concurrency

## Q23. What is the difference between Cache and LoadingCache?

| Cache | LoadingCache |
|---|---|
| Manual population possible | Loader configured |
| `getIfPresent()` | `get()` invokes loader on miss |
| `put()` required for manual storage | Loaded value automatically stored |
| Flexible loading | Standardized loading |

Example:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder().build();
```

LoadingCache:

```java
LoadingCache<Long, Product> loadingCache =
        Caffeine.newBuilder()
                .build(repository::findById);
```

## Q24. What is AsyncCache?

AsyncCache values ko `CompletableFuture` ke through represent karta hai.

```java
AsyncCache<Long, Product> cache =
        Caffeine.newBuilder().buildAsync();
```

Ye asynchronous workflows mein useful hai.

Important: CompletableFuture ke andar blocking JDBC query execute karne se JDBC non-blocking nahi ban jata.

## Q25. Is Caffeine thread-safe?

Yes. Caffeine cache concurrent access support karta hai.

Lekin cached object automatically thread-safe nahi ban jata.

Immutable values prefer karo.

## Q26. Does Caffeine prevent duplicate database calls for the same key?

`Cache.get(key, mappingFunction)` aur LoadingCache loading same cache instance mein same-key concurrent requests ko coordinate kar sakte hain.

Different keys aur different JVM instances ke liye global single-load guarantee nahi hai.

## Q27. What happens if loader returns null?

Caffeine null values cache nahi karta.

Loader ko non-null value return karni chahiye ya exception throw karni chahiye.

Not-found result represent karne ke liye `Optional.empty()` negative caching ke saath use kar sakte ho.

## Q28. Does getAll() always execute a single database query?

No.

Bulk loading ka actual behavior loader implementation par depend karta hai.

Agar single bulk database query chahiye, toh custom `loadAll()` implement karna pad sakta hai.

---

# Part 6 – Spring Boot Integration

## Q29. What is Spring Cache Abstraction?

Spring Cache Abstraction caching ke liye common API provide karti hai.

Isse application code caching provider ke implementation details se relatively independent reh sakta hai.

Popular annotations:

- `@Cacheable`
- `@CachePut`
- `@CacheEvict`
- `@Caching`
- `@CacheConfig`

## Q30. What is @Cacheable?

Method result ko cache karta hai.

```java
@Cacheable(
        cacheNames = "products",
        key = "#id"
)
public Product getProduct(Long id) {
    return repository.findById(id);
}
```

Same cache key ke next invocation par cached result return ho sakta hai.

## Q31. What is @CachePut?

Method execute hota hai aur returned value cache mein update hoti hai.

```java
@CachePut(
        cacheNames = "products",
        key = "#product.id()"
)
public Product update(Product product) {
    return repository.save(product);
}
```

## Q32. What is @CacheEvict?

Cache entry remove karta hai.

```java
@CacheEvict(
        cacheNames = "products",
        key = "#id"
)
public void delete(Long id) {
    repository.deleteById(id);
}
```

## Q33. What is the self-invocation problem?

Spring Cache default proxy-based mode mein method interception proxy ke through hota hai.

Same class ke andar method call proxy ko bypass kar sakti hai.

```java
public Product getProduct(Long id) {
    return cachedProduct(id);
}

@Cacheable("products")
public Product cachedProduct(Long id) {
    return repository.findById(id);
}
```

Is scenario mein `cachedProduct()` ka annotation expected tarike se execute nahi ho sakta.

Solution:

- Cached method ko separate Spring bean mein move karo.
- Proxy boundary ke through invoke karo.
- AspectJ mode ko appropriate configuration ke saath consider karo.

## Q34. Can we configure multiple Caffeine caches?

Yes.

Example:

```java
CaffeineCacheManager manager =
        new CaffeineCacheManager(
                "products",
                "categories",
                "users"
        );
```

Different cache policies ke liye individually configured cache instances aur suitable `CacheManager` configuration use kar sakte ho.

---

# Part 7 – Distributed Caching

## Q35. Is Caffeine a distributed cache?

No.

Caffeine local in-process cache hai. Har JVM ka cache independent hota hai.

## Q36. Difference between Caffeine and Redis?

| Caffeine | Redis |
|---|---|
| In-memory local cache | Shared network-accessible datastore |
| Same JVM access | Multiple instances access |
| Very low access overhead | Network overhead |
| Process restart par cache lost | Persistence/configuration options available |
| Local invalidation | Shared invalidation/data management |

## Q37. What is L1 and L2 caching?

- L1: Application-local Caffeine.
- L2: Shared Redis cache.

```text
Application
    |
    v
L1: Caffeine
    |
    v
L2: Redis
    |
    v
Database
```

Read flow:

1. L1 lookup.
2. L1 miss par L2 lookup.
3. L2 miss par database.
4. Result L2 aur L1 mein populate.

## Q38. How do you invalidate Caffeine cache across multiple instances?

Possible approach:

- Kafka events.
- Redis Pub/Sub.
- Dedicated invalidation service.
- Shared version validation.

Kafka mein har application instance ko invalidation event receive karna chahiye.

Same consumer group ke consumers event ko distribute karte hain; broadcast ke liye har instance ka independent consumer group ya suitable alternative chahiye.

## Q39. Can TTL guarantee strong consistency?

No.

TTL stale data ki maximum lifetime ko limit karne mein help karta hai, lekin strong consistency guarantee nahi karta.

Strong consistency ke liye write coordination aur authoritative data access strategy chahiye.

---

# Part 8 – Monitoring and Troubleshooting

## Q40. How do you enable Caffeine statistics?

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .recordStats()
                .build();
```

Then:

```java
CacheStats stats = cache.stats();

System.out.println(stats.hitCount());
System.out.println(stats.missCount());
System.out.println(stats.hitRate());
System.out.println(stats.evictionCount());
```

## Q41. What is cache hit rate?

\[
HitRate = \frac{Hits}{Hits + Misses}
\]

Example:

```text
Hits   = 900
Misses = 100

Hit Rate = 90%
```

High hit rate alone performance guarantee nahi hai. Backend latency, cache freshness aur memory usage bhi monitor karo.

## Q42. How do you troubleshoot a sudden cache hit-rate drop?

Check:

1. Cache configuration changes.
2. Application restarts.
3. Cache capacity.
4. TTL.
5. Traffic distribution.
6. Cache key design.
7. Invalidation frequency.
8. Loader failures.

## Q43. How do you troubleshoot high memory usage?

- JVM heap metrics.
- GC logs.
- Heap dump.
- Dominator tree.
- Cache estimated size.
- Large object graphs.
- Cache capacity and expiration.

## Q44. How do you test expiration without Thread.sleep()?

Custom `Ticker` implement karke controlled time advance karo.

```java
final class ManualTicker implements Ticker {

    private final AtomicLong nanos =
            new AtomicLong();

    @Override
    public long read() {
        return nanos.get();
    }

    void advance(Duration duration) {
        nanos.addAndGet(duration.toNanos());
    }
}
```

---

# Part 9 – Senior-Level Scenario-Based Questions

## Q45. Your application has 5 instances. All instances use Caffeine. A product gets updated in the database. How will you invalidate all caches?

**Expected Answer:**

Caffeine local hai, isliye one instance ka invalidation other instances ko affect nahi karega.

Main database update ke saath reliable invalidation event publish karunga. Transactional Outbox pattern use kar sakta hoon.

Har instance ko event consume karke local cache invalidate karna hoga.

Kafka use karte waqt each instance ke consumer group design ko carefully configure karunga, taaki event sabhi instances tak pahunch sake.

Duplicate events ke liye consumers idempotent honge.

## Q46. Cache hit rate is 95%, but API latency is still high. Why?

Possible reasons:

- Cache lookup ke baad expensive processing.
- Serialization overhead.
- Network calls elsewhere.
- Lock contention in application code.
- Large response payload.
- GC pauses.
- Slow downstream services.

Hit rate alone end-to-end latency measure nahi karti.

## Q47. Your application has 1 million unique product IDs. What cache strategy will you use?

**Expected Answer:**

Pehle access frequency aur working set analyze karunga.

Then:

- Bounded maximumSize or maximumWeight.
- Appropriate expiration.
- Lightweight DTOs.
- Statistics.
- Heap profiling.
- Hot-key analysis.

Har product ko cache karne ki zaroorat nahi hai.

## Q48. Database is updated but old value gets inserted into cache again. Why?

Ye invalidation race ho sakti hai.

Ek in-flight request old database value read karke invalidation ke baad cache populate kar sakti hai.

Possible solutions:

- Version-based conditional writes.
- Write coordination.
- Cache update ordering.
- Event/version validation.

## Q49. How will you prevent a cache stampede in a multi-instance application?

Local same-key loading coordination use karunga, lekin distributed coordination separately consider karunga.

Depending on workload:

- Refresh.
- TTL jitter.
- Distributed lock.
- Redis-based coordination.
- Database concurrency limits.
- Request coalescing.

Har workload mein distributed lock necessary nahi hai; coordination overhead aur failure behavior bhi evaluate karna hoga.

## Q50. How will you decide TTL for product data?

TTL business freshness requirement aur update frequency ke basis par decide hoga.

Example:

- Static category metadata: longer TTL.
- Frequently changing product price: shorter TTL or event-driven invalidation.
- Inventory: authoritative read/write strategy, not blind caching.

Universal TTL value nahi hoti.

---

# Part 10 – Practical Coding Questions

## Q51. Create a bounded Caffeine cache.

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .build();
```

## Q52. Create a cache with expiration.

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfterWrite(Duration.ofMinutes(10))
                .build();
```

## Q53. Create a LoadingCache.

```java
LoadingCache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .build(repository::findById);
```

## Q54. Invalidate one key.

```java
cache.invalidate(productId);
```

## Q55. Invalidate all keys.

```java
cache.invalidateAll();
```

## Q56. Enable statistics.

```java
Caffeine.newBuilder()
        .recordStats()
        .build();
```

## Q57. Refresh a key manually.

```java
loadingCache.refresh(productId);
```

## Q58. Get cache statistics.

```java
CacheStats stats = cache.stats();

double hitRate = stats.hitRate();
long hits = stats.hitCount();
long misses = stats.missCount();
long evictions = stats.evictionCount();
```

---

# Part 11 – Interview Preparation Checklist

## Fundamentals

- [ ] Caching definition.
- [ ] Caffeine architecture.
- [ ] HashMap vs ConcurrentHashMap vs Caffeine.
- [ ] Cache-Aside.
- [ ] Read-Through.
- [ ] Write-Through.
- [ ] Cache invalidation.

## Architecture

- [ ] Window TinyLFU.
- [ ] Admission vs eviction.
- [ ] Cache pollution.
- [ ] Expiration.
- [ ] Refresh.
- [ ] Size vs weight.

## Java and Concurrency

- [ ] LoadingCache.
- [ ] AsyncCache.
- [ ] CompletableFuture.
- [ ] Thread safety.
- [ ] Cache stampede.
- [ ] Immutable values.

## Spring Boot

- [ ] @EnableCaching.
- [ ] @Cacheable.
- [ ] @CachePut.
- [ ] @CacheEvict.
- [ ] CacheManager.
- [ ] Self-invocation.

## Distributed Systems

- [ ] Caffeine vs Redis.
- [ ] L1/L2 caching.
- [ ] Kafka invalidation.
- [ ] Transactional Outbox.
- [ ] Event ordering.
- [ ] Distributed consistency.

## Production

- [ ] Cache statistics.
- [ ] Memory management.
- [ ] TTL selection.
- [ ] Heap dump analysis.
- [ ] Cache stampede prevention.
- [ ] Incident troubleshooting.

---

# Part 12 – Official References

1. [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
2. [Caffeine Wiki](https://github.com/ben-manes/caffeine/wiki)
3. [Caffeine – Eviction](https://github.com/ben-manes/caffeine/wiki/Eviction)
4. [Caffeine – Refresh](https://github.com/ben-manes/caffeine/wiki/Refresh)
5. [Caffeine – Population](https://github.com/ben-manes/caffeine/wiki/Population)
6. [Spring Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)
7. [Micrometer Documentation](https://docs.micrometer.io/)

---

# Part 13 – Next Chapter

# Chapter 26 – Practical Caffeine Cache Projects

Final chapter mein hum practical projects implement karenge:

1. Standalone Caffeine Cache Application.
2. Spring Boot + Caffeine.
3. Product Cache with PostgreSQL.
4. Cache Statistics and Monitoring.
5. Caffeine + Redis L1/L2.
6. Kafka-Based Cache Invalidation.
7. Production-Style Caching Architecture.
