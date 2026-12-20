# Read-Through Cache Pattern

---

## 1 Read-Through Cache kya hai?

Read-Through ek caching strategy hai jisme application directly cache se data request karti hai.

Agar requested data cache mein available nahi hai, toh cache configured loader ke through database se data fetch karwati hai.

Is pattern mein database se data load karne ki responsibility cache loading mechanism handle karta hai.

**Important:** Redis automatically PostgreSQL se data fetch nahi karta. Iske liye cache integration mein loader mechanism implement/configure karna padta hai.

---

## 2 Read-Through Architecture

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

## 3 First Request – Cache MISS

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

## 4 Second Request – Cache HIT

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

## 5 Read-Through mein Data Update ka Problem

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

## 6 Read-Through vs Cache-Aside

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

## 7 Java Implementation Concept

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

## 8 Advantages and Disadvantages

| Advantages | Disadvantages |
|---|---|
| Application code simpler ho sakta hai | Loader configure karna padta hai |
| Cache MISS automatically load mechanism handle karta hai | Stale data ka risk |
| Repeated requests cache se serve hoti hain | Cache invalidation still required |
| Lazy loading support karta hai | First request par DB latency |

---

## 9 Interview Checkpoint

**Scenario:**

- Product 101 PostgreSQL mein ₹500 ka hai.
- Read-Through cache initially empty hai.
- First request par loader PostgreSQL se ₹500 fetch karke cache mein store karta hai.
- Ab PostgreSQL mein price ₹600 update ho gaya.
- Cache invalidate nahi hui aur TTL bhi expire nahi hua.

**Question:** Next GET request par user ko ₹500 milega ya ₹600? Reason explain karo.
