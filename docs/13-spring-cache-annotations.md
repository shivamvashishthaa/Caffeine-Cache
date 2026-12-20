# Chapter 13 – Spring Cache Annotations

## 1. Introduction to Spring Cache Annotations

Chapter 12 mein humne Caffeine ko Spring Boot ke saath integrate kiya tha.

Ab hum Spring Cache annotations use karke caching operations perform karenge.

Spring Cache abstraction commonly ye annotations provide karti hai:

| Annotation | Purpose |
|---|---|
| `@Cacheable` | Cache hit par cached result return karna |
| `@CachePut` | Method execute karke result cache mein update karna |
| `@CacheEvict` | Cache se entry remove karna |
| `@Caching` | Multiple cache operations combine karna |
| `@CacheConfig` | Class-level common cache configuration |

In annotations ko samajhne se pehle ek important concept:

**Spring Cache annotations actual cache implementation nahi hain.** Ye Spring caching abstraction ke through configured `CacheManager` ko use karti hain. Hamare project mein actual provider Caffeine hai.

---

## 2. Understanding @Cacheable

`@Cacheable` ka use kisi method ka result cache karne ke liye hota hai.

Agar requested key cache mein available hai, toh Spring cached result return karta hai aur method body normally execute nahi hoti.

Agar key cache mein available nahi hai, toh method execute hota hai aur returned result cache mein store kiya jata hai.

### 2.1 Basic Syntax

```java
@Cacheable("products")
public Product getProduct(Long id) {
    return repository.findById(id).orElseThrow();
}
```

### 2.2 Execution Flow

```text
          Client Request
                |
                v
        ProductService Method
                |
                v
          Cache Lookup
                |
          +-----+-----+
          |           |
         HIT         MISS
          |           |
          v           v
     Return Cache   Execute Method
                       |
                       v
                    Database
                       |
                       v
                   Store Result
                       |
                       v
                   Return Result
```

### 2.3 Complete Example

```java
@Service
public class ProductService {

    private final ProductRepository repository;

    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }

    @Cacheable(value = "products")
    public Product getProduct(Long id) {

        System.out.println("Fetching product from database");

        return repository.findById(id)
                .orElseThrow(() ->
                        new ProductNotFoundException(id)
                );
    }
}
```

First request:

```http
GET /api/products/101
```

Expected behavior:

```text
Fetching product from database
```

Second request:

```http
GET /api/products/101
```

Agar entry abhi bhi cache mein valid hai, toh method body execute nahi hogi.

**Important:** Cache hit ka matlab method body execute nahi hui. Isliye method ke andar logging, auditing ya other mandatory side effects rakhna dangerous ho sakta hai.

---

## 3. Understanding Cache Key

Cache key decide karti hai ki method result ko kis identifier ke against store karna hai.

Example:

```java
@Cacheable(value = "products", key = "#id")
public Product getProduct(Long id) {
    return repository.findById(id).orElseThrow();
}
```

Yahan:

- Cache name: `products`
- Cache key: method argument `id`

Agar method call hota hai:

```java
getProduct(101L);
```

Toh logical cache entry:

```text
Cache Name: products
Key: 101
Value: Product Object
```

### 3.1 Default Key Generation

Agar `key` specify nahi ki, Spring default key generation use karta hai.

| Method Arguments | Default Key |
|---|---|
| No arguments | `SimpleKey.EMPTY` |
| One argument | That argument itself |
| Multiple arguments | `SimpleKey` containing arguments |

Example:

```java
@Cacheable("products")
public Product getProduct(Long id) {
    return repository.findById(id).orElseThrow();
}
```

Single argument hone ke kaaran default key effectively `id` hogi.

### 3.2 Custom Key

```java
@Cacheable(
    value = "products",
    key = "#id"
)
public Product getProduct(Long id) {
    return repository.findById(id).orElseThrow();
}
```

### 3.3 Multiple Parameters

```java
@Cacheable(
    value = "products",
    key = "#category + '-' + #page + '-' + #size"
)
public List<Product> getProducts(
        String category,
        int page,
        int size
) {
    return repository.findByCategory(category, page, size);
}
```

Example key:

