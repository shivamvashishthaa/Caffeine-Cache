# Chapter 23 – Caffeine Cache Best Practices

## 1. Introduction

Caffeine ek high-performance in-memory caching library hai. Lekin production application mein sirf cache add kar dena performance improvement ki guarantee nahi hai.

Incorrect cache design se ye problems aa sakti hain:

- Stale data.
- Excessive heap memory usage.
- High garbage collection pressure.
- Database overload after cache expiration.
- Cache stampede.
- Inconsistent data across application instances.
- Unnecessary cache misses.
- Difficult debugging and monitoring.

Is chapter mein hum Caffeine ke production-level design principles aur best practices samjhenge.

## 2. Choose the Right Data for Caching

Har database query ka result cache karna zaroori nahi hai.

Caching ke liye data select karte waqt ye factors consider karo:

| Factor | Caching Suitability |
|---|---|
| Frequently accessed | High |
| Expensive database query | High |
| Rarely updated | High |
| Frequently changing | Carefully evaluate |
| User-specific sensitive data | Strict isolation required |
| Large object graph | Memory analysis required |
| One-time access | Usually low |

### Example: E-commerce Application

| Data | Cache Decision | Reason |
|---|---|---|
| Product details | Yes | Frequently accessed |
| Product categories | Yes | Changes less frequently |
| Product configuration | Yes | Repeated reads |
| Shopping cart | Depends | User-specific and frequently updated |
| Payment status | Carefully evaluate | Freshness and correctness critical |
| Inventory quantity | Carefully evaluate | Rapidly changing data |
| Static country list | Yes | Rarely changes |

**Important:** Payment aur inventory jaise critical data ko sirf cache se serve karna dangerous ho sakta hai. Authoritative state database ya suitable transactional system mein maintain honi chahiye.

## 3. Always Configure a Cache Size Limit

Unbounded cache production mein memory problem create kar sakta hai.

Avoid:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .build();
```

Better:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .build();
```

### Why maximumSize?

Suppose application mein millions of unique product IDs request ho rahe hain.

Without a capacity limit:

```text
New Request
    |
    v
New Cache Entry
    |
    v
More Heap Usage
    |
    v
Memory Pressure
    |
    v
Possible OutOfMemoryError
```

`maximumSize()` entries ki count limit karta hai.

Lekin dhyan rahe:

- 10,000 entries ka matlab 10,000 bytes nahi hai.
- Har entry ka memory footprint different ho sakta hai.
- Object ke andar referenced objects bhi heap memory consume karte hain.

### Production Recommendation

Initial cache capacity workload aur heap profiling ke basis par decide karo. Guess karke large limit configure mat karo.

## 4. Use maximumWeight for Variable-Sized Entries

Agar cached values ka size significantly different hai, toh `maximumWeight()` consider karo.

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumWeight(100_000)
                .weigher((Long id, Product product) ->
                        estimateWeight(product)
                )
                .build();
```

Example weight calculation:

```java
private int estimateWeight(Product product) {

    int weight = 1;

    weight += product.name().length();

    return weight;
}
```

Ye example logical weight calculate karta hai, actual JVM object bytes nahi.

### Important Rules

- Weight non-negative hona chahiye.
- Weigher lightweight hona chahiye.
- Weight entry write/update ke time calculate hota hai.
- Mutable object change hone par weight automatically recalculate nahi hota.
- `maximumSize()` aur `maximumWeight()` ko ek saath competing capacity policies ke roop mein configure mat karo.

## 5. Select the Correct Expiration Policy

Caffeine mein expiration policy application ke data-access pattern ke according choose karo.

### 5.1 expireAfterWrite()

Entry create ya update hone ke baad configured duration par expire hoti hai.

```java
.expireAfterWrite(Duration.ofMinutes(10))
```

Use cases:

- Product details.
- Configuration.
- Reference data.
- Data jahan maximum age important hai.

### 5.2 expireAfterAccess()

Last access ke baad configured duration tak access na hone par entry expire hoti hai.

```java
.expireAfterAccess(Duration.ofMinutes(30))
```

Use cases:

- Inactive session-like local data.
- Frequently accessed temporary metadata.
- Workloads jahan idle entries remove karni hain.

### 5.3 Decision Table

| Requirement | Policy |
|---|---|
| Data maximum 10 minutes old ho | expireAfterWrite |
| Idle entries remove karni hain | expireAfterAccess |
| Entry-specific expiration | expireAfter(Expiry) |
| Old value serve karte hue refresh | refreshAfterWrite |

**Important:** `expireAfterAccess()` frequently accessed stale data ko continuously alive rakh sakta hai. Agar maximum data age important hai toh sirf access-based expiration use mat karo.

Caffeine ki static expiration policies aur variable `Expiry` policy ko ek saath configure karne ki compatibility selected API ke builder rules ke according verify karo. Conflicting expiration policies configure nahi karni chahiye.

## 6. Use Immutable Objects in Cache

Mutable objects cache consistency problems create kar sakte hain.

Avoid:

```java
public class Product {

