# Chapter 12 – Spring Boot Integration with Caffeine

## 1. Introduction

Ab tak humne Caffeine ko standalone Java application mein use karna seekha:

```java
Cache<Long, Product> cache = Caffeine.newBuilder()
        .maximumSize(10_000)
        .build();
```

Lekin real-world Spring Boot applications mein caching ko centrally manage karna useful hota hai.

Spring Boot caching abstraction provide karta hai, jiske through application caching implementation se loosely coupled reh sakti hai.

Spring Cache abstraction ke saath hum Caffeine integrate kar sakte hain.

### Architecture

```text
              Client Request
                    |
                    v
             Spring Controller
                    |
                    v
              Product Service
                    |
                    v
             Spring Cache Layer
                    |
                    v
             CacheManager
                    |
                    v
             Caffeine Provider
                    |
              +-----+-----+
              |           |
             HIT         MISS
              |           |
              v           v
          Return Data   Database
                          |
                          v
                      Cache Store
                          |
                          v
                      Return Data
```

---

## 2. Understanding Spring Cache Abstraction

Spring Cache ek abstraction hai jo application ko different caching providers ke saath work karne deti hai.

Examples:

- Caffeine
- Redis
- JCache providers
- Other supported cache implementations

Application ka service layer Spring Cache annotations use kar sakta hai. Actual caching implementation configured provider handle karta hai.

### Without Spring Cache

Application manually cache lookup aur insertion manage karti hai.

```java
Product product = cache.getIfPresent(id);

if (product == null) {
    product = repository.findById(id).orElseThrow();
    cache.put(id, product);
}
```

### With Spring Cache

```java
@Cacheable(value = "products", key = "#id")
public Product getProduct(Long id) {
    return repository.findById(id).orElseThrow();
}
```

Spring caching interceptor method invocation ke around cache behavior manage karta hai.

**Important:** Spring Cache abstraction aur Caffeine engine same cheez nahi hain.

| Component | Responsibility |
|---|---|
| Spring Cache | Caching abstraction |
| CacheManager | Cache instances manage karta hai |
| CaffeineCacheManager | Spring aur Caffeine ko integrate karta hai |
| Caffeine | Actual in-memory caching engine |

Annotations ki detailed working Chapter 13 mein cover hogi.

---

## 3. Add Caffeine Dependencies

Maven project mein Spring Boot caching aur Caffeine dependencies add karni hongi.

### 3.1 Maven Dependencies

```xml
<dependencies>

    <!-- Spring Boot caching abstraction -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-cache</artifactId>
    </dependency>

    <!-- Caffeine cache provider -->
    <dependency>
        <groupId>com.github.ben-manes.caffeine</groupId>
        <artifactId>caffeine</artifactId>
    </dependency>

    <!-- Spring Data JPA -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

</dependencies>
```

**Version management:**

- Spring Boot parent/BOM ko compatible versions manage karne do, jahan dependency management available ho.
- Agar Caffeine version managed nahi hai, toh verified compatible version explicitly configure karo.
- Spring Boot 3.x aur 4.x ke dependencies ko blindly mix mat karo.
- Selected Spring Boot release ki dependency compatibility verify karo.

### 3.2 Dependency Verification

Maven:

```bash
mvn dependency:tree
```

Specific dependency:

```bash
mvn dependency:tree -Dincludes=com.github.ben-manes.caffeine:caffeine
```

Compilation:

```bash
mvn clean compile
```

---

## 4. Enable Caching in Spring Boot

Spring Boot application mein annotation-driven caching enable karne ke liye `@EnableCaching` use karte hain.

### 4.1 Main Application Class

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cache.annotation.EnableCaching;

@SpringBootApplication
@EnableCaching
public class ProductApplication {

    public static void main(String[] args) {

        SpringApplication.run(
                ProductApplication.class,
                args
        );
    }
}
```

### 4.2 What Does @EnableCaching Do?

`@EnableCaching` Spring caching infrastructure enable karta hai.

Iske baad Spring cache annotations ko process kar sakta hai, jaise:

- `@Cacheable`
- `@CachePut`
- `@CacheEvict`
- `@Caching`

Ye annotations Chapter 13 mein detail mein cover honge.

**Important:** `@EnableCaching` khud Caffeine cache create nahi karta. Cache provider aur manager configure karna bhi zaroori hai.

---

## 5. Understanding CacheManager

Spring mein `CacheManager` ek central abstraction hai jo application ke named caches ko manage karta hai.

Example:

```text
CacheManager
    |
    +---- products
    |
    +---- categories
    |
    +---- users
    |
    +---- configurations
