# Chapter 15 – Concurrency and Thread Safety in Caffeine

## 1. Introduction to Concurrency in Caching

Concurrency ka matlab hai multiple threads ka ek hi time par application resources access karna.

Spring Boot application mein multiple HTTP requests concurrently execute ho sakti hain.

Maan lo humare paas ek Product API hai:

```http
GET /api/products/101
```

Ek hi time par 100 requests aa gayi aur product `101` cache mein available nahi hai.

Ab important questions:

- Kya 100 database queries execute hongi?
- Kya multiple threads same cache entry ko modify kar sakte hain?
- Kya cache corrupt ho sakta hai?
- Kya stale data cache mein insert ho sakta hai?
- Kya Caffeine concurrent access safely handle karta hai?

In questions ko samajhna hi concurrency in caching ka purpose hai.

---

## 2. Understanding Thread Safety

Thread safety ka matlab hai ki multiple threads ek shared object ko concurrently access karein, phir bhi object ki internal consistency maintain rahe.

Example:

```java
Map<Long, Product> cache = new HashMap<>();
```

Agar multiple threads is map ko concurrently modify karte hain, toh thread-safety guarantee nahi milti.

Potential problems:

- Lost updates
- Inconsistent reads
- Race conditions
- Unexpected behavior

Caffeine concurrent access ke liye designed hai.

Example:

```java
Cache<Long, Product> cache = Caffeine.newBuilder()
        .maximumSize(10_000)
        .build();
```

Caffeine cache operations ko concurrent environments mein safely handle karne ke liye implement kiya gaya hai.

**Important:** Cache implementation thread-safe hone ka matlab ye nahi hai ki cache ke andar stored objects bhi automatically thread-safe ho gaye.

---

## 3. HashMap vs ConcurrentHashMap vs Caffeine

| Feature | HashMap | ConcurrentHashMap | Caffeine |
|---|---|---|---|
| Thread-safe | No | Yes | Yes |
| Concurrent access | Not safe | Supported | Supported |
| Automatic eviction | No | No | Yes |
| Expiration | No | No | Yes |
| Loading support | No | Manual | Built-in APIs |
| Cache statistics | No | No | Supported |
| Admission/eviction policy | No | No | Window TinyLFU-based design |

### HashMap

```java
Map<Long, Product> map = new HashMap<>();
```

Simple map hai. Concurrent modifications ke liye suitable nahi hai.

### ConcurrentHashMap

```java
Map<Long, Product> map = new ConcurrentHashMap<>();
```

Concurrent access safely support karta hai, lekin cache-specific features automatically provide nahi karta.

### Caffeine

```java
Cache<Long, Product> cache = Caffeine.newBuilder()
        .maximumSize(10_000)
        .expireAfterWrite(Duration.ofMinutes(10))
        .recordStats()
        .build();
```

Concurrent access ke saath cache management features bhi provide karta hai.

---

## 4. How Caffeine Handles Concurrent Access

Caffeine multiple threads ko cache access karne deta hai.

Example:

```java
Cache<Long, String> cache = Caffeine.newBuilder()
        .maximumSize(1000)
        .build();
```

Multiple threads:

```java
cache.put(1L, "Laptop");

String value = cache.getIfPresent(1L);

cache.invalidate(1L);
```

Caffeine internal synchronization aur concurrent data structures use karta hai, jisse cache operations thread-safe rehte hain.

Har operation ko ek global lock ke through serialize karna iska design nahi hai.

### Important distinction

Thread safety aur business consistency alag concepts hain.

Caffeine ensure karta hai ki cache data structure concurrent access se corrupt na ho. Lekin database update aur cache invalidation ke beech application-level race conditions phir bhi possible hain.

---

## 5. Same-Key Concurrent Requests

Ye caching ka bahut important scenario hai.

Maan lo:

```text
Product ID = 101
Cache = EMPTY
Database = Product available
```

Ek hi time par 100 requests aa gayi.

Agar hum naive implementation use karein:

```java
public Product getProduct(Long id) {

    Product product = cache.getIfPresent(id);

    if (product == null) {
        product = repository.findById(id).orElseThrow();
        cache.put(id, product);
    }

    return product;
}
```

Toh possible execution:

```text
Thread 1 -> Cache Miss -> Database
Thread 2 -> Cache Miss -> Database
Thread 3 -> Cache Miss -> Database
Thread 4 -> Cache Miss -> Database
...
Thread 100 -> Cache Miss -> Database
```

Result:

100 requests ke liye multiple database queries execute ho sakti hain.

