# Chapter 02 – Understanding Caffeine Cache

## Table of Contents

1. What is Caffeine Cache?
2. Why Was Caffeine Introduced?
3. Why Do We Need Caffeine Instead of HashMap?
4. Caffeine vs HashMap
5. Caffeine vs ConcurrentHashMap
6. Caffeine vs Ehcache
7. Caffeine vs Redis
8. Key Features of Caffeine
9. Caffeine Architecture Overview
10. How Caffeine Stores Data
11. Caffeine Cache Types
12. Where Should We Use Caffeine?
13. Limitations of Caffeine
14. Caffeine in Real-World Applications
15. Important Caffeine Terminology
16. Key Takeaways
17. Interview Questions
18. Official References

---

## 1. What is Caffeine Cache?

Caffeine is a high-performance, Java-based, in-memory caching library.

It provides an efficient way to store frequently accessed data in application memory so that future requests can retrieve the data without repeatedly accessing the original data source.

Caffeine is commonly used in:

- Java applications.
- Spring Boot applications.
- Microservices.
- REST APIs.
- High-performance backend systems.
- Read-heavy applications.

### Simple Definition

Caffeine is a local in-memory caching library for Java that provides automatic eviction, expiration, loading, refreshing, and statistics capabilities.

### Example

Suppose we have a Spring Boot application that retrieves product information from PostgreSQL.

Without Caffeine:

```text
Client Request
     |
     v
Spring Boot Application
     |
     v
PostgreSQL Database
     |
     v
Product Response
```

Every request may execute a database lookup.

With Caffeine:

```text
Client Request
     |
     v
Spring Boot Application
     |
     v
Caffeine Cache
     |
     |--- Cache Hit
     |       |
     |       v
     |   Return Cached Data
     |
     |--- Cache Miss
             |
             v
        PostgreSQL
             |
             v
        Store in Cache
             |
             v
        Return Response
```

Now frequently accessed product information can be served directly from application memory.

---

## 2. Why Was Caffeine Introduced?

Java provides collections such as HashMap and ConcurrentHashMap.

However, these collections are not complete caching solutions.

For example, a ConcurrentHashMap can store data safely across concurrent operations, but it does not automatically provide:

- Maximum cache size.
- Time-based expiration.
- Automatic eviction.
- Cache loading.
- Refresh policies.
- Cache statistics.
- Cache maintenance.

Developers would need to implement these capabilities themselves.

Caffeine provides these caching capabilities through a dedicated library.

### Important Background

Caffeine was created by Ben Manes as a high-performance Java caching library.

It evolved from the design and ideas of Guava Cache and provides advanced caching mechanisms and performance optimizations.

---

## 3. Why Do We Need Caffeine Instead of HashMap?

Let's understand this with a practical scenario.

Suppose an application stores 10 million product records in a HashMap.

```java
Map<Long, Product> products = new HashMap<>();
```

Problems:

1. HashMap has no automatic cache expiration.
2. HashMap has no maximum cache size.
3. HashMap is not thread-safe.
4. Old data remains until manually removed.
5. Memory management becomes the application's responsibility.

We could implement all these features ourselves, but it would increase complexity.

Caffeine provides dedicated APIs to manage these requirements.

### Comparison

| Feature | HashMap | Caffeine |
|---|---|---|
| Key-Value Storage | Yes | Yes |
| Thread Safety | No | Yes |
| Maximum Size | No | Yes |
| Expiration | No | Yes |
| Automatic Eviction | No | Yes |
| Cache Loading | No | Yes |
| Refresh | No | Yes |
| Statistics | No | Yes |
| Cache Maintenance | Manual | Built-in mechanisms |

Note: Caffeine's thread safety applies to its cache operations. It does not automatically make mutable objects stored as cache values thread-safe.

---

## 4. Caffeine vs HashMap

### HashMap

HashMap is a general-purpose Java collection that stores key-value pairs.

Example:

```java
Map<Long, String> products = new HashMap<>();

products.put(101L, "Laptop");

String product = products.get(101L);
```

