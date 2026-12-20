# Chapter 06: Basic Caffeine Implementation

## 1. Introduction

Pichhle chapter mein humne Caffeine dependency add karna aur basic cache create karna seekha tha.

Ab hum Caffeine ke core APIs detail mein samjhenge.

Is chapter ke learning objectives:

1. Cache interface
2. Cache creation
3. put()
4. getIfPresent()
5. get()
6. get(key, mappingFunction)
7. invalidate()
8. invalidateAll()
9. asMap()
10. LoadingCache
11. Cache testing

---

## 2. Caffeine Cache Interface

Caffeine ka `Cache` interface key-value based in-memory cache provide karta hai.

Example:

```java
Cache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(1_000)
                .build();
```

Yahan:

| Part | Meaning |
|---|---|
| Cache | Caffeine cache interface |
| Long | Key ka data type |
| Product | Value ka data type |
| maximumSize(1000) | Maximum entry count |
| build() | Cache instance create karta hai |

Cache ka generic structure:

```java
Cache<K, V>
```

- `K` = Key
- `V` = Value

Example:

```java
Cache<String, String> cache;
Cache<Long, Product> productCache;
Cache<Long, List<Product>> productListCache;
```

---

## 3. Basic Project Structure

Is chapter ke examples ke liye hum ye structure use karenge:

```text
caffeine-demo/
|
+-- src/
    |
    +-- main/
    |   |
    |   +-- java/com/example/caffeine/
    |       |
    |       +-- Product.java
    |       +-- ProductCacheService.java
    |       +-- CaffeineDemoApplication.java
    |
    +-- test/
        |
        +-- java/com/example/caffeine/
            |
            +-- ProductCacheServiceTest.java
```

### Product.java

```java
package com.example.caffeine;

public record Product(
        Long id,
        String name,
        double price
) {
}
```

Java record immutable data carrier provide karta hai. Is example mein hum product object ko cache mein store karenge.

---

## 4. Cache Creation

Cache create karne ke liye `Caffeine.newBuilder()` use hota hai.

```java
Cache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(1_000)
                .build();
```

### Builder Configuration

| Method | Purpose |
|---|---|
| maximumSize() | Maximum number of entries |
| maximumWeight() | Maximum configured weight |
| expireAfterWrite() | Write ke baad expiration |
| expireAfterAccess() | Last access ke baad expiration |
| recordStats() | Cache statistics enable |
| build() | Cache instance create |

Abhi hum basic implementation par focus karenge. In configurations ko aage dedicated chapters mein detail se cover karenge.

---

## 5. put() – Cache Mein Data Insert Karna

`put()` ka use cache mein key-value pair insert karne ke liye hota hai.

```java
productCache.put(
        101L,
        new Product(101L, "Laptop", 75000)
);
```

Conceptually:

```text
Key       Value
------------------------------
101       Laptop, 75000
```

Agar same key dobara insert karte hain:

```java
productCache.put(
        101L,
        new Product(101L, "Gaming Laptop", 95000)
);
```

Toh existing mapping replace ho jayegi.

Important:

`put()` database mein data save nahi karta. Yeh sirf in-memory cache update karta hai.

---

## 6. getIfPresent() – Cache Se Data Read Karna

`getIfPresent()` cache mein existing value check karta hai.

```java
Product product = productCache.getIfPresent(101L);
```

Do possible cases:

### Case 1: Key Present

```text
Cache:
101 -> Laptop

Request:
101

Result:
Laptop
```

### Case 2: Key Absent

```text
Cache:
101 -> Laptop

Request:
102

Result:
null
```

Important:

`getIfPresent()` cache miss par database ya loader ko automatically call nahi karta.

Null handling:

```java
Product product = productCache.getIfPresent(101L);

if (product != null) {
    System.out.println(product.name());
} else {
    System.out.println("Product not found in cache");
}
```

---

## 7. get() – Cache Value Ya Loader

Caffeine ke `Cache` interface mein `get()` ka important overload hai:

```java
V get(K key, Function<? super K, ? extends V> mappingFunction)
```

Example:

```java
Product product = productCache.get(101L, key -> {
    System.out.println("Loading product from database");

    return productRepository.findById(key)
            .orElseThrow();
});
```

Behavior:

1. Caffeine cache mein key check karega.
2. Value present hai toh existing value return karega.
3. Value missing hai toh mapping function execute karega.
4. Successfully returned value cache mein store hogi.
5. Value caller ko return hogi.

Conceptual flow:

```text
             get(101)
                 |
                 v
            Cache Lookup
                 |
           +-----+-----+
           |           |
           v           v
         Found       Missing
           |           |
           v           v
       Return       Loader
       Cached         |
       Value           v
                   Load Data
                       |
                       v
                  Store Cache
                       |
                       v
                   Return
```

### Important Null Behavior

Agar mapping function `null` return karta hai, toh Caffeine us value ko cache nahi karta.

Agar loader exception throw karta hai, toh load fail hota hai aur exception caller tak propagate hota hai.

---

## 8. getIfPresent() vs get()

