# Chapter 07: Caffeine Cache Configuration

## 1. Introduction

Caffeine cache create karne ke liye hum `Caffeine.newBuilder()` use karte hain.

Builder pattern ke through hum cache ka behavior configure kar sakte hain.

Example:

```java
Cache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfterWrite(Duration.ofMinutes(10))
                .recordStats()
                .build();
```

Is configuration mein:

- Maximum 10,000 entries configure hain.
- Write ke 10 minutes baad entries expire hongi.
- Cache statistics enabled hain.

Production mein bina configuration ke cache create karna generally avoid karna chahiye.

---

## 2. Caffeine Builder

Caffeine Builder cache configuration define karta hai.

```java
Caffeine<Object, Object> builder = Caffeine.newBuilder();
```

Commonly used configuration methods:

| Method | Purpose |
|---|---|
| `initialCapacity()` | Initial internal capacity |
| `maximumSize()` | Maximum entry count |
| `maximumWeight()` | Maximum configured weight |
| `weigher()` | Entry weight calculate karna |
| `expireAfterWrite()` | Write-based expiration |
| `expireAfterAccess()` | Access-based expiration |
| `refreshAfterWrite()` | Refresh eligibility configure karna |
| `recordStats()` | Cache statistics enable karna |
| `executor()` | Asynchronous tasks ke liye executor configure karna |
| `ticker()` | Time measurement source configure karna |
| `build()` | Cache create karna |

Ab in methods ko individually samajhte hain.

---

## 3. initialCapacity()

`initialCapacity()` cache ki initial internal capacity configure karta hai.

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .initialCapacity(100)
                .build();
```

Iska matlab Caffeine initial capacity 100 entries ke liye optimize kar sakta hai.

Important:

- Yeh maximum cache size nahi hai.
- Yeh guaranteed memory allocation nahi hai.
- Cache zarurat ke according grow kar sakta hai.

### initialCapacity vs maximumSize

| initialCapacity | maximumSize |
|---|---|
| Initial internal capacity hint | Maximum entry count |
| Growth optimization | Capacity restriction |
| Hard limit nahi | Configured limit |

Use case:

Agar application ko expected hai ki starting mein cache mein approximately 500 entries hongi, toh initial capacity configure karna useful ho sakta hai.

---

## 4. maximumSize()

`maximumSize()` cache mein maximum number of entries configure karta hai.

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(1_000)
                .build();
```

Is example mein cache maximum 1,000 entries maintain karega.

Conceptual example:

```text
Maximum Size = 3

Current Cache:
A | B | C

New Entry:
D

Capacity Management:
Existing entries mein se suitable entry evict ho sakti hai.
```

Important:

- `maximumSize()` entries count control karta hai.
- Yeh MB ya GB mein memory configure nahi karta.
- Caffeine eviction policy ke through capacity manage karta hai.

### Production Example

```java
Cache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .build();
```

Product cache mein maximum 10,000 entries configure ki gayi hain.

Actual memory consumption product object ke size aur JVM overhead par depend karega.

---

## 5. maximumWeight()

Agar entries ka size approximately same nahi hai, toh `maximumWeight()` use kar sakte hain.

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumWeight(100_000)
                .weigher((Long key, Product product) ->
                        product.name().length())
                .build();
```

Yahan:

- Maximum configured weight = 100,000
- Har product ka weight = Product name ki length

Example:

| Product | Name Length | Weight |
|---|---:|---:|
| Laptop | 6 | 6 |
| Keyboard | 8 | 8 |
| Monitor | 7 | 7 |

Important:

`maximumWeight()` ko bytes mat samajhna.

Caffeine automatically Java object ka exact memory footprint calculate nahi karta. Weight application-defined hota hai.

### maximumSize vs maximumWeight

| maximumSize | maximumWeight |
|---|---|
| Entry count based | Application-defined weight based |
| Simple configuration | Weigher required |
| Similar-sized entries ke liye useful | Variable-sized entries ke liye useful |

**Important:** Ek cache mein `maximumSize()` aur `maximumWeight()` dono configure nahi karne chahiye. Dono alternative capacity policies hain.

---

## 6. expireAfterWrite()

Entry ke last write ke baad configured duration complete hone par entry expire ho jaati hai.

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .expireAfterWrite(Duration.ofMinutes(10))
                .build();
```

Example:

```text
10:00 AM -> Entry written
10:05 AM -> Entry accessed
10:10 AM -> Entry expiration eligibility
```

Read karne se expiration timer reset nahi hota.

Use cases:

- Product details
- Configuration data
- Reference data
- Frequently updated business information

---

## 7. expireAfterAccess()

Entry ke last access ke baad configured duration tak access nahi hota toh entry expire ho jaati hai.

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .expireAfterAccess(Duration.ofMinutes(10))
                .build();
