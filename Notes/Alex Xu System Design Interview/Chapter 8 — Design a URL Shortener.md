# Chapter 8: Design a URL Shortener

**Tags:** #SystemDesign #URLShortener #Base62 #UniqueID #Caching #Database #Scalability #DistributedSystems

> [!abstract] Overview
> A URL shortener stores a mapping between a short code and an original URL. Creating a link generates and stores that mapping; opening the link looks it up and returns an HTTP redirect.
>
> The chapter's chosen approach is **unique ID generation + Base62 encoding**, supported by a database and a cache.

## 1. Requirements and scope

### Functional requirements
- Accept a long URL and return a short URL.
- Redirect visitors from the short URL to the original URL.
- Use numbers and uppercase/lowercase letters for the short code.
- Keep codes as short as practical.
- For this design, links cannot be updated or deleted.

### Nonfunctional requirements
- High availability: existing links should remain accessible.
- Low redirect latency.
- Scalability and fault tolerance.

Example:

```text
Original: https://example.com/articles/system-design?source=newsletter
Short:    https://short.example/2TX
```

The service stores the relationship between these two URLs.

## 2. Capacity estimation

| Item | Assumption or calculation | Estimate |
| --- | --- | --- |
| Links created per day | Given | 100 million |
| Average writes/second | 100 million ÷ 86,400 | About 1,160 |
| Read-to-write ratio | Assumed | 10:1 |
| Average reads/second | 1,160 × 10 | About 11,600 |
| Retention | Assumed | 10 years |
| Total records | 100 million × 365 × 10 | 365 billion |
| Average original URL size | Assumed | 100 bytes |
| Original URL storage | 365 billion × 100 bytes | 36.5 TB |

> [!warning] Storage calculation correction
> The book gives 365 TB, but its stated assumptions produce **36.5 TB** of original URL data. The 365 billion records already include ten years, so do not multiply by ten years again.
>
> This excludes IDs, short codes, indexes, row overhead, replicas, and backups. Actual storage requirements will be higher.

These are average traffic estimates. Peak traffic and popular links need additional capacity.

## 3. API design

The essential operations are:

| Operation | Example endpoint | Behavior |
| --- | --- | --- |
| Create a short URL | `POST /api/v1/data/shorten` | Accept a long URL and return its short URL |
| Follow a short URL | `GET /{shortCode}` | Look up its destination and return a redirect |

Example create request:

```json
{
  "longUrl": "https://example.com/articles/system-design"
}
```

Example redirect response:

```http
HTTP/1.1 302 Found
Location: https://example.com/articles/system-design
```

> [!important] A redirect is a separate browser request
> The shortener returns a status code and a `Location` header. The browser then requests the destination website. The shortener does not need to download and forward the destination page.

## 4. 301 versus 302 redirects
![[Pasted image 20261119225433.png]]

| Aspect | 301 | 302 |
| --- | --- | --- |
| Meaning | Permanent move | Temporary move |
| Browser behavior | Can cache the redirect and bypass the shortener later | Common choice when visits should return through the shortener |
| Main benefit | Reduces repeat requests to the service | Makes server-side click analytics easier |
| Tradeoff | Some repeat visits may bypass analytics | More requests reach the shortener |

> [!note] Caching nuance
> The chapter simplifies this as “301 is cached, 302 is not.” Actual caching also depends on response headers and client behavior. If tracking visits matters, choose the redirect and cache policy together.

## 5. Data model

The book uses a simplified relational table:

| Column | Purpose |
| --- | --- |
| `id` | Globally unique numeric identifier |
| `shortURL` | Short code or shortened URL |
| `longURL` | Original destination URL |

Example:

| id | shortURL | longURL |
| --- | --- | --- |
| 11157 | 2TX | https://example.com/articles/system-design |

In implementation, storing only the code avoids repeating the domain in every row.

- Index the short code for fast redirect lookups.
- Enforce uniqueness of the short code.
- If reusing an existing link for the same long URL, provide an efficient long-URL lookup too.

