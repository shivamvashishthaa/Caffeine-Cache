# Caching

## 1. Caching kya hoti hai?

Caching ek technique hai jisme frequently accessed data ko ek faster storage layer mein temporarily store kiya jata hai, taaki har request par original data source ko access na karna pade.

### Example

MiniShop mein ek API hai:

```http
GET /api/v1/products/101
```

Is API ko PostgreSQL se product fetch karna padta hai.

### Without Caching

Har request par application PostgreSQL se data fetch karti hai.

```text
Client
   |
   v
Spring Boot Application
   |
   v
PostgreSQL Database
```

Agar 1,000 users same product access karte hain, toh potentially 1,000 database queries execute hongi.

### With Caching

Application frequently accessed data Redis mein store karti hai.

```text
Client
   |
   v
Spring Boot Application
   |
   v
Redis Cache
   |
   |-- Cache HIT  --> Return cached data
   |
   |-- Cache MISS --> PostgreSQL Database
                         |
                         v
                    Fetch product
                         |
                         v
                    Store in Redis
```

Agar same product 1,000 baar access hota hai, toh ideal scenario mein:

- First request: Cache MISS → PostgreSQL query.
- Next 999 requests: Cache HIT → Redis se response.

Isse database queries ka load significantly reduce ho sakta hai.

---

## 2. Caching ki zarurat kyun padti hai?

Suppose MiniShop mein:

- 10,000 products hain.
- Ek popular product ko 5,000 users frequently access kar rahe hain.
- Product details frequently change nahi hoti.

Har request par PostgreSQL se same data fetch karna unnecessary database workload create kar sakta hai.

### Benefits of Caching

| Benefit | Explanation |
|---|---|
| Lower Latency | Faster storage se data milta hai |
| Reduced DB Load | Repeated database queries reduce hoti hain |
| Higher Throughput | Application more requests handle kar sakti hai |
| Better Scalability | Database resources efficiently use hote hain |
| Cost Efficiency | Database infrastructure par pressure kam ho sakta hai |

**Important:** Caching automatically throughput improve nahi karti. Cache latency, serialization, network overhead aur hit ratio bhi matter karte hain.

---

## 3. Cache HIT aur Cache MISS

### Cache HIT

Requested data cache mein available hai.

Example:

```text
Application
     |
     v
Redis Cache
     |
     v
Product Found
     |
     v
Return Response
```

### Cache MISS

Requested data cache mein available nahi hai.

Example:

```text
Application
     |
     v
Redis Cache
     |
     v
Product Not Found
     |
     v
PostgreSQL Database
     |
     v
Fetch Product
     |
     v
Store in Redis
     |
     v
Return Response
```

## 4. Caffeine vs Redis – Caching Architecture in Spring Boot

## 1. Introduction

Caffeine and Redis are two popular caching solutions supported by Spring Boot.

Both improve application performance by reducing repeated database queries and expensive operations. However, their architecture, storage location, scalability, and operational complexity are different.

### Important Distinction

- **Caffeine:** Java application ke andar memory-based cache (Local/In-process cache).
- **Redis:** Application ke bahar independently running cache server (Distributed cache).

Dono caching solve karte hain, lekin architecture aur trade-offs alag hain.

---

## 2. Caffeine vs Redis

### 2.1 Caffeine – Local Cache

Caffeine is a high-performance Java caching library.

**Key Characteristics:**

- Cache application JVM memory mein store hota hai.
- Network communication ki zarurat nahi hoti.
- Cache access extremely fast hota hai.
- Har application instance ka separate cache hota hai.
- Application restart hone par cache data lost ho jata hai.
- TTL, maximum size aur eviction policies support karta hai.

**Best Starting Point:** Single application instance aur local caching use cases.

### 2.2 Redis – Distributed Cache

Redis is an independently running in-memory data store.

**Key Characteristics:**

- Application se independently run karta hai.
- Multiple application instances same Redis cache share kar sakti hain.
- Network communication required hota hai.
- Application restart hone par Redis data survive kar sakta hai.
- Persistence aur replication configure ki ja sakti hai.
- Distributed caching use cases ke liye useful hai.

**Best Use Case:** Multiple application instances ke beech shared cache maintain karna.

---

## 3. Architecture Difference

### 3.1 Caffeine – Local Cache Architecture

```text
       Spring Boot Application
                 |
        +--------+--------+
        |                 |
   Instance 1        Instance 2
        |                 |
   Caffeine Cache    Caffeine Cache
        |                 |
    Local JVM          Local JVM
```

**Explanation:**

- Instance 1 ka apna Caffeine cache hai.
- Instance 2 ka apna Caffeine cache hai.
- Dono instances ki cache independent hoti hai.
- Ek instance mein cache update hone par doosre instance ko automatically update nahi milta.

### 3.2 Redis – Shared Cache Architecture

```text
       Spring Boot Application
                 |
        +--------+--------+
        |                 |
   Instance 1        Instance 2
        |                 |
        +--------+--------+
                 |
            Redis Server
                 |
           Shared Cache
```

**Explanation:**

- Instance 1 aur Instance 2 same Redis server use karte hain.
- Dono instances shared cache data access kar sakti hain.
- Cache data centrally maintained hota hai.
- Cache synchronization ka challenge local Caffeine ke comparison mein kam ho jata hai.

---

## 4. Caffeine vs Redis – Feature Comparison

| Feature | Caffeine | Redis |
|---|---|---|
| Cache Location | JVM Memory | Separate Server |
| Network Call | No | Yes |
| Shared Across Instances | No | Yes |
| Application Restart | Cache Lost | Depends on Redis persistence |
| Latency | Very Low | Low, network involved |
| Operational Complexity | Low | Higher |
| Storage | Application Heap | Redis Memory |
| TTL Support | Yes | Yes |
| Eviction Policies | Yes | Yes |
| Distributed Caching | No (by itself) | Yes |
| Best Use Case | Local Cache | Shared Cache |

---

## 5. Implementation Strategy

**Modular Monolith Architecture**.

Therefore, hum caching ko step-by-step implement karenge.

### Phase 1 – Caffeine Implementation

1. Caffeine dependency integrate karenge.
2. Spring Boot mein caching enable karenge.
3. Product API par caching implement karenge.
4. Cache HIT/MISS observe karenge.
5. TTL (Time To Live) configure karenge.
6. Maximum cache size configure karenge.
7. Eviction policies samjhenge.
8. Cache invalidation implement karenge.

### Phase 2 – Multiple Instance Scenario

1. Application ke multiple instances run karenge.
2. Har instance ka independent Caffeine cache observe karenge.
3. Ek instance mein product update karenge.
4. Doosre instance mein stale data observe karenge.
5. Local cache consistency problem understand karenge.
---

## 6. Important Concepts to Understand

| Concept | Meaning |
|---|---|
| Cache HIT | Requested data cache mein available hai |
| Cache MISS | Requested data cache mein available nahi hai |
| TTL | Cache entry kitni der valid rahegi |
| Eviction | Cache se entries remove karna |
| Maximum Size | Cache mein maximum entries limit |
| Cache Invalidation | Stale cache data remove/update karna |
| Cache Consistency | Cache aur database data consistent rakhna |
| Distributed Cache | Multiple application instances ke beech shared cache |

---

## 7. Important Architectural Considerations

### Caffeine

**Advantages:**
- Extremely fast access.
- No network dependency.
- Easy integration.
- Lower operational complexity.

**Limitations:**
- Each instance maintains its own cache.
- Cache consistency across instances is difficult.
- Application restart causes cache loss.

### Redis

**Advantages:**
- Shared cache across application instances.
- Centralized cache management.
- Persistence options.
- Useful for distributed applications.

**Limitations:**
- Network latency.
- Additional infrastructure.
- Redis availability becomes an additional dependency.
- Requires monitoring and operational management.

---

## 8. Final Recommendation

For MiniShop, we will follow this learning sequence:

```text
Caffeine
   |
   v
Local Caching
   |
   v
Cache HIT / MISS
   |
   v
TTL and Eviction
   |
   v
Cache Invalidation
   |
   v
Multiple Application Instances
   |
   v
Local Cache Consistency Problem
   |
   v
Redis Integration
   |
   v
Distributed Caching
   |
   v
Performance Comparison
```

**Why this approach?**

Instead of directly introducing Redis, we will first understand local caching and its limitations.

After experiencing the cache consistency problem with multiple instances, Redis ka actual purpose aur benefits practically clear ho jayenge.

---

## 9. Official Documentation