| Feature | getIfPresent() | get(key, function) |
|---|---|---|
| Cache lookup | Yes | Yes |
| Cache miss | null | Loader execute |
| Automatic loading | No | Yes, through supplied function |
| Store loaded value | No | Yes, if non-null |
| Use case | Cache-only lookup | Cache-aside loading |

Example:

```java
// Cache-only lookup
Product product = productCache.getIfPresent(101L);

// Cache lookup + load on miss
Product loadedProduct = productCache.get(101L, key ->
        productRepository.findById(key).orElseThrow()
);
```

---

## 9. invalidate() – Specific Entry Remove Karna

`invalidate()` ek specific key ko cache se remove karta hai.

```java
productCache.invalidate(101L);
```

Before:

```text
101 -> Laptop
102 -> Mobile
103 -> Monitor
```

After:

```text
102 -> Mobile
103 -> Monitor
```

Use cases:

- Product update
- Product delete
- User profile update
- Configuration change

Example:

```java
public void updateProduct(Product product) {

    productRepository.save(product);

    productCache.invalidate(product.id());
}
```

Yahan pehle database update ho raha hai, phir cached entry invalidate ho rahi hai.

Note: Production mein database update aur cache invalidation ke beech failure window ho sakti hai. Distributed systems mein is problem ko separately handle karna padta hai.

---

## 10. invalidateAll() – Complete Cache Clear Karna

`invalidateAll()` cache ki saari entries invalidate karta hai.

```java
productCache.invalidateAll();
```

Before:

```text
101 -> Laptop
102 -> Mobile
103 -> Monitor
```

After:

```text
Cache Empty
```

Use cases:

- Bulk data refresh
- Configuration reload
- Administrative cache reset
- Test cleanup

Production mein bina reason complete cache clear karna avoid karo, kyunki uske baad database par sudden load badh sakta hai.

---

## 11. asMap() – Cache Ko Map View Ke Through Access Karna

Caffeine `asMap()` method provide karta hai.

```java
ConcurrentMap<Long, Product> productMap =
        productCache.asMap();
```

Isse cache ko concurrent map view ke through access kar sakte hain.

Examples:

```java
// Check key
boolean exists = productMap.containsKey(101L);

// Get value
Product product = productMap.get(101L);

// Insert value
productMap.put(102L, new Product(102L, "Mobile", 30000));

// Remove value
productMap.remove(102L);

// Current mapping count
int size = productMap.size();
```

Important:

`asMap()` cache ka separate copy nahi deta. Yeh cache-backed map view hai.

Isliye map ke through changes cache ko affect karte hain.

Caffeine ki expiration aur eviction policies phir bhi apply hoti hain.

---

## 12. LoadingCache

Ab tak humne `Cache` interface use kiya.

Caffeine ek aur useful abstraction provide karta hai:

`LoadingCache<K, V>`

Ismein loader cache create karte waqt configure hota hai.

Example:

```java
LoadingCache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(1_000)
                .build(key -> {

                    System.out.println("Loading from database");

                    return productRepository.findById(key)
                            .orElseThrow();
                });
```

Ab value retrieve karna:

```java
Product product = productCache.get(101L);
```

Cache miss par configured loader automatically execute hoga.

### Cache vs LoadingCache

| Feature | Cache | LoadingCache |
|---|---|---|
| Loader | get() call par supply | Build time par configure |
| get(key) | Loading function overload nahi | Available |
| Cache miss | Loader optional | Configured loader execute |
| Use case | Flexible loading | Common reusable loading logic |

### LoadingCache Example

```java
LoadingCache<Long, String> cache =
        Caffeine.newBuilder()
                .maximumSize(100)
                .build(key -> "Product-" + key);

String product = cache.get(101L);

System.out.println(product);
```

Output:

```text
Product-101
```

Important:

Agar loader `null` return karta hai, toh Caffeine null value cache nahi karta. LoadingCache loader ko non-null value return karni chahiye; missing data ko exception ya suitable non-null representation ke through handle karo.

---

## 13. getAll() – Multiple Keys Load Karna

LoadingCache multiple keys ke liye `getAll()` support karta hai.

```java
Map<Long, Product> products =
        productCache.getAll(List.of(101L, 102L, 103L));
```

Isse multiple keys retrieve ki ja sakti hain.

Default behavior mein missing keys ke liye loader invoke hota hai. Custom bulk loading behavior ke liye `build()` mein `CacheLoader` ka `loadAll()` implement kiya ja sakta hai.

Important:

`getAll()` ko database mein guaranteed single SQL query mat samjho. Actual bulk loading behavior loader implementation par depend karta hai.

---

## 14. Cache Invalidation Example

Ek simple service example:

```java
package com.example.caffeine;

import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;

public class ProductCacheService {

    private final Cache<Long, Product> cache;

    public ProductCacheService() {

        this.cache = Caffeine.newBuilder()
                .maximumSize(1_000)
                .build();
    }

    public void cacheProduct(Product product) {
        cache.put(product.id(), product);
    }

    public Product getProduct(Long id) {
        return cache.getIfPresent(id);
    }

    public void removeProduct(Long id) {
        cache.invalidate(id);
    }

    public void clearCache() {
        cache.invalidateAll();
    }

    public long cacheSize() {
        return cache.estimatedSize();
    }
}
```