> [!important] Persistence versus cache
> The database holds the durable mappings. The cache holds frequently accessed mappings to reduce database reads and redirect latency.

## 6. How many characters do we need?


Allowed characters:

```text
0–9  → 10 characters
a–z  → 26 characters
A–Z  → 26 characters
Total: 62
```

Each position has 62 possibilities, so a code of length n has **62ⁿ possible combinations**.

![[Pasted image 20261119230028.png]]

Six characters cannot cover 365 billion links. Seven characters provide about **3.52 trillion combinations**.

> [!note] Capacity versus encoding length
> Seven characters describe the chosen code space. Ordinary Base62 encoding produces variable-length strings: a small ID can produce a short code such as `2TX`.
>
> To keep all codes within seven characters, generated IDs must stay below 62⁷. A unique ID generator does not automatically guarantee this; a full-width Snowflake ID may require more characters.

## 7. Approach A: Hash + collision resolution
![[Pasted image 20261119225933.png]]
### Concept
Hash the original URL, take a short portion of the result, and use it as the code.

### How it works
1. Hash the long URL.
2. Take a seven-character candidate.
3. Check whether the candidate is already assigned.
4. If unused, save the mapping.
5. If assigned to another URL, append an extra string to the input and try again.

A **collision** occurs when different original URLs produce the same short code.

### Tradeoffs
- Does not require a separate numeric ID generator.
- Truncation introduces collision risk.
- Collision checks and retries increase database work.
- Taking seven hexadecimal hash characters uses only 16 characters per position, rather than all 62.

The book mentions a **Bloom filter** to reduce unnecessary existence checks:

- “Definitely absent” means the element is not in the represented set.
- “Possibly present” still requires a database check.
- False positives are possible.

> [!warning] Concurrency still matters
> Two requests could both check and see that a code is unused. A database uniqueness constraint and retry handling protect the final write. A Bloom filter is an optimization, not the final uniqueness guarantee.

## 8. Approach B: Unique ID + Base62 conversion

### Concept
Generate a unique integer and represent it using 62 symbols.

```text
Unique ID → Base62 encoding → Short code
11157     → Base62 encoding → 2TX
```

> [!important] Base62 is encoding
> Base62 changes how a number is written. It does not hash the original URL or compress the entire URL.
>
> Different nonnegative IDs produce different Base62 strings when the same alphabet and encoding rules are used.

### Character mapping

The book uses this alphabet order:

```text
0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ
```

| Numeric value | Symbol |
| ------------- | ------ |
| 0–9           | 0–9    |
| 10–35         | a–z    |
| 36–61         | A–Z    |

For the example: **2 → 2**, **55 → T**, **59 → X**.

![[Pasted image 20261119230242.png]]
### Worked example: 11157 → 2TX

Repeatedly divide by 62 and record the remainder:

| Step | Division | Quotient | Remainder | Symbol |
| --- | --- | --- | --- | --- |
| 1 | 11157 ÷ 62 | 179 | 59 | X |
| 2 | 179 ÷ 62 | 2 | 55 | T |
| 3 | 2 ÷ 62 | 0 | 2 | 2 |

Read the symbols **from the last remainder to the first**:

```text
2TX
```

Why reverse them? Division extracts the lowest-value position first, just as the final digit of a decimal number is its units digit.

### Verify by converting back

Decimal place values are powers of 10. Base62 place values are powers of 62:

```text
2TX = 2 × 62² + 55 × 62¹ + 59 × 62⁰
    = 2 × 3844 + 55 × 62 + 59 × 1
    = 7688 + 3410 + 59
    = 11157
```

> [!tip] Remember the direction
> **Encode:** repeatedly divide by 62, then reverse the remainders.
>
> **Decode:** multiply each symbol's value by its positional power of 62, then add.

### Tradeoffs
- No encoding collisions when IDs are unique.
- Requires a globally unique ID generator.
- Code length increases as IDs grow.
- Sequential IDs produce predictable codes; Base62 is not encryption.

