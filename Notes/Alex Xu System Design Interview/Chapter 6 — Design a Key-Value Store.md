# Chapter 6 — Design a Key-Value Store
**Source:** Alex Xu — System Design Interview, Second Edition

Tags: #SystemDesign #DistributedSystems #KeyValueStore #ConsistentHashing #Replication #Quorum #CAPTheorem #EventualConsistency #VectorClocks

> [!abstract] Overview  
> A distributed key-value store is designed to store and retrieve data across multiple servers while providing **scalability, availability, fault tolerance, and configurable consistency**.
> 
> Examples: Amazon DynamoDB, Redis, Riak.

## 1. Key-Value Store Basics

A key-value store stores data as a pair:

``` json
Key: user:1001
Value: {"name": "John", "age": 25}
```

Two primary operations:

- `put(key, value)` — Insert or update data.
    
- `get(key)` — Retrieve data.


A single-server key-value store can use a hash table, but is limited by the capacity and availability of one machine.

A distributed key-value store requires several additional mechanisms:

- **Consistent Hashing** — Distribute data.
    
- **Replication** — Prevent data loss and improve availability.
    
- **Quorum** — Configure read and write acknowledgment requirements.
    
- **Versioning** — Manage concurrent updates.
    
- **Failure Handling** — Recover from unavailable nodes.

---

## 2. CAP Theorem
![[Pasted image 20261011201228.png]]
CAP describes three properties:

|Property|Meaning|
|---|---|
|Consistency|Reads return the latest completed write, or an error|
|Availability|Every request to a non-failing node receives a response|
|Partition Tolerance|The system continues operating despite communication failures between nodes|

### CP vs AP

```mermaid
flowchart TD
    A["Network Partition Occurs"] --> B{"System Priority?"}
    B --> C["Consistency (CP)"]
    B --> D["Availability (AP)"]
    C --> E["Reject or delay requests that cannot be safely served"]
    D --> F["Continue responding, potentially with stale data"]
```

**CP — Consistency + Partition Tolerance**

- Prioritizes consistent results.
    
- May reject requests during a network partition.
    
- Sacrifices some availability.

**AP — Availability + Partition Tolerance**

- Prioritizes responding to requests.
    
- Replicas may temporarily disagree.
    
- Typically uses eventual consistency.

> [!important] Key Takeaway  
> During a network partition, a distributed system may need to sacrifice either consistency or availability.
> 
> CAP does not mean a system must always choose exactly two out of three properties.

---

## 3. Data Partitioning — Consistent Hashing

### Problem

A single server cannot store unlimited data. We need a way to distribute keys across multiple servers while minimizing data movement during scaling.

### Solution

Use **Consistent Hashing**.

![[Pasted image 20261011200714.png]]

1. Hash servers onto a logical ring.
    
2. Hash each data key onto the same ring.
    
3. Assign the key to the first server clockwise.
    
4. When servers join or leave, only some keys need to move.

``` mermaid
flowchart LR
    K["Hash Key"] --> H["Locate Position on Hash Ring"]
    H --> N["Find First Node Clockwise"]
    N --> S["Store / Retrieve Data"]
```

### Virtual Nodes

Each physical server can have multiple positions on the hash ring.

**Benefits:**

- More balanced data distribution.
    
- Reduced data movement when scaling.
    
- Better support for different server capacities.

**Limitation:** Consistent hashing does not automatically solve hotspot keys.

Related: [[Chapter 5 — Design Consistent Hashing]]

---

## 4. Data Replication

### Problem

If a node fails and it is the only node holding a key, the data becomes unavailable.

### Solution

Store multiple copies of each key across different nodes.

``` mermaid
flowchart TD
    K["Key: user:1001"] --> A["Node A — Replica 1"]
    K --> B["Node B — Replica 2"]
    K --> C["Node C — Replica 3"]
```

Here, the replication factor is **N = 3**.

**Benefits:**

- Improves fault tolerance.
    
- Improves read availability.
    
- Helps protect against server failures.