```

Application named cache retrieve kar sakti hai:

```java
Cache cache = cacheManager.getCache("products");
```

`CacheManager` ka role:

1. Named caches manage karna.
2. Cache lookup provide karna.
3. Application ko cache implementation se decouple karna.
4. Different cache providers ke integration ko support karna.

---

## 6. Understanding CaffeineCacheManager

`CaffeineCacheManager` Spring Cache abstraction ko Caffeine ke saath integrate karta hai.

Spring application mein hum ise bean ke roop mein configure kar sakte hain.

### 6.1 Basic Configuration

```java
import com.github.benmanes.caffeine.cache.Caffeine;
import org.springframework.cache.CacheManager;
import org.springframework.cache.annotation.EnableCaching;
import org.springframework.cache.caffeine.CaffeineCacheManager;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.time.Duration;

@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public CacheManager cacheManager() {

        CaffeineCacheManager cacheManager =
                new CaffeineCacheManager("products");

        cacheManager.setCaffeine(
                Caffeine.newBuilder()
                        .maximumSize(10_000)
                        .expireAfterWrite(Duration.ofMinutes(10))
                        .recordStats()
        );

        return cacheManager;
    }
}
```

### 6.2 Understanding Configuration

| Configuration | Purpose |
|---|---|
| `CaffeineCacheManager` | Spring cache manager create karta hai |
| `"products"` | Named cache register karta hai |
| `setCaffeine()` | Caffeine builder configure karta hai |
| `maximumSize()` | Maximum entry count limit |
| `expireAfterWrite()` | Write-based expiration |
| `recordStats()` | Cache statistics enable karta hai |

### 6.3 Important

Agar `CaffeineCacheManager` ko predefined cache names ke saath configure kiya hai, toh ye caches predefined mode mein operate kar sakta hai.

Agar manager ko bina cache names ke configure kiya hai, toh default behavior mein dynamically named caches create ho sakte hain.

Production mein cache names explicitly define karna generally easier to maintain hota hai.

---

## 7. Complete Spring Boot Project Structure

Ab ek example project structure dekhte hain.

```text
product-service/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/product/
│   │   │       │
│   │   │       ├── ProductApplication.java
│   │   │       │
│   │   │       ├── config/
│   │   │       │   └── CacheConfig.java
│   │   │       │
│   │   │       ├── controller/
│   │   │       │   └── ProductController.java
│   │   │       │
│   │   │       ├── service/
│   │   │       │   └── ProductService.java
│   │   │       │
│   │   │       ├── repository/
│   │   │       │   └── ProductRepository.java
│   │   │       │
│   │   │       └── entity/
│   │   │           └── Product.java
│   │   │
│   │   └── resources/
│   │       └── application.yml
│   │
│   └── test/
│       └── java/
│
└── pom.xml
```

---

## 8. Create Product Entity

```java
package com.example.product.entity;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "products")
public class Product {

    @Id
    private Long id;

    private String name;

    private Double price;

    public Product() {
    }

    public Product(Long id, String name, Double price) {
        this.id = id;
        this.name = name;
        this.price = price;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public Double getPrice() {
        return price;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setPrice(Double price) {
        this.price = price;
    }
}
```

Production projects mein monetary values ke liye `Double` ke badle `BigDecimal` use karna better hota hai.

---

## 9. Create ProductRepository

```java
package com.example.product.repository;

import com.example.product.entity.Product;
import org.springframework.data.jpa.repository.JpaRepository;

public interface ProductRepository
        extends JpaRepository<Product, Long> {
}
```

Spring Data JPA repository database operations provide karegi.

---

## 10. Create ProductService

```java
package com.example.product.service;

import com.example.product.entity.Product;
import com.example.product.repository.ProductRepository;

import org.springframework.cache.annotation.Cacheable;
import org.springframework.stereotype.Service;

@Service
public class ProductService {

    private final ProductRepository repository;

    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }

    @Cacheable(
            value = "products",
            key = "#id"
    )
    public Product getProduct(Long id) {

        System.out.println("Fetching product from database");

        return repository.findById(id)
                .orElseThrow(() ->
                        new RuntimeException("Product not found")
                );
    }
}
```

Yahan `@Cacheable` ka use kiya hai.

Detailed behavior:

- First request par cache miss.
- Method execute hoga.
- Database se product fetch hoga.
- Result cache mein store hoga.
- Next request par cache hit ho sakta hai.
- Cache hit par method body normally execute nahi hogi.

Is annotation ki key generation, conditions, proxy limitations aur invalidation behavior next chapter mein cover karenge.

---

## 11. Create ProductController

```java
package com.example.product.controller;

import com.example.product.entity.Product;
import com.example.product.service.ProductService;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductService service;

