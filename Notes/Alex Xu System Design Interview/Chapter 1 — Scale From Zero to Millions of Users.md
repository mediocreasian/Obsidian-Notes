# Chapter 1 — Scale From Zero to Millions of Users

**Source:** Alex Xu — System Design Interview, Second Edition

Tags: #SystemDesign #DistributedSystems #KeyValueStore #ConsistentHashing #Replication #Quorum #CAPTheorem #EventualConsistency #VectorClocks

## 1. Introduction

Building a system that supports millions of users requires gradually improving its architecture as traffic increases.

A system may initially run on a single server, but as the number of users grows, different components must be separated and scaled independently.

**Core objectives:**
- Improve scalability as traffic increases.
- Eliminate single points of failure.
- Improve availability and reliability.
- Reduce latency through caching and CDN.
- Distribute workloads across multiple servers.

---
## 2. Single Server Setup

Initially, a small application can run entirely on one server.

This server may handle:

- Web application.
- Business logic.
- Database.
- Cache.
### How it works
1. The user enters a domain name such as `api.mysite.com`.
2. DNS resolves the domain name into an IP address.
3. The browser or mobile application sends an HTTP request to the server.
4. The server processes the request and returns HTML or JSON.
### Limitations

- Limited CPU, RAM, and disk capacity.
- Application and database compete for the same resources.
- Server failure causes the entire application to become unavailable.
- Difficult to scale individual components independently.

**Solution:** Separate the web tier and database tier, then scale them according to their workloads.

---
## 3. Vertical Scaling vs Horizontal Scaling

There are two primary approaches to scaling a system.

### 3.1 Vertical Scaling (Scale Up)
Increase the resources available to an existing server.

Examples:

- Increase CPU from 2 vCPU to 8 vCPU.
- Increase RAM from 4 GB to 32 GB.
- Increase disk capacity or improve disk performance.

**Advantages:**

- Simple to implement.
- Requires fewer architectural changes.
- Suitable for smaller applications.

**Disadvantages:**
- Hardware resources have physical limits.
- More powerful servers can be expensive.
- Does not automatically provide redundancy or high availability.

### 3.2 Horizontal Scaling (Scale Out)

Increase capacity by adding additional servers.

**Example:**

Instead of running one application instance with 8 vCPU, deploy multiple application instances with 2 vCPU each.

**Advantages:**

- Supports increasing traffic by adding servers.
- Improves availability through redundancy.
- Allows workloads to be distributed.
- Suitable for large-scale applications.

**Disadvantages:**

- Introduces distributed system complexity.
- Requires load balancing.
- May require shared storage and distributed state management.

**Key Difference:**

Vertical Scaling = Increase the resources of one server.

Horizontal Scaling = Increase the number of servers.

---
## 4. Load Balancers

A Load Balancer distributes incoming requests across multiple application servers.

### How it works

1. A user sends an HTTP request.
2. DNS resolves the application's domain to the load balancer.
3. The load balancer selects an application server.
4. The selected server processes the request.
5. The response is returned to the user.

### Advantages

- **High Availability:** If one server fails, traffic can be redirected to healthy servers.
- **Scalability:** Additional application servers can be added as traffic increases.
- **Load Distribution:** Prevents individual servers from handling all incoming requests.

**Example:**

Two Spring Boot instances are deployed behind an AWS Application Load Balancer.

If Instance A becomes unhealthy, the load balancer routes incoming requests to Instance B.

**Important:** A load balancer improves availability only when sufficient healthy backend capacity remains. The load balancer itself must also be highly available.

---
## 5. Database Replication

Database replication maintains copies of database data across multiple servers.

Alex Xu introduces a primary-replica architecture using the terms Master and Slave.

### 5.1 Master Database

The Master handles data modification operations:

- INSERT.
- UPDATE.
- DELETE.

### 5.2 Slave Database

A Slave maintains a copy of the Master's data and handles read operations.

### How it works

1. Application sends write requests to the Master database.
2. The Master performs the update.
3. Changes are replicated to Slave databases.
4. Application read requests can be routed to Slaves.

### Advantages

- **Performance:** Read operations can be distributed across replicas.
- **Availability:** Healthy replicas can continue serving reads when another replica fails.
- **Reliability:** Multiple copies reduce the risk of complete data loss.

### Considerations

- Replication may be asynchronous.
- A Slave might temporarily contain outdated data due to replication lag.
- If the Master fails, a Slave may need to be promoted.
- Failover may require recovering missing data.

**Key Takeaway:** Database replication improves read scalability and availability, but introduces consistency and failover challenges.

---
## 6. Caching

A cache temporarily stores frequently accessed or expensive-to-retrieve data so subsequent requests can be served faster.

### Why use caching?

