# Spring Boot - Distributed Tracing, OkHttp, Threads & MDC

**Tags:** #Java #SpringBoot #Microservices #DistributedTracing #OkHttp #Micrometer #OpenTelemetry #ThreadLocal #MDC #Observability

> [!abstract] Overview  
> Distributed tracing allows developers to track a single request across multiple microservices using a shared **Trace ID**.
> 
> When Service A calls Service B using OkHttp, tracing instrumentation propagates the trace context through HTTP headers.
> 
> When Service B receives the request, Spring Boot's tracing instrumentation extracts the context, creates a new span, and makes its Trace ID and Span ID available to the logging framework through **MDC (Mapped Diagnostic Context)**.
> 
> This allows logs from different services and JVMs to be correlated using the same Trace ID.

## 1. Understanding Trace ID and Span ID

A distributed **trace** represents the complete execution path of a request across multiple services.

A **span** represents an individual operation within that trace.

| Component      | Responsibility                                              |
| -------------- | ----------------------------------------------------------- |
| Trace ID       | Identifies the entire distributed request                   |
| Span ID        | Identifies an individual operation                          |
| Parent Span ID | Identifies the parent operation                             |
| Trace Context  | Contains information required to continue an existing trace |
| MDC            | Exposes tracing identifiers to the logging framework        |

**Example:**

```
Payment Service
Trace ID: ABC123
Server Span: 111
    |
    | OkHttp outbound request
    |
    | Client Span: 222
    |
    v
Member Service
Trace ID: ABC123
Server Span: 333
Parent Span: 222
```

**Important observations:**

- The Trace ID remains the same across participating services.
    
- Each operation can have its own Span ID.
    
- The receiving server span is typically a child of the outgoing OkHttp client span.
    
- One request can generate multiple spans, even within the same service.
    

## 2. End-to-End Request Flow

Assume Payment Service calls Member Service using an instrumented OkHttp client.

Both services use compatible distributed tracing configuration.

``` mermaid
sequenceDiagram
    participant P as Payment Service
    participant O as OkHttp
    participant T as Tomcat
    participant TR as Tracing Instrumentation
    participant M as MDC / Logback
    participant C as MemberController

    P->>O: Build HTTP request
    Note over O: Create client span<br/>Inject traceparent
    O->>T: HTTP request over TCP
    T->>TR: Dispatch request on worker thread
    TR->>TR: Extract traceparent
    TR->>TR: Create and activate server span
    TR->>M: Expose traceId / spanId in MDC
    TR->>C: Invoke controller
    C->>M: log.info("Retrieving member")
    Note over M: Read MDC for log output
    C-->>TR: Return result
    TR->>TR: Close scope / restore context
    TR-->>T: Complete request
    T-->>O: HTTP response
    O-->>P: Return result
```

### Step 1 — OkHttp injects the trace context

When Payment Service initiates an HTTP request, instrumented OkHttp creates a client span and injects trace information into the outgoing HTTP headers.

Example:

``` bash
GET /api/v1/members/123 HTTP/1.1
Host: member-service

traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

The `traceparent` header follows the W3C Trace Context standard.

Its structure is:

```
version-traceId-parentSpanId-traceFlags
```

|Field|Description|
|---|---|
|Version|Trace Context protocol version|
|Trace ID|Shared distributed trace identifier|
|Parent Span ID|Span identifier of the upstream operation|
|Trace Flags|Includes the sampling flag|

The downstream service extracts this header to continue the trace.

> [!note] Important  
> OkHttp does not automatically propagate trace context simply because Spring Boot tracing is enabled.
> 
> The OkHttp client must be appropriately instrumented, configured with an interceptor, or covered by compatible tracing auto-instrumentation.

### Step 2 — HTTP request travels over TCP

The HTTP request is transported over the network.

For HTTP/1.1 and HTTP/2 over TCP:

```
HTTP Request + Trace Headers
          |
          v
TCP (Reliable Byte Stream)
          |
          v
IP (Addressing and Routing)
          |
          v
