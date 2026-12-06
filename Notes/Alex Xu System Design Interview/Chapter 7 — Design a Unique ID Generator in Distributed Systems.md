# Chapter 7: Design a Unique ID Generator in Distributed Systems

**Tags:** #SystemDesign #DistributedSystems #UniqueID #Snowflake #Scalability #HighAvailability

> [!abstract] Overview  
> In a distributed system, multiple servers may need to generate IDs simultaneously. A traditional database `AUTO_INCREMENT` works easily with a single database, but coordinating a sequence across many databases and data centers can become a bottleneck. This chapter evaluates **multi-master replication, UUID, ticket server, and Twitter Snowflake**, then chooses a **64-bit Snowflake-style ID** that combines time, server identity, and a per-millisecond sequence number.

## 1. Understand the problem and establish design scope

Before designing the solution, clarify what “unique ID” actually means. The chapter's interviewer gives these requirements:

|Requirement|Meaning|
|---|---|
|Unique|No two generated records should receive the same ID.|
|Numeric|IDs contain numeric values only.|
|Fits in 64 bits|IDs must be representable within a 64-bit value.|
|Ordered by date|Later-generated IDs should be larger than earlier ones, based on time.|
|Throughput|Generate **over 10,000 IDs per second**.|

The interviewer explicitly says that IDs **do not have to increment by exactly 1**. They only need to increase with time.

> [!important] Clarify “ordered by date”  
> The chapter describes timestamp-based ordering. In real systems, it is important to ask whether the requirement means **approximately time-sortable IDs** or a **strict global order across every server**. Snowflake provides time-oriented sorting, but clock differences and simultaneous generation across machines mean it does **not** inherently guarantee strict chronological order globally.

### Why `AUTO_INCREMENT` alone is insufficient

Imagine two separate database servers independently inserting new records:


```mermaid
flowchart TD
    A[Application requests new IDs] --> B[Database Server A]
    A --> C[Database Server B]
    B --> D[Generates ID 1001]
    C --> E[Generates ID 1001]
    D --> F{IDs merged into one system}
    E --> F
    F --> G[Collision: duplicate ID]
```

> [!note] Core challenge  
> **Uniqueness requires coordination or a construction that avoids collisions by design.** A distributed ID generator tries to avoid a central bottleneck while ensuring that different servers cannot create the same ID.

## 2. Compare the four approaches

### 2.1 Multi-master replication
![[Pasted image 20261106175343.png]]

Use the database's `AUTO_INCREMENT` feature, but give each database a distinct starting point and increment IDs by `k`, where `k` is the number of database servers.

For **two** databases:

|Database A|Database B|
|---|---|
|1|2|
|3|4|
|5|6|
|7|8|

Each database increments its own IDs by **2**, ensuring the two sequences do not overlap (provided the initial offsets and increments remain correctly configured).

````
```mermaid
flowchart LR
    A[Requests] --> B[Database A: 1, 3, 5, 7]
    A --> C[Database B: 2, 4, 6, 8]
    B --> D[Unique IDs across two servers]
    C --> D
```
````

**Benefit:** A simple way to partition numeric IDs across multiple databases.

**Limitations described in the book:**

- Difficult to scale across multiple data centers.
- IDs produced on different servers do not necessarily increase with generation time.
- Adding or removing database servers is difficult because the increment/offset plan may need to change.

> [!example] Why sorting fails  
> Database A can issue `101` at 10:00:00 and Database B can issue `100` at 10:00:01. The later-generated ID is smaller. **Uniqueness does not automatically mean time ordering.**

**Book screenshot:** Figure **7-2**, _Multi-master replication_. Look at the separate database sequences.

### 2.2 UUID (Universally Unique Identifier)![[Pasted image 20261106175429.png]]

A UUID is a **128-bit** identifier. Each application server can generate one independently, without calling a central ID service.

Example UUID:

`09c93e62-50b4-468d-bf8a-c07e1040bfb2`

`
```mermaid
flowchart TD
    A[Client Requests] --> B[Web Server A]
    A --> C[Web Server B]
    A --> D[Web Server C]
    B --> E[Generate UUID locally]
    C --> F[Generate UUID locally]
    D --> G[Generate UUID locally]