- [Spring Boot – Caching](https://docs.spring.io/spring-boot/reference/io/caching.html)
- [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
- [Redis Official Documentation](https://redis.io/docs/latest/)

---
## Cache Strategies
Ab hum 4 important strategies samjhenge:
1. Cache-Aside (Lazy Loading)
2. Read-Through
3. Write-Through
4. Write-Behind (Write-Back)

# 8. Cache-Aside Pattern (Lazy Loading)

**Concept:** 5 – Caching  
**Pattern:** Cache-Aside / Lazy Loading  
**Project:** MiniShop  
**Stack:** Java 21, Spring Boot, PostgreSQL, Redis / Caffeine

---

## 8.1 Cache-Aside Pattern kya hai?

Cache-Aside ek caching strategy hai jisme application khud decide karti hai:

- Cache kab read karna hai.
- Database kab hit karna hai.
- Cache mein data kab store karna hai.
- Cache entry kab invalidate karni hai.

Redis ya Caffeine automatically decide nahi karte ki PostgreSQL se data kab fetch karna hai. Ye responsibility application ki hoti hai.

### Basic Flow

```text
Client
   |
   v
Spring Boot Application
   |
   v
Cache Lookup
   |
   |-- Cache HIT --> Return cached data
   |
   |-- Cache MISS
           |
           v
      PostgreSQL
           |
           v
      Fetch Product
           |
           v
      Store in Cache
           |
           v
      Return Response
```

---

## 8.2 First Request – Cache MISS

**Scenario:**

- Product ID: 101
- PostgreSQL mein product available hai.
- Cache initially empty hai.

API:

```http
GET /api/v1/products/101
```

### Execution Flow

1. Client GET API call karta hai.
2. Application cache mein Product 101 search karti hai.
3. Product cache mein nahi milta.
4. Cache MISS hota hai.
5. Application PostgreSQL se product fetch karti hai.
6. Application fetched product ko cache mein store karti hai.
7. Client ko response return hota hai.

```text
Client
   |
   v
Application
   |
   v
Cache Lookup
   |
   v
Cache MISS
   |
   v
PostgreSQL
   |
   v
Product 101 (Price: 500)
   |
   v
Store in Cache
   |
   v
Return Response
```

---

## 8.3 Second Request – Cache HIT

Ab same API dobara call hoti hai.

### Execution Flow

1. Client same GET API call karta hai.
2. Application cache mein Product 101 search karti hai.
3. Product cache mein available milta hai.
4. Cache HIT hota hai.
5. Application directly cached product return karti hai.

```text
Client
   |
   v
Application
   |
   v
Cache Lookup
   |
   v
Cache HIT
   |
   v
Product 101 (Price: 500)
   |
   v
Return Response
```

**Important:** Cache HIT hone par PostgreSQL ko call karne ki zarurat nahi padti.

---

## 8.4 Java mein Cache-Aside ka Conceptual Implementation

```java
public Product getProduct(Long productId) {

    // Step 1: Cache se product find karo
    Product cachedProduct = cache.get(productId);

    // Step 2: Cache HIT
    if (cachedProduct != null) {
        return cachedProduct;
    }

    // Step 3: Cache MISS - Database se fetch karo
    Product product = productRepository.findById(productId)
            .orElseThrow();

    // Step 4: Product ko cache mein store karo
    cache.put(productId, product);

    // Step 5: Client ko response do
    return product;
}
```

**Note:** Ye conceptual implementation hai. Actual implementation mein Caffeine ya Redis use ho sakta hai.

---

## 8.5 Cache-Aside mein Data Update kaise hota hai?

**Scenario:**

Product 101 ka price ₹500 se ₹600 update karna hai.

### Recommended Basic Flow

1. PostgreSQL mein product update karo.
2. Successful database update ke baad cache entry invalidate/delete karo.
3. Next GET request par Cache MISS hoga.
4. Application PostgreSQL se updated product fetch karegi.
5. Updated product cache mein store hoga.

```text
UPDATE REQUEST
      |
      v
PostgreSQL: Price = 600
      |
      v
Delete Cache Entry
      |
      v
GET REQUEST
      |
      v
Cache MISS
      |
      v
PostgreSQL: Price = 600
      |
      v
Store Updated Product in Cache
```

Is process ko **Cache Invalidation** kehte hain.

Detailed cache invalidation Concept 6 mein cover hoga.

---

## 8.6 Cache-Aside ke Advantages aur Disadvantages

| Advantages | Disadvantages |
|---|---|
| Simple implementation | Cache MISS par DB hit |
| Sirf accessed data cache hota hai | Stale data ka risk |
| Cache unavailable ho toh DB fallback possible | Cache invalidation manage karna padta hai |
| Caffeine aur Redis dono ke saath possible | First request comparatively slow |

### Production Concern – Cache Stampede

Suppose ek popular product cache mein available nahi hai aur same time par 1,000 requests aa jaati hain.

Potentially sabhi requests PostgreSQL ko hit kar sakti hain.

Is situation ko **Cache Stampede** kehte hain.

Iska detailed explanation Concept 7 mein cover hoga.

---

## 8.7 Redis vs Caffeine – Cache-Aside

Cache-Aside pattern dono ke saath implement kiya ja sakta hai.

| Property | Caffeine | Redis |
|---|---|---|
| Cache Location | Application JVM | Separate Cache Server |
| Storage | Local Memory | Redis Server Memory |
| Network Call | No separate cache network call | Yes |
| Multiple Instances | Independent caches | Shared cache possible |
| Cache-Aside Support | Yes | Yes |

**Important:** Redis shared cache hone ke bawajood cache invalidation automatically solve nahi karta. Application ko invalidation strategy implement karni hoti hai.

---

## 8.8 Interview Checkpoint

**Scenario:**

- Product 101 PostgreSQL mein available hai.
- Redis initially empty hai.
- User Product 101 ki GET API call karta hai.
- Application PostgreSQL se product fetch karke Redis mein store kar deti hai.
- Ab PostgreSQL temporarily unavailable ho jata hai.

**Question:**

Kya same Product 101 ki next GET request successful ho sakti hai?

Agar haan, toh:
- Data kahan se milega?
- Application PostgreSQL ko hit kyun nahi karegi?

---

## 8.9 Progress Tracker

- [x] Caching fundamentals
- [x] Cache HIT vs Cache MISS
- [x] Redis vs PostgreSQL
- [x] Caffeine vs Redis fundamentals
- [x] Cache-Aside Pattern
- [x] First request – Cache MISS
- [x] Second request – Cache HIT
- [x] Basic cache invalidation flow
- [ ] Cache-Aside interview checkpoint
- [ ] Read-Through
- [ ] Write-Through
- [ ] Write-Behind
- [ ] Spring Boot implementation
- [ ] Failure scenarios
- [ ] Production troubleshooting
- [ ] Final interview evaluation

**Current Status:** Concept 5 – In Progress


# 9. Read-Through Cache Pattern

**Concept:** 5 – Caching  
**Pattern:** Read-Through Cache  
**Project:** MiniShop  
**Stack:** Java 21, Spring Boot, PostgreSQL, Redis / Caffeine

---

## 9.1 Read-Through Cache kya hai?

Read-Through ek caching strategy hai jisme application directly cache se data request karti hai.

Agar requested data cache mein available nahi hai, toh cache configured loader ke through database se data fetch karwati hai.

Is pattern mein database se data load karne ki responsibility cache loading mechanism handle karta hai.

**Important:** Redis automatically PostgreSQL se data fetch nahi karta. Iske liye cache integration mein loader mechanism implement/configure karna padta hai.

---

## 9.2 Read-Through Architecture

```text
Client
   |
   v
Spring Boot Application
   |
   v
Read-Through Cache
   |
   |-- Cache HIT
   |      |
   |      v
   |   Return Cached Data
   |
   |-- Cache MISS
          |
          v
      Cache Loader
          |
          v
      PostgreSQL
          |
          v
      Fetch Product
          |
          v
      Store in Cache
          |
          v
      Return Product
```

---

## 9.3 First Request – Cache MISS

**Scenario:**

- Product ID: 101
- PostgreSQL mein Product 101 available hai.
- Cache initially empty hai.

API:

```http
GET /api/v1/products/101
```

### Execution Flow

1. Client GET API call karta hai.
2. Application cache se Product 101 request karti hai.
3. Cache mein product available nahi milta.
4. Cache MISS hota hai.
5. Configured loader PostgreSQL se product fetch karta hai.
6. Loader fetched product ko cache mein store karta hai.
7. Product application ko return hota hai.
8. Application client ko response deti hai.

Example:

```text
Client
   |
   v
Application
   |
   v
Read-Through Cache
   |
   v
Cache MISS
   |
   v
Cache Loader
   |
   v
PostgreSQL
   |
   v
Product 101 (Price: 500)
   |
   v
Store in Cache
   |
   v
Return Product
```

---

## 9.4 Second Request – Cache HIT

Ab same API dobara call hoti hai.

### Execution Flow

1. Application cache se Product 101 request karti hai.
2. Product cache mein available milta hai.
3. Cache HIT hota hai.
4. Cached product directly application ko return hota hai.
5. PostgreSQL query execute nahi hoti.

```text
Client
   |
   v
Application
   |
   v
Read-Through Cache
   |
   v
Cache HIT
   |
   v
Product 101 (Price: 500)
   |
   v
Return Response
```

---

## 9.5 Read-Through mein Data Update ka Problem

**Scenario:**

Initially PostgreSQL mein Product 101 ka price ₹500 hai.

First request par:

- Cache MISS hota hai.
- Loader PostgreSQL se ₹500 fetch karta hai.
- Cache mein ₹500 store ho jata hai.

Ab PostgreSQL mein price ₹600 update kar diya.

Lekin cache entry invalidate nahi hui aur TTL bhi expire nahi hua.

### Next GET Request

Application cache se product request karegi.

Cache mein ₹500 available hai, isliye:

- Cache HIT hoga.
- PostgreSQL hit nahi hoga.
- User ko old price ₹500 milega.

**Important:** Read-Through automatically database updates detect nahi karta. Cache invalidation ya refresh strategy alag se implement karni padti hai.

---

## 9.6 Read-Through vs Cache-Aside

| Property | Cache-Aside | Read-Through |
|---|---|---|
| Cache lookup | Application | Application cache ko request karti hai |
| Cache MISS handling | Application | Configured cache loader |
| Database fetch | Application | Loader |
| Cache population | Application | Cache loading mechanism |
| Complexity | Relatively simple | Loader integration required |

### Main Difference

**Cache-Aside:**

Application khud database se data fetch karke cache mein store karti hai.

**Read-Through:**

Application cache ko request karti hai aur configured loader cache miss par database se data load karta hai.

---

## 9.7 Java Implementation Concept

Caffeine ka `LoadingCache` Read-Through behavior implement karne ka ek example hai.

```java
// LoadingCache cache miss par loader ko invoke karta hai.
LoadingCache<Long, Product> productCache =
        Caffeine.newBuilder()

                // Cached entries ki maximum count
                .maximumSize(1000)

                // Entry 10 minutes baad expire hogi
                .expireAfterWrite(Duration.ofMinutes(10))

                // Cache miss par database se product load karo
                .build(productId ->
                        productRepository.findById(productId)
                                .orElseThrow()
                );
```

Usage:

```java
// Cache HIT par cached product milega.
// Cache MISS par configured loader database hit karega.
Product product = productCache.get(101L);
```

**Note:** Ye Caffeine ka local in-process Read-Through example hai. Redis ke liye separate loader integration implement karna hoga.

---

## 9.8 Advantages and Disadvantages

| Advantages | Disadvantages |
|---|---|
| Application code simpler ho sakta hai | Loader configure karna padta hai |
| Cache MISS automatically load mechanism handle karta hai | Stale data ka risk |
| Repeated requests cache se serve hoti hain | Cache invalidation still required |
| Lazy loading support karta hai | First request par DB latency |

---

## 9.9 Interview Checkpoint

**Scenario:**

- Product 101 PostgreSQL mein ₹500 ka hai.
- Read-Through cache initially empty hai.
- First request par loader PostgreSQL se ₹500 fetch karke cache mein store karta hai.
- Ab PostgreSQL mein price ₹600 update ho gaya.
- Cache invalidate nahi hui aur TTL bhi expire nahi hua.

**Question:** Next GET request par user ko ₹500 milega ya ₹600? Reason explain karo.

---

## 9.10 Progress Tracker

- [x] Caching fundamentals
- [x] Cache HIT vs Cache MISS
- [x] Redis vs PostgreSQL
- [x] Caffeine vs Redis fundamentals
- [x] Cache-Aside Pattern
- [x] Read-Through Pattern
- [x] Cache loader concept
- [x] Stale data problem
- [ ] Write-Through
- [ ] Write-Behind
- [ ] Spring Boot implementation
- [ ] Failure scenarios
- [ ] Production troubleshooting
- [ ] Final interview evaluation

**Current Status:** Concept 5 – In Progress

# 11. Write-Through – Partial Failure and Recovery

**Concept:** 5 – Caching  
**Pattern:** Write-Through Failure Handling  
**Project:** MiniShop  
**Stack:** Java 21, Spring Boot, PostgreSQL, Redis

---

## 11.1 Partial Failure Scenario

**Initial State:**

- PostgreSQL Product 101 price = ₹500
- Redis Product 101 price = ₹500

Admin price ₹500 se ₹600 update karta hai.

PostgreSQL update successful ho jata hai, lekin Redis update fail ho jata hai.

### Result

```text
PostgreSQL = ₹600 (Updated)
Redis      = ₹500 (Old / Stale)
```

Is situation mein PostgreSQL aur Redis ke beech data inconsistency create ho jaati hai.

---

## 11.2 Understanding the Failure

### Q1. PostgreSQL mein kya value hogi?

₹600.

Reason: PostgreSQL update successfully commit ho chuka hai. Redis failure automatically PostgreSQL transaction rollback nahi karta.

### Q2. Redis mein kya value hogi?

₹500.

Reason: Redis update operation fail ho gaya, isliye old cached value available hai.

### Q3. Next GET request par kya milega?

₹500.

Reason: Redis mein old value available hai aur Cache HIT hone par application PostgreSQL ko hit nahi karegi.

### Q4. Kya ye production mein acceptable hai?

Normally nahi, especially jab product price jaisa business-critical data serve ho raha ho.

User ko stale price mil sakta hai, jabki actual database price ₹600 hai.

---

## 11.3 Cache Invalidation se Recovery

Agar PostgreSQL update successful hai lekin Redis update fail ho gaya, toh ek recovery approach Redis ki old entry delete karna hai.

### Flow

```text
PostgreSQL = ₹600
Redis      = ₹500
      |
      v
Delete Redis Entry
      |
      v
Redis Entry Removed
      |
      v
Next GET Request
      |
      v
Cache MISS
      |
      v
PostgreSQL Fetch
      |
      v
Product Price = ₹600
      |
      v
Store ₹600 in Redis
      |
      v
Return Response
```

**Important:** Cache invalidation sirf Redis ki cached entry delete karti hai. PostgreSQL ka original data delete nahi hota.

---

## 11.4 Production Recovery Mechanisms

| Mechanism | Purpose |
|---|---|
| Retry | Failed Redis operation dobara attempt karna |
| Cache Invalidation | Stale cache entry delete karna |
| Event-based Sync | Update event ke through cache synchronize karna |
| Reconciliation | DB aur cache ke differences detect aur correct karna |
| Monitoring | Cache update failures detect karna |

**Production Note:** Redis invalidation bhi fail ho sakti hai. Isliye retry, monitoring aur reconciliation ka proper mechanism hona chahiye.

---

## 11.5 Understanding Checkpoint

**Scenario:**

- PostgreSQL Product 101 price = ₹600
- Redis Product 101 price = ₹500
- Application Redis ki old entry successfully delete kar deti hai.
- Ab user GET Product 101 API call karta hai.

**Question:**

1. Cache HIT hoga ya Cache MISS?
2. Product kahan se fetch hoga?
3. Redis mein kaunsi value store hogi?
4. PostgreSQL ka original data delete hoga ya safe rahega?

---

## 11.6 Progress Tracker

- [x] Write-Through Pattern
- [x] Partial failure understanding
- [x] PostgreSQL vs Redis inconsistency
- [x] Cache invalidation recovery
- [x] Redis failure handling concepts
- [ ] Recovery checkpoint
- [ ] Write-Behind Pattern
- [ ] Spring Boot implementation
- [ ] Failure simulations
- [ ] Production troubleshooting
- [ ] Final interview evaluation

**Current Status:** Concept 5 – In Progress

## 12. Write-Behind (Write-Back) Cache

### 12.1 Basic Concept

**Write-Behind mein application pehle cache update karti hai aur database update asynchronously hota hai.**

Application ko database update complete hone ka wait nahi karna padta. Cache update accept hone ke baad application success response return kar sakti hai.

Example:

MiniShop mein Product 101 ka initial price ₹500 hai.

Admin price update karke ₹600 karta hai.

### 12.2 Write-Behind Flow

```text
Admin
  |
  | Update Product 101 price to ₹600
  v
Application
  |
  v
Redis Cache
  |
  | Price updated to ₹600
  |
  | Application returns success
  v
Background Worker
  |
  | Asynchronous database write
  v
PostgreSQL
  |
  | Price updated to ₹600
  v
Database Update Complete
```

**Important:** PostgreSQL update hone se pehle hi application success return kar sakti hai.

### 12.3 Write-Through vs Write-Behind

| Point | Write-Through | Write-Behind |
|---|---|---|
| Cache update | Synchronous | Synchronous |
| Database update | Synchronous | Asynchronous |
| Application response | DB write ke baad | Cache write ke baad |
| Consistency | Stronger coordination | Eventual consistency |
| Write latency | Relatively high | Relatively low |
| Data-loss risk | Comparatively low | Higher |

### 12.4 Write-Behind Fast Kyun Hota Hai?

Suppose 1,000 product updates aaye.

**Write-Through:**
- Har update ke saath database write hota hai.
- Application ko database operation ka wait karna padta hai.
- Database par frequent writes ho sakte hain.

**Write-Behind:**
- Cache updates quickly accept kar sakta hai.
- Background worker database writes process karta hai.
- Suitable implementation mein multiple updates batch mein persist ho sakte hain.

Batch processing database load aur write overhead reduce kar sakti hai.

**Important:** Write-Behind automatically Redis ka built-in feature nahi hai. Iske liye background worker aur reliable write-persistence mechanism implement karna padta hai.

### 12.5 Major Risk – Data Loss

Suppose:

1. PostgreSQL mein Product 101 ka price ₹500 hai.
2. Admin price ₹600 karta hai.
3. Redis mein price ₹600 update ho jata hai.
4. Application success response return kar deti hai.
5. Background worker ne abhi PostgreSQL update nahi kiya.
6. Redis crash ho jata hai aur pending update lose ho jata hai.

Result:

| System | Product 101 Price |
|---|---:|
| PostgreSQL | ₹500 |
| Redis | Unavailable |
| Expected updated price | ₹600 |

PostgreSQL mein abhi bhi ₹500 hai, jabki application ne ₹600 ka update successful bataya tha.

Isliye production mein following mechanisms important hain:

- Durable queue or write log
- Persistent pending-write storage
- Retry mechanism
- Idempotent database writes
- Dead Letter Queue (DLQ), where applicable
- Monitoring and alerting
- Recovery and reconciliation mechanism

**Sirf Redis cache mein pending writes rakhna data durability ki guarantee nahi deta.**

### 12.6 Eventual Consistency

Write-Behind mein cache aur database temporarily different values rakh sakte hain.

Example:

```text
Immediately after update:

Redis      = ₹600
PostgreSQL = ₹500

After background worker completes:

Redis      = ₹600
PostgreSQL = ₹600
```

Iska matlab database eventually cache ke saath synchronize ho jayega, provided background processing successfully completes.

### 12.7 Understanding Checkpoint

Scenario:

- PostgreSQL Product 101 price = ₹500.
- Redis Product 101 price = ₹600.
- Write-Behind enabled hai.
- Background worker ne abhi database update nahi kiya.
- Admin ko application se successful response mil chuka hai.

**Question 1:** Agar koi user Product 101 ka price read karta hai aur application Redis se data read karti hai, toh kya price milega?

**Question 2:** Iska reason kya hai?

**Question 3:** Kya PostgreSQL mein abhi bhi ₹500 hi stored hai?

**Question 4:** Agar Redis crash ho jaye aur pending update lose ho jaye, toh kya problem hogi?

### 12.8 Progress Tracker

| Topic | Status |
|---|---|
| Caching Fundamentals | Completed |
| Cache-Aside | Completed |
| Read-Through | Completed |
| Write-Through | Completed |
| Write-Through Partial Failure & Recovery | Covered |
| Write-Behind Basic Concept | Covered |
| Write-Behind Checkpoint | Pending |
| Write-Behind Failure Scenarios | Upcoming |
| Write-Behind Durability & Recovery | Upcoming |

**Next:** Write-Behind Failure Scenarios, Durability and Recovery.

### 12.9 Write-Behind – Retry, Durability and Duplicate Writes

#### Problem Scenario

Suppose:

1. Admin updates Product 101 price from ₹500 to ₹600.
2. Redis accepts the update.
3. Application returns success.
4. Background worker sends the update to PostgreSQL.
5. PostgreSQL successfully updates the price to ₹600.
6. But the database response does not reach the worker because of a network timeout.
7. Worker assumes the operation failed and retries.

**Problem:** Same update can be processed more than once.

#### 12.9.1 Retry ke time Database Value Compare Karna

Worker retry se pehle PostgreSQL ki current value check kar sakta hai.

Example:

| Field | Value |
|---|---:|
| Expected price | ₹600 |
| PostgreSQL current price | ₹600 |

Worker observe karta hai ki desired price already present hai.

Is case mein same price update dobara karne ki zaroorat nahi ho sakti.

**Lekin limitation:**

Sirf value comparison se ye guarantee nahi milti ki original event process hua tha.

Example:

- Event A ne price ₹600 kiya.
- Event B ne bhi price ₹600 kiya.
- Worker ko PostgreSQL mein ₹600 milta hai.

Worker nahi jaan sakta ki Event A process hua tha ya Event B.

Aur agar update ke saath audit record, inventory adjustment ya Kafka event publish karna ho, toh repeated processing duplicate side effects create kar sakti hai.

#### 12.9.2 Better Approach – Idempotency Key / Unique Event ID

Har write event ko ek unique ID assign karo.

Example:

```text
Event ID: EVT-1001
Product ID: 101
New Price: ₹600
```

Database mein processed events ka record maintain karo.

Conceptual table:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Worker processing:

1. Event ID `EVT-1001` receive karta hai.
2. Database transaction start karta hai.
3. Check karta hai ki event pehle process hua hai ya nahi.
4. Agar already processed hai, toh duplicate processing skip karta hai.
5. Otherwise, Product 101 ka price ₹600 update karta hai.
6. Same transaction mein event ID ko `processed_events` mein insert karta hai.
7. Transaction commit karta hai.

**Important:** Product update aur event ID insertion ek hi database transaction mein hone chahiye. Isse dono operations atomic rahenge.

#### 12.9.3 Retry ke Time Expected Behaviour

| Situation | Worker Action |
|---|---|
| PostgreSQL unavailable | Retry with backoff |
| Update successful, response lost | Retry; event ID already processed milegi |
| Event already processed | Duplicate processing skip |
| Event not processed | Database update and event record in one transaction |
| Repeated failures | DLQ / recovery workflow |

#### 12.9.4 Important Production Mechanisms

| Mechanism | Purpose |
|---|---|
| Durable Queue | Pending updates ko failures ke baad bhi preserve karna |
| Exponential Backoff | Retry frequency gradually increase karna |
| Idempotency Key | Duplicate processing safely handle karna |
| Unique Event ID | Har event ki identity maintain karna |
| Database Transaction | Business update aur processed-event record ko atomic rakhna |
| Dead Letter Queue (DLQ) | Repeatedly failing messages isolate karna |
| Monitoring | Pending messages aur failures track karna |

**Remember:**

- Value comparison useful hai, lekin complete idempotency guarantee nahi deta.
- Idempotency key duplicate event processing identify karne ka stronger mechanism hai.
- Infinite retries blindly nahi karni chahiye; controlled retry, backoff, alerting aur DLQ policy honi chahiye.
- DLQ mein message bhejne ka matlab usko discard karna nahi hai. Recovery process bhi required hai.

### 12.10 Understanding Checkpoint

Suppose:

- Event ID = `EVT-1001`
- Product 101 price update = ₹500 to ₹600.
- PostgreSQL update successfully commit ho gaya.
- Worker ko response nahi mila.
- Worker same event `EVT-1001` dobara process karta hai.

**Question:** Database mein `EVT-1001` already present hai. Ab worker ko kya karna chahiye aur kyun?

### 12.11 Progress Tracker

| Topic | Status |
|---|---|
| Caching Fundamentals | Completed |
| Cache-Aside | Completed |
| Read-Through | Completed |
| Write-Through | Completed |
| Write-Through Partial Failure & Recovery | Covered |
| Write-Behind Basic Concept | Covered |
| Write-Behind Checkpoint | Completed |
| Retry and Durability | Covered |
| Duplicate Writes and Idempotency | Covered |
| Idempotency Checkpoint | Pending |
| Write-Behind Practical Implementation | Upcoming |

## 13. Caching Strategies – Production Architecture

### 13.1 MiniShop Architecture

MiniShop ek **Modular Monolith** hai. Ismein Product, Inventory, Cart, Order aur Payment Simulator modules ek hi Spring Boot application mein hain.

Caching architecture:

- Spring Boot – Application layer
- Redis – External distributed cache
- PostgreSQL – Source of Truth

```text
             Client / REST API
                    |
                    v
           Spring Boot Application
                    |
              Controller
                    |
                Service
                    |
               Repository
                    |
             +------+------+
             |             |
             v             v
           Redis       PostgreSQL
           Cache       Source of Truth
```

### 13.2 Kaunsi Strategy Kahan Use Karni Chahiye?

| Use Case | Recommended Strategy |
|---|---|
| Product details read | Cache-Aside |
| Frequently read reference data | Read-Through |
| Cache aur DB synchronous update | Write-Through |
| High-volume asynchronous writes | Write-Behind |

Actual selection consistency, performance aur business requirements par depend karega.

### 13.3 Production Decision – Product Price Update

Suppose MiniShop mein Admin Product 101 ka price ₹500 se ₹600 karta hai.

Kya Product Pricing ke liye Write-Behind use karna chahiye?

**Recommendation: Normally nahi.**

Reasons:

- Customer ko updated price dikhna chahiye.
- Order processing mein stale price financial inconsistency create kar sakta hai.
- Database persistence pending rehne par application success return karna risky hai.

Recommended approach:

1. PostgreSQL transaction mein product price update karo.
2. Database transaction commit karo.
3. Redis se old cache entry invalidate karo.
4. Next GET request par PostgreSQL se fresh price fetch karo.
5. Fresh price Redis mein cache karo.

Ye **Cache-Aside with Cache Invalidation** approach hai, pure Write-Through nahi.

### 13.4 Write-Behind Kahan Useful Ho Sakta Hai?

Write-Behind suitable ho sakta hai:

- High-volume analytics counters
- Page-view counters
- Non-critical usage statistics
- Aggregated metrics
- Aise workloads jahan eventual consistency acceptable ho

**Important:** In workloads mein bhi durable write queue, retry, idempotency aur recovery mechanism required hain.

Sirf Redis SET aur background thread se production-safe Write-Behind implementation nahi ban jaati.

### 13.5 Practical Implementation Roadmap

Spring Boot mein caching implementation ka sequence:

| Step | Topic | Status |
|---|---|---|
| 1 | Caffeine – Local In-Memory Cache | Upcoming |
| 2 | Redis – External Distributed Cache | Upcoming |
| 3 | Cache-Aside – Product GET API | Upcoming |
| 4 | Cache Invalidation – Product UPDATE API | Upcoming |
| 5 | TTL and Eviction | Upcoming |
| 6 | Redis Unavailable Failure Handling | Upcoming |
| 7 | Cache Performance Testing | Upcoming |

Write-Behind ka custom durable implementation separately design karenge. Redis SET aur background thread alone sufficient nahi hain.

### 13.6 Understanding Checkpoint

Scenario:

- PostgreSQL Product 101 price = ₹500.
- Redis Product 101 price = ₹500.
- Admin price ₹600 karna chahta hai.
- Product price financially important hai.
- Customer ko stale price nahi dikhna chahiye.

**Questions:**

1. Kaunsi caching strategy choose karoge?
2. Database update ke baad Redis ke saath kya operation karoge?
3. Next GET request par fresh price kahan se aayega?
4. Write-Behind yahan risky kyun ho sakta hai?

### 13.7 Progress Tracker

| Topic | Status |
|---|---|
| Caching Fundamentals | Completed |
| Cache-Aside | Completed |
| Read-Through | Completed |
| Write-Through | Completed |
| Write-Behind | Theory Completed |
| Partial Failure and Recovery | Covered |
| Retry and Durability | Covered |
| Idempotency and Duplicate Writes | Covered |
| Production Architecture | Covered |
| Production Architecture Checkpoint | Pending |
| Caffeine Practical | Upcoming |
| Redis Practical | Upcoming |
| Final Caching Evaluation | Upcoming |

## 14. Caffeine – Local In-Memory Cache

### 14.1 Caffeine Kya Hai?

**Caffeine ek high-performance Java caching library hai**, jo application JVM ke andar memory mein data store karti hai.

Iske liye separate Redis server ki requirement nahi hoti.

Example:

Spring Boot application mein Product 101 fetch hua:

1. PostgreSQL se product fetch hua.
2. Caffeine cache mein product store hua.
3. Next request par cache se product return ho gaya.
4. PostgreSQL query execute nahi hui.

### 14.2 Caffeine Architecture

```text
       Spring Boot Application (JVM)
                    |
                    v
             Application Service
                    |
                    v
              Caffeine Cache
              Product 101 = ₹500
                    |
                    | Cache MISS
                    v
                PostgreSQL
               Source of Truth
```

### 14.3 Caffeine vs Redis

| Feature | Caffeine | Redis |
|---|---|---|
| Storage | JVM memory | External server memory |
| Deployment | Application ke andar | Separate service |
| Network call | Nahi | Haan |
| Sharing between instances | Automatically nahi | Haan |
| Application restart | Cache lost | Persistence/configuration par depend |
| Latency | Generally lower | Network latency included |
| Distributed cache | Nahi | Haan |

### 14.4 Multiple Instances – Caffeine Cache Problem

Suppose Spring Boot application ki 3 instances running hain.

Initially:

| Instance | Caffeine Cache |
|---|---:|
| Instance 1 | ₹500 |
| Instance 2 | ₹500 |
| Instance 3 | ₹500 |

PostgreSQL mein bhi Product 101 ka price ₹500 hai.

Ab Admin Instance 1 se price ₹600 update karta hai.

Result:

| Instance | Caffeine Cache |
|---|---:|
| Instance 1 | ₹600 |
| Instance 2 | ₹500 |
| Instance 3 | ₹500 |

**Reason:** Har JVM ki apni independent Caffeine cache hoti hai.

Instance 1 ki cache update hone se Instance 2 aur Instance 3 ki cache automatically update nahi hoti.

### 14.5 Caffeine Cache Synchronization

Multiple instances ke beech cache synchronization ke liye additional mechanisms implement karne padenge.

Possible approaches:

- Redis Pub/Sub based cache invalidation
- Kafka-based cache invalidation events
- Other messaging-based synchronization mechanisms
- TTL-based expiration as an additional safety mechanism

**Important:** TTL immediate consistency guarantee nahi karta. Cache entry expire hone tak stale data serve ho sakta hai.

### 14.6 Practical Implementation Roadmap

MiniShop ke Product module mein:

| Step | Implementation | Status |
|---|---|---|
| 1 | Caffeine dependency add karna | Upcoming |
| 2 | Cache configuration banana | Upcoming |
| 3 | Product GET API par caching | Upcoming |
| 4 | Product UPDATE par cache eviction | Upcoming |
| 5 | TTL and maximum cache size | Upcoming |
| 6 | Multiple instances mein stale cache demonstrate karna | Upcoming |

### 14.7 Understanding Checkpoint

Scenario:

- PostgreSQL Product 101 price = ₹500.
- Instance 1, 2 aur 3 ki Caffeine cache mein bhi ₹500 hai.
- Admin Instance 1 se price ₹600 update karta hai.
- Abhi koi cache synchronization mechanism implement nahi kiya gaya.

**Questions:**

1. Instance 2 par user Product 101 request karta hai. Usko ₹500 milega ya ₹600?
2. Iska reason kya hai?
3. Kya PostgreSQL update hone se Instance 2 ki Caffeine cache automatically update hogi?

### 14.8 Progress Tracker

| Topic | Status |
|---|---|
| Caching Fundamentals | Completed |
| Cache-Aside | Completed |
| Read-Through | Completed |
| Write-Through | Completed |
| Write-Behind | Theory Completed |
| Failure Handling and Recovery | Covered |
| Idempotency and Duplicate Writes | Covered |
| Production Architecture | Covered |
| Caffeine – Theory | Covered |
| Caffeine – Understanding Checkpoint | Pending |
| Caffeine – Practical Implementation | Upcoming |
| Redis – Practical Implementation | Upcoming |
| Final Caching Evaluation | Upcoming |


# Caffeine Caching in Spring Boot – Complete Learning Notes

## 1. Learning Objective

Is practical ka objective Spring Boot application mein Caffeine local in-memory caching implement karna aur uske production-related problems ko understand karna hai.

Humne MiniShop application mein Caffeine use kiya.

**Technology Stack:**

| Component | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.2.0 |
| Build Tool | Maven |
| Cache Library | Caffeine 3.3.1 |
| Database | PostgreSQL |
| Reverse Proxy | Nginx |
| Backend Port | 8081 |
| API Access | http://localhost/api/v1/products/1 |

**Project Location:**

`/home/gray/IdeaProjects/system-designs-concepts/01-performance-and-scaling/05-caching/shop_app`

---

## 2. What is Caching?

Caching ek technique hai jisme frequently accessed data ko faster storage mein temporarily store kiya jata hai.

Normally application ko data retrieve karne ke liye database query execute karni padti hai.

Example:

```text
Client
  |
  v
Spring Boot Application
  |
  v
PostgreSQL
  |
  v
Product Data
```

Agar same Product ko repeatedly access kiya jaye, toh har request par database query execute karna unnecessary load create kar sakta hai.

Caching ke baad:

```text
Client
  |
  v
Spring Boot Application
  |
  v
Caffeine Cache
  |
  |-- Cache HIT --> Return cached data
  |
  |-- Cache MISS --> PostgreSQL query
                         |
                         v
                    Store in Cache
                         |
                         v
                    Return Data
```

### Cache HIT

Requested data cache mein available hai.

Application directly cached data return karti hai.

### Cache MISS

Requested data cache mein available nahi hai.

Application database se data retrieve karti hai aur cache mein store karti hai.

---

## 3. What is Caffeine?

Caffeine ek high-performance Java caching library hai.

Ye application ke JVM heap memory mein data store karti hai.

Important characteristics:

- In-memory caching.
- Fast read operations.
- Maximum cache size configure kar sakte hain.
- TTL configure kar sakte hain.
- Expired entries automatically remove ho sakti hain.
- Eviction policies available hain.
- Cache statistics collect kar sakte hain.

### Caffeine vs Redis

| Caffeine | Redis |
|---|---|
| JVM ke andar run hota hai | Separate cache server |
| Local cache | Shared/distributed cache |
| Network call nahi chahiye | Network communication required |
| Har JVM ka apna cache | Multiple instances same Redis use kar sakte hain |
| Local cache invalidation | Shared cache invalidation comparatively easier |

Example:

Agar 3 Spring Boot instances hain aur teeno Caffeine use kar rahe hain:

```text
             Load Balancer
                   |
          -------------------
          |        |        |
          v        v        v
       App-1    App-2    App-3
          |        |        |
          v        v        v
       Cache-1  Cache-2  Cache-3
```

Teeno caches independent hain.

App-1 ke cache mein update hone se App-2 aur App-3 ke caches automatically update nahi honge.

---

# PART 1: Caffeine Implementation

## 4. Add Caffeine Dependencies

File: `pom.xml`

```xml
<!-- Spring Cache abstraction and integration -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>

<!-- Caffeine local in-memory cache implementation -->
<dependency>
    <groupId>com.github.ben-manes.caffeine</groupId>
    <artifactId>caffeine</artifactId>
</dependency>
```

### Dependencies ka purpose

**spring-boot-starter-cache**

Spring Cache abstraction provide karta hai. Isse `@Cacheable` aur `@CacheEvict` jaise annotations use kar sakte hain.

**caffeine**

Actual in-memory cache implementation provide karta hai.

Dependency add karne ke baad:

```bash
mvn compile
```

`mvn` = Maven command.

`compile` = Java source code compile karna.

Expected result: BUILD SUCCESS.

---

## 5. Enable Caching

File:

`src/main/java/com/shivam/shop_app/ShopAppApplication.java`

```java
package com.shivam.shop_app;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cache.annotation.EnableCaching;

@SpringBootApplication

// Enables Spring's annotation-based caching support
@EnableCaching
public class ShopAppApplication {

    public static void main(String[] args) {
        SpringApplication.run(ShopAppApplication.class, args);
    }
}
```

### @EnableCaching ka purpose

Spring application ko batata hai ki caching annotations ko activate karna hai.

Iske bina `@Cacheable` aur `@CacheEvict` expected caching behavior provide nahi karenge.

---

## 6. Configure Caffeine

File:

`src/main/java/com/shivam/shop_app/config/CaffeineConfig.java`

```java
package com.shivam.shop_app.config;

import com.github.benmanes.caffeine.cache.Caffeine;

import org.springframework.cache.CacheManager;
import org.springframework.cache.caffeine.CaffeineCacheManager;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.concurrent.TimeUnit;

@Configuration
public class CaffeineConfig {

    @Bean
    public CacheManager cacheManager() {

        // Configure Caffeine's native cache
        Caffeine<Object, Object> caffeine = Caffeine.newBuilder()

                // Maximum number of cache entries
                .maximumSize(1000)

                // Expire entries 10 minutes after they are written
                .expireAfterWrite(10, TimeUnit.MINUTES)

                // Enable cache statistics
                .recordStats();

        // Integrate Caffeine with Spring Cache abstraction
        CaffeineCacheManager cacheManager =
                new CaffeineCacheManager();

        cacheManager.setCaffeine(caffeine);

        return cacheManager;
    }
}
```

### Configuration explanation

**maximumSize(1000)**

Cache maximum 1000 entries maintain karega.

Agar cache capacity exceed hoti hai, toh Caffeine eviction policy ke according entries remove karega.

**expireAfterWrite(10, TimeUnit.MINUTES)**

Entry write hone ke 10 minutes baad expire ho jayegi.

Important: TTL har read ke baad reset nahi hota.

**recordStats()**

Cache HIT, MISS aur eviction statistics collect karne ke liye enable kiya jata hai.

---

## 7. Implement @Cacheable

File:

`ProductService.java`

Existing `getById()` method par caching annotation add kiya:

```java
@Cacheable(value = "products", key = "#id")
@Transactional(readOnly = true)
public ProductResponse getById(Long id) {

    Product product = productRepository.findById(id)
            .orElseThrow(() ->
                    new RuntimeException("Product not found"));

    return mapToResponse(product);
}
```

### @Cacheable ka working

```text
GET /products/1
       |
       v
Check products cache for key 1
       |
       |-------- HIT --------> Return cached response
       |
       |-------- MISS -------> Execute method
                                   |
                                   v
                              Query PostgreSQL
                                   |
                                   v
                              Return response
                                   |
                                   v
                              Store in cache
```

`value = "products"` cache ka name hai.

`key = "#id"` method ke `id` parameter ko cache key banata hai.

Example:

| Product ID | Cache Name | Cache Key |
|---|---|---|
| 1 | products | 1 |
| 2 | products | 2 |
| 3 | products | 3 |

Same product ID ke liye next request cache HIT de sakti hai.

**Important:** Spring Cache annotations generally Spring proxy ke through work karte hain. Same class ke andar ek method se doosre annotated method ko directly call karne par self-invocation ki wajah se caching bypass ho sakti hai.

---

## 8. Implement @CacheEvict

Product update aur delete ke baad stale cache data remove karna zaroori hai.

### Update

```java
@CacheEvict(value = "products", key = "#id")
public ProductResponse update(
        Long id,
        ProductRequest request) {

    // Fetch existing product
    Product product = productRepository.findById(id)
            .orElseThrow(() ->
                    new RuntimeException("Product not found"));

    // Update product details
    product.setName(request.getName());
    product.setPrice(request.getPrice());

    // Save updated product
    Product updatedProduct = productRepository.save(product);

    return mapToResponse(updatedProduct);
}
```

### Delete

```java
@CacheEvict(value = "products", key = "#id")
public void delete(Long id) {

    // Delete product from database
    productRepository.deleteById(id);
}
```

### @CacheEvict ka purpose

Database update/delete hone ke baad corresponding cache entry evict karna.

Example:

```text
Product 101

PostgreSQL Price = 500
Caffeine Price   = 500

Admin updates price to 600
          |
          v
PostgreSQL Price = 600
          |
          v
Evict Product 101 from cache
          |
          v
Next GET request
          |
          v
Cache MISS
          |
          v
Fetch Price 600 from PostgreSQL
          |
          v
Store updated data in cache
```

Important: `@CacheEvict` default configuration mein successful method invocation ke baad eviction karta hai. Transactional methods mein transaction commit aur cache eviction ka ordering carefully verify karna chahiye. Critical production workflows mein transaction-aware caching ya explicit after-commit invalidation strategy consider karni chahiye.

---

# PART 2: Practical Verification

## 9. Verify Cache HIT and MISS

API:

```bash
curl -i "http://localhost/api/v1/products/1"
```

First request:

```text
Cache MISS
    |
    v
PostgreSQL SELECT
    |
    v
Store response in Caffeine
```

Second request:

```text
Cache HIT
    |
    v
Return cached response
```

### Hibernate logs se verification

First request par Hibernate SELECT query execute hoti hai.

Repeated request par same product ke liye SELECT query execute nahi honi chahiye, provided entry cache mein available ho aur expire/evict na hui ho.

**Practical result:** Repeated GET requests par ek database SELECT ke baad cache HIT verify hua.

---

## 10. Verify Cache Invalidation

Scenario:

- Product 1 ka database price = 500.
- Cache price = 500.
- Admin price update karta hai = 600.
- `@CacheEvict` corresponding cache entry remove karta hai.

Next GET:

```text
Cache MISS
    |
    v
PostgreSQL
    |
    v
Price = 600
    |
    v
Cache updated
```

Is practical mein update/delete ke liye `@CacheEvict` configure kiya gaya.

---

## 11. Enable and Read Cache Statistics

Caffeine configuration mein:

```java
.recordStats()
```

enable kiya.

Isse native Caffeine cache statistics collect karta hai.

### Temporary cache statistics endpoint

```java
@GetMapping("/cache-stats")
public ResponseEntity<Map<String, Object>> getCacheStats() {

    CacheStats stats = productService.getProductCacheStats();

    Map<String, Object> response = new LinkedHashMap<>();

    response.put("hitCount", stats.hitCount());
    response.put("missCount", stats.missCount());

    response.put("hitRate", stats.hitRate());
    response.put("missRate", stats.missRate());

    response.put("loadSuccessCount", stats.loadSuccessCount());
    response.put("loadFailureCount", stats.loadFailureCount());

    response.put("totalLoadTime", stats.totalLoadTime());
    response.put("evictionCount", stats.evictionCount());

    return ResponseEntity.ok(response);
}
```

### Statistics ka meaning

| Metric | Meaning |
|---|---|
| hitCount | Kitni baar cache HIT hua |
| missCount | Kitni baar cache MISS hua |
| hitRate | Total requests mein HIT ka ratio |
| missRate | Total requests mein MISS ka ratio |
| loadSuccessCount | Native cache loader ki successful loads |
| loadFailureCount | Native cache loader ki failed loads |
| totalLoadTime | Native cache loader ka total load time |
| evictionCount | Eviction ki wajah se remove hui entries |

### Practical output

3 GET requests ke baad:

```json
{
  "hitCount": 2,
  "missCount": 1,
  "hitRate": 0.6666666666666666,
  "missRate": 0.3333333333333333,
  "loadSuccessCount": 0,
  "loadFailureCount": 0,
  "totalLoadTime": 0,
  "evictionCount": 0
}
```

Interpretation:

- First request: 1 MISS.
- Second request: 1 HIT.
- Third request: 1 HIT.
- Total: 3 requests.
- Hit rate: approximately 66.67%.

**Important:** `loadSuccessCount = 0` expected tha, kyunki Spring `@Cacheable` application method ko khud invoke karta hai. Humne native Caffeine `LoadingCache` loader use nahi kiya tha.

---

# PART 3: Problem Scenarios and Solutions

## 12. Problem: Cache Stale Data

Scenario:

```text
Database Price = 500
Cache Price    = 500

Admin updates price to 600

Database Price = 600
Cache Price    = 500
```

Ab user ko old price mil sakta hai.

Is situation ko stale cache data kehte hain.

### Solution

Write ke baad corresponding cache key invalidate karo.

```java
@CacheEvict(value = "products", key = "#id")
```

Next request database se latest data fetch karegi.

### Important consideration

Database transaction fail ho jaye toh cache ko invalidate karna ya update karna incorrect result de sakta hai.

Isliye transaction success aur cache invalidation ke ordering ko carefully handle karna chahiye.

---

## 13. Problem: Multiple Application Instances

Scenario:

3 application instances hain.

```text
              Load Balancer
                    |
          ----------------------
          |         |          |
          v         v          v
        App-1     App-2      App-3
          |         |          |
          v         v          v
       Cache-1   Cache-2    Cache-3
```

Teeno instances ke paas Product 101 cached hai.

```text
Cache-1 = 500
Cache-2 = 500
Cache-3 = 500
```

Admin App-1 par price update karta hai.

```text
Database = 600
Cache-1  = Evicted
Cache-2  = 500
Cache-3  = 500
```

App-2 aur App-3 ka cache stale hai.

### Why?

Caffeine local JVM cache hai.

Har application instance apni independent memory maintain karta hai.

App-1 ka `@CacheEvict` automatically App-2 aur App-3 ke cache ko invalidate nahi karega.

### Possible solutions

1. Shared Redis cache use karna.
2. Distributed invalidation mechanism implement karna.
3. Cache TTL short rakhna, agar temporary staleness acceptable ho.
4. Application instances ke beech reliable invalidation broadcast implement karna.

**Note:** Invalidation broadcast aur Kafka implementation abhi humne practically complete nahi kiya hai. Isko separately detail mein seekhenge.

---

## 14. Problem: Cache Memory Growth

Scenario:

Application bahut saare unique products cache karne lagti hai.

Agar cache ka maximum size configure nahi hai, toh memory consumption unnecessarily grow kar sakta hai.

### Solution

```java
.maximumSize(1000)
```

Iska matlab cache maximum 1000 entries maintain karega.

Capacity exceed hone par Caffeine eviction policy apply karega.

Important: Caffeine ka eviction behavior simple FIFO ya strict LRU nahi hai. Ye frequency aur recency ko consider karne wali Window TinyLFU policy use karta hai.

---

## 15. Practical Maximum Size Experiment

Configuration:

```java
.maximumSize(3)
```

Test:

```bash
curl -i "http://localhost/api/v1/products/1"
curl -i "http://localhost/api/v1/products/2"
curl -i "http://localhost/api/v1/products/3"
curl -i "http://localhost/api/v1/products/4"
```

4 different product IDs request kiye.

Observed statistics:

```json
{
  "hitCount": 0,
  "missCount": 4,
  "hitRate": 0.0,
  "missRate": 1.0,
  "evictionCount": 1
}
```

Next Product 1 request:

```json
{
  "hitCount": 1,
  "missCount": 4,
  "hitRate": 0.2,
  "missRate": 0.8,
  "evictionCount": 1
}
```

### Learning

- Cache maximum size 3 tha.
- 4 entries insert karne par ek eviction hui.
- Product 1 next request par HIT hua.
- Sirf insertion order dekhkar eviction decide nahi kar sakte.

---

## 16. Problem: Expired Cache Entries

Scenario:

Product cache mein 10 minutes ke liye store kiya gaya.

10 minutes baad entry expire ho jayegi.

Next request par cache MISS hoga aur application database se latest data fetch karegi.

### Solution

```java
.expireAfterWrite(10, TimeUnit.MINUTES)
```

### expireAfterWrite vs expireAfterAccess

**expireAfterWrite**

Entry create/update hone ke baad configured duration par expire hoti hai. Read karne se TTL reset nahi hota.

**expireAfterAccess**

Entry ke last read/write access ke baad configured duration par expire hoti hai. Access hone par expiration timer reset hota hai.

Use case ke according choose karna chahiye.

---

## 17. TTL Practical Experiment – Pending Verification

Experiment mein proposed configuration:

```java
.maximumSize(3)
.expireAfterWrite(1, TimeUnit.MINUTES)
```

Steps:

```bash
# First request: expected cache MISS
curl -i "http://localhost/api/v1/products/1"

# Check cache statistics
curl -i "http://localhost/api/v1/products/cache-stats"

# Wait for more than one minute
sleep 70

# Request again: expected cache MISS after expiry
curl -i "http://localhost/api/v1/products/1"

# Check statistics again
curl -i "http://localhost/api/v1/products/cache-stats"
```

Expected behavior:

```text
First GET  -> MISS
Wait 70 sec
Second GET -> MISS
```

**Status: Pending.** Is experiment ka actual output abhi verify nahi hua hai.

---

## 18. Problem: Cache Stampede

Scenario:

Kisi popular product ki cache entry expire ho gayi.

Ek hi time par 100 requests aa gayi.

```text
               100 Requests
                    |
                    v
                Cache MISS
                    |
          ----------------------
          |         |          |
          v         v          v
        DB Query  DB Query   DB Query
          |         |          |
          v         v          v
             PostgreSQL
```

Agar har request database query execute kare, toh database par sudden load aa sakta hai.

Is problem ko Cache Stampede kehte hain.

### Possible solutions

- Same key ke liye request coalescing/single-flight loading.
- Expiration se pehle background refresh.
- TTL jitter, taaki bahut saari entries ek saath expire na hon.
- Frequently accessed data ko warm-up karna.
- Database load protection aur rate limiting.

Caffeine ke `LoadingCache` / `AsyncLoadingCache` jaise options loading behavior ko coordinate karne mein help kar sakte hain. Lekin Spring `@Cacheable` ke saath exact behavior configuration aur implementation par depend karega.

---

## 19. Problem: Cache Unavailable

Caffeine local library hone ki wajah se Redis ki tarah separate network server dependency nahi hai.

Lekin application process crash ho sakta hai ya JVM restart ho sakta hai.

Aise mein in-memory cache lost ho jata hai.

### Solution / Expected Behavior

```text
Application Restart
       |
       v
Caffeine Cache Empty
       |
       v
First GET Request
       |
       v
Cache MISS
       |
       v
PostgreSQL
       |
       v
Cache Populate
```

Caffeine cache ko persistent storage nahi samajhna chahiye.

Important business data ka source of truth PostgreSQL hi rehna chahiye.

---

## 20. Problem: Cache Data and Database Consistency

Scenario:

```text
PostgreSQL = 500
Caffeine   = 500
```

Admin price update karta hai.

Database update successful hota hai, lekin cache update/invalidation nahi hota.

Result:

```text
PostgreSQL = 600
Caffeine   = 500
```

### Recommended strategy for critical product price

```text
1. PostgreSQL transaction
          |
          v
2. Commit successful
          |
          v
3. Invalidate corresponding cache key
          |
          v
4. Next GET request
          |
          v
5. Fetch latest database value
          |
          v
6. Populate cache
```

Critical pricing data ke liye database ko source of truth rakhna aur cache invalidation use karna generally safer approach hai.

---

# PART 4: Production Considerations

## 21. When to Use Caffeine?

Caffeine useful hai jab:

- Data frequently read hota hai.
- Data comparatively less frequently change hota hai.
- Application instance ke andar fast access chahiye.
- Shared cache ki requirement nahi hai.
- Cache data lost hone se business data loss nahi hota.

Examples:

- Static configuration.
- Reference/master data.
- Frequently accessed product information.
- Application-level metadata.

## 22. When Caffeine Alone Is Not Enough?

Caffeine alone sufficient nahi hai jab:

- Multiple instances ko shared cache chahiye.
- Har instance ko synchronized cache view chahiye.
- Distributed invalidation required hai.
- Cache state application restart ke baad bhi preserve karni hai.

Aise cases mein Redis ya another distributed caching architecture consider kar sakte hain.

## 23. Important Production Rules

1. Database ko source of truth rakho.
2. Cache maximum size configure karo.
3. Appropriate TTL configure karo.
4. Cache invalidation strategy define karo.
5. Multiple instances ke cache behavior ko consider karo.
6. Cache hit rate aur eviction metrics monitor karo.
7. Cache ko permanent storage mat samjho.
8. Sensitive data ko casually cache mat karo.
9. Cache key design carefully karo.
10. Cache failure ke liye fallback behavior define karo.

---

# PART 5: Practical Progress Tracker

| Task | Status |
|---|---|
| Caching fundamentals | Completed |
| Cache HIT / MISS | Completed |
| Caffeine dependencies | Completed |
| @EnableCaching | Completed |
| CaffeineConfig | Completed |
| @Cacheable | Completed |
| @CacheEvict | Completed |
| Cache HIT / MISS practical | Completed |
| Cache invalidation practical | Completed |
| Cache statistics | Completed |
| Maximum size experiment | Completed |
| TTL experiment | Pending verification |
| Cache Stampede deeper practical | Pending |
| Multi-instance cache problem | Theory discussed |
| Distributed invalidation implementation | Not started |
| Production metrics integration | Not started |

---

# Final Learning Checkpoint

Caffeine caching ke baad tumhe in questions ka answer independently explain karna aana chahiye:

1. Caffeine aur Redis mein fundamental difference kya hai?
2. `@Cacheable` internally kya behavior provide karta hai?
3. `@CacheEvict` kab aur kyun use karte hain?
4. `maximumSize()` kyun important hai?
5. `expireAfterWrite()` aur `expireAfterAccess()` mein difference kya hai?
6. Cache Stampede kya hai?
7. Multiple Spring Boot instances mein Caffeine cache stale kyun ho sakta hai?
8. Application restart hone par Caffeine cache ka kya hota hai?
9. Critical product price update ke liye database aur cache ka order kya hona chahiye?
10. Cache HIT rate low hone ke possible reasons kya ho sakte hain?

**Learning status:** Caffeine ka basic Spring Boot integration aur initial practical experiments complete hain. TTL verification aur advanced production scenarios abhi pending hain.

**Next learning objective:** Pehle Caffeine ke pending concepts aur scenarios ko properly understand karna. Uske baad hi Kafka aur distributed cache invalidation ko zero se start karna.


# Kafka Cache Invalidation, Consumer Groups, Transactional Outbox & Idempotent Consumer

## MiniShop – System Design Concept 5: Caching

**Learning Scope:** Kafka Invalidation se lekar Transactional Outbox, Polling Publisher, Database Locks aur Idempotent Consumer tak.

---

# 1. Kafka Cache Invalidation – Problem Statement

## 1.1 Multiple Spring Boot Instances mein Local Cache Isolation

MiniShop mein maan lo 3 Spring Boot application instances running hain:

- App1
- App2
- App3

Teeno instances apna independent Caffeine cache maintain karte hain.

Initially:

| Application | Product ID | Cached Price |
|---|---:|---:|
| App1 | 101 | ₹500 |
| App2 | 101 | ₹500 |
| App3 | 101 | ₹500 |

Ab Admin Product 101 ka price ₹500 se ₹600 update karta hai.

Request App1 par aati hai.

App1:
1. PostgreSQL mein price ₹600 update karta hai.
2. Apna local Caffeine cache evict karta hai.

Lekin App2 aur App3 ke caches mein abhi bhi ₹500 stored hai.

**Problem:** Caffeine local cache hai. Ek JVM ka cache doosre JVM ke cache ko automatically update nahi karta.

Is problem ko local cache isolation kehte hain.

## 1.2 Cache Eviction

Spring Cache ke through:

```java
// Product 101 ko local Caffeine cache se remove karo.
cacheManager.getCache("products").evict(101L);
```

Ye sirf us application instance ka local cache invalidate karega jahan ye code execute hua hai.

App2 aur App3 ko inform karne ke liye broadcast mechanism chahiye.

---

# 2. Kafka-Based Cache Invalidation

## 2.1 Kafka kya role play karega?

Kafka ek distributed event streaming platform hai.

Is architecture mein Kafka ka use application instances ke beech cache invalidation events distribute karne ke liye hoga.

Important Kafka components:

| Component | Responsibility |
|---|---|
| Producer | Kafka mein event publish karta hai |
| Broker | Events ko store aur manage karta hai |
| Topic | Events ko logically organize karta hai |
| Partition | Topic ke messages ko divide aur store karta hai |
| Consumer | Kafka se events read karta hai |
| Consumer Group | Consumers ko coordinate karta hai |
| Offset | Consumer group ki reading position track karta hai |

## 2.2 Cache Invalidation Event

Admin Product 101 update karta hai.

App1 Kafka mein ye event publish karega:

```json
{
  "eventType": "PRODUCT_CACHE_INVALIDATED",
  "productId": 101
}
```

Topic:

```text
product-cache-invalidation
```

Flow:

1. App1 Product 101 update karta hai.
2. App1 Kafka mein invalidation event publish karta hai.
3. App2 aur App3 event consume karte hain.
4. Dono apne local Caffeine cache se Product 101 evict karte hain.
5. Next GET request par PostgreSQL se fresh price ₹600 load hota hai.

Consumer code:

```java
// Product 101 ko local Caffeine cache se remove karo.
cacheManager.getCache("products").evict(101L);
```

**Important:** Invalidation event mein complete product information bhejna zaroori nahi hai. Sirf Product ID bhejkar cache evict kar sakte hain.

---

# 3. Kafka Consumer Groups

## 3.1 Same Consumer Group

Maan lo:

- App1
- App2
- App3

Teeno same consumer group mein hain:

```text
product-service-group
```

Kafka mein topic ke partitions consumers ke beech assign hote hain.

**Important rule:**

Same consumer group mein ek partition ko ek waqt mein maximum ek consumer assign hota hai.

Lekin ek consumer multiple partitions consume kar sakta hai.

Example:

| Partition | Assigned Consumer |
|---|---|
| P0 | App1 |
| P1 | App2 |
| P2 | App3 |

Agar ek partition mein event publish hua, toh same group ke sabhi consumers ko us event ki separate copy nahi milegi.

Ye load balancing behavior hai, broadcasting nahi.

## 3.2 Different Consumer Groups

Agar har application instance ko same event receive karna hai, toh har instance ka independent consumer group hona chahiye.

Example:

| Application | Consumer Group |
|---|---|
| App1 | group-1 |
| App2 | group-2 |
| App3 | group-3 |

Teeno same Kafka topic subscribe karenge.

Ab Kafka har consumer group ko independently event consume karne ka opportunity dega.

Result:

- App1 event consume karega.
- App2 event consume karega.
- App3 event consume karega.

**Conclusion:**

Same consumer group = Load balancing.

Different consumer groups = Independent consumption / fan-out.

---

# 4. Kafka Partitions – Important Rules

1. Kafka topic partitions mein divide hota hai.
2. Same consumer group mein ek partition ek waqt mein maximum ek consumer ko assign hota hai.
3. Ek consumer multiple partitions consume kar sakta hai.
4. Agar consumers ki sankhya partitions se zyada hai, toh kuch consumers idle reh sakte hain.
5. Different consumer groups independently same topic ke events consume kar sakte hain.

Example:

Topic has 3 partitions.

Consumer Group A:
- Consumer A1 → P0
- Consumer A2 → P1, P2

Consumer Group B:
- Consumer B1 → P0, P1, P2

Dono groups apne offsets independently maintain karte hain.

---

# 5. Kafka Retention

## 5.1 Event kitni der Kafka mein stored rehta hai?

Kafka mein message consume hone ke baad automatically delete nahi hota.

Kafka topic ki retention configuration decide karti hai ki message kitni der available rahega.

Example:

```text
Retention = 7 Days
```

Agar App2 2 hours DOWN raha aur event abhi bhi retention ke andar hai, toh App2 restart hone par event consume kar sakta hai.

Lekin agar App2 10 days DOWN raha aur event 7-day retention ke baad delete ho gaya, toh event available nahi hoga.

**Important:** Retention expire hone ke baad consumer offset purana event recover nahi kar sakta.

## 5.2 Offline Consumer Recovery

Scenario:

- Kafka retention = 7 days.
- App2 = 2 hours DOWN.
- Product 101 event Kafka mein available.
- App2 ka consumer group event ko consume nahi kar paya.

App2 restart hone par Kafka uske committed offset se consumption resume kar sakta hai.

Condition:
- Event abhi available ho.
- Valid committed offset ho.
- Consumer configuration purane available events consume karne ki permission deti ho.

---

# 6. Kafka Consumer Offsets

## 6.1 Offset kya hota hai?

Offset Kafka partition mein message ki position identify karta hai.

Consumer group apne offsets independently maintain karta hai.

Example:

| Offset | Status |
|---:|---|
| 10 | Processed and committed |
| 11 | Processed but not committed |
| 12 | Not processed |
| 13 | Not processed |

Agar consumer offset 11 process karne ke baad commit karne se pehle crash ho jata hai, toh restart par offset 11 dobara deliver ho sakta hai.

**Important:** Kafka last committed offset se resume karta hai, na ki necessarily us exact point se jahan application physically crash hui thi.

## 6.2 Offset aur Retention mein Difference

| Offset | Retention |
|---|---|
| Consumer ki reading position track karta hai | Messages kitni der available rahenge ye decide karta hai |
| Consumer group specific hota hai | Topic level par configured hota hai |
| Duplicate processing ka risk affect karta hai | Offline recovery ki availability affect karti hai |

## 6.3 `auto.offset.reset`

Agar valid committed offset available nahi hai, toh `auto.offset.reset` decide karta hai ki consumer kahan se start kare.

Common values:

- `earliest`: Available earliest offset se start.
- `latest`: New messages se start.

Ye setting existing valid committed offset ko normally override nahi karti.

---

# 7. At-Least-Once Delivery and Duplicate Events

## 7.1 Duplicate Event kaise aa sakta hai?

Scenario:

1. App2 ne Product 101 invalidation event receive kiya.
2. App2 ne Caffeine cache se Product 101 evict kar diya.
3. App2 offset commit karne se pehle crash ho gaya.
4. App2 restart hua.
5. Kafka ne last committed offset se event dobara deliver kar diya.

Isse duplicate delivery kehte hain.

## 7.2 Kya duplicate cache eviction dangerous hai?

Nahi.

Example:

```java
cacheManager.getCache("products").evict(101L);
```

First execution:
- Product 101 cache se remove ho gaya.

Second execution:
- Product 101 already absent hai.
- Additional harmful effect nahi hoga.

Ye operation naturally idempotent hai.

## 7.3 Idempotency kya hai?

Ek operation ko multiple times execute karne par final business result same rehna idempotency kehlata hai.

Example:

```text
evict(Product 101)
evict(Product 101)
evict(Product 101)
```

Final result: Product 101 cache mein absent rahega.

Lekin har operation naturally idempotent nahi hota.

Example:

```java
// Har event par ₹100 credit karo.
account.setBalance(account.getBalance() + 100);
```

Agar same event do baar process hua, toh ₹200 credit ho sakta hai.

Financial operations mein duplicate processing dangerous hai.

---

# 8. Idempotency Key and Processed Events Table

## 8.1 Problem

Kafka consumer ko same payment event multiple times mil sakta hai.

Humein ensure karna hai ki business operation sirf ek baar execute ho.

Solution: Unique Event ID / Idempotency Key.

Example event:

```json
{
  "eventId": "EVT-1001",
  "eventType": "ORDER_PAYMENT_COMPLETED",
  "orderId": 501,
  "amount": 1000
}
```

`eventId` ko idempotency key bana sakte hain.

## 8.2 Processed Events Table

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Example:

| event_id | processed_at |
|---|---|
| EVT-1001 | 2026-12-07 10:00:00 |

## 8.3 Consumer Flow

1. Kafka event receive hua.
2. Database mein event ID check karo.
3. Agar event already processed hai, duplicate ignore karo.
4. Agar event new hai, business operation execute karo.
5. Processed event record save karo.

Pseudo-code:

```java
@Transactional
public void processPaymentEvent(PaymentEvent event) {

    // Check karo ki event pehle process hua hai ya nahi.
    if (processedEventRepository.existsById(event.eventId())) {
        return;
    }

    // Customer account mein amount credit karo.
    accountRepository.credit(
        event.customerId(),
        event.amount()
    );

    // Event ko processed mark karo.
    processedEventRepository.save(
        new ProcessedEvent(event.eventId())
    );
}
```

**Production requirement:**

Business operation aur processed event record same database transaction mein hone chahiye.

Saath hi:
- `event_id` par UNIQUE constraint honi chahiye.
- Concurrent duplicate deliveries ko handle karna chahiye.
- Duplicate insert ki situation mein transaction rollback aur safe duplicate handling honi chahiye.

Sirf application-level `existsById()` check enough nahi hai, kyunki do concurrent consumers check ke baad simultaneously operation execute kar sakte hain.

---

# 9. Dual Write Problem

## 9.1 Problem Statement

MiniShop mein Product 101 ka price ₹500 se ₹600 update hota hai.

Application ko do independent systems mein write karna hai:

1. PostgreSQL mein product update.
2. Kafka mein cache invalidation event publish.

Normal flow:

```text
Admin updates Product
        |
        v
PostgreSQL UPDATE
        |
        v
Kafka Event Publish
        |
        v
Other instances invalidate cache
```

Problem ye hai ki PostgreSQL aur Kafka ke beech default atomic transaction nahi hoti.

## 9.2 Failure Scenario

1. PostgreSQL update successful.
2. Product price ₹600 save ho gaya.
3. Kafka temporarily DOWN tha.
4. Kafka event publish failed.
5. Application retry karne se pehle crash ho gayi.

Result:

- PostgreSQL mein ₹600.
- Kafka mein invalidation event nahi.
- App2 aur App3 mein stale ₹500.

Ye Dual Write Problem hai.

## 9.3 Kya sirf Retry enough hai?

Nahi.

Agar retry application ki memory mein scheduled thi aur application retry se pehle crash ho gayi, toh retry execute nahi hogi.

Humein event ko database mein durably store karna hoga.

---

# 10. Transactional Outbox Pattern

## 10.1 Basic Idea

Transactional Outbox Pattern mein product update aur event creation ek hi PostgreSQL transaction mein execute hote hain.

Additional table:

```text
outbox_events
```

Single database transaction:

```text
BEGIN TRANSACTION

1. UPDATE products
   SET price = 600
   WHERE id = 101;

2. INSERT INTO outbox_events
   (event_id, event_type, payload, status)
   VALUES
   ('EVT-101', 'PRODUCT_CACHE_INVALIDATED',
    '{"productId":101}', 'PENDING');

COMMIT
```

**Important:** Dono operations same database transaction mein hain.

Isliye:
- Dono commit honge.
- Ya dono rollback honge.

## 10.2 Outbox Table Example

```sql
CREATE TABLE outbox_events (
    id BIGSERIAL PRIMARY KEY,
    event_id VARCHAR(100) UNIQUE NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    published_at TIMESTAMP
);
```

Example records:

| Event ID | Product ID | Status |
|---|---:|---|
| EVT-101 | 101 | PENDING |
| EVT-102 | 102 | PENDING |
| EVT-103 | 103 | PUBLISHED |

## 10.3 Outbox Recovery

Scenario:

1. Product price ₹600 update hua.
2. Outbox event PENDING save hua.
3. Database transaction commit ho gayi.
4. Application crash ho gayi.
5. Kafka abhi DOWN hai.

Event lost nahi hua.

Kyunki event PostgreSQL ki outbox table mein durably saved hai.

Application restart hone ke baad background publisher pending event recover karke Kafka mein publish kar sakta hai.

**Core guarantee:** Product update aur outbox event creation atomic hain. Kafka publishing baad mein retry ho sakti hai.

Outbox pattern PostgreSQL aur Kafka ko ek distributed atomic transaction mein convert nahi karta.

---

# 11. Outbox Publishing Flow

```text
Admin updates Product
        |
        v
PostgreSQL Transaction
        |
        +---- UPDATE products
        |
        +---- INSERT outbox_events (PENDING)
        |
        v
       COMMIT
        |
        v
Background Publisher
        |
        v
Read PENDING Events
        |
        v
Publish to Kafka
        |
        v
Kafka Acknowledgement
        |
        v
Update Outbox Status
        |
        v
PUBLISHED
```

---

# 12. Duplicate Publishing in Outbox

## 12.1 Failure Scenario

1. Publisher ne event Kafka mein publish kiya.
2. Kafka ne acknowledgement de diya.
3. Publisher `PUBLISHED` status update karne se pehle crash ho gaya.
4. PostgreSQL transaction rollback hui.
5. Lock release hua.
6. Another publisher ne same PENDING event fetch kiya.
7. Same event Kafka mein dobara publish ho gaya.

Result: Kafka mein duplicate messages.

**Important:** Kafka Idempotent Producer feature publisher retries ke kuch duplicate-write scenarios ko handle karta hai. Lekin separate publishers ke same business event ko automatically deduplicate nahi karta.

Same `eventId` hone se Kafka automatically messages remove nahi karta.

Isliye consumer idempotency zaroori hai.

---

# 13. Kafka Acknowledgement Lost Scenario

Scenario:

1. Publisher Kafka ko event send karta hai.
2. Kafka event successfully store kar leta hai.
3. Network failure ki wajah se acknowledgement publisher tak nahi pahunchti.
4. Publisher ko confirm nahi hota ki event publish hua ya nahi.
5. Publisher retry karta hai.
6. Duplicate publish hone ka risk hota hai.

Solution:

- Retry publishing.
- Stable event ID maintain karo.
- Consumer side par idempotency implement karo.

**Important:** Network timeout ka matlab ye nahi ki Kafka ne event store nahi kiya.

---

# 14. Polling Publisher

## 14.1 Polling Publisher kya hai?

Polling Publisher ek background process hai jo fixed interval par PostgreSQL ki outbox table check karta hai.

Example:

```text
Every 5 seconds:
    Fetch PENDING events
    Publish events to Kafka
    Mark successful events as PUBLISHED
```

Example SQL:

```sql
SELECT *
FROM outbox_events
WHERE status = 'PENDING'
ORDER BY created_at
LIMIT 100;
```

Ye maximum 100 pending events fetch karega.

## 14.2 Polling Publisher Architecture

```text
PostgreSQL Outbox Table
          |
          v
Polling Publisher
          |
          v
Fetch PENDING Events
          |
          v
Kafka Publish
          |
          v
Update Status = PUBLISHED
```

## 14.3 Polling Publisher Problems

### Problem A: Unnecessary Database Queries

Agar 10,000 baar polling hui aur koi pending event nahi tha, toh unnecessary queries execute hongi.

### Problem B: Multiple Publishers

Agar do publishers same pending event fetch kar lein, toh dono Kafka mein same event publish kar sakte hain.

### Problem C: Processing Delay

Agar polling interval 5 seconds hai, toh event publish hone mein delay ho sakta hai.

### Problem D: Publisher Crash

Publisher event claim karne ke baad crash ho sakta hai.

Isliye recovery mechanism chahiye.

---

# 15. Database Locks

## 15.1 Kya Database mein bhi Locks hote hain?

Haan.

PostgreSQL mein locks hote hain jo concurrent transactions ko coordinate karne mein help karte hain.

Java locks aur database locks mein difference:

| Java Lock | Database Lock |
|---|---|
| JVM memory mein hota hai | Database server manage karta hai |
| JVM process ke andar coordination | Multiple applications/processes ke beech coordination |
| `synchronized`, `ReentrantLock` | `FOR UPDATE`, `FOR SHARE` |

Database lock ki help se multiple Spring Boot instances ke concurrent database operations coordinate kiye ja sakte hain.

## 15.2 Row-Level Lock

Maan lo outbox table:

| id | event_id | status |
|---:|---|---|
| 1 | EVT-101 | PENDING |
| 2 | EVT-102 | PENDING |

Publisher 1 EVT-101 ko lock karta hai.

```sql
BEGIN;

SELECT *
FROM outbox_events
WHERE id = 1
FOR UPDATE;

COMMIT;
```

`FOR UPDATE` selected row par row-level lock acquire karta hai.

Lock transaction ke end tak rehta hai:
- COMMIT
- ROLLBACK

## 15.3 FOR UPDATE SKIP LOCKED

Multiple publishers ko same event claim karne se rokne ke liye PostgreSQL mein `FOR UPDATE SKIP LOCKED` use kar sakte hain.

```sql
BEGIN;

SELECT *
FROM outbox_events
WHERE status = 'PENDING'
ORDER BY created_at
LIMIT 100
FOR UPDATE SKIP LOCKED;

COMMIT;
```

Meaning:

- `BEGIN`: Transaction start.
- `SELECT`: Rows read karo.
- `WHERE status = 'PENDING'`: Sirf pending rows.
- `ORDER BY created_at`: Oldest events first.
- `LIMIT 100`: Maximum 100 rows.
- `FOR UPDATE`: Selected rows lock karo.
- `SKIP LOCKED`: Already locked rows ko skip karo.
- `COMMIT`: Transaction end aur locks release.

**Important:** Ye query sirf rows lock aur select karti hai. Actual production publisher ko selected rows ko claim karna bhi hoga, jaise `PROCESSING` status, `locked_by` ya `locked_until` update karke.

## 15.4 Two Publishers Example

Publisher 1:
- EVT-101 lock karta hai.

Publisher 2:
- Same query execute karta hai.
- EVT-101 already locked hai.
- `SKIP LOCKED` us row ko skip kar deta hai.
- Publisher 2 doosri available rows process kar sakta hai.

## 15.5 Complete Claiming Flow

Recommended simplified approach:

1. Short database transaction start karo.
2. `FOR UPDATE SKIP LOCKED` se pending rows select karo.
3. Selected rows ko `PROCESSING` mark karo.
4. Transaction commit karo.
5. Kafka mein publish karo.
6. Acknowledgement ke baad `PUBLISHED` mark karo.
7. Failure par retry ya lease-based recovery implement karo.

**Important:** Kafka network call ko long-running database transaction ke andar rakhna generally avoid karna chahiye.

---

# 16. Database Lock Release and Crash Recovery

## Scenario A: Publisher 1 ne lock liya, phir crash ho gaya

1. Publisher 1 ne EVT-101 lock kiya.
2. Transaction open thi.
3. Publisher 1 crash ho gaya.
4. PostgreSQL connection termination detect karta hai.
5. Incomplete transaction rollback hoti hai.
6. Locks release ho jaate hain.
7. Publisher 2 future mein event claim kar sakta hai.

Exact release timing connection termination detect hone par depend karti hai.

## Scenario B: Publisher 1 ne sirf COMMIT kiya

Agar status update nahi kiya:

- Lock release ho jayega.
- Event abhi bhi PENDING hoga.
- Publisher 2 dobara query karega toh event mil sakta hai.

## Scenario C: Publisher 1 ne PUBLISHED mark karke COMMIT kiya

- Lock release ho jayega.
- Status PUBLISHED hai.
- Publisher 2 ki PENDING query event ko select nahi karegi.

## Scenario D: Publisher 1 ne Kafka mein publish kiya, status update se pehle crash ho gaya

- Kafka mein event already available hai.
- Outbox status PENDING reh sakta hai.
- Lock release hone ke baad Publisher 2 same event dobara publish kar sakta hai.
- Duplicate event ka risk rahega.
- Consumer idempotency se duplicate business effect prevent karega.

---

# 17. Polling Publisher – Failure Recovery Requirements

Production implementation mein sirf `FOR UPDATE SKIP LOCKED` enough nahi hai.

Additional mechanisms:

1. Event claim status: `PROCESSING`.
2. Claim owner: `locked_by`.
3. Claim expiry: `locked_until`.
4. Retry count.
5. Last error details.
6. Maximum retry policy.
7. Failed events ke liye dead-letter/manual recovery strategy.
8. Published events ki cleanup/retention strategy.

Agar publisher claim karne ke baad crash ho jaye, toh expired lease wale events ko doosra publisher reclaim kar sake.

---

# 18. Polling Publisher vs CDC

Transactional Outbox ko publish karne ke do common approaches hain.

## 18.1 Polling Publisher

Background scheduler periodically PostgreSQL outbox table check karta hai.

Advantages:
- Simple architecture.
- Direct SQL/JPA implementation.
- Additional CDC infrastructure mandatory nahi.
- Small and medium workloads ke liye practical.

Disadvantages:
- Repeated database queries.
- Polling delay.
- Multiple publishers ke liye row claiming and locking.
- Polling load.

## 18.2 CDC – Change Data Capture

CDC database changes ko capture karta hai.

Common example: Debezium PostgreSQL ke Write-Ahead Log (WAL) se committed database changes capture kar sakta hai.

Flow:

```text
PostgreSQL Transaction
        |
        v
Products + Outbox Insert
        |
        v
PostgreSQL WAL
        |
        v
Debezium
        |
        v
Kafka
        |
        v
Consumers
```

Advantages:
- Periodic polling ki zaroorat nahi.
- Efficient event change capture.
- Large event-driven architectures mein useful.

Disadvantages:
- Additional infrastructure.
- Debezium configuration and operations.
- Connector monitoring and recovery.
- Schema evolution aur operational complexity.

## 18.3 Comparison

| Factor | Polling Publisher | CDC / Debezium |
|---|---|---|
| Event discovery | SQL polling | WAL changes |
| Database queries | Periodic queries | WAL-based capture |
| Complexity | Lower | Higher |
| Infrastructure | Scheduler + DB | CDC connector |
| Scaling | Claiming/locking required | Connector architecture |
| Best fit | Simpler workloads | Larger event-driven systems |

**Important:** CDC bhi duplicate delivery aur recovery scenarios se completely free nahi hai. Consumers ko idempotent rakhna useful hai.

---

# 19. Important Production Concepts – Quick Revision

| Concept | Main Responsibility |
|---|---|
| Caffeine | Local in-memory cache |
| Kafka | Distributed event streaming |
| Consumer Group | Consumer coordination |
| Partition | Message ordering and parallelism unit |
| Retention | Message availability duration |
| Offset | Consumer reading position |
| At-least-once | Event may be delivered more than once |
| Idempotency | Duplicate execution se same final effect |
| Transactional Outbox | DB update + event creation atomic |
| Polling Publisher | Pending events Kafka mein publish |
| Database Lock | Concurrent database access coordination |
| `FOR UPDATE` | Selected rows lock |
| `SKIP LOCKED` | Already locked rows skip |
| CDC | Database changes capture |

---

# 20. Interview Questions and Answers

## Q1. Why is local cache invalidation difficult in a multi-instance application?

**Answer:**

Each application instance maintains its own local in-memory cache. Updating the cache in one instance does not automatically update other instances.

A broadcast mechanism such as Kafka or Redis Pub/Sub can distribute invalidation events to other instances.

## Q2. What is the difference between the same and different Kafka consumer groups?

**Answer:**

Consumers in the same group share partition assignments and load-balance message consumption.

Different consumer groups independently consume messages from the same topic, which enables fan-out processing.

## Q3. Can two consumers in the same group consume the same partition simultaneously?

**Answer:**

No. A partition is assigned to at most one consumer within a consumer group at a time. However, one consumer can consume multiple partitions.

## Q4. What happens if a Kafka consumer remains offline?

**Answer:**

If messages are still available within the topic retention period and the consumer has a valid committed offset, it can resume consumption after restarting.

If messages have expired, they cannot be recovered from that topic.

## Q5. What is a Kafka consumer offset?

**Answer:**

An offset represents a message position in a partition. Kafka tracks committed offsets for each consumer group so that consumers can resume processing after restarts.

## Q6. Why can Kafka deliver duplicate messages?

**Answer:**

A consumer may process a message successfully but crash before committing its offset. When it restarts, Kafka can deliver the same message again.

This is one reason consumers must be designed to handle duplicate delivery.

## Q7. What is idempotency?

**Answer:**

Idempotency means executing the same operation multiple times produces the same final business result as executing it once.

For example, evicting the same cache key multiple times is naturally idempotent.

## Q8. How do you prevent duplicate payment processing?

**Answer:**

Use a unique event ID or idempotency key and maintain a processed-events table with a unique constraint.

The business operation and processed-event record should be committed in the same database transaction.

## Q9. What is the Dual Write Problem?

**Answer:**

The Dual Write Problem occurs when an application needs to write to two independent systems, such as PostgreSQL and Kafka.

One operation may succeed while the other fails, causing inconsistency.

## Q10. What is the Transactional Outbox Pattern?

**Answer:**

Transactional Outbox solves the dual-write problem by saving the business data and the corresponding event in an outbox table within the same database transaction.

A separate publisher later reads pending events and publishes them to Kafka.

## Q11. Does Transactional Outbox guarantee exactly-once Kafka publishing?

**Answer:**

No. A publisher may successfully publish an event to Kafka but crash before marking the outbox record as published.

The event can be published again after recovery. Therefore, consumers should support idempotent processing.

## Q12. What happens if Kafka is DOWN after a database update?

**Answer:**

With Transactional Outbox, the event is already stored in PostgreSQL as a pending record. The publisher can retry after Kafka becomes available.

## Q13. What is a Polling Publisher?

**Answer:**

A Polling Publisher periodically queries the outbox table for pending events, publishes them to Kafka, and marks successfully published records.

## Q14. What is `SELECT FOR UPDATE`?

**Answer:**

It acquires row-level locks on selected rows until the current transaction ends. It is used to coordinate concurrent transactions.

## Q15. What is `SKIP LOCKED`?

**Answer:**

`SKIP LOCKED` skips rows that are already locked by other transactions instead of waiting for them.

It is useful for implementing multiple concurrent background workers.

## Q16. What happens to database locks when a transaction crashes?

**Answer:**

When PostgreSQL detects that the connection has terminated, it rolls back the incomplete transaction and releases its locks.

## Q17. Does Kafka automatically deduplicate events with the same event ID?

**Answer:**

No. Kafka does not automatically deduplicate arbitrary business events based on an application-provided event ID.

Kafka's idempotent producer handles specific producer retry scenarios, while application-level consumer idempotency handles duplicate business effects.

## Q18. What is the difference between Polling Publisher and CDC?

**Answer:**

Polling Publisher periodically queries the outbox table. CDC captures committed database changes, commonly through the database WAL using tools such as Debezium.

Polling is simpler, while CDC can provide a more scalable event-capture architecture with additional operational complexity.

---

# 21. Practical Failure Scenarios and Answers

## Scenario 1 – App2 is DOWN for 2 hours

Kafka retention is 7 days.

**Question:** Will App2 receive the invalidation event after restarting?

**Answer:** Yes, provided the event is still retained and the consumer group has a suitable committed offset.

## Scenario 2 – App2 is DOWN for 10 days

Kafka retention is 7 days.

**Question:** Will App2 receive the old event after restarting?

**Answer:** No. The event may have expired and been deleted by Kafka retention policy.

## Scenario 3 – Cache eviction succeeded but offset commit failed

**Question:** What happens after restart?

**Answer:** Kafka may deliver the event again. Repeated cache eviction is safe because eviction is naturally idempotent.

## Scenario 4 – Payment credit succeeded but offset commit failed

**Question:** Can the customer receive duplicate credit?

**Answer:** Yes, unless application-level idempotency prevents duplicate business processing.

Use an event ID, processed-events table, unique constraint, and transaction.

## Scenario 5 – PostgreSQL update succeeds but Kafka publish fails

**Question:** What is the problem?

**Answer:** Database and event state become inconsistent. Other application instances may continue serving stale cache data.

Use Transactional Outbox.

## Scenario 6 – Application crashes after saving the outbox event

**Question:** Is the event lost?

**Answer:** No. If the database transaction committed, the event remains in the outbox table and can be recovered by the publisher.

## Scenario 7 – Kafka publish succeeds but outbox status update fails

**Question:** What happens?

**Answer:** The outbox event may remain PENDING and be published again. Duplicate delivery is possible, so the consumer must be idempotent.

## Scenario 8 – Two publishers fetch the same pending event

**Question:** How can this be prevented?

**Answer:** Use PostgreSQL row-level locking with `FOR UPDATE SKIP LOCKED` and an event-claiming mechanism such as PROCESSING status or a lease.

## Scenario 9 – Publisher crashes after locking a row

**Question:** What happens to the lock?

**Answer:** After PostgreSQL detects connection termination, it rolls back the incomplete transaction and releases its locks.

Another publisher can then claim the event, provided it remains eligible for processing.

## Scenario 10 – Publisher 1 publishes an event but acknowledgement is lost

**Question:** What should the publisher do?

**Answer:** Retry according to the retry policy. Kafka may already have stored the event, so duplicate publishing is possible. Consumer idempotency prevents duplicate business effects.

---

# 22. Final Architecture – MiniShop

```text
                   ADMIN
                     |
                     v
                APP INSTANCE 1
                     |
                     v
             POSTGRESQL TRANSACTION
                     |
             +-------+-------+
             |               |
             v               v
        PRODUCTS TABLE   OUTBOX TABLE
             |               |
             |           PENDING
             |               |
             |               v
             |       POLLING PUBLISHER
             |               |
             |               v
             |             KAFKA
             |               |
             |       +-------+-------+
             |       |       |       |
             |       v       v       v
             |      APP1    APP2    APP3
             |       |       |       |
             |       v       v       v
             |     CACHE   CACHE   CACHE
             |       |       |       |
             |       +-------+-------+
             |               |
             |         CACHE EVICTION
             |
             v
          DATABASE
```

### Reliability mechanisms

- PostgreSQL transaction: Product update and outbox event creation atomic.
- Outbox: Event persistence and recovery.
- Polling Publisher: Retry pending events.
- Database locking: Coordinate multiple publishers.
- Kafka: Distribute events.
- Consumer offset: Resume consumption.
- Idempotent Consumer: Prevent duplicate business effects.
- Retention: Control message availability.

---

# 23. Learning Status

| Subtopic | Current Status |
|---|---|
| Kafka Producer, Broker, Topic, Consumer | Theory understood |
| Kafka cache invalidation | Theory checkpoint passed |
| Same vs different consumer groups | Understood |
| Partitions and consumer assignment | Fundamentals understood |
| Retention | Understood |
| Consumer offsets | Fundamentals understood |
| Offline consumer recovery | Fundamentals understood |
| Duplicate event delivery | Understood |
| Idempotency fundamentals | Understood |
| Dual Write Problem | Understood |
| Transactional Outbox fundamentals | Understood |
| Outbox duplicate publishing | Understood |
| Polling Publisher | Theory in progress |
| Database locks | Introduction understood |
| `FOR UPDATE SKIP LOCKED` | Fundamentals in progress |
| CDC / Debezium comparison | Introduction covered |
| Spring Boot + Kafka implementation | Pending |
| Outbox practical implementation | Pending |
| Failure simulations | Pending |
| Final interview evaluation | Pending |

**Important:** Theory understanding does not mean practical completion. These topics will be marked complete only after implementation and relevant failure testing.

---

# 24. Key Takeaways

1. Caffeine is local to each JVM. Multiple instances need cache invalidation events.
2. Same Kafka consumer group is for load balancing, not broadcast.
3. Different consumer groups independently consume the same topic events.
4. Kafka retention determines how long messages remain available.
5. Consumer offsets determine where a consumer group resumes.
6. Kafka can redeliver events, so consumers should handle duplicates.
7. Cache eviction is naturally idempotent.
8. Financial operations require explicit idempotency.
9. Transactional Outbox solves the database/Kafka dual-write problem.
10. Polling Publisher can publish an outbox event more than once.
11. PostgreSQL row locks coordinate concurrent publishers.
12. `FOR UPDATE SKIP LOCKED` helps workers claim different rows.
13. Kafka Idempotent Producer does not automatically deduplicate arbitrary business events.
14. Consumer idempotency protects business operations from duplicate effects.
15. CDC is an alternative to polling for capturing outbox changes.

**Core production principle:**

Reliable distributed systems should assume that messages may be delayed, redelivered, or processed more than once. Design the producer, publisher, and consumer so that failures can be recovered without creating duplicate business effects.


# Transactional Outbox – Polling Publisher: Production-Level Design & Failure Handling

**Project:** MiniShop  
**Concept:** 5 – Caching  
**Section:** 5.19 – Transactional Outbox Pattern  
**Scope:** Atomic Event Claiming to Production Failure Scenarios

---

# 1. Recap: Transactional Outbox Architecture

Transactional Outbox Pattern ka purpose PostgreSQL aur Kafka ke beech Dual Write Problem solve karna hai.

Maan lo Admin Product 101 ka price ₹500 se ₹600 update karta hai.

Application ko do operations perform karne hain:

1. PostgreSQL mein product update.
2. Kafka mein cache invalidation event publish.

Agar PostgreSQL update successful ho jaye lekin Kafka publish fail ho jaye, toh other application instances stale cache serve kar sakte hain.

Transactional Outbox solution:

- Product update.
- Outbox event insert.
- Dono same PostgreSQL transaction mein.

```text
Admin
  |
  v
Spring Boot Application
  |
  v
PostgreSQL Transaction
  |
  +---- UPDATE products
  |
  +---- INSERT outbox_events
  |
  v
COMMIT
  |
  v
Polling Publisher
  |
  v
Kafka
  |
  +------ App1
  |
  +------ App2
  |
  +------ App3
```

**Important:** Product update aur outbox event creation atomic hain. Kafka publishing asynchronous process hai.

---

# 2. Outbox Table – Production-Level Structure

Basic outbox table mein ye columns ho sakte hain:

```sql
CREATE TABLE outbox_events (

    -- Unique database row ID.
    id BIGSERIAL PRIMARY KEY,

    -- Unique business event ID.
    event_id VARCHAR(100) UNIQUE NOT NULL,

    -- Event ka type.
    event_type VARCHAR(100) NOT NULL,

    -- Actual event payload.
    payload JSONB NOT NULL,

    -- Current processing status.
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',

    -- Event creation timestamp.
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Successful Kafka publishing timestamp.
    published_at TIMESTAMP,

    -- Publisher instance which claimed the event.
    locked_by VARCHAR(100),

    -- Claim expiry timestamp.
    locked_until TIMESTAMP,

    -- Total retry attempts.
    retry_count INTEGER NOT NULL DEFAULT 0,

    -- Last failure reason.
    last_error TEXT
);
```

Possible statuses:

| Status | Meaning |
|---|---|
| PENDING | Event publish hone ke liye ready hai |
| PROCESSING | Publisher ne event claim kiya hai |
| PUBLISHED | Kafka publishing successful |
| FAILED | Retry policy exhausted ya permanent failure |

---

# 3. Problem: Multiple Publishers Same Event Fetch Kar Sakte Hain

Maan lo do polling publishers running hain:

- Publisher 1
- Publisher 2

Outbox table:

| Event ID | Status |
|---|---|
| EVT-101 | PENDING |
| EVT-102 | PENDING |
| EVT-103 | PENDING |

Agar dono publishers simple query execute karein:

```sql
SELECT *
FROM outbox_events
WHERE status = 'PENDING'
LIMIT 100;
```

Toh dono same events fetch kar sakte hain.

Result:

- Publisher 1 → EVT-101
- Publisher 2 → EVT-101

Dono same event Kafka mein publish kar sakte hain.

**Problem:** Duplicate publishing.

Solution: Atomic Event Claiming + Database Row Locks.

---

# 4. Atomic Event Claiming

## 4.1 Additional Columns

Publisher ownership aur lease maintain karne ke liye:

```sql
ALTER TABLE outbox_events
ADD COLUMN locked_by VARCHAR(100),
ADD COLUMN locked_until TIMESTAMP,
ADD COLUMN retry_count INTEGER NOT NULL DEFAULT 0;
```

Column responsibilities:

| Column | Responsibility |
|---|---|
| locked_by | Event kis publisher ne claim kiya |
| locked_until | Claim kab expire hoga |
| retry_count | Event kitni baar retry hua |

## 4.2 Atomic Claiming Query

```sql
-- Pending events select karo aur same transaction mein claim karo.
WITH selected_events AS (

    SELECT id
    FROM outbox_events

    -- Sirf pending events select karo.
    WHERE status = 'PENDING'

    -- Oldest events first.
    ORDER BY created_at

    -- Maximum 100 events.
    LIMIT 100

    -- Already locked rows ko skip karo.
    FOR UPDATE SKIP LOCKED
)

-- Selected events ka status update karo.
UPDATE outbox_events

SET status = 'PROCESSING',

    -- Publisher identity save karo.
    locked_by = 'publisher-1',

    -- 2 minutes ki lease.
    locked_until = CURRENT_TIMESTAMP + INTERVAL '2 minutes'

WHERE id IN (
    SELECT id FROM selected_events
)

-- Claimed records return karo.
RETURNING *;
```

Selection aur claiming ek hi database transaction/statement mein hota hai.

Publisher 1 ne EVT-101 aur EVT-102 claim kar liye.

Ab unka status `PROCESSING` ho jayega.

Publisher 2 ki query un events ko `PENDING` condition ki wajah se select nahi karegi.

---

# 5. PostgreSQL Locks – Important Understanding

## 5.1 Database mein Locks Hote Hain?

Haan. PostgreSQL concurrency control ke liye locks use karta hai.

Java locks aur database locks different hote hain.

| Java Lock | Database Lock |
|---|---|
| JVM memory mein | Database server mein |
| Ek JVM process ke andar coordination | Multiple applications ke beech coordination |
| `synchronized`, `ReentrantLock` | `FOR UPDATE`, `FOR SHARE` |

## 5.2 SELECT FOR UPDATE

```sql
BEGIN;

SELECT *
FROM outbox_events
WHERE id = 1
FOR UPDATE;

COMMIT;
```

Explanation:

- `BEGIN`: Transaction start.
- `SELECT`: Row read.
- `FOR UPDATE`: Selected row lock.
- `COMMIT`: Transaction finish aur lock release.

Row lock transaction ke end tak rehta hai.

## 5.3 SKIP LOCKED

```sql
SELECT *
FROM outbox_events
WHERE status = 'PENDING'
ORDER BY created_at
LIMIT 100
FOR UPDATE SKIP LOCKED;
```

`SKIP LOCKED` ka meaning hai:

Agar koi row doosri transaction ke through already locked hai, toh current query us row ka wait nahi karegi. Usko skip karke doosri available rows process kar sakti hai.

## 5.4 Two Publishers Example

| Event | Publisher 1 | Publisher 2 |
|---|---|---|
| EVT-101 | Locked | Skipped |
| EVT-102 | Locked | Skipped |
| EVT-103 | Not selected | Locked |

Isse multiple publishers different events process kar sakte hain.

**Important:** `FOR UPDATE SKIP LOCKED` sirf concurrency coordination deta hai. Robust implementation mein rows ko `PROCESSING` mark karke claim commit karna bhi zaroori hai.

---

# 6. Complete Polling Publisher Flow

Recommended simplified lifecycle:

```text
1. Fetch PENDING Events
          |
          v
2. Lock Selected Rows
          |
          v
3. Mark PROCESSING
          |
          v
4. Save Publisher Identity
          |
          v
5. Set Lease Expiry
          |
          v
6. COMMIT Database Transaction
          |
          v
7. Publish to Kafka
          |
          v
8. Wait for Kafka Acknowledgement
          |
          v
9. Mark PUBLISHED
          |
          v
10. Clear Publisher Lock
```

**Important:** Kafka network call ko database row-lock transaction ke andar long time tak hold nahi karna chahiye.

Database claim transaction short rakho.

---

# 7. Mark Event as PUBLISHED

Kafka acknowledgement successfully milne ke baad:

```sql
-- Successfully published event ko complete mark karo.
UPDATE outbox_events

SET status = 'PUBLISHED',

    -- Publishing completion time.
    published_at = CURRENT_TIMESTAMP,

    -- Claim information clear karo.
    locked_by = NULL,
    locked_until = NULL

WHERE event_id = 'EVT-101'

-- Ensure only current owner updates the claimed event.
AND locked_by = 'publisher-1'

-- Ensure event is still in processing state.
AND status = 'PROCESSING';
```

Publisher ownership check karna useful hai, especially lease expiry aur reclaim scenarios mein.

---

# 8. Lease Expiry and Crash Recovery

## 8.1 Lease kya hai?

Lease ek limited time ke liye event-processing ownership hoti hai.

Example:

Publisher 1 ne EVT-101 claim kiya.

```text
locked_by    = publisher-1
locked_until = 12:02 PM
status       = PROCESSING
```

Agar Publisher 1 crash ho gaya aur lease expire ho gayi, toh event reclaim kiya ja sakta hai.

## 8.2 Expired Event Recovery

```sql
-- Expired processing events ko retry ke liye available karo.
UPDATE outbox_events

SET status = 'PENDING',
    locked_by = NULL,
    locked_until = NULL,

    -- Retry attempt increment karo.
    retry_count = retry_count + 1

WHERE status = 'PROCESSING'

-- Sirf expired leases recover karo.
AND locked_until < CURRENT_TIMESTAMP;
```

**Production note:** Real implementation mein recovery query concurrent workers, ownership checks, retry limits aur lease timing ko carefully handle karegi.

## 8.3 Lease Expiry ka Risk

Maan lo:

- Publisher 1 ne event claim kiya.
- Kafka publishing mein 3 minutes lag gaye.
- Lease sirf 2 minutes ki thi.
- Lease expire ho gayi.
- Publisher 2 ne event reclaim kar liya.
- Publisher 1 bhi publish complete kar deta hai.

Ab duplicate publishing possible hai.

Possible protections:

- Reasonable lease duration.
- Lease renewal/heartbeat.
- Ownership/fencing token.
- Consumer idempotency.

**Important:** Lease duplicate publishing ko completely eliminate nahi karti. Consumer idempotency ab bhi required hai.

---

# 9. Production Failure Scenario – Kafka Publish Successful, Status Update Failed

Sequence:

1. Publisher 1 ne EVT-101 claim kiya.
2. Kafka ko event send kiya.
3. Kafka ne event store kar liya.
4. Kafka acknowledgement publisher ko mil gaya.
5. Publisher 1 `PUBLISHED` update karne se pehle crash ho gaya.
6. Outbox record PROCESSING ya recovery ke baad PENDING reh gaya.
7. Publisher 2 event dobara publish kar sakta hai.

Result:

Kafka mein duplicate event.

Solution:

- Stable event ID.
- Consumer-side idempotency.
- Processed events table.
- Unique constraint.
- Business operation + processed record same database transaction.

---

# 10. Retry with Exponential Backoff

## 10.1 Problem

Kafka continuously unavailable hai.

Publisher har second retry karta rahe toh unnecessary load create hoga.

Solution: Exponential Backoff.

Example:

| Attempt | Wait |
|---|---:|
| 1 | 1 second |
| 2 | 2 seconds |
| 3 | 4 seconds |
| 4 | 8 seconds |
| 5 | 16 seconds |
| 6 | 32 seconds |

Maximum retry delay, for example, 60 seconds set ki ja sakti hai.

## 10.2 Jitter

Agar 100 publishers ek saath retry karenge, toh Kafka par sudden load aa sakta hai.

Jitter retry delay mein random variation add karta hai.

Example:

| Publisher | Calculated Delay | Actual Delay |
|---|---:|---:|
| P1 | 8 sec | 7 sec |
| P2 | 8 sec | 10 sec |
| P3 | 8 sec | 6 sec |

Isse saare publishers ek hi time par retry nahi karenge.

## 10.3 Retry Design

- Transient failures: Retry.
- Permanent invalid payload: Retry karne se solve nahi hoga; FAILED/DLQ strategy.
- Maximum attempts: Define karo.
- Last error: Store karo.
- Retry delay: Exponential backoff + jitter.
- Alerts: Repeated failures par monitoring.

---

# 11. Failed Events and Dead Letter Queue

## 11.1 Problem

Maan lo:

| Event | Status |
|---|---|
| EVT-101 | PUBLISHED |
| EVT-102 | Repeated failure |
| EVT-103 | PUBLISHED |

EVT-102 invalid payload ki wajah se repeatedly fail ho raha hai.

Agar is event ko unlimited retry karte rahenge, toh resources waste honge.

Solution:

- Retry limit.
- FAILED status.
- Error details.
- DLQ ya failed-event storage.
- Manual replay mechanism.

## 11.2 Example

| Event | Retry Count | Status |
|---|---:|---|
| EVT-101 | 0 | PUBLISHED |
| EVT-102 | 5 | FAILED |
| EVT-103 | 0 | PUBLISHED |

Failed event ko delete nahi karna chahiye bina recovery policy ke.

Uska payload aur error details investigation ke liye preserve karne chahiye.

**Important:** DLQ ek recovery mechanism hai, automatic problem solver nahi. Monitoring aur replay process bhi chahiye.

---

# 12. Per-Event Failure Handling

Maan lo:

- EVT-101 successfully publish hua.
- EVT-102 invalid payload ki wajah se fail hua.
- EVT-103 successfully publish ho sakta hai.

Kya EVT-102 ki failure ki wajah se EVT-101 aur EVT-103 ko bhi block karna chahiye?

Nahi, jab tak business ordering requirement aisa demand na kare.

Har event ka:
- Status.
- Retry count.
- Last error.
- Next retry time.

Independently maintain karna chahiye.

Example:

| Event | Status | Retry Count |
|---|---|---:|
| EVT-101 | PUBLISHED | 0 |
| EVT-102 | FAILED | 5 |
| EVT-103 | PUBLISHED | 0 |

Is approach ko per-event failure handling kehte hain.

---

# 13. Event Ordering

## 13.1 Problem

Product 101 ka price do baar update hua:

```text
EVT-101 -> Price ₹600
EVT-102 -> Price ₹700
```

Agar parallel publishers ki wajah se EVT-102 pehle aur EVT-101 baad mein publish hua, toh consumer ko old state ka event latest event ke baad mil sakta hai.

Cache invalidation-only events mein dono eviction operations usually harmless hain.

Lekin state-changing events mein incorrect ordering dangerous ho sakti hai.

## 13.2 Kafka Ordering Guarantee

Kafka message ordering guarantee partition ke andar deta hai.

Poore topic ke across global ordering guarantee nahi hoti.

## 13.3 Partition Key

Same Product ke events ko same partition mein route karne ke liye `productId` ko Kafka message key bana sakte hain.

Example:

```java
// Product ID ko Kafka message key banao.
kafkaTemplate.send(
    "product-events",
    String.valueOf(event.productId()),
    event
);
```

Agar Product 101 ke dono events same key use karte hain, toh woh same partition mein route honge.

## 13.4 Aggregate Version

Event mein version number include kar sakte hain:

```json
{
  "eventId": "EVT-102",
  "productId": 101,
  "version": 2,
  "price": 700
}
```

Consumer last processed version maintain kar sakta hai aur stale versions reject kar sakta hai.

**Important:** Same partition key ordering help karta hai, lekin multiple publishers ki concurrent publishing ko bhi correctly coordinate karna hoga. Partitioning alone outbox event order preserve karne ki complete guarantee nahi hai.

---

# 14. Polling Publisher vs CDC

Outbox events Kafka mein publish karne ke do common methods:

## 14.1 Polling Publisher

Background process periodically PostgreSQL outbox table query karta hai.

Advantages:
- Simple implementation.
- Direct SQL/JPA support.
- Additional CDC infrastructure mandatory nahi.

Disadvantages:
- Periodic database queries.
- Polling delay.
- Multiple publishers ke liye locking/claiming required.

## 14.2 CDC – Change Data Capture

CDC database changes capture karta hai.

Example: Debezium PostgreSQL WAL se committed changes capture karke Kafka mein publish kar sakta hai.

```text
PostgreSQL
    |
    v
WAL
    |
    v
Debezium
    |
    v
Kafka
    |
    v
Consumers
```

Advantages:
- Periodic polling ki zaroorat nahi.
- Database change capture.
- Large event-driven systems mein useful.

Disadvantages:
- Additional infrastructure.
- Connector monitoring.
- Operational complexity.
- Schema evolution management.

## 14.3 Comparison

| Feature | Polling | CDC |
|---|---|---|
| Event detection | SQL query | WAL changes |
| Infrastructure | Scheduler + DB | CDC connector |
| Complexity | Lower | Higher |
| Polling queries | Required | Not required |
| Operational overhead | Lower initially | Higher |
| Common use | Simpler workloads | Larger event-driven systems |

CDC use karne par bhi consumer idempotency aur recovery important rehte hain.

---

# 15. Complete Production Architecture

```text
                 ADMIN
                   |
                   v
             SPRING BOOT APP
                   |
                   v
          POSTGRESQL TRANSACTION
                   |
            +------+------+
            |             |
            v             v
         PRODUCTS      OUTBOX
          TABLE         TABLE
            |             |
            |          PENDING
            |             |
            |             v
            |      POLLING PUBLISHER
            |             |
            |      ATOMIC CLAIMING
            |             |
            |      DATABASE LOCKS
            |             |
            |             v
            |           KAFKA
            |             |
            |       +-----+-----+
            |       |     |     |
            |       v     v     v
            |      APP1  APP2  APP3
            |       |     |     |
            |       v     v     v
            |     CACHE CACHE CACHE
            |       |     |     |
            |       +-----+-----+
            |             |
            |       CACHE EVICTION
            |
            v
        POSTGRESQL
```

Reliability components:

- Transactional Outbox: Durable event creation.
- Polling Publisher: Event publishing.
- Database locks: Concurrent publisher coordination.
- Lease: Crash recovery.
- Exponential Backoff + Jitter: Retry control.
- FAILED/DLQ: Permanent failure handling.
- Kafka partition key: Per-key ordering.
- Idempotent Consumer: Duplicate business effect prevention.

---

# 16. Questions and Answers – Interview Preparation

## Q1. Why do multiple Polling Publishers need database locking?

**Answer:**

Multiple publishers may fetch the same pending event concurrently. Database row locking and `FOR UPDATE SKIP LOCKED` help them claim different rows without waiting on already locked rows.

## Q2. What is atomic event claiming?

**Answer:**

Atomic event claiming means selecting eligible outbox rows and changing their processing state within the same database transaction so that multiple publishers do not claim the same event simultaneously.

## Q3. What is the purpose of `locked_by`?

**Answer:**

It identifies which publisher instance owns the current event claim. It also helps validate ownership when updating the event's processing status.

## Q4. What is a lease in an Outbox Publisher?

**Answer:**

A lease is a time-limited ownership claim. If a publisher crashes and its lease expires, another publisher can reclaim the event.

## Q5. Can lease expiry cause duplicate publishing?

**Answer:**

Yes. If the first publisher is still processing after its lease expires, another publisher may reclaim and publish the same event. Lease renewal and consumer idempotency help manage this risk.

## Q6. Why should Kafka publishing happen outside the database lock transaction?

**Answer:**

Network calls can be slow or unavailable. Holding database locks during Kafka publishing increases lock duration and can reduce database concurrency.

A short transaction should claim events, commit, and then publish outside the transaction.

## Q7. What happens if a publisher crashes after claiming an event?

**Answer:**

The lease eventually expires. A recovery worker can make the event available for another publisher to claim.

## Q8. What is exponential backoff?

**Answer:**

It increases retry delays after consecutive failures, reducing unnecessary load on unavailable systems.

## Q9. Why use jitter with exponential backoff?

**Answer:**

Jitter randomizes retry delays so that multiple publishers do not retry simultaneously and create a traffic spike.

## Q10. What is a Dead Letter Queue?

**Answer:**

A DLQ stores messages or events that could not be successfully processed after the configured retry policy. It supports investigation and controlled recovery.

## Q11. Should one failed event block all other events?

**Answer:**

Not necessarily. Independent events should normally be handled independently, with per-event retry and failure tracking. If ordering is a business requirement, related events may need coordinated processing.

## Q12. How does Kafka maintain event ordering?

**Answer:**

Kafka guarantees ordering within a partition. Messages with the same key are routed to the same partition under the normal partitioning strategy.

## Q13. Does Kafka guarantee global ordering across partitions?

**Answer:**

No. Kafka does not provide global ordering across all partitions of a topic.

## Q14. What is the purpose of an aggregate version?

**Answer:**

It helps consumers identify stale or out-of-order events and reject events whose version is older than the last successfully applied version.

## Q15. What is the difference between Polling Publisher and CDC?

**Answer:**

Polling Publisher periodically queries an outbox table. CDC captures committed database changes, often through the database WAL using tools such as Debezium.

---

# 17. Failure Scenarios and Correct Answers

## Scenario 1 – Two publishers fetch the same event

**Question:** How will you prevent duplicate claiming?

**Answer:** Use atomic claiming with `FOR UPDATE SKIP LOCKED`, update status to PROCESSING, save publisher ownership and commit the claim transaction.

## Scenario 2 – Publisher crashes after claiming an event

**Question:** How will another publisher recover it?

**Answer:** Use a lease expiry mechanism. After the lease expires, a recovery worker can make the event available again.

## Scenario 3 – Publisher 1's lease expires while it is still publishing

**Question:** Can Publisher 2 publish the same event?

**Answer:** Yes. This is possible if Publisher 1 is still working after the lease expires. Lease renewal, ownership checks and consumer idempotency help prevent harmful effects.

## Scenario 4 – Kafka publish succeeds but PUBLISHED update fails

**Question:** What happens?

**Answer:** The event may be published again after recovery. Consumer idempotency must prevent duplicate business effects.

## Scenario 5 – Kafka remains DOWN

**Question:** Should publisher retry every second forever?

**Answer:** No. Use exponential backoff with jitter, bounded retries or retry scheduling, and monitoring.

## Scenario 6 – One event repeatedly fails due to invalid payload

**Question:** What should happen?

**Answer:** Track retry attempts and error details. After the retry limit, mark it FAILED or move it to a DLQ/recovery workflow for investigation.

## Scenario 7 – EVT-102 fails but EVT-103 is valid

**Question:** Should EVT-103 also be blocked?

**Answer:** Not if they are independent events and no ordering requirement exists. Use per-event failure handling.

## Scenario 8 – Product 101 has two updates

**Question:** How can consumers avoid applying older state after newer state?

**Answer:** Use the Product ID as the Kafka key to keep related events in the same partition, coordinate publishing order and include an aggregate version to reject stale events.

## Scenario 9 – Kafka has 6 partitions and 10 consumers in one group

**Question:** Can all 10 consumers actively consume simultaneously?

**Answer:** No. At most 6 consumers can have partition assignments at a time. The remaining consumers may be idle.

## Scenario 10 – Kafka publishes the same event twice

**Question:** How can a payment consumer prevent duplicate credit?

**Answer:** Use a stable event ID, a processed-events table with a unique constraint, and execute the business operation and processed-event insertion in the same database transaction.

---

# 18. Understanding Checkpoint – Questions

### Question 1

Publisher 1 claims EVT-101 for 2 minutes.

Kafka publishing takes 3 minutes.

After 2 minutes, Publisher 2 reclaims EVT-101.

Both publishers successfully publish the event.

**Question:** Is duplicate publishing possible?

**Correct Answer:** Yes. The lease expired while Publisher 1 was still working. Publisher 2 reclaimed the event. Consumer idempotency is still necessary.

### Question 2

Publisher 1 locks EVT-101 and commits without changing its status from PENDING.

**Question:** Can Publisher 2 fetch the event later?

**Correct Answer:** Yes. COMMIT releases the lock. Since status remains PENDING, the event can be claimed again.

### Question 3

Publisher 1 marks EVT-101 as PUBLISHED and commits.

**Question:** Will a query filtering only PENDING events return EVT-101?

**Correct Answer:** No. Its status is now PUBLISHED.

### Question 4

Kafka is unavailable and the publisher keeps retrying.

**Question:** Which retry mechanism should be used?

**Correct Answer:** Exponential backoff with jitter, bounded retries or controlled retry scheduling.

### Question 5

EVT-101 is a Product 101 update and EVT-102 is another Product 101 update.

**Question:** Which Kafka key should be used if related Product events need to remain in the same partition?

**Correct Answer:** Product ID, for example `101`.

### Question 6

A consumer receives the same payment event twice.

**Question:** Is checking the event ID in application memory sufficient?

**Correct Answer:** No. Use a durable processed-events table, unique constraint and atomic database transaction. In-memory state is not reliable across restarts or multiple instances.

---

# 19. Current Learning Tracker

| Subtopic | Status |
|---|---|
| Kafka cache invalidation | Theory checkpoint passed |
| Consumer groups | Understood |
| Partitions and assignment | Fundamentals understood |
| Retention and offsets | Understood |
| Duplicate event delivery | Understood |
| Idempotency fundamentals | Understood |
| Dual Write Problem | Understood |
| Transactional Outbox fundamentals | Understood |
| Polling Publisher fundamentals | In progress |
| Atomic event claiming | Theory covered |
| PostgreSQL row locks | Introduction covered |
| `FOR UPDATE SKIP LOCKED` | Fundamentals covered |
| Lease and crash recovery | Theory covered |
| Exponential Backoff + Jitter | Theory covered |
| Failed events and DLQ | Theory covered |
| Event ordering and partition key | Theory covered |
| CDC vs Polling | Introduction covered |
| Spring Boot implementation | Pending |
| Kafka integration practical | Pending |
| Outbox failure simulations | Pending |
| Final interview evaluation | Pending |

---

# 20. Key Production Takeaways

1. Multiple publishers need atomic event claiming.
2. `FOR UPDATE SKIP LOCKED` helps coordinate concurrent workers.
3. `PROCESSING` status records event ownership.
4. Lease expiry supports recovery after publisher crashes.
5. Lease expiry can still create duplicate publishing.
6. Kafka publishing should generally happen outside short DB claim transactions.
7. Exponential backoff reduces repeated retry pressure.
8. Jitter prevents synchronized retry spikes.
9. Failed events need retry limits and recovery workflows.
10. Independent events should have independent failure handling.
11. Kafka guarantees ordering within a partition, not globally.
12. Same aggregate key helps route related events to the same partition.
13. Aggregate versions help detect stale events.
14. Consumer idempotency remains essential even with a robust publisher.

**Production principle:**

Distributed systems should assume that publishers and consumers can crash at any stage. A reliable design does not depend on failures never happening; it makes every important operation recoverable and protects business data from duplicate effects.
