# Chapter 09 – Caffeine Expiration Policies

## 1. Introduction to Cache Expiration

Caffeine cache mein data permanently store nahi hota. Hum configure kar sakte hain ki kisi cache entry ko kitne time tak valid rakhna hai.

Is process ko **Cache Expiration** kehte hain.

Example:

Maan lo hum Product Service mein product details cache kar rahe hain.

```java
cache.put(101L, product);
```

Agar hum chahte hain ki product cache mein maximum 10 minutes tak valid rahe, toh expiration policy configure kar sakte hain.

```java
Cache<Long, Product> cache = Caffeine.newBuilder()
        .expireAfterWrite(Duration.ofMinutes(10))
        .build();
```

Iska matlab:

- Product cache mein insert hua.
- 10 minutes ka expiration period start hua.
- Expiration period complete hone ke baad entry logically expired ho jayegi.
- Agli lookup par expired entry available nahi hogi.

**Important:** Expiration ka matlab ye nahi hai ki TTL complete hote hi entry ka memory se physical removal guaranteed hai. Caffeine maintenance ke through expired entries ko physically clean karta hai.

---

## 2. Why Do We Need Cache Expiration?

Expiration configure na karne par cache entries unnecessarily long time tak memory mein reh sakti hain.

Isse kuch problems aa sakti hain:

1. Stale data serve ho sakta hai.
2. Memory consumption badh sakta hai.
3. Old data cache mein unnecessarily retained reh sakta hai.
4. Frequently changing data ke liye cache freshness maintain karna difficult ho sakta hai.

Example:

Maan lo Product Service mein product price cache hai.

| Time | Database Price | Cache Price |
|---|---:|---:|
| 10:00 AM | 1000 | 1000 |
| 10:05 AM | 1200 | 1000 |
| 10:10 AM | 1200 | 1200 |

Agar cache invalidate ya update nahi hua, toh application old price return kar sakti hai.

Expiration stale data ki duration limit karne mein help karti hai, lekin **expiration strong consistency guarantee nahi karti**.

---

## 3. Types of Expiration Policies

Caffeine primarily three expiration configuration approaches provide karta hai:

1. `expireAfterWrite()`
2. `expireAfterAccess()`
3. `expireAfter(Expiry)`

Inke alawa `refreshAfterWrite()` bhi available hai, lekin woh expiration policy nahi hai. Uska purpose eligible entries ko refresh karna hai. Usko Chapter 17 mein detail mein cover karenge.

---

## 4. expireAfterWrite()

### 4.1 What is expireAfterWrite?

`expireAfterWrite()` entry ke last creation ya update ke baad configured duration tak entry ko valid rakhta hai.

Ismein read operation expiration timer ko reset nahi karta.

Example:

```java
Cache<Long, String> cache = Caffeine.newBuilder()
        .expireAfterWrite(Duration.ofMinutes(10))
        .build();
```

Meaning:

- Entry insert hui: 10:00 AM
- Entry read hui: 10:05 AM
- Entry read hui: 10:08 AM
- Expiration deadline: 10:10 AM

Read operations ke kaaran expiration deadline change nahi hogi.

### 4.2 Internal Timeline

| Time | Operation | Expiration Deadline |
|---|---|---|
| 10:00 | put(key, value) | 10:10 |
| 10:05 | get(key) | 10:10 |
| 10:08 | get(key) | 10:10 |
| 10:10 | Entry expires | Expired |

### 4.3 Practical Example

```java
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;

import java.time.Duration;

public class ExpireAfterWriteDemo {

    public static void main(String[] args) {

        Cache<Integer, String> cache = Caffeine.newBuilder()
                .expireAfterWrite(Duration.ofSeconds(10))
                .build();

        cache.put(1, "Product-A");

        System.out.println(cache.getIfPresent(1));

        // Read operation does not reset expireAfterWrite timer.
    }
}
```

### 4.4 When Should We Use It?

`expireAfterWrite()` useful hai jab data ko creation ya update ke baad fixed time tak hi valid rakhna ho.

Examples:

- Product catalog data
- Configuration values
- Frequently updated pricing data
- Reference/master data
- API response cache

---

