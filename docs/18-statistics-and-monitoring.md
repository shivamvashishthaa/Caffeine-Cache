# Chapter 18 – Caffeine Statistics and Monitoring

## 1. Introduction to Cache Statistics

Cache implement karne ke baad sirf itna check karna sufficient nahi hai ki data cache mein store ho raha hai.

Humein ye bhi understand karna hoga:

- Cache kitni requests serve kar raha hai?
- Kitni requests database tak ja rahi hain?
- Cache hit ratio kya hai?
- Kitni entries evict ho rahi hain?
- Database se data load karne mein kitna time lag raha hai?
- Cache loading kitni baar fail ho rahi hai?
- Cache size continuously increase toh nahi ho raha?

In questions ka answer cache statistics aur monitoring se milta hai.

### Monitoring Architecture

Hum is chapter mein ye architecture implement karenge:

```text
       Spring Boot Application
                 |
                 v
          Caffeine Cache
                 |
                 v
           Cache Statistics
                 |
                 v
              Micrometer
                 |
                 v
          Spring Boot Actuator
                 |
                 v
             Prometheus
                 |
                 v
              Grafana
                 |
                 v
          Cache Monitoring
```

**Important:** Caffeine statistics collect karta hai, Micrometer metrics ko standardize karta hai, Prometheus unhe scrape karta hai aur Grafana visualization provide karta hai.

---

## 2. Understanding recordStats()

Caffeine mein statistics collection default configuration mein enabled nahi hota.

Statistics enable karne ke liye `recordStats()` use karte hain.

### Without Statistics

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .build();
```

Is configuration mein cache operations perform honge, lekin statistics collection enabled nahi hai.

### With Statistics

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(10_000)
                .recordStats()
                .build();
```

Ab Caffeine cache operations ke statistics collect karega.

Statistics access karne ke liye:

```java
CacheStats stats = cache.stats();
```

Caffeine `CacheStats` object ke through hit, miss, load aur eviction related information provide karta hai.