```

Example:

```text
10:00 AM -> Entry written
10:05 AM -> Entry accessed
10:14 AM -> Entry accessed
10:24 AM -> Inactivity expiration eligibility
```

Har access inactivity timer ko reset karta hai.

Use cases:

- User session-like temporary data
- Recently used reference objects
- Frequently accessed local data

Note: Caffeine cache ko automatically distributed session store mat samajhna. Multiple application instances mein local entries alag hongi.

---

## 8. refreshAfterWrite()

`refreshAfterWrite()` entry ko refresh ke liye eligible banata hai.

```java
LoadingCache<Long, Product> cache =
        Caffeine.newBuilder()
                .refreshAfterWrite(Duration.ofMinutes(5))
                .build(key -> productRepository.findById(key)
                        .orElseThrow());
```

Important behavior:

1. Entry write hoti hai.
2. Configured duration pass hone ke baad entry refresh-eligible hoti hai.
3. Agla access refresh trigger kar sakta hai.
4. Refresh ke dauran old value serve ho sakti hai.
5. Successful refresh ke baad new value cache mein aa jaati hai.

**Important:** `refreshAfterWrite()` scheduled background refresh timer nahi hai. Entry eligible hone ke baad access refresh trigger karta hai.

### Refresh vs Expiration

| refreshAfterWrite | expireAfterWrite |
|---|---|
| Entry refresh eligible hoti hai | Entry expire hoti hai |
| Old value refresh ke dauran serve ho sakti hai | Expired entry normal lookup mein available nahi hoti |
| LoadingCache/AsyncLoadingCache use case | Cache aur LoadingCache dono mein use ho sakta hai |

Dono ko combine bhi kar sakte hain:

```java
LoadingCache<Long, Product> cache =
        Caffeine.newBuilder()
                .refreshAfterWrite(Duration.ofMinutes(5))
                .expireAfterWrite(Duration.ofMinutes(15))
                .build(key -> productRepository.findById(key)
                        .orElseThrow());
```

Yahan refresh aur expiration alag responsibilities perform karte hain.

---

## 9. recordStats()

Cache statistics enable karne ke liye:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .recordStats()
                .build();
```

Statistics retrieve karna:

```java
CacheStats stats = cache.stats();

System.out.println("Hits: " + stats.hitCount());
System.out.println("Misses: " + stats.missCount());
System.out.println("Hit Rate: " + stats.hitRate());
System.out.println("Evictions: " + stats.evictionCount());
```

Important metrics:

| Metric | Meaning |
|---|---|
| hitCount | Cache hits |
| missCount | Cache misses |
| hitRate | Hit ratio |
| evictionCount | Evicted entries |
| loadSuccessCount | Successful loads |
| loadFailureCount | Failed loads |
| totalLoadTime | Total loading time |

Agar `recordStats()` configure nahi kiya, toh statistics collection enabled nahi hoti aur stats methods meaningful runtime counters provide nahi karte.

Production monitoring mein in metrics ko Micrometer/Prometheus ke saath integrate kiya ja sakta hai.

---

## 10. executor()

Caffeine asynchronous operations ke liye executor configure karne deta hai.

Example:

```java
ExecutorService executor =
        Executors.newFixedThreadPool(4);

AsyncLoadingCache<Long, Product> cache =
        Caffeine.newBuilder()
                .executor(executor)
                .buildAsync(key ->
                        productRepository.findById(key)
                                .orElseThrow()
                );
```

Is example mein configured executor asynchronous loading task execute karne ke liye use hota hai.

Important:

- Executor threads ki capacity carefully choose karo.
- Database connection pool aur executor size ko coordinate karo.
- Blocking database operations ko blindly common pool par execute mat karo.
- Application shutdown par custom executor ko properly close karo.

Is topic ko Async Caching chapter mein detail se cover karenge.

---

## 11. ticker()

`ticker()` time measurement source configure karne ke liye use hota hai.

Testing mein iska use especially useful hai.

```java
Ticker ticker = Ticker.systemTicker();

Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .ticker(ticker)
                .expireAfterWrite(Duration.ofMinutes(5))
                .build();
```

Default behavior mein Caffeine system ticker use karta hai.

Custom ticker se tests mein time advance karke expiration behavior verify kar sakte hain.

### Testing Example

```java
FakeTicker ticker = new FakeTicker();

Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .ticker(ticker)
                .expireAfterWrite(Duration.ofMinutes(5))
                .build();

cache.put(101L, new Product(101L, "Laptop", 75000));

ticker.advance(Duration.ofMinutes(6));

cache.cleanUp();

assertNull(cache.getIfPresent(101L));
```

`FakeTicker` ko test implementation ke roop mein provide karna hoga, ya project mein available testing utility use karni hogi. Yeh production Caffeine API ka built-in concrete class assume nahi karna hai.

---

## 12. Combined Cache Configuration

Ab hum multiple configuration options combine karte hain.

```java
Cache<Long, Product> productCache =
        Caffeine.newBuilder()

                // Maximum number of entries
                .maximumSize(10_000)

                // Expire entries after 15 minutes from write
                .expireAfterWrite(Duration.ofMinutes(15))

                // Enable cache statistics
                .recordStats()

                // Create cache
                .build();
```