HashMap does not understand caching concepts.

If an entry is inserted, it remains until explicitly removed or the map is discarded.

### Caffeine

Caffeine is designed specifically for caching.

Example:

```java
Cache<Long, String> products = Caffeine.newBuilder()
        .maximumSize(1000)
        .build();

products.put(101L, "Laptop");

String product = products.getIfPresent(101L);
```

Here:

- `maximumSize(1000)` limits the cache to approximately 1000 entries.
- `put()` stores a value.
- `getIfPresent()` retrieves a cached value.

Caffeine can automatically evict entries when its configured capacity requires it.

### Main Difference

HashMap is a data structure.

Caffeine is a caching library built to manage cached data efficiently.

---

## 5. Caffeine vs ConcurrentHashMap

ConcurrentHashMap is a thread-safe key-value collection provided by Java.

It is designed to support concurrent access by multiple threads.

Example:

```java
ConcurrentHashMap<Long, String> products =
        new ConcurrentHashMap<>();

products.put(101L, "Laptop");

String product = products.get(101L);
```

ConcurrentHashMap solves concurrency-related problems for map operations.

However, it does not automatically provide:

- Expiration.
- Maximum cache size.
- Automatic eviction.
- Cache loading policies.
- Refresh strategies.
- Cache statistics.

Caffeine provides these additional caching capabilities.

### Comparison

| Feature | ConcurrentHashMap | Caffeine |
|---|---|---|
| Thread-safe operations | Yes | Yes |
| Key-value storage | Yes | Yes |
| Maximum size | No | Yes |
| TTL expiration | No | Yes |
| Automatic eviction | No | Yes |
| Loading cache | No | Yes |
| Refresh support | No | Yes |
| Statistics | No built-in cache statistics | Yes |

### Important Interview Concept

ConcurrentHashMap and Caffeine are not direct replacements in every situation.

Use ConcurrentHashMap when you need a concurrent key-value data structure.

Use Caffeine when you need a managed in-memory cache with expiration, eviction, loading, and monitoring capabilities.

---

## 6. Caffeine vs Ehcache

Ehcache is another Java caching solution.

Both Caffeine and Ehcache can be used for application caching.

However, their capabilities and architectural approaches differ.

| Feature | Caffeine | Ehcache |
|---|---|---|
| Local In-Memory Cache | Yes | Yes |
| Java Integration | Yes | Yes |
| Spring Integration | Yes | Yes |
| Automatic Eviction | Yes | Yes |
| Expiration | Yes | Yes |
| Disk Tier | No native disk-backed cache tier | Yes |
| Clustering | Not built in | Available through supported configurations and editions |
| Lightweight Local Cache | Yes | Depends on configuration |
| Main Focus | High-performance local caching | Multi-tier caching capabilities |

Choose based on application requirements, storage tiers, operational complexity, and deployment architecture.

---

## 7. Caffeine vs Redis

This is one of the most important comparisons for backend developers.

Caffeine and Redis both support caching, but their architectures are different.

### Caffeine

Caffeine stores data inside the Java application's process memory.

```text
Spring Boot Instance 1
        |
        v
   Caffeine Cache
        |
        v
    Heap Memory
```

Characteristics:

- Local cache.
- No separate network call for cache lookup.
- Very fast access.
- Cache belongs to the application process.
- Multiple instances maintain independent caches.

### Redis

Redis is an external in-memory data store.

```text
Spring Boot Instance 1
        |
        |
        v
      Redis
        ^
        |
        |
Spring Boot Instance 2
```

Characteristics:

- Shared cache service.
- Multiple application instances can access the same data.
- Network communication is required.
- Independent lifecycle from application instances.
- Requires separate infrastructure and monitoring.

### Comparison

