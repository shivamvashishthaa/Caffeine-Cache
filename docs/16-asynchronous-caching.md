# Chapter 16 – Asynchronous Caching with Caffeine

## 1. Introduction to Asynchronous Caching

Ab tak humne Caffeine ke synchronous caching APIs use kiye hain:

- `Cache`
- `LoadingCache`

Synchronous caching mein method result directly return hota hai.

Example:

```java
LoadingCache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .build(this::loadProduct);

Product product = cache.get(101L);
```

Jab cache miss hota hai, loader execute hota hai aur calling thread result ka wait karti hai.

Asynchronous caching mein result immediately available na bhi ho, toh method `CompletableFuture` return kar sakta hai.

Example:

```java
AsyncLoadingCache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .buildAsync(this::loadProductAsync);

CompletableFuture<Product> future = cache.get(101L);
```

Yahan result future ke through available hoga.

### Asynchronous Caching kyun use karte hain?

- I/O operations ko asynchronous compose karna.
- Multiple independent operations parallel execute karna.
- Same-key concurrent requests ke loading result ko share karna.
- Calling thread ko immediately future return karna.
- Asynchronous application workflows build karna.

**Important:** Asynchronous caching automatically application ko faster nahi banati. Iska benefit workload, executor, I/O implementation aur concurrency requirements par depend karta hai.

---

## 2. Synchronous vs Asynchronous Caching

### 2.1 Synchronous Caching

```java
Product product = cache.get(101L, id ->
        repository.findById(id).orElseThrow()
);
```

Conceptual flow:

```text
Request
   |
   v
Cache Lookup
   |
   v
Cache Miss
   |
   v
Database Query
   |
   v
Wait for Result
   |
   v
Return Product
```

Calling thread result ka wait karti hai.

### 2.2 Asynchronous Caching

```java
CompletableFuture<Product> future =
        asyncCache.get(101L);
```

Conceptual flow:

```text
Request
   |
   v
Cache Lookup
   |
   v
Cache Miss
   |
   v
Schedule Async Loading
   |
   v
Return CompletableFuture
   |
   v
Loading Completes
   |
   v
Future Completes with Product
```

### Comparison

| Feature | Synchronous Cache | Asynchronous Cache |
|---|---|---|
| API result | Value | CompletableFuture |
| Loading | Synchronous computation | Asynchronous computation |
| Calling thread | May wait for loading | Can receive future immediately |
| Composition | Direct method calls | thenApply/thenCompose |
| Executor management | Loader thread context | Important for async tasks |
| Best use case | Normal synchronous applications | Async workflows |

---

## 3. Understanding AsyncCache

Caffeine ka `AsyncCache` asynchronous cache abstraction provide karta hai.

Ismein cache value ke roop mein `CompletableFuture` store hota hai.

### 3.1 Basic Example

```java
AsyncCache<Long, Product> asyncCache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .buildAsync();
```

Value insert karna:

```java
CompletableFuture<Product> future =
        CompletableFuture.completedFuture(
                new Product(101L, "Laptop", 50000)
        );

asyncCache.put(101L, future);
```

Value read karna:

```java
CompletableFuture<Product> result =
        asyncCache.getIfPresent(101L);
```

Agar key present nahi hai, toh `getIfPresent()` null return karega.

### 3.2 Loading with AsyncCache

```java
CompletableFuture<Product> future =
        asyncCache.get(101L, (id, executor) ->
                CompletableFuture.supplyAsync(
                        () -> repository.findById(id).orElseThrow(),
                        executor
                )
        );
```

Yahan:

- `id` requested cache key hai.
- `executor` Caffeine ka configured executor hai.
- `supplyAsync()` asynchronous computation create karta hai.

**Important:** `AsyncCache` mein loader explicitly provide kiya ja sakta hai. Agar consistent loading logic chahiye, toh `AsyncLoadingCache` bhi use kar sakte hain.

---

## 4. Understanding AsyncLoadingCache

`AsyncLoadingCache` asynchronous loading ke liye use hota hai.