```


**Advantages:**

- No central coordinator is required.
- Generators scale naturally with the number of application servers.
- Collisions are extremely unlikely with appropriately generated UUIDs.

**Disadvantages for this interview:**

- A UUID is **128 bits**, exceeding the **64-bit** requirement.
- The UUID approach discussed in the chapter does not provide time-ordered IDs.
- Standard UUID strings include hexadecimal letters, while the interviewer wants numeric IDs.

> [!note] Additional context (beyond the chapter)  
> A UUID is fundamentally a 128-bit value even if commonly displayed as a hexadecimal string. Some modern UUID formats are time-sortable, but the chapter evaluates the general UUID approach against its particular requirements.

**Book screenshot:** Figure **7-3**, _UUID design_ showing independent ID generation by web servers.

### 2.3 Ticket server

A ticket server provides numeric IDs from a **central database using `AUTO_INCREMENT`**. Instead of every application generating its own number, applications request the next unique ticket.

```mermaid
flowchart TD
    A[App Server A] --> T[Ticket Server]
    B[App Server B] --> T
    C[App Server C] --> T
    T --> D[(Database AUTO_INCREMENT)]
    D --> T
    T --> E[Unique numeric tickets]
```


**Advantages:**

- Numeric IDs.
- Straightforward design, especially for small or medium-sized systems.

**Disadvantages:**

- A single ticket server can become a **single point of failure**.
- Adding multiple ticket servers introduces synchronization and availability challenges.

> [!warning] Central dependency  
> When the ticket server is unavailable, applications that depend on it may be unable to create IDs. Replicating the service is not enough by itself: the servers must also avoid issuing overlapping sequences.

The chapter references Flickr's ticket-server design as a real-world example.

### 2.4 Twitter Snowflake

Snowflake encodes multiple pieces of information into one **64-bit integer**. Different machines can generate IDs locally, but the machine-identifying bits prevent one server's IDs from overlapping with another's under the scheme's assumptions.

```mermaid
flowchart TD
    A[Requests] --> B[Service A / ID Generator]
    A --> C[Service B / ID Generator]
    A --> D[Service C / ID Generator]
    B --> E[Timestamp + Server Identity + Sequence]
    C --> F[Timestamp + Server Identity + Sequence]
    D --> G[Timestamp + Server Identity + Sequence]
    E --> H[Unique 64-bit IDs]
    F --> H
    G --> H
```


The chapter chooses this approach because it fits the specified requirements without relying on a central ticket server for every generated ID.

### Comparison

|Approach|Fits 64-bit?|Distributed generation?|Time-oriented sorting?|Main drawback|
|---|---|---|---|---|
|Multi-master replication|Yes|Across configured DB servers|No|Hard to expand/reconfigure|
|UUID (as discussed in book)|**No: 128-bit**|Yes|No|Does not meet ID format|
|Ticket server|Yes|Central ID allocation|Typically increasing tickets|Central dependency / failure risk|
|**Snowflake**|**Yes**|**Yes**|**Yes, with clock caveats**|Requires clock and node-ID management|

## 3. Snowflake ID structure: 64 bits

The chapter divides each ID into the following fields:
![[Pasted image 20261106175318.png]]

|Field|Bits|Purpose|Capacity|
|---|---|---|---|
|Sign bit|1|Always `0` in this design|Reserved|
|Timestamp|41|Milliseconds since a custom epoch|About **69 years**|
|Datacenter ID|5|Distinguishes data centers|**32** data centers|
|Machine ID|5|Distinguishes machines _within_ a data center|**32** machines per data center|
|Sequence number|12|Distinguishes IDs generated in the same millisecond on the same machine|**4,096** values/ms/machine|
|**Total**|**64**|||

``` markdown
| 1 bit |      41 bits      |  5 bits  |  5 bits  |   12 bits   |
+-------+-------------------+----------+----------+-------------+
| Sign  |     Timestamp     | Data Ctr | Machine  |  Sequence   |
+-------+-------------------+----------+----------+-------------+
    0   |    Time since     |   Server identity   |   Counter   |
        |    custom epoch   |
