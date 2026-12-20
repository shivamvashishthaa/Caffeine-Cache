# Chapter 11 – Caffeine Loading Strategies

## 1. Introduction to Cache Loading

Cache loading ka matlab hai cache miss hone par required data ko kisi external source, jaise database, API ya service se load karke cache mein store karna.

Maan lo Product Service mein hum product details cache kar rahe hain.

User request:

```http
GET /api/products/101
```

Agar product cache mein available hai, toh cache se return kar denge.

Agar product cache mein available nahi hai, toh database se fetch karenge aur cache mein store kar denge.

Is process ko cache loading kehte hain.

### Basic Flow

```text
       Client Request
             |
             v
       Product Service
             |
             v
        Cache Lookup
             |
        +----+----+
        |         |
       HIT       MISS
        |         |
        v         v
   Return Data  Database
                  |
                  v
              Load Data
                  |
                  v
              Update Cache
                  |
                  v
              Return Data
```

---

## 2. Types of Caffeine Loading Strategies

Caffeine mein loading ke multiple approaches available hain.

| Strategy | API | Responsibility |
|---|---|---|
| Manual Loading | `put()` | Application loads and inserts data |
| Cache-Aside | `get(key, mappingFunction)` | Application supplies loader on lookup |
| Loading Cache | `LoadingCache` | Cache uses configured loader |
| Bulk Loading | `getAll()` + `loadAll()` | Multiple keys load together |
| Async Loading | `AsyncLoadingCache` | Loading happens asynchronously |

Is chapter mein synchronous loading strategies aur bulk loading ko detail mein cover karenge. Async loading ko Chapter 16 mein separately cover karenge.

---

## 3. Manual Cache Loading

Manual loading mein application khud decide karti hai:

1. Cache check karna hai.
2. Cache miss hone par database call karni hai.
3. Database result cache mein insert karna hai.
4. Result return karna hai.

### 3.1 Implementation

```java
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;

public class ProductService {

    private final Cache<Long, Product> cache;
    private final ProductRepository repository;

    public ProductService(
            Cache<Long, Product> cache,
            ProductRepository repository
    ) {
        this.cache = cache;
        this.repository = repository;
    }

    public Product getProduct(Long id) {

        Product product = cache.getIfPresent(id);

        if (product != null) {
            return product;
        }

        Product dbProduct = repository.findById(id);

        if (dbProduct != null) {
            cache.put(id, dbProduct);
        }

        return dbProduct;
    }
}
```

### 3.2 Advantages

- Simple implementation.
- Loading process par complete application control.
- Custom error handling possible.

### 3.3 Disadvantages

- Cache lookup aur loading logic manually manage karna padta hai.
- Concurrent requests mein same missing key ke liye multiple database calls ho sakti hain.
- Code duplication ka risk hota hai.

**Important:** Is implementation mein do concurrent requests ek hi missing key ko check karke dono database query execute kar sakti hain.

Is problem ko handle karne ke liye Caffeine ka atomic loading method use kar sakte hain.

---

## 4. Cache.get(key, mappingFunction)

Caffeine ka `get(key, mappingFunction)` cache loading ka convenient approach hai.

Agar key cache mein available hai, toh existing value return hoti hai.

Agar key missing hai, toh mapping function execute hota hai aur returned value cache mein store hoti hai.

### 4.1 Syntax

```java
cache.get(key, mappingFunction);
```

### 4.2 Practical Example

```java
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;

public class ProductService {

    private final Cache<Long, Product> cache;
    private final ProductRepository repository;

    public ProductService(
            ProductRepository repository
    ) {
        this.repository = repository;

        this.cache = Caffeine.newBuilder()
                .maximumSize(10_000)
                .build();
    }

    public Product getProduct(Long id) {

        return cache.get(
                id,
                key -> repository.findById(key)
        );
    }
}
```

### 4.3 Internal Flow

```text
             get(101)
                |
                v
           Cache Lookup
                |
          +-----+-----+
          |           |
         HIT         MISS
          |           |
          v           v
       Return     Mapping Function
                      |
                      v
                   Database
                      |
                      v
                 Cache Insert
                      |
                      v
                  Return Data
```

