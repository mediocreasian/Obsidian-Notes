# Chapter 10 — Design a Notification System

#system-design #alex-xu #notifications #message-queues

> [!abstract] Chapter summary
> An internal service requests a notification. 
> The notification API validates the request, looks up contact details and preferences, and puts the work on a channel-specific queue. 
> Workers send through external providers.
>  A notification log and retries help recover failed sends, while deduplication reduces duplicate delivery.

## 1. Clarify the requirements

- Support iOS and Android push, SMS, and email.
- Accept requests from applications and scheduled server jobs.
- Deliver as soon as practical. A short delay under heavy load is acceptable.
- Honor user opt-outs by channel.
- Handle 10 million push notifications, 1 million SMS messages, and 5 million emails per day.

> [!tip] Size for peaks
> The chapter's figures add up to roughly **185 notifications per second on average**. Ask about peak traffic and how many devices a push targets, since each device token can require a separate provider request.

## 2. Gather contact information

API servers collect contact details during sign-up or app registration and store them in the database.
![[Pasted image 20261119224825.png]]

| Data                           | Where it belongs                                | Used for            |
| ------------------------------ | ----------------------------------------------- | ------------------- |
| Email address and phone number | User record                                     | Email and SMS       |
| Device token                   | Device record linked to the user                | Mobile push         |
| Opt-in status                  | Notification settings keyed by user and channel | Eligibility to send |
|                                |                                                 |                     |

A user can have multiple device records, so a single push notification can go to multiple devices. Cache frequently read user details, device details, and notification templates.

## 3. Scale the sending flow
![[Pasted image 20261121150649.png]]
The initial design uses a single notification server to build payloads and call providers. That server is a single point of failure, and slow provider calls or expensive payload generation can consume its capacity.

The improved design runs multiple notification API instances, moves the database and cache outside those instances, and gives each channel its own queue and worker pool.![[Pasted image 20261119224922.png]]

```mermaid
flowchart TD
    S["Internal services and scheduled jobs"] --> A["Notification API"]
    A --> D["Database and cache"]
    A --> I["iOS queue"]
    A --> G["Android queue"]
    A --> M["SMS queue"]
    A --> E["Email queue"]
    I --> IW["iOS workers"] --> AP["APNs"]
    G --> GW["Android workers"] --> FC["FCM"]
    M --> MW["SMS workers"] --> SP["SMS provider"]
    E --> EW["Email workers"] --> EP["Email provider"]
```

1. Authenticate the caller and validate the request.
2. Resolve the recipient's contact details and settings, then prepare the notification data.
3. Enqueue the event for the selected channel.
4. A worker consumes the event and calls the provider, which handles delivery to the recipient.

> [!important] Why queues matter
> If the SMS provider is temporarily unavailable, SMS work can build up in its own queue while the email and push workers continue. 
> Each worker pool can scale according to its own backlog and provider capacity.

## 4. Make delivery reliable

### 4.1 Persist notifications and retry failures #reliability
![[Pasted image 20261119225029.png]]
Keep a durable notification log so failed work can be recovered. Requeue failed sends for a bounded number of attempts and alert developers if failures persist.

### 4.2 Deduplicate repeated events #idempotency

Give each event a stable ID. When the same event is processed again, use that ID to detect a send already recorded as successful.

```mermaid
sequenceDiagram
    participant Q as Queue
    participant W as Worker
    participant P as Provider
    Q->>W: Deliver event N123
    W->>P: Submit N123
    Note over W,P: Provider accepts the request, response is lost
    Q->>W: Redeliver N123
    W->>P: Retry N123
    Note over W,P: The user may receive a duplicate
```

> [!warning] Exactly-once delivery
> A lost provider response leaves the worker unsure whether the send succeeded. Retrying can create a duplicate, while skipping the retry can leave the user without a notification. A stable event ID helps with internal deduplication. Provider-side idempotency, when available, also helps resolve this failure case.

## 5. Add controls and observe delivery

| Control              | What it does                                                                                                                        |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Templates            | Reuse message layouts and fill in values such as a due date or tracking link.                                                       |
| Preferences          | Check that the user is opted in for the selected channel before sending.                                                            |
| Per-user rate limits | Cap notification frequency to avoid overwhelming recipients.                                                                        |
| API authentication   | Restrict sending to internal services or verified clients.                                                                          |
| Queue monitoring     | Track backlog per channel. A growing backlog can mean workers lack capacity or a provider is slow or failing.                       |
| Event tracking       | Track send, delivery, error, and engagement events where available. Provider acceptance and recipient delivery are distinct events. |

## 6. Final Architecture

![[Pasted image 20261119225141.png]]

## 7. Key takeaways

1. Put a queue between request intake and delivery so the API can accept work while workers handle provider latency.
2. Use separate queues and worker pools for iOS push, Android push, SMS, and email so each channel can scale and recover independently.
3. Persist notification data and retry failures. Use stable event IDs to reduce duplicates and explain what happens when a provider response is lost.
4. Apply opt-in settings and rate limits before sending. Monitor backlog by channel and track delivery separately from engagement.