```

**Book screenshot (highest priority):** Figure **7-5**, the _Snowflake 64-bit ID layout_. Place it directly below this table in Obsidian.

### 3.1 Sign bit (1 bit)

The most significant bit is **0**. The book reserves it for possible future uses and mentions distinguishing signed and unsigned values.

### 3.2 Timestamp (41 bits)
![[Pasted image 20261106175407.png]]
Snowflake stores the elapsed milliseconds since a **custom epoch**, not the full current Unix timestamp.

The book uses Twitter Snowflake's epoch:

```
1288834974657 milliseconds since Unix epoch
≈ November 4, 2010, 01:42:54 UTC
```

The timestamp calculation is:

```
elapsedTime = currentTimeMillis - customEpochMillis
```

**Why a custom epoch?** Storing the difference allows the timestamp field to use a limited number of bits while covering many future years.

Maximum representable timestamp offset:

\[ 2^{41}-1 = 2,199,023,255,551\ \text{milliseconds} \]

That corresponds to approximately **69.7 years** (roughly 69 years in the book).

> [!important] Timestamp does not store the date as text  
> The 41-bit field is an **integer offset** from the custom epoch. To get back the approximate creation time, take the timestamp field and **add the custom epoch**.

**Book screenshot:** Figure **7-7**, which demonstrates converting the timestamp field to a date/time.

### 3.3 Datacenter ID (5 bits)

Five bits allow:

\[ 2^5 = 32\ \text{datacenter IDs (0–31)} \]

It tells the ID generator **which datacenter** it belongs to.

### 3.4 Machine ID (5 bits)

Five bits allow:

\[ 2^5 = 32\ \text{machine IDs (0–31) per datacenter} \]

Together, datacenter ID and machine ID identify the generating node:

\[ 32 \times 32 = 1,024\ \text{distinct node identities} \]

> [!warning] Machine IDs must not collide  
> If two independent generators use the **same datacenter ID and machine ID** at the same time, their timestamp/sequence combinations can overlap. The book says datacenter and machine IDs are selected at startup and usually remain unchanged while the generator runs.

### 3.5 Sequence number (12 bits)

The sequence is a counter that distinguishes multiple IDs generated **within the same millisecond by the same machine**.

\[ 2^{12} = 4,096\ \text{sequence values: 0–4095} \]

Example for one machine:

|Millisecond|Sequence|Result|
|---|---|---|
|1000|0|First ID in this millisecond|
|1000|1|Second ID in this millisecond|
|1000|2|Third ID in this millisecond|
|1001|0|New millisecond, sequence resets|

**Theoretical per-machine maximum:** `4,096 IDs/ms × 1,000 ms/s = 4,096,000 IDs/s` if the generator can keep up. Actual throughput will be lower depending on implementation and infrastructure.

> [!note] Bit budget trade-off  
> The total available width is fixed: **1 + 41 + 5 + 5 + 12 = 64**. Allocating additional bits to one field requires removing them from another. For example, increasing sequence bits improves burst capacity but may reduce the available timestamp range or number of supported machines.

## 4. How Snowflake generates an ID

The four meaningful fields are packed into specific positions by shifting bits left and joining them with bitwise OR.

```
[ sign ][ timestamp ][ datacenter ][ machine ][ sequence ]
            << 22        << 17        << 12       << 0
```

The shifts come from the number of bits to the **right** of each field:

- Timestamp: `5 + 5 + 12 = 22` positions.
- Datacenter: `5 + 12 = 17` positions.
- Machine: `12` positions.
- Sequence: `0` positions.

**Formula:**

```
long id = (timestampOffset << 22)
        | (datacenterId   << 17)
        | (machineId      << 12)
        | sequence;