### 4.4 Important Behavior

- Cache hit par mapping function execute nahi hota.
- Cache miss par mapping function execute hota hai.
- Same key ke concurrent loading requests ko coordinate kiya jata hai.
- Different keys ke loading operations independently proceed kar sakte hain.
- Null values cache nahi hoti.
- Mapping function exception throw kare toh exception caller tak propagate hoti hai.

**Production note:** Mapping function ko lightweight aur predictable rakho. Database calls allowed hain, lekin expensive work, unnecessary blocking aur uncontrolled external calls avoid karo.

---

## 5. LoadingCache

Ab tak humne mapping function ko har `get()` call mein pass kiya.

Lekin agar ek cache ke liye same loading logic repeatedly use karna hai, toh `LoadingCache` better abstraction ho sakta hai.

`LoadingCache` mein loader cache creation ke time configure hota hai.

### 5.1 What is LoadingCache?

`LoadingCache<K,V>` Caffeine ka cache interface hai jo configured loader ke through missing values automatically load karta hai.

Example:

```java
LoadingCache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .build(productId -> repository.findById(productId));
```

Ab lookup:

```java
Product product = cache.get(101L);
```

Agar product cache mein available nahi hai, toh configured loader execute hoga.

### 5.2 Complete Example

```java
import com.github.benmanes.caffeine.cache.LoadingCache;
import com.github.benmanes.caffeine.cache.Caffeine;

public class ProductCacheService {

    private final LoadingCache<Long, Product> productCache;

    public ProductCacheService(ProductRepository repository) {

        this.productCache = Caffeine.newBuilder()

                .maximumSize(10_000)

                .build(productId -> {

                    return repository.findById(productId);
                });
    }

    public Product getProduct(Long id) {

        return productCache.get(id);
    }
}
```

### 5.3 Advantages

- Loading logic centrally configured hota hai.
- Lookup code simple hota hai.
- Same loader multiple methods se reuse ho sakta hai.
- Cache miss handling automatic hoti hai.

### 5.4 Cache vs LoadingCache

| Feature | Cache | LoadingCache |
|---|---|---|
| Data loading | Manual or mapping function | Configured loader |
| `getIfPresent()` | Yes | Yes |
| `get(key)` | No loader configured | Automatic loading |
| `put()` | Yes | Yes |
| Best for | Flexible loading | Standard reusable loading |

---

## 6. CacheLoader

`CacheLoader` ek interface hai jo loading logic define karne ke liye use hota hai.

Iska main method:

```java
V load(K key) throws Exception;
```

Jab cache miss hota hai, Caffeine configured loader se data load karta hai.

### 6.1 CacheLoader Implementation

```java
import com.github.benmanes.caffeine.cache.CacheLoader;

public class ProductCacheLoader implements CacheLoader<Long, Product> {

    private final ProductRepository repository;

    public ProductCacheLoader(ProductRepository repository) {
        this.repository = repository;
    }

    @Override
    public Product load(Long key) {

        return repository.findById(key);
    }
}
```

### 6.2 LoadingCache with CacheLoader

```java
LoadingCache<Long, Product> cache = Caffeine.newBuilder()
        .maximumSize(10_000)
        .build(new ProductCacheLoader(repository));
```

Ab:

```java
Product product = cache.get(101L);
```

Loader automatically invoke hoga, agar entry cache mein available nahi hai.

### 6.3 Lambda vs CacheLoader

| Lambda Loader | CacheLoader |
|---|---|
| Short loading logic | Reusable loading component |
| Less boilerplate | More structured |
| Simple cases | Complex loading logic |
| Inline implementation | Separate class possible |

Dono valid approaches hain. Har cache ke liye separate `CacheLoader` class banana compulsory nahi hai.

---

## 7. Database Integration with LoadingCache

Ab ek realistic example samajhte hain.

Suppose Spring Boot application mein:

- Product Controller
- Product Service
- Product Repository
- Caffeine Cache

available hain.