| Feature | Caffeine | Redis |
|---|---|---|
| Architecture | In-process | External service |
| Storage | Application memory | Redis-managed memory |
| Network Lookup | Not required | Required |
| Shared Across Instances | No, by default | Yes |
| Application Restart | Local cache is lost | Redis data may survive depending on persistence and configuration |
| Latency | Very low local access latency | Includes network latency |
| Data Sharing | Per application instance | Shared |
| Operational Complexity | Lower | Higher |
| Best Use Case | Local frequently accessed data | Shared caching and distributed data access |

### Can We Use Caffeine and Redis Together?

Yes.

This is called a two-level caching architecture.

```text
             Client
                |
                v
          Spring Boot
                |
                v
         L1: Caffeine
                |
          Cache Hit?
           /       \
         Yes        No
          |          |
          v          v
       Return     L2: Redis
                    |
               Cache Hit?
                /      \
              Yes       No
               |         |
               v         v
            Return    Database
                         |
                         v
                    Update Redis
                         |
                         v
                   Update Caffeine
                         |
                         v
                      Return
```

Here:

- L1 cache is Caffeine.
- L2 cache is Redis.
- Database is the original persistent data source.

Important: Multi-level caching introduces invalidation and consistency challenges. Every application instance must have a reliable strategy for keeping local cache entries fresh.

---

## 8. Key Features of Caffeine

Caffeine provides several important caching features.

### 8.1 High Performance

Caffeine is designed for high-performance local caching and uses optimized internal data structures and algorithms.

### 8.2 Maximum Size

You can configure the maximum number of entries.

```java
Caffeine.newBuilder()
        .maximumSize(1000)
        .build();
```

### 8.3 Expiration After Write

Entries can expire after a configured duration from their last write or replacement.

```java
Caffeine.newBuilder()
        .expireAfterWrite(Duration.ofMinutes(10))
        .build();
```

### 8.4 Expiration After Access

Entries can expire after a configured period of inactivity.

```java
Caffeine.newBuilder()
        .expireAfterAccess(Duration.ofMinutes(5))
        .build();
```

### 8.5 Cache Loading

Caffeine supports loading data automatically when a requested key is missing.

```java
LoadingCache<Long, String> cache =
        Caffeine.newBuilder()
                .maximumSize(1000)
                .build(key -> "Product-" + key);
```

### 8.6 Refresh

Caffeine supports refresh-after-write for loading caches.

```java
LoadingCache<Long, String> cache =
        Caffeine.newBuilder()
                .refreshAfterWrite(Duration.ofMinutes(5))
                .build(key -> loadProduct(key));
```

Refresh is different from expiration. Refresh can reload an entry while continuing to serve its old value during the refresh operation.

### 8.7 Statistics

Caffeine can record cache statistics.

```java
Cache<Long, String> cache =
        Caffeine.newBuilder()
                .recordStats()
                .maximumSize(1000)
                .build();
```

Statistics can be retrieved using:

```java
CacheStats stats = cache.stats();

System.out.println("Hits: " + stats.hitCount());
System.out.println("Misses: " + stats.missCount());
System.out.println("Hit Rate: " + stats.hitRate());
```

### 8.8 Asynchronous Loading

Caffeine also supports AsyncCache and AsyncLoadingCache for asynchronous cache operations.

These capabilities will be covered in dedicated advanced chapters.

---

## 9. Caffeine Architecture Overview

Caffeine is not simply a wrapper around HashMap.

It uses optimized internal mechanisms to manage cache entries, concurrency, eviction, and expiration.

Important internal concepts include:

- Concurrent access management.
- Window TinyLFU eviction policy.
- Frequency-based admission decisions.
- Expiration maintenance.
- Buffering of certain maintenance operations.
- Cache statistics.
- Reference management.

### Window TinyLFU

Caffeine uses a Window TinyLFU-based eviction policy for bounded caches.

It combines:

1. A small admission window.
2. A segmented main space.
3. Frequency estimation for admission decisions.

Its objective is to retain entries that are more valuable according to recent access patterns.

We will explore the internal architecture and Window TinyLFU in Chapter 04.

---

## 10. How Caffeine Stores Data