Is problem ko cache stampede ya thundering herd ke context mein samjha jata hai.

---

## 6. Atomic Loading with Cache.get()

Caffeine ka `Cache.get(key, mappingFunction)` method cache loading ko atomically coordinate karta hai.

Example:

```java
public Product getProduct(Long id) {

    return cache.get(id, key -> {

        System.out.println("Loading from database");

        return repository.findById(key)
                .orElseThrow();
    });
}
```

Agar same key ke liye multiple threads simultaneously request karte hain, toh Caffeine same-key computation ko coordinate karta hai.

Conceptual flow:

```text
        100 Concurrent Requests
                  |
                  v
            Cache.get(101)
                  |
                  v
             Cache Miss
                  |
                  v
       Same-Key Load Coordination
                  |
                  v
          Load Product Once
                  |
                  v
           Store Cache Value
                  |
                  v
         Return Result to Callers
```

### Important Nuance

Same-key loading coordination ek single Caffeine cache instance ke andar hoti hai.

Ye guarantee nahi hai ki:

- Different JVMs ke beech sirf ek database query hogi.
- Different cache instances ke beech loading coordinate hogi.
- Database aur cache update atomic ho jayenge.

Agar 5 Spring Boot instances hain, toh har instance apni local cache loading independently kar sakta hai.

---

## 7. Cache.get() vs getIfPresent()

Dono methods ka behavior samajhna zaroori hai.

### getIfPresent()

```java
Product product = cache.getIfPresent(101L);
```

- Cache lookup karta hai.
- Miss hone par `null` return karta hai.
- Database load nahi karta.
- Value automatically populate nahi karta.

### get()

```java
Product product = cache.get(101L, id ->
        repository.findById(id).orElseThrow()
);
```

- Cache lookup karta hai.
- Miss hone par mapping function execute karta hai.
- Result cache mein store karta hai.
- Same-key concurrent loads coordinate karta hai.

| Feature | getIfPresent() | get(key, mappingFunction) |
|---|---|---|
| Cache lookup | Yes | Yes |
| Cache miss handling | Returns null | Executes mapping function |
| Automatic loading | No | Yes |
| Same-key load coordination | Not applicable | Yes |
| Cache population | No | On successful non-null result |

---

## 8. Understanding Cache Stampede

Cache stampede tab hota hai jab ek popular cache entry expire ya evict ho jati hai aur bahut saari requests ek saath underlying database ko hit karne lagti hain.

Example:

```text
Product 101 Cache Entry Expires
              |
              v
      1000 Concurrent Requests
              |
              v
       Cache Miss for Everyone
              |
              v
       Database Overloaded
```

Potential impact:

- High database CPU.
- Increased query latency.
- Connection pool exhaustion.
- Request timeouts.
- Cascading failures.

### 8.1 Naive Loading Example

```java
public Product getProduct(Long id) {

    Product product = cache.getIfPresent(id);

    if (product == null) {

        product = repository.findById(id).orElseThrow();

        cache.put(id, product);
    }

    return product;
}
```

Is code mein check-then-act operation atomic nahi hai.

Multiple threads ek saath cache miss dekh kar database query execute kar sakti hain.

### 8.2 Better Loading Example

```java
public Product getProduct(Long id) {

    return cache.get(id, key ->
            repository.findById(key).orElseThrow()
    );
}
```

Single cache instance ke andar same-key concurrent loads coordinate ho sakte hain.

**Production caution:** Loading function ke andar long-running blocking operation rakhne se same key ke callers wait kar sakte hain. Database timeouts, connection pool limits aur failure handling configure karna zaroori hai.

---

## 9. Understanding Race Conditions

Race condition tab hoti hai jab concurrent operations ka result unke execution order par depend karta hai.

Example:

Initial state:

```text
Database Price = 50000
Cache Price = 50000
```

Do threads:

```text
Thread A:
1. Cache miss
2. Database se old price read: 50000

Thread B:
1. Database update: 55000
2. Cache invalidate

Thread A:
3. Old price 50000 cache mein insert
```

Final state:

```text
Database Price = 55000
Cache Price = 50000
```

Cache thread-safe hone ke baad bhi stale value aa gayi.

### Why?

Kyunki problem cache data structure ki thread safety nahi thi.

Problem database read aur cache invalidation ke beech ordering ki thi.

### Possible Solutions

- Version-based cache entries.
- Explicit coordination.
- Short TTL as fallback.
- Event-driven invalidation.
- Avoid caching data requiring strict consistency.
- Database version validation.