Reference: [Caffeine Statistics](https://github.com/ben-manes/caffeine/wiki/Statistics)

---

## 3. Understanding Cache Hit and Cache Miss

Monitoring mein sabse important concepts hit aur miss hain.

### 3.1 Cache Hit

Jab requested key cache mein available hoti hai, toh cache hit hota hai.

Example:

```java
Product product = cache.getIfPresent(101L);
```

Agar Product `101` cache mein present hai, toh hit count increase hota hai.

```text
Request
   |
   v
Cache Lookup
   |
   v
Key Found
   |
   v
Cache HIT
   |
   v
Return Product
```

### 3.2 Cache Miss

Jab requested key cache mein available nahi hoti, toh cache miss hota hai.

Example:

```java
Product product = cache.get(101L, id ->
        repository.findById(id).orElseThrow()
);
```

Agar key available nahi hai, toh mapping function execute hogi.

```text
Request
   |
   v
Cache Lookup
   |
   v
Key Not Found
   |
   v
Cache MISS
   |
   v
Database Query
   |
   v
Cache Population
   |
   v
Return Product
```

### Hit vs Miss

| Condition | Result |
|---|---|
| Key cache mein available | Hit |
| Key cache mein unavailable | Miss |
| Miss ke baad successful loading | Load Success |
| Miss ke baad exception | Load Failure |

**Important:** Cache miss aur database query count ko equivalent mat samjho. Same key ke concurrent requests mein multiple callers miss observe kar sakte hain, jabki same-key loading coordinated ho sakti hai.

---

## 4. Understanding CacheStats

Caffeine ka `CacheStats` class cache performance ke multiple statistics provide karta hai.

```java
CacheStats stats = cache.stats();
```

Important methods:

| Method | Purpose |
|---|---|
| `hitCount()` | Total cache hits |
| `missCount()` | Total cache misses |
| `requestCount()` | Total cache requests |
| `hitRate()` | Hit ratio |
| `missRate()` | Miss ratio |
| `loadSuccessCount()` | Successful load operations |
| `loadFailureCount()` | Failed load operations |
| `loadCount()` | Total load attempts |
| `totalLoadTime()` | Total loading time in nanoseconds |
| `averageLoadPenalty()` | Average loading time |
| `evictionCount()` | Evicted entries count |
| `evictionWeight()` | Total weight of evicted entries |

### Example

```java
CacheStats stats = cache.stats();

System.out.println("Hit Count: " + stats.hitCount());

System.out.println("Miss Count: " + stats.missCount());

System.out.println("Hit Rate: " + stats.hitRate());

System.out.println("Miss Rate: " + stats.missRate());

System.out.println("Eviction Count: " + stats.evictionCount());
```

---

## 5. Understanding Hit Rate

Hit rate batata hai ki total cache requests mein se kitni requests cache se successfully serve hui.

Formula:

\[
HitRate = \frac{HitCount}{RequestCount}
\]

Example:

```text
Total Requests = 1000
Cache Hits     = 800
Cache Misses   = 200
```

\[
HitRate = \frac{800}{1000} = 0.80
\]

<badge color="success">80% Hit Rate</badge>

Meaning: 1000 cache requests mein se 800 requests cache hits thi.

### Java Example

```java
double hitRate = cache.stats().hitRate();

System.out.println("Hit Rate: " + hitRate);
```

Output:

```text
Hit Rate: 0.8
```

Percentage display:

```java
double hitPercentage =
        cache.stats().hitRate() * 100;

System.out.println(hitPercentage + "%");
```

Output:

```text
80.0%
```

**Important:** Hit rate cache requests ke basis par calculate hota hai, database queries ke basis par nahi.

---

## 6. Understanding Miss Rate

Miss rate batata hai ki total cache requests mein se kitni requests cache miss hui.

Formula:

\[
MissRate = \frac{MissCount}{RequestCount}
\]

Example:

```text
Total Requests = 1000
Cache Hits     = 800
Cache Misses   = 200
```

\[
MissRate = \frac{200}{1000} = 0.20
\]

<badge color="warning">20% Miss Rate</badge>

Java:

```java
double missRate = cache.stats().missRate();

System.out.println("Miss Rate: " + missRate);
```

Generally:

\[
HitRate + MissRate \approx 1
\]

Zero requests hone par Caffeine rate methods `0.0` return karte hain.

---

## 7. Understanding Load Statistics

Cache miss ke baad jab data load hota hai, toh Caffeine loading statistics collect kar sakta hai.

### 7.1 Load Success Count

Successful loading operations ki total count.

```java
long successCount =
        cache.stats().loadSuccessCount();
```

### 7.2 Load Failure Count

Failed loading operations ki total count.

```java
long failureCount =
        cache.stats().loadFailureCount();
```

### 7.3 Average Load Penalty

Average load penalty batata hai ki loading operations ko average kitna time laga.

```java
long averageLoadTime =
        cache.stats().averageLoadPenalty();
```

Ye value nanoseconds mein hoti hai.

Milliseconds conversion:

```java
double averageLoadTimeMs =
        cache.stats().averageLoadPenalty() / 1_000_000.0;
```

### Example

```text
Successful Loads = 100
Failed Loads     = 5
Average Load     = 25 ms
```

Iska matlab loading operations ka average execution time 25 milliseconds tha.

**Important:** Load success/failure counts loading operations ko represent karte hain, individual waiting requests ko nahi. Concurrent requests ek hi load share kar sakti hain.

---

## 8. Understanding Eviction Statistics

Eviction tab hoti hai jab Caffeine apni configured capacity aur eviction policy ke according entries remove karta hai.

Example:

```java
Cache<Long, Product> cache =
        Caffeine.newBuilder()
                .maximumSize(3)
                .recordStats()
                .build();
```

Agar cache capacity exceed hoti hai, toh eviction ho sakti hai.

Statistics:

```java
long evictionCount =
        cache.stats().evictionCount();
```

Weight-based cache mein:

```java
long evictionWeight =
        cache.stats().evictionWeight();
```

### Important Difference

Eviction count mein manually invalidate ki gayi entries include nahi hoti.

Example:

```java
cache.invalidate(101L);
```

Is operation ko eviction count samajhna galat hoga.

### Production Interpretation

Agar eviction count continuously increase ho raha hai, toh investigate karo:

- Cache capacity insufficient hai?
- Workload mein unique keys bahut zyada hain?
- Cache pollution ho rahi hai?
- Frequently used entries evict ho rahi hain?
- Maximum size configuration appropriate hai?

High eviction count automatically problem nahi hota. Workload aur hit rate ke context mein interpret karo.

---

## 9. Practical Example – Complete Cache Statistics

Ab ek simple Java example implement karte hain.

### Product Model

```java
public record Product(
        Long id,
        String name,
        double price
) {}
```

### Cache Configuration

```java
Cache<Long, Product> productCache =
        Caffeine.newBuilder()
                .maximumSize(1000)
                .expireAfterWrite(Duration.ofMinutes(10))
                .recordStats()
                .build();
```

### Cache Operations

```java
productCache.put(
        101L,
        new Product(101L, "Laptop", 50000)
);

productCache.put(
        102L,
        new Product(102L, "Mobile", 20000)
);

// Cache hit
productCache.getIfPresent(101L);

// Cache miss
productCache.getIfPresent(103L);
```

### Display Statistics

```java
CacheStats stats = productCache.stats();

System.out.println("Hit Count: " + stats.hitCount());

System.out.println("Miss Count: " + stats.missCount());

System.out.println("Request Count: " + stats.requestCount());

System.out.println("Hit Rate: " + stats.hitRate());

System.out.println("Miss Rate: " + stats.missRate());

System.out.println("Eviction Count: " + stats.evictionCount());
```

Expected observation:

```text
Hit Count: 1
Miss Count: 1
Request Count: 2
Hit Rate: 0.5
Miss Rate: 0.5
Eviction Count: 0
```

Note: Ye example ek single cache instance aur exactly do lookup operations ka result show karta hai.

---

## 10. Spring Boot Cache Metrics Integration

Ab hum Caffeine statistics ko Spring Boot monitoring stack ke saath integrate karenge.

Spring Boot Actuator Micrometer ke through cache metrics collect kar sakta hai.

Spring Boot supported cache implementations mein Caffeine bhi include karta hai.

Reference: [Spring Boot Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)

### 10.1 Required Dependencies

Maven `pom.xml`:

```xml
<dependencies>

    <!-- Spring Cache Abstraction -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-cache</artifactId>
    </dependency>

    <!-- Caffeine Cache -->
    <dependency>
        <groupId>com.github.ben-manes.caffeine</groupId>
        <artifactId>caffeine</artifactId>
    </dependency>

    <!-- Spring Boot Actuator -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>

    <!-- Prometheus Registry -->
    <dependency>
        <groupId>io.micrometer</groupId>
        <artifactId>micrometer-registry-prometheus</artifactId>
        <scope>runtime</scope>
    </dependency>

</dependencies>
```

Versions ko project ke Spring Boot dependency management/BOM ke according resolve karo. Caffeine ki version compatibility bhi verify karo.

### 10.2 Enable Caching

```java
@Configuration
@EnableCaching
public class CacheConfig {
}
```

### 10.3 Configure CaffeineCacheManager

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
                        .maximumSize(10_000)
                        .expireAfterWrite(Duration.ofMinutes(10))
                        .recordStats()
        );

        return cacheManager;
    }
}
```

Yahan `recordStats()` critical hai.

Iske bina Caffeine cache statistics collect nahi karega.

---

## 11. Configure Spring Boot Actuator

`application.yml`:

```yaml
spring:
  application:
    name: caffeine-cache-demo