Caffeine stores cache entries in application memory.

Conceptually:

```text
Caffeine Cache
      |
      v
  Cache Entry
      |
      |-- Key
      |
      |-- Value
      |
      |-- Access Information
      |
      |-- Write Information
      |
      |-- Internal Metadata
```

Example:

```java
Cache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(1000)
                .build();
```

When we execute:

```java
productCache.put(101L, product);
```

The entry becomes available in the cache.

When we execute:

```java
Product product = productCache.getIfPresent(101L);
```

Caffeine looks up the entry and returns its value if present.

The exact internal data structures and metadata are implementation details and can evolve between releases.

---

## 11. Caffeine Cache Types

Caffeine provides different cache interfaces for different use cases.

### 11.1 Cache

Basic manual cache.

```java
Cache<Long, String> cache =
        Caffeine.newBuilder().build();

cache.put(101L, "Laptop");

String value = cache.getIfPresent(101L);
```

Use when the application controls cache population.

### 11.2 LoadingCache

Automatically loads missing entries using a configured loader.

```java
LoadingCache<Long, String> cache =
        Caffeine.newBuilder()
                .build(key -> "Product-" + key);

String value = cache.get(101L);
```

Use when a missing cache entry should automatically trigger a loading operation.

### 11.3 AsyncCache

Supports asynchronous cache population through CompletableFuture-based operations.

### 11.4 AsyncLoadingCache

Combines asynchronous cache loading with automatic loading of missing entries.

These interfaces will be explored in detail in the loading and asynchronous caching chapters.

---

## 12. Where Should We Use Caffeine?

Caffeine is suitable for:

- Frequently accessed product details.
- Product categories.
- Application configuration.
- Reference data.
- Feature metadata.
- Relatively stable user profile information.
- Frequently accessed lookup results.

### Example: Product Management System

Suppose our application has 100,000 products.

A small set of products receives most of the traffic.

We can cache frequently requested product records using Caffeine.

```text
Product API
     |
     v
Product Service
     |
     v
Caffeine Cache
     |
     |--- Product Found
     |       |
     |       v
     |    Return Data
     |
     |--- Product Missing
             |
             v
         PostgreSQL
             |
             v
         Store in Cache
```

---

## 13. Limitations of Caffeine

Caffeine is powerful, but it is not suitable for every caching requirement.

### 13.1 Local Cache Only

Caffeine does not automatically synchronize data between different application instances.

### 13.2 Memory Limitations

Cache entries consume JVM memory.

Large caches can increase memory pressure and garbage collection activity.

### 13.3 Cache Data Is Not Durable

Caffeine is not a persistent database.

Application restart or process termination results in loss of its in-memory cache contents.

### 13.4 Invalidation Complexity

If multiple instances maintain local caches, a database update may leave other instances with stale values.

An invalidation mechanism is required.

### 13.5 Not a Database Replacement

Caffeine should not be used as the primary source of persistent business data.

---

## 14. Caffeine in Real-World Applications

Consider an e-commerce system with three Spring Boot instances.

```text
                  Load Balancer
                       |
             __________|__________
            |          |          |
            v          v          v
         App 1       App 2       App 3
            |          |          |
            v          v          v
        Caffeine   Caffeine   Caffeine
            |          |          |
            |__________|__________|
                       |
                       v
                  PostgreSQL
```

Each application instance has its own Caffeine cache.

Suppose Product 101 is updated through App 1.

The following can happen:

- App 1 updates PostgreSQL.
- App 1 invalidates its local cache.
- App 2 still has the old Product 101.
- App 3 still has the old Product 101.

This is a local-cache consistency problem.

Possible solutions:

- TTL-based expiration.
- Kafka-based invalidation events.
- Redis Pub/Sub or another messaging mechanism.
- Distributed cache coordination.

This problem will be explored in the distributed systems chapter.

---

## 15. Important Caffeine Terminology

