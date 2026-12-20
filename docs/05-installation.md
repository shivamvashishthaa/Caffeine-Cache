# Chapter 05: Caffeine Installation and Dependencies

## 1. Introduction

Caffeine ko Java application mein use karne ke liye humein apne project mein Caffeine dependency add karni hoti hai.

Caffeine ek standalone Java caching library hai. Iska use karne ke liye Spring Boot mandatory nahi hai.

Hum do approaches samjhenge:

1. Standalone Java + Caffeine
2. Spring Boot + Spring Cache + Caffeine

### Technology Stack

| Technology | Version / Choice |
|---|---|
| Java | 21 |
| Spring Boot | 4.x compatible release |
| Build Tool | Maven |
| Cache Library | Caffeine |
| IDE | IntelliJ IDEA |

**Version note:** Caffeine ka version apne project ke Java compatibility aur dependency requirements ke according select karo. Neeche Maven example mein version ko property se manage karenge. Actual version ko Maven Central aur project compatibility ke against verify karna chahiye.

---

## 2. Maven Project Structure

Hum Maven-based Java project use karenge.

```text
caffeine-demo/
|
+-- pom.xml
|
+-- src/
    |
    +-- main/
    |   |
    |   +-- java/
    |   |   |
    |   |   +-- com/example/caffeine/
    |   |       |
    |   |       +-- CaffeineDemoApplication.java
    |   |       +-- Product.java
    |   |       +-- ProductCacheService.java
    |   |
    |   +-- resources/
    |
    +-- test/
        |
        +-- java/
```

Is chapter mein hum pehle standalone Java example banayenge. Spring Boot integration next relevant chapters mein karenge.

---

## 3. Maven Dependency

Project ke `pom.xml` mein Caffeine dependency add karo.

```xml
<properties>
    <maven.compiler.release>21</maven.compiler.release>
    <caffeine.version>REPLACE_WITH_VERIFIED_VERSION</caffeine.version>
</properties>

<dependencies>

    <!-- Caffeine in-memory caching library -->
    <dependency>
        <groupId>com.github.ben-manes.caffeine</groupId>
        <artifactId>caffeine</artifactId>
        <version>${caffeine.version}</version>
    </dependency>

</dependencies>
```

### Dependency Explanation

| Configuration | Purpose |
|---|---|
| groupId | Caffeine library ka Maven group |
| artifactId | Caffeine dependency ka name |
| version | Library ka selected release |
| caffeine.version | Version ko centrally manage karne ki property |

`REPLACE_WITH_VERIFIED_VERSION` ko actual Maven Central release version se replace karna hai. Yeh placeholder hai, valid version number nahi.

Official dependency information:

https://central.sonatype.com/artifact/com.github.ben-manes.caffeine/caffeine

---

## 4. Maven Dependency Download

Dependency add karne ke baad project root directory mein command execute karo.

```bash
mvn clean compile
```

### Command Explanation

| Command | Purpose |
|---|---|
| mvn | Maven command |
| clean | Previous build output remove karta hai |
| compile | Main source code compile karta hai |

Maven dependency resolve karke local Maven repository mein download karega.

Linux par default local repository:

```text
~/.m2/repository/
```

Caffeine dependency ka expected location:

```text
~/.m2/repository/com/github/ben-manes/caffeine/caffeine/
```

### Dependency Verification

```bash
mvn dependency:tree
```

Yeh command project ki dependency hierarchy show karti hai.

Caffeine ko specifically check karne ke liye:

```bash
mvn dependency:tree \
  -Dincludes=com.github.ben-manes.caffeine:caffeine
```

Agar dependency successfully resolve ho gayi hai, toh output mein Caffeine artifact show hona chahiye.

---

## 5. Standalone Java Implementation

Ab hum verify karenge ki Caffeine dependency Java application mein properly work kar rahi hai.

### 5.1 Product.java

```java
package com.example.caffeine;

public record Product(
        Long id,
        String name,
        double price
) {
}
```

Java record use karne se immutable data carrier easily create ho jata hai.

### 5.2 CaffeineDemoApplication.java

```java
package com.example.caffeine;

import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;

public class CaffeineDemoApplication {

    public static void main(String[] args) {

        // Create a Caffeine cache.
        Cache<Long, Product> productCache =
                Caffeine.newBuilder()
                        .maximumSize(1_000)
                        .build();

        // Insert a product into cache.
        Product product = new Product(
                101L,
                "Laptop",
                75000.0
        );

        productCache.put(product.id(), product);

        // Retrieve product from cache.
        Product cachedProduct =
                productCache.getIfPresent(101L);

        System.out.println(cachedProduct);
    }
}
```

### Expected Output

```text
Product[id=101, name=Laptop, price=75000.0]
```

### Code Explanation

**Caffeine.newBuilder()**

Cache configuration builder create karta hai.

**maximumSize(1_000)**

Cache mein maximum 1000 entries configure karta hai.

**build()**

Configured cache instance create karta hai.

**put(key, value)**

Cache mein entry insert karta hai.

**getIfPresent(key)**

Entry present hone par value return karta hai. Entry absent hone par `null` return karta hai.

---

## 6. Gradle Dependency

Agar project Maven ki jagah Gradle use karta hai, toh dependency is tarah add kar sakte hain.

### Groovy DSL: build.gradle

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'com.github.ben-manes.caffeine:caffeine:<verified-version>'
}
```

### Kotlin DSL: build.gradle.kts

```kotlin
repositories {
    mavenCentral()
}