Member Service
```

**TCP does not understand Trace IDs.**

TCP is responsible for reliable, ordered delivery of bytes.

The HTTP protocol carries application-level metadata such as `traceparent`.

A TCP connection can also be reused for multiple HTTP requests, each having a completely different Trace ID.

### Step 3 — Tomcat processes the incoming request

Member Service receives the HTTP request through its embedded Tomcat server.

In a traditional Spring MVC application, Tomcat dispatches servlet request processing to a worker thread.

Example thread:

``` 
http-nio-8080-exec-5
```

This thread executes the servlet filter chain, Spring MVC request handling, and controller logic.

**Note:** Tomcat also uses I/O threads internally. The thread that initially receives socket data is not necessarily the thread executing your controller.

### Step 4 — Spring Boot extracts the Trace Context

Before the controller executes, tracing instrumentation extracts the incoming trace information.

It then:

1. Reads the `traceparent` header.
    
2. Retrieves the existing Trace ID.
    
3. Creates a new server span.
    
4. Associates that server span with the upstream parent span.
    
5. Activates the span for the current execution scope.
    

Example:

``` bash
Incoming Trace ID: ABC123
Incoming Parent Span: 222

New Server Span:
Trace ID: ABC123
Span ID: 333
Parent Span ID: 222
```

The receiving service continues the distributed trace without reusing the caller's Span ID.

## 3. How ThreadLocal and MDC Work

This is where Java's thread management becomes important.

### ThreadLocal — Active Tracing Context

In traditional servlet-based applications, tracing implementations commonly use `ThreadLocal` to associate an active span context with the currently executing thread.

Conceptually:

``` java
ThreadLocal<TraceContext> currentContext;
```

When a span becomes active, the tracing framework makes its context accessible during execution.

For example:

``` bash
Thread: http-nio-8080-exec-5

Active Trace Context:
    Trace ID = ABC123
    Span ID  = 333
```

The thread itself does not understand distributed tracing.

Instead, tracing instrumentation manages the active context and its scope.

### MDC — Mapped Diagnostic Context

MDC is a logging mechanism that maintains contextual key-value information for log output.

In standard SLF4J/Logback setups, MDC commonly uses thread-local storage.

When tracing integration is configured correctly, it exposes identifiers such as:

```
MDC:
    traceId = ABC123
    spanId  = 333
```

This allows logging frameworks to include trace information automatically.

### How ThreadLocal and MDC are related

They serve different purposes:

|Component|Purpose|
|---|---|
|Tracing Context|Represents the active span and distributed trace|
|ThreadLocal|Common mechanism for accessing execution-scoped context|
|MDC|Holds contextual values used by logging|
|Logback|Formats and writes log events|

Conceptually:

``` mermaid
flowchart TD
    A["Tomcat Worker Thread"] --> B["Active Tracing Scope"]
    B --> C["Trace ID: ABC123 / Span ID: 333"]
    C --> D["Tracing / Logging Integration"]
    D --> E["MDC: traceId=ABC123"]
    D --> F["MDC: spanId=333"]
    E --> G["Logback"]
    F --> G
    G --> H["Formatted Log Output"]
```

> [!important] Technical Distinction  
> The tracing framework manages the active span context.
> 
> MDC does not independently discover or generate Trace IDs.
> 
> The tracing/logging integration makes the current identifiers available through MDC.

## 4. How `log.info()` Includes the Trace ID

Consider this Spring Boot controller:

``` Java
@Slf4j
@RestController
@RequestMapping("/members")
public class MemberController {

    @GetMapping("/{id}")
    public String getMember(@PathVariable String id) {

        log.info("Retrieving member: {}", id);

        return "Member found";
    }
}
```

When `log.info()` executes:

1. SLF4J delegates the logging call to the configured backend.
    
2. Logback creates a logging event.
    
3. The logging event includes applicable MDC values.
    
4. Logback formats the output using its configured log pattern.
    
5. The log contains the Trace ID and Span ID if the logging pattern includes them.
    

Example:

```
2026-11-02 10:30:00 INFO
[member-service]
[traceId=ABC123]
[spanId=333]
[http-nio-8080-exec-5]
Retrieving member: 123
```

The controller does not need to manually retrieve the Trace ID.

Spring Boot's tracing and logging integration handles the correlation, provided the configuration is correct.

## 5. Why Tracing Context Must Be Cleaned Up

Tomcat uses a thread pool.

A worker thread can process multiple unrelated HTTP requests throughout its lifetime.

Example:

``` bash
Thread: http-nio-8080-exec-5