## 5. expireAfterAccess()

### 5.1 What is expireAfterAccess?

`expireAfterAccess()` entry ke last access ke baad configured duration tak entry ko valid rakhta hai.

Har relevant read ya write access expiration timer ko reset kar deta hai.

Example:

```java
Cache<Long, String> cache = Caffeine.newBuilder()
        .expireAfterAccess(Duration.ofMinutes(10))
        .build();
```

Meaning:

Agar entry ko 10 minutes tak access nahi kiya gaya, toh woh expire ho jayegi.

### 5.2 Internal Timeline

| Time | Operation | Expiration Deadline |
|---|---|---|
| 10:00 | put(key, value) | 10:10 |
| 10:05 | get(key) | 10:15 |
| 10:12 | get(key) | 10:22 |
| 10:22 | No further access | Expired |

Yahan har access ke baad deadline reset ho rahi hai.

### 5.3 Practical Example

```java
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;

import java.time.Duration;

public class ExpireAfterAccessDemo {

    public static void main(String[] args) {

        Cache<Integer, String> cache = Caffeine.newBuilder()
                .expireAfterAccess(Duration.ofMinutes(5))
                .build();

        cache.put(1, "User-Profile");

        System.out.println(cache.getIfPresent(1));

        // Access refreshes the inactivity expiration window.
    }
}
```

### 5.4 When Should We Use It?

`expireAfterAccess()` useful hai jab inactive data ko cache se remove karna ho.

Examples:

- User session-like local cache entries
- Recently accessed user preferences
- Inactive user profile cache
- Frequently accessed reference objects

**Important:** Caffeine local cache ko distributed session store mat samajhna. Multi-instance applications mein session consistency ke liye shared session storage ya suitable distributed mechanism chahiye.

---

## 6. expireAfterWrite vs expireAfterAccess

| Feature | expireAfterWrite | expireAfterAccess |
|---|---|---|
| Timer starts | Creation/update | Creation/update |
| Read resets timer | No | Yes |
| Write resets timer | Yes | Yes |
| Expiration basis | Last write | Last access |
| Useful for | Fixed freshness window | Inactivity-based expiration |

### 6.1 Practical Difference

Maan lo dono caches mein 10-minute duration configured hai.

**expireAfterWrite:**

```text
10:00 - Entry created
10:05 - Entry read
10:08 - Entry read
10:10 - Entry expires
```

**expireAfterAccess:**

```text
10:00 - Entry created
10:05 - Entry read
10:15 - New expiration deadline
10:12 - Entry read
10:22 - New expiration deadline
```

### 6.2 Which One Should We Choose?

- Data ki freshness fixed time tak maintain karni hai: `expireAfterWrite()`
- Inactive entries ko expire karna hai: `expireAfterAccess()`

Blindly `expireAfterAccess()` use mat karna. Frequently accessed stale data indefinitely retained reh sakta hai, jab tak doosri policy ya invalidation usse remove na kare.

---

## 7. Custom Expiration – expireAfter(Expiry)

Kabhi-kabhi har cache entry ke liye same expiration duration suitable nahi hoti.

Example:

- Product A: 5 minutes
- Product B: 15 minutes
- Product C: 30 minutes

Aise scenarios mein Caffeine ka `Expiry<K, V>` interface use kar sakte hain.

Ismein hum individual entries ke liye expiration duration define kar sakte hain.

### 7.1 Expiry Interface

Caffeine `Expiry` interface mein three methods hote hain:

| Method | Purpose |
|---|---|
| `expireAfterCreate()` | New entry create hone par expiration |
| `expireAfterUpdate()` | Existing entry update hone par expiration |
| `expireAfterRead()` | Entry read hone par remaining duration |

### 7.2 Custom Expiry Example