    public ProductController(ProductService service) {
        this.service = service;
    }

    @GetMapping("/{id}")
    public Product getProduct(@PathVariable Long id) {

        return service.getProduct(id);
    }
}
```

---

## 12. application.yml Configuration

Example:

```yaml
spring:

  application:
    name: product-service

  datasource:
    url: jdbc:postgresql://localhost:5432/product_db
    username: product_user
    password: ${DB_PASSWORD}

  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
```

Caffeine configuration hum Java `CacheConfig` class mein kar rahe hain.

Agar Spring Boot properties ke through provider configuration karni hai, toh selected Boot release ki supported properties verify karo. Java configuration tab useful hoti hai jab custom builder settings aur per-cache control chahiye.

---

## 13. Multiple Named Caches

Real-world application mein ek hi cache sufficient nahi hota.

Example:

- Products
- Categories
- Users
- Configurations

Har cache ki requirements different ho sakti hain.

Example:

| Cache | Maximum Entries | Expiration |
|---|---:|---|
| products | 10,000 | 10 minutes |
| categories | 1,000 | 1 hour |
| users | 5,000 | 5 minutes |
| configurations | 500 | 30 minutes |

Agar same `Caffeine` builder sab caches ko diya jata hai, toh unke settings common ho sakte hain.

Agar different settings chahiye, toh per-cache configuration use karna hoga.

---

## 14. Per-Cache Configuration

`CaffeineCacheManager` ko custom cache instances provide karke per-cache configuration ki ja sakti hai.

```java
package com.example.product.config;

import com.github.benmanes.caffeine.cache.Caffeine;

import org.springframework.cache.CacheManager;
import org.springframework.cache.caffeine.CaffeineCache;
import org.springframework.cache.support.SimpleCacheManager;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.time.Duration;
import java.util.List;

@Configuration
public class CacheConfig {

    @Bean
    public CacheManager cacheManager() {

        CaffeineCache products = new CaffeineCache(
                "products",
                Caffeine.newBuilder()
                        .maximumSize(10_000)
                        .expireAfterWrite(Duration.ofMinutes(10))
                        .recordStats()
                        .build()
        );

        CaffeineCache categories = new CaffeineCache(
                "categories",
                Caffeine.newBuilder()
                        .maximumSize(1_000)
                        .expireAfterWrite(Duration.ofHours(1))
                        .recordStats()
                        .build()
        );

        CaffeineCache users = new CaffeineCache(
                "users",
                Caffeine.newBuilder()
                        .maximumSize(5_000)
                        .expireAfterAccess(Duration.ofMinutes(5))
                        .recordStats()
                        .build()
        );

        SimpleCacheManager cacheManager = new SimpleCacheManager();

        cacheManager.setCaches(
                List.of(products, categories, users)
        );

        return cacheManager;
    }
}
```

### 14.1 Why SimpleCacheManager Here?

Hum explicitly different configurations ke saath cache instances create kar rahe hain.

`SimpleCacheManager` in preconfigured Spring Cache instances ko manage karta hai.

Alternative approaches bhi available hain, including `CaffeineCacheManager` custom cache creation.

Is example ka purpose per-cache configuration concept samjhana hai.

### 14.2 Important Difference

| CaffeineCacheManager | SimpleCacheManager |
|---|---|
| Caffeine integration directly provide karta hai | Preconfigured Spring Cache objects manage karta hai |
| Common builder configuration convenient | Different cache configurations convenient |
| Dynamic cache creation possible in supported mode | Usually explicit cache list |
| Provider-specific management | Generic Spring cache manager |

---

## 15. Spring Cache vs Direct Caffeine API

Dono approaches ka purpose samajhna zaroori hai.

### Spring Cache

```java
@Cacheable("products")
public Product getProduct(Long id) {
    return repository.findById(id).orElseThrow();
}
```

### Direct Caffeine

```java
public Product getProduct(Long id) {

    return productCache.get(
            id,
            key -> repository.findById(key).orElseThrow()
    );
}
```

### Comparison

| Feature | Spring Cache | Direct Caffeine |
|---|---|---|
| Integration | Spring abstraction | Direct library API |
| Annotation support | Yes | No |
| Fine-grained API control | Limited by abstraction | More control |
| Framework coupling | Spring-based | Caffeine API coupling |
| Use case | Standard service caching | Custom cache behavior |

**Architectural recommendation:**

- Normal service method caching ke liye Spring Cache use kar sakte ho.
- Custom loading, advanced cache operations, async behavior ya direct cache manipulation ke liye Caffeine API useful hai.
- Dono approaches ko same data ke liye bina clear ownership strategy ke mix mat karo.

---

## 16. Important Spring Cache Proxy Limitation

Spring Cache annotations generally proxy-based interception ke through work karti hain.

Example:

```java
@Service
public class ProductService {

