# Chapter 17 – Refresh and Reload Strategies in Caffeine

## 1. Introduction to Refresh and Reload

Caffeine mein cache data ko fresh rakhne ke liye do important mechanisms hain:

1. Expiration
2. Refresh

Dono ka purpose alag hai.

Maan lo humare paas Product ID `101` hai.

```text
Database Price = 50000
Cache Price    = 50000
```

Database mein price update hoti hai:

```text
Database Price = 55000
Cache Price    = 50000
```

Ab hum chahte hain ki cache automatically fresh data load kar sake.

Yahan refresh strategy useful hoti hai.

### Refresh ka purpose

- Existing cached value ko reload karna.
- Frequently accessed data fresh rakhna.
- Cache miss avoid karna during successful refresh.
- Expensive database reads ko controlled manner mein perform karna.

---

## 2. Expiration vs Refresh

Ye dono concepts confuse nahi karne hain.

### Expiration

Entry expire hone ke baad normal cache lookup us value ko available nahi karata.

```java
Caffeine.newBuilder()
        .expireAfterWrite(Duration.ofMinutes(10));
```

### Refresh

Existing entry ko reload karne ki eligibility configure karta hai.

```java
Caffeine.newBuilder()
        .refreshAfterWrite(Duration.ofMinutes(5));
```

### Comparison

| Feature | Expiration | Refresh |
|---|---|---|
| Purpose | Entry ko expire karna | Entry ko reload karna |
| Old value | Expired hone par unavailable | Successful refresh tak serve ho sakti hai |
| Trigger | Configured time/access policy | Access ke through refresh eligibility |
| Loader required | No | Yes |
| Database reload | Next cache miss par | Refresh operation ke through |

**Important:** `refreshAfterWrite()` aur `expireAfterWrite()` same behavior provide nahi karte.

---

## 3. Understanding refreshAfterWrite()

Caffeine ka `refreshAfterWrite()` entry ko specified duration ke baad refresh ke liye eligible banata hai.

Example:

```java
LoadingCache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .refreshAfterWrite(Duration.ofMinutes(5))
                .build(this::loadProduct);
```

Meaning:

- Product cache mein load hua.
- 5 minutes ke baad entry refresh ke liye eligible hogi.
- Us entry ka next access refresh trigger kar sakta hai.
- Refresh ke dauran old value serve ki ja sakti hai.
- Successful refresh ke baad new value available hogi.

### 3.1 Execution Timeline

```text
10:00 AM
Product loaded
Price = 50000
       |
       v
10:05 AM
Refresh eligible
       |
       v
10:06 AM
Next access triggers refresh
       |
       +------------------+
       |                  |
       v                  v
Old value served    Loader executes
Price = 50000       Database read
                         |
                         v
                    New value
                    Price = 55000
                         |
                         v
                   Cache updated
```

**Important:** `refreshAfterWrite()` scheduled background timer nahi hai. Ye next access par refresh trigger karne wali policy hai.

Agar entry ko koi access hi nahi karta, toh sirf refresh duration pass hone se loader automatically execute nahi hota.

---

## 4. Basic refreshAfterWrite() Example

### Product Model

```java
public record Product(
        Long id,
        String name,
        double price
) {}
```

### LoadingCache

```java
LoadingCache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .refreshAfterWrite(Duration.ofMinutes(5))
                .build(this::loadProduct);
```

### Loader

```java
private Product loadProduct(Long id) {

    System.out.println("Loading product: " + id);

    return repository.findById(id)
            .orElseThrow();
}
```

### Usage

```java
Product product = productCache.get(101L);
```

Agar entry refresh ke liye eligible hai, toh access refresh trigger kar sakta hai.

---

## 5. Understanding LoadingCache.refresh()

`refreshAfterWrite()` automatic eligibility-based refresh mechanism hai.

Lekin Caffeine explicit refresh operation bhi provide karta hai.

```java
productCache.refresh(101L);
```

Iska purpose specific key ko refresh karna hai.

### Example

```java
public void refreshProduct(Long id) {

    productCache.refresh(id);
}
```

### refresh() vs refreshAfterWrite()

| Feature | refresh() | refreshAfterWrite() |
|---|---|---|
| Trigger | Explicit method call | Eligible entry ka access |
| Key | Explicit key | Accessed key |
| Purpose | On-demand refresh | Access-triggered refresh |
| Loader | Required | Required |

**Important:** `refresh()` ko call karne ka matlab ye nahi hai ki database aur cache atomic transaction mein update ho jayenge.

---

## 6. Refresh During Loading

Maan lo cache mein existing value hai:

```text
Product 101
Price = 50000
```

Ab refresh trigger hota hai.

Database se new value load ho rahi hai:

```text
Product 101
Price = 55000
```

Refresh complete hone tak existing value available reh sakti hai.

Conceptual flow:

```text
             Cache Access
                  |
                  v
          Refresh Eligible?
                  |
                  v
          Start Refresh
                  |
          +-------+-------+
          |               |
          v               v
    Return Old Value   Load New Value
                          |
                          v
                    Refresh Success?
                          |
                          v
                    Replace Old Value
```

Is behavior ka benefit hai ki successful refresh ke dauran application old cached value serve kar sakti hai.

Lekin old value serve hone ka matlab temporary staleness possible hai.

---

## 7. Refresh Failure Handling

Production mein refresh fail bhi ho sakta hai.

Reasons:

- Database unavailable.
- Network failure.
- Query timeout.
- Connection pool exhaustion.
- Loader exception.

Example:

```java
private Product loadProduct(Long id) {

    return repository.findById(id)
            .orElseThrow(() ->
                    new RuntimeException("Product not found")
            );
}
```

Agar refresh ke waqt loader fail hota hai, toh existing old value ko refresh failure ke karan automatically replace nahi kiya jata; Caffeine refresh failure handle karta hai aur failure report karta hai.

### Custom Failure Handling

```java
private Product loadProduct(Long id) {

    try {

        return repository.findById(id)
                .orElseThrow();

    } catch (Exception exception) {

        log.error(
                "Product refresh failed for ID: {}",
                id,
                exception
        );

        throw exception;
    }
}
```

Production mein:

- Failure logging.
- Refresh latency metrics.
- Database timeout.
- Retry policy.
- Alerting.
- Stale value serving policy.

define karni chahiye.

**Caution:** Har refresh failure par aggressive retry karna database overload ko aur badha sakta hai.

---

## 8. Custom Reload Strategy

Caffeine ke `CacheLoader` mein custom reload logic implement kar sakte hain.

`reload()` ka use refresh ke time loading behavior customize karne ke liye hota hai.

Example:

```java
LoadingCache<Long, Product> productCache =
        Caffeine.newBuilder()
                .refreshAfterWrite(Duration.ofMinutes(5))
                .build(new CacheLoader<Long, Product>() {

                    @Override
                    public Product load(Long id) {

                        return repository.findById(id)
                                .orElseThrow();
                    }

                    @Override
                    public CompletableFuture<Product> asyncReload(
                            Long id,
                            Product oldValue,
                            Executor executor
                    ) {

                        return CompletableFuture.supplyAsync(
                                () -> repository.findById(id)
                                        .orElseThrow(),
                                executor
                        );
                    }
                });
```

Yahan `asyncReload()` refresh ke liye asynchronous loading strategy provide karta hai.

### load() vs asyncReload()

| Method | Purpose |
|---|---|
| `load()` | Initial cache miss loading |
| `asyncReload()` | Existing entry refresh/reload |

**Important:** `asyncReload()` ko Caffeine `CacheLoader` API ke context mein samjho. Selected Caffeine version ke API contract ke against method signature verify karna zaroori hai.

---

## 9. Refresh with AsyncLoadingCache

Caffeine asynchronous loading bhi support karta hai.

Example:

```java
AsyncLoadingCache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .refreshAfterWrite(Duration.ofMinutes(5))
                .buildAsync(id ->
                        CompletableFuture.supplyAsync(
                                () -> repository.findById(id)
                                        .orElseThrow()
                        )
                );
```

Usage:

```java
CompletableFuture<Product> future =
        productCache.get(101L);
```

### Async Refresh Flow

```text
             Request
                |
                v
          Async Cache Lookup
                |
                v
          Refresh Eligible?
                |
                v
          Start Async Refresh
                |
          +-----+------+
          |            |
          v            v
    Old Future     New Loading Future
          |            |
          v            v
     Old Value      New Value
                       |
                       v
                 Cache Updated
```

Asynchronous refresh mein future-based loading semantics important hain.

Production mein executor, database connection pool aur exception handling configure karna zaroori hai.

---

## 10. Refresh vs Cache Invalidation

Refresh aur invalidation bhi different operations hain.

### Refresh

Existing value ko fresh value se replace karne ki koshish karta hai.

```java
productCache.refresh(101L);
```

### Invalidation

Existing value remove karta hai.

```java
productCache.invalidate(101L);
```

### Comparison