**Trade-offs:**

- Increased storage usage.
    
- Higher write overhead.
    
- Replicas may temporarily have different versions.

---

## 5. Quorum Consensus — N, W, R

Quorum determines the minimum number of replicas required to acknowledge a read or write operation.

| Parameter | Definition                    |
| --------- | ----------------------------- |
| N         | Number of replicas            |
| W         | Minimum write acknowledgments |
| R         | Minimum read responses        |

### Example: N = 3, W = 2, R = 2

A client updates a value from V1 to V2.

``` mermaid
flowchart TD
    Client["Client: Write V2"] --> A["Node A: V2 ✓"]
    Client --> B["Node B: V2 ✓"]
    Client -.-> C["Node C: V1 (Not updated yet)"]
    A --> Q["W = 2: Write Successful"]
    B --> Q
```

A subsequent read must receive responses from two nodes.

Possible combinations:

|Read Nodes|Returned Values|Includes V2?|
|---|---|---|
|A + B|V2, V2|Yes|
|A + C|V2, V1|Yes|
|B + C|V2, V1|Yes|

### Why W + R > N?

Formula:
[  W + R > N  ]

Example:
[  2 + 2 > 3]

**Every read quorum must overlap with every successful write quorum.**

Even if one replica is outdated, the read will include at least one replica that acknowledged the write.

### What if W + R ≤ N?

Example: `N = 3, W = 1, R = 2`

``` mermaid
flowchart TD
    W["Successful Write: V2"] --> A["Node A: V2"]
    R["Read Request"] --> B["Node B: V1"]
    R --> C["Node C: V1"]
    B --> Old["Read Returns V1 (Stale)"]
    C --> Old
```

The read completely misses Node A, which has the updated value.

Therefore, stale data can be returned.

### Common Configurations

|Configuration|Characteristic|
|---|---|
|W = 1, R = N|Low write acknowledgment latency, expensive reads|
|W = N, R = 1|Expensive writes, low read quorum latency|
|W = 2, R = 2, N = 3|Balanced quorum requirements|
|W = 1, R = 1, N = 3|Fast operations, weaker guarantees|

> [!important] Key Takeaway
> 
> - **W + R > N:** Guarantees read/write quorum intersection.
>     
> - **W + R ≤ N:** Read and write quorums may not overlap.
>     
> - Quorum intersection helps achieve strong consistency but does not guarantee it alone. Correct handling of concurrent writes, versions, and replica membership is also required.
>     

---

## 6. Consistency Models

|Model|Explanation|
|---|---|
|Strong Consistency|Reads observe the latest completed write|
|Weak Consistency|Reads are not guaranteed to observe the latest write|
|Eventual Consistency|Replicas eventually converge if updates stop and synchronization succeeds|

### Eventual Consistency Example

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Node A
    participant B as Node B

    C->>A: Update V1 to V2
    A-->>C: Write acknowledged
    Note over B: Still stores V1
    A-->>B: Replicate V2
    Note over A,B: Both eventually store V2
```

**Trade-off:** Eventual consistency can improve availability and reduce coordination overhead, but clients may temporarily read stale data.

---

## 7. Inconsistency Resolution — Vector Clocks

### Problem

Multiple replicas may accept updates to the same key concurrently.

Example:

- Node B updates a profile picture to Picture B.
    
- Node C independently updates it to Picture C.
    
- Both updates originate from the same previous version.

Which one is the latest?

### Solution: Vector Clocks

Vector clocks maintain version counters for participating nodes and help determine whether one update happened after another or whether they are concurrent.

Example:

```
Original Version:
V1 = [A:1]

Update on A:
V2 = [A:2]

Concurrent Updates:
V3 = [A:2, B:1]
V4 = [A:2, C:1]
```

``` mermaid
flowchart TD
    A["V1: A=1"] --> B["V2: A=2"]
    B --> C["V3: A=2, B=1"]
    B --> D["V4: A=2, C=1"]
    C --> E["Concurrent Versions Detected"]
    D --> E
    E --> F["Conflict Resolution Required"]
