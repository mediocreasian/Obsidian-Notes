# Chapter 5 — Design Consistent Hashing

**Source:** Alex Xu — System Design Interview, Second Edition

**Tags:** #SystemDesign #ConsistentHashing #Sharding #DistributedSystems

## 1. What is Consistent Hashing?

Consistent hashing is a technique used to distribute keys or requests across servers while minimizing key redistribution when servers are added or removed.

It supports horizontal scaling of distributed storage systems.

**Core objective:**

- Distribute keys efficiently.
- Reduce remapping when server membership changes.
- Support a more balanced distribution of data.

## 2. The Rehashing Problem

A traditional hashing approach uses:
`serverIndex = hash(key) % N`

Where:
- `hash(key)` = Hash value of the key.
- `N` = Number of servers.

**Example:**
Four cache servers exist:

Server 0, Server 1, Server 2, Server 3.

For a key with hash value 17 :

`17 % 4 = 1`

The key is assigned to Server 1.

### What happens when a server is removed?
If the server count decreases from 4 to 3:

`17 % 3 = 2`

The same key now maps to Server 2.

Changing the number of servers can cause many keys to map to different locations.

**Problem:** Large-scale key redistribution leads to cache misses and unnecessary data movement.

***Consistent hashing addresses this problem.***

---
## 3. How Consistent Hashing Works

### 3.1 Hash Space
Alex Xu uses SHA-1 as an illustrative hash function.

SHA-1 produces a 160-bit hash value, representing a space from:

`0` to `2^160 - 1`

### 3.2 Hash Ring
The hash space is represented as a circular ring by connecting its two endpoints.

Both servers and cache keys are hashed onto the same ring.

### 3.3 Server Placement
Each server is assigned a position on the hash ring using its identifier, such as its name or IP address.

### 3.4 Key Placement
Each key is hashed to a position on the ring.

To determine where a key belongs:

1. Calculate the key's hash.
2. Locate its position on the ring.
3. Move clockwise from that position.
4. Select the first server encountered.

That server is responsible for the key.

**Important:** Unlike modulo hashing, key placement does not depend directly on `hash(key) % numberOfServers`.

---
## 4. Adding a New Server
![[Pasted image 20261009165152.png]]
Suppose a new server joins the hash ring.

Only keys in the hash interval that the new server takes ownership of need to be redistributed.

Keys belonging to unaffected intervals remain on their original servers.

**Benefit:** Reduced data migration and fewer unnecessary cache misses.

---
## 5. Removing an Existing Server

Suppose Server 1 goes offline.

The keys previously assigned to Server 1 are remapped to its next clockwise successor.

Other keys generally remain unaffected.

**Benefit:** The system can scale or recover from server removal without remapping nearly all keys.

---

## 6. Problems with Basic Consistent Hashing

**Alex Xu identifies two major issues.**

### 6.1 Uneven Partition Sizes

Each server owns a portion of the hash ring.

However, server positions may not be equally spaced.

One server could own a much larger partition than another.

This results in uneven data distribution.

### 6.2 Uneven Key Distribution

Even when using a uniform hash function, the actual placement of a finite number of keys can be uneven.

Some servers may receive significantly more keys than others.

**Solution:** Virtual Nodes.

---
## 7. Virtual Nodes
![[Pasted image 20261009165202.png]]

A virtual node represents a physical server at an additional position on the hash ring.
Instead of placing a physical server only once, we represent it multiple times.

**Example:**
Physical server A:
- A_0
- A_1
- A_2

Physical server B:
- B_0
- B_1
- B_2

All six virtual nodes are distributed around the ring.
Each physical server now owns multiple hash intervals.
### How key lookup works
1. Hash the key onto the ring.
2. Move clockwise.
3. Find the first virtual node.
4. Determine which physical server owns that virtual node.
5. Route the request to that physical server.
### Advantages
- Improves overall key distribution.
- Reduces variation in partition sizes.
- Makes it easier to rebalance workloads when nodes change.
### Disadvantage

More virtual nodes require additional metadata and management overhead.

**Important:** Virtual nodes are not necessarily separate physical servers or separate copies of the data.

They represent multiple hash-ring positions belonging to physical servers.

---
## 8. Finding Affected Keys During Rebalancing

### Adding a Server

When a new server is inserted into the hash ring:

1. Locate the new server's position.
2. Move anticlockwise to find the previous server.
3. The hash interval between the previous server and the new server is reassigned.
### Removing a Server

When a server is removed:

1. Identify its previously owned hash interval.
2. Reassign that interval to the next clockwise server.
3. Leave the unaffected intervals unchanged.

With virtual nodes, rebalancing can affect several smaller intervals associated with a physical server.

---
## 9. Consistent Hashing and the Celebrity Problem

The book describes a hotspot problem where multiple frequently accessed celebrity accounts are allocated to the same database shard.

**Example:**

- Katy Perry
- Justin Bieber
- Lady Gaga

All three accounts are assigned to the same shard, causing excessive read traffic.

Distributing keys more evenly through consistent hashing can reduce the chance of concentrating multiple heavily accessed accounts on the same shard.

### Important Distinction

**Consistent hashing does not automatically solve a single extremely hot key.**

For example, if one celebrity profile receives 100,000 requests per second, its key still maps to one responsible server in the basic design.

Possible additional techniques include:

- Dedicated shards for high-traffic celebrities.
- Further partitioning of overloaded shards.
- Replication and controlled read distribution for read-heavy data.

This distinction is important when evaluating hotspot mitigation.

---
## 10. Real-World Applications

The book mentions consistent hashing in systems such as:

- Amazon Dynamo.
- Apache Cassandra.
- Discord.
- Akamai CDN.
- Maglev network load balancer.

These systems use consistent hashing or related distribution techniques to support scalability and load management.

## Chapter 5 — Key Takeaways

1. Traditional modulo hashing can cause widespread remapping when the server count changes.

2. Consistent hashing minimizes the number of affected keys during server additions or removals.

3. Servers and keys are assigned positions on a hash ring.

4. A key belongs to the first server encountered clockwise.

5. Virtual nodes improve distribution and balance physical server ownership.

6. Only affected hash intervals need redistribution.

7. Consistent hashing can mitigate some hotspot scenarios, but it does not independently eliminate single-key hotspots.

---
# Connecting Chapters 4 and 5

| Topic             | Chapter 4                                   | Chapter 5                                |
| ----------------- | ------------------------------------------- | ---------------------------------------- |
| Main objective    | Control incoming request volume             | Distribute keys across servers           |
| Core problem      | Excessive traffic                           | Data placement and rehashing             |
| Main techniques   | Token Bucket, Sliding Window, Redis         | Hash Ring, Virtual Nodes                 |
| Scaling focus     | Distributed rate limiter                    | Distributed storage                      |
| Typical challenge | Race conditions and counter synchronization | Uneven partitions and key redistribution |

**Overall takeaway:**

Rate limiting protects a system from excessive requests.

Consistent hashing helps distribute data across servers while reducing disruption when the server pool changes.

Both are useful for building scalable distributed systems, but they solve different problems.