- Reduce repeated database queries.
- Improve response times.
- Reduce database workload.
- Allow the cache tier to scale independently.

### How it works

1. Application receives a request.
2. Application checks whether the data exists in cache.
3. **Cache Hit:** Return the cached data.
4. **Cache Miss:** Retrieve the data from the database.
5. Store the retrieved data in cache.
6. Return the response.

This describes a common application-managed cache-aside flow. The book also discusses a read-through caching approach.

### 6.1 Considerations for Using Cache

**1. When to cache data**

Caching is suitable when data is read frequently but updated infrequently.

**2. Expiration Policy (TTL)**

TTL determines how long a cached item remains valid.

- Short TTL: More frequent database retrievals.
- Long TTL: Higher risk of serving stale data.

An expiration policy is generally recommended. However, not every cache entry must have a TTL if the application has another reliable invalidation strategy.

**3. Cache Consistency**

Cached data and database data may become inconsistent because their updates are not necessarily performed in the same transaction.

Applications must determine how cached data is updated or invalidated when the database changes.

**4. Single Point of Failure (SPOF)**

Using only one cache server can introduce a single point of failure if the application cannot operate without it.

Possible mitigations include:
- Multiple cache servers.
- Cache replication.
- Failover mechanisms.
- Database fallback when appropriate.

**5. Cache Eviction Policy**

When a cache reaches its memory limit, existing entries may need to be removed.

Common eviction policies:

|Policy|Description|
|---|---|
|LRU (Least Recently Used)|Removes entries not accessed for the longest time|
|LFU (Least Frequently Used)|Removes entries accessed least frequently|
|FIFO (First In First Out)|Removes the oldest inserted entries first|

**Key Takeaway:** Caching reduces database workload but requires careful management of expiration, consistency, eviction, and failures.

---
## 7. Content Delivery Network (CDN)

A CDN is a geographically distributed network of servers that delivers content closer to users.
### What should be stored on CDN?

Common examples:
- Images.
- Videos.
- JavaScript.
- CSS.
- Other static assets.

CDNs can also cache eligible HTML or dynamic responses depending on their configuration.

### How it works
1. User requests an image.
2. Request reaches a CDN edge server.
3. If the image exists in cache, return it immediately.
4. Otherwise, the CDN retrieves the image from the origin server.
5. CDN caches the image and returns it.

### Advantages
- Reduced latency for geographically distributed users.
- Reduced bandwidth consumption at the origin server.
- Reduced load on application servers.
- Better delivery performance for static assets.

### Considerations

**1. Cost:** CDN providers may charge for data transfers.

**2. Expiration:** Long TTLs may result in users seeing outdated content.

**3. CDN Failure:** Applications should consider fallback mechanisms.

**4. Cache Invalidation:** Cached assets may need to be invalidated when updated.

An alternative is asset versioning.

Example:

`image.png?v=1`

After updating the image:

`image.png?v=2`

The updated URL allows the CDN to retrieve the new version without relying solely on the previous object's TTL.

**Difference between Cache and CDN:**

Application caches commonly store frequently accessed data or computed results.

CDNs primarily optimize content delivery to geographically distributed users.

---
## 8. Stateful vs Stateless Architecture

### 8.1 Stateful Architecture
A stateful server remembers client-specific information between requests.

**Example:**
User A logs into Server 1, and Server 1 stores the user's session data locally.

If User A subsequently accesses Server 2, Server 2 may not recognize the session because the required state is stored on Server 1.

![[Pasted image 20261005205440.png]]

### Sticky Sessions

A load balancer can route requests from the same user to the same server.

**Disadvantages:**

- Adds operational complexity.
- Makes server replacement and scaling harder.
- Server failure may cause session loss.

### 8.2 Stateless Architecture

A stateless server does not depend on locally retained client-session data between requests.

Instead, session information can be stored in a shared data store.

**Example:**

- Server 1 and Server 2 handle requests from the same user.
- Session data is stored in Redis or a shared database.
- Either server can retrieve the necessary session information.

![[Pasted image 20261005210045.png]]

### Advantages

- Easier horizontal scaling.
- More flexible load balancing.
- Easier replacement of failed instances.
- Better support for autoscaling.

**Key Takeaway:** Keeping the web tier stateless simplifies horizontal scaling because any healthy application server can handle incoming requests.

---

## 9. Multiple Data Centers

As an application grows geographically, it may be necessary to deploy infrastructure across multiple data centers.

**Example:**

- Data Center 1: US-East.
- Data Center 2: US-West.

Or separate facilities such as DCW and KC.

### GeoDNS

GeoDNS resolves domain names to IP addresses based on a user's geographical location or configured routing rules.

This allows users to be directed to a suitable data center.

### Advantages