management:
  endpoints:
    web:
      exposure:
        include:
          - health
          - info
          - metrics
          - prometheus

  endpoint:
    health:
      show-details: when_authorized

  metrics:
    tags:
      application: ${spring.application.name}
```

### Configuration Explanation

| Property | Purpose |
|---|---|
| `endpoints.web.exposure.include` | HTTP ke through selected Actuator endpoints expose karta hai |
| `health` | Application health |
| `metrics` | Individual metrics inspect karne ke liye |
| `prometheus` | Prometheus scrape format expose karne ke liye |
| `metrics.tags.application` | Metrics mein application identity add karta hai |

Production mein Actuator endpoints ko authentication aur network restrictions ke saath expose karo. `*` use karke sab endpoints publicly expose mat karna.

---

## 12. Verify Actuator Metrics

Application start karo:

```bash
mvn spring-boot:run
```

Metrics list:

```bash
curl http://localhost:8080/actuator/metrics
```

Cache metrics inspect karne ke liye:

```bash
curl http://localhost:8080/actuator/metrics/cache.gets
```

Cache-specific tags dekhne ke liye:

```bash
curl "http://localhost:8080/actuator/metrics/cache.gets?tag=cache:products"
```

Actual available tags aur metric names application ke cache manager, Spring Boot aur Micrometer versions par depend kar sakte hain.

Common cache metric families:

| Metric | Meaning |
|---|---|
| `cache.gets` | Cache get operations |
| `cache.puts` | Cache put operations |
| `cache.evictions` | Cache evictions |
| `cache.size` | Cache size |
| `cache.gets` with result tag | Hit/miss outcome |

Micrometer cache instrumentation ke standard metrics ko cache name aur cache manager ke tags ke saath expose kar sakta hai.

---

## 13. Understanding Micrometer

Micrometer Java applications ke liye metrics instrumentation facade provide karta hai.

Iska benefit hai ki application ko directly kisi ek monitoring backend ke API par dependent nahi hona padta.

Example:

```text
Spring Boot Application
          |
          v
       Micrometer
          |
    +-----+------+
    |     |      |
    v     v      v
