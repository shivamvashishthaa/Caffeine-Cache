# Chapter 22 – Testing Caffeine Cache

## 1. Introduction to Caffeine Cache Testing

Caching application performance improve karti hai, lekin incorrect caching application mein stale data, unexpected database load aur inconsistent responses create kar sakti hai.

Isliye cache implementation ke saath proper automated testing bhi zaroori hai.

Example:

Suppose product service mein Caffeine cache configured hai.

```text
Client Request
      |
      v
Product Service
      |
      v
Caffeine Cache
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

Humein verify karna hai:

- Cache hit par database call nahi honi chahiye.
- Cache miss par database call honi chahiye.
- Loaded result cache mein store hona chahiye.
- Expired entry dobara load honi chahiye.
- Maximum size limit respect honi chahiye.
- Concurrent requests safe honi chahiye.
- Refresh expected behavior follow kare.
- Spring Cache annotations properly work karein.

## 2. Testing Environment

Is chapter mein following stack use karenge:

| Technology | Purpose |
|---|---|
| Java 21 | Programming language |
| Caffeine | Local caching |
| JUnit 5 | Test framework |
| Mockito | Mock dependencies |
| AssertJ | Assertions |
| Spring Boot Test | Integration testing |
| Testcontainers | External dependencies testing |

### Maven Dependencies

Spring Boot project mein generally:

```xml
<dependencies>

    <!-- Caffeine Cache -->
    <dependency>
        <groupId>com.github.ben-manes.caffeine</groupId>
        <artifactId>caffeine</artifactId>
    </dependency>

    <!-- Spring Boot Testing -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>

</dependencies>
```

Spring Boot dependency management use kar rahe ho toh compatible versions BOM se resolve karo.

`spring-boot-starter-test` generally JUnit Jupiter, Mockito aur AssertJ provide karta hai.

Verify dependencies:

```bash
mvn dependency:tree
```

## 3. Sample Application Structure

Hum ek simple Product Service test karenge.

```text
src/
├── main/
│   └── java/
│       └── com/example/cache/
│           ├── config/
│           │   └── CacheConfig.java
│           ├── controller/
│           │   └── ProductController.java
│           ├── model/
│           │   └── Product.java
│           ├── repository/
│           │   └── ProductRepository.java
│           └── service/
│               └── ProductService.java
│
└── test/
    └── java/
        └── com/example/cache/
            ├── service/
            │   └── ProductServiceTest.java
            └── cache/
                └── CaffeineCacheTest.java
```

### Product Model

```java
public record Product(
        Long id,
        String name,
        double price
) {}
```

Immutable DTO cache mein store karne ke liye useful hai.

### Product Repository

```java
public interface ProductRepository {

    Product findById(Long id);
}
```

Yahan repository interface use kar rahe hain, taaki unit testing mein mock bana sakein.

### Product Service

```java
@Service
public class ProductService {

    private final ProductRepository repository;

    private final Cache<Long, Product> productCache;

    public ProductService(
            ProductRepository repository,
            Cache<Long, Product> productCache
    ) {
        this.repository = repository;
        this.productCache = productCache;
    }

    public Product getProduct(Long id) {

        return productCache.get(
                id,
                repository::findById
        );
    }

    public void invalidate(Long id) {
        productCache.invalidate(id);
    }
}
```

`Cache.get(key, mappingFunction)` cache miss par loader execute karta hai aur result cache mein store karta hai.

Loader ko non-null result return karna chahiye. Missing product ke liye application ko exception ya explicit negative-caching strategy define karni hogi.

## 4. Unit Testing – Cache Hit and Cache Miss

Sabse pehle verify karenge ki cache hit aur miss expected behavior follow karte hain.

### 4.1 Cache Miss Test

Expected behavior:

1. Product cache mein nahi hai.
2. Service call hoti hai.
3. Repository call hoti hai.
4. Product return hota hai.
5. Product cache mein store ho jata hai.

```java
@ExtendWith(MockitoExtension.class)
class ProductServiceTest {

    @Mock
    private ProductRepository repository;

    private Cache<Long, Product> cache;

    private ProductService productService;

    @BeforeEach
    void setUp() {

        cache = Caffeine.newBuilder()
                .recordStats()
                .build();

        productService = new ProductService(
                repository,
                cache
        );
    }

