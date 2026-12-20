# Chapter 19 – Caffeine Memory Management and JVM Optimization

## 1. Introduction to Cache Memory Management

Caffeine ek in-memory caching library hai. Iska matlab hai ki cache entries application ke JVM process ki memory mein store hoti hain.

Jab hum cache mein data store karte hain, toh woh JVM heap memory consume karta hai.

Example:

```java
Cache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(100_000)
                .build();
```

Yahan `maximumSize(100_000)` ka matlab maximum 100,000 entries ki capacity configure karna hai.

Lekin iska matlab ye nahi hai ki cache exactly 100,000 entries ke liye fixed memory reserve karega.

Actual memory consumption depend karta hai:

- Number of entries.
- Key objects.
- Value objects.
- Object references.
- Collection and cache metadata.
- Object graph size.
- JVM object layout.
- Memory alignment and JVM implementation.

**Important:** Caffeine ka `maximumSize()` entry count control karta hai, heap bytes nahi.

---

## 2. Understanding JVM Memory

Java application ki memory ko broadly different areas mein divide kiya ja sakta hai.

```text
                JVM MEMORY
                    |
       +------------+-------------+
       |                          |
       v                          v
    Heap Memory              Non-Heap Memory
       |                          |
       v                          v
   Objects                   Metaspace
   Arrays                    Code Cache
   Cache Entries             JVM Internal Data
```

### 2.1 Heap Memory

Heap memory mein Java objects aur arrays allocate hote hain.

Examples:

```java
Product product = new Product(101L, "Laptop", 50000);
```

```java
Map<Long, Product> products = new HashMap<>();
```

Caffeine cache entries bhi application heap ka part hoti hain.

### 2.2 Non-Heap Memory

Non-heap memory mein JVM class metadata, JIT compiled code aur other runtime structures store karta hai.

Caffeine cache ko primarily heap memory ke context mein analyze karna chahiye, lekin total process memory ke liye non-heap aur native memory bhi important hain.

---

## 3. How Caffeine Consumes Memory

Example:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .build();
```

Cache mein ye entry store hoti hai:

```java
cache.put(
        101L,
        new Product(101L, "Laptop", 50000)
);
```

Conceptually memory mein multiple objects aur references involved hote hain:

```text
Caffeine Cache
      |
      v
Cache Entry / Node
      |
      +------> Key: Long
      |
      +------> Value: Product
                    |
                    +----> Product ID
                    +----> Product Name
                    +----> Product Price
```

Actual internal node layout Caffeine implementation aur version par depend karta hai.

### Memory Components

| Component | Memory Usage |
|---|---|
| Cache metadata | Internal cache bookkeeping |
| Key | Key object memory |
| Value | Value object memory |
| Object references | References connecting objects |
| Object graph | Nested objects and collections |
| Internal structures | Eviction and maintenance metadata |

**Important:** Ek cache entry ka memory footprint sirf uske value object ke shallow size ke equal nahi hota.

---

## 4. Shallow Size vs Retained Size

Memory analysis mein do important concepts hain.

### 4.1 Shallow Size

Kisi individual object ka shallow size us object ke directly allocated memory footprint ko represent karta hai.

Example:

```java
public class Product {

    private Long id;

    private String name;

    private double price;
}
```

Product object ka shallow size uske fields aur object header ke according calculate hota hai.

Lekin referenced objects ka complete memory footprint ismein include nahi hota.

### 4.2 Retained Size

Retained size broadly woh memory represent karta hai jo kisi object ke unreachable hone par garbage collector reclaim kar sakta hai, considering its dominated object graph.

Example:

```text
Product
   |
   +----> String name
               |
               +----> Internal character storage
```

Product ka retained size uske reachable object graph ka relevant memory footprint include kar sakta hai, subject to shared references and object ownership.

### Difference

| Shallow Size | Retained Size |
|---|---|
| Individual object footprint | Object ke retained graph ka footprint |
| Referenced objects normally excluded | Dominated reachable objects included |
| Object layout analysis | Memory retention analysis |

Production memory analysis mein retained size useful hota hai, especially jab cache large object graphs hold kar rahi ho.

---

## 5. Why Cache Size Is Not Equal to Heap Size

Consider:

```java
Caffeine.newBuilder()
        .maximumSize(100_000)
        .build();