Yeh ek simple bounded cache configuration hai.

### Configuration Breakdown

| Setting | Value | Purpose |
|---|---|---|
| maximumSize | 10,000 | Capacity control |
| expireAfterWrite | 15 minutes | Time-based expiration |
| recordStats | Enabled | Monitoring |

Production mein actual values workload aur business requirements ke according tune karni hongi.

---

## 13. Spring Boot Configuration

Spring Boot application mein Caffeine configuration ko dedicated configuration class mein rakh sakte hain.

### CacheConfig.java

```java
package com.example.caffeine.config;

import com.github.benmanes.caffeine.cache.Caffeine;
import org.springframework.cache.CacheManager;
import org.springframework.cache.caffeine.CaffeineCacheManager;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.cache.annotation.EnableCaching;

import java.time.Duration;

@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public CacheManager cacheManager() {

        CaffeineCacheManager cacheManager =
                new CaffeineCacheManager("products");

        cacheManager.setCaffeine(
                Caffeine.newBuilder()
                        .maximumSize(10_000)
                        .expireAfterWrite(Duration.ofMinutes(15))
                        .recordStats()
        );

        return cacheManager;
    }
}
```

Yahan:

- `@Configuration` Spring configuration class define karta hai.
- `@EnableCaching` Spring caching infrastructure enable karta hai.
- `CaffeineCacheManager` Caffeine-backed Spring Cache manager provide karta hai.
- `setCaffeine()` Caffeine builder configuration set karta hai.

Is configuration mein `products` naam ka cache explicitly register kiya gaya hai.

Spring Boot version aur Spring Framework API ke according exact integration verify karna zaroori hai.

---

## 14. Configuration Best Practices

1. Cache ke liye maximum capacity define karo.
2. TTL business freshness requirement ke according choose karo.
3. `maximumSize()` ko memory limit mat samjho.
4. `maximumWeight()` tabhi use karo jab meaningful weigher define kar sako.
5. `expireAfterWrite()` aur `expireAfterAccess()` ka difference samjho.
6. `refreshAfterWrite()` ko scheduled refresh mat samjho.
7. Statistics enable karke hit ratio monitor karo.
8. Custom executor use karte waqt thread limits define karo.
9. Testing mein custom ticker use karo.
10. Cache configuration ko environment-specific properties se externalize karne par consider karo.

---

## 15. Interview Questions

### Q1. What is the difference between initialCapacity and maximumSize?

`initialCapacity` initial internal sizing hint hai, jabki `maximumSize` cache entries ki maximum configured count define karta hai.

### Q2. What is the difference between maximumSize and maximumWeight?

`maximumSize` entry count control karta hai. `maximumWeight` application-defined weight ke basis par capacity control karta hai.

### Q3. Does refreshAfterWrite refresh entries automatically in the background?

Nahi. Entry refresh-eligible hoti hai aur subsequent access refresh trigger kar sakta hai.

### Q4. Why do we use recordStats()?

Cache hits, misses, evictions aur loading behavior measure karne ke liye.

### Q5. What is the purpose of ticker()?

Time measurement source customize karne ke liye, especially expiration testing mein.

### Q6. What is the purpose of executor()?

Asynchronous cache operations ke liye executor configure karna.

### Q7. Can maximumSize and maximumWeight be used together?

Nahi. Dono alternative capacity policies hain.

---

## 16. Practical Checklist

- [ ] Caffeine Builder samjha
- [ ] initialCapacity() implement kiya
- [ ] maximumSize() implement kiya
- [ ] maximumWeight() aur weigher() samjha
- [ ] expireAfterWrite() implement kiya
- [ ] expireAfterAccess() implement kiya
- [ ] refreshAfterWrite() samjha
- [ ] recordStats() implement kiya
- [ ] executor() samjha
- [ ] ticker() samjha
- [ ] Combined configuration banayi
- [ ] Spring Boot CacheManager configuration samjhi

---

## 17. Official References

- [Caffeine GitHub](https://github.com/ben-manes/caffeine)
- [Caffeine User Guide](https://github.com/ben-manes/caffeine/wiki)
- [Caffeine API Documentation](https://javadoc.io/doc/com.github.ben-manes.caffeine/caffeine/latest/)
- [Caffeine Eviction](https://github.com/ben-manes/caffeine/wiki/Eviction)
- [Caffeine Refresh](https://github.com/ben-manes/caffeine/wiki/Refresh)

---

## 18. Next Chapter

**Chapter 08 – Caffeine Eviction Policies**

Next chapter mein hum detail mein samjhenge:

- Eviction kya hota hai?
- Why eviction is required
- LRU
- LFU
- FIFO
- Window TinyLFU
- Caffeine eviction mechanism
- maximumSize vs maximumWeight
- Cache pollution
- Production eviction strategies
- Practical eviction experiments