    @Test
    void shouldLoadProductWhenCacheMiss() {

        Product product =
                new Product(1L, "Laptop", 75000);

        when(repository.findById(1L))
                .thenReturn(product);

        Product result =
                productService.getProduct(1L);

        assertEquals(product, result);

        verify(repository, times(1))
                .findById(1L);

        assertEquals(
                product,
                cache.getIfPresent(1L)
        );
    }
}
```

### Explanation

| Statement | Purpose |
|---|---|
| `@Mock` | Repository ka mock create karta hai |
| `when()` | Mock behavior define karta hai |
| `getProduct()` | Service execute karta hai |
| `verify()` | Repository interaction verify karta hai |
| `getIfPresent()` | Cache entry verify karta hai |

### 4.2 Cache Hit Test

Ab product pehle se cache mein available hai.

Expected behavior:

- Product cache se return hoga.
- Repository call nahi hogi.

```java
@Test
void shouldReturnProductFromCache() {

    Product product =
            new Product(1L, "Laptop", 75000);

    cache.put(1L, product);

    Product result =
            productService.getProduct(1L);

    assertEquals(product, result);

    verifyNoInteractions(repository);
}
```

### Important Learning

Sirf response verify karna sufficient nahi hai.

Humein repository interaction bhi verify karna chahiye.

Otherwise test pass ho sakta hai even if application har request par database call kar rahi ho.

## 5. Testing Cache Invalidation

Ab verify karenge ki invalidation ke baad next request database se data load karti hai.

```java
@Test
void shouldReloadProductAfterInvalidation() {

    Product oldProduct =
            new Product(1L, "Laptop", 75000);

    Product updatedProduct =
            new Product(1L, "Laptop", 80000);

    when(repository.findById(1L))
            .thenReturn(oldProduct, updatedProduct);

    Product firstResult =
            productService.getProduct(1L);

    assertEquals(75000, firstResult.price());

    productService.invalidate(1L);

    Product secondResult =
            productService.getProduct(1L);

    assertEquals(80000, secondResult.price());

    verify(repository, times(2))
            .findById(1L);
}
```

### Expected Flow

```text
First Request
     |
     v
Cache MISS
     |
     v
Database: 75000
     |
     v
Cache PUT

Invalidate Cache

Second Request
     |
     v
Cache MISS
     |
     v
Database: 80000
     |
     v