```

Is configuration mein maximum 100,000 entries specify ki gayi hain.

Lekin:

```text
100,000 Entries != 100,000 Bytes
```

Aur:

```text
maximumSize(100_000)
!=
100 MB Heap Reservation
```

Example:

### Cache A

```java
record ProductSummary(
        Long id,
        String name
) {}
```

### Cache B

```java
record ProductDetails(
        Long id,
        String name,
        String description,
        List<String> images,
        Map<String, String> attributes,
        List<Review> reviews
) {}
```

Dono caches mein 10,000 entries ho sakti hain.

Lekin ProductDetails cache ka memory consumption substantially higher ho sakta hai.

**Conclusion:** Capacity plan karte waqt entry count ke saath object graph ka size bhi consider karna zaroori hai.

---

## 6. maximumSize() vs maximumWeight()

Caffeine memory capacity manage karne ke liye do important approaches provide karta hai.

### 6.1 maximumSize()

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .build();
```

Meaning:

- Maximum 10,000 entries.
- Entry count based capacity.
- Simple and easy to configure.
- Individual entries ke actual memory size ko consider nahi karta.

Use when:

- Cache values relatively uniform size ki hain.
- Workload predictable hai.
- Entry count based limit sufficient hai.

### 6.2 maximumWeight()

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumWeight(100_000)
                .weigher((Long key, Product value) -> {
                    return value.name().length();
                })
                .build();
```

Meaning:

- Cache entries ko application-defined weight assign hota hai.
- Total configured weight limit ke according eviction hoti hai.
- Weight actual JVM bytes nahi hota.

Example:

```text
Product A:
Name length = 10
Weight      = 10

Product B:
Name length = 50
Weight      = 50

Total Weight = 60
```

### Comparison

| Feature | maximumSize | maximumWeight |
|---|---|---|
| Capacity basis | Entry count | Application-defined weight |
| Different-sized values | Does not distinguish | Can distinguish |
| Actual heap bytes | No | No |
| Custom Weigher | Not required | Required |
| Complexity | Low | Higher |

**Important:** `maximumSize()` aur `maximumWeight()` ko same cache builder par competing capacity limits ke roop mein configure nahi karna chahiye.

---

## 7. Designing a Weigher

Agar cache values different sizes ki hain, toh custom weight calculate kar sakte hain.

Example:

```java
record Document(
        Long id,
        String content
) {}
```

Configuration:

```java
Cache<Long, Document> documentCache =
        Caffeine.newBuilder()
                .maximumWeight(1_000_000)
                .weigher((Long key, Document document) -> {

                    return document.content().length();
                })
                .build();
```

Yahan document content length ko weight maana gaya hai.

Example:

```text
Document A = 100 characters
Document B = 500 characters
Document C = 1000 characters
```

Weight:

```text
A = 100
B = 500
C = 1000
```

### Weigher Design Considerations

- Weight calculation lightweight honi chahiye.
- Negative weight return nahi karna chahiye.
- Weight integer range mein hona chahiye.
- Value update hone par weight dobara calculate hota hai.
- Mutable value ke andar content change hone se weight automatically recalculate nahi hota.
- Weight ko actual heap bytes claim mat karo jab tak calibrated measurement available na ho.

### Production Recommendation

Immutable cache values use karo. Agar cached object update hota hai, toh updated object ko cache mein replace karo.

---

## 8. Cache Object Graph and Memory Retention

Ek common production issue hai unnecessarily large object graph cache karna.

Example:

```java
record Product(
        Long id,
        String name,
        List<ProductImage> images,
        List<Review> reviews,
        Seller seller
) {}
```

Agar API ko sirf product ID, name aur price chahiye, toh complete entity graph cache karna unnecessary memory consume kar sakta hai.

Better approach:

```java
record ProductSummary(
        Long id,
        String name,
        double price
) {}
```

### Comparison

| Full Product Object | Product Summary |
|---|---|
| More references | Fewer references |
| Larger object graph | Smaller object graph |
| More memory retention | Lower memory retention |
| Complex relationships | Simple data |
| Lazy-loading risks | Easier cache boundaries |

**Recommendation:** Cache mein API-specific DTO ya immutable projection store karo, unnecessary JPA entity graphs nahi.

---

## 9. Caffeine and Garbage Collection

Java Garbage Collector unreachable objects ko reclaim karta hai.

Lekin cache entries reachable hoti hain kyunki Caffeine cache unhe reference karta hai.

Example:

```text
GC Root
   |
   v