Ye problem Chapter 14 mein discuss ki gayi invalidation race condition ka concurrency-level example hai.

---

## 10. Mutable Objects and Thread Safety

Ye bahut common production mistake hai.

Maan lo hum cache mein ek mutable Product object store kar rahe hain:

```java
public class Product {

    private Long id;
    private String name;
    private double price;

    // Getters and setters
}
```

Cache:

```java
Cache<Long, Product> cache = Caffeine.newBuilder()
        .maximumSize(1000)
        .build();
```

Store:

```java
cache.put(101L, new Product(101L, "Laptop", 50000));
```

Ab ek thread object modify karti hai:

```java
Product product = cache.getIfPresent(101L);

product.setPrice(55000);
```

Problem:

Caffeine cache structure thread-safe hai, lekin `Product` object ke fields ki concurrent modification automatically safe nahi hoti.

Doosra thread same object read kar raha ho toh inconsistent state ya visibility issues possible hain.

### 10.1 Better Approach – Immutable Objects

Java record use kar sakte hain:

```java
public record Product(
        Long id,
        String name,
        double price
) {}
```

Update ke liye new object create karo:

```java
Product updated = new Product(
        oldProduct.id(),
        oldProduct.name(),
        55000
);

cache.put(updated.id(), updated);
```

Benefits:

- Accidental mutation avoid hoti hai.
- Shared data safer hota hai.
- Reasoning aur debugging easy hoti hai.
- Thread-safety risks reduce hote hain.

**Important:** Immutability object references aur fields ke liye useful hai, lekin agar object ke andar mutable collection ho toh uski defensive copying bhi zaroori ho sakti hai.

---

## 11. Atomic Operations with asMap()

Caffeine `asMap()` method ke through cache-backed ConcurrentMap view provide karta hai.

Example:

```java
cache.asMap().putIfAbsent(101L, product);
```

Common operations:

```java
cache.asMap().putIfAbsent(101L, product);

cache.asMap().computeIfAbsent(102L, id ->
        loadProduct(id)
);

cache.asMap().replace(101L, updatedProduct);

cache.asMap().remove(101L);
```

### Important

`asMap()` cache ki separate copy nahi hai.

Is map ke operations underlying cache ko affect karte hain.

Aur `computeIfAbsent()` ko Caffeine ke `Cache.get()` ka exact replacement assume mat karo. Loading semantics, exceptions, null behavior aur cache-specific coordination ke liye intended Caffeine API prefer karo.

---

## 12. Thread Safety in Spring Boot Services

Spring singleton service beans ko multiple request threads concurrently access kar sakti hain.

Example:

```java
@Service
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

        return cache.get(id, key ->
                repository.findById(key).orElseThrow()
        );
    }
}
```

Ye service tab safe design ki taraf hai jab:

- Dependencies properly thread-safe hon.
- Service mutable request-specific fields store na kare.
- Cached values immutable ya safely managed hon.
- Repository/database access concurrency limits follow kare.

### Dangerous Example

```java
@Service
public class ProductService {

    private Long currentProductId;

    public Product getProduct(Long id) {

        currentProductId = id;

        // More processing...
        return null;
    }
}
```

Problem:

Spring singleton bean ka `currentProductId` shared mutable field hai.

Concurrent requests ek doosre ki value overwrite kar sakti hain.

### Better Design

Method-local variables use karo:

```java
public Product getProduct(Long id) {

    Long productId = id;

    return cache.get(productId, key ->
            repository.findById(key).orElseThrow()
    );
}
```

---

## 13. Understanding LoadingCache Concurrency

`LoadingCache` configured loader ke through cache miss handle karta hai.

```java
LoadingCache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .build(id -> repository.findById(id)
                        .orElseThrow());
```

Read:

```java
Product product = cache.get(101L);
```

Agar cache miss hota hai, loader execute hota hai.

Same key ke concurrent load requests ko Caffeine coordinate karta hai.

### LoadingCache vs Manual Cache

| Feature | Cache | LoadingCache |
|---|---|---|
| Loader | Optional per-call mapping function | Configured loader |
| Miss handling | get() mapping function ya manual | get() loader invoke karta hai |
| Use case | Different loading logic | Consistent loading logic |
| Configuration | Manual | Loader-based |

---

## 14. Understanding Async Cache Concurrency

Caffeine asynchronous caching support bhi provide karta hai.

Example:

```java
AsyncLoadingCache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .buildAsync(id ->
                        CompletableFuture.supplyAsync(() ->
                                repository.findById(id).orElseThrow()
                        )
                );
```