Cache PUT
```

## 6. Testing Cache Expiration

Expiration testing mein developers aksar `Thread.sleep()` use karte hain.

Example:

```java
Thread.sleep(5000);
```

Ye approach problematic hai:

- Tests slow ho jate hain.
- CI environment mein timing unreliable ho sakti hai.
- Machine load ke according behavior vary kar sakta hai.

Better approach: Caffeine ka `Ticker` use karo.

### 6.1 What Is Ticker?

`Ticker` Caffeine ko elapsed time measure karne ka source provide karta hai.

Normally system ticker use hota hai.

Testing mein hum controllable ticker provide kar sakte hain.

### 6.2 Custom Testing Ticker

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

Is ticker ko test ke andar manually advance kar sakte hain.

### 6.3 Expiration Test

```java
@Test
void shouldExpireEntryAfterWriteDuration() {

    ManualTicker ticker = new ManualTicker();

    Cache<Long, Product> cache =
            Caffeine.newBuilder()
                    .expireAfterWrite(
                            Duration.ofSeconds(10)
                    )
                    .ticker(ticker)
                    .build();

    Product product =
            new Product(1L, "Laptop", 75000);

    cache.put(1L, product);

    assertNotNull(cache.getIfPresent(1L));

    // Advance cache time by 11 seconds
    ticker.advance(Duration.ofSeconds(11));

    assertNull(cache.getIfPresent(1L));
}
```

### Important

`Ticker` ko advance karne ke baad expired entry logically unavailable ho jati hai.

Physical cleanup maintenance ke through ho sakti hai.

Agar test mein physical removal ya estimated size inspect karna ho toh `cleanUp()` call kar sakte hain.

```java
cache.cleanUp();
```

## 7. Testing expireAfterAccess

`expireAfterAccess()` mein entry ka expiration access activity par depend karta hai.

```java
@Test
void shouldExtendExpirationOnAccess() {

    ManualTicker ticker = new ManualTicker();

    Cache<Long, Product> cache =
            Caffeine.newBuilder()
                    .expireAfterAccess(
                            Duration.ofSeconds(10)
                    )
                    .ticker(ticker)
                    .build();

    Product product =
            new Product(1L, "Laptop", 75000);

    cache.put(1L, product);

    ticker.advance(Duration.ofSeconds(8));

    assertNotNull(cache.getIfPresent(1L));

    // Access ne expiration timer reset kar diya

    ticker.advance(Duration.ofSeconds(8));

    assertNotNull(cache.getIfPresent(1L));

    ticker.advance(Duration.ofSeconds(11));

    assertNull(cache.getIfPresent(1L));
}
```

### Expected Timeline

| Time | Operation | Expected |
|---|---|---|
| 0 sec | Put entry | Available |
| 8 sec | Read entry | Available |
| 16 sec | Read after previous access | Available |
| 27 sec | Read after 11 seconds idle | Expired |

## 8. Testing Maximum Size and Eviction

Ab verify karenge ki configured maximum size respect hota hai.

```java
@Test
void shouldRespectMaximumCacheSize() {

    Cache<Integer, String> cache =
            Caffeine.newBuilder()
                    .maximumSize(2)
                    .build();

    cache.put(1, "One");
    cache.put(2, "Two");
    cache.put(3, "Three");

    cache.cleanUp();

    assertTrue(cache.estimatedSize() <= 2);
}
```

### Important

Caffeine eviction maintenance-based ho sakti hai.

Isliye:

- Exact victim assume mat karo.
- Har insertion ke turant baad exact size assert mat karo.
- `cleanUp()` ke baad bounded size verify kar sakte ho.
- Eviction policy ke internal implementation par test dependent mat banao.

## 9. Testing LoadingCache

`LoadingCache` mein loader automatically execute hota hai.

```java
@Test
void shouldLoadValueUsingLoadingCache() {

    AtomicInteger loadCount =
            new AtomicInteger();

    LoadingCache<Long, Product> cache =
            Caffeine.newBuilder()
                    .build(id -> {

                        loadCount.incrementAndGet();

                        return new Product(
                                id,
                                "Laptop",
                                75000
                        );
                    });

    Product first = cache.get(1L);

    Product second = cache.get(1L);

    assertEquals(first, second);

    assertEquals(1, loadCount.get());
}
```

### Expected Behavior

```text
First get(1)
     |
     v
Cache MISS
     |
     v
Loader Executes
     |
     v
Value Stored

Second get(1)
     |
     v
Cache HIT
     |
     v
Return Existing Value
```

## 10. Testing Concurrent Cache Loading

Caffeine same cache instance mein same key ke concurrent loading requests ko coordinate kar sakta hai.

Is behavior ko test karenge.

```java
@Test
void shouldCoordinateConcurrentLoadsForSameKey()
        throws Exception {

    AtomicInteger loadCount =
            new AtomicInteger();

    LoadingCache<Long, Product> cache =
            Caffeine.newBuilder()
                    .build(id -> {

                        loadCount.incrementAndGet();

                        return new Product(
                                id,
                                "Laptop",
                                75000
                        );
                    });

    ExecutorService executor =
            Executors.newFixedThreadPool(10);

    try {

        List<Callable<Product>> tasks =
                IntStream.range(0, 10)
                        .mapToObj(i ->
                                (Callable<Product>)
                                        () -> cache.get(1L)
                        )
                        .toList();

        List<Future<Product>> results =
                executor.invokeAll(tasks);

        for (Future<Product> result : results) {
            assertEquals(
                    "Laptop",
                    result.get().name()
            );
        }

        assertEquals(1, loadCount.get());

    } finally {
        executor.shutdownNow();
    }
}
```

### Important Testing Detail

Ye test same key aur same cache instance ke concurrent loading behavior ko verify karta hai.

Ye guarantee nahi karta ki:

- Different JVM instances mein one load hi hoga.
- Different keys serialize honge.
- Database globally single query execute karega.

## 11. Testing Cache Statistics

Statistics collect karne ke liye `recordStats()` required hai.

```java
@Test
void shouldRecordCacheStatistics() {

    Cache<Long, Product> cache =
            Caffeine.newBuilder()
                    .recordStats()
                    .build();

    Product product =
            new Product(1L, "Laptop", 75000);

    cache.put(1L, product);

    cache.getIfPresent(1L);  // Hit
    cache.getIfPresent(2L);  // Miss

    CacheStats stats = cache.stats();

    assertEquals(1, stats.hitCount());
    assertEquals(1, stats.missCount());
    assertEquals(2, stats.requestCount());
}
```

### Statistics Without recordStats()

Agar `recordStats()` enable nahi kiya, toh normal cache statistics meaningful request counters collect nahi karenge.

Isliye metrics testing mein cache configuration verify karna bhi important hai.

## 12. Testing Spring Cache Annotations

Ab Spring Cache abstraction ke saath integration test karenge.

### Service

```java
@Service
public class ProductService {