Spring Singleton Bean
   |
   v
Caffeine Cache
   |
   v
Cache Entry
   |
   v
Product Object
```

Product object reachable hai, isliye GC usse garbage nahi samjhega.

### Important

Garbage Collector cache ke andar se useful entries ko automatically evict karne ka replacement nahi hai.

Agar cache entries strongly reachable hain aur configured eviction/expiration conditions trigger nahi hui hain, toh woh memory retain kar sakti hain.

### Expiration and Garbage Collection

```java
Caffeine.newBuilder()
        .expireAfterWrite(Duration.ofMinutes(10))
        .build();
```

Expiration ke baad entry logically expired ho jaati hai.

Lekin physical cleanup maintenance ke through ho sakta hai.

Isliye expiration ka matlab ye nahi ki exact TTL par JVM heap immediately reduce ho jayega.

---

## 10. Understanding Cache Memory Growth

Cache memory growth ke multiple reasons ho sakte hain:

1. Maximum size bahut high configured hai.
2. Cache values ka object graph large hai.
3. Keys ka cardinality continuously increase ho raha hai.
4. Expiration policy missing hai.
5. Cache invalidation correctly nahi ho rahi.
6. Other application references objects ko retain kar rahe hain.
7. Multiple caches same data ko independently hold kar rahi hain.

### Example

```java
Cache<String, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(1_000_000)
                .build();
```

Agar average entry ka retained footprint large hai, toh one million entries JVM heap ke liye dangerous ho sakti hain.

Maximum size ko blindly high mat rakho.

---

## 11. Memory Leak vs Cache Growth

Dono concepts ko distinguish karna important hai.

### Cache Growth

Cache entries configured capacity ke andar increase ho rahi hain.

Example:

```text
Cache Size:
1000
2000
3000
4000
5000
```

Ye expected behavior ho sakta hai.

### Memory Leak

Objects application mein unnecessarily reachable bane rehte hain aur expected lifecycle ke baad bhi release nahi hote.

Example:

```java
public class ProductService {

    private static final List<Product> PRODUCTS =
            new ArrayList<>();

    public void process(Product product) {
        PRODUCTS.add(product);
    }
}
```

Yahan static list objects ko continuously retain kar sakti hai.

### Comparison

| Cache Growth | Memory Leak |
|---|---|
| Expected cache population ho sakti hai | Unintended retention |
| Cache capacity controls relevant | References and lifecycle investigate karna hota hai |
| Eviction may control growth | Eviction alone may not solve it |
| Cache metrics help | Heap dump and reference analysis help |

**Important:** High heap usage ko automatically memory leak declare mat karo. Pehle identify karo ki memory kis object graph ke paas retained hai.

---

## 12. JVM Heap Configuration

Java application ke heap ko JVM flags se configure kar sakte hain.

Example:

```bash
java \
  -Xms512m \
  -Xmx2g \
  -jar application.jar