```

> [!example] Worked example (illustrative values)  
> Suppose `timestampOffset = 1000`, `datacenterId = 7`, `machineId = 8`, and `sequence = 3`.
> 
> ```
> (1000 << 22) = 4,194,304,000
> (7    << 17) =       917,504
> (8    << 12) =        32,768
> (3)          =             3
> --------------------------------
> ID           = 4,195,254,275
> ```
> 
> This is a numerical ID derived from **time + datacenter + machine + sequence**. The numeric example is added for learning; it is not a worked example printed in the chapter.

### Generation flow

````
```mermaid
flowchart TD
    A[Request an ID] --> B[Read current time in milliseconds]
    B --> C{Clock moved backwards?}
    C -- Yes --> D[Reject or apply clock-rollback policy]
    C -- No --> E{Same millisecond as previous ID?}
    E -- No --> F[Reset sequence to 0]
    E -- Yes --> G[Increment sequence]
    G --> H{Sequence overflowed?}
    H -- Yes --> I[Wait until next millisecond]
    I --> F
    H -- No --> J[Pack timestamp, datacenter, machine, sequence]
    F --> J
    J --> K[Return 64-bit ID]
```
````

> [!note] Source vs implementation detail  
> The **field structure, per-millisecond sequence, and startup-assigned node IDs** come from the book. The diagram's exact **rollback and overflow handling** is an additional practical implementation example; the chapter flags clock synchronization as a concern but does not mandate a particular rollback algorithm.

## 5. Java implementation (supplementary learning example)

The book explains the Snowflake scheme but does **not** provide this Java implementation. The following simplified example helps connect the bit layout to a thread-safe generator in a single JVM.

``` java 
public final class SnowflakeIdGenerator {

    // Twitter Snowflake's custom epoch from the book.
    private static final long EPOCH = 1288834974657L;

    private static final long MAX_NODE_ID = 31L;
    private static final long SEQUENCE_MASK = 4095L;

    private final long datacenterId;
    private final long machineId;

    private long lastTimestamp = -1L;
    private long sequence = 0L;

    public SnowflakeIdGenerator(long datacenterId, long machineId) {
        if (datacenterId < 0 || datacenterId > MAX_NODE_ID) {
            throw new IllegalArgumentException("datacenterId must be 0..31");
        }
        if (machineId < 0 || machineId > MAX_NODE_ID) {
            throw new IllegalArgumentException("machineId must be 0..31");
        }
        this.datacenterId = datacenterId;
        this.machineId = machineId;
    }

    public synchronized long nextId() {
        long now = System.currentTimeMillis();

        if (now < lastTimestamp) {
            throw new IllegalStateException("Clock moved backwards");
        }

        if (now == lastTimestamp) {
            // Bitwise AND wraps the sequence to the 12-bit range.
            sequence = (sequence + 1) & SEQUENCE_MASK;

            if (sequence == 0) {
                // The 4096 combinations for this millisecond were used.
                do {
                    now = System.currentTimeMillis();
                } while (now <= lastTimestamp);
            }
        } else {
            sequence = 0;
        }

        lastTimestamp = now;
        long timestampOffset = now - EPOCH;

        if (timestampOffset < 0 || timestampOffset >= (1L << 41)) {
            throw new IllegalStateException("Timestamp exceeds 41-bit range");
        }

        return (timestampOffset << 22)
                | (datacenterId << 17)
                | (machineId << 12)
                | sequence;
    }
}
```

**Key implementation details:**

- `synchronized` ensures that threads **within this generator instance** do not simultaneously reuse the same sequence value.
- The node IDs must be **unique among concurrently active generators**; `synchronized` cannot prevent collisions across separate JVMs.
- When 4,096 values have been used in a millisecond, wait until the timestamp advances.
- When the clock moves backwards, this example **throws an exception** rather than silently risking duplicate IDs.
- This is a teaching example, **not** a production-ready distributed coordination solution for machine-ID allocation, failover, or clock anomalies.

### Example in a Spring Boot environment

``` markdown
Spring Boot Instance A
  datacenter-id = 1
  machine-id    = 1

Spring Boot Instance B
  datacenter-id = 1
  machine-id    = 2

Spring Boot Instance C
  datacenter-id = 2
  machine-id    = 1