## 9. Compare the approaches

| Aspect | Hash + collision resolution | Unique ID + Base62 |
| --- | --- | --- |
| Input | Original URL | Unique integer |
| Separate ID generator | Not required for code generation | Required |
| Collisions | Must detect and resolve | None if IDs are unique |
| Code length | Can choose a fixed truncated length | Depends on ID magnitude |
| Predictability | Depends on hash and collision strategy | Sequential IDs are easy to enumerate |
| Chapter's choice | Alternative | Selected design |

## 10. URL creation flow
![[Pasted image 20261119225710.png]]


1. Receive the long URL.
2. Check whether it already has a mapping.
3. Return the existing short URL if found.
4. Otherwise generate a unique ID.
5. Encode the ID in Base62.
6. Save the mapping before returning the new link.

The book's larger example is:

```text
ID:         2009215674938
Short code: zn9edcu
```

> [!note] Link reuse is a product decision
> This chapter reuses the existing short URL for the same long URL. A product could instead create separate links for different users or campaigns. That changes the deduplication rules.

## 11. Redirect flow and architecture
![[Pasted image 20261119225812.png]]
```mermaid
flowchart TD
    U["Browser"] --> L["Load balancer"]
    L --> W["Stateless web servers"]
    W --> C{"Code in cache?"}
    C -->|Yes| R["Return HTTP redirect"]
    C -->|No| D["Look up code in database"]
    D --> E{"Mapping found?"}
    E -->|Yes| F["Populate cache"]
    F --> R
    E -->|No| N["Return 404"]
```

The cache can store:

```text
shortCode → longURL
```

This is a cache-aside flow:
1. Check the cache.
2. On a miss, query the database.
3. If found, populate the cache and return the redirect.
4. If missing, return an appropriate error such as 404.

> [!important] We do not reverse a hash to recover the URL
> Decoding `2TX` gives the numeric ID `11157`, not the original URL.
>
> The destination still comes from the stored mapping. Depending on the schema, look it up using either the short code or decoded ID.

## 12. Scaling and further discussion

The chapter suggests discussing:
- **Rate limiting:** protect link creation from excessive requests.
- **Web tier scaling:** add stateless servers behind a load balancer.
- **Database scaling:** use replication and sharding as needed.
- **Analytics:** record clicks, timing, and traffic sources.
- **Reliability:** consider availability, consistency, and fault recovery.

Practical extensions beyond the chapter's core design:
- Popular links can create hot keys; caching reduces database pressure.
- Keep analytics processing asynchronous to limit redirect latency.
- Use a consistent, case-sensitive code comparison policy: `a` and `A` represent different Base62 values.
- Consider malicious destinations and URL validation in a production service.

If keeping only three screenshots, choose **Base62 conversion**, **URL creation flow**, and **redirect architecture**.

## 13. Key takeaways

> [!important] Key Takeaways
> - A URL shortener is fundamentally a persistent **short-code-to-destination mapping**.
> - The workload is read-heavy, so optimize redirects with caching.
> - Seven Base62 positions provide about 3.52 trillion combinations.
> - **Base62 represents a unique number compactly; it does not encode the original URL.**
> - Hash truncation requires collision handling; unique ID + Base62 moves uniqueness responsibility to the ID generator.
> - Choose redirect status and caching policy according to load and analytics needs.
> - A seven-character target constrains the numeric ID range.
> - Database constraints protect uniqueness under concurrent requests.

### Quick recall
1. Why do six Base62 characters fall short of the chapter's target?
2. Why are remainders read in reverse when encoding?
3. What makes unique ID + Base62 collision-free?
4. Why do we still need a database after decoding a short code?
5. How can 301 redirects affect click analytics?

### Connections to earlier chapters
- Chapter 1 — load balancing, caching, replication, and sharding.
- Chapter 2 — capacity estimation and storage calculations.
- Chapter 4 — rate limiting.
- Chapter 7 — generating globally unique IDs.