Ismein loader cache creation ke time configure hota hai.

### 4.1 Basic Example

```java
AsyncLoadingCache<Long, Product> asyncCache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .buildAsync(id ->
                        CompletableFuture.supplyAsync(
                                () -> repository.findById(id)
                                        .orElseThrow()
                        )
                );
```

Read:

```java
CompletableFuture<Product> future =
        asyncCache.get(101L);
```

Cache miss hone par configured loader execute hota hai.

### 4.2 AsyncLoadingCache Flow

```text
             Client Request
                    |
                    v
             asyncCache.get()
                    |
                    v
               Cache Lookup
                    |
              +-----+-----+
              |           |
             HIT         MISS
              |           |
              v           v
        Existing Future  Invoke Loader
              |           |
              |           v
              |      Async Operation
              |           |
              +-----+-----+
                    |
                    v
             CompletableFuture
                    |
                    v
             Return Result Later
```

### 4.3 AsyncCache vs AsyncLoadingCache

| Feature | AsyncCache | AsyncLoadingCache |
|---|---|---|
| Loader | Per-call loader possible | Configured loader |
| Automatic loading | Through `get(key, mappingFunction)` | Through `get(key)` |
| Configuration | Manual | Loader-based |
| Use case | Flexible loading | Common loading strategy |

---

## 5. Understanding CompletableFuture

`CompletableFuture` Java ka asynchronous programming API hai.

Ye future result represent karta hai jo abhi available na bhi ho.

Example:

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "Hello Caffeine");
```

Result process karna:

```java
future.thenAccept(System.out::println);
```

Output:

```text
Hello Caffeine
```

### 5.1 Important Methods

| Method | Purpose |
|---|---|
| `supplyAsync()` | Value-returning asynchronous task |
| `runAsync()` | Result ke bina asynchronous task |
| `thenApply()` | Result transform karna |
| `thenAccept()` | Result consume karna |
| `thenCompose()` | Nested future flatten karna |
| `thenCombine()` | Two futures combine karna |
| `exceptionally()` | Exception recovery |
| `handle()` | Success aur failure dono handle karna |
| `orTimeout()` | Timeout ke baad future exceptionally complete karna |
| `completeOnTimeout()` | Timeout par fallback value provide karna |

---

## 6. Building an Async Caffeine Configuration

Production mein executor ko explicitly configure karna useful hai.

Example:

```java
@Configuration
public class AsyncCacheConfig {

    @Bean(destroyMethod = "shutdown")
    public ExecutorService cacheExecutor() {

        return Executors.newFixedThreadPool(10);
    }

    @Bean
    public AsyncLoadingCache<Long, Product> productAsyncCache(
            ProductRepository repository,
            ExecutorService cacheExecutor
    ) {

        return Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfterWrite(Duration.ofMinutes(10))
                .executor(cacheExecutor)
                .recordStats()
                .buildAsync(id ->
                        CompletableFuture.supplyAsync(
                                () -> repository.findById(id)
                                        .orElseThrow(),
                                cacheExecutor
                        )
                );
    }
}
```

### Configuration Explanation

| Configuration | Purpose |
|---|---|
| `maximumSize(10_000)` | Maximum cache entries |
| `expireAfterWrite()` | Entry lifetime |
| `executor()` | Caffeine asynchronous maintenance tasks ke liye executor |
| `recordStats()` | Cache statistics enable |
| `buildAsync()` | Async loading cache create |

### Important Executor Detail

`executor()` configure karne ka matlab ye nahi hai ki har asynchronous task automatically isi executor par chalega.

Loader mein hum explicitly:

```java
CompletableFuture.supplyAsync(task, cacheExecutor)
```

use kar rahe hain.

Isse loading task selected executor par execute hota hai.

**Production warning:** Fixed thread pool mein unbounded queue ho sakti hai. Heavy workloads mein bounded queue, rejection policy, metrics aur shutdown handling design karo. Executor size database connection pool ke saath coordinate hona chahiye.

---

## 7. Asynchronous Loading with Spring Boot

Ab ek service example dekhte hain.

```java
@Service
public class ProductAsyncService {

