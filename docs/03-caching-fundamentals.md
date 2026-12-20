# Chapter 03 – Caching Fundamentals

## Table of Contents

1. What Are Caching Patterns?
2. Why Do We Need Caching Patterns?
3. Cache-Aside Pattern (Lazy Loading)
4. Read-Through Cache
5. Write-Through Cache
6. Write-Behind Cache (Write-Back)
7. Write-Around Cache
8. Refresh-Ahead Cache
9. Cache-First vs Database-First Approach
10. Comparison of Caching Patterns
11. Cache Invalidation Fundamentals
12. Cache Consistency Models
13. Cache Failure Scenarios
14. Choosing the Right Caching Pattern
15. Real-World E-Commerce Example
16. Caching Patterns with Caffeine
17. Production Design Considerations
18. Key Takeaways
19. Interview Questions
20. Official References

---

## 1. What Are Caching Patterns?

Caching patterns predefined architectural approaches hain jo define karte hain ki application cache aur original data source ke beech data ko kaise manage karegi.

Ye patterns answer karte hain:

- Data cache mein kab load hoga?
- Cache miss hone par kya hoga?
- Database update hone par cache ka kya hoga?
- Data cache aur database mein kaise synchronize hoga?
- Cache failure hone par application kaise behave karegi?

Example:

Suppose humare paas ek Spring Boot application hai jo PostgreSQL se product information retrieve karti hai.

Ab hume decide karna hai:

1. Kya application pehle cache check karegi?
2. Ya cache khud database se data load karegi?
3. Database update hone par cache update hogi ya invalidate?
4. Kya database update asynchronously hoga?

In decisions ke basis par different caching patterns use hote hain.

### Common Caching Patterns

| Pattern | Primary Purpose |
|---|---|
| Cache-Aside | Application manages cache loading |
| Read-Through | Cache manages loading on cache miss |
| Write-Through | Cache and database are updated together through the cache layer |
| Write-Behind | Database update is deferred asynchronously |
| Write-Around | Writes bypass the cache |
| Refresh-Ahead | Frequently accessed data is refreshed before expiration |

---

## 2. Why Do We Need Caching Patterns?

Without a proper caching strategy, application mein multiple problems aa sakti hain.

### Problem 1: Repeated Database Queries

Same product ko multiple users access kar rahe hain.

Agar har request database tak jaati hai, toh unnecessary load increase hoga.

### Problem 2: Stale Cache Data

Database mein product price update ho gayi, lekin cache mein old price available hai.

### Problem 3: Cache Invalidation

Application ko decide karna padega ki database update hone ke baad cache entry remove karni hai ya update.

### Problem 4: Write Performance

Agar application har write ke time database aur cache dono synchronously update karti hai, toh write latency increase ho sakti hai.

### Problem 5: Data Loss

Agar application cache mein data update karke database update asynchronously karti hai aur process crash ho jata hai, toh data loss ho sakta hai.

Caching patterns in problems ko systematically handle karne mein help karte hain.

---

## 3. Cache-Aside Pattern (Lazy Loading)

Cache-Aside sabse commonly used caching patterns mein se ek hai.

Is pattern mein application khud cache ko manage karti hai.

Application pehle cache check karti hai. Agar data available nahi hai, toh database se data retrieve karke cache mein store karti hai.

### 3.1 Working Flow

1. Client request send karta hai.
2. Application cache check karti hai.
3. Cache hit hone par data return hota hai.
4. Cache miss hone par database query execute hoti hai.
5. Database se data retrieve hota hai.
6. Data cache mein store hota hai.
7. Client ko response return hota hai.

### Architecture

```mermaid
flowchart TD
    A[Client Request] --> B[Application]
    B --> C[Check Cache]
    C --> D{Cache Hit?}
    D -->|Yes| E[Return Cached Data]
    D -->|No| F[Query Database]
    F --> G[Store Data in Cache]
    G --> H[Return Data]
    E --> I[Client Response]
    H --> I
```

### 3.2 Example

Suppose client request karta hai:

```http
GET /api/products/101
```

First request:

```text
Client
  |
  v
Spring Boot
  |
  v
Caffeine Cache
  |
  v
Cache Miss
  |
  v
PostgreSQL
  |
  v
Product Retrieved
  |
  v
Store in Caffeine
  |
  v
Return Response
```

Second request:

```text
Client
  |
  v
Spring Boot
  |
  v
Caffeine Cache
  |
  v
Cache Hit
  |
  v
Return Response
```

