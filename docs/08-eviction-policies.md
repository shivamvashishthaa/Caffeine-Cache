# Chapter 08: Caffeine Eviction Policies

## 1. Introduction to Cache Eviction

Cache eviction ka matlab hai cache se existing entries remove karna, taaki configured capacity maintain ki ja sake.

Suppose humne cache configure kiya:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(3)
                .build();
```

Iska matlab cache mein maximum 3 entries configure hain.

Ab hum 4 products insert karte hain:

```java
cache.put(101L, new Product(101L, "Laptop", 75000));
cache.put(102L, new Product(102L, "Mobile", 30000));
cache.put(103L, new Product(103L, "Monitor", 20000));
cache.put(104L, new Product(104L, "Keyboard", 5000));
```

Cache ko capacity maintain karni hogi.

```text
Maximum Capacity = 3

Before:
101 -> Laptop
102 -> Mobile
103 -> Monitor

New Entry:
104 -> Keyboard

After:
One existing entry may be evicted.
```

Kaunsi entry remove hogi, ye eviction policy decide karti hai.

**Important:** Caffeine eviction asynchronous/maintenance-based bookkeeping use kar sakta hai. Isliye insertion ke turant baad exact internal state ko simple textbook sequence assume nahi karna chahiye.

---

## 2. Why Is Eviction Required?

Eviction ke bina cache continuously grow kar sakta hai.

Possible problems:

1. JVM heap consumption increase hona.
2. Garbage collection pressure badhna.
3. Application latency increase hona.
4. OutOfMemoryError ka risk.
5. Unused entries memory occupy karna.
6. Useful entries ke liye memory unavailable hona.

Example:

```text
Application
    |
    v
Caffeine Cache
    |
    +-- Product 1
    +-- Product 2
    +-- Product 3
    +-- Product 4
    +-- Product 5
    |
    v
Memory Consumption
```

Eviction cache ko bounded rakhne mein help karti hai.

---

## 3. FIFO – First In First Out

FIFO ka full form hai First In First Out.

Is strategy mein sabse pehle insert hui entry ko remove kiya jata hai.

Example:

```text
Insertion Order:

A -> B -> C

New Entry:
D

FIFO Removal:
A

Remaining:
B -> C -> D
```

### Advantages

- Simple concept.
- Easy to understand.
- Insertion order ke basis par decision.

### Disadvantages

- Access frequency consider nahi karta.
- Frequently accessed old entry bhi remove ho sakti hai.
- Recency of access consider nahi karta.

### Real-world Example

Suppose kisi application mein temporary records insertion order ke according expire karne hain.

FIFO conceptually useful ho sakta hai, lekin time-based expiration ke liye TTL policies zyada appropriate hoti hain.

---

## 4. LRU – Least Recently Used

LRU ka full form hai Least Recently Used.

Is strategy mein sabse lambe time se access nahi hui entry remove karne ki tendency hoti hai.

Example:

```text
Initial Cache:

A | B | C

Access:
A

Access Order:
B -> C -> A

New Entry:
D