dependencies {
    implementation(
        "com.github.ben-manes.caffeine:caffeine:<verified-version>"
    )
}
```

`<verified-version>` ko actual compatible release version se replace karna hai.

### Gradle Verification

```bash
./gradlew clean build
```

Dependency tree:

```bash
./gradlew dependencies --configuration runtimeClasspath
```

---

## 7. Spring Boot Project Mein Caffeine

Spring Boot application mein Caffeine ko Spring Cache abstraction ke saath integrate kiya ja sakta hai.

Iske liye commonly do dependencies use hoti hain:

1. Spring Boot Cache Starter
2. Caffeine

Maven example:

```xml
<dependencies>

    <!-- Spring caching abstraction -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-cache</artifactId>
    </dependency>

    <!-- Caffeine cache implementation -->
    <dependency>
        <groupId>com.github.ben-manes.caffeine</groupId>
        <artifactId>caffeine</artifactId>
    </dependency>

</dependencies>
```

Spring Boot dependency management agar Caffeine version manage karti hai, toh explicit version omit kiya ja sakta hai. Agar manage nahi karti, toh version explicitly configure karo.

**Important:** Spring Boot 4.x ke liye apne selected release ki dependency management aur Spring Cache compatibility verify karo. Har Spring Boot version ke saath har library version automatically compatible assume mat karo.

---

## 8. Standalone Caffeine vs Spring Cache

| Feature | Standalone Caffeine | Spring Cache + Caffeine |
|---|---|---|
| Cache creation | Direct Java API | Spring configuration |
| Cache retrieval | `getIfPresent()` | `@Cacheable` or Cache API |
| Cache insertion | `put()` | `@CachePut` or Cache API |
| Cache removal | `invalidate()` | `@CacheEvict` or Cache API |
| Framework dependency | Not required | Spring required |
| Configuration | Java builder | Spring configuration + Caffeine |

### Kab kya use karein?

Standalone Caffeine use karo jab:

- Simple Java application ho.
- Cache lifecycle par direct control chahiye.
- Spring framework use nahi kar rahe.

Spring Cache abstraction use karo jab:

- Spring Boot application ho.
- Annotation-based caching chahiye.
- Business services ko caching implementation se decouple rakhna ho.

---

## 9. Common Installation Problems

### Problem 1: Dependency Not Found

Possible reasons:

- Incorrect groupId.
- Incorrect artifactId.
- Invalid version.
- Maven Central connectivity issue.

Verification:

```bash
mvn dependency:tree
```

### Problem 2: Maven Dependency Download Failure

Force dependency updates:

```bash
mvn -U clean compile
```

`-U` Maven ko missing releases aur updated snapshots check karne ke liye force karta hai.

### Problem 3: Java Version Compatibility

Java version check:

```bash
java -version
```

Maven version:

```bash
mvn -version
```

Dono verify karo ki expected JDK use ho raha hai.

### Problem 4: IDE Cannot Resolve Caffeine Imports

IntelliJ IDEA mein:

1. Maven tool window open karo.
2. Reload All Maven Projects select karo.
3. Dependency download complete hone do.
4. Project SDK verify karo.

---

## 10. Important Maven Commands Cheat Sheet

| Command | Purpose |
|---|---|
| `mvn clean` | Previous build output remove |
| `mvn compile` | Main code compile |
| `mvn test` | Tests execute |
| `mvn clean install` | Build, test aur local repository installation |
| `mvn dependency:tree` | Dependency hierarchy |
| `mvn -U clean compile` | Dependency updates force check |

---

## 11. Interview Questions

### Q1. Is Caffeine dependent on Spring Boot?

No. Caffeine standalone Java caching library hai. Spring Boot optional integration provide karta hai.

### Q2. What is the purpose of spring-boot-starter-cache?

Yeh Spring caching abstraction aur related infrastructure provide karta hai.

### Q3. Why do we use Caffeine with Spring Cache?

Spring Cache abstraction ke through Caffeine ko caching provider ke roop mein use kar sakte hain. Isse business code caching implementation details se relatively decoupled rehta hai.

### Q4. Where does Maven store downloaded dependencies?

Normally user's local Maven repository, `~/.m2/repository/` mein.

### Q5. Does maximumSize represent cache memory in MB?

No. Yeh maximum entry count configure karta hai, memory size nahi.

---

## 12. Practical Checklist

- [ ] Java 21 verify kiya
- [ ] Maven installation verify ki
- [ ] Maven project create kiya
- [ ] Caffeine dependency add ki
- [ ] Maven dependency resolve ki
- [ ] Dependency tree verify ki
- [ ] Standalone cache create ki
- [ ] Product object cache mein insert kiya
- [ ] Cache se object retrieve kiya
- [ ] Gradle dependency syntax samjha
- [ ] Spring Boot integration dependencies samjhi

---

## 13. Official References

- [Caffeine GitHub](https://github.com/ben-manes/caffeine)
- [Caffeine Wiki](https://github.com/ben-manes/caffeine/wiki)
- [Maven Central - Caffeine](https://central.sonatype.com/artifact/com.github.ben-manes.caffeine/caffeine)
- [Spring Boot Documentation](https://docs.spring.io/spring-boot/index.html)
- [Spring Framework Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)

---

## 14. Next Chapter

**Chapter 06 – Basic Caffeine Implementation**

Next chapter mein hum practical implementation ko expand karenge:

- Cache interface
- Cache creation
- put()
- getIfPresent()
- get()
- get(key, mappingFunction)
- invalidate()
- invalidateAll()
- asMap()
- LoadingCache
- Practical examples
- Unit testing