    private final AsyncLoadingCache<Long, Product> productCache;

    public ProductAsyncService(
            AsyncLoadingCache<Long, Product> productCache
    ) {
        this.productCache = productCache;
    }

    public CompletableFuture<Product> getProduct(Long id) {

        return productCache.get(id);
    }
}
```

Controller:

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductAsyncService service;

    public ProductController(ProductAsyncService service) {
        this.service = service;
    }

    @GetMapping("/{id}")
    public CompletableFuture<Product> getProduct(
            @PathVariable Long id
    ) {

        return service.getProduct(id);
    }
}
```

Spring MVC `CompletableFuture` return type ko asynchronous request processing ke liye support karta hai.

### Important

Controller se `CompletableFuture` return karne ka matlab ye nahi hai ki JDBC query non-blocking ban gayi.

Agar repository Spring Data JPA/JDBC use kar rahi hai, toh database operation blocking hi rahega. Bas us operation ko kisi selected worker thread par execute kiya ja raha hai.

Agar end-to-end non-blocking I/O chahiye, toh reactive database driver aur compatible reactive stack ki zaroorat hoti hai.

---

## 8. Async Cache Loading with CompletableFuture Composition

Maan lo product fetch karne ke baad hum category information bhi load karna chahte hain.

Example:

```java
public CompletableFuture<ProductResponse> getProductResponse(Long id) {

    return productCache.get(id)
            .thenApply(product ->
                    new ProductResponse(
                            product.id(),
                            product.name(),
                            product.price()
                    )
            );
}
```

Yahan:

1. Product future return hota hai.
2. Future complete hone ke baad `thenApply()` execute hota hai.
3. Product ko response DTO mein convert kiya jata hai.

### 8.1 thenApply vs thenCompose

`thenApply()`:

```java
CompletableFuture<ProductResponse> responseFuture =
        productCache.get(id)
                .thenApply(this::toResponse);
```

`thenCompose()`:

```java
CompletableFuture<ProductDetails> detailsFuture =
        productCache.get(id)
                .thenCompose(product ->
                        categoryService.getCategory(product.categoryId())
                                .thenApply(category ->
                                        new ProductDetails(product, category)
                                )
                );
```

Difference:

- `thenApply()` normal value transformation karta hai.
- `thenCompose()` asynchronous future ke andar future ko flatten karta hai.

---

## 9. Combining Multiple Async Cache Calls

Maan lo humein product aur category dono fetch karne hain.

Dono operations independent hain.

```java
public CompletableFuture<ProductDetails> getProductDetails(
        Long productId,
        Long categoryId
) {

    CompletableFuture<Product> productFuture =
            productCache.get(productId);

    CompletableFuture<Category> categoryFuture =
            categoryCache.get(categoryId);

    return productFuture.thenCombine(
            categoryFuture,
            ProductDetails::new
    );
}
```

### Flow

```text
          Request
             |
       +-----+-----+
       |           |
       v           v
 Product Cache  Category Cache
       |           |
       v           v
 Product Future Category Future
       |           |
       +-----+-----+
             |
             v
       thenCombine()
             |
             v
      ProductDetails
```

Is approach mein independent async operations parallel progress kar sakti hain.

Actual latency executor capacity aur underlying services par depend karegi.

---

## 10. Exception Handling in Async Cache

Production applications mein asynchronous loading fail ho sakti hai.

Reasons:

- Database unavailable.
- Network timeout.
- Connection pool exhaustion.
- Repository exception.
- Executor rejection.
- Service failure.

### 10.1 exceptionally()

```java
CompletableFuture<Product> future =
        productCache.get(101L)
                .exceptionally(exception -> {

                    System.err.println(
                            "Product loading failed: " + exception
                    );

                    return null;
                });
```

Yahan failure par null fallback diya gaya hai.

