# Chapter 14 – Cache Invalidation Strategies

## 1. Introduction to Cache Invalidation

Cache invalidation ka matlab hai cache mein stored stale ya outdated data ko remove ya update karna.

Maan lo humare paas ek Product hai:

```text
Product ID: 101
Product Name: Laptop
Price: 50000
```

Database aur Caffeine cache dono mein ye data stored hai.

Ab product ki price update hoti hai:

```text
Database Price: 55000
Cache Price:    50000
```

Ab database mein latest data hai, lekin cache old data return kar raha hai.

Is problem ko **Cache Inconsistency** kehte hain.

Cache invalidation ka purpose hai ensure karna ki outdated cache entry future requests ko incorrect data na de.

### 1.1 Cache Invalidation kyun zaroori hai?

- Database update hone ke baad stale data avoid karna.
- Product delete hone ke baad deleted product return hone se rokna.
- User profile update ke baad latest information serve karna.
- Multiple application instances ke caches synchronize karna.
- Business data ki correctness maintain karna.

---

## 2. Understanding Stale Cache

Stale cache tab hota hai jab cache mein stored value database ke latest state se match nahi karti.

### Example

Initial state:

```text
Database:
Product 101 -> Price 50000

Cache:
Product 101 -> Price 50000
```

Database update:

```sql
UPDATE products
SET price = 55000
WHERE id = 101;
```

New state:

```text
Database:
Product 101 -> Price 55000

Cache:
Product 101 -> Price 50000
```

Agar application cache se data read karti hai, toh user ko old price milegi.

### 2.1 Stale Data ke Common Reasons

| Reason | Example |
|---|---|
| Database update | Product price changed |
| Database delete | Product removed |
| External update | Another service updated product |
| Multiple instances | One instance updated, another cache unchanged |
| Failed invalidation | Database saved but cache eviction failed |
| Long TTL | Old data remains cached for too long |

---

## 3. Cache Invalidation vs Cache Expiration

Dono concepts related hain, lekin same nahi hain.

### Cache Invalidation

Application ya event explicitly cache entry remove/update karta hai.

```java
cache.invalidate(101L);
```

### Cache Expiration

Configured time ya access policy ke basis par entry expire hoti hai.

```java
Caffeine.newBuilder()
        .expireAfterWrite(Duration.ofMinutes(10))
        .build();
```

### Difference

| Feature | Invalidation | Expiration |
|---|---|---|
| Trigger | Explicit operation/event | Time/access policy |
| Timing | Application-controlled | Configured policy |
| Purpose | Data change reflect karna | Entry lifetime limit karna |
| Example | Product update ke baad evict | 10 minutes baad expire |

**Important:** TTL stale data ki maximum possible age ko limit kar sakta hai, lekin immediate consistency guarantee nahi karta.

---

## 4. Strategy 1 – Manual Cache Invalidation

Manual invalidation mein application khud cache entry remove karti hai.

Standalone Caffeine example:

```java
@Service
public class ProductCacheService {

    private final Cache<Long, Product> cache;

    public ProductCacheService(Cache<Long, Product> cache) {
        this.cache = cache;
    }

    public void evictProduct(Long productId) {

        cache.invalidate(productId);
    }
}
```

### 4.1 Invalidation After Update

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

    public Product updateProduct(Long id, Product request) {

        Product product = repository.findById(id)
                .orElseThrow();

        product.setName(request.getName());
        product.setPrice(request.getPrice());

        Product updated = repository.save(product);

        // Remove old cached value after database update.
        productCache.invalidate(id);

        return updated;
    }
}
```

### Flow

```text
Update Request
      |
      v
Fetch Product
      |
      v
Update Database
      |
      v
Database Save Successful?
      |
      v
Invalidate Cache
      |
      v