```text
ELECTRONICS-0-20
```

Isse different category, page aur size ke results alag cache entries mein store honge.

---

## 4. SpEL Expressions in Cache Annotations

Spring Cache annotations mein SpEL (Spring Expression Language) use kar sakte hain.

SpEL ki help se method arguments aur returned results access kar sakte hain.

### 4.1 Common SpEL Variables

| Expression | Meaning |
|---|---|
| `#id` | Method parameter named id |
| `#p0` | First method argument |
| `#a0` | First method argument |
| `#root.methodName` | Current method name |
| `#root.targetClass` | Target class |
| `#result` | Method result, where supported |
| `#root.args` | All method arguments |

### 4.2 Example

```java
@Cacheable(
    value = "products",
    key = "#id"
)
public Product getProduct(Long id) {
    return repository.findById(id).orElseThrow();
}
```

Agar parameter name runtime mein available nahi hai, toh positional reference use kar sakte hain:

```java
@Cacheable(
    value = "products",
    key = "#p0"
)
public Product getProduct(Long id) {
    return repository.findById(id).orElseThrow();
}
```

Production mein clear parameter names ya stable key expressions prefer karo.

---

## 5. Conditional Caching – condition

Kabhi-kabhi humein har method call ka result cache nahi karna hota.

Example:

- Sirf active products cache karne hain.
- Sirf valid requests cache karni hain.
- Particular category ka data cache karna hai.

Iske liye `condition` use karte hain.

### 5.1 Example

```java
@Cacheable(
    value = "products",
    key = "#id",
    condition = "#id > 0"
)
public Product getProduct(Long id) {

    return repository.findById(id).orElseThrow();
}
```

Meaning:

- Agar `id > 0`, caching apply hogi.
- Agar condition false hai, method execute hoga, lekin cache lookup/store nahi hoga.

### 5.2 Another Example

```java
@Cacheable(
    value = "products",
    key = "#category",
    condition = "#category != null"
)
public List<Product> getProductsByCategory(String category) {

    return repository.findByCategory(category);
}
```

`condition` method execute hone se pehle evaluate hoti hai.

---

## 6. Understanding unless

`unless` bhi conditional caching ke liye use hota hai, lekin ye method execute hone ke baad evaluate hota hai.

Ismein method result ko `#result` se access kar sakte hain.

### 6.1 Example

```java
@Cacheable(
    value = "products",
    key = "#id",
    unless = "#result.price() > 100000"
)
public Product getProduct(Long id) {

    return repository.findById(id).orElseThrow();
}
```

Meaning:

- Method execute hoga.
- Product result return hoga.
- Agar price 100000 se zyada hai, toh result cache nahi hoga.
- Otherwise result cache hoga.

Example record:

```java
public record Product(
        Long id,
        String name,
        double price
) {}
```

### 6.2 condition vs unless

| Feature | condition | unless |
|---|---|---|
| Evaluation | Method execution se pehle | Method execution ke baad |
| Access to result | Generally unavailable | `#result` available |
| Purpose | Cache operation skip karna | Returned value ko cache hone se rokna |

### Important

`condition` false hone par method execute hota hai, bas caching bypass hoti hai.

`unless` true hone par method execute ho chuka hota hai, lekin returned result cache mein store nahi hota.

---

## 7. Understanding @CachePut

`@CachePut` ka purpose method execute karke uske returned result ko cache mein update karna hai.

Difference:

- `@Cacheable`: Cache hit par method skip ho sakta hai.
- `@CachePut`: Method execution force karta hai aur returned value cache mein update karta hai.

### 7.1 Example

```java
@CachePut(
    value = "products",
    key = "#product.id"
)
public Product updateProduct(Product product) {

    return repository.save(product);
}
```

Flow:

```text
       Update Request
             |
             v
       Execute Method
             |
             v
       Update Database
             |
             v
        Return Product
             |
             v
       Update Cache Entry
```

### 7.2 When Should We Use It?

- Product update
- User profile update
- Configuration update
- Existing cache value refresh karna

### 7.3 Important

`@CachePut` method execution ko skip nahi karta.