Lekin API contract ke hisaab se null return karna suitable ho, ye zaroori nahi.

### 10.2 handle()

```java
CompletableFuture<ProductResponse> future =
        productCache.get(101L)
                .handle((product, exception) -> {

                    if (exception != null) {
                        return ProductResponse.failure();
                    }

                    return ProductResponse.success(product);
                });
```

`handle()` success aur failure dono cases process kar sakta hai.

### 10.3 Important Caffeine Behavior

Agar asynchronous cache loader ka future exceptionally complete hota hai, toh failed asynchronous mapping cache mein successful value ki tarah retain nahi hoti; failed entry remove ki ja sakti hai.

Isliye next request par loading retry ho sakti hai.

Agar bahut saari requests ek failed key ko repeatedly hit kar rahi hain, toh repeated failures aur retry pressure possible hai.

Retry, circuit breaker aur rate limiting ko carefully design karo.

---

## 11. Timeout Handling

Asynchronous operations ko indefinite pending nahi rehna chahiye.

Example:

```java
CompletableFuture<Product> future =
        productCache.get(101L)
                .orTimeout(
                        3,
                        TimeUnit.SECONDS
                );
```

Agar future 3 seconds mein complete nahi hota, toh future `TimeoutException` ke saath exceptionally complete ho jayega.

Alternative:

```java
CompletableFuture<Product> future =
        productCache.get(101L)
                .completeOnTimeout(
                        fallbackProduct,
                        3,
                        TimeUnit.SECONDS
                );
```

### Difference

| Method | Behavior |
|---|---|
| `orTimeout()` | Exceptional completion |
| `completeOnTimeout()` | Fallback value se completion |

**Important:** Caller-side future par timeout apply karna underlying database query ko reliably cancel karne ki guarantee nahi deta.

Real timeout control ke liye JDBC query timeout, transaction timeout aur database-side timeout bhi configure karo.

---

## 12. Cancellation Handling

`CompletableFuture` cancellation ka support provide karta hai.

Example:

```java
CompletableFuture<Product> future =
        productCache.get(101L);

future.cancel(true);
```

Lekin shared asynchronous cache mein ek important issue hai.

Same key ke multiple callers same in-flight future share kar sakte hain.

Agar ek caller shared future cancel kar deta hai, toh doosre callers bhi affected ho sakte hain.

Isliye:

**Shared cache future ko directly caller-owned future ki tarah expose karke cancellation allow karna dangerous ho sakta hai.**

A safer API boundary par caller ko dependent future return kar sakte hain:

```java
public CompletableFuture<Product> getProduct(Long id) {

    return productCache.get(id)
            .thenApply(product -> product);
}
```

Isse caller ke returned dependent future ko cancel karne par shared source future generally directly cancel nahi hota.

Lekin exact cancellation propagation aur underlying task cancellation semantics carefully test karni chahiye.

---

## 13. Same-Key Concurrent Async Requests

Caffeine asynchronous loading same key ke concurrent requests ko coordinate kar sakti hai.

Example:

```java
AsyncLoadingCache<Long, Product> cache =
        Caffeine.newBuilder()
                .buildAsync(id ->
                        CompletableFuture.supplyAsync(
                                () -> loadProduct(id)
                        )
                );
```

Agar same key par multiple calls aati hain:

```java
CompletableFuture<Product> first = cache.get(101L);

CompletableFuture<Product> second = cache.get(101L);

CompletableFuture<Product> third = cache.get(101L);
```

Ye calls same in-flight loading result ko share kar sakti hain.

### Benefit

- Duplicate loading reduce hoti hai.
- Same-key concurrent requests coordinate hoti hain.
- Database pressure reduce ho sakta hai.

### Limitation

Ye coordination single cache instance ke scope mein hai.

Multiple Spring Boot instances ki local caches independent hoti hain.

---

## 14. Async Cache vs Reactive Programming

Dono concepts ko confuse nahi karna chahiye.

### CompletableFuture

Java asynchronous result representation.