Request A
Trace ID: ABC123
    |
    v
Request A completes
    |
    v
Tracing scope closes
Previous context / MDC restored
    |
    v
Request B
Trace ID: XYZ789
```

If tracing context or MDC values are improperly retained, Request B could accidentally inherit Request A's tracing information.

This would produce incorrect log correlation.

Therefore, tracing instrumentation must correctly close scopes and restore previous context when request processing completes.

## 6. What Happens When Execution Switches Threads?

Consider asynchronous Java execution:

``` Java
CompletableFuture.runAsync(() -> {
    log.info("Processing member asynchronously");
});
```

By default, `CompletableFuture.runAsync()` typically executes on the ForkJoin common pool.

This means the code may execute on a different thread from the original request.

```
Tomcat Thread
http-nio-8080-exec-5
    |
    | Trace ID: ABC123
    |
    | CompletableFuture.runAsync()
    v
ForkJoinPool Thread
    |
    | Trace Context may be missing
    |
    v
log.info()
```

Because ordinary thread-local data does not automatically transfer between unrelated threads, the asynchronous task might lose its trace context.

**Solutions include:** <!important>

- Context-aware executors.
    
- Micrometer Context Propagation.
    
- Instrumentation for asynchronous operations.
    
- Spring task executors configured with suitable context propagation.
    

The correct approach depends on the tracing framework and Spring Boot configuration.

## 7. What Happens Without OkHttp Trace Propagation?

Without outgoing trace instrumentation:

```
Payment Service
Trace ID: ABC123
       |
       | OkHttp request
       | Missing traceparent
       v
Member Service
Trace ID: XYZ789
```

If Member Service does not receive a valid trace context, its instrumentation typically starts a new trace.

The services then produce logs with different Trace IDs, making end-to-end troubleshooting more difficult.

Distributed tracing requires **both outbound propagation and inbound extraction**.

## 8. How to Verify Distributed Tracing

When debugging a tracing issue, verify the following:

- Tracing is enabled in both Spring Boot services.
    
- OkHttp is instrumented to propagate tracing headers.
    
- Outgoing HTTP requests contain `traceparent`.
    
- The receiving service extracts the incoming context.
    
- Logs share the same Trace ID.
    
- The downstream server span has a different Span ID.
    
- The downstream span's parent is the correct upstream span.
    
- Async execution propagates context when necessary.
    

## 9. Practical Debugging with Grafana Loki and Zipkin

**Grafana Loki** can be used to search application logs across services using the Trace ID.

**Zipkin** can reconstruct the distributed trace and show span relationships and execution durations.

Example:

```
Trace ID: ABC123

Payment Service
    Server Span 111
        |
        +-- OkHttp Client Span 222
                |
                +-- Member Server Span 333
                        |
                        +-- Database Span 444
```

Loki helps answer:

**"What did each service log during this request?"**

Zipkin helps answer:

**"Which operations occurred, how are they related, and how long did they take?"**

Actual span visibility depends on instrumentation, sampling, and exporter configuration.

---

> [!important] Key Takeaway  
> When Payment Service calls Member Service using OkHttp:
> 
> 1. Instrumented OkHttp creates an outgoing client span and injects trace context into HTTP headers.
>     
> 2. TCP transports the HTTP request to Member Service.
>     
> 3. Tomcat dispatches request processing to a worker thread.
>     
> 4. Spring Boot tracing instrumentation extracts the Trace ID and creates a new server span.
>     
> 5. The tracing framework activates the span context for the current execution.
>     
> 6. The logging integration exposes Trace ID and Span ID through MDC.
>     
> 7. Logback includes the MDC values when application code executes `log.info()`.
>     
> 8. The tracing scope is closed and context restored after processing.
>     
> 
> **Trace context is propagated between services through HTTP headers, maintained during execution by tracing instrumentation, and exposed to logging frameworks through MDC.**