```

Each instance can produce IDs locally. However, when running multiple ECS tasks, Kubernetes pods, or dynamically scaled service instances, you need a **reliable allocation mechanism** to prevent duplicate `(datacenterId, machineId)` pairs. This infrastructure recommendation is beyond the book's explicit design.

## 6. Deep-dive questions and production caveats

### 6.1 How do multiple servers avoid duplicates?

Consider two servers at the same millisecond, both generating sequence `0`:

``` bash
Server A: (timestamp=1000, datacenter=1, machine=1, sequence=0)
Server B: (timestamp=1000, datacenter=1, machine=2, sequence=0)
```

The timestamp and sequence match, but the **machine ID differs**. Therefore, the packed 64-bit IDs differ too.

> [!important] The uniqueness invariant  
> Two active generators must not issue the same combination of **timestamp offset + datacenter ID + machine ID + sequence**. Valid node-ID allocation and clock handling are essential to making that invariant hold.

### 6.2 What if the system clock moves backwards?

Snowflake relies on timestamps. If a machine's clock is moved to an earlier millisecond, it may revisit a previously used timestamp and sequence, creating a duplicate ID for the same node identity.

The chapter raises **clock synchronization** and names **Network Time Protocol (NTP)** as a common solution, but does not prescribe a full clock-rollback algorithm.

**Supplementary engineering strategies:** refuse to generate IDs until the clock catches up; wait for a small rollback; or use a carefully designed logical/monotonic clock strategy. Each has availability and correctness trade-offs.

### 6.3 Why not just add more sequence bits?

Because there are only 64 bits. If the system needs more than 4,096 IDs in a single millisecond per machine, you could allocate more sequence bits, but you must reduce another field's width. The chapter explicitly recommends **section-length tuning** based on expected traffic and system lifespan.

### 6.4 Is every later ID guaranteed to be larger?

**Within one well-behaved generator**, successive millisecond timestamps dominate the lower bits, so IDs generally increase with time, and sequences increase within the millisecond.

**Across different generators**, strict ordering by actual creation time is not guaranteed if clocks disagree. Also, IDs generated at the same timestamp are sorted partly by datacenter and machine identifiers, not by which request happened first.

### 6.5 What does high availability mean for an ID generator?

The chapter calls the ID generator **mission-critical** and notes that it should be highly available. Snowflake allows generation on multiple machines without a ticket-server round trip, but an operational design still needs safeguards against duplicate node IDs, clock problems, instance replacement, and service restarts.

> [!tip] Interview insight  
> Don't stop after explaining the 64-bit layout. Discuss **how node IDs are allocated**, **what happens on clock rollback**, **what happens when the sequence fills up**, and **how the system remains available** during failures.

## 7. Follow the book's interview process

```mermaid
flowchart TD
    A[Step 1: Clarify ID requirements] --> B[Step 2: Evaluate four approaches]
    B --> C[Select Snowflake]
    C --> D[Step 3: Deep dive into timestamp and sequence]
    D --> E[Step 4: Discuss clock synchronization, bit tuning and high availability]
```


1. **Understand the problem:** uniqueness, numeric format, 64-bit width, time ordering, and throughput.
2. **Propose alternatives:** multi-master replication, UUID, ticket server, and Snowflake.
3. **Deep dive:** field allocation, custom epoch, sequence capacity, and node identity.
4. **Wrap up:** clock synchronization, bit tuning, and high availability.




## 8. Key takeaways

> [!success] Key takeaways
> 
> 1. **Distributed uniqueness** is more challenging than single-database `AUTO_INCREMENT`.
> 2. The exact **requirements** determine which generator design is appropriate.
> 3. **Multi-master replication** allocates non-overlapping sequences but is awkward to reconfigure and not time-ordered.
> 4. **UUIDs** can be generated independently but the version discussed in the book doesn't fit the 64-bit requirement.
> 5. **Ticket servers** offer simple numeric IDs but introduce a central dependency.
> 6. **Snowflake** packs the timestamp, datacenter ID, machine ID, and sequence into a 64-bit number.
> 7. **41 timestamp bits** cover roughly **69 years** from the chosen custom epoch.
> 8. **12 sequence bits** allow **4,096 IDs per millisecond per machine** in theory.
> 9. **Unique node identities and safe clock behavior** are critical for avoiding collisions.
> 10. **Bit allocation, availability, and ordering guarantees** are the most useful topics to discuss in the interview deep dive.