| Feature | Refresh | Invalidation |
|---|---|---|
| Existing entry | Refresh ke dauran available ho sakti hai | Remove hoti hai |
| Database loading | Refresh loader execute karta hai | Next read par loader execute hota hai |
| Old value | Successful reload tak serve ho sakti hai | Normal lookup mein available nahi |
| Use case | Frequently accessed data | Data change ke baad stale entry remove |

### Kab kya use karein?

Refresh use karo jab:

- Stale data temporarily acceptable ho.
- Frequently accessed data ko fresh rakhna ho.
- Old value serve karna useful ho.

Invalidation use karo jab:

- Update ke baad old entry serve nahi karni.
- Delete operation hua ho.
- Next read par authoritative database lookup karna ho.

Strict consistency ke liye refresh ko automatic solution mat samjho.

---

## 11. Combining Refresh and Expiration

Caffeine mein refresh aur expiration ko saath configure kar sakte hain.

Example:

```java
LoadingCache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .refreshAfterWrite(Duration.ofMinutes(5))
                .expireAfterWrite(Duration.ofMinutes(15))
                .build(this::loadProduct);
```

Meaning:

- 5 minutes ke baad entry refresh ke liye eligible hogi.
- Access refresh trigger kar sakta hai.
- 15 minutes ke baad entry expire ho jayegi, agar usse pehle successful refresh ne write time reset nahi kiya.

### Timeline

```text
10:00 AM -> Product loaded
10:05 AM -> Refresh eligible
10:06 AM -> Access triggers refresh
10:06 AM -> Successful refresh
10:11 AM -> New refresh eligibility
```

Agar refresh trigger nahi hua aur expiration time aa gaya, toh entry expire ho sakti hai.

**Important:** Expiration refresh ka replacement nahi hai. Expiration stale data serve hone ki upper lifetime boundary provide karne mein help karti hai.

---

## 12. Background Refresh Architecture

Agar requirement hai ki data fixed interval par refresh ho, chahe access ho ya na ho, toh `refreshAfterWrite()` alone sufficient nahi hai.

Iske liye scheduled task ya dedicated refresh worker design kar sakte hain.

Example:

```java
@Component
public class ProductRefreshScheduler {

    private final LoadingCache<Long, Product> productCache;

    public ProductRefreshScheduler(
            LoadingCache<Long, Product> productCache
    ) {
        this.productCache = productCache;
    }

    @Scheduled(fixedDelay = 300000)
    public void refreshPopularProducts() {

        List<Long> productIds = List.of(101L, 102L, 103L);

        for (Long id : productIds) {
            productCache.refresh(id);
        }
    }
}
```

Scheduler enable karna:

```java
@Configuration
@EnableScheduling
public class SchedulingConfig {
}
```

### Architecture

```text
        Spring Scheduler
               |
               v
       Popular Product IDs
               |
               v
       productCache.refresh()
               |
               v
          Caffeine Loader
               |
               v
           Database
               |
               v
          Cache Updated
```

### Production Considerations

- Har application instance par scheduler run ho sakta hai.
- Multiple instances duplicate refresh requests generate kar sakti hain.
- Popular keys ka selection carefully karo.
- Refresh concurrency limit rakho.
- Database load monitor karo.
- Distributed scheduler ya leader election consider karo, agar single refresh owner required ho.

---

## 13. Refresh Strategy for Different Data Types

| Data Type | Suggested Strategy |
|---|---|
| Product catalog | Refresh + TTL |
| Product price | Short TTL + explicit invalidation |
| User profile | Update/invalidation |
| Static configuration | Scheduled refresh |
| Frequently accessed categories | Refresh after write |
| Deleted records | Explicit invalidation |
| Financial balances | Avoid relying on stale local cache |

Financial balances jaise correctness-critical data ko stale local cache se serve karna risky ho sakta hai. Strong consistency requirements ko separately design karna chahiye.

---

## 14. Common Production Mistakes

| Mistake | Problem | Better Approach |
|---|---|---|
| Assuming refresh is scheduled | Quiet keys never refresh | Use scheduler if required |
| Confusing refresh and expiration | Incorrect stale-data expectations | Understand separate policies |
| No refresh failure monitoring | Old values remain unnoticed | Metrics and alerts |
| Aggressive refresh scheduling | Database overload | Limit refresh concurrency |
| Refreshing every key | Unnecessary DB traffic | Refresh popular/required keys |
| Ignoring multiple instances | Duplicate refresh operations | Distributed coordination if needed |
| Using refresh for strict consistency | Stale values may be served | Explicit invalidation or stronger consistency |
| No expiration fallback | Old entries may remain available | Configure suitable expiry policy |

---

## 15. Practical Lab – Refresh Behavior