Prometheus OTLP Datadog
```

### Important Micrometer Components

| Component | Purpose |
|---|---|
| `MeterRegistry` | Metrics store/register karta hai |
| `Counter` | Increasing event count |
| `Gauge` | Current value measure karta hai |
| `Timer` | Operation duration measure karta hai |
| `DistributionSummary` | Value distributions measure karta hai |
| `MeterBinder` | Existing component ko metrics registry se bind karta hai |

Spring Boot Actuator Micrometer ke saath integration provide karta hai.

---

## 14. Automatic Caffeine Metrics Binding

Spring Boot cache metrics auto-configuration available cache instances ko instrument kar sakti hai.

Agar:

1. Caffeine cache configured hai.
2. `recordStats()` enabled hai.
3. Spring Boot Actuator aur Micrometer registry configured hain.
4. Cache startup par available hai.

Toh cache metrics automatically register ho sakti hain.

### Important Caveat

Spring Boot startup ke time configured caches ko bind karta hai.

Agar application runtime par dynamically naye caches create karti hai, toh un caches ko explicitly register karna pad sakta hai.

Spring Boot `CacheMetricsRegistrar` provide karta hai.

Example:

```java
@Component
public class DynamicCacheMetricsRegistration {

    private final CacheMetricsRegistrar registrar;

    public DynamicCacheMetricsRegistration(
            CacheMetricsRegistrar registrar
    ) {
        this.registrar = registrar;
    }

    public void register(Cache cache, String cacheName) {

        registrar.bindCacheToRegistry(cache, cacheName);
    }
}
```

Is example mein `cache` Spring Cache abstraction ka cache object hai.

Dynamic registration sirf tab zaroori hai jab cache normal startup-time auto-instrumentation ke baad create hota hai.

---

## 15. Direct Caffeine Cache Metrics with Micrometer

Agar hum Spring Cache abstraction ke bajaye direct Caffeine API use kar rahe hain, toh Micrometer ke `CaffeineCacheMetrics` binder ka use kar sakte hain.

Example:

```java
@Configuration
public class DirectCacheMetricsConfig {