Return Updated Product
```

### Advantages

- Simple implementation.
- Easy to understand.
- Targeted cache invalidation.
- Suitable for single application instance.

### Limitations

- Every update path must invalidate the cache.
- Other application instances are not automatically notified.
- Cache invalidation failure can leave stale data.
- External database updates may bypass this logic.

---

## 5. Strategy 2 – Cache-Aside with Invalidation

Cache-Aside pattern mein application cache aur database dono manage karti hai.

Read operation:

1. Cache check karo.
2. Cache hit par value return karo.
3. Cache miss par database se load karo.
4. Result cache mein store karo.

Write operation:

1. Database update karo.
2. Cache entry invalidate karo.
3. Next read par fresh data load hone do.

### 5.1 Spring Boot Example

```java
@Service
@CacheConfig(cacheNames = "products")
public class ProductService {

    private final ProductRepository repository;

    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }

    @Cacheable(key = "#id")
    public Product getProduct(Long id) {

        return repository.findById(id)
                .orElseThrow();
    }

    @CacheEvict(key = "#id")
    public void updateProduct(Long id, ProductRequest request) {

        Product product = repository.findById(id)
                .orElseThrow();

        product.setName(request.name());
        product.setPrice(request.price());

        repository.save(product);
    }
}
```

### 5.2 Why Invalidate Instead of Update?

Is pattern mein hum updated value ko manually cache mein put nahi kar rahe.

Hum old entry remove kar dete hain.

Next request:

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
Database Read
   |
   v
Latest Value Cached
```

Is approach ka advantage hai ki cache mein partially updated ya incorrectly mapped object store karne ka risk kam hota hai.

Lekin next request database se fresh data load karne ke liye responsible hogi.

---

## 6. Strategy 3 – TTL-Based Invalidation

TTL ka full form hai Time To Live.

Caffeine mein `expireAfterWrite()` use karke entry ki lifetime configure kar sakte hain.

```java
@Bean
public Cache<Long, Product> productCache() {

    return Caffeine.newBuilder()
            .maximumSize(10_000)
            .expireAfterWrite(Duration.ofMinutes(10))
            .recordStats()
            .build();
}
```

Meaning:

- Entry write hone ke baad 10 minutes tak eligible rahegi.
- Uske baad expired entry cache lookup se available nahi hogi.
- Physical cleanup maintenance ke through ho sakta hai.

### 6.1 TTL Example

```text
10:00 AM -> Product cached
10:03 AM -> Product read
10:05 AM -> Database updated
10:10 AM -> Original cache entry expires
10:11 AM -> Next read loads fresh data
```

Is example mein 10:05 AM se 10:10 AM tak stale data serve ho sakta hai.

### 6.2 TTL ke Advantages

- Simple configuration.
- Old entries indefinitely nahi rehti.
- Cache memory management mein help.
- Explicit invalidation miss hone par stale data ki duration limit kar sakta hai.

### 6.3 TTL ke Limitations

- Immediate consistency nahi milti.
- Frequent updates wale data ke liye stale reads possible hain.
- Very short TTL se database load badh sakta hai.
- Very long TTL se stale data ka risk badhta hai.

**Production recommendation:** TTL ko safety boundary ki tarah use karo, primary consistency mechanism ki tarah nahi.

---

## 7. Strategy 4 – Cache Update Instead of Eviction

Invalidation ke alawa hum cache ko updated value se replace bhi kar sakte hain.

### Example

```java
@CachePut(
    value = "products",
    key = "#result.id"
)
public Product updateProduct(Long id, ProductRequest request) {

    Product product = repository.findById(id)
            .orElseThrow();

    product.setName(request.name());
    product.setPrice(request.price());

    return repository.save(product);
}
```

### Flow

```text
Update Request
      |
      v
Database Update
      |
      v
Updated Product Returned
      |
      v
Cache Entry Replaced
      |
      v
Future Reads Get Updated Value
```

### Invalidation vs Update

| Scenario | Invalidation | Cache Update |
|---|---|---|
| Updated object available | Useful | Useful |
| Complex object mapping | Safer in many cases | Mapping must be correct |
| Next read | Database load required | May be cache hit |
| Cache consistency | Old value removed | New value stored |
| Failure handling | Invalidation failure possible | Cache update failure possible |

Single-instance Caffeine cache mein dono approaches valid hain. Choice business requirements aur failure handling par depend karti hai.

---

## 8. The Multiple Application Instance Problem

Ab ek important distributed systems problem samjho.