### 7.1 Entity

```java
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "products")
public class Product {

    @Id
    private Long id;

    private String name;

    private Double price;

    // Getters and setters
}
```

### 7.2 Repository

```java
import org.springframework.data.jpa.repository.JpaRepository;

public interface ProductRepository
        extends JpaRepository<Product, Long> {
}
```

### 7.3 Cache Configuration

```java
import com.github.benmanes.caffeine.cache.Caffeine;
import com.github.benmanes.caffeine.cache.LoadingCache;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.time.Duration;

@Configuration
public class ProductCacheConfig {

    @Bean
    public LoadingCache<Long, Product> productLoadingCache(
            ProductRepository repository
    ) {

        return Caffeine.newBuilder()

                .maximumSize(10_000)

                .expireAfterWrite(Duration.ofMinutes(10))

                .recordStats()

                .build(productId ->
                        repository.findById(productId)
                                .orElse(null)
                );
    }
}
```

### 7.4 Service

```java
import com.github.benmanes.caffeine.cache.LoadingCache;
import org.springframework.stereotype.Service;

@Service
public class ProductService {

    private final LoadingCache<Long, Product> cache;

    public ProductService(
            LoadingCache<Long, Product> cache
    ) {
        this.cache = cache;
    }

    public Product getProduct(Long id) {

        return cache.get(id);
    }
}
```

**Important:** Ye conceptual integration example hai. Spring Boot 3.x/4.x aur Java version ke according dependencies aur namespace compatibility verify karni hogi.

### 7.5 Important Database Transaction Consideration

Agar JPA repository se entity load ho rahi hai, toh ensure karo ki required data transaction/session boundary ke andar safely load ho.

Lazy-loaded relationships ko cache karke transaction close hone ke baad access karne se `LazyInitializationException` aa sakta hai.

Production mein:

- DTO cache karna consider karo.
- Required relationships explicitly fetch karo.
- Mutable JPA entities ko blindly cache mat karo.
- Transaction boundaries clearly define karo.

---

## 8. Handling Data Not Found

Ek important issue hai: database mein requested record available nahi hai.

Example:

```java
repository.findById(999L);
```

Agar product exist nahi karta, toh kya cache mein null store karenge?

Caffeine null values cache nahi karta.

Isliye loader se null return karne par missing value repeatedly database query trigger kar sakti hai.

### 8.1 Option 1 – Throw Exception

```java
.build(productId ->
        repository.findById(productId)
                .orElseThrow(() ->
                        new ProductNotFoundException(productId)
                )
);
```

Is approach mein missing key ke liye exception caller tak propagate hogi.

Lekin har missing request par database lookup dobara ho sakta hai.

### 8.2 Option 2 – Cache Optional

```java
LoadingCache<Long, Optional<Product>> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .build(productId ->
                        repository.findById(productId)
                );
```

Yahan `Optional.empty()` ek non-null value hai, isliye cache ki ja sakti hai.

Lookup:

```java
Optional<Product> product = cache.get(999L);
```

Ye negative caching ka ek simple approach hai.

**Important:** Missing records ko indefinitely cache mat karo. Appropriate short expiration aur invalidation strategy rakho, kyunki record baad mein create ho sakta hai.

---

## 9. Bulk Loading – getAll()

Agar application ko multiple products ek saath chahiye, toh individually load karne ke bajay bulk loading use kar sakte hain.

Example:

```java
List<Long> productIds = List.of(101L, 102L, 103L);

Map<Long, Product> products = cache.getAll(productIds);
```

Caffeine available entries return karta hai aur missing entries ke liye loading mechanism use karta hai.

Lekin ek important distinction samjho:

**`getAll()` automatically guarantee nahi karta ki database mein ek hi SQL query execute hogi.**

Bulk database loading ke liye custom `loadAll()` implement karna chahiye.

---

## 10. Implementing CacheLoader.loadAll()

`CacheLoader` mein `loadAll()` method override karke bulk loading implement kar sakte hain.

### 10.1 Repository Method