    @Cacheable("products")
    public Product getProduct(Long id) {
        return loadProduct(id);
    }

    public Product getAnotherProduct(Long id) {
        return getProduct(id);
    }
}
```

Yahan `getAnotherProduct()` se same object ke andar `getProduct()` call ho raha hai.

Isse self-invocation kehte hain.

Default proxy-based mode mein internal self-invocation caching interceptor ko bypass kar sakti hai.

### Recommended Approach

Cacheable method ko separate Spring bean mein move karo, aur doosre bean se inject karke call karo.

```java
@Service
public class ProductCacheService {

    @Cacheable("products")
    public Product getProduct(Long id) {
        // Load product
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

Ye proxy-based caching ke common pitfalls mein se ek hai.

---

## 17. Cache Configuration Best Practices

Production application mein:

1. `@EnableCaching` ko application configuration mein enable karo.
2. Cache names explicitly define karo.
3. Har cache ka capacity limit define karo.
4. Business requirement ke according expiration select karo.
5. `recordStats()` enable karo jab metrics required hon.
6. Mutable entities ko blindly cache mat karo.
7. Per-cache configuration use karo jab requirements different hon.
8. Cache invalidation strategy define karo.
9. Spring proxy behavior samjho.
10. Cache provider aur Spring Boot version compatibility verify karo.
11. Database load aur cache hit ratio monitor karo.
12. Local cache ko distributed cache mat samjho.

---

## 18. Common Mistakes

| Mistake | Problem | Solution |
|---|---|---|
| Missing `@EnableCaching` | Annotation-driven caching activate nahi hogi | Enable caching |
| Missing cache provider | Cache manager configuration issue | Caffeine dependency/configuration |
| Wrong cache name | Expected cache lookup fail ho sakta hai | Names consistent rakho |
| Self-invocation | Cache interception bypass ho sakti hai | Separate bean |
| One configuration for all caches | Different requirements satisfy nahi hongi | Per-cache configuration |
| Unlimited cache | Heap pressure | Capacity limit |
| Blind JPA entity caching | Lazy loading/mutation problems | DTO or immutable values |
| Treating local cache as distributed | Instances ke beech stale data | Invalidation/distributed strategy |

---

## 19. Chapter 12 – Practical Checklist

- [ ] Add Spring Boot cache dependency.
- [ ] Add Caffeine dependency.
- [ ] Verify dependency tree.
- [ ] Enable `@EnableCaching`.
- [ ] Understand Spring Cache abstraction.
- [ ] Understand `CacheManager`.
- [ ] Configure `CaffeineCacheManager`.
- [ ] Implement a named cache.
- [ ] Integrate Caffeine with ProductService.
- [ ] Test repeated service calls.
- [ ] Configure multiple named caches.
- [ ] Implement per-cache configuration.
- [ ] Compare Spring Cache and direct Caffeine APIs.
- [ ] Understand self-invocation limitation.
- [ ] Verify cache provider and Spring Boot compatibility.

---

## 20. References

- [Spring Framework – Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)
- [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/reference/)
- [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
- [Caffeine Javadoc](https://javadoc.io/doc/com.github.ben-manes.caffeine/caffeine/latest/index.html)

---

## 21. Next Chapter

**Chapter 13 – Spring Cache Annotations**

Next chapter mein hum detail mein cover karenge:

- `@Cacheable`
- `@CachePut`
- `@CacheEvict`
- `@Caching`
- `@CacheConfig`
- Cache key generation
- SpEL expressions
- Conditional caching
- `unless` vs `condition`
- Cache invalidation
- Proxy behavior
- Production annotation design