Usage:

```java
CompletableFuture<Product> future = cache.get(101L);
```

Ismein result future ke through return hota hai.

### Advantages

- Asynchronous loading.
- Non-blocking composition possible.
- Concurrent requests same key ke loading result ko share kar sakti hain.

### Important Production Considerations

1. Executor explicitly choose karo.
2. Database connection pool capacity respect karo.
3. Unbounded task submission avoid karo.
4. Timeouts aur exception handling define karo.
5. Cancellation semantics samjho.
6. Async API use karne ka matlab database driver automatically non-blocking nahi ho jata.

Agar JDBC repository use ho raha hai, toh database call blocking hi rahegi, chahe use `CompletableFuture` mein wrap kiya gaya ho.

---

## 15. Cache Stampede Prevention Techniques

| Technique | Purpose | Limitation |
|---|---|---|
| Atomic loading | Same-key loads coordinate | Single cache instance only |
| TTL jitter | Expiration times spread out | Doesn't prevent every stampede |
| Refresh ahead | Refresh before expiration | Refresh execution still needs careful design |
| Request coalescing | Combine same-key requests | Coordination implementation needed |
| Rate limiting | Protect database | May reject or delay requests |
| Circuit breaker | Prevent repeated dependency failures | Does not itself populate cache |
| Distributed lock | Coordinate across instances | Lock expiry and failure handling are complex |

### 15.1 TTL Jitter

Agar bahut saari entries exactly same time expire hoti hain, toh database par load spike aa sakta hai.

TTL jitter mein expiration duration ke around random variation use hoti hai.

Concept:

```text
Base TTL = 10 minutes

Entry A = 9 minutes 40 seconds
Entry B = 10 minutes 15 seconds
Entry C = 10 minutes 5 seconds
```

Isse synchronized expiry ka risk reduce ho sakta hai.

Caffeine builder ki simple static `expireAfterWrite()` configuration har entry ke liye random jitter automatically add nahi karti. Iske liye variable `Expiry` policy ya application-level design use karna hoga.

### 15.2 Refresh Ahead

Caffeine mein:

```java
LoadingCache<Long, Product> cache =
        Caffeine.newBuilder()
                .refreshAfterWrite(Duration.ofMinutes(5))
                .expireAfterWrite(Duration.ofMinutes(15))
                .build(this::loadProduct);
```

`refreshAfterWrite` entry ko refresh ke liye eligible banata hai. Refresh generally next access par trigger hota hai, timer-based scheduled refresh nahi.

Existing value refresh ke dauran serve ho sakti hai.

---

## 16. Practical Lab – Same-Key Concurrent Loading

Ab ek practical experiment karte hain.

### 16.1 Create Cache

```java
Cache<Long, String> cache = Caffeine.newBuilder()
        .maximumSize(1000)
        .build();
```

### 16.2 Loading Function

```java
AtomicInteger loadCount = new AtomicInteger();

Function<Long, String> loader = id -> {

    loadCount.incrementAndGet();

    try {
        Thread.sleep(1000);
    } catch (InterruptedException exception) {
        Thread.currentThread().interrupt();
        throw new RuntimeException(exception);
    }

    return "Product-" + id;
};
```

### 16.3 Concurrent Requests

```java
ExecutorService executor = Executors.newFixedThreadPool(10);

List<Future<String>> futures = new ArrayList<>();

for (int i = 0; i < 10; i++) {

    futures.add(executor.submit(
            () -> cache.get(101L, loader)
    ));
}

for (Future<String> future : futures) {

    System.out.println(future.get());
}

System.out.println("Load Count: " + loadCount.get());

executor.shutdown();
```

### Expected Observation

```text
Product-101
Product-101
Product-101
Product-101
Product-101
Product-101
Product-101
Product-101
Product-101
Product-101

Load Count: 1
```

Same key ke concurrent calls ek hi cache instance mein loading computation coordinate kar sakte hain.

Actual test mein loader failure, interruption aur timeout cases bhi test karne chahiye.

---

## 17. Practical Lab – Demonstrate the Naive Race

Ab same scenario ko naive code ke saath compare karo.

```java
AtomicInteger loadCount = new AtomicInteger();

String getProduct(Long id) {

    String value = cache.getIfPresent(id);

    if (value == null) {

        loadCount.incrementAndGet();

        try {
            Thread.sleep(1000);
        } catch (InterruptedException exception) {
            Thread.currentThread().interrupt();
            throw new RuntimeException(exception);
        }

        value = "Product-" + id;

        cache.put(id, value);
    }

    return value;
}
```