LRU Candidate:
B
```

Conceptually B remove hogi, kyunki woh sabse pehle last accessed thi.

### Advantages

- Recent access patterns consider karta hai.
- Frequently accessed recent entries retain karne mein help karta hai.
- Simple workloads mein useful.

### Disadvantages

- Frequency information directly consider nahi karta.
- One-time scans useful entries ko displace kar sakte hain.
- Har workload mein optimal nahi hota.

### Example: E-commerce

Suppose products access hue:

```text
Laptop  -> 100 times
Mobile  -> 80 times
Monitor -> 50 times
Mouse   -> 1 time
```

Agar access order change hota rahe, toh pure LRU ko frequency ka direct knowledge nahi hota.

---

## 5. LFU – Least Frequently Used

LFU ka full form hai Least Frequently Used.

Is strategy mein sabse kam frequently accessed entry ko remove karne ki tendency hoti hai.

Example:

```text
Product A -> 100 accesses
Product B -> 80 accesses
Product C -> 50 accesses
Product D -> 2 accesses
```

Agar capacity manage karni ho, toh D removal candidate ho sakta hai.

### Advantages

- Frequently accessed entries retain karne mein help.
- Repeated access patterns ke liye useful.

### Disadvantages

- Old access history misleading ho sakti hai.
- Recently popular ho chuki entry ko frequency advantage milne mein time lag sakta hai.
- Frequency tracking ka overhead hota hai.

---

## 6. LRU vs LFU vs FIFO

| Feature | FIFO | LRU | LFU |
|---|---|---|---|
| Full form | First In First Out | Least Recently Used | Least Frequently Used |
| Main factor | Insertion order | Recency | Frequency |
| Access history | Ignore | Last access | Access count |
| Frequency awareness | No | No | Yes |
| Recent popularity | No | Yes | Not directly |
| Implementation concept | Simple | Moderate | More complex |

Important:

Ye traditional algorithms ke conceptual models hain. Caffeine ko pure FIFO, pure LRU ya pure LFU cache kehna technically incorrect hoga.

---

## 7. Caffeine Uses Window TinyLFU

Caffeine ki eviction strategy ka core design **Window TinyLFU** hai.

Ye recency aur frequency dono ko consider karne mein help karta hai.

Traditional LRU ke comparison mein iska objective cache admission decisions ko improve karna hai.

Window TinyLFU ke important components:

1. Window segment
2. Main space
3. Frequency estimation
4. Probationary segment
5. Protected segment

---

## 8. Window Segment

Window segment new entries ko initially space deta hai.

Example:

```text
New Product
     |
     v
Window Segment
```

Isse recently accessed entries ko cache mein opportunity milti hai.

Window segment important hai kyunki sirf historical frequency par decision lene se newly popular entries disadvantage mein aa sakti hain.

---

## 9. Main Space

Main cache area mein entries ko maintain kiya jata hai.

Conceptually:

```text
+----------------------+
|     Window Space     |
+----------------------+
|                      |
|      Main Space      |
|                      |
+----------------------+
```

Window segment overflow hone par candidate entry ko main space mein admission ke liye evaluate kiya ja sakta hai.

---

## 10. TinyLFU – Frequency Estimation

TinyLFU approximate access frequency estimate karta hai.

Iske liye frequency sketch ka concept use hota hai.

Caffeine implementation mein frequency estimation ke liye compact data structures use hote hain.

Example:

```text
Product A -> Estimated Frequency: 100
Product B -> Estimated Frequency: 80
Product C -> Estimated Frequency: 50
Product D -> Estimated Frequency: 2
```

Ye exact permanent access counters nahi hain.

Frequency estimation approximate hoti hai aur old history ka influence control karne ke liye aging mechanism bhi use hota hai.

### Frequency Estimation Kyun?

Suppose ek product ko bahut saare users access karte hain.

```text
Laptop -> Frequently accessed
Mobile -> Frequently accessed
Monitor -> Frequently accessed
Rare Item -> One-time access
```

Cache ko frequently useful products retain karne mein help mil sakti hai.

---

## 11. SLRU – Segmented LRU

Caffeine ki Window TinyLFU policy mein main space ko segmented LRU style mein manage kiya jata hai.

Do important segments:

### 11.1 Probationary Segment

Newly admitted entries initially probationary area mein hoti hain.

Agar entry dobara access hoti hai, toh uski usefulness ka signal milta hai.

### 11.2 Protected Segment

Repeatedly accessed entries protected segment mein promote ho sakti hain.

```text
              Main Space
                  |
          +-------+-------+
          |               |
          v               v
     Probationary      Protected
       Segment          Segment
          |               |
          +-------+-------+
                  |
                  v
             Eviction
```

Protected segment ka purpose repeatedly useful entries ko retain karne mein help karna hai.

---

## 12. Window TinyLFU Complete Flow

Simplified flow:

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
        Main Space Candidate
                 |
                 v
       Frequency Estimation
                 |
          +------+------+
          |             |
          v             v
     New Candidate   Existing
       Favored       Candidate
          |             |
          v             v
       Admit         Reject
```

Ye conceptual diagram hai, exact internal implementation sequence nahi.

### Admission Decision

Suppose:

```text
New Candidate: Product D
Estimated Frequency: 20

Existing Candidate: Product A
Estimated Frequency: 5
```

New candidate ko admission ka advantage mil sakta hai.

Agar existing candidate ki estimated frequency higher hai, toh new candidate reject ho sakta hai.

Is process ka purpose cache pollution reduce karna hai.

---

## 13. Cache Pollution

Cache pollution ka matlab hai unnecessary entries useful cache space occupy karne lagti hain.

Example:

Suppose ek user 10,000 products ko sequentially ek-ek baar access karta hai.

```text
Product 1
Product 2
Product 3
...
Product 10000
```

Agar cache blindly har entry retain kare, toh frequently used products evict ho sakte hain.

Window TinyLFU admission mechanism one-time accesses ke impact ko reduce karne mein help karta hai.

### Cache Pollution Avoid Karne Ke Methods

- Suitable maximumSize configure karo.
- Appropriate expiration policy use karo.
- Cache only useful data.
- Workload ke against hit ratio measure karo.
- Cache key design carefully karo.
- Admission and eviction behavior understand karo.

---

## 14. maximumSize() and Eviction

Caffeine mein entry count limit configure karne ke liye:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(1_000)
                .build();
```

Iska matlab maximum 1,000 entries maintain karna.

Jab capacity pressure hota hai, Caffeine apni eviction policy ke according entries remove karta hai.

Important:

`maximumSize()` aur eviction policy alag concepts hain.

- `maximumSize()` capacity define karta hai.
- Eviction policy decide karne mein help karti hai ki capacity maintain karne ke liye kaunsi entry remove karni hai.

---

## 15. maximumWeight() and Eviction

Agar entries ka weight different hai, toh `maximumWeight()` use kar sakte hain.

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumWeight(10_000)
                .weigher((Long key, Product product) ->
                        product.name().length())
                .build();
```

Yahan:

- Maximum weight = 10,000
- Weight = Product name length

Caffeine weight ke according capacity maintain karne ke liye eviction perform kar sakta hai.

Important:

Weight ko actual heap memory bytes mat samjho.

Weigher ko stable, meaningful weight return karna chahiye. Entry update hone par weight recalculate ho sakta hai.

---

## 16. Practical Eviction Experiment

Ab hum eviction behavior test karenge.

### Product.java

```java
public record Product(
        Long id,
        String name,
        double price
) {
}
```

### EvictionDemo.java

```java
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;

public class EvictionDemo {

    public static void main(String[] args) {

        Cache<Long, Product> cache =
                Caffeine.newBuilder()
                        .maximumSize(3)
                        .recordStats()
                        .build();

        cache.put(101L, new Product(101L, "Laptop", 75000));
        cache.put(102L, new Product(102L, "Mobile", 30000));
        cache.put(103L, new Product(103L, "Monitor", 20000));

        // Introduce capacity pressure.
        cache.put(104L, new Product(104L, "Keyboard", 5000));

        // Process pending maintenance operations.
        cache.cleanUp();

        System.out.println("Estimated size: " + cache.estimatedSize());
        System.out.println("Evictions: " + cache.stats().evictionCount());
    }
}
```

Possible expected observation:

```text
Estimated size: 3
Evictions: 1
```

Exact eviction candidate ko hardcode karke expect mat karo. Caffeine ka actual policy decision workload aur internal maintenance state par depend karta hai.

---

## 17. Production Eviction Strategy

Production mein eviction configuration choose karte waqt ye questions poochho:

| Question | Why It Matters |
|---|---|
| Cache mein kitne entries expected hain? | Capacity sizing |
| Values ka size same hai? | Size vs weight |
| Access pattern kya hai? | Policy effectiveness |
| Data kitna fresh hona chahiye? | Expiration design |
| Hit ratio kya hai? | Cache effectiveness |
| JVM heap kitni available hai? | Memory safety |
| Database load kitna hai? | Cache miss impact |

### Example: Product Catalog

Suppose e-commerce application mein:

- 50,000 products hain.
- Frequently accessed products limited hain.
- Product details database mein stored hain.
- Cache local Caffeine instance hai.