Second request mein database query execute nahi hogi.

### 3.3 Java Implementation Using Caffeine

```java
@Service
public class ProductService {

    private final ProductRepository productRepository;

    private final Cache<Long, Product> productCache;

    public ProductService(
            ProductRepository productRepository,
            Cache<Long, Product> productCache) {

        this.productRepository = productRepository;
        this.productCache = productCache;
    }

    public Product getProduct(Long id) {

        return productCache.get(id, key ->
                productRepository.findById(key)
                        .orElseThrow(() ->
                                new RuntimeException("Product not found"))
        );
    }
}
```

Important:

`cache.get(key, mappingFunction)` missing key ke liye value compute karke cache mein populate karta hai.

Caffeine same key ke concurrent loading requests ko coordinate karta hai, taaki normal loading operation ke liye duplicate computations avoid ki ja sakein.

### 3.4 Advantages

- Simple implementation.
- Only requested data gets loaded.
- Suitable for read-heavy applications.
- Application has control over cache behavior.
- Works naturally with Caffeine.

### 3.5 Disadvantages

- First request generally cache miss hoti hai.
- Application ko cache loading logic implement karna padta hai.
- Cache invalidation application ki responsibility hai.
- Cache aur database consistency maintain karni padti hai.

### 3.6 When to Use?

- Product catalog.
- User profile metadata.
- Application configuration.
- Reference data.
- Read-heavy REST APIs.

---

## 4. Read-Through Cache

Read-Through pattern mein cache missing data ko underlying data source se load karne ki responsibility leti hai.

Application directly cache se data request karti hai.

Agar data available hai toh cache return kar deti hai.

Agar data unavailable hai toh configured loader database se data retrieve karke cache populate karta hai.

### 4.1 Working Flow

1. Application cache ko request send karti hai.
2. Cache entry check karti hai.
3. Cache hit hone par data return hota hai.
4. Cache miss hone par loader execute hota hai.
5. Loader database se data retrieve karta hai.
6. Cache data store karti hai.
7. Application ko result return hota hai.

### Architecture

```mermaid
flowchart TD
    A[Application] --> B[Read-Through Cache]
    B --> C{Cache Hit?}
    C -->|Yes| D[Return Cached Data]
    C -->|No| E[Invoke Cache Loader]
    E --> F[Database]
    F --> G[Populate Cache]
    G --> H[Return Data]
    D --> I[Application Response]
    H --> I
```

### 4.2 Caffeine Implementation

Caffeine LoadingCache ke through automatic loading provide karta hai.

```java
LoadingCache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(1000)
                .build(productId ->
                        productRepository.findById(productId)
                                .orElseThrow(() ->
                                        new RuntimeException("Product not found"))
                );
```

Usage:

```java
public Product getProduct(Long id) {
    return productCache.get(id);
}
```

Here:

- `get(id)` cache entry check karta hai.
- Entry missing hone par loader execute hota hai.
- Loaded value cache mein store hoti hai.
- Result application ko return hota hai.

**Important distinction:** Caffeine LoadingCache read-through style loading support karti hai, lekin traditional cache-aside mein bhi application loader function ke through cache population manage kar sakti hai. Dono patterns mein practical flow similar ho sakta hai; difference responsibility aur abstraction ka hai.

### 4.3 Advantages

- Application code simpler ho sakta hai.
- Loading logic centralized hoti hai.
- Missing entries automatically load hoti hain.
- Repeated loading logic avoid hoti hai.

### 4.4 Disadvantages

- Cache loader ko carefully design karna padta hai.
- Database errors loading operation ko fail kar sakte hain.
- Cache abstraction application ke database loading behavior ko hide kar sakti hai.

### 4.5 When to Use?

- Frequently accessed reference data.
- Product information.
- Application configuration.
- Data jiska loading logic predictable ho.

---

## 5. Write-Through Cache

Write-Through pattern mein write operation ke time cache aur underlying data source dono update kiye jaate hain through the caching layer.

Application cache ko write request deti hai.

Cache data source ko update karne ka mechanism execute karti hai aur successful update ke baad cache value maintain karti hai.

### 5.1 Working Flow

1. Client update request send karta hai.
2. Application cache layer ko request deti hai.
3. Cache persistence operation execute karwati hai.
4. Database update hota hai.
5. Cache updated value maintain karti hai.
6. Application response return karti hai.

