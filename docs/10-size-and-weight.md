# Chapter 10 – Caffeine Size and Weight Management

## 1. Introduction to Cache Size Management

Caffeine ek in-memory cache hai. Iska matlab cache entries JVM heap memory consume karti hain.

Agar hum cache ki maximum capacity define nahi karte, toh application mein unnecessary memory consumption ka risk ho sakta hai.

Example:

Maan lo hum Product Service mein 10 lakh products cache kar rahe hain.

```java
Cache<Long, Product> cache = Caffeine.newBuilder()
        .build();
```

Is configuration mein maximum entry count define nahi ki gayi.

Agar application continuously new entries cache karti rahe, toh memory consumption badh sakta hai.

Is problem ko control karne ke liye Caffeine provide karta hai:

1. `maximumSize()`
2. `maximumWeight()`
3. `weigher()`

Inka purpose cache capacity ko bounded rakhna hai.

---

## 2. Understanding maximumSize()

`maximumSize()` cache mein maximum number of entries define karta hai.

Example:

```java
Cache<Long, String> cache = Caffeine.newBuilder()
        .maximumSize(1000)
        .build();
```

Meaning:

- Cache maximum approximately 1000 entries retain karega.
- New entries aane par capacity pressure create ho sakta hai.
- Caffeine apni eviction policy ke according entries remove kar sakta hai.

### 2.1 Practical Example

```java
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;

public class MaximumSizeDemo {

    public static void main(String[] args) {

        Cache<Integer, String> cache = Caffeine.newBuilder()
                .maximumSize(3)
                .build();

        cache.put(1, "Product-A");
        cache.put(2, "Product-B");
        cache.put(3, "Product-C");
        cache.put(4, "Product-D");

        cache.cleanUp();

        System.out.println("Estimated cache size: " + cache.estimatedSize());
    }
}
```

Possible output:

```text
Estimated cache size: 3
```

**Important:** `estimatedSize()` approximate count return karta hai. Eviction maintenance-based ho sakti hai, isliye har operation ke baad exact synchronous eviction sequence assume nahi karna chahiye.

### 2.2 When Should We Use maximumSize()?

Jab cache entries ka approximate memory footprint relatively similar ho.

Examples:

- Small configuration objects
- Product category lookup
- Country codes
- Status mappings
- Small reference data

---

## 3. Understanding maximumWeight()

`maximumWeight()` cache ke liye maximum aggregate weight define karta hai.

Example:

```java
Cache<Long, String> cache = Caffeine.newBuilder()
        .maximumWeight(1000)
        .weigher((Long key, String value) -> value.length())
        .build();
```

Yahan:

- Maximum weight = 1000
- Har entry ka weight = String ki length
- Total retained weight configured limit ke andar manage hota hai.

**Important:** `maximumWeight()` bytes ya JVM heap memory directly measure nahi karta.

Weight application-defined logical value hoti hai. Agar bytes jaisa behavior chahiye, toh application ko estimated byte cost calculate karke return karna hoga.

---

## 4. Understanding Weigher()

`Weigher<K,V>` interface define karta hai ki kisi cache entry ka weight kitna hoga.

Iska method:

```java
int weigh(K key, V value);
```

Example:

```java
import com.github.benmanes.caffeine.cache.Weigher;

Weigher<Long, String> weigher = (key, value) -> value.length();
```

Agar values ki lengths alag-alag hain, toh har entry ka weight bhi alag hoga.

### 4.1 Practical Example

```java
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;

public class MaximumWeightDemo {

    public static void main(String[] args) {

        Cache<Integer, String> cache = Caffeine.newBuilder()

                .maximumWeight(20)

                .weigher((Integer key, String value) -> value.length())

                .build();

        cache.put(1, "Java");        // Weight = 4
        cache.put(2, "Spring");      // Weight = 6
        cache.put(3, "Hibernate");   // Weight = 9

        cache.cleanUp();

        System.out.println("Estimated entries: " + cache.estimatedSize());
    }
}
```

Total logical weight:

```text
Java       = 4
Spring     = 6
Hibernate  = 9

Total      = 19
```

Ab agar hum ek aur entry insert karte hain:

```java
cache.put(4, "Microservices"); // Weight = 13
```

Total requested logical weight:

```text
19 + 13 = 32
```

Maximum weight 20 hai.

Caffeine apni eviction policy ke according entries evict kar sakta hai, taaki retained weight configured limit ke andar rahe.

Exact eviction victim ko hardcode nahi karna chahiye.

---

## 5. maximumSize vs maximumWeight

| Feature | maximumSize | maximumWeight |
|---|---|---|
| Capacity basis | Entry count | Aggregate logical weight |
| Weight calculation | Not required | Weigher required |
| Entry sizes different | No direct distinction | Yes |
| Configuration complexity | Simple | More complex |
| Typical use | Similar-sized entries | Different-sized entries |

### 5.1 Example

Maan lo cache mein three products hain:

| Product | Approximate Object Cost |
|---|---:|
| Product A | Small |
| Product B | Medium |
| Product C | Large |

`maximumSize(1000)` teeno entries ko count ke basis par equal treat karega.

`maximumWeight()` mein hum application-defined weight ke basis par different entries ko different cost assign kar sakte hain.

---

## 6. Custom Weigher for Domain Objects

Real applications mein cache values sirf Strings nahi hoti.

Example:

```java
public record Product(
        Long id,
        String name,
        String description,
        String category
) {}
```

Hum Product ke fields ke according approximate weight calculate kar sakte hain.

```java
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;

public class ProductCacheConfig {

    public Cache<Long, Product> productCache() {

        return Caffeine.newBuilder()

                .maximumWeight(100_000)

                .weigher((Long key, Product product) -> {

                    int weight = 100;

                    weight += product.name().length();
                    weight += product.description().length();
                    weight += product.category().length();

                    return weight;
                })

                .build();
    }
}
```

Yahan weight approximate logical units mein calculate ho raha hai.

Ye actual Java object memory size nahi hai.

### 6.1 Production Consideration

Agar object mein nested collections, arrays, large strings ya binary data hai, toh weight calculation carefully design karni hogi.

Example:

```java
public record Product(
        Long id,
        String name,
        byte[] imageData
) {}
```

Aise object ke liye image size ko weight calculation mein consider karna sensible ho sakta hai.

Lekin actual heap footprint mein object headers, references, alignment aur nested object overhead bhi hota hai.

Isliye custom weight ko exact heap measurement claim nahi karna chahiye.

---

## 7. maximumWeight Configuration Rules

### 7.1 Weigher is Required

`maximumWeight()` use karte waqt `weigher()` provide karna zaroori hai.

```java
Caffeine.newBuilder()
        .maximumWeight(10_000)
        .weigher((key, value) -> 1)
        .build();
```

Agar har entry ka weight 1 hai, toh behavior conceptually entry-count limit ke similar ho jayega.

### 7.2 Weight Must Be Non-negative

Weigher ko non-negative integer return karna chahiye.

Negative weight return karne se invalid configuration/operation error aa sakta hai.

### 7.3 Weight Is Static Between Writes

Caffeine weight ko entry create/update hone par calculate karta hai.

Agar cached value internally mutate ho jaye, toh uska weight automatically recalculate nahi hota.

Example:

```java
List<String> values = new ArrayList<>();

cache.put(1L, values);

values.add("A");
values.add("B");
values.add("C");
```

Agar list mutate hui hai, toh Caffeine ko automatically updated weight ka pata nahi chalega.

**Recommended:** Cached values immutable rakho, ya mutation ke baad entry ko update/reinsert karo.

### 7.4 Do Not Configure Both Capacity Strategies

Ek cache ke liye `maximumSize()` aur `maximumWeight()` ko competing capacity configurations ke roop mein combine nahi karna chahiye.

Select one:

```java
.maximumSize(10_000)
```

OR

```java
.maximumWeight(100_000)
.weigher((key, value) -> calculateWeight(value))
```

---

## 8. Cache Capacity Planning

Production mein capacity decide karne se pehle workload samajhna zaroori hai.

Example:

Maan lo:

- Expected entries: 50,000
- Average approximate logical weight: 200 units
- Total logical weight: 10,000,000 units

Calculation:

```text
Total Weight = Entry Count × Average Weight

Total Weight = 50,000 × 200

Total Weight = 10,000,000
```

Ye application-defined logical weight calculation hai, JVM heap memory estimate nahi.

### 8.1 Memory Planning Considerations

Capacity planning mein ye factors consider karo:

1. JVM heap size
2. Average cached object size
3. Object graph size
4. Number of cache instances
5. Other application memory usage
6. Garbage collection behavior
7. Concurrent request volume
8. Expected cache hit ratio

### 8.2 Example: Multiple Cache Instances

Suppose application mein three caches hain:

| Cache | Capacity |
|---|---:|
| Product Cache | 10,000 entries |
| Category Cache | 1,000 entries |
| User Cache | 5,000 entries |

Total configured entry limits:

```text
10,000 + 1,000 + 5,000 = 16,000
```

Lekin iska matlab 16,000 objects ka fixed memory allocation nahi hai.

Actual memory usage object sizes aur JVM behavior par depend karega.

---

## 9. Cache Eviction and Weight Management

Caffeine capacity pressure handle karne ke liye Window TinyLFU-based eviction strategy use karta hai.

Chapter 08 mein humne eviction architecture detail mein cover kiya tha.

Yahan important relationship samjho:

```text
New Entry
    |
    v
Calculate Entry Weight
    |
    v
Check Capacity Pressure
    |
    v
Admission / Eviction Decision
    |
    v
Retain or Evict Entries
```

Important:

- Weight decide karta hai capacity accounting kaise hogi.
- Eviction policy decide karti hai kaun-si entries retain ya evict karni chahiye.
- Admission policy decide karne mein help karti hai ki incoming entry ko cache mein jagah milni chahiye ya nahi.

---

## 10. Monitoring Cache Capacity

Caffeine cache statistics enable karne ke liye `recordStats()` configure kar sakte hain.

```java
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;

Cache<Long, String> cache = Caffeine.newBuilder()
        .maximumSize(10_000)
        .recordStats()
        .build();
```

Stats:

```java
var stats = cache.stats();

System.out.println("Hit Count: " + stats.hitCount());
System.out.println("Miss Count: " + stats.missCount());
System.out.println("Eviction Count: " + stats.evictionCount());
System.out.println("Estimated Size: " + cache.estimatedSize());
```

Important metrics:

| Metric | Meaning |
|---|---|
| `estimatedSize()` | Approximate current entry count |
| `hitCount()` | Cache hits |
| `missCount()` | Cache misses |
| `evictionCount()` | Eviction count |
| `weightedSize()` | Not a standard public Cache API method |

**Note:** `recordStats()` ke bina statistics collection enabled nahi hota. Actual monitoring integration ko Micrometer/Prometheus ke through later chapters mein cover karenge.

---

## 11. Common Production Mistakes

| Mistake | Problem | Better Approach |
|---|---|---|
| Unlimited cache | Memory growth | Capacity limit configure karo |
| maximumSize for highly variable objects | Large objects disproportionate memory le sakte hain | Custom weight consider karo |
| Treating weight as bytes | Incorrect memory assumptions | Logical weight clearly define karo |
| Mutable cached objects | Weight calculation stale ho sakti hai | Immutable values use karo |
| Expensive Weigher | Cache write/update overhead | Lightweight calculation rakho |
| Too small capacity | Frequent eviction and misses | Workload ke basis par tune karo |
| Too large capacity | Heap pressure and GC overhead | Memory budget define karo |
| Ignoring other caches | Aggregate memory usage underestimated | All caches ka combined budget dekho |

---

## 12. Practical Lab – Maximum Size

### Objective

Ek small cache create karna hai jisme maximum 3 entries allowed hain.

### Implementation

```java
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;

public class CacheSizeLab {

    public static void main(String[] args) {

        Cache<Integer, String> cache = Caffeine.newBuilder()
                .maximumSize(3)
                .recordStats()
                .build();

        cache.put(1, "Java");
        cache.put(2, "Spring");
        cache.put(3, "Kafka");
        cache.put(4, "Redis");

        cache.cleanUp();

        System.out.println("Estimated Size: " + cache.estimatedSize());
        System.out.println("Evictions: " + cache.stats().evictionCount());
    }
}
```