```

### Explanation

| Flag | Purpose |
|---|---|
| `-Xms512m` | Initial heap size |
| `-Xmx2g` | Maximum heap size |

Yahan:

```text
Initial Heap = 512 MB
Maximum Heap = 2 GB
```

Ye JVM heap limits hain, total container memory limits nahi.

### Container Memory

Container mein total memory consumption mein ye sab include ho sakta hai:

- Java heap.
- Metaspace.
- Thread stacks.
- Direct buffers.
- JIT code cache.
- Native libraries.
- Other JVM native allocations.

Isliye container memory limit ko sirf `-Xmx` ke equal configure karna risky ho sakta hai.

Example:

```text
Container Memory Limit = 2 GB
Maximum Heap           = 2 GB
```

Is configuration mein non-heap/native memory ke liye sufficient headroom nahi bachega.

---

## 13. JVM Memory Monitoring Commands

### 13.1 Check Java Process

```bash
jps -l
```

Java processes list karega.

### 13.2 Check JVM Flags

```bash
jcmd <PID> VM.flags
```

Active JVM flags inspect karega.

### 13.3 Check Heap Information

```bash
jcmd <PID> GC.heap_info
```

Heap-related information show karega.

### 13.4 Generate Heap Dump

```bash
jcmd <PID> GC.heap_dump /tmp/application.hprof
```

Heap dump generate karega.

**Warning:** Heap dump generation production application par operational impact daal sakti hai. File size large ho sakta hai aur sensitive data contain ho sakta hai. Disk capacity, access permissions aur execution impact assess karke hi run karo.

### 13.5 Analyze Heap Dump

Tools:

- Eclipse Memory Analyzer (MAT)
- VisualVM
- Java Mission Control
- JDK Flight Recorder

Official reference:

https://docs.oracle.com/en/java/javase/21/docs/specs/man/jcmd.html

---

## 14. Spring Boot Cache Memory Monitoring

Spring Boot Actuator ke through cache size metric available ho sakti hai, depending on cache instrumentation.

Example:

```bash
curl http://localhost:8080/actuator/metrics/cache.size
```

Cache-specific filter:

```bash
curl "http://localhost:8080/actuator/metrics/cache.size?tag=cache:products"
```

Caffeine ke native cache se approximate entry count bhi inspect kar sakte hain:

```java
long estimatedSize = nativeCache.estimatedSize();
```

### Important Difference

```text
estimatedSize()
```

Entries ka approximate count provide karta hai.

Ye heap bytes provide nahi karta.

Similarly:

```text
cache.size
```

Micrometer cache instrumentation mein generally entry-count oriented gauge hota hai, actual JVM bytes nahi.

Actual memory investigation ke liye heap dump, JVM metrics aur object graph analysis use karo.

---

## 15. Finding Native Caffeine Cache in Spring Boot

Agar Spring Cache abstraction use kar rahe hain, toh native Caffeine cache access kar sakte hain.

Example:

```java
Cache springCache =
        cacheManager.getCache("products");

if (springCache instanceof CaffeineCache caffeineCache) {

    com.github.benmanes.caffeine.cache.Cache<Object, Object>
            nativeCache = caffeineCache.getNativeCache();

    long estimatedSize = nativeCache.estimatedSize();

    CacheStats stats = nativeCache.stats();
}
```

Imports:

```java
import org.springframework.cache.Cache;
import org.springframework.cache.caffeine.CaffeineCache;

import com.github.benmanes.caffeine.cache.CacheStats;
```

**Important:** Native cache access provider-specific hota hai. Agar future mein Redis ya kisi aur cache provider par switch karte ho, toh ye code change karna padega.

---

## 16. Reducing Cache Memory Consumption

Production mein memory optimize karne ke liye ye strategies use kar sakte hain.

### 16.1 Cache Only Required Fields

Large entity graph ke badle lightweight DTO cache karo.

```java
record ProductSummary(
        Long id,
        String name,
        double price
) {}
```

### 16.2 Configure Maximum Size

```java
Caffeine.newBuilder()
        .maximumSize(50_000)
        .build();
```

Capacity workload aur measured memory footprint ke according choose karo.

### 16.3 Configure Expiration

```java
Caffeine.newBuilder()
        .maximumSize(50_000)
        .expireAfterAccess(Duration.ofMinutes(20))
        .build();
