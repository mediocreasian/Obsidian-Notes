# Chapter 4 — Design a Rate Limiter

**Source:** Alex Xu — System Design Interview, Second Edition

**Tags:** #SystemDesign #RateLimiting #Redis #DistributedSystems

## 1. What is Rate Limiting?

Rate limiting controls the number of requests a client or service can make within a specified time period.

Examples:
- Maximum 2 posts per second per user.
- Maximum 10 accounts created per day per IP address.
- Maximum 5 reward claims per week per device.
### Why implement rate limiting?

1. **Prevent resource starvation:** Protect systems from excessive requests, including DoS attacks.
2. **Reduce infrastructure costs:** Restrict unnecessary requests and expensive API calls.
3. **Prevent server overload:** Control traffic spikes and abusive clients.

When the rate limit is exceeded, the API generally responds with **HTTP 429 — Too Many Requests**.
## 2. System Requirements

The proposed distributed rate limiter should:

- Accurately limit excessive requests.
- Introduce minimal latency.
- Consume minimal memory.
- Work across multiple servers.
- Return appropriate errors when throttling.
- Remain fault-tolerant when supporting infrastructure fails.
## 3. Where Should Rate Limiting Be Implemented?

### Client-side
The client implements its own request-limiting logic.

**Disadvantage:** Cannot be trusted as an enforcement mechanism because clients can bypass or modify the logic.

### Server-side

Rate limiting is implemented within the application server.

**Advantage:** Full control over rate-limiting policies and algorithms.

### Middleware / API Gateway

Requests pass through a rate limiter before reaching the application servers.

**Advantages:**

- Centralized enforcement.
- Protects backend services.
- Can integrate with authentication and API gateway features.
    

**Takeaway:** The choice depends on the existing technology stack, engineering resources, and business requirements. An API gateway is often appropriate when the infrastructure already includes one.

---
## 4. Rate Limiting Algorithms

Alex Xu introduces five algorithms.

### 4.1 Token Bucket
![[Pasted image 20261009165111.png]]

A bucket stores tokens with a fixed maximum capacity. Tokens are refilled at a predefined rate.

Each incoming request consumes one token.

**How it works:**

1. Initialize a bucket containing tokens.
2. Refill tokens periodically.
3. Each incoming request consumes one token.
4. If a token is available, allow the request.
5. Otherwise, reject the request.

**Parameters:**

- **Bucket size:** Maximum number of tokens.
- **Refill rate:** Number of tokens added per unit of time.

**Example:**

Bucket capacity = 4 tokens

Refill rate = 2 tokens/second

- Four requests can be accepted immediately when the bucket is full.
- Once tokens are exhausted, additional requests are rejected until more tokens become available.

**Advantages:**
- Easy to implement.
- Memory efficient.
- Supports short bursts of traffic.

**Disadvantage:**
- Choosing suitable bucket capacity and refill rate can be difficult.

### 4.2 Leaking Bucket
![[Pasted image 20261009170528.png|645]]
The leaking bucket algorithm processes requests at a fixed rate, generally using a FIFO queue.

**How it works:**
1. An incoming request enters the queue if space is available.
2. Requests are processed at a constant outflow rate.
3. If the queue is full, new requests are rejected.

**Parameters:**
- **Bucket size:** Queue capacity.
- **Outflow rate:** Fixed processing rate.

**Advantages:**
- Predictable request-processing rate.
- Memory efficient with a bounded queue.

**Disadvantages:**
- Sudden bursts can fill the queue.
- New requests may be rejected while older requests remain queued.
- Requires tuning queue capacity and processing rate.

**Difference from Token Bucket:**
- Token Bucket permits bursts when tokens are available.
- Leaking Bucket smooths requests into a fixed processing rate.

### 4.3 Fixed Window Counter

Divides time into fixed intervals and counts requests received during each interval.

**Example:**

Limit = 5 requests/minute

- 10:00:00–10:00:59 → Maximum 5 requests.
- 10:01:00–10:01:59 → Counter resets, allowing another 5 requests.

**Advantages:**

- Simple implementation.
- Low memory usage.

**Disadvantage — Boundary Problem:**

Suppose five requests arrive at 10:00:59 and five more arrive at 10:01:00.

The system allows all ten requests even though they arrive within two seconds.

This occurs because the counter resets at the fixed window boundary.

### 4.4 Sliding Window Log

Tracks individual request timestamps within a rolling time window.

The log can be maintained using a Redis Sorted Set.

**How it works:**
1. Record the timestamp of each request.
2. Remove timestamps older than the current window.
3. Count timestamps within the window.
4. Accept or reject the request based on the configured limit.

**Example:**

Limit = 2 requests/minute

- 10:00:01 → Accepted.
- 10:00:30 → Accepted.
- 10:00:50 → Rejected.
- 10:01:40 → Accepted because the first two timestamps have expired from the rolling window.

**Advantage:**
- Accurate rate limiting across rolling windows.

**Disadvantage:**

- Higher memory consumption because request timestamps are stored individually, including potentially rejected requests.