    private Long id;
    private String name;
    private double price;

    // setters and getters
}
```

Agar same object multiple requests ko return hota hai aur koi component usko mutate kar deta hai, toh cached state unexpectedly change ho sakti hai.

Better:

```java
public record Product(
        Long id,
        String name,
        double price
) {}
```

### Benefits

- Accidental modification ka risk kam.
- Thread safety reasoning easier.
- Shared cache values predictable.
- Testing simpler.

**Note:** Immutable outer object ke andar mutable collection ya object reference ho toh complete object graph immutable nahi hota. Nested values bhi carefully design karo.

## 7. Define a Clear Cache Invalidation Strategy

Cache invalidation production caching ka sabse important part hai.

Suppose product database mein update hua:

```text
Database
   |
   v
Product Price Updated
   |
   v
Cache Still Contains Old Price
```

Agar invalidation nahi hui toh application stale data return kar sakti hai.

### 7.1 Cache-Aside Invalidation

```java
public Product updateProduct(Product product) {

    Product updated = repository.save(product);

    cache.invalidate(product.id());

    return updated;
}
```

Ye simple application-managed DB update followed by cache invalidation pattern hai.

Lekin DB commit aur cache invalidation ke beech process crash ho sakta hai. Distributed system mein is failure window ko separately handle karna zaroori hai.

### 7.2 Update Cache After Database Write

Alternative:

```java
public Product updateProduct(Product product) {

    Product updated = repository.save(product);

    cache.put(updated.id(), updated);

    return updated;
}
```

Is pattern mein bhi concurrent requests ke saath stale-read race possible hai.

### 7.3 Distributed Invalidation

Multiple instances mein:

```text
             Database
                 |
                 v
            Product Update
                 |
                 v
            Kafka Event
             /       \
            v         v
         App-1       App-2
            |         |
            v         v
        Caffeine  Caffeine
        Invalidate Invalidate
```

Har application instance ko invalidation event receive karna chahiye.

Kafka mein same consumer group ke consumers messages distribute karte hain; woh automatically har instance ko broadcast nahi karta. Har instance ke liye appropriate independent consumer groups ya broadcast-capable design chahiye.

## 8. Prevent Cache Stampede

Cache stampede tab hota hai jab ek popular key expire ya invalidate hone ke baad multiple requests ek saath database ko hit karti hain.

```text
          Cache Expired
                |
       +--------+--------+
       |        |        |
       v        v        v
    Request  Request  Request
       |        |        |
       v        v        v
       DB       DB       DB
```

Possible impact:

- Database CPU increase.
- Connection pool exhaustion.
- Response latency increase.
- Cascading failures.

### 8.1 Use Atomic Cache Loading

```java
Product product = cache.get(
        productId,
        id -> repository.findById(id)
);
```

Same Caffeine cache instance mein same key ke concurrent loading requests coordinate ho sakte hain.

Ye cross-JVM coordination nahi hai.

### 8.2 Use Refresh Strategy

```java
LoadingCache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .refreshAfterWrite(Duration.ofMinutes(5))
                .expireAfterWrite(Duration.ofMinutes(15))
                .build(repository::findById);
```

`refreshAfterWrite()` refresh eligibility set karta hai. Refresh access-triggered hota hai; ye automatic fixed-interval scheduler nahi hai.

### 8.3 Use TTL Jitter Where Appropriate

Agar bahut saari entries same time par load hoti hain, toh unki expiration timing stagger karne ke liye TTL jitter strategy use kar sakte hain.

Caffeine builder mein random TTL parameter directly nahi hota. Per-entry expiration implement karne ke liye `Expiry` consider kar sakte ho.

TTL jitter blindly apply mat karo. Maximum acceptable data age aur consistency requirements preserve honi chahiye.

## 9. Avoid Caching Sensitive or User-Isolated Data Incorrectly

Multi-user application mein cache key design bahut important hai.

Incorrect:

```java
cache.get(
        productId,
        id -> repository.findForUser(userId, id)
);
```

Agar key sirf product ID hai aur result user-specific hai, toh ek user ka data doosre user ko return ho sakta hai.

Better:

```java
record UserProductKey(
        Long userId,
        Long productId
) {}
```

Then:

```java
Cache<UserProductKey, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .build();
```

### Best Practices

- User-specific data ke liye user identity key ka part ho.
- Authorization checks cache hit par bhi enforce hon.
- Sensitive data retention policy consider karo.
- Logout/account change par relevant entries invalidate karo.
- Cache ko security boundary mat samjho.

## 10. Keep Cached Values Lightweight

JPA entities ko directly cache karna har situation mein good design nahi hota.

Problems:

- Lazy-loading issues.
- Detached entity behavior.
- Unexpected object graph retention.
- Serialization complexity.
- Memory usage.

Prefer immutable DTO:

```java
public record ProductCacheDto(
        Long id,
        String name,
        double price,
        String category
) {}
```

Repository result ko DTO mein convert karke cache karo.

## 11. Configure Cache Statistics

Production mein cache performance monitor karna important hai.

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .recordStats()
                .build();
```

