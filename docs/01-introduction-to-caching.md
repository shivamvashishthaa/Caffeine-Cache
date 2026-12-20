# Chapter 01 – Introduction to Caching

## Table of Contents

1. [What is Caching?](#1-what-is-caching)
2. [Why Do We Need Caching?](#2-why-do-we-need-caching)
3. [How Does Caching Work?](#3-how-does-caching-work)
4. [Without Cache vs With Cache](#4-without-cache-vs-with-cache)
5. [Cache Hit and Cache Miss](#5-cache-hit-and-cache-miss)
6. [Cache Hit Ratio and Miss Ratio](#6-cache-hit-ratio-and-miss-ratio)
7. [Where Can Cache Be Stored?](#7-where-can-cache-be-stored)
8. [Types of Caching](#8-types-of-caching)
9. [Caching Strategies](#9-caching-strategies)
10. [Real-World Caching Examples](#10-real-world-caching-examples)
11. [Advantages of Caching](#11-advantages-of-caching)
12. [Disadvantages and Challenges](#12-disadvantages-and-challenges)
13. [Cache Consistency and Stale Data](#13-cache-consistency-and-stale-data)
14. [When Should We Use Caching?](#14-when-should-we-use-caching)
15. [Caching in a Spring Boot Application](#15-caching-in-a-spring-boot-application)
16. [Key Takeaways](#16-key-takeaways)
17. [Interview Questions](#17-interview-questions)

---

## 1. What is Caching?

Caching ek technique hai jisme frequently accessed data ko ek faster storage location mein temporarily store kiya jata hai, taaki future requests par same data ko baar-baar original source se retrieve na karna pade.

Simple words mein:

**Caching means storing frequently used data in a faster storage so that future requests can access it quickly.**

Normally application database se data retrieve karti hai. Lekin agar same data baar-baar request ho raha hai, toh har baar database query execute karna unnecessary load create kar sakta hai.

Caching is problem ko solve karti hai.

### Real-Life Example

Maan le tu ek library mein kaam karta hai.

Library mein ek book frequently students read karte hain.

Without Caching:

- Har student book ke liye library ke main storage room mein jayega.
- Book search karega.
- Book lekar wapas aayega.
- Agla student bhi same process repeat karega.

With Caching:

- Frequently used book ko librarian apne desk par rakh deta hai.
- Ab students ko book easily mil jayegi.
- Main storage room mein baar-baar jaane ki zaroorat nahi padegi.

Yahi concept software applications mein caching ke through implement hota hai.

### Technical Example

Suppose humare paas ek Spring Boot application hai jo PostgreSQL database se product information retrieve karti hai.

```java
public Product getProduct(Long id) {
    return productRepository.findById(id)
            .orElseThrow(() -> new RuntimeException("Product not found"));
}
```

Agar same product ke liye 1,000 requests aati hain, toh without caching approximately 1,000 database lookups execute ho sakte hain.

Caching introduce karne ke baad:

- First request database se data retrieve karegi.
- Retrieved data cache mein store hoga.
- Next requests cache se data retrieve karengi.
- Database par repeated queries reduce hongi.

---

## 2. Why Do We Need Caching?

Modern applications mein thousands ya millions of requests aa sakti hain.

Har request par database query execute karna expensive ho sakta hai, especially jab same data repeatedly access ho raha ho.

Caching ki requirement samajhne ke liye kuch common problems dekhte hain.

### 2.1 High Database Load

Suppose ek e-commerce application mein:

- 100,000 users hain.
- Ek popular product ko 10,000 users access karte hain.
- Product information frequently change nahi hoti.

Agar har request database tak jaati hai, toh database ko unnecessary repeated queries process karni padengi.

Caching frequently requested product information ko faster storage mein maintain kar sakti hai.

### 2.2 High Response Time

Database access mein network communication, query execution, disk access aur result processing involve ho sakte hain.

Cache se data retrieve karne mein generally kam operations lagte hain.

Isliye cache frequently accessed data ke response time ko improve kar sakti hai.

### 2.3 Repeated Database Queries

Suppose application mein multiple users same category information request kar rahe hain.

```sql
SELECT * FROM categories WHERE id = 10;
```

Agar category data frequently change nahi hota, toh har request par same query execute karna unnecessary ho sakta hai.

Cache mein category data store karke repeated database access avoid kiya ja sakta hai.

### 2.4 Database Connection Consumption

Har database request connection pool se connection acquire kar sakti hai.

Agar unnecessary database queries reduce hoti hain, toh:

- Database connection usage reduce ho sakta hai.
- Connection pool par pressure reduce ho sakta hai.
- Database resources other operations ke liye available rehte hain.

### 2.5 Application Scalability

Caching database ko repeatedly hit karne ki requirement reduce karti hai.

Isse application ko high request volume handle karne mein help mil sakti hai.

**Important:** Caching scalability improve kar sakti hai, lekin ye database optimization, proper indexing, connection pooling aur efficient queries ka replacement nahi hai.

---

## 3. How Does Caching Work?

Caching ka basic working process simple hai.

1. Client application ko request send karta hai.
2. Application cache check karti hai.
3. Agar data cache mein available hai, toh cache se response return hota hai.
4. Agar data cache mein available nahi hai, toh application database se data retrieve karti hai.
5. Retrieved data cache mein store kiya jata hai.
6. Application client ko response return karti hai.

### Basic Architecture

```mermaid
flowchart TD
    A[Client Request] --> B[Spring Boot Application]
    B --> C{Data Available in Cache?}
    C -->|Yes - Cache Hit| D[Return Cached Data]
    C -->|No - Cache Miss| E[Query Database]
    E --> F[Store Data in Cache]
    F --> G[Return Response]
    D --> H[Client]
    G --> H
```

### Example

Suppose client request karta hai:

```http
GET /api/products/101
```

Application check karegi ki product ID 101 cache mein available hai ya nahi.

**First Request:**

```text
Client
  |
  v
Spring Boot Application
  |
  v
Cache Lookup
  |
  v
Product Not Found in Cache
  |
  v
PostgreSQL Database
  |
  v
Product Data Retrieved
  |
  v
Store Product in Cache
  |
  v
Return Response
```

**Second Request:**

```text
Client
  |
  v
Spring Boot Application
  |
  v
Cache Lookup
  |
  v
Product Found in Cache
  |
  v
Return Cached Data
```

Second request mein database access ki requirement nahi padi.

---

## 4. Without Cache vs With Cache

Caching ka impact samajhne ke liye dono architectures compare karte hain.

### Without Cache

```mermaid
flowchart TD
    A[Client] --> B[Spring Boot]
    B --> C[PostgreSQL]
    C --> B
    B --> A
```

Har request database tak jayegi.

Potential problems:

- Repeated database queries.
- Increased database load.
- Higher response latency.
- More database connection usage.

### With Cache

```mermaid
flowchart TD
    A[Client] --> B[Spring Boot]
    B --> C{Cache}
    C -->|Hit| D[Return Cached Data]
    C -->|Miss| E[PostgreSQL]
    E --> F[Update Cache]
    F --> G[Return Data]
    D --> H[Client]
    G --> H
```

Ab frequently accessed data cache se retrieve ho sakta hai.

### Comparison

| Parameter | Without Cache | With Cache |
|---|---|---|
| Data Retrieval | Database | Cache or Database |
| Response Latency | Generally Higher | Cache hits par lower |
| Database Load | Higher | Potentially Lower |
| Repeated Queries | More | Fewer |
| Memory Usage | Lower application cache usage | Higher |
| Data Consistency | Database source | Cache synchronization required |
| Complexity | Lower | Higher |

---

## 5. Cache Hit and Cache Miss

Caching mein do important terms hoti hain.

### 5.1 Cache Hit

Jab requested data cache mein already available hota hai, toh use Cache Hit kehte hain.

Example:

```text
Requested Product ID: 101

Cache:
Key: product:101
Value: Product Information

Result: CACHE HIT
```

Application directly cached data return kar sakti hai.

### 5.2 Cache Miss

Jab requested data cache mein available nahi hota, toh use Cache Miss kehte hain.

Example:

```text
Requested Product ID: 101

Cache:
Key: product:101
Value: Not Available

Result: CACHE MISS
```

Ab application ko original data source, jaise PostgreSQL, se data retrieve karna padega.

### Cache Hit vs Cache Miss

| Cache Hit | Cache Miss |
|---|---|
| Data cache mein available | Data cache mein unavailable |
| Cache se data retrieve hota hai | Original source se data retrieve hota hai |
| Generally faster | Generally slower |
| Database access avoid ho sakta hai | Database access required ho sakta hai |

**Important:** Cache miss ka matlab data database mein missing hona nahi hai. Iska matlab sirf itna hai ki data current cache mein available nahi tha.

---

## 6. Cache Hit Ratio and Miss Ratio

Production applications mein sirf cache implement karna sufficient nahi hai.

Humein monitor karna hota hai ki cache kitni effectively work kar rahi hai.

Iske liye Cache Hit Ratio aur Cache Miss Ratio use hote hain.

### 6.1 Cache Hit Ratio

Cache Hit Ratio batata hai ki total cache lookups mein se kitne lookups successful rahe.

Formula:

```text
Cache Hit Ratio = (Cache Hits / Total Cache Requests) * 100
```

Example:

```text
Total Requests = 1000
Cache Hits     = 800
Cache Misses   = 200

Hit Ratio = (800 / 1000) * 100

Hit Ratio = 80%
```

### 6.2 Cache Miss Ratio

Cache Miss Ratio batata hai ki total cache lookups mein se kitne lookups unsuccessful rahe.

Formula:

```text
Cache Miss Ratio = (Cache Misses / Total Cache Requests) * 100
```

Example:

```text
Total Requests = 1000
Cache Misses   = 200

Miss Ratio = (200 / 1000) * 100

Miss Ratio = 20%
```

### 6.3 Visual Example

```text
Total Cache Requests: 1000

Cache Hits:
████████████████ 800 (80%)

Cache Misses:
████ 200 (20%)
```

### Important Observations

- High hit ratio generally indicates effective cache reuse.
- High miss ratio may indicate poor cache configuration, low reuse, short expiration, or an unsuitable workload.
- Hit ratio alone does not guarantee good application performance.
- Cache latency, database latency, eviction count and memory usage bhi monitor karne chahiye.

---

## 7. Where Can Cache Be Stored?

Caching data different storage locations mein maintain kar sakti hai.

### 7.1 Application Memory (In-Memory Cache)

Data directly application process ki memory yani RAM mein store hota hai.

Examples:

- Caffeine Cache
- Ehcache

Architecture:

```text
Spring Boot Application
|
|-- Heap Memory
|     |
|     |-- Caffeine Cache
|     |-- Cached Product Data
|     |-- Cached User Data
|
|-- Database Connection
|
|-- PostgreSQL
```

Characteristics:

- Very fast data access.
- No separate network call for cache lookup.
- Cache application process ke andar available hoti hai.
- Application restart hone par normal in-memory cache data lost ho jata hai.
- Multiple application instances ke beech cache automatically share nahi hoti.

**Caffeine Cache isi category mein aati hai.**

### 7.2 Distributed Cache

Distributed cache ek separate caching system hota hai jise multiple application instances network ke through access kar sakti hain.

Examples:

- Redis
- Hazelcast

Architecture:

```text
                Client
                  |
                  v
             Load Balancer
              /        \
             v          v
       Spring Boot   Spring Boot
       Instance 1    Instance 2
             \          /
              \        /
               v      v
             Redis Cache
                  |
                  v
              PostgreSQL
```

Characteristics:

- Multiple application instances cache share kar sakti hain.
- Application instances ke restarts se separate cache service automatically restart nahi hoti.
- Network communication required hota hai.
- Cache service ko separately maintain aur monitor karna padta hai.

### 7.3 Browser Cache

Browser frequently accessed resources ko locally store kar sakta hai.

Examples:

- Images
- CSS
- JavaScript
- Static resources

### 7.4 CDN Cache

CDN geographically distributed servers par content cache kar sakta hai.

Examples:

- Images
- Videos
- JavaScript files
- CSS files
- Static website content

---

## 8. Types of Caching

Caching ko different dimensions ke basis par classify kiya ja sakta hai.

### 8.1 Local Cache

Local cache application ke process ke andar maintain hoti hai.

Example: Caffeine.

```text
Application Instance 1
   |
   |-- Local Cache
   |
   |-- Database
```

Har application instance ki apni local cache ho sakti hai.

### 8.2 Distributed Cache

Distributed cache multiple application instances ke beech shared hoti hai.

Example: Redis.

```text
Application 1 ----\
                   \
                    Redis Cache
                   /
Application 2 ----/
```

### 8.3 Database Query Cache

Database systems query results ya related internal data ko cache kar sakte hain.

Iski implementation database engine par depend karti hai.

### 8.4 HTTP Cache

HTTP caching web resources ko cache karne ke liye use hoti hai.

Important HTTP headers:

- Cache-Control
- ETag
- Last-Modified
- Expires

Example:

```http
Cache-Control: public, max-age=3600
```

Iska matlab browser ya eligible shared cache response ko 3600 seconds tak fresh consider kar sakta hai, subject to HTTP caching rules.

---

## 9. Caching Strategies

Caching strategies define karti hain ki data cache aur original data source ke beech kaise move karega.

### 9.1 Cache-Aside Pattern (Lazy Loading)

Cache-Aside ek commonly used caching pattern hai.

Working:

1. Application cache check karti hai.
2. Cache hit hone par cached data return hota hai.
3. Cache miss hone par database se data retrieve hota hai.
4. Retrieved data cache mein store hota hai.
5. Application response return karti hai.

```mermaid
flowchart TD
    A[Request] --> B[Check Cache]
    B --> C{Cache Hit?}
    C -->|Yes| D[Return Cached Data]
    C -->|No| E[Fetch from Database]
    E --> F[Store in Cache]
    F --> G[Return Data]
```

Advantages:

- Sirf requested data cache mein load hota hai.
- Implementation relatively simple hai.
- Read-heavy workloads ke liye useful.

Disadvantages:

- First request cache miss hoti hai.
- Cache invalidation application ko handle karni padti hai.

### 9.2 Read-Through Cache

Read-Through mein cache missing data ko underlying data source se load karne ki responsibility leti hai.

Application cache se data request karti hai. Agar data unavailable hai, configured cache loader data fetch karke cache mein populate karta hai.

```text
Application
     |
     v
    Cache
     |
     |-- Cache Hit: Return Data
     |
     |-- Cache Miss: Invoke Loader
                          |
                          v
                       Database
                          |
                          v
                    Populate Cache
```

### 9.3 Write-Through Cache

Write-Through mein write operation ke time cache aur underlying data source ko update karne ka mechanism hota hai.

```text
Application
     |
     v
    Cache
     |
     v
  Database
```

Exact update ordering aur failure handling implementation par depend karti hai.

### 9.4 Write-Behind (Write-Back) Cache

Write-Behind mein application pehle cache ko update kar sakti hai aur database update asynchronously baad mein hota hai.

```text
Application
     |
     v
    Cache
     |
     v
   Queue
     |
     v
  Database
```

Advantages:

- Write-heavy workloads mein latency reduce ho sakti hai.
- Database writes batch ki ja sakti hain.

Disadvantages:

- Data loss ka risk.
- Eventual consistency.
- Retry and failure recovery complexity.

Write-behind ke liye durable queue, retry, recovery aur ordering strategy carefully design karni hoti hai.

**Note:** Caffeine automatically har caching pattern implement nahi karti. In patterns ko application logic ya supporting infrastructure ke through implement kiya ja sakta hai.

---

## 10. Real-World Caching Examples

### 10.1 E-Commerce Application

Frequently accessed data:

- Product details
- Product categories
- Brand information
- Product configuration

Example:

```text
GET /api/products/101

First Request  -> Database
Second Request -> Cache
Third Request  -> Cache
```

### 10.2 Authentication and Authorization

Applications frequently accessed authorization-related information cache kar sakti hain.

Examples:

- Role information
- Permission metadata
- Configuration

However, security-sensitive information ko cache karte waqt revocation, expiration aur consistency carefully handle karni hoti hai.

### 10.3 Banking Applications

Reference information jaise:

- Currency metadata
- Bank branch information
- Public configuration

Cache ki ja sakti hai.

Lekin account balances aur transaction state jaise highly sensitive, frequently changing data ko blindly cache nahi karna chahiye.

### 10.4 Social Media Applications

Frequently accessed information:

- Public user profiles
- Public post metadata
- Static content
- Trending content

### 10.5 Configuration Management

Application configuration, feature metadata aur relatively stable reference data cache ki ja sakti hai.

---

## 11. Advantages of Caching

| Advantage | Explanation |
|---|---|
| Reduced Latency | Frequently accessed data quickly retrieve hota hai |
| Lower Database Load | Repeated database queries reduce hoti hain |
| Improved Throughput | Database bottleneck reduce ho sakta hai |
| Better Scalability | Application higher request volume handle kar sakti hai |
| Reduced Network Calls | Local cache lookups mein network call avoid hoti hai |
| Resource Optimization | Database resources other operations ke liye available rehte hain |

---

## 12. Disadvantages and Challenges

Caching performance improve karti hai, lekin additional engineering challenges introduce karti hai.

### 12.1 Stale Data

Cache mein old data available ho sakta hai jabki database mein updated data exist karta ho.

### 12.2 Cache Invalidation

Database update hone par cache ko update ya invalidate karna padta hai.

### 12.3 Memory Consumption

In-memory cache application ki RAM consume karti hai.

Agar cache size properly control nahi kiya gaya, toh memory pressure aur OutOfMemoryError ka risk ho sakta hai.

### 12.4 Cache Miss

Frequently requested data cache mein available nahi hone par database access required hota hai.

### 12.5 Cache Stampede

Jab ek popular cache entry expire ya evict ho jati hai aur simultaneously bahut saari requests same data retrieve karne lagti hain, toh database par sudden load aa sakta hai.

### 12.6 Additional Complexity

Application ko additional concerns handle karne padte hain:

- Expiration
- Eviction
- Invalidation
- Consistency
- Monitoring
- Memory management

---

## 13. Cache Consistency and Stale Data

Cache consistency ka matlab cache aur original data source ke beech data freshness maintain karna hai.

Example:

Initial database value:

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 50000
}
```

Cache mein bhi same data stored hai.

Ab database mein price update hoti hai:

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 55000
}
```

Lekin cache mein old price 50000 available hai.

Ab cache stale data return karegi.

### Common Solutions

1. Cache invalidation after database update.
2. Cache update after successful database update.
3. TTL-based expiration.
4. Event-driven invalidation.
5. Version-based cache keys.

Important: TTL alone strict consistency guarantee nahi karta. High-consistency systems mein write ordering, invalidation failures aur concurrent updates ko separately handle karna padta hai.

---

## 14. When Should We Use Caching?

Caching tab useful hoti hai jab:

- Data frequently read hota hai.
- Same data repeatedly access hota hai.
- Data relatively stable hota hai.
- Database access expensive hota hai.
- Application ko low-latency responses chahiye.
- Data ko limited memory mein effectively store kiya ja sakta hai.

### When Should We Avoid Caching?

- Data extremely frequently change hota ho.
- Data reuse bahut kam ho.
- Data highly sensitive ho aur stale values unacceptable hon.
- Cache memory cost benefit se zyada ho.
- Cache invalidation reliably implement nahi ki ja sakti.

Caching ko har database query par apply karna correct approach nahi hai.

---

## 15. Caching in a Spring Boot Application

Ab ek simple Spring Boot application ka example dekhte hain.

Suppose hum Product Management API develop kar rahe hain.

### Without Caching

```java
@Service
public class ProductService {

    private final ProductRepository productRepository;

    public ProductService(ProductRepository productRepository) {
        this.productRepository = productRepository;
    }

    public Product getProduct(Long id) {

        return productRepository.findById(id)
                .orElseThrow(() ->
                        new RuntimeException("Product not found"));
    }
}
```

Har method invocation par repository call execute hoti hai.

### With Caching

Conceptually hum cache introduce kar sakte hain:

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

Yahan:

- `productCache.get(id, mappingFunction)` cache mein key check karta hai.
- Cache hit hone par existing value return hoti hai.
- Cache miss hone par mapping function execute hota hai.
- Database se retrieved value cache mein populate hoti hai.

Yeh example Caffeine ke manual cache API ka concept demonstrate karta hai. Actual Caffeine dependency aur configuration hum upcoming chapters mein implement karenge.

---

## 16. Key Takeaways

1. Caching frequently accessed data ko faster storage mein temporarily maintain karne ki technique hai.
2. Caching database load reduce kar sakti hai.
3. Cache Hit ka matlab requested data cache mein available hai.
4. Cache Miss ka matlab requested data cache mein unavailable hai.
5. Hit Ratio cache effectiveness measure karne ka ek important metric hai.
6. Local cache application memory mein maintain hoti hai.
7. Distributed cache multiple application instances ke beech shared hoti hai.
8. Cache invalidation data consistency ke liye important hai.
9. Caffeine Java applications ke liye high-performance local in-memory caching library hai.
10. Caching ko workload aur consistency requirements ke according design karna chahiye.

---

## 17. Interview Questions

### Q1. What is caching?

Caching is a technique of storing frequently accessed data in faster storage to reduce repeated access to the original data source and improve response time.

### Q2. Why do we need caching?

Caching reduces repeated database access, improves response latency, reduces database load and helps applications handle higher request volumes.

### Q3. What is Cache Hit?

When requested data is available in cache, it is called a Cache Hit.

### Q4. What is Cache Miss?

When requested data is not available in cache, it is called a Cache Miss.

### Q5. What is Cache Hit Ratio?

Cache Hit Ratio represents the percentage of cache lookups successfully served from the cache.

Formula:

```text
(Hits / Total Requests) * 100
```

### Q6. What is the difference between local and distributed caching?

Local caching stores data inside an application's process memory, whereas distributed caching stores data in a shared external caching system accessible by multiple application instances.

### Q7. What is Cache Invalidation?

Cache invalidation is the process of removing or updating cached data when the original data changes or becomes invalid.

### Q8. What is stale data?

Stale data is outdated cached information that no longer represents the latest data in the original source.

### Q9. What is Cache Stampede?

Cache stampede occurs when many concurrent requests attempt to reload the same missing or expired cache entry, potentially overloading the underlying data source.

### Q10. Is caching always beneficial?

No. Caching introduces memory consumption, invalidation complexity and consistency challenges. It is most beneficial when data is frequently reused and can tolerate the chosen freshness guarantees.

### Q11. What is Cache-Aside?

Cache-Aside is a caching pattern in which the application checks the cache first and loads data from the original data source on a cache miss.

### Q12. What is the difference between Caffeine and Redis?

Caffeine is an in-process Java caching library, whereas Redis is an external in-memory data store that can be shared by multiple application instances.

---

## Next Chapter

**Chapter 02 – Understanding Caffeine Cache**

Topics:

- What is Caffeine Cache?
- History and purpose of Caffeine.
- Why Caffeine instead of HashMap?
- Caffeine vs ConcurrentHashMap.
- Caffeine vs Ehcache.
- Caffeine vs Redis.
- Caffeine features.
- Caffeine use cases.
- Limitations of Caffeine.
- Caffeine architecture overview.

[Official Caffeine Repository](https://github.com/ben-manes/caffeine)

[Official Caffeine Wiki](https://github.com/ben-manes/caffeine/wiki)