### Expected Observation

- Four entries insert ki gayi.
- Configured maximum size 3 hai.
- Maintenance ke baad cache approximately 3 entries retain karega.
- Eviction statistics mein eviction observe ho sakti hai.

Exact retained keys ko assume mat karna; policy ke internal decisions aur maintenance timing par depend karta hai.

---

## 13. Practical Lab – Maximum Weight

### Objective

String length ko entry weight banakar maximum logical weight 20 configure karna.

```java
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;

public class CacheWeightLab {

    public static void main(String[] args) {

        Cache<Integer, String> cache = Caffeine.newBuilder()

                .maximumWeight(20)

                .weigher((Integer key, String value) -> value.length())

                .recordStats()

                .build();

        cache.put(1, "Java");
        cache.put(2, "Spring");
        cache.put(3, "Hibernate");
        cache.put(4, "Microservices");

        cache.cleanUp();

        System.out.println("Estimated Size: " + cache.estimatedSize());
        System.out.println("Evictions: " + cache.stats().evictionCount());
    }
}
```

### Verification Points

- [ ] Maximum weight configured.
- [ ] Weigher implemented.
- [ ] Different entries have different weights.
- [ ] Capacity pressure create kiya.
- [ ] Eviction statistics inspect ki.
- [ ] Exact eviction victim assume nahi kiya.

---

## 14. Interview Questions

**Q1. What is maximumSize() in Caffeine?**

It limits the maximum number of cache entries retained by the cache.

**Q2. What is maximumWeight()?**

It limits the aggregate application-defined weight of cache entries.

**Q3. What is Weigher?**

`Weigher<K,V>` interface define karta hai ki har cache entry ka logical weight kitna hoga.

**Q4. Is maximumWeight equivalent to JVM heap memory limit?**

No. Weight application-defined hota hai. It does not directly measure actual JVM heap consumption.

**Q5. What happens if a cached mutable object changes after insertion?**

Caffeine automatically weight recalculate nahi karta. Entry update/reinsert karni chahiye.

**Q6. Can maximumSize and maximumWeight be configured together?**

They are alternative capacity strategies. Ek cache ke liye inmein se ek select karna chahiye.

**Q7. Why should we use immutable cache values?**

Immutability unexpected mutations, thread-safety issues aur stale weight calculations ka risk reduce karti hai.

**Q8. Does maximumSize reserve memory upfront?**

No. It limits retained entry count; it does not preallocate memory for all entries.

**Q9. What is cache capacity planning?**

Workload, object sizes, heap budget, number of caches aur expected access patterns ko consider karke cache capacity decide karna.

**Q10. What is the relationship between weight and eviction?**

Weight capacity accounting define karta hai; eviction policy capacity pressure mein entries retain ya remove karne ka decision manage karti hai.

---

## 15. Chapter 10 – Practical Checklist

- [ ] Understand cache capacity.
- [ ] Understand `maximumSize()`.
- [ ] Implement maximum-size cache.
- [ ] Understand `maximumWeight()`.
- [ ] Understand `Weigher<K,V>`.
- [ ] Implement custom weight calculation.
- [ ] Understand logical weight vs actual memory.
- [ ] Understand mutable value implications.
- [ ] Understand capacity planning.
- [ ] Monitor eviction statistics.
- [ ] Understand aggregate memory across caches.
- [ ] Complete maximum-size lab.
- [ ] Complete maximum-weight lab.

---

## 16. References

- [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
- [Caffeine Wiki – Eviction](https://github.com/ben-manes/caffeine/wiki/Eviction)
- [Caffeine Javadoc](https://javadoc.io/doc/com.github.ben-manes.caffeine/caffeine/latest/index.html)

---

## 17. Next Chapter

**Chapter 11 – Caffeine Loading Strategies**

Next chapter mein hum cover karenge:

- Manual loading
- Cache-Aside loading
- `Cache.get(key, mappingFunction)`
- `LoadingCache`
- `CacheLoader`
- `load()` and `loadAll()`
- Database integration
- Bulk loading
- Cache stampede considerations
- Production loading strategies
