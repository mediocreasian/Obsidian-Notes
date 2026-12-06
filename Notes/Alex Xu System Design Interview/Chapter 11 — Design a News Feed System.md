# Chapter 11 — Design a News Feed System

#system-design #alex-xu #news-feed #fanout #caching

> [!abstract] Overview
> A news feed displays posts from a user’s friends or followed accounts.
>
> The design has two main flows:
> 1. **Publishing:** save a post and distribute references to recipients.
> 2. **Retrieval:** retrieve relevant posts and assemble the feed for display.

## 1. Requirements

| Requirement | Scope |
|---|---|
| Platforms | Web and mobile |
| Features | Publish posts and view friends’ posts |
| Ordering | Reverse chronological — newest first |
| Connections | Up to 5,000 friends per user |
| Traffic | 10 million daily active users |
| Content | Text, images, and videos |

> [!note] Establish the scope first
> A chronological feed is simpler than a personalized feed. Ranking posts by relevance would introduce additional requirements.

## 2. High-Level Design

The client communicates with web servers through a load balancer. The web servers route requests to the appropriate services.

| Component | Responsibility |
|---|---|
| Post service | Save post content in the database and cache |
| Fanout service | Distribute post IDs to eligible recipients’ feeds |
| Notification service | Notify users about new content |
| News feed service | Retrieve feed entries and assemble complete posts |
| News feed cache | Store post IDs associated with each recipient’s feed |

The two main APIs are:

```http
POST /v1/me/feed
GET /v1/me/feed
```

Web servers also enforce **authentication** and **rate limiting**.

## 3. Fanout: Push vs Pull

#fanout

**Fanout** is the process of distributing a post to many recipients.

For example, Alice publishes a post. The system needs to make it available in Bob’s and Carol’s feeds.

### Fanout on Write — Push

Prepare recipients’ feeds when the post is published.

1. Alice publishes a post.
2. The system identifies eligible friends.
3. It adds the post ID to their feed caches.
4. Their feeds are already prepared when they open the app.

> [!tip] Advantage
> Feed retrieval is fast because most of the work happened earlier.

The disadvantages are:

- Authors with many followers create a large number of feed updates.
- Updating feeds for inactive users wastes resources.

### Fanout on Read — Pull

Build the feed when the user requests it.

1. Bob opens his feed.
2. The system retrieves recent posts from people he follows.
3. It combines and sorts those posts.

> [!tip] Advantage
> The system avoids preparing feeds for users who never read them.

However, feed retrieval requires more work and can be slower.

| Approach | Main work happens | Main tradeoff |
|---|---|---|
| Push | When publishing | Faster reads, more publishing work |
| Pull | When retrieving | Less publishing work, slower reads |
| Hybrid | At both stages | Balances the two approaches |

## 4. Hybrid Approach

The chapter combines both models:

- **Most users:** push their posts into recipients’ feed caches.
- **Celebrities or users with large audiences:** pull their posts when followers retrieve their feeds.

```mermaid
flowchart TD
    P[New post] --> A{Author audience}
    A -->|Typical audience| W[Push post IDs to recipient feeds]
    A -->|Very large audience| C[Fetch author posts during retrieval]
    W --> M[Combine and sort feed]
    C --> M
    M --> R[Return newest posts first]
```

> [!example] Why use a hybrid?
> If a celebrity has millions of followers, pushing every post into millions of feed caches creates a large burst of work.
>
> Pulling the celebrity’s posts when followers open their feeds avoids that publishing burst.

> [!warning] Hotkey problem
> Popular users can create concentrated load. Consistent hashing helps distribute data across servers, but it does not eliminate the work of updating millions of recipients.

## 5. Publishing Flow

#message-queue
![[Pasted image 20261122230332.png]]
After the post is saved, the fanout service distributes its ID:

1. **Retrieve friend IDs** from the graph database.
2. **Filter recipients** using user settings, such as muted authors and selective sharing.
3. **Send the post ID and recipient information** to a message queue.
4. **Fanout workers consume the work** and update recipients’ feed caches.