Possible starting configuration:

```java
Cache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfterWrite(Duration.ofMinutes(15))
                .recordStats()
                .build();
```

Ye sirf starting example hai. Final capacity aur TTL production workload, memory profiling aur freshness requirements ke basis par decide honge.

---

## 18. Monitoring Eviction

Eviction count monitor karne ke liye:

```java
CacheStats stats = cache.stats();

System.out.println(
        "Eviction Count: " + stats.evictionCount()
);
```

Additional metrics:

```java
System.out.println("Hit Rate: " + stats.hitRate());
System.out.println("Miss Count: " + stats.missCount());
System.out.println("Load Count: " + stats.loadCount());
```

Interpretation:

- High eviction count automatically bad nahi hota.
- High eviction count ke saath low hit ratio ho toh capacity ya workload review karna chahiye.
- Low eviction count ka matlab automatically cache optimal hai, aisa bhi nahi hai.

Metrics ko time window aur traffic pattern ke saath analyze karo.

---

## 19. Common Mistakes

### Mistake 1: Caffeine ko pure LRU samajhna

Caffeine Window TinyLFU-based admission/eviction design use karta hai.

### Mistake 2: maximumSize ko memory size samajhna

Ye entry count hai, bytes ya MB nahi.

### Mistake 3: Har eviction ko performance problem samajhna

Eviction bounded cache ka normal behavior hai.

### Mistake 4: Cache size bina profiling set karna

Bahut large cache JVM heap pressure create kar sakta hai.

### Mistake 5: Frequency ko exact counter samajhna

TinyLFU approximate frequency estimation use karta hai.

### Mistake 6: Cache mein har database response store karna

Rare aur one-time accessed data cache pollution increase kar sakta hai.

---

## 20. Interview Questions

### Q1. What is cache eviction?

Cache capacity maintain karne ke liye existing entries remove karne ki process.

### Q2. What is LRU?

Least Recently Used strategy, jo least recently accessed entry ko removal candidate banati hai.

### Q3. What is LFU?

Least Frequently Used strategy, jo least frequently accessed entry ko removal candidate banati hai.

### Q4. What is FIFO?

First In First Out strategy, jo insertion order ke basis par entry remove karti hai.

### Q5. Which eviction strategy does Caffeine use?

Caffeine Window TinyLFU policy use karta hai, jo recency aur approximate frequency information combine karti hai.

### Q6. What is TinyLFU?

TinyLFU ek frequency-based admission policy hai jo approximate access frequency estimate karke admission decisions mein help karti hai.

### Q7. What is cache pollution?

Unnecessary ya low-value entries ka cache capacity occupy karna.

### Q8. What is the difference between admission and eviction?

Admission new entry ko accept karne ka decision hai. Eviction existing entry remove karne ka decision hai.

### Q9. Is high eviction count always bad?

Nahi. Isko hit ratio, workload aur memory constraints ke context mein analyze karna chahiye.

### Q10. Does maximumSize define the cache memory in MB?

Nahi. Ye maximum entry count configure karta hai.

---

## 21. Practical Checklist

- [ ] Cache eviction samjha
- [ ] FIFO samjha
- [ ] LRU samjha
- [ ] LFU samjha
- [ ] FIFO vs LRU vs LFU compare kiya
- [ ] Window TinyLFU samjha
- [ ] Window segment samjha
- [ ] Main space samjha
- [ ] Frequency estimation samjhi
- [ ] Probationary aur Protected segments samjhe
- [ ] Cache pollution samjha
- [ ] maximumSize ke saath eviction experiment kiya
- [ ] maximumWeight samjha
- [ ] Eviction metrics samjhe

---

## 22. Official References

- [Caffeine GitHub](https://github.com/ben-manes/caffeine)
- [Caffeine Eviction Wiki](https://github.com/ben-manes/caffeine/wiki/Eviction)
- [Caffeine Efficiency](https://github.com/ben-manes/caffeine/wiki/Efficiency)
- [TinyLFU Research Paper](https://arxiv.org/abs/1512.00727)

---

## 23. Next Chapter

**Chapter 09 – Caffeine Expiration Policies**