Isliye `@Cacheable` aur `@CachePut` ko same method par casually combine mat karo. Dono operations ke execution semantics alag hain aur confusing behavior create ho sakta hai.

---

## 8. Understanding @CacheEvict

`@CacheEvict` ka use cache entries remove karne ke liye hota hai.

Database mein update ya delete hone ke baad stale cache entry invalidate karne ke liye ye important hai.

### 8.1 Evict Single Entry

```java
@CacheEvict(
    value = "products",
    key = "#id"
)
public void deleteProduct(Long id) {

    repository.deleteById(id);
}
```

Is example mein product ID ke corresponding cache entry evict hogi.

### 8.2 Clear Entire Cache

```java
@CacheEvict(
    value = "products",
    allEntries = true
)
public void clearProductCache() {
    // Cache clear operation
}
```

`allEntries = true` use karne par specified cache ki saari entries remove hoti hain.

### 8.3 beforeInvocation

By default:

```java
@CacheEvict(
    value = "products",
    key = "#id"
)
```

Eviction successful method invocation ke baad hoti hai.

Agar:

```java
@CacheEvict(
    value = "products",
    key = "#id",
    beforeInvocation = true
)
```

Toh eviction method invocation se pehle hoti hai, chahe method later fail hi kyon na ho.

### 8.4 When Should We Use It?

- Product delete
- Product update ke baad invalidation
- User profile update
- Category changes
- Bulk data synchronization

---

## 9. @CachePut vs @CacheEvict

| Feature | @CachePut | @CacheEvict |
|---|---|---|
| Purpose | Cache value update | Cache entry remove |
| Method execution | Always | Normally executes |
| Cache value | Returned result | Removes selected entry |
| Use case | Update cached product | Delete/invalidate product |

Example:

```java
@CachePut(value = "products", key = "#product.id")
public Product updateProduct(Product product) {
    return repository.save(product);
}
```

Versus:

```java
@CacheEvict(value = "products", key = "#id")
public void updateProduct(Long id, Product product) {
    repository.save(product);
}
```

Dono patterns valid ho sakte hain.

Agar repository ka saved object returned value ke roop mein available hai aur cache immediately update karna hai, `@CachePut` useful hai.

Agar old cache entry remove karke next read par fresh database value load karwani hai, `@CacheEvict` useful hai.

---

## 10. Understanding @Caching

Kabhi-kabhi ek method par multiple cache operations perform karne padte hain.

Iske liye `@Caching` use kar sakte hain.

### Example

```java
@Caching(
    evict = {
        @CacheEvict(
            value = "products",
            key = "#id"
        ),
        @CacheEvict(
            value = "product-search",
            allEntries = true
        )
    }
)
public void deleteProduct(Long id) {

    repository.deleteById(id);
}
```

Yahan:

1. Product cache se specific product remove hoga.
2. Product search cache clear hogi.
3. Database delete operation execute hoga.

### When Should We Use It?

- Multiple related caches invalidate karna.
- Product detail aur search caches sync karna.
- User profile aur user summary caches invalidate karna.

---

## 11. Understanding @CacheConfig

Agar ek class ke multiple methods same cache manager ya common cache configuration use karte hain, toh `@CacheConfig` helpful hota hai.

### Example

```java
@Service
@CacheConfig(
    cacheNames = "products",
    cacheManager = "cacheManager"
)
public class ProductService {

    private final ProductRepository repository;

    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }

    @Cacheable(key = "#id")
    public Product getProduct(Long id) {

        return repository.findById(id).orElseThrow();
    }

    @CacheEvict(key = "#id")
    public void deleteProduct(Long id) {

        repository.deleteById(id);
    }
}
```

Ab har method mein `value = "products"` repeat karna zaroori nahi hai.

**Important:** Method-level settings class-level defaults ko override kar sakti hain.

---

## 12. Complete Product Service Example

Ab ek realistic service example dekhte hain.

Ismein hum use karenge:

- `@Cacheable`
- `@CachePut`
- `@CacheEvict`

