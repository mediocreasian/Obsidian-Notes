# Chapter 9: Design a Web Crawler

**Tags:** #SystemDesign #WebCrawler #URLFrontier #BFS #Deduplication #DistributedSystems

> [!abstract] Overview  
> A web crawler starts with a few URLs, downloads their pages, extracts links, and repeats.
> 
> The difficult part is deciding **what to download next, how to avoid overwhelming websites, and what to skip** when crawling at scale.

![[Pasted image 20261119230514.png]]

These notes follow the book's four interview steps. Examples and clarification callouts explain details that the book only briefly introduces.

## Step 1 — Understand the problem and establish scope

The chapter designs a crawler for **search engine indexing**. Collecting pages is its responsibility; building the search engine's ranking and query system is outside this design.

|Requirement|Scope in the chapter|
|---|---|
|Volume|1 billion pages per month|
|Content type|HTML|
|Changes|Discover new pages and revisit updated pages|
|Retention|Store crawled HTML for 5 years|
|Duplicate content|Ignore duplicates|

A good crawler should be scalable, robust, polite, and extensible.

- **Scalable:** distribute crawling across workers and servers.
- **Robust:** handle broken pages, slow servers, crashes, and traps.
- **Polite:** avoid sending too many requests to one website.
- **Extensible:** allow additional content types or processing modules later.

### Capacity estimates

|Item|Calculation|Approximate result|
|---|---|---|
|Average download rate|1 billion ÷ 30 ÷ 24 ÷ 3,600|400 pages/second|
|Peak download rate|Average × 2|800 pages/second|
|Average page size|Assumption|500 KB|
|Monthly content storage|1 billion × 500 KB|500 TB|
|Five-year content storage|500 TB × 12 × 5|30 PB|

> [!note] Estimates are assumptions  
> These are rough content-volume estimates using decimal storage units. They exclude replicas, indexes, metadata, and backups, and do not model compression or savings from deduplication.

## Step 2 — Propose the high-level design
![[Pasted image 20261119230622.png]]

First understand the basic loop:

```mermaid
flowchart TD
    A["Pending URLs"] --> B["Download HTML"]
    B --> C["Parse and validate"]
    C --> D{"Content already seen?"}
    D -->|Yes| E["Skip duplicate"]
    D -->|No| F["Store content and extract links"]
    F --> G["Filter URLs and remove known URLs"]
    G --> A
```

### 1. Seed URLs — starting addresses

Seed URLs are the initial addresses supplied to the crawler. For a university website, a useful seed could be its homepage:

```
https://university.example
```

The homepage may link to courses, admissions, and research pages. Those pages lead to more pages.

For a broader crawl, choose seeds across regions or topics to improve coverage.

### 2. URL Frontier — URLs waiting to be downloaded

The Frontier holds pending URLs. Initially, think of it as a queue:

```
https://university.example
https://university.example/courses
https://university.example/admissions
```

> [!important] Address versus content  
> The Frontier stores work to perform: **URLs**. The HTML Downloader fetches the actual **page content**.

At scale, the Frontier also schedules URLs based on priority, politeness, and freshness. Step 3 explains this.

### 3. HTML Downloader — fetch the page

The downloader takes a URL from the Frontier and makes an HTTP request. The website returns HTML, just as an API returns a response body.

Example response:

```
<html>
  <body>
    <h1>Welcome to our university</h1>
    <a href="/courses">Courses</a>
    <a href="/admissions">Admissions</a>
  </body>
</html>
```

Downloading and extracting links are separate responsibilities.

### 4. DNS Resolver — find the server

DNS resolves the URL's hostname, such as `university.example`, to an IP address so the downloader can connect to the server.

DNS finds the server address. The HTTP request retrieves the page.

### 5. Content Parser — interpret and validate the HTML

The parser reads the downloaded HTML and checks for malformed or unusable content.

The book separates parsing from downloading so that parsing work does not hold up the downloader. These are logical components; each box does not necessarily require its own independently deployed service.

### 6. Content Seen? — check for duplicate content

Different URLs can return identical content:

```
https://university.example/article
https://university.example/article?source=email
```

The book proposes comparing content hashes rather than comparing every document character by character.

**Conceptual lookup process:**

1. Download and parse a page.
2. Calculate a hash of its content.
3. Look up that hash in a collection of previously recorded content hashes.
4. If found, skip duplicate processing and storage.
5. Otherwise, record the hash, store the content, and extract links.

```
First page:  hash(content) = abc123 → not recorded → keep
Second page: hash(content) = abc123 → already recorded → skip
```

The hash values above are illustrative.

> [!question] How does it know whether the next page is a duplicate?  
> It compares the next page's hash with the **collection of recorded content hashes**, not just with the previous page's hash. The lookup structure could conceptually be a set or an indexed store of fingerprints.