```

V3 and V4 are concurrent because neither version causally follows the other.

### Conflict Resolution Strategies

- Application-specific merge logic.
    
- Client-side reconciliation.
    
- Last-write-wins using timestamps, where appropriate.

> [!important] Key Takeaway  
> Vector clocks **detect concurrent updates**, but do not automatically resolve conflicts.
> 
> Physical timestamps are easier to understand but may be unreliable due to clock skew.

---

## 8. Failure Detection — Gossip Protocol

### Problem

In a decentralized system, how do nodes determine whether another node has failed?

### Solution: Gossip Protocol

Nodes periodically exchange health information and heartbeat counters.

``` mermaid
flowchart LR
    A["Node A"] <--> B["Node B"]
    B <--> C["Node C"]
    C <--> D["Node D"]
    D <--> A
```

### How It Works

1. Each node maintains information about other nodes.
    
2. Nodes periodically communicate with selected peers.
    
3. Health information spreads throughout the cluster.
    
4. Nodes that stop updating their heartbeats may be suspected of failure.

**Benefits:**

- No dedicated central monitoring server required.
    
- Decentralized and scalable.
    
- Helps detect unavailable nodes.

**Limitation:** Network delays can cause false suspicions.

---

## 9. Temporary Failures — Sloppy Quorum & Hinted Handoff

### Sloppy Quorum

When a preferred replica becomes unavailable, the system can temporarily store data on another healthy node.

Example:

- Preferred replicas: A, B, C.
    
- Node B becomes unavailable.
    
- Node D temporarily accepts B's writes.

### Hinted Handoff

Once Node B recovers, Node D transfers the temporarily stored updates to B.

```mermaid
flowchart TD
    A["Write Request"] --> B{"Node B Available?"}
    B -->|Yes| C["Write to Node B"]
    B -->|No| D["Temporarily Write to Node D"]
    D --> E["Node B Recovers"]
    E --> F["Node D Transfers Pending Updates to B"]
```

### Key Difference

| Technique      | Purpose                                                  |
| -------------- | -------------------------------------------------------- |
| Sloppy Quorum  | Maintain availability using substitute replicas          |
| Hinted Handoff | Deliver temporarily stored updates to recovered replicas |

**Trade-off:** Sloppy quorum can weaken consistency guarantees because the substitute nodes may differ from the intended replica set.

---

## 10. Permanent Failure Recovery — Merkle Trees

### Problem

A node might be offline for a long period and miss numerous updates.

Comparing every key across replicas would be expensive.

### Solution: Merkle Tree

A Merkle tree organizes hashes hierarchically.

``` mermaid
flowchart TD
    Root["Root Hash"] --> A["Hash A"]
    Root --> B["Hash B"]
    A --> H1["Data Hash 1"]
    A --> H2["Data Hash 2"]
    B --> H3["Data Hash 3"]
    B --> H4["Data Hash 4"]
```

### How It Works

1. Each replica creates a Merkle tree for its data.
    
2. Compare root hashes across replicas.
    
3. If hashes differ, compare child hashes.
    
4. Continue until the inconsistent data ranges are identified.
    
5. Synchronize the affected data.

**Benefits:**

- Avoids comparing every key individually.
    
- Efficiently identifies data differences.
    
- Supports anti-entropy repair between replicas.

> [!important] Key Takeaway  
> Merkle trees identify inconsistencies. A separate repair process synchronizes the data.

---

## 11. Write Path

A distributed key-value store can use a storage engine based on commit logs, memtables, and SSTables.

``` mermaid
flowchart TD
    A["Client Write"] --> B["Append to Commit Log"]
    B --> C["Update Memtable (Memory)"]
    C --> D{"Memtable Full?"}
    D -->|No| E["Continue Processing Writes"]
    D -->|Yes| F["Flush to Disk as SSTable"]