    private final ProductRepository repository;

    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }

    @Cacheable(
            cacheNames = "products",
            key = "#id"
    )
    public Product getProduct(Long id) {
        return repository.findById(id);
    }
}
```

### Cache Configuration

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public CacheManager cacheManager() {

        CaffeineCacheManager manager =
                new CaffeineCacheManager("products");

        manager.setCaffeine(
                Caffeine.newBuilder()
                        .maximumSize(1000)
                        .recordStats()
        );

        return manager;
    }
}
```

### Integration Test

```java
@SpringBootTest
class ProductCacheIntegrationTest {

    @Autowired
    private ProductService productService;

    @MockBean
    private ProductRepository repository;

    @Test
    void shouldCacheServiceMethodResult() {

        Product product =
                new Product(1L, "Laptop", 75000);

        when(repository.findById(1L))
                .thenReturn(product);

        Product first =
                productService.getProduct(1L);

        Product second =
                productService.getProduct(1L);

        assertEquals(first, second);

        verify(repository, times(1))
                .findById(1L);
    }
}
```

**Version note:** Spring Boot ke selected version ke according test bean replacement APIs change ho sakti hain. Newer Spring Boot releases mein `@MockitoBean` available ho sakta hai; project ke version ke according appropriate annotation use karo.

### Important: Proxy Behavior

Spring Cache annotations generally proxy-based interception use karti hain.

Agar same class ke andar ek method doosre `@Cacheable` method ko call kare, toh default proxy mode mein caching interception bypass ho sakta hai.

Isliye test mein actual Spring-managed bean invoke karo. Direct `new ProductService(...)` se annotation-based caching test nahi hogi.

## 13. Testing @CachePut and @CacheEvict

### @CachePut

Method execute hota hai aur result cache mein update hota hai.

```java
@CachePut(
        cacheNames = "products",
        key = "#product.id()"
)
public Product updateProduct(Product product) {

    return repository.save(product);
}
```

### @CacheEvict

Cache entry remove karta hai.

```java
@CacheEvict(
        cacheNames = "products",
        key = "#id"
)
public void deleteProduct(Long id) {

    repository.deleteById(id);
}
```

Testing mein verify karo:

- Update method execute hua.
- New result cache mein available hai.
- Delete ke baad cache entry remove hui.
- Next read fresh repository result load karti hai.

## 14. Testing Refresh Behavior

`refreshAfterWrite()` test karna thoda different hai.

Remember:

`refreshAfterWrite()` scheduled background refresh nahi hai.

Entry refresh ke liye eligible hoti hai, aur access refresh trigger kar sakta hai.

### Testing Approach

- Controllable `Ticker` use karo.
- Loader execution count track karo.
- Refresh executor control karo.
- Refresh future/task completion synchronize karo.
- Old value serve hone aur refreshed value available hone ka behavior verify karo.

Production-style refresh test mein arbitrary sleep avoid karo.

Caffeine `LoadingCache` refresh behavior aur asynchronous reload ke liye selected API version ke according test implement karo.

## 15. Testing AsyncCache

Async cache mein values `CompletableFuture` ke through represent hoti hain.

Example:

```java
@Test
void shouldLoadValueUsingAsyncCache()
        throws Exception {

    AsyncCache<Long, Product> cache =
            Caffeine.newBuilder()
                    .buildAsync();

    CompletableFuture<Product> future =
            cache.get(
                    1L,
                    (id, executor) ->
                            CompletableFuture.completedFuture(
                                    new Product(
                                            id,
                                            "Laptop",
                                            75000
                                    )
                            )
            );

    Product product =
            future.get(5, TimeUnit.SECONDS);

    assertEquals("Laptop", product.name());
}
```