### Architecture

```mermaid
flowchart TD
    A[Client Write Request] --> B[Application]
    B --> C[Write-Through Layer]
    C --> D[Update Database]
    D --> E{Database Update Successful?}
    E -->|Yes| F[Update Cache]
    E -->|No| G[Return Error]
    F --> H[Return Success]
```

### 5.2 Example

Suppose product price update karni hai.

Old value:

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 50000
}
```

New value:

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 55000
}
```

Conceptual Java implementation:

```java
public Product updateProduct(Product product) {

    Product updatedProduct = productRepository.save(product);

    productCache.put(
            updatedProduct.getId(),
            updatedProduct
    );

    return updatedProduct;
}
```

Yahan database update ke successful hone ke baad cache update ho rahi hai.

**Important:** Ye code application-managed database-first cache update hai. Strict Write-Through architecture mein cache layer khud persistence operation coordinate karti hai.

### 5.3 Advantages

- Successful write ke baad cache updated value hold kar sakti hai.
- Frequently read-after-write data ke liye useful.
- Cache consistency manage karna easier ho sakta hai.

### 5.4 Disadvantages

- Write latency increase ho sakti hai.
- Database failure handling required hai.
- Database update aur cache update atomic nahi hote.
- Concurrent updates ke liye ordering strategy required hai.

### 5.5 When to Use?

- Read-after-write workloads.
- Frequently updated product metadata.
- Systems jahan cache freshness important hai.

---

## 6. Write-Behind Cache (Write-Back)

Write-Behind pattern mein application pehle cache update karti hai aur database update asynchronously baad mein hota hai.

Is approach ka main objective write latency reduce karna aur multiple writes ko batch karna ho sakta hai.

### 6.1 Working Flow

1. Client write request send karta hai.
2. Application cache update karti hai.
3. Write operation queue mein place hota hai.
4. Background worker database update karta hai.
5. Successful processing ke baad operation complete hota hai.

### Architecture

```mermaid
flowchart TD
    A[Client Request] --> B[Application]
    B --> C[Update Cache]
    C --> D[Durable Write Queue]
    D --> E[Background Worker]
    E --> F[Database]
    F --> G[Mark Operation Complete]
```

### 6.2 Example

Suppose application mein user activity counter update ho raha hai.

```text
User Activity
      |
      v
Update Cache
      |
      v
Queue Write Operation
      |
      v
Background Worker
      |
      v
Update PostgreSQL
```

Multiple operations ko batch mein database tak bheja ja sakta hai.

### 6.3 Advantages

- Write response latency reduce ho sakti hai.
- Database writes batch ho sakti hain.
- Write-heavy workloads mein useful ho sakta hai.

### 6.4 Disadvantages

- Cache aur database temporarily inconsistent ho sakte hain.
- Process crash hone par queued data lose ho sakta hai.
- Retry and recovery mechanism required hai.
- Duplicate writes handle karni pad sakti hain.
- Write ordering important hoti hai.

### 6.5 Important Production Consideration

Caffeine ek in-memory cache hai, durable write queue nahi.

Isliye sirf Caffeine mein data store karke background database update karna reliable Write-Behind implementation nahi hai.

Production implementation mein durable messaging ya persistent queue, retry mechanism, idempotency aur recovery strategy required ho sakti hai.

### 6.6 When to Use?

- High-volume analytics.
- Aggregation workloads.
- Non-critical delayed persistence.
- Carefully designed asynchronous write pipelines.

Financial transactions aur critical business records ke liye durability guarantee ke bina Write-Behind use nahi karna chahiye.

---

## 7. Write-Around Cache

Write-Around pattern mein write operations directly database ko update karti hain.

Cache ko write operation ke time update nahi kiya jata.

Jab future mein application data read karti hai, tab cache miss hone par database se data retrieve karke cache populate hoti hai.

### 7.1 Working Flow

1. Client write request send karta hai.
2. Application directly database update karti hai.
3. Cache write operation bypass hoti hai.
4. Future read request cache check karti hai.
5. Cache miss hone par database se data retrieve hota hai.
6. Retrieved data cache mein store hota hai.

### Architecture

```mermaid
flowchart TD
    A[Client Write] --> B[Application]
    B --> C[Database]
    C --> D[Write Completed]

    E[Client Read] --> F[Application]
    F --> G[Check Cache]
    G --> H{Cache Hit?}
    H -->|Yes| I[Return Cached Data]
    H -->|No| J[Read Database]
    J --> K[Populate Cache]
    K --> L[Return Data]
```

