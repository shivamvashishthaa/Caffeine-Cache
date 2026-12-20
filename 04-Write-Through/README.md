# 11. Write-Through – Partial Failure and Recovery

---

## 11.1 Partial Failure Scenario

**Initial State:**

- PostgreSQL Product 101 price = ₹500
- Redis Product 101 price = ₹500

Admin price ₹500 se ₹600 update karta hai.

PostgreSQL update successful ho jata hai, lekin Redis update fail ho jata hai.

### Result

```text
PostgreSQL = ₹600 (Updated)
Redis      = ₹500 (Old / Stale)
```

Is situation mein PostgreSQL aur Redis ke beech data inconsistency create ho jaati hai.

---

## 11.2 Understanding the Failure

### Q1. PostgreSQL mein kya value hogi?

₹600.

Reason: PostgreSQL update successfully commit ho chuka hai. Redis failure automatically PostgreSQL transaction rollback nahi karta.

### Q2. Redis mein kya value hogi?

₹500.

Reason: Redis update operation fail ho gaya, isliye old cached value available hai.

### Q3. Next GET request par kya milega?

₹500.

Reason: Redis mein old value available hai aur Cache HIT hone par application PostgreSQL ko hit nahi karegi.

### Q4. Kya ye production mein acceptable hai?

Normally nahi, especially jab product price jaisa business-critical data serve ho raha ho.

User ko stale price mil sakta hai, jabki actual database price ₹600 hai.

---

## 11.3 Cache Invalidation se Recovery

Agar PostgreSQL update successful hai lekin Redis update fail ho gaya, toh ek recovery approach Redis ki old entry delete karna hai.

### Flow

```text
PostgreSQL = ₹600
Redis      = ₹500
      |
      v
Delete Redis Entry
      |
      v
Redis Entry Removed
      |
      v
Next GET Request
      |
      v
Cache MISS
      |
      v
PostgreSQL Fetch
      |
      v
Product Price = ₹600
      |
      v
Store ₹600 in Redis
      |
      v
Return Response
```

**Important:** Cache invalidation sirf Redis ki cached entry delete karti hai. PostgreSQL ka original data delete nahi hota.

---

## 11.4 Production Recovery Mechanisms

| Mechanism | Purpose |
|---|---|
| Retry | Failed Redis operation dobara attempt karna |
| Cache Invalidation | Stale cache entry delete karna |
| Event-based Sync | Update event ke through cache synchronize karna |
| Reconciliation | DB aur cache ke differences detect aur correct karna |
| Monitoring | Cache update failures detect karna |

**Production Note:** Redis invalidation bhi fail ho sakti hai. Isliye retry, monitoring aur reconciliation ka proper mechanism hona chahiye.

---

## 11.5 Understanding Checkpoint

**Scenario:**

- PostgreSQL Product 101 price = ₹600
- Redis Product 101 price = ₹500
- Application Redis ki old entry successfully delete kar deti hai.
- Ab user GET Product 101 API call karta hai.

**Question:**

1. Cache HIT hoga ya Cache MISS?
2. Product kahan se fetch hoga?
3. Redis mein kaunsi value store hogi?
4. PostgreSQL ka original data delete hoga ya safe rahega?