### Async Testing Considerations

- Future completion verify karo.
- Exceptional completion test karo.
- Timeout behavior test karo.
- Cancellation behavior carefully test karo.
- Shared in-flight future ko ek caller ke cancellation se affect hone ka risk consider karo.
- Executor ko deterministic testing ke liye control karo.

`CompletableFuture.get(timeout, unit)` ka timeout test thread ko bound karta hai; ye underlying database query cancellation guarantee nahi karta.

## 16. Testing Negative Caching

Agar product exist nahi karta, toh har request database query repeat kar sakti hai.

Negative caching ek possible solution hai.

Example:

```java
Cache<Long, Optional<Product>> cache =
        Caffeine.newBuilder()
                .expireAfterWrite(Duration.ofSeconds(30))
                .build();
```

Loader:

```java
Optional<Product> product =
        cache.get(
                productId,
                id -> repository.findOptionalById(id)
        );
```

Testing:

- Existing product result cache ho.
- Missing product ke liye `Optional.empty()` cache ho.
- TTL ke baad missing product dobara load ho.
- Product create hone par negative cache invalidate ho.

**Important:** Caffeine direct `null` values cache nahi karta. `Optional.empty()` ek non-null wrapper hai, isliye negative caching ke liye use kiya ja sakta hai.

## 17. Testing Redis Integration

Jab application Caffeine + Redis use karti hai, toh Redis interaction integration test karna chahiye.

Redis ke liye Testcontainers use kar sakte hain.

Example dependency:

```xml
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
```

Selected Testcontainers release ke according Redis container module/dependency bhi add karna hoga.

Test objectives:

- Redis key creation.
- JSON serialization/deserialization.
- Redis TTL.
- Redis miss fallback.
- Redis unavailable behavior.
- L1 cache population from L2.
- Cache invalidation across application instances.

### Important

Mock Redis unit tests ke liye useful hai.

Lekin actual Redis serialization, TTL aur connection behavior verify karne ke liye real Redis integration test better hai.

## 18. Testing Distributed Invalidation

Multiple application instances ke scenario mein test karo:

```text
              Kafka
                |
       +--------+--------+
       |                 |
       v                 v
     App-1             App-2
       |                 |
       v                 v
   Caffeine-1        Caffeine-2
```

Test scenarios:

1. Dono instances same product cache karein.
2. Product update event publish ho.
3. Dono instances event consume karein.
4. Dono local caches invalidate karein.
5. Next read latest database value return kare.

Additional scenarios:

- Duplicate event.
- Delayed event.
- Out-of-order event.
- Consumer restart.
- Kafka unavailable.
- Consumer lag.
- App instance restart.

Distributed invalidation test ke liye Kafka integration environment required hoga. Unit test alone broadcast delivery guarantee verify nahi kar sakta.

## 19. Common Testing Mistakes

| Mistake | Better Approach |
|---|---|
| Every test mein Thread.sleep | Controllable Ticker |
| Only response assert karna | Repository interactions verify karo |
| Exact eviction victim assert karna | Capacity invariant verify karo |
| Direct object creation se Spring cache test karna | Spring-managed bean use karo |
| Cache stats without recordStats | Enable statistics |
| Concurrent test without synchronization | Executor and futures control karo |
| Only mocks se Redis test karna | Testcontainers integration test |
| Same Kafka group ko broadcast samajhna | Multi-instance integration test |
| Mutable DTO cache karna | Immutable DTOs |
| Refresh test mein arbitrary delay | Controlled ticker/executor |

## 20. Recommended Testing Strategy

Production-ready caching ke liye layered testing approach follow karo.

| Test Type | What to Verify |
|---|---|
| Unit Test | Hit, miss, loading, invalidation |
| Time-based Test | Expiration, refresh |
| Concurrency Test | Same-key loading and thread safety |
| Spring Integration Test | Cache annotations and CacheManager |
| Redis Integration Test | Serialization, TTL, failure |
| Kafka Integration Test | Event propagation and invalidation |
| Performance Test | Throughput, latency, memory behavior |

### Suggested Test Coverage

**Core tests:**
- [ ] Cache hit
- [ ] Cache miss
- [ ] Cache population
- [ ] Invalidation
- [ ] Expiration
- [ ] Eviction
- [ ] Statistics