```java
import java.util.Collection;
import java.util.List;

public interface ProductRepository {

    Product findById(Long id);

    List<Product> findAllById(Collection<Long> ids);
}
```

Ye simplified repository contract hai. Spring Data JPA ke actual repository mein `findAllById(Iterable<ID>)` available hota hai.

### 10.2 Custom CacheLoader

```java
import com.github.benmanes.caffeine.cache.CacheLoader;

import java.util.Collection;
import java.util.HashMap;
import java.util.Map;

public class ProductCacheLoader implements CacheLoader<Long, Product> {

    private final ProductRepository repository;

    public ProductCacheLoader(ProductRepository repository) {
        this.repository = repository;
    }

    @Override
    public Product load(Long key) {

        return repository.findById(key);
    }

    @Override
    public Map<Long, Product> loadAll(
            Iterable<? extends Long> keys
    ) {

        Collection<Long> ids = new java.util.ArrayList<>();

        keys.forEach(ids::add);

        Map<Long, Product> result = new HashMap<>();

        for (Product product : repository.findAllById(ids)) {
            result.put(product.getId(), product);
        }

        return result;
    }
}
```

### 10.3 LoadingCache Configuration

```java
LoadingCache<Long, Product> cache = Caffeine.newBuilder()
        .maximumSize(10_000)
        .build(new ProductCacheLoader(repository));
```

### 10.4 Bulk Lookup

```java
Map<Long, Product> products = cache.getAll(
        List.of(101L, 102L, 103L)
);
```

Agar requested keys cache mein missing hain, Caffeine configured bulk loader ko use kar sakta hai.

**Important:** `loadAll()` ko requested keys ke corresponding available results return karne chahiye. Missing database records ko result map mein absent chhoda ja sakta hai.

---

## 11. Cache Stampede and Loading Coordination

Cache stampede ka matlab hai multiple requests ka ek saath cache miss hona aur backend par heavy load create karna.

Example:

```text
              1000 Requests
                    |
                    v
               Cache Lookup
                    |
                 MISS
                    |
          +---------+---------+
          |         |         |
          v         v         v
        DB Call   DB Call   DB Call
          |         |         |
          v         v         v
                  Database
```

Is situation mein database par unnecessary load aa sakta hai.

### 11.1 How Caffeine Helps?

Caffeine ke atomic loading operations:

```java
cache.get(key, mappingFunction);
```

Aur:

```java
loadingCache.get(key);
```

Same key ke concurrent loads ko coordinate karte hain.

Iska matlab same key ke liye duplicate loader execution reduce hota hai.

### 11.2 Important Limitation

Caffeine local in-process cache hai.

Agar application ke 5 instances chal rahe hain:

```text
Instance 1 -> Cache 1
Instance 2 -> Cache 2
Instance 3 -> Cache 3
Instance 4 -> Cache 4
Instance 5 -> Cache 5
```

Har instance ka cache independent hai.

Same key ka load har instance par independently ho sakta hai.

Caffeine same JVM ke andar loading coordination provide karta hai, poore distributed system mein nahi.

Distributed stampede control ke liye additional mechanisms consider kar sakte hain:

- Distributed cache
- Request coalescing
- Distributed locking, where justified
- Backend rate limiting
- TTL jitter
- Controlled refresh strategies

Har situation mein distributed lock add karna zaroori nahi hai. Pehle actual backend load aur problem validate karo.

---

## 12. Loading Strategy Comparison

| Strategy | Best Use Case | Main Limitation |
|---|---|---|
| Manual loading | Full application control | Repeated code |
| `get(key, mappingFunction)` | Simple cache-aside loading | Loader passed at lookup |
| `LoadingCache` | Reusable standard loading | Synchronous loading |
| `CacheLoader` | Structured reusable loader | Additional abstraction |
| `loadAll()` | Bulk database lookup | Bulk loading logic required |
| `AsyncLoadingCache` | Asynchronous loading | Async error and lifecycle handling |

---

## 13. Production Best Practices