### 7.2 Example

Suppose application mein user profile update hoti hai.

```java
public User updateUser(User user) {

    User updatedUser = userRepository.save(user);

    return updatedUser;
}
```

Yahan cache update nahi ho rahi.

Future read ke time cache loading logic execute hogi.

However, agar old value already cache mein present thi, toh update ke baad stale data return ho sakta hai.

Isliye Write-Around ke saath existing cache entry invalidate karna important hai.

```java
public User updateUser(User user) {

    User updatedUser = userRepository.save(user);

    userCache.invalidate(updatedUser.getId());

    return updatedUser;
}
```

### 7.3 Advantages

- Unnecessary cache population avoid hoti hai.
- Write operations cache overhead se independent ho sakti hain.
- Write-heavy, read-rarely data ke liye useful.

### 7.4 Disadvantages

- Existing cache entries invalidate karni padti hain.
- Next read request cache miss hogi.
- Frequently read-after-write data ke liye less efficient ho sakta hai.

### 7.5 When to Use?

- Write-heavy systems.
- Data jo rarely read hota hai.
- Bulk imports.
- Data jiske write ke baad immediate repeated reads expected nahi hain.

---

## 8. Refresh-Ahead Cache

Refresh-Ahead pattern mein frequently accessed cache entries ko expiration se pehle refresh karne ka mechanism hota hai.

Iska objective cache expiration ke baad aane wale cache misses aur loading latency ko reduce karna hai.

### 8.1 Working Flow

1. Data cache mein load hota hai.
2. Data kuch time tak serve hota hai.
3. Configured refresh threshold reach hota hai.
4. Cache loader new data load karne ka attempt karta hai.
5. Successful refresh ke baad new value available hoti hai.
6. Refresh ke dauran old value serve ki ja sakti hai.

### Architecture

```mermaid
flowchart TD
    A[Data Loaded into Cache] --> B[Serve Cached Data]
    B --> C{Refresh Threshold Reached?}
    C -->|No| B
    C -->|Yes| D[Trigger Refresh]
    D --> E[Load Updated Data]
    E --> F{Load Successful?}
    F -->|Yes| G[Replace Cached Value]
    F -->|No| H[Keep Existing Value]
    G --> B
    H --> B
```

### 8.2 Caffeine Implementation

Caffeine `refreshAfterWrite()` provide karta hai.

```java
LoadingCache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(1000)
                .refreshAfterWrite(Duration.ofMinutes(5))
                .build(productId ->
                        productRepository.findById(productId)
                                .orElseThrow(() ->
                                        new RuntimeException("Product not found"))
                );
```

Important behavior:

- `refreshAfterWrite()` refresh eligibility configure karta hai.
- Refresh automatically timer-based background job ki tarah execute nahi hota.
- Eligible entry access hone par refresh trigger ho sakta hai.
- Refresh ke dauran old value serve ki ja sakti hai.
- Refresh fail hone par existing value available reh sakti hai, subject to its expiration and other cache policies.

### 8.3 Advantages

- Frequently accessed entries proactively refresh ho sakti hain.
- Refresh ke dauran old value serve ho sakti hai.
- Some workloads mein read latency improve ho sakti hai.

### 8.4 Disadvantages

- Refresh ke liye loading cost required hai.
- Frequently accessed entries hi refresh trigger karengi.
- Infrequently accessed entries refresh nahi hongi.
- Stale data temporarily serve ho sakta hai.

### 8.5 When to Use?

- Product catalog.
- Reference data.
- Frequently accessed configuration.
- Data jahan small freshness delay acceptable ho.

---

## 9. Cache-First vs Database-First Approach

Ye dono terms cache aur database interaction ko samajhne ke liye useful hain.

### Cache-First

Application pehle cache check karti hai.

```text
Request
   |
   v
Cache
   |
   |-- Hit --> Return
   |
   |-- Miss --> Database
                   |
                   v
               Populate Cache
```

Common example: Cache-Aside.

### Database-First

Application write operation ke liye pehle database update karti hai aur uske baad cache update ya invalidate karti hai.

```text
Update Request
      |
      v
   Database
      |
      v
 Cache Update/Invalidate
      |
      v
 Return Response
```

Common example: Application-managed write-through-style update or cache invalidation.