Yeh standalone in-memory service hai. Abhi database integration intentionally include nahi ki gayi hai.

---

## 15. Unit Testing

Cache implementation ko test karna important hai.

Example using JUnit 5:

```java
package com.example.caffeine;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

class ProductCacheServiceTest {

    private ProductCacheService cacheService;

    @BeforeEach
    void setUp() {
        cacheService = new ProductCacheService();
    }

    @Test
    void shouldStoreAndRetrieveProduct() {

        Product product =
                new Product(101L, "Laptop", 75000);

        cacheService.cacheProduct(product);

        Product result = cacheService.getProduct(101L);

        assertEquals(product, result);
    }

    @Test
    void shouldReturnNullWhenProductIsMissing() {

        Product result = cacheService.getProduct(999L);

        assertNull(result);
    }

    @Test
    void shouldInvalidateProduct() {

        Product product =
                new Product(101L, "Laptop", 75000);

        cacheService.cacheProduct(product);

        cacheService.removeProduct(101L);

        assertNull(cacheService.getProduct(101L));
    }

    @Test
    void shouldClearAllEntries() {

        cacheService.cacheProduct(
                new Product(101L, "Laptop", 75000)
        );

        cacheService.cacheProduct(
                new Product(102L, "Mobile", 30000)
        );

        cacheService.clearCache();

        assertEquals(0, cacheService.cacheSize());
    }
}
```

Testing dependencies:

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
```

Spring Boot project mein JUnit dependencies commonly `spring-boot-starter-test` se milti hain.

---

## 16. Common Mistakes

### Mistake 1: getIfPresent() ko database loader samajhna

Galat assumption:

```java
Product product = cache.getIfPresent(101L);
```

Yeh database call nahi karta. Sirf cache check karta hai.

### Mistake 2: Cache ko database samajhna

```java
cache.put(101L, product);
```

Yeh permanent storage nahi hai.

Application restart hone par normal Caffeine cache empty ho jayega.

### Mistake 3: invalidateAll() ka excessive use

Har product update par complete cache clear karna unnecessary cache misses aur database load create kar sakta hai.

### Mistake 4: Mutable Objects Cache Karna

Agar cached object mutable hai, toh multiple callers same object reference access kar sakte hain.

Possible problems:

- Unexpected modifications
- Race conditions
- Inconsistent values

Immutable objects ya defensive copying consider karo.

### Mistake 5: Cache Miss Ko Not Found Samajhna

Cache miss ka matlab sirf itna hai ki value cache mein nahi mili.

Iska matlab yeh nahi ki database mein bhi record absent hai.

---

## 17. Practical Checklist

- [ ] Cache interface samjha
- [ ] Generic key/value types samjhe
- [ ] Caffeine builder use kiya
- [ ] put() implement kiya
- [ ] getIfPresent() implement kiya
- [ ] get(key, mappingFunction) implement kiya
- [ ] invalidate() implement kiya
- [ ] invalidateAll() implement kiya
- [ ] asMap() samjha
- [ ] LoadingCache implement kiya
- [ ] getAll() samjha
- [ ] JUnit tests likhe
- [ ] Common mistakes samjhe

---

## 18. Interview Questions

### Q1. What is the difference between Cache and LoadingCache?

`Cache` mein loading function request ke time provide kar sakte hain. `LoadingCache` mein loader cache creation ke time configure hota hai.

### Q2. What happens when getIfPresent() returns null?

Iska matlab requested key ki value cache mein present nahi hai.

### Q3. What is the purpose of invalidate()?

Specific key ki mapping remove karna.

### Q4. What is the difference between invalidate() and invalidateAll()?

`invalidate()` ek key remove karta hai, jabki `invalidateAll()` saari entries invalidate karta hai.

### Q5. Does asMap() return a copy?

Nahi. Yeh cache-backed concurrent map view return karta hai.

### Q6. Does Caffeine cache null values?

Nahi. Null values cache nahi ki jaati.

### Q7. Does LoadingCache guarantee one database query for all keys?

Nahi. Loader implementation aur requested keys ke according loading behavior depend karta hai. Bulk query ke liye custom loadAll() implement karna pad sakta hai.

---

## 19. Official References

- [Caffeine GitHub](https://github.com/ben-manes/caffeine)
- [Caffeine Wiki](https://github.com/ben-manes/caffeine/wiki)
- [Caffeine API Documentation](https://javadoc.io/doc/com.github.ben-manes.caffeine/caffeine/latest/)
- [Caffeine Population Guide](https://github.com/ben-manes/caffeine/wiki/Population)

---

## 20. Next Chapter

**Chapter 07 – Caffeine Cache Configuration**

Next chapter mein hum detail mein cover karenge:

- Caffeine Builder
- maximumSize()
- maximumWeight()
- expireAfterWrite()
- expireAfterAccess()
- refreshAfterWrite()
- recordStats()
- initialCapacity()
- executor()
- ticker()
- Custom configuration
- Configuration best practices