Is method ko multiple threads ke through concurrently call karo.

Cache initially empty rakho.

Expected observation:

- Multiple threads cache miss dekh sakti hain.
- Multiple loader executions possible hain.
- `loadCount` ek se zyada ho sakta hai.

Exact count scheduling par depend karega.

**Learning:** Thread-safe cache data structure aur atomic cache loading do alag concerns hain.

---

## 18. Production Best Practices

1. Shared cache values ko immutable rakho.
2. Loading ke liye `Cache.get()` ya `LoadingCache.get()` prefer karo.
3. Database timeouts configure karo.
4. Connection pool capacity monitor karo.
5. Cache loader ke andar unnecessary network calls avoid karo.
6. Cache miss ke time expensive computation control karo.
7. Same-key loading aur multi-instance loading ka difference samjho.
8. Mutable fields ko singleton service beans mein avoid karo.
9. Race conditions ke liye integration tests likho.
10. Strict consistency wale data ko local cache mein blindly store mat karo.

---

## 19. Interview Questions

**Q1. Is Caffeine thread-safe?**

Yes. Caffeine concurrent access ke liye designed hai.

**Q2. Is HashMap thread-safe?**

No. Concurrent modifications safely handle karne ki guarantee nahi deta.

**Q3. Difference between ConcurrentHashMap and Caffeine?**

ConcurrentHashMap concurrent map provide karta hai. Caffeine caching-specific capabilities jaise eviction, expiration, loading aur statistics bhi provide karta hai.

**Q4. What is cache stampede?**

Jab ek popular cache entry miss ya expire hone par multiple requests simultaneously underlying data source ko hit karti hain.

**Q5. How does Caffeine help prevent same-key cache stampede?**

`Cache.get(key, mappingFunction)` aur loading APIs same cache instance mein same-key loading coordinate kar sakti hain.

**Q6. Does Caffeine prevent stampede across multiple JVMs?**

No. Har JVM ki local cache loading independently operate karti hai.

**Q7. Does thread-safe cache make cached objects thread-safe?**

No. Stored objects ki mutability aur thread safety separately manage karni hoti hai.

**Q8. What is a race condition?**

Concurrent operations ka result execution ordering par depend karna.

**Q9. What is immutable caching?**

Cache mein aise objects store karna jinhe creation ke baad modify nahi kiya ja sakta.

**Q10. Does CompletableFuture automatically make JDBC non-blocking?**

No. JDBC calls blocking rehti hain, chahe unhe future ke andar execute kiya jaye.

---

## 20. Chapter 15 – Practical Checklist

### Fundamentals
- [ ] Understand thread safety.
- [ ] Compare HashMap, ConcurrentHashMap and Caffeine.
- [ ] Understand concurrent reads and writes.
- [ ] Understand same-key concurrent loading.

### Cache Loading
- [ ] Implement `getIfPresent()`.
- [ ] Implement `Cache.get()`.
- [ ] Implement `LoadingCache`.
- [ ] Compare naive loading and atomic loading.
- [ ] Demonstrate cache stampede.

### Thread Safety
- [ ] Understand mutable cached objects.
- [ ] Use immutable DTOs.
- [ ] Understand singleton service concurrency.
- [ ] Avoid shared mutable fields.
- [ ] Understand race conditions.

### Advanced
- [ ] Explore `asMap()`.
- [ ] Explore `AsyncLoadingCache`.
- [ ] Understand TTL jitter.
- [ ] Understand refresh-ahead.
- [ ] Understand multi-instance limitations.

### Production
- [ ] Configure database timeouts.
- [ ] Monitor connection pool usage.
- [ ] Test concurrent loading.
- [ ] Test failure and retry behavior.
- [ ] Verify consistency under concurrent updates.

---

## 21. References

- [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
- [Caffeine Wiki](https://github.com/ben-manes/caffeine/wiki)
- [Java ConcurrentHashMap Documentation](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)
- [Java CompletableFuture Documentation](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)

---

## 22. Next Chapter

# Chapter 16 – Asynchronous Caching with Caffeine

Next chapter mein hum cover karenge:

- Synchronous vs asynchronous caching
- `AsyncCache`
- `AsyncLoadingCache`
- CompletableFuture integration
- Custom executor
- Async database loading
- Exception handling
- Cancellation
- Timeout handling
- Concurrent future sharing
- Production async caching architecture