Useful statistics:

| Metric | Meaning |
|---|---|
| hitCount | Cache hits |
| missCount | Cache misses |
| hitRate | Hit ratio |
| loadSuccessCount | Successful loads |
| loadFailureCount | Failed loads |
| totalLoadTime | Loader execution time |
| evictionCount | Eviction count |

### Hit Rate Formula

\[
HitRate = \frac{HitCount}{HitCount + MissCount}
\]

Example:

```text
Hits   = 900
Misses = 100

Hit Rate = 90%
```

High hit rate useful signal hai, lekin alone performance prove nahi karta.

Database query latency, cache lookup overhead, memory pressure aur stale-data risk bhi measure karo.

## 12. Monitor Cache Per Instance

Caffeine local cache hai.

Isliye har application instance ki cache statistics different ho sakti hain.

```text
App-1
  |
  +-- Caffeine Cache
  +-- Cache Metrics

App-2
  |
  +-- Caffeine Cache
  +-- Cache Metrics
```

Monitoring mein instance identity ya suitable low-cardinality labels include karo.

Avoid:
- Product ID as metric label.
- User ID as metric label.
- Unbounded dynamic cache keys as labels.

High-cardinality metrics monitoring backend ko overload kar sakti hain.

## 13. Handle Database Failure Carefully

Cache miss par database unavailable ho sakta hai.

```text
Request
   |
   v
Cache MISS
   |
   v
Database
   |
   v
Database Failure
```

Application ko clear failure behavior define karna chahiye.

Consider:

- Timeout.
- Circuit breaker.
- Retry with limits.
- Fallback policy.
- Stale data policy.
- Error monitoring.

### Stale-While-Revalidate Concept

Agar business requirement allow karti hai toh temporarily stale value serve karte hue fresh value load karne ka design consider kar sakte ho.

Lekin Caffeine ka `refreshAfterWrite()` behavior samjho: refresh eligible entry access par refresh hoti hai, aur refresh ke dauran old value serve ho sakti hai.

Ye universal fallback guarantee nahi hai. Failure aur expiry behavior separately test karo.

## 14. Avoid Over-Caching

Har data ko cache karne se application necessarily faster nahi hoti.

Example:

```text
Request
   |
   v
Cache Lookup
   |
   v
Cache MISS
   |
   v
Database Query
   |
   v
Cache Write
```

Agar data sirf ek baar access hota hai, toh cache lookup aur memory management ka overhead benefit se zyada ho sakta hai.

Cache wahi karo jahan repeated reads ya expensive computation ka meaningful benefit ho.

## 15. Production-Ready Configuration Example

Example configuration:

```java
@Configuration
public class CacheConfig {

    @Bean
    public Cache<Long, ProductCacheDto> productCache() {

        return Caffeine.newBuilder()

                // Maximum number of entries
                .maximumSize(10_000)

                // Maximum age after write
                .expireAfterWrite(
                        Duration.ofMinutes(15)
                )

                // Collect cache statistics
                .recordStats()

                .build();
    }
}
```

### Configuration Explanation

| Configuration | Purpose |
|---|---|
| maximumSize | Bound entry count |
| expireAfterWrite | Bound entry age |
| recordStats | Enable statistics |
| build | Create cache instance |

Ye starting configuration hai, universal production setting nahi.

Real values workload, heap budget, freshness requirement aur monitoring results ke basis par tune karni hongi.

## 16. Production Anti-Patterns

| Anti-Pattern | Problem | Better Practice |
|---|---|---|
| Unbounded cache | Heap growth | Capacity limit |
| Cache every query | Memory waste | Workload-based selection |
| No invalidation | Stale data | Explicit invalidation |
| Mutable cached objects | Unexpected mutation | Immutable DTO |
| Wrong cache key | Data leakage | Correct key design |
| Long TTL everywhere | Stale responses | Data-specific TTL |
| No metrics | Invisible behavior | Statistics and monitoring |
| Cache as database | Data loss risk | Database remains source of truth |
| Same consumer group for broadcast | Missed local invalidations | Independent groups or broadcast design |
| Unlimited retries | Database overload | Bounded retries and backoff |

