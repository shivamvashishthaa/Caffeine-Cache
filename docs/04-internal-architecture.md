# Chapter 04: Caffeine Internal Architecture

## 1. Introduction

Caffeine ek high-performance, in-memory caching library hai jo Java applications ke andar cache data manage karti hai.

Caffeine ki performance ke peeche kuch important internal mechanisms hain:

1. Concurrent data storage
2. Cache admission policy
3. Cache eviction policy
4. Expiration management
5. Maintenance operations
6. Statistics collection
7. Concurrent access handling

In mechanisms ko samajhna important hai, kyunki production mein cache size, memory usage, hit ratio aur application performance inhi par depend karte hain.

---

## 2. High-Level Architecture

Caffeine ko conceptually is tarah samajh sakte hain:

```text
              Java Application
                     |
                     v
              Caffeine Cache
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Storage    Policy    Maintenance
          |          |          |
          v          v          v
       Key/Value  Admission  Expiration
       Entries    & Eviction  Cleanup
                     |
                     v
                Cache Stats
```

Yeh conceptual architecture hai, exact internal class diagram nahi.

### Main responsibilities

| Component | Responsibility |
|---|---|
| Storage | Key-value entries store karna |
| Admission | Decide karna ki new entry cache mein aani chahiye ya nahi |
| Eviction | Space kam hone par entry remove karna |
| Expiration | Expired entries ko invalidate karna |
| Maintenance | Internal maintenance tasks perform karna |
| Statistics | Hit, miss aur eviction metrics collect karna |

---

## 3. Data Storage: Cache Entries

Caffeine cache internally key-value mapping maintain karti hai.

Example:

```java
Cache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(1_000)
                .build();
```

Is cache mein:

- Key: Product ID
- Value: Product object
- Maximum configured entries: 1000

Data insertion:

```java
productCache.put(101L, new Product(101L, "Laptop"));
```

Data retrieval:

```java
Product product = productCache.getIfPresent(101L);
```

Conceptually:

```text
Key       Value
-------------------------
101       Product Object
102       Product Object
103       Product Object
104       Product Object
```

Important:

Caffeine local cache hai. Data application process ke memory space mein rehta hai.

Agar application restart hoti hai, toh normal Caffeine cache ka data lost ho jata hai.

---

## 4. Concurrent Access Management

Production applications mein ek hi cache ko multiple threads access kar sakte hain.

Example:

```text
Thread-1 ----\
Thread-2 -----\
Thread-3 ------> Caffeine Cache
Thread-4 -----/
Thread-5 ----/
```

Agar cache concurrent access safely handle nahi karegi, toh data corruption aur race conditions ka risk ho sakta hai.

Caffeine concurrent access ke liye designed hai.

Example:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .build();

Product product = cache.get(101L, key -> {
    return productRepository.findById(key)
            .orElseThrow();
});
```

`cache.get(key, mappingFunction)` ka important benefit:

- Cache mein value present hai toh existing value return hoti hai.
- Value missing hai toh mapping function se value load hoti hai.
- Same key ke concurrent loading ko coordinate karne mein Caffeine help karta hai.

Yeh database ke saare concurrent queries ko globally serialize nahi karta. Coordination cache key ke context mein hoti hai.

### Important distinction

`ConcurrentHashMap` aur Caffeine dono concurrent access support karte hain, lekin Caffeine ke paas caching-specific capabilities bhi hain:

- Eviction
- Expiration
- Refresh
- Cache statistics
- Loading support

---

## 5. Cache Admission vs Cache Eviction

Yeh dono concepts alag hain.

### 5.1 Cache Admission

Admission ka matlab hai:

**Kya nayi entry ko cache mein store karna beneficial hoga?**

Example:

Suppose cache mein frequently accessed products hain:

```text
Laptop
Mobile
Monitor
Keyboard
```

Ab ek user kisi rare product ko ek baar access karta hai.

Agar har new item ko blindly cache kar diya jaye, toh useful entries unnecessary replace ho sakti hain.

Admission policy decide karti hai ki new entry ko cache mein aane dena chahiye ya nahi.

### 5.2 Cache Eviction

Eviction ka matlab hai:

**Cache full hone par existing entries mein se kaunsi entry remove karni chahiye?**

Example:

```text
Maximum Cache Size = 3

Current Cache:
A
B
C

New Entry:
D
```

Ab cache ko space manage karni hogi.

```text
Before:
A | B | C