```java
CompletableFuture<Product> future;
```

### Reactor Mono

Reactive publisher jo zero ya one item represent karta hai.

```java
Mono<Product> productMono;
```

### Comparison

| Feature | CompletableFuture | Mono |
|---|---|---|
| Type | Future | Reactive Publisher |
| Main abstraction | Async completion | Reactive stream |
| Composition | thenApply/thenCompose | map/flatMap |
| Backpressure | No built-in stream backpressure | Reactive Streams model |
| Lazy execution | Usually task starts when submitted | Often subscription-triggered |
| Typical ecosystem | Java async, Spring MVC | Spring WebFlux |

**Important:** `CompletableFuture` ko `Mono` mein wrap karna automatically non-blocking database access nahi banata.

---

## 15. Async Cache and Database Connection Pool

Ye production ka bahut important topic hai.

Maan lo:

```text
Async Executor Threads = 100
Database Connection Pool = 10
```

Ab 100 asynchronous loading tasks simultaneously database access karne ki koshish karengi.

Lekin available connections sirf 10 hain.

Result:

- 10 tasks database execute karengi.
- Remaining tasks connections ka wait kar sakti hain.
- Queueing aur latency increase ho sakti hai.
- Timeout aur resource exhaustion ka risk badh sakta hai.

### Production Rule

Executor capacity ko database connection pool ke saath coordinate karo.

Sirf executor threads increase karne se throughput automatically increase nahi hota.

### Monitor These Metrics

| Metric | Purpose |
|---|---|
| Executor active threads | Current worker usage |
| Executor queue size | Pending work |
| Rejected tasks | Executor overload |
| DB active connections | Database usage |
| DB pending connections | Connection pool pressure |
| Async load duration | Loading latency |
| Async load failures | Failure rate |

---

## 16. Async Cache Memory Considerations

Async cache mein future bhi memory occupy karta hai.

Agar bahut saari requests unique keys ke liye aati hain, toh large number of in-flight futures create ho sakte hain.

Potential problems:

- Memory pressure.
- Executor queue growth.
- Too many concurrent database requests.
- Long-running futures.
- Retained references.

Production considerations:

1. Cache size bound rakho.
2. Executor capacity configure karo.
3. Database concurrency limit rakho.
4. Long-running operations ke timeouts define karo.
5. In-flight operation count monitor karo.
6. Unbounded async submissions avoid karo.

`maximumSize()` cached entries ko control karta hai, lekin ise complete application-level concurrency limit mat samjho.

---

## 17. Async Cache Invalidation

Async cache entries ko invalidate bhi kar sakte hain.

Example:

```java
asyncCache.synchronous().invalidate(101L);
```

Ya:

```java
asyncCache.synchronous().invalidateAll();
```

Asynchronous cache ke synchronous view ke through invalidation perform ki ja sakti hai.

### Important Race Condition

Maan lo:

1. Key 101 ka async load start hua.
2. Database update hua.
3. Cache key invalidate kar di.
4. Old in-flight load complete hua.

Concurrent load/invalidation ordering ke karan stale data ko dobara observe karne ka risk design ke hisaab se analyze karna hoga.

Strict correctness ke liye version checks, event ordering aur explicit coordination consider karo.

---

## 18. Practical Lab – Async Caffeine

### Step 1 – Create Product Record

```java
public record Product(
        Long id,
        String name,
        double price
) {}
```

### Step 2 – Configure Async Cache

```java
AsyncLoadingCache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfterWrite(Duration.ofMinutes(10))
                .buildAsync(id ->
                        CompletableFuture.supplyAsync(
                                () -> {
                                    simulateDatabaseCall();

                                    return new Product(
                                            id,
                                            "Laptop",
                                            50000
                                    );
                                }
                        )
                );
```

### Step 3 – Call Cache

```java
CompletableFuture<Product> future =
        productCache.get(101L);
```

### Step 4 – Process Result

```java
future.thenAccept(product ->
        System.out.println(product)
);
```

### Step 5 – Handle Failure