```java
package com.example.product.service;

import com.example.product.entity.Product;
import com.example.product.repository.ProductRepository;

import org.springframework.cache.annotation.CacheConfig;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.cache.annotation.CachePut;
import org.springframework.cache.annotation.CacheEvict;

import org.springframework.stereotype.Service;

@Service
@CacheConfig(cacheNames = "products")
public class ProductService {

    private final ProductRepository repository;

    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }

    // Cache hit: return cached value.
    // Cache miss: execute repository lookup.
    @Cacheable(key = "#id")
    public Product getProduct(Long id) {

        return repository.findById(id)
                .orElseThrow(() ->
                        new RuntimeException("Product not found")
                );
    }

    // Always execute method and update cache with returned value.
    @CachePut(key = "#result.id")
    public Product updateProduct(Long id, Product request) {

        Product product = repository.findById(id)
                .orElseThrow(() ->
                        new RuntimeException("Product not found")
                );

        product.setName(request.getName());
        product.setPrice(request.getPrice());

        return repository.save(product);
    }

    // Remove cache entry after successful deletion.
    @CacheEvict(key = "#id")
    public void deleteProduct(Long id) {

        repository.deleteById(id);
    }
}
```

### Important Observation

`@CachePut(key = "#result.id")` method return value ke ID ko key banata hai.

Lekin update method mein agar request ID aur returned entity ID mismatch ho sakte hain, toh explicit key design aur validation zaroori hai.

Example mein `id` ke basis par existing entity update ho rahi hai, isliye `key = "#id"` bhi valid choice ho sakti hai.

---

## 13. Spring Cache Proxy Limitations

Spring Cache annotations default proxy-based interception use karti hain.

Iska matlab annotated method ko Spring-managed bean ke external call ke through invoke hona chahiye.

### 13.1 Self Invocation Problem

```java
@Service
public class ProductService {

    public Product getAnotherProduct(Long id) {

        return getProduct(id);
    }

    @Cacheable("products")
    public Product getProduct(Long id) {

        return repository.findById(id).orElseThrow();
    }
}
```

Yahan same class ke andar method call ho raha hai.

Isse self-invocation kehte hain.

Default proxy mode mein ye call caching interceptor bypass kar sakti hai.

### 13.2 Better Design

```java
@Service
public class ProductCacheService {

    @Cacheable(value = "products", key = "#id")
    public Product getProduct(Long id) {

        // Database loading logic
        return null;
    }
}
```

```java
@Service
public class ProductService {

    private final ProductCacheService cacheService;

    public ProductService(ProductCacheService cacheService) {
        this.cacheService = cacheService;
    }

    public Product getProduct(Long id) {

        return cacheService.getProduct(id);
    }
}
```

Different Spring bean ke through call hone par proxy interception work kar sakti hai.

---

## 14. Cache Key Design – Production Considerations

Cache key design incorrect hone par wrong data return ho sakta hai.

Example:

```java
@Cacheable(value = "products", key = "#category")
public List<Product> getProducts(
        String category,
        int page,
        int size
) {
    return repository.findByCategory(category, page, size);
}
```

Problem:

Agar category same hai, lekin page ya size different hai, toh same cache key use hogi.

Example:

```text
Category = ELECTRONICS
Page = 0
Size = 20
```

Aur:

```text
Category = ELECTRONICS
Page = 1
Size = 20
```

Dono same key ke under cache ho sakte hain.

Correct key:

```java
@Cacheable(
    value = "products",
    key = "#category + '-' + #page + '-' + #size"
)
public List<Product> getProducts(
        String category,
        int page,
        int size
) {
    return repository.findByCategory(category, page, size);
}
```

### Production Rules

1. All result-affecting parameters key mein include karo.
2. Tenant ID include karo, agar data tenant-specific hai.
3. Locale include karo, agar response language-specific hai.
4. Authorization-sensitive results ko blindly shared cache mein mat rakho.
5. Key format consistent rakho.
6. Key collisions avoid karo.

---

## 15. Database and Cache Consistency

Ek important production problem samjho.

Maan lo product update hua:

```text
Database: Price = 1200
Cache:    Price = 1000
```

Agar cache invalidate/update nahi hua, toh stale data return ho sakta hai.

### Strategy 1 – Cache Update