After:
B | C | D
```

Yeh sirf illustrative example hai. Actual eviction decision Caffeine ki policy par depend karta hai.

### Difference

| Admission | Eviction |
|---|---|
| New entry ko accept karna hai ya nahi | Existing entry ko remove karna hai ya nahi |
| Incoming entry par decision | Existing cached entries par decision |
| Cache pollution control | Cache capacity control |

---

## 6. Window TinyLFU: Caffeine's Admission and Eviction Strategy

Caffeine ka important design feature **Window TinyLFU** policy hai.

Traditional LRU (Least Recently Used) strategy mein recently unused entry ko remove karne ki tendency hoti hai.

Lekin sirf recency hamesha best decision nahi hota.

Example:

```text
Product A: 100 accesses
Product B: 80 accesses
Product C: 50 accesses
Product D: 1 access
```

Agar ek new product cache mein aata hai, toh Caffeine frequency aur recency information ka use karke decide kar sakta hai ki kaunsi entry retain karni chahiye.

Window TinyLFU ko broadly teen concepts se samjho:

### 6.1 Window Segment

New entries ko initially ek small window mein opportunity milti hai.

```text
New Entry
    |
    v
Window Segment
```

Isse recently accessed items ko cache mein temporary space milti hai.

### 6.2 Main Space

Main cache area mein relatively useful entries maintain ki jaati hain.

```text
+------------------+
|   Window Space   |
+------------------+
|                  |
|    Main Space    |
|                  |
+------------------+
```

### 6.3 TinyLFU Frequency Estimation

TinyLFU approximate frequency information maintain karta hai.

Iska purpose hai estimate karna ki kaunsi keys frequently access ho rahi hain.

New candidate aur eviction candidate ke estimated frequency comparison se admission decision mein help milti hai.

### 6.4 Segmented LRU (SLRU)

Main space ko broadly probationary aur protected segments mein organize kiya ja sakta hai.

- Probationary: Newly admitted entries.
- Protected: Entries jo dobara access hui hain aur useful prove hui hain.

Repeated access se entry protected segment mein promote ho sakti hai.

### Simplified Flow

```text
            New Entry
                |
                v
          Window Segment
                |
          Window Overflow
                |
                v
        Candidate Selection
                |
                v
      Compare Frequency Estimate
                |
          +-----+-----+
          |           |
          v           v
      Candidate    Existing
       Wins         Wins
          |           |
          v           v
       Admit       Reject
```

Yeh simplified conceptual flow hai; exact internal implementation version ke saath evolve ho sakti hai.

### Why Window TinyLFU?

- Recency aur frequency dono ko consider karta hai.
- One-time accesses se cache pollution reduce karne mein help karta hai.
- Limited memory mein useful entries retain karne ki koshish karta hai.
- Different access patterns ke liye LRU se better hit ratio de sakta hai.

Important: Har workload mein Window TinyLFU guaranteed better result nahi deta. Real workload ke against benchmark karna chahiye.

---

## 7. Expiration Management

Caffeine cache entries ko time-based expiration ke through invalidate kar sakta hai.

Do important configurations:

### 7.1 expireAfterWrite()

Entry write hone ke baad configured duration complete hone par expire ho jaati hai.

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .expireAfterWrite(Duration.ofMinutes(10))
                .build();
```

Example:

```text
10:00 AM -> Product cached
10:05 AM -> Product accessed
10:10 AM -> Entry expires
```

Read karne se `expireAfterWrite` ka timer reset nahi hota.

### 7.2 expireAfterAccess()

Entry ke last access ke baad configured duration tak access nahi hota toh entry expire ho jaati hai.

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .expireAfterAccess(Duration.ofMinutes(10))
                .build();
```

Example:

```text
10:00 AM -> Product cached
10:05 AM -> Product accessed
10:14 AM -> Product accessed
10:24 AM -> Expiration eligibility
```

Har access inactivity timer ko reset karta hai.

### 7.3 Expiration vs Eviction

| Expiration | Eviction |
|---|---|
| Time-based policy | Capacity/size-based policy |
| Entry configured duration ke baad invalid hoti hai | Space manage karne ke liye entry remove hoti hai |
| expireAfterWrite / expireAfterAccess | maximumSize / maximumWeight |

---

## 8. Maintenance Operations

Caffeine kuch internal maintenance operations perform karta hai, jaise:

- Expired entries cleanup
- Eviction bookkeeping
- Internal policy updates

Maintenance work cache operations ke saath coordinate hota hai. Iska matlab yeh nahi ki har cache operation par complete cleanup synchronously hota hai.

### cleanUp()

Caffeine explicit maintenance trigger karne ke liye `cleanUp()` provide karta hai.

```java
cache.cleanUp();
```

Example:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .expireAfterWrite(Duration.ofMinutes(5))
                .build();

cache.put(101L, new Product(101L, "Laptop"));

// Explicitly request pending maintenance work.
cache.cleanUp();
```

Important:

- `cleanUp()` testing aur controlled maintenance ke liye useful ho sakta hai.
- Isko har request ke baad call karna recommended nahi hai.
- Normal application operation ke liye Caffeine apni maintenance manage karta hai.

---

## 9. Cache Statistics

Caffeine statistics collect kar sakta hai.

Configuration:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(1_000)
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
| hitRate | Hits ka ratio |
| evictionCount | Evicted entries |
| loadSuccessCount | Successful loads |
| loadFailureCount | Failed loads |
| totalLoadTime | Total loading time |

`recordStats()` enable karne se statistics tracking ka overhead hota hai. Production mein overhead aur monitoring requirements ko consider karo.