**Important:** Cache-First aur Database-First generic design descriptions hain. Ye formal replacements nahi hain for Cache-Aside, Read-Through, or Write-Through definitions.

---

## 10. Comparison of Caching Patterns

| Pattern | Read Behavior | Write Behavior | Main Advantage |
|---|---|---|---|
| Cache-Aside | Application checks cache | Application manages cache | Simple and flexible |
| Read-Through | Cache loads missing data | Separate write strategy | Centralized loading |
| Write-Through | Cache serves reads | Cache coordinates database write | Fresh cache after successful writes |
| Write-Behind | Cache serves reads | Database write deferred | Potentially lower write latency |
| Write-Around | Cache serves reads | Write bypasses cache | Avoids unnecessary cache writes |
| Refresh-Ahead | Cache serves existing data | Automatic-on-access refresh mechanism | Reduced expiration-related misses |

### Quick Decision Table

| Requirement | Suitable Pattern |
|---|---|
| Simple read-heavy API | Cache-Aside |
| Centralized automatic loading | Read-Through |
| Read-after-write freshness | Write-Through |
| High-volume asynchronous writes | Write-Behind |
| Write-heavy, rarely-read data | Write-Around |
| Frequently accessed data needing refresh | Refresh-Ahead |

---

## 11. Cache Invalidation Fundamentals

Cache invalidation ka matlab cache mein stored data ko remove ya update karna hai jab data outdated ya invalid ho jata hai.

Ye caching ka most important engineering challenge hai.

### Example

Database:

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 50000
}
```

Cache:

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 50000
}
```

Ab database mein price 55000 ho gayi.

Lekin cache mein 50000 available hai.

Ab application stale data return karegi.

### Solution 1: Cache Invalidation

```java
productRepository.save(updatedProduct);

productCache.invalidate(updatedProduct.getId());
```

Next request database se latest value load karegi.

### Solution 2: Cache Update

```java
Product updated = productRepository.save(product);

productCache.put(updated.getId(), updated);
```

Ab cache mein updated value available hai.

### Solution 3: TTL-Based Expiration

```java
Caffeine.newBuilder()
        .expireAfterWrite(Duration.ofMinutes(10))
        .build();
```

Entries configured write-based expiration duration ke baad expire ho sakti hain.

TTL stale data ki maximum duration ko limit karne mein help karta hai, lekin strict consistency guarantee nahi deta.

### Solution 4: Event-Based Invalidation

Distributed application mein Kafka ke through cache invalidation event publish kiya ja sakta hai.

```text
Product Service
      |
      v
Update Database
      |
      v
Publish ProductUpdated Event
      |
      v
Kafka Topic
      |
      v
Other Application Instances
      |
      v
Invalidate Local Caffeine Cache
```

Is approach ko distributed systems chapter mein detail mein cover karenge.

---

## 12. Cache Consistency Models

Cache consistency define karti hai ki application cache aur original data source ke beech freshness kaise maintain karegi.

### 12.1 Strong Consistency

Read operations ko latest committed data observe karna chahiye according to the system's consistency guarantees.

Simple local cache aur database ke combination mein strong consistency maintain karna difficult ho sakta hai.

### 12.2 Eventual Consistency

Data update hone ke baad different cache instances immediately synchronize nahi hoti.

Lekin successful synchronization ke baad eventually same data available ho jata hai.

Example:

```text
Time 1:
Database = 55000
App 1 Cache = 50000
App 2 Cache = 50000

Time 2:
App 1 Cache = 55000
App 2 Cache = 50000

Time 3:
App 1 Cache = 55000
App 2 Cache = 55000
```

Ye eventual consistency ka simplified example hai.

### 12.3 Time-Based Consistency

Application decide karti hai ki cached data kitne time tak acceptable hai.

Example:

Product information maximum 5 minutes stale ho sakti hai.

TTL policies is requirement ko implement karne mein help kar sakti hain.

---

## 13. Cache Failure Scenarios

Production systems mein cache failures ko handle karna zaroori hai.

### Scenario 1: Cache Miss

Requested entry available nahi hai.

Solution:

- Database se data load karo.
- Cache populate karo.
- Response return karo.

### Scenario 2: Cache Loader Failure

Database unavailable hai aur loader data retrieve nahi kar pa raha.

Possible handling:

- Proper exception handling.
- Retry with limits.
- Timeout.
- Circuit breaker where appropriate.
- Existing usable data serve karna, if business rules allow.