- Improves availability during regional failures.
- Reduces latency by serving users from nearby locations.
- Supports geographical traffic distribution.

### Challenges

**1. Traffic Redirection**

When one data center becomes unavailable, requests should be redirected to a healthy data center.

**2. Data Synchronization**

Data must be replicated or otherwise made available across data centers.

Example:

If Data Center 1 fails, can users accessing Data Center 2 retrieve their previously stored information?

**3. Testing and Deployment**

Application versions and infrastructure configurations should remain consistent across data centers.

**Key Takeaway:** Multi-data-center systems improve availability but introduce additional complexity in routing, synchronization, deployment, and disaster recovery.

---
## 10. Message Queues

Message queues enable asynchronous communication between components.

They help decouple services so each component can be scaled independently.

### How it works

1. A Producer sends a message to a queue.
2. The queue stores the message until it is consumed.
3. A Consumer retrieves the message.
4. The Consumer performs the required processing.

### Example: Image Processing

A user uploads an image.

Instead of processing the image within the HTTP request:

1. The application uploads the image.
2. A processing task is published to a message queue.
3. An image-processing worker consumes the task.
4. The worker performs resizing or compression.

### Advantages

- Decouples application components.
- Supports asynchronous processing.
- Buffers work during traffic spikes.
- Producers and consumers can scale independently.
- Durable messaging systems can retain queued work while consumers are unavailable.

**Key Takeaway:** Message queues help distributed systems handle workloads asynchronously without requiring every component to be available at the same time.

---
## 11. Logging, Metrics, and Automation

### 11.1 Logging

Logs record events occurring within an application.

Common uses:

- Troubleshooting application errors.
- Investigating root causes.
- Tracking request processing.
- Analyzing interactions between services.

Centralized logging is useful when applications run across multiple servers.

### 11.2 Metrics

Metrics measure application health, infrastructure utilization, and business performance.

Examples:

**Infrastructure Metrics**

- CPU utilization.
- Memory usage.
- Disk I/O.

**Application Metrics**

- Request throughput.
- Response latency.
- Error rates.

**Business Metrics**

- Daily active users.
- Retention.
- Revenue.

### 11.3 Automation

Automation reduces repetitive manual tasks and improves engineering productivity.

Examples:

- Continuous Integration (CI).
- Automated testing.
- Deployment automation.
- Infrastructure provisioning.

---
## 12. Database Scaling

As an application grows, a single database may no longer support its data volume or traffic.

Two primary approaches are vertical scaling and horizontal scaling.

### 12.1 Vertical Scaling

Increase the CPU, RAM, or storage resources of an existing database server.

**Limitation:** Hardware capacity and cost eventually become constraints.

### 12.2 Horizontal Scaling — Sharding

Sharding divides a database into smaller partitions distributed across multiple servers.

Each shard generally:

- Uses the same schema.
- Stores a different subset of the data.
- Handles queries for its assigned data.

**Example:**

Users are distributed across four database shards using:

`shardIndex = userId % 4`

![[Pasted image 20261005211328.png]]

### Sharding Key

A sharding key determines where data is stored.

Example:

`user_id`

Choosing an appropriate sharding key helps distribute data more evenly and enables efficient routing of queries.

### Challenges of Sharding

**1. Resharding Data**

Resharding is required when:

- A shard becomes too large.
- A shard receives disproportionate data.
- Additional database servers are introduced.

Consistent hashing is one technique that reduces data movement during server changes.

**2. Celebrity Problem (Hotspot Problem)**

A particular shard may receive excessive traffic.

Example:

Several popular celebrity profiles are stored on the same shard.

That shard becomes overloaded while other shards remain underutilized.

Possible mitigations include dedicated shards or further partitioning.

**3. Joins and Denormalization**

Joining data across multiple database shards can be difficult and expensive.

One possible solution is denormalization, where related data is stored together to reduce cross-shard queries.

**Key Takeaway:** Sharding improves database scalability but introduces complexity in data distribution, query processing, and rebalancing.

---
## Chapter 1 — Key Takeaways

1. Start with a simple architecture and scale as requirements increase.
   
2. Vertical scaling improves a single server; horizontal scaling distributes workloads across servers.
   
3. Load balancers improve availability and distribute incoming requests.

4. Database replication improves read scalability and provides redundancy.
5. Caching reduces database load but requires consistency and expiration strategies.

6. CDNs improve static-content delivery for geographically distributed users.

7. Stateless application servers simplify horizontal scaling and failover.

8. Multiple data centers improve resilience but require data synchronization.

9. Message queues decouple services and enable asynchronous processing.

10. Logging, metrics, and automation are essential for operating large systems.

11. Database sharding helps support increasing data volume but introduces additional complexity.