**Advanced tests:**
- [ ] Concurrent loading
- [ ] Refresh
- [ ] Async loading
- [ ] Negative caching
- [ ] Loader failure

**Integration tests:**
- [ ] Spring Cache annotations
- [ ] Redis integration
- [ ] Kafka invalidation
- [ ] Multi-instance behavior

**Production tests:**
- [ ] Cache stampede
- [ ] Redis failure
- [ ] Kafka failure
- [ ] Cold-start behavior
- [ ] Memory pressure
- [ ] Load testing

## 21. Running Tests

Maven commands:

Run all tests:

```bash
mvn test
```

Run a specific test class:

```bash
mvn -Dtest=ProductServiceTest test
```

Run integration tests according to project naming and build configuration:

```bash
mvn verify
```

Generate test reports:

```bash
mvn surefire-report:report
```

Note: Failsafe/Surefire separation aur integration-test naming project ke Maven configuration par depend karega.

## 22. Interview Questions

### Q1. How do you test Caffeine cache hits?

Prepopulate the cache, invoke the service and verify that the repository is not called.

### Q2. How do you test cache expiration without Thread.sleep()?

Use a controllable `Ticker` and advance its time explicitly.

### Q3. What is the purpose of recordStats()?

It enables cache statistics collection such as hits, misses, load counts and evictions.

### Q4. Why should we not assert the exact eviction victim?

Caffeine uses an adaptive eviction policy. Exact victim selection is an implementation detail and may vary with workload and maintenance.

### Q5. How do you test concurrent loading?

Use multiple threads requesting the same key and verify the loader execution behavior for that cache instance.

### Q6. How do you test Spring @Cacheable?

Start the Spring context, invoke the Spring-managed proxied bean and verify that repeated calls do not repeatedly invoke the repository.

### Q7. Why are mocks insufficient for Redis integration testing?

Mocks cannot validate real Redis serialization, TTL, networking or server behavior.

### Q8. How do you test asynchronous caching?

Control the executor and verify future completion, failure, timeout and cancellation behavior.

### Q9. What is negative caching?

Caching the result that a requested item does not exist, generally using a non-null representation such as `Optional.empty()`.

### Q10. What is the difference between unit and integration testing for caching?

Unit tests verify isolated cache behavior. Integration tests verify actual framework, database, Redis, Kafka and application interactions.

## 23. Chapter Checklist

- [ ] Understand Caffeine testing strategy.
- [ ] Write cache hit test.
- [ ] Write cache miss test.
- [ ] Verify repository interactions.
- [ ] Test invalidation.
- [ ] Test expiration using Ticker.
- [ ] Test expireAfterAccess.
- [ ] Test maximumSize.
- [ ] Test LoadingCache.
- [ ] Test concurrent loading.
- [ ] Test CacheStats.
- [ ] Test Spring @Cacheable.
- [ ] Test @CachePut.
- [ ] Test @CacheEvict.
- [ ] Test refresh behavior.
- [ ] Test AsyncCache.
- [ ] Test negative caching.
- [ ] Test Redis integration.
- [ ] Test Kafka invalidation.

## 24. Official References

1. [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
2. [Caffeine Wiki – Population](https://github.com/ben-manes/caffeine/wiki/Population)
3. [Caffeine Wiki – Eviction](https://github.com/ben-manes/caffeine/wiki/Eviction)
4. [Caffeine Wiki – Refresh](https://github.com/ben-manes/caffeine/wiki/Refresh)
5. [JUnit 5 Documentation](https://junit.org/junit5/docs/current/user-guide/)
6. [Mockito Documentation](https://site.mockito.org/)
7. [Spring Boot Testing](https://docs.spring.io/spring-boot/reference/testing/)
8. [Testcontainers Documentation](https://java.testcontainers.org/)

## 25. Next Chapter

# Chapter 23 – Caffeine Best Practices

Next chapter mein hum production application ke liye Caffeine best practices cover karenge:

- Cache Design Principles.
- TTL Selection.
- Cache Size Planning.
- Immutable Cached Objects.
- Cache Invalidation.
- Cache Stampede Prevention.
- Negative Caching.
- Memory Management.
- Observability.
- Performance Optimization.
- Production Configuration.
- Common Anti-Patterns.