## 17. Production Readiness Checklist

### Cache Design
- [ ] Cache-worthy data identify kiya.
- [ ] Cache key correctly designed hai.
- [ ] User isolation verified hai.
- [ ] Cached values immutable hain.
- [ ] Cached object graph lightweight hai.

### Capacity
- [ ] maximumSize or maximumWeight configured hai.
- [ ] Heap usage profile ki hai.
- [ ] Cache limits workload ke according selected hain.

### Expiration
- [ ] Correct expiration policy selected hai.
- [ ] Maximum acceptable data age defined hai.
- [ ] Refresh requirements evaluated hain.
- [ ] Expiration and invalidation behavior tested hai.

### Consistency
- [ ] Database remains authoritative.
- [ ] Update/delete invalidation implemented hai.
- [ ] Multi-instance invalidation considered hai.
- [ ] Duplicate and delayed events handled hain.
- [ ] Failure window documented hai.

### Reliability
- [ ] Database timeout configured hai.
- [ ] Retry policy bounded hai.
- [ ] Cache stampede risk evaluated hai.
- [ ] Redis/Kafka failures tested where applicable.

### Observability
- [ ] Cache statistics enabled hain.
- [ ] Hit/miss monitored hain.
- [ ] Load failures monitored hain.
- [ ] Evictions monitored hain.
- [ ] Heap and GC monitored hain.
- [ ] Metric cardinality controlled hai.

## 18. Interview Questions

### Q1. Why should Caffeine cache always have a size limit?

Because unlimited entries can grow heap usage and cause memory pressure or OutOfMemoryError.

### Q2. What is the difference between maximumSize and maximumWeight?

`maximumSize` limits entry count, whereas `maximumWeight` limits the aggregate application-defined weight.

### Q3. Why should we use immutable objects in cache?

They prevent accidental shared-state mutation and make concurrent access easier to reason about.

### Q4. What is cache stampede?

Multiple concurrent requests load the same missing or expired key, creating unnecessary backend load.

### Q5. Does Caffeine prevent cache stampede across multiple application instances?

No. Same-key loading coordination applies within a local cache instance, not across JVMs.

### Q6. Is a high cache hit rate always good?

No. It must be evaluated alongside latency, freshness, memory usage and backend load.

### Q7. Can Caffeine replace Redis?

Not for distributed shared state. Caffeine is local to each JVM, while Redis can provide a shared cache across instances.

### Q8. Should payment status be cached?

Only with carefully defined freshness and correctness requirements. Authoritative payment state should remain in a durable source of truth.

### Q9. What happens if database update succeeds but cache invalidation fails?

The cache can serve stale data. Reliable invalidation, retry and transactional outbox patterns can reduce this risk.

### Q10. Why should cache keys include user identity for user-specific data?

To prevent one user's cached result from being returned to another user.

## 19. Practical Exercises

### Exercise 1 – Capacity Planning

- Configure maximumSize.
- Insert different numbers of entries.
- Observe estimatedSize and eviction statistics.
- Compare heap behavior under different object sizes.

### Exercise 2 – Expiration Strategy

- Implement expireAfterWrite.
- Implement expireAfterAccess.
- Compare behavior using a controllable Ticker.

### Exercise 3 – Cache Invalidation

- Implement product update.
- Invalidate local cache.
- Verify fresh data on next read.

### Exercise 4 – Distributed Invalidation

- Run two application instances.
- Cache the same product in both.
- Publish an update event.
- Verify both local caches invalidate.

### Exercise 5 – Monitoring

- Enable recordStats.
- Export suitable Micrometer metrics.
- Build a Grafana dashboard.
- Observe hit rate, misses, evictions and load failures.

## 20. Official References

1. [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
2. [Caffeine Wiki – Eviction](https://github.com/ben-manes/caffeine/wiki/Eviction)
3. [Caffeine Wiki – Refresh](https://github.com/ben-manes/caffeine/wiki/Refresh)
4. [Caffeine Wiki – Population](https://github.com/ben-manes/caffeine/wiki/Population)
5. [Spring Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)
6. [Micrometer Documentation](https://docs.micrometer.io/)

## 21. Next Chapter

# Chapter 24 – Caffeine Troubleshooting and Production Issues

Next chapter mein hum real-world problems investigate karenge:

- Cache hit rate suddenly drop hona.
- High memory consumption.
- OutOfMemoryError.
- Cache stampede.
- Stale data.
- Database overload.
- Refresh failures.
- Slow cache loading.
- Unexpected eviction.
- Cache metrics troubleshooting.
- Production incident investigation.