> [!warning] Clarification: exact duplicates versus similar pages  
> Hashing the complete HTML detects exact duplicates, subject to the possibility of hash collisions. A changed timestamp or advertisement changes the input and therefore normally changes the hash.
> 
> Detecting near duplicates requires additional processing or similarity techniques. The chapter does not develop those details. In concurrent implementations, checking and recording a hash also needs coordination to avoid two workers accepting the same content simultaneously.

### 7. Content Storage — retain downloaded content

Store unique HTML for later use. The book keeps most content on disk because the full collection is too large for memory, with frequently accessed content potentially cached in memory.

Content storage and the hash lookup serve different purposes: one retains documents; the other helps identify duplicates.

### 8. URL Extractor — discover links

The extractor finds links in the HTML:

```
<a href="/courses">Courses</a>
```

It resolves relative links against the page's base URL to produce absolute addresses:

```
https://university.example/courses
```

These discovered URLs become candidates for future downloads.

### 9. URL Filter — remove unwanted addresses

Filter candidates based on the crawl's scope and rules. Examples include unsupported file types, blocked sites, and invalid or unwanted URLs.

For this HTML-only design, a link to an image or PDF may be excluded.

### 10. URL Seen? — avoid scheduling the same URL repeatedly

This component tracks URLs already discovered, queued, or processed. If multiple pages link to `/courses`, we should not keep adding that same address to the Frontier.

The book mentions hash tables and Bloom filters as possible tools.

> [!note] Bloom filter clarification  
> A Bloom filter is memory efficient, but a positive result means “possibly seen.” It can produce false positives. An exact lookup can confirm positives when skipping an unseen URL would be unacceptable.

### 11. URL Storage — retain URL records

The book's URL Storage holds visited URLs. More generally, the system needs URL tracking state to support the seen check and crawling progress.

|Component|Main question|When used|
|---|---|---|
|URL Seen?|Have we already discovered or scheduled this address?|Before enqueueing newly discovered URLs|
|Content Seen?|Have we processed this content before?|After downloading and parsing|

> [!important] Seen does not mean never revisit  
> URL deduplication prevents repeated scheduling during discovery. A separate recrawl policy deliberately schedules known URLs again when they are due for refresh.

### Follow one page through the whole system
![[Pasted image 20261119230703.png]]
1. Add the university homepage seed to the Frontier.
2. A downloader takes it from the Frontier.
3. Resolve the hostname through DNS and download the HTML.
4. Parse and validate the content.
5. Check its content hash against previously recorded hashes.
6. If unique, store the content and extract its links.
7. Filter unwanted links.
8. Check the remaining URLs against known URLs.
9. Record and enqueue new eligible URLs.
10. Repeat for the next scheduled URL.

## Step 3 — Design deep dive

### A. DFS versus BFS #GraphTraversal

The web is a directed graph:

- **Node:** a web page.
- **Edge:** a hyperlink from one page to another.

DFS follows one path deeply before returning to other paths. On the web, paths can be extremely deep or effectively endless.

BFS explores using a FIFO queue, giving broader exploration before following deeper links. The chapter uses it as a starting point, but a simple FIFO queue has two problems:

1. One page may contribute many links to the same host, leading parallel workers to flood that host.
2. FIFO order ignores differences in page importance.

The Frontier adds scheduling rules to address both. The resulting crawler is not strict textbook BFS because priority and host timing affect the order.

### B. URL Frontier #Scheduling

The Frontier answers three questions:

|Concern|Question|
|---|---|
|Priority|Which pages deserve attention sooner?|
|Politeness|Which host can we contact without sending requests too rapidly?|
|Freshness|Which previously downloaded pages should we revisit?|

#### Front queues — manage priority

![[Pasted image 20261119230836.png]]
The prioritizer assigns importance using signals such as page importance, traffic, and update frequency. URLs enter queues with different priorities.

A queue selector favors higher-priority queues. The book uses biased selection rather than requiring that lower-priority queues wait until all higher-priority work finishes.

#### Back queues — manage politeness

![[Pasted image 20261119230735.png|656]]

URLs are grouped by hostname. In the book's model:
- A queue router sends URLs to the appropriate host queue.
- A mapping table associates hosts with queues.
- Each host queue contains URLs belonging to that host.
- Workers download from selected queues, one page at a time per host, with delays between requests.

This lets the crawler work across multiple sites while controlling traffic to each individual site.

```mermaid
flowchart TD
    A["Discovered URLs"] --> B["Prioritizer"]
    B --> C["Front queues by priority"]
    C --> D["Select priority queue and route by host"]
    D --> E["Back queue: Host A"]
    D --> F["Back queue: Host B"]
    E --> G["Download when host delay permits"]
    F --> G
```


> [!tip] Remember the distinction  
> **Front queues:** What is important?
> 
> **Back queues:** Which host is ready to be contacted?