```java
@CachePut(value = "products", key = "#id")
public Product updateProduct(Long id, Product request) {
    // Save and return updated product
}
```

### Strategy 2 – Cache Invalidation

```java
@CacheEvict(value = "products", key = "#id")
public void updateProduct(Long id, Product request) {
    // Save updated product
}
```

### Which Is Better?

- Agar DB save ke baad reliable updated result available hai, cache update useful ho sakta hai.
- Agar old entry remove karke next read par database se fresh value load karni hai, eviction simple strategy hai.
- Agar database update successful ho aur cache operation fail ho jaye, toh consistency issue ho sakta hai.

**Important:** Spring Cache annotation database transaction aur cache operation ko automatically ek atomic distributed transaction nahi banati.

Critical workflows mein explicit transaction/event-based invalidation strategy consider karo.

---

## 16. Common Production Mistakes

| Mistake | Problem | Correct Approach |
|---|---|---|
| Wrong cache key | Incorrect result returned | Include all result-affecting parameters |
| `@Cacheable` on self-invocation | Cache interception bypass | Separate Spring bean |
| `@CachePut` without understanding semantics | Unexpected database execution | Use for intentional cache updates |
| Missing invalidation | Stale data | Define update/delete strategy |
| Clearing entire cache frequently | Cache miss spike | Evict targeted keys |
| Caching user-specific data with shared key | Data leakage risk | Include tenant/user context where appropriate |
| Side effects inside cacheable method | Cache hit skips method body | Keep mandatory side effects outside |
| Assuming annotations are transactional | DB/cache inconsistency | Design explicit consistency mechanism |

---

## 17. Interview Questions

**Q1. What is @Cacheable?**

It checks the cache before method execution. On a cache hit, the cached value is returned; on a miss, the method executes and its result may be cached.

**Q2. What is @CachePut?**

It always executes the method and stores its returned result in the configured cache.

**Q3. What is @CacheEvict?**

It removes one or more entries from the specified cache.

**Q4. Difference between @Cacheable and @CachePut?**

`@Cacheable` can skip method execution on a cache hit. `@CachePut` always executes the method.

**Q5. Difference between condition and unless?**

`condition` is evaluated before method execution; `unless` is evaluated after execution and can inspect `#result`.

**Q6. What is @Caching?**

It groups multiple cache operations on a single method.

**Q7. What is @CacheConfig?**

It provides common class-level cache configuration such as cache names and cache manager.

**Q8. What is SpEL?**

Spring Expression Language, used to reference method parameters, results and contextual values in cache annotations.

**Q9. What is self-invocation in Spring caching?**

An internal method call within the same bean that can bypass the default proxy-based caching interceptor.

**Q10. Does @CacheEvict make database and cache operations atomic?**

No. Spring Cache annotations do not automatically create a distributed atomic transaction across the database and cache.

---

## 18. Chapter 13 – Practical Checklist

- [ ] Understand `@Cacheable`.
- [ ] Implement cache hit and cache miss.
- [ ] Understand default key generation.
- [ ] Implement custom cache keys.
- [ ] Understand SpEL expressions.
- [ ] Understand `condition`.
- [ ] Understand `unless`.
- [ ] Implement `@CachePut`.
- [ ] Implement `@CacheEvict`.
- [ ] Understand `beforeInvocation`.
- [ ] Implement `@Caching`.
- [ ] Implement `@CacheConfig`.
- [ ] Understand proxy-based interception.
- [ ] Verify self-invocation behavior.
- [ ] Design cache keys for pagination and tenant context.
- [ ] Understand DB/cache consistency.

---

## 19. References

- [Spring Framework – Cache Annotations](https://docs.spring.io/spring-framework/reference/integration/cache/annotations.html)
- [Spring Framework – Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)
- [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)

---

## 20. Next Chapter

**Chapter 14 – Cache Invalidation Strategies**

Next chapter mein hum cover karenge:

- What is cache invalidation?
- Why invalidation is difficult
- Update vs Evict
- TTL-based invalidation
- Event-driven invalidation
- Database and cache consistency
- Multiple application instances
- Kafka-based cache invalidation
- Transactional Outbox pattern
- Cache invalidation failure scenarios
- Production architecture