```mermaid
flowchart TD
    F[Fanout service] --> G[Retrieve friend IDs]
    G --> E[Filter eligible recipients]
    U[User information and settings] --> E
    E --> Q[Message queue]
    Q --> W[Fanout workers]
    W --> C[News feed cache]
```

> [!note] Why a message queue?
> It separates the publishing request from background feed distribution. Workers can process the distribution work independently.
>
> A queue backlog can delay when posts appear in recipients’ feeds.


## 6. Store IDs, Then Hydrate

#caching

The news feed cache stores **references to posts**, rather than full copies of every post.

For example:
*Using this Table structure as an example *

| post_id | user_id |
| ------- | ------- |
| post_id | user_id |
| post_id | user_id |
| post_id | user_id |
| post_id | user_id |
| post_id | user_id |
| post_id | user_id |
*It will look like this *

| Recipient | Post ID |
| --------- | ------- |
| Bob       | P100    |
| Carol     | P100    |
| Bob       | P099    |

Bob and Carol both reference the same post, `P100`.

> [!important] Why store only IDs?
> Copying complete post content and author information into every recipient’s feed would consume much more memory.
>
> Keep the feed entries small and fetch the details during retrieval.

The cache also holds a **limited number of recent entries**, since most users do not scroll through thousands of posts.

### What Is Hydration?

**Hydration means turning stored IDs into complete objects for display.**

Given post ID `P100`, the service retrieves:

- Post text and media references.
- Author name and profile picture.
- Other information required to display the post.

## 7. Feed Retrieval Flow
![[Pasted image 20261122231938.png]]

1. The client requests the feed.
2. The request reaches the news feed service.
3. The service retrieves post IDs from the news feed cache.
4. It fetches post content and author details from their caches.
5. It returns the hydrated feed as JSON.
6. The client retrieves images and videos through the CDN.

```mermaid
flowchart TD
    R[Feed request] --> S[News feed service]
    S --> F[Retrieve cached post IDs]
    F --> H[Hydrate feed entries]
    P[Post cache] --> H
    U[User cache] --> H
    H --> J[Return JSON to client]
```

> [!note] CDN responsibility
> Media is delivered through the CDN, reducing media delivery load on application servers and improving retrieval speed.

## 8. Cache Architecture

The chapter separates cached data into five categories:
![[Pasted image 20261122231917.png]]

| Category     | Stores                                                      |
| ------------ | ----------------------------------------------------------- |
| News feed    | Post IDs belonging to each user’s feed                      |
| Content      | Post data, including separate handling for popular content  |
| Social graph | Follower and following relationships                        |
| Action       | Whether a user liked, replied to, or interacted with a post |
| Counters     | Total likes, replies, followers, and similar counts         |

> [!example] Action vs Counter
> **Action:** Did Bob like this post?
>
> **Counter:** How many likes does this post have?

## 9. Key Takeaways

1. **Separate publishing from retrieval.** They have different responsibilities and scaling needs.
2. **Push prepares feeds early.** Reads are fast, but publishing requires more work.
3. **Pull prepares feeds on demand.** It avoids unnecessary distribution but increases retrieval work.
4. **Use hybrid fanout for large audiences.** Push ordinary users’ posts and pull celebrity posts.
5. **Use queues for background fanout.** Workers distribute post IDs independently.
6. **Store IDs in feed caches.** Fetch complete post and user objects during hydration.
7. **Limit cached feed entries.** Prioritize recent content to control memory usage.
8. **Separate cache responsibilities.** Feed entries, content, relationships, actions, and counters answer different questions.
9. **Use a CDN for media.** Images and videos need an efficient delivery path.
10. **Explain your tradeoffs.** The central balance is publishing cost, retrieval speed, and memory usage.

> [!summary] Remember the two flows
> **Publish:** save post → find recipients → queue work → update feed IDs.
>
> **Retrieve:** get feed IDs → hydrate posts → return feed.
>
> **Scale:** combine push and pull.

---
Source: Alex Xu, System Design Interview: An Insider’s Guide — Chapter 11.