### 4.5 Sliding Window Counter
![[Pasted image 20261009170608.png]]
Combines Fixed Window Counter with Sliding Window Log concepts.

Instead of maintaining every request timestamp, it estimates requests within a rolling window using the current and previous fixed-window counts.

**Formula:**
Estimated requests = Current window count + Previous window count × Overlap percentage

**Example:**
- Previous window = 5 requests.
- Current window = 3 requests.
- Previous window overlaps the rolling window by 70%.

Estimated requests = 3 + (5 × 0.7) = 6.5

The implementation applies its rounding policy when comparing against the limit.

**Advantages:**
- Memory efficient.
- Smooths traffic spikes.
- Avoids some fixed-window boundary issues.

**Disadvantage:**
- Approximate rather than completely accurate because it assumes requests are evenly distributed in the previous window.

### Algorithm Comparison

|       Algorithm        |        Key strength        | Main limitation  |
| :--------------------: | :------------------------: | :--------------: |
|      Token Bucket      |   Allows traffic bursts    | Parameter tuning |
|     Leaking Bucket     |  Constant processing rate  |  Queue overflow  |
|      Fixed Window      |    Simple and efficient    | Boundary spikes  |
|   Sliding Window Log   |  Accurate rolling limits   |   Memory usage   |
| Sliding Window Counter | Efficient rolling estimate |  Approximation   |

---
## 5. High-Level Architecture
A distributed rate limiter can use Redis to maintain request counters.

**Request flow:**
Client → Rate Limiter Middleware → API Server

The rate limiter also communicates with Redis.

**Steps:**

1. Client sends an HTTP request.
2. Middleware identifies the applicable rate-limiting rule.
3. Middleware retrieves the current request count from Redis.
4. Middleware evaluates the configured threshold.
5. If the request is allowed, the counter is updated and the request proceeds.
6. Otherwise, return HTTP 429.

### Why Redis?
Redis provides:

- Low-latency in-memory operations.
- Shared counters for multiple application servers.
- Automatic key expiration.

Important commands:
- `INCR` — Increment a counter.
- `EXPIRE` — Set a key's expiration time.

## 6. Rate Limiting Rules
Rules can define different policies for users, IP addresses, endpoints, or request types.

**Example:**
- Login endpoint → 5 requests/minute.
- Marketing messages → 5 requests/day.

Rules can be maintained in configuration files and loaded into a cache for efficient access.

### HTTP response headers
- `X-Ratelimit-Remaining` — Requests remaining.
- `X-Ratelimit-Limit` — Maximum allowed requests.
- `X-Ratelimit-Retry-After` — Time to wait before retrying.

Rate-limited requests can be discarded or, depending on the use case, queued for later processing.

---
## 7. Distributed Rate Limiting Challenges

### 7.1 Race Conditions
Consider a Redis counter currently equal to 3.

Two requests arrive simultaneously.

- Request A reads counter = 3.
- Request B reads counter = 3.
- Both calculate counter = 4.
- Both write 4.

**Expected counter = 5, but actual counter = 4.**

This is a race condition caused by concurrent access.

**Solutions discussed by Alex Xu:**
- Redis Lua scripts.
- Redis Sorted Sets.

Lua scripts can execute the rate-limiting logic atomically and avoid interleaving operations.

### 7.2 Synchronization Across Servers

Suppose two API servers each implement a rate limiter.

If each server maintains independent counters, a user may bypass the global rate limit by sending requests to different servers.

**Solution:** Use a centralized data store such as Redis so rate limiter instances can access shared counters.

Sticky sessions are another possible technique, but they reduce flexibility and scalability.

---
## 8. Performance Optimization

**Multi-data-center deployment:** Place rate-limiting services geographically closer to clients to reduce network latency.

**Eventual consistency:** Synchronizing distributed rate-limiting data can involve an eventual consistency model.

### Monitoring

Track:

- Whether the chosen algorithm effectively controls traffic.
- Whether configured rules are too strict or too permissive.
- How the system behaves during sudden traffic spikes.

Token Bucket can be appropriate when short traffic bursts are expected.

## 9. Additional Design Considerations

**Hard vs Soft Rate Limiting**

- Hard: Requests cannot exceed the configured limit.
- Soft: Temporary excess traffic is allowed.

**Rate Limiting Layers**

- Application layer (Layer 7): HTTP request limiting.
- Network layer (Layer 3): IP-based rate limiting.

**Client Best Practices**

- Use caching to reduce repeated API requests.
- Handle rate-limit responses gracefully.
- Implement backoff before retrying.

## Chapter 4 — Key Takeaways

1. Rate limiting protects availability, performance, and infrastructure costs.   

2. Token Bucket is useful when short bursts must be supported.

3. Sliding Window Log gives accurate rolling-window limiting at a higher memory cost.

4. Sliding Window Counter offers a memory-efficient approximation.

5. Redis can maintain shared counters across distributed application servers.

6. Concurrent counter updates require race-condition handling.

7. Rate-limiting rules should be monitored and adjusted based on real system behaviour.

---