Maan lo humare paas do Spring Boot instances hain:

```text
                 Load Balancer
                       |
              +--------+--------+
              |                 |
              v                 v
        Application A     Application B
              |                 |
         Caffeine A         Caffeine B
              |                 |
              +--------+--------+
                       |
                    Database
```

Dono application instances ka apna local Caffeine cache hai.

Initial state:

```text
Database Price = 50000

Application A Cache = 50000
Application B Cache = 50000
```

Ab Application A product update karti hai:

```text
Database Price = 55000

Application A Cache = Invalidated
Application B Cache = 50000
```

Problem:

Application B abhi bhi old price return kar sakti hai.

**Important concept:** Caffeine local cache hai. Ek JVM ke andar ki invalidation automatically doosri JVM ke Caffeine cache tak nahi pahunchti.

Is problem ko solve karne ke liye distributed invalidation mechanism chahiye.

---

## 9. Strategy 5 – Event-Driven Cache Invalidation

Event-driven invalidation mein ek application data update hone ke baad event publish karti hai.

Baaki application instances event consume karke apne local caches invalidate karti hain.

Kafka iske liye ek possible messaging platform hai.

### 9.1 Architecture

```text
             Product Update Request
                       |
                       v
                Product Service
                       |
                       v
                  PostgreSQL
                       |
                       v
                Publish Event
                       |
                       v
                Kafka Topic
               product-events
                       |
             +---------+---------+
             |                   |
             v                   v
       Application A       Application B
             |                   |
             v                   v
       Caffeine Cache      Caffeine Cache
             |                   |
             v                   v
       Invalidate Key      Invalidate Key
```

### 9.2 Event Structure

Example event:

```json
{
  "eventId": "evt-1001",
  "eventType": "PRODUCT_UPDATED",
  "productId": 101,
  "version": 2
}
```

Is event ka purpose product data distribute karna nahi, balki related local cache entry invalidate karwana bhi ho sakta hai.

### 9.3 Event Publisher

Conceptual Spring Kafka example:

```java
public record ProductCacheInvalidationEvent(
        String eventId,
        String eventType,
        Long productId,
        Long version
) {}
```

```java
@Service
public class ProductEventPublisher {

    private final KafkaTemplate<String, ProductCacheInvalidationEvent> kafkaTemplate;

    public ProductEventPublisher(
            KafkaTemplate<String, ProductCacheInvalidationEvent> kafkaTemplate
    ) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void publishProductUpdated(Long productId) {

        ProductCacheInvalidationEvent event =
                new ProductCacheInvalidationEvent(
                        UUID.randomUUID().toString(),
                        "PRODUCT_UPDATED",
                        productId,
                        2L
                );

        kafkaTemplate.send(
                "product-events",
                productId.toString(),
                event
        );
    }
}
```

Ye illustrative publisher hai. Real application mein version database se aana chahiye; hardcoded version sirf example ke liye hai.

### 9.4 Event Consumer

```java
@Component
public class ProductCacheEventConsumer {

    private final Cache<Long, Product> productCache;

    public ProductCacheEventConsumer(
            Cache<Long, Product> productCache
    ) {
        this.productCache = productCache;
    }

    @KafkaListener(
            topics = "product-events",
            groupId = "product-cache-group"
    )
    public void consume(ProductCacheInvalidationEvent event) {

        if ("PRODUCT_UPDATED".equals(event.eventType())
                || "PRODUCT_DELETED".equals(event.eventType())) {

            productCache.invalidate(event.productId());
        }
    }
}
```

### 9.5 Critical Kafka Consumer Group Detail

Yahan ek bahut important mistake avoid karni hai.

Agar multiple application instances ko har event receive karke apna local Caffeine cache invalidate karna hai, toh sab instances ko same Kafka consumer group mein rakhna generally correct nahi hoga.

Same consumer group mein Kafka partitions consumers ke beech distribute karta hai. Har event har consumer ko nahi milta.

Agar instance A aur B dono ko har invalidation event chahiye, toh:

```text
Application A -> Consumer Group: cache-invalidation-A
Application B -> Consumer Group: cache-invalidation-B
```

