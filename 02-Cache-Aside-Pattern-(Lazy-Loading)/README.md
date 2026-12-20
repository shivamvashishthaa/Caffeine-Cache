# Cache-Aside Pattern (Lazy Loading)

**Concept:** 5 – Caching  
**Pattern:** Cache-Aside / Lazy Loading  
**Project:** MiniShop  
**Stack:** Java 21, Spring Boot, PostgreSQL, Redis / Caffeine

---

## 1 Cache-Aside Pattern kya hai?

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

## 2 First Request – Cache MISS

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

## 3 Second Request – Cache HIT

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

## 4 Java mein Cache-Aside ka Conceptual Implementation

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

## 5 Cache-Aside mein Data Update kaise hota hai?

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

## 6 Cache-Aside ke Advantages aur Disadvantages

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

## 7 Redis vs Caffeine – Cache-Aside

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

## 8 Interview Checkpoint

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