    @Bean
    public Cache<Long, Product> productCache(
            MeterRegistry registry
    ) {

        Cache<Long, Product> cache =
                Caffeine.newBuilder()
                        .maximumSize(10_000)
                        .recordStats()
                        .build();

        CaffeineCacheMetrics.monitor(
                registry,
                cache,
                "products"
        );

        return cache;
    }
}
```

### Explanation

- `recordStats()` Caffeine statistics enable karta hai.
- `MeterRegistry` Micrometer registry provide karta hai.
- `CaffeineCacheMetrics.monitor()` Caffeine cache ko metrics registry se bind karta hai.
- `"products"` cache ki monitoring identity hai.

**Important:** Agar Spring Boot already same cache ko automatically instrument kar raha hai, toh manually dobara bind mat karo. Duplicate metrics registration ya conflicting instrumentation avoid karo.

Reference: [Micrometer Cache Instrumentation](https://docs.micrometer.io/micrometer/reference/reference/cache.html)

---

## 16. Prometheus Integration

Ab hum Micrometer metrics ko Prometheus tak export karenge.

Prometheus application ke Actuator endpoint ko periodically scrape karta hai.

### 16.1 Verify Prometheus Endpoint

```bash
curl http://localhost:8080/actuator/prometheus
```

Output mein metrics text format mein visible honi chahiye.

Example metric families:

```text
cache_gets_total
cache_puts_total
cache_evictions_total
```

Actual names aur labels selected Micrometer registry version aur instrumentation par depend karte hain.

### 16.2 Prometheus Configuration

`prometheus.yml`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:

  - job_name: caffeine-cache-demo

    metrics_path: /actuator/prometheus

    static_configs:
      - targets:
          - host.docker.internal:8080
```

### Explanation

| Configuration | Purpose |
|---|---|
| `scrape_interval` | Kitni der mein metrics collect karni hain |
| `job_name` | Prometheus job identity |
| `metrics_path` | Application ka Prometheus endpoint |
| `targets` | Application ka reachable address |

**Networking note:** Agar Prometheus aur Spring Boot Docker Compose ke same network mein hain, toh `host.docker.internal` ki jagah application service name aur container port use karo.

Example:

```yaml
targets:
  - product-service:8080
```

Linux Docker environments mein `host.docker.internal` ke liye host-gateway mapping ki zaroorat ho sakti hai.

---

## 17. Understanding Prometheus Cache Queries

Prometheus UI mein kuch useful queries:

### 17.1 Total Cache Hits

```promql
cache_gets_total{result="hit"}
```

### 17.2 Total Cache Misses

```promql
cache_gets_total{result="miss"}
```

### 17.3 Cache Hit Rate

```promql
sum(rate(cache_gets_total{result="hit"}[5m]))
/
sum(rate(cache_gets_total[5m]))
```

### 17.4 Cache Miss Rate

```promql
sum(rate(cache_gets_total{result="miss"}[5m]))
/
sum(rate(cache_gets_total[5m]))
```

### 17.5 Cache Eviction Rate

```promql
sum(rate(cache_evictions_total[5m]))
```

**Important:** Ye PromQL examples standard Micrometer Prometheus naming aur `result` label ke common representation ko assume karte hain. Apne `/actuator/prometheus` output mein actual metric names aur labels verify karna.

---

## 18. Grafana Cache Dashboard

Ab Grafana mein Prometheus data source configure karke dashboard create karenge.

<AsyncImage query="Grafana cache monitoring dashboard Prometheus cache hit rate miss rate eviction metrics" aspectRatio="16:9" width="100%" />

### Dashboard Panels

| Panel | Metric | Purpose |
|---|---|---|
| Cache Hit Rate | Hit rate query | Cache effectiveness |
| Cache Miss Rate | Miss rate query | Cache misses |
| Cache Hits | Hit counter | Hit volume |
| Cache Misses | Miss counter | Miss volume |
| Cache Evictions | Eviction counter | Capacity pressure |
| Cache Size | Cache size gauge | Current entries |
| Load Failures | Load failure metric, if exported | Loading reliability |
| Load Duration | Loading duration metric, if exported | Loader performance |