### Step 1: Create a Mutable Test Repository

```java
@Component
public class ProductRepositorySimulator {

    private final AtomicReference<Product> product =
            new AtomicReference<>(
                    new Product(101L, "Laptop", 50000)
            );

    public Product findById(Long id) {

        return product.get();
    }

    public void updatePrice(double price) {

        Product old = product.get();

        product.set(
                new Product(
                        old.id(),
                        old.name(),
                        price
                )
        );
    }
}
```

### Step 2: Configure Cache

```java
LoadingCache<Long, Product> cache =
        Caffeine.newBuilder()
                .refreshAfterWrite(Duration.ofSeconds(5))
                .expireAfterWrite(Duration.ofMinutes(1))
                .build(repository::findById);
```

### Step 3: Load Initial Value

```java
Product first = cache.get(101L);

System.out.println(first.price());
```

Expected:

```text
50000.0
```

### Step 4: Update Repository

```java
repository.updatePrice(55000);
```

### Step 5: Trigger Refresh

Wait until refresh eligibility, then access:

```java
Product oldOrNew = cache.get(101L);

System.out.println(oldOrNew.price());
```

Refresh may execute asynchronously. The first access can return the old value.

### Step 6: Verify Updated Value

Refresh completion ke baad:

```java
Product refreshed = cache.get(101L);

System.out.println(refreshed.price());
```

Expected eventually:

```text
55000.0
```

**Testing tip:** Production tests mein `Thread.sleep()` par depend mat karo. Controlled `Ticker`, deterministic loader aur future completion synchronization use karo.

---

## 16. Interview Questions

**Q1. What is refreshAfterWrite()?**

It makes an entry eligible for refresh after a configured duration. The next access can trigger the refresh.

**Q2. Is refreshAfterWrite a scheduled refresh?**

No. It is access-triggered, not a timer-based scheduled refresh.

**Q3. Difference between refresh and expiration?**

Refresh reloads an existing entry; expiration makes the entry unavailable through normal cache lookup.

**Q4. What is LoadingCache.refresh()?**

It explicitly requests a refresh for a specified key.

**Q5. Can old data be served during refresh?**

Yes. The old value can remain available while a refresh is in progress.

**Q6. What happens if refresh fails?**

The previous value is generally retained, and the refresh failure is reported.

**Q7. Can refreshAfterWrite and expireAfterWrite be combined?**

Yes. They provide separate refresh eligibility and expiration policies.

**Q8. Does refresh happen if nobody accesses the key?**

No. `refreshAfterWrite()` alone does not schedule refreshes for idle entries.

**Q9. How do you implement periodic background refresh?**

Use a scheduled task or dedicated worker that explicitly calls refresh for selected keys.

**Q10. Should financial balances use stale-while-refresh behavior?**

Not without a carefully defined consistency guarantee. Correctness-critical data may require an authoritative read strategy.

---

## 17. Chapter 17 – Practical Checklist

### Fundamentals
- [ ] Understand refresh vs expiration.
- [ ] Understand `refreshAfterWrite()`.
- [ ] Understand `LoadingCache.refresh()`.

### Implementation
- [ ] Configure refresh policy.
- [ ] Implement loader.
- [ ] Implement custom reload logic.
- [ ] Implement AsyncLoadingCache refresh.
- [ ] Combine refresh and expiration.

### Advanced
- [ ] Handle refresh failure.
- [ ] Implement scheduled refresh.
- [ ] Understand old-value serving.
- [ ] Test refresh completion.
- [ ] Understand refresh eligibility behavior.

### Production
- [ ] Monitor refresh failures.
- [ ] Monitor refresh duration.
- [ ] Control refresh concurrency.
- [ ] Avoid unnecessary database loads.
- [ ] Handle multi-instance scheduling.
- [ ] Define stale-data acceptance limits.

---

## 18. References

- [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
- [Caffeine Wiki](https://github.com/ben-manes/caffeine/wiki)
- [Caffeine CacheLoader API](https://javadoc.io/doc/com.github.ben-manes.caffeine/caffeine/latest/com.github.benmanes.caffeine/com/github/benmanes/caffeine/cache/CacheLoader.html)
- [Spring Scheduling Documentation](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)

---

## 19. Next Chapter

# Chapter 18 – Caffeine Statistics and Monitoring

Next chapter mein hum cover karenge:

- `recordStats()`
- Cache hit and miss
- Hit rate and miss rate
- Eviction count
- Load success and failure
- Load duration
- Caffeine CacheStats
- Micrometer integration
- Prometheus metrics
- Grafana dashboards
- Production cache monitoring
