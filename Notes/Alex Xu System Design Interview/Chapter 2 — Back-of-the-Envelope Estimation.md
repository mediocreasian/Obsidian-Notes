# Chapter 2 — Back-of-the-Envelope Estimation

**Source:** Alex Xu — System Design Interview, Second Edition

**Tags:** #SystemDesign #CapacityPlanning #Performance #Scalability

## 1. What is Back-of-the-Envelope Estimation?

Back-of-the-envelope estimation is a method of performing approximate calculations to determine whether a proposed system architecture can support its expected workload.

In system design interviews, it helps estimate:

- Queries per second (QPS).
- Peak request throughput.
- Data storage requirements.
- Memory requirements.
- Cache capacity.
- Infrastructure requirements.

**Core Objective:** Determine whether a system design is realistic before implementing it.

---
## 2. Power of Two

Understanding powers of two helps estimate data storage and memory capacity.

A byte consists of 8 bits.

The book uses approximate values for common storage units.

| Power | Approximate Value | Unit |
| ----- | ----------------- | ---- |
| 2^10  | 1 Thousand        | KB   |
| 2^20  | 1 Million         | MB   |
| 2^30  | 1 Billion         | GB   |
| 2^40  | 1 Trillion        | TB   |
| 2^50  | 1 Quadrillion     | PB   |
### Example: Estimate Storage Requirements

Suppose an application stores 10 million user profiles.

Assume each profile requires 1 KB.

Storage required:

`10,000,000 × 1 KB ≈ 10 GB`

This is a simplified estimate excluding indexing, metadata, replication, and database overhead.

**Key Takeaway:** Powers of two help engineers quickly approximate memory and storage requirements.

---
## 3. Latency Numbers Every Programmer Should Know

Different computer operations have significantly different execution times.

Understanding these differences helps identify performance bottlenecks.

### Important Observations

1. **Memory is fast, but disk access is comparatively slow.**
2. Avoid unnecessary disk seeks.
3. Simple compression algorithms are relatively fast.
4. Compressing data before transmitting it over the internet can improve performance when compression savings justify the processing overhead.
5. Communication across distant data centers introduces network latency.

### Common Time Units

- Nanosecond (ns): `10^-9 seconds`
- Microsecond (µs): `10^-6 seconds`
- Millisecond (ms): `10^-3 seconds`

### Practical Applications

**Caching**

Frequently accessed data can be stored in memory to avoid repeated database reads.

**Database Optimization**

Indexes help reduce unnecessary disk reads and full-table scans.

**Network Optimization**

Reducing unnecessary network requests can improve application response time.

**Geographical Distribution**

Deploying services closer to users can reduce round-trip network latency.

**Key Takeaway:** Performance optimization requires understanding which operations are expensive and reducing them where possible.

---
## 4. Availability Numbers

Availability measures the percentage of time a system remains operational.

High availability is commonly expressed as a percentage.

### Service Level Agreement (SLA)

An SLA defines the expected service availability agreed upon between a provider and its customers.

### Availability Comparison

|Availability|Downtime Per Day|Downtime Per Year|
|---|---|---|
|99%|14.4 minutes|3.65 days|
|99.9%|1.44 minutes|8.77 hours|
|99.99%|8.64 seconds|52.6 minutes|
|99.999%|864 milliseconds|5.26 minutes|
|99.9999%|86.4 milliseconds|31.56 seconds|
### Why does availability matter?

A system designed for 99.9% availability can tolerate more downtime than one targeting 99.99%.

Higher availability targets generally require stronger redundancy, monitoring, failover, and recovery capabilities.

**Key Takeaway:** Availability requirements influence infrastructure complexity and architecture decisions.

---
## 5. Example — Estimating Twitter QPS and Storage

Alex Xu provides a hypothetical example of estimating Twitter's system capacity.

These numbers are assumptions for the exercise, not actual Twitter production figures.

### Assumptions

- 300 million Monthly Active Users (MAU).
- 50% use Twitter daily.
- Each active user posts 2 tweets per day.
- 10% of tweets contain media.
- Data must be stored for 5 years.
### 5.1 Daily Active Users (DAU)

DAU = MAU × Daily Active Percentage

`300 million × 50% = 150 million DAU`

### 5.2 Queries Per Second (QPS)

Tweets per day:

`150 million × 2 = 300 million tweets/day`

Average tweet creation QPS:

`300 million ÷ 86,400 ≈ 3,500 QPS`

### 5.3 Peak QPS

Assume peak traffic is twice the average:

`3,500 × 2 = 7,000 QPS`

The system should be designed to support approximately 7,000 peak tweet-creation requests per second under this assumption.

### 5.4 Storage Estimation

Assume:

- 10% of tweets contain media.
- Each media file is approximately 1 MB.

Daily media uploads:

`300 million × 10% = 30 million files`

Daily media storage:

`30 million × 1 MB = 30 TB/day`

Five-year storage:

`30 TB × 365 × 5 ≈ 55 PB`

This estimate excludes additional storage overhead such as replication, indexing, and backups.

**Key Takeaway:** 
Simple calculations can help estimate whether the proposed storage and infrastructure architecture is sufficient.

---
## 6. Tips for Back-of-the-Envelope Estimation

**1. Round and Approximate**

Avoid unnecessary precision during interviews.

Example:

Instead of calculating `99,987 ÷ 9.1`, approximate it as `100,000 ÷ 10`.

**2. Write Down Assumptions**

Explicit assumptions allow the interviewer to understand how estimates were calculated.

**3. Always Include Units**

Specify whether a result represents:

- Requests/second.
- KB, MB, GB, or TB.
- Number of servers.
- Milliseconds.

**4. Focus on the Calculation Process**

Interviewers are often more interested in the reasoning and assumptions than exact numerical precision.

---
## Chapter 2 — Key Takeaways

1. Back-of-the-envelope estimation helps validate system capacity.

2. Powers of two are useful for estimating storage and memory.

3. Understanding latency differences helps identify performance bottlenecks.

4. Availability targets directly influence architecture decisions.

5. QPS estimates help determine traffic requirements.
   
6. Storage estimates help anticipate infrastructure growth.

7. Clearly state assumptions, approximate when appropriate, and include units.