```

### Components

| Component  | Purpose                               |
| ---------- | ------------------------------------- |
| Commit Log | Durability and recovery after crashes |
| Memtable   | In-memory structure for recent writes |
| SSTable    | Persistent sorted data stored on disk |

**Key Concept:** Writes can be efficiently buffered in memory and subsequently flushed to disk.

Background compaction helps merge SSTables and remove obsolete data when safe.

---

## 12. Read Path

The read path attempts to locate a key efficiently while minimizing disk I/O.

``` mermaid
flowchart TD
    A["Client Read"] --> B{"Key in Memtable?"}
    B -->|Yes| C["Return Value"]
    B -->|No| D["Check Bloom Filters"]
    D --> E{"Key Possibly Present?"}
    E -->|No| F["Skip Irrelevant SSTable"]
    E -->|Yes| G["Search Candidate SSTable"]
    G --> H["Return Value if Found"]
```

### Bloom Filters

A Bloom filter is a probabilistic data structure used to determine whether a key might exist.

Two possible outcomes:

- **Definitely not present** — No need to search that SSTable.
    
- **Possibly present** — Further lookup required.

Bloom filters can produce false positives, but not false negatives when correctly implemented.

**Benefit:** Reduces unnecessary disk reads.

---


## 13. Example using Casandra (NoSQL database)

### Write Path 
![[Pasted image 20261011202333.png]]

1. The write request is persisted on a commit log file. 
2. Data is saved in the memory cache. 
3. When the memory cache is full or reaches a predefined threshold, data is flushed to SSTable  on disk. Note: A sorted-string table (SSTable) is a sorted list of pairs.

### Read Path 
After a read request is directed to a specific node, it first checks if data is in the memory cache. If so, the data is returned to the client as shown below: 

![[Pasted image 20261011202444.png]]

If the data is not in memory, it will be retrieved from the disk instead. 

We need an efficient way to find out which SSTable contains the key. 

Bloom filter [[#Bloom Filters]] is commonly used to solve this problem. The read path is shown below when data is not in memory

![[Pasted image 20261011202702.png]]

1. The system first checks if data is in memory. If not, go to step 2. 
2. If data is not in memory, the system checks the bloom filter. 
3. The bloom filter is used to figure out which SSTables might contain the key. 
4. SSTables return the result of the data set. 
5. The result of the data set is returned to the client

## 14. Quick Revision Table

| Problem                             | Solution           |
| ----------------------------------- | ------------------ |
| Data exceeds server capacity        | Consistent Hashing |
| Uneven partition distribution       | Virtual Nodes      |
| Server failure                      | Replication        |
| Read/write consistency requirements | Quorum (N, W, R)   |
| Concurrent write conflicts          | Vector Clocks      |
| Detecting node failures             | Gossip Protocol    |
| Temporary replica failure           | Sloppy Quorum      |
| Delivering missed updates           | Hinted Handoff     |
| Detecting replica differences       | Merkle Trees       |
| Recovering writes after crashes     | Commit Log         |
| Efficient in-memory writes          | Memtable           |
| Persistent sorted storage           | SSTables           |
| Avoiding unnecessary disk reads     | Bloom Filters      |

---

## 14. Key Takeaways

1. **Consistent Hashing** distributes data across nodes while minimizing redistribution during scaling.
    
2. **Replication** improves availability and fault tolerance.
    
3. **CAP** describes trade-offs during network partitions.
    
4. **Quorum (W + R > N)** guarantees read/write quorum intersection.
    
5. **Vector Clocks** help detect concurrent updates and conflicts.
    
6. **Gossip Protocol** enables decentralized failure detection.
    
7. **Sloppy Quorum + Hinted Handoff** help handle temporary node failures.
    
8. **Merkle Trees** efficiently identify inconsistent replicas.
    
9. **Commit Logs, Memtables, and SSTables** provide durable, efficient storage mechanisms.
    
10. **Bloom Filters** reduce unnecessary disk I/O.

### System Design Interview Reminder

For each design choice, explain:

**What problem are we solving? → How does the solution work? → What trade-off are we accepting?**

That reasoning is more important than memorizing the individual technologies.