### Dashboard Layout

```text
+--------------------------------------+
|          Caffeine Cache              |
+------------------+-------------------+
|    Hit Rate      |     Miss Rate     |
+------------------+-------------------+
|    Cache Hits    |    Cache Misses   |
+------------------+-------------------+
|    Evictions     |     Cache Size    |
+------------------+-------------------+
|       Cache Loading Performance      |
+--------------------------------------+
|          Load Failure Trend          |
+--------------------------------------+
```

### Grafana Dashboard Design Tips

- Cache name ko variable banao.
- Application name ko variable banao.
- Hit/miss rate ko percentage mein display karo.
- Counter ke liye `rate()` use karo.
- Cache size ke liye gauge visualization use karo.
- Loading duration ke liye milliseconds mein unit configure karo.
- Alerts ko sustained failures aur abnormal trends par configure karo.

---

## 19. Understanding Cache Monitoring Alerts

Sirf dashboard dekhna sufficient nahi hai.

Production mein alerts bhi configure karne chahiye.

### Example Alert Conditions

| Condition | Possible Meaning |
|---|---|
| Hit rate continuously low | Cache configuration/workload mismatch |
| Miss rate suddenly high | Expiration, invalidation or traffic change |
| Eviction rate suddenly high | Capacity pressure |
| Load failure rate increases | Database/dependency problem |
| Load latency increases | Slow database or executor saturation |
| Cache size remains near limit | Capacity may need investigation |

### Example Prometheus Alert

```yaml
groups:
  - name: caffeine-cache-alerts

    rules:

      - alert: HighCacheMissRate

        expr: |
          (
            sum(rate(cache_gets_total{result="miss"}[5m]))
            /
            sum(rate(cache_gets_total[5m]))
          ) > 0.50

        for: 10m

        labels:
          severity: warning

        annotations:
          summary: "Caffeine cache miss rate is high"
          description: "Cache miss rate has remained above 50% for 10 minutes."
```

Ye illustrative threshold hai, universal production threshold nahi. Actual threshold application workload aur business SLO ke according set karna chahiye.

---

## 20. Important: Cache Hit Rate Alone Is Not Enough

Ek common mistake hai:

"Cache hit rate 95% hai, toh caching perfect hai."

Ye conclusion incorrect ho sakta hai.

Example:

```text
Cache A:
Hit Rate = 95%
Load Time = 500 ms

Cache B:
Hit Rate = 85%
Load Time = 2 ms
```

Cache B kuch workloads mein better user experience provide kar sakta hai.

Humein ye metrics jointly analyze karni chahiye:

- Hit rate.
- Miss rate.
- Average load time.
- Load failures.
- Eviction count.
- Cache size.
- Database query latency.
- API response latency.
- Memory usage.

### Production Monitoring Principle

Cache monitoring ka ultimate objective hit rate maximize karna nahi, balki application latency, database load, memory consumption aur correctness ke beech suitable balance achieve karna hai.

---

## 21. Common Monitoring Mistakes

| Mistake | Problem | Solution |
|---|---|---|
| Forgetting `recordStats()` | Statistics collect nahi hongi | Enable it before cache creation |
| Only monitoring hit rate | Incomplete performance picture | Monitor loading and eviction too |
| Exposing all Actuator endpoints | Security risk | Restrict endpoint exposure |
| Duplicate Micrometer binding | Duplicate instrumentation | Use one registration path |
| Ignoring dynamic caches | Metrics missing | Register dynamically created caches |
| Wrong Prometheus target | No metrics scraped | Verify network connectivity |
| Incorrect metric names | PromQL queries return empty | Inspect actual scrape output |
| High-cardinality tags | Prometheus memory pressure | Use bounded tag values |
| No alert thresholds | Issues go unnoticed | Define workload-based alerts |

---

## 22. Practical Lab – End-to-End Monitoring

Ab hum ek end-to-end experiment perform karenge.