```java
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;
import com.github.benmanes.caffeine.cache.Expiry;

import java.util.concurrent.TimeUnit;

record Product(
        Long id,
        String name,
        String category
) {}

public class CustomExpiryDemo {

    public static void main(String[] args) {

        Cache<Long, Product> cache = Caffeine.newBuilder()

                .expireAfter(new Expiry<Long, Product>() {

                    @Override
                    public long expireAfterCreate(
                            Long key,
                            Product product,
                            long currentTime) {

                        return getExpirationNanos(product);
                    }

                    @Override
                    public long expireAfterUpdate(
                            Long key,
                            Product product,
                            long currentTime,
                            long currentDuration) {

                        return getExpirationNanos(product);
                    }

                    @Override
                    public long expireAfterRead(
                            Long key,
                            Product product,
                            long currentTime,
                            long currentDuration) {

                        // Preserve the existing remaining duration.
                        return currentDuration;
                    }
                })

                .build();

        cache.put(
                101L,
                new Product(101L, "Laptop", "ELECTRONICS")
        );

        cache.put(
                102L,
                new Product(102L, "Book", "BOOKS")
        );
    }

    private static long getExpirationNanos(Product product) {

        if ("ELECTRONICS".equals(product.category())) {
            return TimeUnit.MINUTES.toNanos(5);
        }

        if ("BOOKS".equals(product.category())) {
            return TimeUnit.MINUTES.toNanos(30);
        }

        return TimeUnit.MINUTES.toNanos(10);
    }
}
```

### 7.3 Understanding Custom Expiry Methods

**expireAfterCreate():**

Jab new entry insert hoti hai, tab call hota hai.

Is example mein category ke according initial expiration duration return ho rahi hai.

**expireAfterUpdate():**

Jab existing entry update hoti hai, tab call hota hai.

Hum updated product ke according expiration dobara calculate kar rahe hain.

**expireAfterRead():**

Jab entry read hoti hai, tab call hota hai.

Example mein `currentDuration` return kiya hai, jisse read operation remaining expiration duration ko preserve karta hai.

Agar read par duration reset karni hai, toh appropriate new duration return kar sakte hain.

### 7.4 Important Rules

- Expiration duration nanoseconds mein return hoti hai.
- `currentTime` Caffeine ke ticker ka time value hai; ise wall-clock timestamp samajhkar `System.currentTimeMillis()` se compare mat karna.
- Negative duration return nahi karni chahiye.
- `Long.MAX_VALUE` ka use unbounded expiration duration represent karne ke liye kiya ja sakta hai.
- Expiry callbacks ko lightweight aur fast rakho.
- Expiry callbacks ke andar database/network calls mat karo.

---

## 8. Expiration Maintenance and Physical Cleanup

Ek important concept samajhna zaroori hai.

TTL complete hone ka matlab ye nahi ki entry usi instant memory se physically delete ho jayegi.

Caffeine expiration ko logically enforce karta hai aur maintenance operations ke through expired entries ko physically remove karta hai.

Example:

```java
Cache<Integer, String> cache = Caffeine.newBuilder()
        .expireAfterWrite(Duration.ofSeconds(5))
        .build();

cache.put(1, "Hello");

// After expiration, expired entry is not available.
System.out.println(cache.getIfPresent(1));

// Request maintenance to process pending cleanup.
cache.cleanUp();
```

`cleanUp()` pending maintenance ko process karne mein help karta hai.

**Production note:** Har request ke baad `cleanUp()` call karna recommended approach nahi hai. Caffeine normal cache operations aur maintenance mechanisms ke through cleanup manage karta hai.

---

## 9. Scheduler – Prompt Expiration Cleanup

Agar cache mostly idle rehta hai, toh expired entries ki physical cleanup ko prompt karne ke liye scheduler configure kar sakte hain.

Caffeine supported releases mein:

```java
import com.github.benmanes.caffeine.cache.Caffeine;
import com.github.benmanes.caffeine.cache.Scheduler;

import java.time.Duration;

var cache = Caffeine.newBuilder()
        .expireAfterWrite(Duration.ofMinutes(10))
        .scheduler(Scheduler.systemScheduler())
        .build();
```

`Scheduler.systemScheduler()` expiration maintenance ko prompt karne mein help karta hai.

Important differences:

- Scheduler expiration cleanup ko prompt karta hai.
- Scheduler TTL duration decide nahi karta.
- Scheduler refresh-after-write ka replacement nahi hai.
- Exact API availability ko selected Caffeine release ke against verify karna chahiye.

---

## 10. Expiration Policy Configuration Rules