```

Inactive entries ko expire karne ke liye useful ho sakta hai.

### 16.4 Use Negative Caching Carefully

Missing records ko cache karna repeated database queries reduce kar sakta hai.

Lekin negative entries ko short TTL aur proper invalidation ke saath manage karo.

### 16.5 Avoid Duplicate Caches

Same data ko multiple independent caches mein unnecessarily store mat karo.

### 16.6 Avoid Large Collections

Agar API ko 10 records chahiye, toh unnecessarily complete collection cache mat karo.

### 16.7 Prefer Immutable Objects

Immutable objects unexpected object graph changes aur weight recalculation issues reduce karte hain.

---

## 17. Cache Capacity Planning

Production mein cache capacity guess karke configure nahi karni chahiye.

Ek basic estimation process:

### Step 1: Identify Expected Entries

Example:

```text
Expected Entries = 50,000
```

### Step 2: Estimate Entry Footprint

Suppose profiling ke through average retained footprint ka approximate estimate:

```text
Average Entry Footprint = 2 KB
```

### Step 3: Calculate Approximate Memory

\[
50,000 \times 2 KB = 100,000 KB
\]

Approximately:

```text
Cache Data Estimate = 100 MB
```

### Step 4: Add Operational Headroom

Actual heap consumption mein internal metadata, references, object layout, temporary allocations aur workload fluctuations bhi include honge.

Isliye 100 MB ko exact cache heap consumption mat samjho.

### Step 5: Validate with Profiling

Use:

- Heap dump.
- JFR.
- Memory Analyzer.
- Load testing.
- GC logs.
- Application metrics.

### Capacity Planning Table

| Parameter | Example |
|---|---:|
| Expected entries | 50,000 |
| Estimated footprint per entry | 2 KB |
| Approximate data estimate | 100 MB |
| Heap limit | 2 GB |
| Cache budget | Workload measurement se decide hoga |

**Important:** Entry footprint estimate ko production heap allocation ka exact measurement nahi samajhna chahiye. Isko initial planning estimate ke roop mein use karo.

---

## 18. Production Example – Cache Configuration

```java
@Configuration
@EnableCaching
public class CacheConfiguration {

    @Bean
    public CacheManager cacheManager() {

        CaffeineCacheManager cacheManager =
                new CaffeineCacheManager("products");

        cacheManager.setCaffeine(
                Caffeine.newBuilder()
                        .maximumSize(50_000)
                        .expireAfterWrite(Duration.ofMinutes(15))
                        .recordStats()
        );

        return cacheManager;
    }
}
```

### Configuration Decision

| Setting | Reason |
|---|---|
| `maximumSize(50_000)` | Entry count bounded |
| `expireAfterWrite(15 min)` | Data freshness window |
| `recordStats()` | Monitoring support |

Ye example starting configuration hai, universal production recommendation nahi.

Actual values workload, heap budget, data freshness requirements aur load testing ke basis par tune karo.

---

## 19. Common Memory Management Mistakes

| Mistake | Impact | Solution |
|---|---|---|
| Very high maximumSize | Heap pressure | Capacity planning |
| Large JPA entity graphs | Excessive memory retention | DTO/projection caching |
| No expiration policy | Unwanted long retention | Appropriate expiration/invalidation |
| Assuming maximumWeight means bytes | Incorrect memory estimate | Treat weight as logical units |
| Ignoring native memory | Container OOM | Heap + non-heap monitoring |
| Caching mutable objects | Unexpected retained graph | Immutable values |
| Ignoring heap dumps | Root cause unclear | Object graph analysis |
| Overusing cache instances | Duplicate memory usage | Cache ownership and lifecycle |
| Ignoring GC pauses | Increased latency | GC and heap monitoring |

---

## 20. Practical Lab – Memory Management

### Step 1: Create a Cache

```java
Cache<Long, ProductSummary> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .recordStats()
                .build();