1. Cache loader ko small aur predictable rakho.
2. Database calls par sensible timeout configure karo.
3. Database connection pool capacity consider karo.
4. Cache miss par null handling define karo.
5. Negative caching ko limited TTL ke saath use karo.
6. Bulk requests ke liye `loadAll()` consider karo.
7. Same-key concurrent loading coordination ka benefit lo.
8. Multi-instance applications mein local cache limitations samjho.
9. Cache invalidation strategy define karo.
10. Loader exceptions aur database failures monitor karo.
11. JPA entities ke badle DTO caching consider karo.
12. Cache capacity aur expiration policies configure karo.

---

## 14. Common Mistakes

| Mistake | Problem | Correct Approach |
|---|---|---|
| Manual get + DB + put | Same-key duplicate DB loads possible | Atomic loading API |
| Returning null from loader | Null cache nahi hota | Exception or Optional |
| Assuming getAll means one SQL query | Multiple backend calls possible | Implement loadAll |
| Caching JPA entities blindly | Lazy loading and mutation issues | DTO/immutable values |
| Assuming cross-instance coordination | Multiple JVMs independently load data | Distributed strategy if needed |
| Expensive loader | Request latency increases | Optimize and monitor loader |
| No timeout on backend call | Loader may block for too long | Configure backend timeouts |

---

## 15. Interview Questions

**Q1. What is cache loading?**

Cache miss hone par external source se data fetch karke cache mein store karna.

**Q2. Difference between Cache and LoadingCache?**

`Cache` mein application loading manage karti hai, jabki `LoadingCache` configured loader ke through missing values automatically load karta hai.

**Q3. What is CacheLoader?**

CacheLoader ek interface hai jo cache miss hone par data load karne ka logic define karta hai.

**Q4. What is mappingFunction in cache.get()?**

Ye function cache miss hone par value calculate/load karta hai aur cache mein store karne ke liye return karta hai.

**Q5. Does Caffeine coordinate concurrent loads?**

Haan, atomic loading operations same key ke concurrent loading requests ko coordinate karte hain.

**Q6. Does Caffeine cache null values?**

No. Caffeine null values cache nahi karta.

**Q7. What is negative caching?**

Missing resources ya not-found results ko limited duration ke liye cache karna negative caching kehlata hai.

**Q8. What is loadAll()?**

Ye CacheLoader ka bulk-loading method hai jo multiple missing keys ke liye data load kar sakta hai.

**Q9. Does getAll() guarantee one database query?**

No. Efficient bulk database loading ke liye custom `loadAll()` implement karna chahiye.

**Q10. Does Caffeine prevent cache stampede across multiple JVMs?**

No. Caffeine same process ke andar loading coordination provide karta hai. Multiple JVMs ke liye additional distributed strategy chahiye ho sakti hai.

---

## 16. Chapter 11 – Practical Checklist

- [ ] Understand cache loading.
- [ ] Implement manual loading.
- [ ] Understand `get(key, mappingFunction)`.
- [ ] Implement atomic loading.
- [ ] Understand `LoadingCache`.
- [ ] Implement lambda-based loader.
- [ ] Understand `CacheLoader`.
- [ ] Implement custom CacheLoader.
- [ ] Integrate LoadingCache with repository.
- [ ] Handle missing records.
- [ ] Understand negative caching.
- [ ] Understand `getAll()`.
- [ ] Implement `loadAll()`.
- [ ] Understand cache stampede.
- [ ] Understand local vs distributed loading coordination.

---

## 17. References

- [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
- [Caffeine Wiki – Population](https://github.com/ben-manes/caffeine/wiki/Population)
- [Caffeine Javadoc](https://javadoc.io/doc/com.github.ben-manes.caffeine/caffeine/latest/index.html)

---

## 18. Next Chapter

**Chapter 12 – Spring Boot Integration with Caffeine**

Next chapter mein hum cover karenge:

- Spring Boot mein Caffeine dependency
- Caffeine Bean configuration
- CacheManager
- CaffeineCacheManager
- `@EnableCaching`
- Spring Cache abstraction
- Multiple named caches
- Per-cache configuration
- Spring Boot application integration
- Production configuration