Caffeine builder mein static expiration aur variable expiration ke beech selection important hai.

### 10.1 Do Not Configure Multiple Expiration Policies Together

In expiration policies mein se ek select karo:

```java
.expireAfterWrite(...)
```

OR

```java
.expireAfterAccess(...)
```

OR

```java
.expireAfter(...)
```

Inko ek hi cache builder par multiple competing expiration policies ke roop mein configure nahi karna chahiye. Caffeine conflicting expiration configuration reject kar sakta hai.

### 10.2 Can We Combine Expiration with Refresh?

Haan, supported configuration mein expiration aur refresh ka use saath ho sakta hai.

Example:

```java
LoadingCache<Long, Product> cache = Caffeine.newBuilder()
        .maximumSize(10_000)
        .expireAfterWrite(Duration.ofMinutes(30))
        .refreshAfterWrite(Duration.ofMinutes(5))
        .build(productRepository::findById);
```

Is example mein:

- 5 minutes ke baad entry refresh ke liye eligible hoti hai.
- Refresh access-triggered hota hai, scheduled timer refresh nahi.
- Refresh ke dauran old value serve ho sakti hai.
- 30 minutes ke baad entry expire ho sakti hai.

`refreshAfterWrite()` ko Chapter 17 mein detail mein samjhenge.

---

## 11. Testing Expiration Without Thread.sleep()

Production-quality tests mein `Thread.sleep()` avoid karna chahiye.

Reason:

- Tests slow hote hain.
- CI environment mein flaky ho sakte hain.
- Timing unpredictable ho sakti hai.

Better approach: controllable `Ticker` use karo.

### 11.1 Custom Ticker

```java
import com.github.benmanes.caffeine.cache.Ticker;

import java.util.concurrent.atomic.AtomicLong;

public class ManualTicker implements Ticker {

    private final AtomicLong nanos = new AtomicLong();

    @Override
    public long read() {
        return nanos.get();
    }

    public void advance(long duration, java.util.concurrent.TimeUnit unit) {
        nanos.addAndGet(unit.toNanos(duration));
    }
}
```

### 11.2 JUnit 5 Test

```java
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;
import org.junit.jupiter.api.Test;

import java.time.Duration;
import java.util.concurrent.TimeUnit;

import static org.junit.jupiter.api.Assertions.*;

class ExpirationTest {

    @Test
    void shouldExpireEntryAfterWriteDuration() {

        ManualTicker ticker = new ManualTicker();

        Cache<Integer, String> cache = Caffeine.newBuilder()
                .expireAfterWrite(Duration.ofSeconds(10))
                .ticker(ticker)
                .build();

        cache.put(1, "Product-A");

        assertEquals("Product-A", cache.getIfPresent(1));

        ticker.advance(9, TimeUnit.SECONDS);

        assertEquals("Product-A", cache.getIfPresent(1));

        ticker.advance(1, TimeUnit.SECONDS);

        assertNull(cache.getIfPresent(1));
    }
}
```

Is test mein actual 10 seconds wait nahi karna padta.

Hum manually ticker ka time advance karte hain.

Isse expiration tests deterministic aur fast bante hain.

---

## 12. Production-Level Expiration Design

Expiration duration select karna sirf technical decision nahi hai. Iska direct impact data freshness, database load aur application behavior par hota hai.

Example:

| Data Type | Example Expiration Strategy |
|---|---|
| Product details | Fixed write-based TTL |
| Product category | Longer write-based TTL |
| User preferences | Inactivity-based TTL, if appropriate |
| Frequently changing price | Short TTL + explicit invalidation |
| Static configuration | Longer TTL + controlled refresh/invalidation |

Ye values illustrative hain, universal production defaults nahi.

### 12.1 TTL Too Short

Problems:

- Frequent cache misses
- Database load increase
- Cache hit ratio decrease
- Higher application latency

### 12.2 TTL Too Long

Problems:

- Stale data serve hone ka risk
- Old values unnecessarily retained
- Data freshness requirements violate ho sakti hain

### 12.3 Recommended Approach