Har application instance ka independent group ID ho sakta hai.

Lekin is design mein instance lifecycle, scaling aur offsets manage karne honge. Har ephemeral instance ke liye independent group banana operationally expensive ho sakta hai.

Alternative approaches:

- Shared distributed cache.
- Redis Pub/Sub or another broadcast mechanism.
- Dedicated invalidation gateway.
- Stable instance groups with carefully designed broadcast delivery.
- Distributed cache management platform.

**Architectural lesson:** Kafka consumer groups load balancing ke liye hain, automatic broadcast ke liye nahi.

---

## 10. Strategy 6 – Transactional Outbox Pattern

Event-driven invalidation mein ek major failure scenario hai.

Maan lo application ye operations perform karti hai:

1. Database update.
2. Kafka event publish.

Ab kya hoga agar database update successful ho gaya, lekin Kafka publish fail ho gaya?

```text
Database Update: SUCCESS
Kafka Publish:   FAILED
Cache Invalidation: NOT DELIVERED
```

Result:

Kisi doosre application instance mein stale cache reh sakta hai.

Is problem ko solve karne ke liye Transactional Outbox pattern use kar sakte hain.

### 10.1 What is Transactional Outbox?

Transactional Outbox pattern mein business data aur event ko same database transaction mein save kiya jata hai.

Example tables:

```text
products
--------
id
name
price
version
```

```text
outbox_events
-------------
id
aggregate_id
event_type
payload
status
created_at
published_at
```

### 10.2 Transaction Flow

```text
             Update Product
                    |
                    v
             Begin DB Transaction
                    |
             +------+------+
             |             |
             v             v
       Update Product   Insert Outbox Event
             |             |
             +------+------+
                    |
                    v
               Commit
                    |
                    v
             Outbox Publisher
                    |
                    v
               Publish Kafka
                    |
                    v
             Mark Event Published
```

Agar transaction rollback hota hai, toh product update aur outbox event dono rollback honge.

Agar database commit successful hai, toh outbox event persistent rahega. Publisher retry karke Kafka tak event pahucha sakta hai.

### 10.3 Important

Transactional Outbox Kafka publish ko database transaction ke saath ek distributed atomic operation nahi banata.

Ye database update aur event record ko atomic banata hai. Publisher asynchronous delivery aur retry handle karta hai.

### 10.4 Outbox Reliability Requirements

Production implementation mein ye handle karna zaroori hai:

- Retry with backoff.
- Duplicate event delivery.
- Idempotent consumers.
- Failed event monitoring.
- Poison messages.
- Event ordering where required.
- Outbox cleanup/archival.
- Publisher concurrency and locking.

---

## 11. Idempotent Cache Invalidation

Kafka ya kisi messaging system mein event duplicate deliver ho sakta hai.

Example:

```text
Event 1 -> Invalidate Product 101
Event 1 -> Delivered Again
```

Caffeine invalidation:

```java
productCache.invalidate(101L);
```

Normally repeat invalidation harmless hai. Isliye key-based invalidation naturally idempotent operation ho sakti hai.

Lekin agar event processing mein additional side effects hain, toh event ID deduplication ya idempotency handling zaroori ho sakti hai.

### Example

```java
public void handle(ProductCacheInvalidationEvent event) {

    productCache.invalidate(event.productId());

    // Additional event side effects, if any,
    // must be designed to handle duplicates.
}
```

---

## 12. Cache Invalidation Ordering and Race Conditions

Sirf invalidation implement karna enough nahi hai.

Concurrent requests stale data dobara cache mein insert kar sakti hain.

### Example Race Condition

Initial state:

```text
Database Price = 50000
Cache Price = 50000
```

Two operations concurrently execute hote hain:

```text
Thread A: Cache miss
Thread A: Database se old value 50000 read karta hai

Thread B: Database update karta hai -> 55000
Thread B: Cache invalidate karta hai

Thread A: Old value 50000 cache mein insert kar deta hai
```

Final state:

```text
Database Price = 55000
Cache Price = 50000
```

Cache invalidation ho chuki thi, lekin old in-flight read ne stale value dobara populate kar di.

### Possible Mitigations