---

## 10. Cache Memory Management

Caffeine in-memory cache hai. Isliye cache configuration ka direct impact JVM heap par padta hai.

Example:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .build();
```

Yahan `maximumSize(10_000)` ka matlab maximum 10,000 entries hai.

Iska matlab 10,000 bytes ya fixed memory allocation nahi hai.

Actual memory depend karegi:

- Key object size
- Value object size
- Object references
- Internal cache metadata
- JVM object overhead

### maximumSize()

```java
.maximumSize(10_000)
```

Maximum number of entries configure karta hai.

### maximumWeight()

```java
.maximumWeight(100_000)
.weigher((Long key, Product product) -> product.getName().length())
```

Weighted capacity configure karta hai.

Important:

Weight ko bytes samajhna galat hoga. Upar ke example mein weight product name ki character length hai. Application apne use case ke hisaab se weight define karti hai.

---

## 11. Caffeine Internal Architecture: Complete Mental Model

```text
                Application Request
                        |
                        v
                  Cache Lookup
                        |
              +---------+---------+
              |                   |
              v                   v
            Hit                  Miss
              |                   |
              v                   v
        Return Value         Load Value
                                  |
                                  v
                            Cache Admission
                                  |
                         +--------+--------+
                         |                 |
                         v                 v
                      Accepted          Rejected
                         |                 |
                         v                 v
                    Store Entry       Return Value
                         |
                         v
                 Capacity Management
                         |
                         v
                      Eviction
                         |
                         v
                 Expiration / Cleanup
```

Yeh learning ke liye simplified flow hai. Actual Caffeine internals mein concurrency, policy bookkeeping aur maintenance operations ek doosre ke saath coordinate karte hain.

---

## 12. Production Considerations

Production application mein in points ko dhyan mein rakho:

1. Cache ka maximum size explicitly configure karo.
2. TTL ko business requirements ke according choose karo.
3. Cache hit ratio monitor karo.
4. Cache memory aur JVM heap monitor karo.
5. Mutable cached objects ko carefully handle karo.
6. Database failure aur cache loading failure ke scenarios test karo.
7. Multiple application instances mein local cache consistency ka plan rakho.
8. Cache invalidation ko business updates ke saath coordinate karo.
9. Cache ko database ka replacement mat samjho.
10. Actual production-like workload ke against performance benchmark karo.

---

## 13. Interview Questions

### Q1. What is Window TinyLFU?

Window TinyLFU Caffeine ki admission/eviction strategy ka core part hai. Yeh recency aur approximate access frequency ko use karke cache mein useful entries retain karne mein help karta hai.

### Q2. What is the difference between admission and eviction?

Admission decide karta hai ki new entry cache mein aani chahiye ya nahi. Eviction decide karta hai ki capacity manage karne ke liye existing entry remove karni chahiye ya nahi.

### Q3. How does Caffeine support concurrent access?

Caffeine concurrent applications ke liye designed hai aur internal coordination ke through concurrent cache operations handle karta hai. Loading operations ke liye same key par duplicate work ko coordinate karne mein bhi help karta hai.

### Q4. What is the difference between expireAfterWrite and expireAfterAccess?

`expireAfterWrite` write ke baad elapsed time consider karta hai. `expireAfterAccess` last access ke baad inactivity time consider karta hai.

### Q5. What does maximumSize mean?

Yeh cache mein entries ki maximum configured count define karta hai. Yeh fixed memory size define nahi karta.

### Q6. Does Caffeine automatically persist data?

Nahi. Caffeine local in-memory cache hai. Application restart hone par normal cache data lost ho jata hai.

### Q7. Why is cache hit ratio important?

Hit ratio batata hai ki kitni requests ko cache se data mil raha hai. Low hit ratio ka matlab ho sakta hai ki cache configuration, workload ya key design review karne ki zarurat hai.

---

## 14. Practical Checklist

- [ ] Caffeine high-level architecture samajhna
- [ ] Cache storage aur key-value entries samajhna
- [ ] Concurrent access samajhna
- [ ] Admission vs eviction difference samajhna
- [ ] Window TinyLFU samajhna
- [ ] Expiration policies samajhna
- [ ] Maintenance aur cleanUp() samajhna
- [ ] Cache statistics samajhna
- [ ] maximumSize vs maximumWeight samajhna
- [ ] Production considerations samajhna

---

## 15. Official References

- [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
- [Caffeine Wiki](https://github.com/ben-manes/caffeine/wiki)
- [Caffeine Efficiency Documentation](https://github.com/ben-manes/caffeine/wiki/Efficiency)
- [Caffeine User Guide](https://github.com/ben-manes/caffeine/wiki)

---

## 16. Next Chapter

**Chapter 05 – Caffeine Installation and Dependencies**

Next chapter mein hum cover karenge:

- Java project mein Caffeine dependency
- Maven configuration
- Gradle configuration
- Version selection
- Spring Boot project compatibility
- Dependency verification
- Basic project setup