### Step 1: Enable Statistics

```java
Caffeine.newBuilder()
        .maximumSize(1000)
        .recordStats()
        .build();
```

### Step 2: Enable Actuator and Prometheus

Required dependencies add karo:

- `spring-boot-starter-actuator`
- `micrometer-registry-prometheus`

### Step 3: Expose Endpoints

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,metrics,prometheus
```

### Step 4: Start Spring Boot

```bash
mvn spring-boot:run
```

### Step 5: Generate Cache Traffic

```bash
curl http://localhost:8080/api/products/101
```

Same endpoint multiple times call karo.

Expected behavior:

```text
First Request  -> Cache MISS
Second Request -> Cache HIT
Third Request  -> Cache HIT
Fourth Request -> Cache HIT
```

Ye tabhi expected hai jab entry expire ya invalidate na hui ho aur service cache ko actually use kar rahi ho.

### Step 6: Inspect Metrics

```bash
curl http://localhost:8080/actuator/metrics
```

```bash
curl http://localhost:8080/actuator/prometheus
```

### Step 7: Configure Prometheus

Prometheus scrape configuration mein application endpoint add karo.

### Step 8: Configure Grafana

Prometheus data source add karo aur cache dashboard panels create karo.

### Step 9: Generate More Traffic

Different product IDs request karo aur hit/miss behavior observe karo.

### Step 10: Analyze

Verify:

- Hit rate.
- Miss rate.
- Cache size.
- Eviction count.
- Load performance.
- Database query count.

---

## 23. Chapter 18 – Practical Checklist

### Caffeine Statistics

- [ ] Understand `recordStats()`.
- [ ] Understand `CacheStats`.
- [ ] Understand hit count.
- [ ] Understand miss count.
- [ ] Calculate hit rate.
- [ ] Calculate miss rate.
- [ ] Understand load success.
- [ ] Understand load failure.
- [ ] Understand eviction count.
- [ ] Understand average load penalty.

### Spring Boot Integration

- [ ] Add Actuator dependency.
- [ ] Add Prometheus registry.
- [ ] Configure CaffeineCacheManager.
- [ ] Enable `recordStats()`.
- [ ] Expose metrics endpoint.
- [ ] Expose Prometheus endpoint.
- [ ] Verify cache metrics.

### Prometheus

- [ ] Configure scrape target.
- [ ] Verify scrape status.
- [ ] Inspect metric names.
- [ ] Write hit-rate query.
- [ ] Write miss-rate query.
- [ ] Write eviction-rate query.

### Grafana

- [ ] Configure Prometheus data source.
- [ ] Create cache hit-rate panel.
- [ ] Create cache miss-rate panel.
- [ ] Create eviction panel.
- [ ] Create cache-size panel.
- [ ] Create loading-performance panel.
- [ ] Configure alerts.

### Production

- [ ] Monitor database latency.
- [ ] Monitor application latency.
- [ ] Monitor JVM memory.
- [ ] Avoid high-cardinality tags.
- [ ] Secure Actuator endpoints.
- [ ] Validate metrics during load testing.

---

## 24. References

1. [Caffeine Statistics Documentation](https://github.com/ben-manes/caffeine/wiki/Statistics)
2. [Caffeine GitHub Repository](https://github.com/ben-manes/caffeine)
3. [Spring Boot Actuator Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
4. [Spring Boot Actuator Endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
5. [Micrometer Cache Instrumentation](https://docs.micrometer.io/micrometer/reference/reference/cache.html)
6. [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)
7. [Grafana Documentation](https://grafana.com/docs/grafana/latest/)

---

## 25. Next Chapter

# Chapter 19 – Caffeine Memory Management and JVM Optimization

Next chapter mein hum cover karenge:

- Caffeine cache and JVM heap
- Object memory footprint
- Cache memory estimation
- `maximumSize()` vs `maximumWeight()`
- Object references and garbage collection
- Memory leaks vs cache growth
- GC pressure
- Heap dump analysis
- Caffeine memory optimization
- Production capacity planning