| Term | Meaning |
|---|---|
| Cache | Key-value storage for frequently accessed data |
| Cache Hit | Requested entry is available |
| Cache Miss | Requested entry is unavailable |
| Eviction | Removing entries to manage cache capacity |
| Expiration | Making entries unavailable after a configured duration |
| Maximum Size | Limit on the number of cache entries |
| Maximum Weight | Limit based on estimated entry weights |
| Cache Loader | Function used to load missing entries |
| Refresh | Reloading an existing entry |
| Cache Stats | Cache performance statistics |
| Admission | Deciding whether a new entry should enter a bounded cache |
| Invalidation | Removing or updating cached information |

---

## 16. Key Takeaways

1. Caffeine is a high-performance Java in-memory caching library.
2. Caffeine stores data inside the application process.
3. It provides automatic eviction and expiration.
4. It supports manual and automatic cache loading.
5. It supports asynchronous cache operations.
6. It provides cache statistics.
7. Caffeine is different from HashMap and ConcurrentHashMap.
8. Caffeine is a local cache, not a distributed cache.
9. Redis can be used alongside Caffeine for distributed caching.
10. Cache consistency must be considered in multi-instance applications.
11. Caffeine should complement persistent storage, not replace it.

---

## 17. Interview Questions

### Q1. What is Caffeine Cache?

Caffeine is a high-performance Java in-memory caching library that provides automatic eviction, expiration, loading, refreshing, and statistics.

### Q2. Why use Caffeine instead of HashMap?

HashMap is a general-purpose collection, whereas Caffeine provides caching-specific capabilities such as expiration, eviction, loading, and statistics.

### Q3. Is Caffeine thread-safe?

Yes. Caffeine cache implementations support concurrent access. However, mutable objects stored as values require their own thread-safety considerations.

### Q4. Is Caffeine a distributed cache?

No. Caffeine is an in-process local cache. It does not automatically share cache data across application instances.

### Q5. What is the difference between Caffeine and Redis?

Caffeine stores data inside application memory, whereas Redis is an external in-memory data store accessible through network communication.

### Q6. What is Window TinyLFU?

Window TinyLFU is the eviction/admission strategy used by Caffeine for bounded caches. It combines a small admission window, segmented cache space, and frequency-based admission decisions.

### Q7. What is the difference between Cache and LoadingCache?

Cache requires explicit population or loading logic supplied by the application. LoadingCache automatically invokes its configured loader when a requested key is missing.

### Q8. Can Caffeine cache expire automatically?

Yes. Caffeine supports expiration after write, expiration after access, and custom expiration policies.

### Q9. What happens to Caffeine data after application restart?

The local in-memory cache contents are lost when the application process terminates.

### Q10. Can we use Caffeine and Redis together?

Yes. Caffeine can act as an L1 local cache and Redis as an L2 shared cache.

### Q11. Does Caffeine automatically synchronize data across instances?

No. A separate invalidation or synchronization mechanism is required.

### Q12. Is Caffeine suitable for frequently changing data?

It can be used, but the application must implement suitable invalidation and freshness strategies.

---

## 18. Official References

- [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
- [Caffeine Official Wiki](https://github.com/ben-manes/caffeine/wiki)
- [Caffeine JavaDoc](https://javadoc.io/doc/com.github.ben-manes.caffeine/caffeine/latest/index.html)
- [Java ConcurrentHashMap Documentation](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)
- [Redis Documentation](https://redis.io/docs/latest/)
- [Spring Cache Documentation](https://docs.spring.io/spring-framework/reference/integration/cache.html)

---

## Next Chapter

**Chapter 03 – Caching Fundamentals**

Topics:

- Cache-Aside Pattern.
- Read-Through Cache.
- Write-Through Cache.
- Write-Behind Cache.
- Cache-Aside vs Read-Through.
- Cache-Aside vs Write-Through.
- Cache-Aside vs Write-Behind.
- Cache-First Architecture.
- Cache Invalidation Fundamentals.
- Cache-Aside Implementation Flow.
- Real-World System Design Scenarios.