For example, ten important URLs from Host A do not justify ten simultaneous requests to Host A. They still pass through its politeness controls.

#### Freshness — revisit pages deliberately

Pages change after they have been downloaded. Recrawl them according to their update history and importance.

Frequently changing, important pages should generally be revisited more often than stable, less important pages.

#### Frontier storage — disk plus memory

Hundreds of millions of URLs are too many to rely entirely on memory. Disk-only queue operations can be slow.

The chapter combines durable disk storage with memory buffers for enqueue/dequeue operations, periodically writing buffered data to disk.

![[Pasted image 20261119230932.png|605]]

### C. HTML Downloader #HTTP #DNS
![[Pasted image 20261119231135.png|572]]
#### robots.txt

Before crawling a site, consult its `robots.txt` rules to determine which paths the crawler should avoid. Cache those rules and refresh them periodically.

> [!note] Clarification  
> `robots.txt` communicates crawler instructions. It is not an authentication or access-control mechanism.

#### Performance improvements

|Technique|Reason|
|---|---|
|Distributed crawling|Divide work among multiple servers and workers|
|DNS caching|Avoid repeated hostname lookups while respecting expiration|
|Geographic locality|Place crawling resources closer to target websites where practical|
|Timeouts|Stop slow or unresponsive sites from occupying workers indefinitely|

> [!warning] DNS wording in the book  
> The useful principle is that DNS latency can slow downloading and repeated lookups should be avoided. A DNS lookup does **not inherently block every other crawler thread**; that depends on the resolver implementation and how it is used.

### D. Robustness #FaultTolerance

|Technique|Problem addressed|
|---|---|
|Consistent hashing|Distribute crawl ownership and reduce remapping when servers change|
|Persist crawl state and data|Resume after a crash instead of restarting the entire crawl|
|Exception handling|Keep individual request or parsing failures from crashing the crawler|
|Data validation|Prevent malformed input from disrupting downstream processing|

Timeouts also help robustness by limiting how long a bad destination can occupy resources.

### E. Extensibility
![[Pasted image 20261119231243.png]]
Separate responsibilities so new functionality can be added without redesigning the full system. The book gives examples such as adding a PNG download module or a web monitoring module.

The idea is to extend the processing pipeline while reusing scheduling, downloading infrastructure, and storage where appropriate.

### F. Detect and avoid problematic content

| Problem           | Example                                     | Approach discussed                                       |
| ----------------- | ------------------------------------------- | -------------------------------------------------------- |
| Redundant content | Multiple addresses return identical pages   | Content fingerprints/hashes                              |
| Spider traps      | Endless generated paths or URL combinations | URL limits, filters, monitoring, and manual intervention |
| Data noise        | Spam or low-value content                   | Filtering and content processing                         |

A trap may keep generating addresses such as:

``` url
https://trap.example/foo/bar/foo/bar/foo/bar/...
```

> [!warning] URL deduplication does not solve every trap  
> A trap can generate a different URL every time. Each address looks new to the URL Seen? check. Maximum URL length can help with some traps, but it is not a complete solution.

## Step 4 — Wrap up

The core design combines a discovery loop with scheduling and deduplication. The book also identifies areas for further discussion:

- **JavaScript-generated content:** downloading raw HTML may miss links created by scripts; rendering may be needed before parsing.
- **Spam filtering:** reduce wasted storage and crawl effort.
- **Replication and sharding:** improve storage availability and scale.
- **Horizontal scaling:** add workers while keeping durable crawl state outside replaceable worker processes.
- **Availability and reliability:** recover from failures and keep useful work progressing.
- **Analytics:** measure behavior and tune the crawler.

> [!note] Rendering clarification  
> The book calls this server-side or dynamic rendering. The essential crawler requirement is to execute the necessary JavaScript, for example in a browser renderer, before extracting dynamically generated content or links.

## Key takeaways

> [!success] What to remember
> 
> 1. The basic loop is **download → process → extract links → queue new URLs → repeat**.
>    
> 2. The **Frontier** stores pending URLs and manages priority, politeness, and freshness.
>    
> 3. **URL Seen?** prevents duplicate scheduling; **Content Seen?** prevents duplicate content processing and storage.
>    
> 4. Content deduplication normally happens **after downloading**: hash the content and look up the recorded fingerprints.
>    
> 5. **Front queues manage priority; back queues manage per-host politeness.**
>    
> 6. Persistence enables recovery; distributed workers enable scale.
>    
> 7. Recrawling is intentional: previously seen URLs must still be revisited when due.
>    
> 8. Every additional component solves a specific problem in the basic crawl loop.

**Source:** Alex Xu, _System Design Interview_, Chapter 9: Design a Web Crawler. Clarification callouts and illustrative examples supplement the chapter.