1. Business freshness requirement define karo.
2. Data update frequency samjho.
3. Cache hit/miss metrics monitor karo.
4. Explicit invalidation strategy define karo.
5. TTL ko workload ke according tune karo.
6. Database load aur stale-data incidents observe karo.

---

## 13. Common Mistakes

| Mistake | Problem | Correct Approach |
|---|---|---|
| `expireAfterAccess()` everywhere | Frequently accessed stale data retained reh sakta hai | Data freshness requirement ke according choose karo |
| TTL ko consistency samajhna | Update ke baad stale data immediately disappear nahi hota | Explicit invalidation/update strategy rakho |
| Multiple expiration policies configure karna | Conflicting builder configuration | One expiration strategy select karo |
| `Thread.sleep()` in tests | Slow/flaky tests | Controllable Ticker use karo |
| `cleanUp()` on every request | Unnecessary maintenance overhead | Normal Caffeine maintenance use karo |
| Expiry callback mein DB call | Cache maintenance slow ho sakti hai | Callback lightweight rakho |
| Very long TTL without invalidation | Stale data risk | TTL + invalidation combine karo |

---

## 14. Interview Questions

**Q1. What is cache expiration?**

Cache expiration ek mechanism hai jisme cache entry configured time ya inactivity period ke baad logically unavailable ho jati hai.

**Q2. Difference between expireAfterWrite and expireAfterAccess?**

`expireAfterWrite` last creation/update ke basis par expiration calculate karta hai. `expireAfterAccess` last access ke basis par expiration calculate karta hai.

**Q3. Does expireAfterWrite reset on read?**

No. Read operation `expireAfterWrite` timer reset nahi karta.

**Q4. Does expireAfterAccess reset on read?**

Yes. Relevant access operation inactivity expiration window reset karta hai.

**Q5. What is custom expiration?**

Custom expiration mein `Expiry<K,V>` interface use karke individual entries ke liye expiration duration define kar sakte hain.

**Q6. What is the purpose of expireAfterRead()?**

Ye decide karta hai ki read ke baad entry ki remaining expiration duration kya hogi.

**Q7. Does Caffeine immediately remove an expired entry from memory?**

Not necessarily. Expired entry logically unavailable hoti hai, jabki physical cleanup maintenance ke through hoti hai.

**Q8. What is the purpose of cleanUp()?**

Pending cache maintenance aur expired-entry cleanup process karne mein help karta hai.

**Q9. What is the purpose of Ticker?**

Ticker cache ke time measurement ko control karta hai. Testing mein controllable time advance karke expiration verify kar sakte hain.

**Q10. Is TTL sufficient for cache consistency?**

No. TTL stale-data exposure ko limit karta hai, lekin strong consistency guarantee nahi karta. Explicit invalidation/update strategy bhi zaroori ho sakti hai.

---

## 15. Chapter 09 – Practical Checklist

- [ ] Understand cache expiration.
- [ ] Understand `expireAfterWrite()`.
- [ ] Understand `expireAfterAccess()`.
- [ ] Compare write-based and access-based expiration.
- [ ] Implement custom `Expiry<K,V>`.
- [ ] Understand `expireAfterCreate()`.
- [ ] Understand `expireAfterUpdate()`.
- [ ] Understand `expireAfterRead()`.
- [ ] Understand logical expiration vs physical cleanup.
- [ ] Understand `cleanUp()`.
- [ ] Understand scheduler-based cleanup.
- [ ] Test expiration with custom Ticker.
- [ ] Understand TTL and cache consistency.
- [ ] Choose expiration policy based on business requirements.

---

## 16. References

- [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
- [Caffeine Wiki – Eviction](https://github.com/ben-manes/caffeine/wiki/Eviction)
- [Caffeine Javadoc](https://javadoc.io/doc/com.github.ben-manes.caffeine/caffeine/latest/index.html)

---

## 17. Next Chapter

**Chapter 10 – Caffeine Size and Weight Management**

Next chapter mein hum cover karenge:

- `maximumSize()`
- `maximumWeight()`
- `weigher()`
- Entry count vs estimated weight
- Memory management strategy
- Large objects cache karne ke risks
- Cache capacity planning
- Practical size/weight experiments
- Production-level configuration decisions