### Scenario 3: Cache Invalidation Failure

Database successfully update ho gayi, lekin cache invalidation fail ho gayi.

Possible handling:

- Retry invalidation.
- Durable event publication.
- TTL as a fallback.
- Monitoring and alerting.

### Scenario 4: Cache Stampede

Ek popular key expire ho gayi aur bahut saari requests simultaneously database hit karne lagi.

Possible handling:

- Same-key request coalescing.
- Controlled refresh.
- TTL jitter.
- Request throttling.
- Suitable cache loading mechanisms.

### Scenario 5: Application Restart

Caffeine local in-memory cache restart par lose ho jati hai.

Solution:

- Cache ko required data lazily reload karne do.
- Important workloads ke liye controlled warm-up implement karo.
- Startup par excessive database loading avoid karo.

---

## 14. Choosing the Right Caching Pattern

Pattern select karne se pehle ye questions consider karo:

1. Application read-heavy hai ya write-heavy?
2. Data kitni frequently change hoti hai?
3. Cache miss ki cost kitni hai?
4. Stale data kitni der acceptable hai?
5. Cache invalidation ka mechanism kya hoga?
6. Application single instance hai ya multiple instances?
7. Database update synchronous required hai ya asynchronous?
8. Cache failure hone par application ka expected behavior kya hai?

### Recommended Starting Point

| Application Scenario | Recommended Approach |
|---|---|
| Product catalog | Cache-Aside |
| Reference information | Read-Through |
| Frequently updated metadata | Database update + cache invalidation |
| Frequently read data requiring refresh | Refresh-Ahead |
| High-volume non-critical asynchronous updates | Carefully designed Write-Behind |
| Bulk imports | Write-Around + invalidation |

There is no universally best caching pattern. Selection depends on workload, freshness requirements, and failure guarantees.

---

## 15. Real-World E-Commerce Example

Suppose hum ek e-commerce application develop kar rahe hain.

Technology stack:

- Java 21
- Spring Boot
- PostgreSQL
- Caffeine
- Kafka

### Product Read Flow

```text
Client
  |
  v
Product API
  |
  v
Product Service
  |
  v
Caffeine Cache
  |
  |-- Hit --> Return Product
  |
  |-- Miss
         |
         v
     PostgreSQL
         |
         v
     Populate Cache
         |
         v
     Return Product
```

### Product Update Flow

```text
Client
  |
  v
Product Update API
  |
  v
Product Service
  |
  v
Update PostgreSQL
  |
  v
Invalidate Local Cache
  |
  v
Publish ProductUpdated Event
  |
  v
Kafka
  |
  v
Other Application Instances
  |
  v
Invalidate Their Local Cache
```

### Important Production Consideration

Database update aur Kafka event publication ke beech failure ho sakta hai.

Example:

- Database update successful.
- Kafka publish failed.
- Other instances old cache serve kar sakti hain.

Is problem ko reliably handle karne ke liye Transactional Outbox Pattern use kiya ja sakta hai.

Outbox pattern aur Kafka-based invalidation ko distributed caching chapter mein detail se cover karenge.

---

## 16. Caching Patterns with Caffeine

Caffeine in patterns ko implement karne ke liye useful APIs provide karta hai.

| Caching Pattern | Caffeine API / Mechanism |
|---|---|
| Cache-Aside | `Cache.get(key, mappingFunction)` |
| Read-Through | `LoadingCache.get(key)` |
| Write-Through | Application-managed persistence + `put()` |
| Write-Behind | External durable queue + background worker |
| Write-Around | Direct database write + `invalidate()` |
| Refresh-Ahead | `refreshAfterWrite()` |

Important:

Caffeine ek caching library hai, complete distributed cache management system nahi.

Isliye Write-Behind, distributed invalidation, durable messaging aur database synchronization jaise features ke liye additional application logic aur infrastructure required ho sakte hain.

---

## 17. Production Design Considerations

Production caching architecture design karte waqt following points consider karne chahiye.

### 17.1 Cache Size

Unlimited cache avoid karo.

```java
Caffeine.newBuilder()
        .maximumSize(10_000)
        .build();
```

### 17.2 Expiration

Data freshness requirements ke according expiration configure karo.

```java
Caffeine.newBuilder()
        .expireAfterWrite(Duration.ofMinutes(10))
        .build();
```

### 17.3 Loading Strategy

Decide karo ki cache miss par data kaise load hoga.