- Versioned cache entries.
- Database version checks.
- Short TTL as a fallback.
- Write/read coordination for critical data.
- Event version checks.
- Avoid caching data requiring strict real-time consistency.
- Use stronger consistency architecture where required.

**Important:** Basic `@CacheEvict` alone concurrent read/write races ko universally solve nahi karta.

---

## 13. Version-Based Cache Invalidation

Versioning ek useful technique hai.

Maan lo product ke paas version field hai:

```text
Product ID = 101
Version = 5
```

Update ke baad:

```text
Product ID = 101
Version = 6
```

Cache key version-aware banayi ja sakti hai:

```text
product:101:v5
product:101:v6
```

Ab old version aur new version ki entries logically different hain.

### Example

```java
public record ProductCacheKey(
        Long productId,
        Long version
) {}
```

```java
Cache<ProductCacheKey, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfterWrite(Duration.ofMinutes(10))
                .build();
```

Version-based approach useful hai, lekin latest version discover karne ke liye authoritative version source chahiye.

Agar version lookup khud stale cache se ho raha hai, toh problem solve nahi hogi.

---

## 14. Choosing the Right Invalidation Strategy

| Strategy | Suitable Scenario | Main Limitation |
|---|---|---|
| Manual invalidation | Single JVM | Every update path must invalidate |
| Cache-Aside + Evict | Typical CRUD application | Read-after-write race possible |
| TTL | Slowly changing data | Stale window remains |
| Cache Update | Updated value readily available | Incorrect update mapping risk |
| Event-driven invalidation | Multiple instances | Delivery and consumer management |
| Transactional Outbox | Reliable DB-to-event publication | Extra DB and publisher complexity |
| Version-based strategy | Versioned data and concurrency control | Requires authoritative version management |

### Practical Recommendation

Small Spring Boot application:

```text
PostgreSQL
    |
Spring Boot
    |
Caffeine
    |
@Cacheable + @CacheEvict + TTL
```

Multiple instances with eventual consistency:

```text
PostgreSQL
    |
Spring Boot
    |
Outbox
    |
Kafka
    |
Application Instances
    |
Local Caffeine Invalidation
```

Strict consistency requirements:

Consider whether local caching is appropriate at all. A shared authoritative data store or a stronger consistency design may be more suitable.

---

## 15. Monitoring Cache Invalidation

Production mein invalidation ka behavior observe karna important hai.

Useful metrics:

| Metric | Purpose |
|---|---|
| Cache hit count | Cache effectiveness |
| Cache miss count | Database fallback frequency |
| Eviction count | Cache capacity pressure |
| Invalidation count | Explicit invalidation activity |
| Kafka consumer lag | Event processing delay |
| Outbox pending count | Events waiting to publish |
| Event processing failures | Invalidation delivery issues |
| Stale read detection | Data consistency monitoring |

Caffeine statistics enable karne ke liye:

```java
Caffeine.newBuilder()
        .maximumSize(10_000)
        .recordStats()
        .build();
```

Caffeine statistics alone business-level invalidation metrics provide nahi karti. Explicit counters aur Kafka/Outbox metrics separately instrument karne padenge.

---

## 16. Testing Cache Invalidation

Testing mein sirf method execute hona verify karna enough nahi hai.

Humein actual cache behavior verify karna chahiye.

### Test Scenario 1 – Cache Entry Eviction

```java
@Test
void shouldEvictProductFromCache() {

    Long productId = 101L;

    Product product = new Product(
            productId,
            "Laptop",
            50000
    );

    productCache.put(productId, product);

    productCache.invalidate(productId);

    assertNull(productCache.getIfPresent(productId));
}
```

### Test Scenario 2 – Update and Reload

Expected behavior:

```text
1. First read -> Database
2. Second read -> Cache
3. Update product -> Evict cache
4. Third read -> Database
5. Third read returns updated value
```

### Test Scenario 3 – Multiple Instance Invalidation

Integration test:

```text
Application A Cache -> Product 101
Application B Cache -> Product 101

Update Product through A

Publish invalidation event

Consume event in A and B

Verify both local cache entries are invalidated
```