```

### Step 2: Populate Cache

```java
for (long id = 1; id <= 10_000; id++) {

    cache.put(
            id,
            new ProductSummary(
                    id,
                    "Product-" + id,
                    100.0
            )
    );
}
```

### Step 3: Inspect Cache Size

```java
System.out.println(cache.estimatedSize());
```

### Step 4: Inspect Heap

```bash
jcmd <PID> GC.heap_info
```

### Step 5: Generate Heap Dump

```bash
jcmd <PID> GC.heap_dump /tmp/cache-demo.hprof
```

### Step 6: Analyze with MAT

Inspect:

- Caffeine-related objects.
- ProductSummary objects.
- Retained heap.
- Dominator tree.
- Large object graphs.

### Step 7: Compare

Do the same experiment with a larger Product object containing nested collections.

Compare:

- Heap usage.
- Object count.
- Retained size.
- GC behavior.

### Step 8: Optimize

Replace large objects with lightweight DTOs and compare again.

**Expected learning:** Same entry count ke bawajood object graph change hone se memory consumption significantly change ho sakta hai.

---

## 21. Interview Questions

### Q1. Does Caffeine maximumSize() limit JVM memory?

No. It limits the maximum number of cache entries, not actual heap bytes.

### Q2. What is the difference between maximumSize() and maximumWeight()?

`maximumSize()` entry count limit karta hai, jabki `maximumWeight()` application-defined entry weights ke aggregate ko limit karta hai.

### Q3. Does maximumWeight() represent actual memory in bytes?

No. Weight application-defined logical units hote hain. Actual heap memory measure karne ke liye profiling tools use karne chahiye.

### Q4. Can Garbage Collector remove entries from a Caffeine cache automatically?

GC cache ke strongly reachable entries ko normally reclaim nahi kar sakta. Caffeine ki eviction, expiration aur invalidation policies entries ko remove karne mein help karti hain.

### Q5. What is retained heap?

Retained heap kisi object ke removal ke baad reclaim ho sakne wali dominated object graph memory ka estimate represent karta hai.

### Q6. How do you investigate high cache memory usage?

Cache size and metrics inspect karo, heap dump generate karo, dominator tree analyze karo aur large retained object graphs identify karo.

### Q7. What is the difference between cache growth and memory leak?

Cache growth expected bounded population ho sakti hai. Memory leak unintended object retention hai.

### Q8. Why should we avoid caching large JPA entity graphs?

Large entity graphs unnecessary memory retain kar sakte hain aur lazy-loading/session-related issues create kar sakte hain. DTOs generally safer cache boundaries provide karte hain.

### Q9. Is JVM heap equal to container memory?

No. Container memory mein heap ke alawa metaspace, thread stacks, direct buffers aur native memory bhi include hoti hai.

### Q10. How do you plan cache capacity?

Expected entry count, measured object footprint, heap budget, workload, GC behavior aur load testing ke basis par.

---

## 22. Chapter 19 – Practical Checklist

### JVM Memory

- [ ] Understand JVM heap.
- [ ] Understand non-heap memory.
- [ ] Understand shallow size.
- [ ] Understand retained size.
- [ ] Understand object graph.

### Caffeine Memory

- [ ] Understand cache entry memory.
- [ ] Understand maximumSize.
- [ ] Understand maximumWeight.
- [ ] Implement custom Weigher.
- [ ] Understand expiration and memory cleanup.
- [ ] Avoid unnecessary object graphs.

### JVM Monitoring

- [ ] Use `jps`.
- [ ] Use `jcmd`.
- [ ] Inspect heap information.
- [ ] Generate heap dump safely.
- [ ] Analyze heap dump using MAT.
- [ ] Understand GC behavior.

### Production

- [ ] Plan cache capacity.
- [ ] Monitor heap utilization.
- [ ] Monitor container memory.
- [ ] Monitor GC pauses.
- [ ] Use immutable DTOs.
- [ ] Avoid duplicate caches.
- [ ] Validate with load testing.

---

## 23. References

1. [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
2. [Caffeine Eviction Documentation](https://github.com/ben-manes/caffeine/wiki/Eviction)
3. [Java 21 JVM Documentation](https://docs.oracle.com/en/java/javase/21/)
4. [JDK jcmd Documentation](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jcmd.html)
5. [Eclipse Memory Analyzer](https://eclipse.dev/mat/)
6. [Java Flight Recorder](https://docs.oracle.com/en/java/javase/21/jfapi/)

---

## 24. Next Chapter

# Chapter 20 – Production Problems and Failure Scenarios

Next chapter mein hum Caffeine ke real-world production issues cover karenge:

- Cache stampede.
- Cache penetration.
- Cache avalanche.
- Stale data.
- Database overload.
- Cache invalidation failures.
- Concurrent update problems.
- Application restart and cold cache.
- Multi-instance cache inconsistency.
- Failure handling and recovery.
- Production troubleshooting strategies.