- Manual loading.
- LoadingCache.
- AsyncLoadingCache.

### 17.4 Invalidation

Database update ke baad cache invalidation reliable honi chahiye.

### 17.5 Monitoring

Important metrics:

- Cache hits.
- Cache misses.
- Hit rate.
- Eviction count.
- Load success count.
- Load failure count.
- Load duration.
- Cache size.

### 17.6 Failure Handling

Cache failures aur database failures ko independently handle karna chahiye.

### 17.7 Data Ownership

Database ko primary source of truth maintain karo. Cache ko derived, temporary data store ke roop mein treat karo.

---

## 18. Key Takeaways

1. Caching patterns define how an application interacts with cache and database.
2. Cache-Aside is a commonly used application-managed pattern.
3. Read-Through moves missing-data loading responsibility into the cache layer.
4. Write-Through coordinates database and cache updates.
5. Write-Behind defers database writes and requires durability mechanisms.
6. Write-Around bypasses cache during writes.
7. Refresh-Ahead refreshes eligible entries before expiration.
8. Cache invalidation is essential for data freshness.
9. TTL alone does not guarantee strong consistency.
10. Caffeine supports several loading and refresh mechanisms.
11. Distributed invalidation requires additional infrastructure.
12. Caching patterns should be selected according to workload and consistency requirements.

---

## 19. Interview Questions

### Q1. What is Cache-Aside?

Cache-Aside is a caching pattern in which the application checks the cache first and loads data from the database on a cache miss.

### Q2. What is Read-Through Cache?

Read-Through is a pattern where the cache automatically loads missing data from the underlying data source using a configured loader.

### Q3. Difference between Cache-Aside and Read-Through?

In Cache-Aside, application code manages cache lookup and population. In Read-Through, the cache abstraction manages loading on a miss.

### Q4. What is Write-Through Cache?

Write-Through coordinates writes to the underlying database and cache through the caching layer.

### Q5. What is Write-Behind Cache?

Write-Behind updates the cache first and defers database persistence asynchronously.

### Q6. What is Write-Around Cache?

Write-Around bypasses cache during write operations. Data is loaded into cache during future reads.

### Q7. What is Refresh-Ahead?

Refresh-Ahead refreshes eligible cache entries before their expiration to reduce expiration-related cache misses.

### Q8. What is Cache Invalidation?

Cache invalidation is the process of removing or updating cache entries when the underlying data changes.

### Q9. Why is Cache Invalidation difficult?

Because database updates and cache updates are generally separate operations and can fail independently.

### Q10. Can Caffeine implement Write-Behind directly?

Caffeine does not provide a durable Write-Behind persistence system. An external queue or other reliable persistence mechanism is needed.

### Q11. What is Eventual Consistency?

Eventual consistency means that different data replicas may temporarily contain different values but are expected to converge after successful synchronization.

### Q12. Which caching pattern is best for read-heavy applications?

Cache-Aside is a common starting choice because it is simple and loads only requested data. Read-Through can also be suitable.

### Q13. What happens if cache invalidation fails?

Stale data may continue to be served until the entry is updated, invalidated, or expires. Reliable retry and invalidation mechanisms are important.

### Q14. How can Kafka help with cache invalidation?

A service can publish data-change events to Kafka, allowing other application instances to invalidate their local cache entries.

### Q15. What is Transactional Outbox?

Transactional Outbox is a pattern in which business data and an event record are saved in the same database transaction. A separate publisher later sends the event to a message broker.

---

## 20. Official References

- [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
- [Caffeine Wiki](https://github.com/ben-manes/caffeine/wiki)
- [Caffeine JavaDoc](https://javadoc.io/doc/com.github.ben-manes.caffeine/caffeine/latest/index.html)
- [Spring Cache Documentation](https://docs.spring.io/spring-framework/reference/integration/cache.html)
- [Redis Documentation](https://redis.io/docs/latest/)

---

## Next Chapter

# Chapter 04 – Caffeine Internal Architecture

Upcoming topics:

1. Caffeine internal architecture.
2. How Caffeine stores entries.
3. Concurrent data structures.
4. Window TinyLFU algorithm.
5. LRU vs LFU vs TinyLFU.
6. Admission and eviction mechanisms.
7. Frequency sketch.
8. Window, Probation and Protected segments.
9. Cache maintenance operations.
10. Concurrency and performance optimizations.
11. Internal cache lifecycle.
12. Architecture diagrams and practical examples.