Is scenario ko Kafka integration test ya Testcontainers ke through verify karna useful hai.

### Test Scenario 4 – Event Failure

Verify:

- Kafka unavailable hone par outbox event retained rahe.
- Publisher retry kare.
- Duplicate event safe ho.
- Consumer failure monitoring available ho.

---

## 17. Common Production Mistakes

| Mistake | Impact | Better Approach |
|---|---|---|
| Assuming local Caffeine is shared | Other instances return stale data | Distributed invalidation |
| Relying only on TTL | Stale reads remain possible | Explicit invalidation + TTL |
| DB update then direct Kafka publish | Publish failure loses notification | Transactional Outbox |
| Same Kafka group for all instances | Events distributed, not broadcast | Independent delivery design |
| Ignoring duplicate events | Repeated side effects | Idempotent consumer |
| Assuming @CacheEvict solves races | In-flight stale reads can repopulate cache | Versioning/coordination |
| Clearing every cache on every update | Increased DB load | Targeted invalidation |
| No invalidation monitoring | Failures remain hidden | Metrics, logs and alerts |

---

## 18. Interview Questions

**Q1. What is cache invalidation?**

Removing or updating cached data when the underlying source of truth changes.

**Q2. Difference between cache expiration and invalidation?**

Expiration is policy-based, usually time/access-based. Invalidation is an explicit action triggered by an application operation or event.

**Q3. Why is cache invalidation difficult in distributed systems?**

Because multiple application instances may maintain independent local caches, and changes must reach every relevant instance reliably.

**Q4. Can Caffeine synchronize caches across multiple JVMs?**

No. Caffeine is a local in-process cache.

**Q5. Why use Kafka for cache invalidation?**

It can distribute change events to multiple independent consumers and supports durable event streaming.

**Q6. Why is a shared Kafka consumer group insufficient for broadcasting events to every application instance?**

Consumers in the same group share partitions. Each event is processed by a consumer in that group, not automatically by every consumer.

**Q7. What is the Transactional Outbox pattern?**

It stores business changes and corresponding event records in the same database transaction. A separate publisher delivers those records to the messaging system.

**Q8. Does Transactional Outbox guarantee exactly-once Kafka delivery?**

No. It provides reliable event publication through persistence and retries, but consumers should be designed to handle duplicate delivery.

**Q9. Can TTL guarantee immediate consistency?**

No. TTL only limits how long an entry can remain valid under the configured policy.

**Q10. What is a cache invalidation race condition?**

A concurrent read can load old database data and insert it into the cache after another thread has already invalidated that entry.

---

## 19. Chapter 14 – Practical Checklist

### Fundamentals

- [ ] Understand stale cache.
- [ ] Understand invalidation vs expiration.
- [ ] Implement manual invalidation.
- [ ] Implement Cache-Aside with eviction.
- [ ] Configure TTL.

### Spring Boot

- [ ] Implement `@CacheEvict`.
- [ ] Implement `@CachePut`.
- [ ] Verify update and delete invalidation.
- [ ] Verify cache reload after eviction.

### Distributed Systems

- [ ] Understand multiple local caches.
- [ ] Understand event-driven invalidation.
- [ ] Understand Kafka consumer group behavior.
- [ ] Implement independent event delivery to each cache instance.
- [ ] Understand Transactional Outbox.
- [ ] Handle duplicate events.
- [ ] Understand invalidation race conditions.
- [ ] Explore version-based invalidation.

### Production

- [ ] Monitor invalidation activity.
- [ ] Monitor Kafka consumer lag.
- [ ] Monitor outbox backlog.
- [ ] Add retry and failure handling.
- [ ] Test multi-instance invalidation.
- [ ] Document consistency guarantees.

---

## 20. Next Chapter

# Chapter 15 – Concurrency and Thread Safety in Caffeine

Next chapter mein hum cover karenge:

- Thread safety in Caffeine
- ConcurrentHashMap vs Caffeine
- Concurrent reads and writes
- Atomic loading
- Same-key concurrent requests
- Cache stampede
- Race conditions
- Mutable objects in cache
- Thread safety in Spring services
- Production concurrency scenarios