```java
future.exceptionally(exception -> {

    System.err.println(
            "Cache loading failed: " + exception
    );

    return null;
});
```

### Expected Result

```text
Product[id=101, name=Laptop, price=50000.0]
```

---

## 19. Common Production Mistakes

| Mistake | Problem | Better Approach |
|---|---|---|
| Using common pool blindly | Uncontrolled resource sharing | Explicit executor |
| Too many executor threads | DB pool overload | Coordinate concurrency |
| Assuming JDBC is non-blocking | Blocking worker threads | Understand I/O model |
| No timeout | Long-running futures | Configure timeouts |
| No exception handling | Failed request chains | Handle failures explicitly |
| Cancelling shared future | Other callers affected | Separate caller future |
| Unbounded queue | Memory pressure | Bounded executor strategy |
| No metrics | Async bottlenecks hidden | Instrument executor and loader |
| Assuming cross-JVM coordination | Duplicate loads across instances | Distributed coordination if required |

---

## 20. Interview Questions

**Q1. What is asynchronous caching?**

Caching in which loading operations return asynchronous results, commonly represented by `CompletableFuture`.

**Q2. Difference between AsyncCache and AsyncLoadingCache?**

`AsyncCache` supports per-call loading, while `AsyncLoadingCache` has a configured asynchronous loader.

**Q3. What is CompletableFuture?**

A Java API representing a result that may complete asynchronously.

**Q4. Does async caching automatically make JDBC non-blocking?**

No. JDBC remains blocking.

**Q5. Why configure a dedicated executor?**

To control worker resources and avoid uncontrolled use of shared thread pools.

**Q6. What is thenCompose()?**

It chains an asynchronous operation and flattens the resulting nested future.

**Q7. What is thenCombine()?**

It combines two independent futures after both complete successfully.

**Q8. Does AsyncLoadingCache coordinate same-key requests?**

Yes, concurrent requests for the same key can share an in-flight asynchronous load within the same cache instance.

**Q9. What happens when an async loader fails?**

The future completes exceptionally, and failed async mappings can be removed so later requests can retry.

**Q10. Does cancelling a CompletableFuture always cancel the database query?**

No. Cancellation of a future does not guarantee interruption or cancellation of the underlying operation.

---

## 21. Chapter 16 – Practical Checklist

### Fundamentals

- [ ] Understand synchronous vs asynchronous caching.
- [ ] Understand AsyncCache.
- [ ] Understand AsyncLoadingCache.
- [ ] Understand CompletableFuture.

### Implementation

- [ ] Configure AsyncCache.
- [ ] Configure AsyncLoadingCache.
- [ ] Implement async cache loading.
- [ ] Integrate async cache with Spring Boot.
- [ ] Return CompletableFuture from controller.
- [ ] Implement thenApply and thenCompose.
- [ ] Combine futures with thenCombine.

### Reliability

- [ ] Handle exceptions.
- [ ] Configure timeouts.
- [ ] Understand cancellation.
- [ ] Test same-key concurrent requests.
- [ ] Test cache invalidation during loading.

### Production

- [ ] Configure executor.
- [ ] Monitor executor queue.
- [ ] Coordinate executor with DB connection pool.
- [ ] Avoid unbounded submissions.
- [ ] Monitor async loading latency.
- [ ] Understand JDBC blocking behavior.

---

## 22. References

- [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
- [Caffeine Wiki](https://github.com/ben-manes/caffeine/wiki)
- [Java CompletableFuture Documentation](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)
- [Spring MVC Async Requests](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-async.html)

---

## 23. Next Chapter

# Chapter 17 – Refresh and Reload Strategies in Caffeine

Next chapter mein hum cover karenge:

- Expiration vs Refresh
- `refreshAfterWrite()`
- `LoadingCache.refresh()`
- `AsyncLoadingCache`
- Refresh trigger behavior
- Old value during refresh
- Refresh failure handling
- Custom reload logic
- Background refresh architecture
- Production refresh strategies
