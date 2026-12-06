#  Apache Tomcat, TCP and HTTP Request Processing

**Tags:** #Java #SpringBoot #Tomcat #TCP #HTTP #ThreadPool #Servlet #Networking

## 1. What Is Apache Tomcat?

Apache Tomcat is an HTTP server and Jakarta Servlet container.

In Spring Boot MVC applications, Tomcat typically runs as an embedded web server.

Its main responsibilities are:

- Listening for incoming TCP connections.
    
- Parsing HTTP requests.
    
- Managing connections and worker threads.
    
- Executing the Servlet processing pipeline.
    
- Writing HTTP responses to clients.
    

Spring MVC uses `DispatcherServlet` to route requests to the appropriate controller.

> [!important] Key Distinction  
> **Tomcat handles HTTP server infrastructure, while Spring MVC handles controller routing and application-level request processing.**

## 2. How Tomcat Handles TCP and HTTP

``` mermaid
flowchart TD
    A["Client / OkHttp"] --> B["TCP Connection"]
    B --> C["OS TCP Stack"]
    C --> D["Tomcat NIO Connector"]
    D --> E["HTTP Parsing"]
    E --> F["Worker Thread"]
    F --> G["Servlet Filter Chain"]
    G --> H["DispatcherServlet"]
    H --> I["Controller"]
    I --> J["HTTP Response over TCP"]
```

### Step-by-step

1. The client establishes a TCP connection with the server if no suitable reusable connection exists.
    
2. The operating system handles TCP connection establishment and reliable byte delivery.
    
3. Tomcat accepts the connection through its HTTP Connector.
    
4. Tomcat reads the incoming HTTP bytes and parses the request.
    
5. Tomcat dispatches HTTP request processing to a worker thread.
    
6. The Servlet filter chain executes.
    
7. Spring MVC's `DispatcherServlet` routes the request to a controller.
    
8. The controller executes the application logic.
    
9. Tomcat writes the HTTP response through the network connection.
    

## 3. Tomcat NIO Connector

Tomcat commonly uses a Java NIO-based connector.

|Component|Responsibility|
|---|---|
|Acceptor|Accepts incoming TCP connections|
|Poller|Monitors sockets for I/O readiness|
|Socket Processor|Coordinates processing of ready connections|
|HTTP Processor|Parses HTTP requests and manages protocol processing|
|Worker Thread Pool|Executes request-processing tasks|

Java NIO allows Tomcat to monitor many sockets without assigning a permanently blocked thread to every idle connection.

## 4. Tomcat Worker Threads

For conventional synchronous Spring MVC request processing, Tomcat uses worker threads.

Example:

```
http-nio-8080-exec-1
http-nio-8080-exec-2
http-nio-8080-exec-3
```

Each worker can execute:

```
Filter Chain
    |
    v
DispatcherServlet
    |
    v
Controller
    |
    v
Service
```

Worker threads are generally reused after requests complete.

For blocking synchronous operations, a worker thread is normally occupied until the operation completes.

Async Servlet processing and virtual-thread configurations can behave differently.

## 5. Tomcat vs DispatcherServlet

|Tomcat|DispatcherServlet|
|---|---|
|Accepts TCP connections|Receives Servlet requests|
|Parses HTTP messages|Identifies controller handlers|
|Manages HTTP connections|Coordinates Spring MVC processing|
|Manages worker execution|Invokes handler adapters|
|Writes HTTP responses|Coordinates response conversion|

Tomcat is the Servlet container.

`DispatcherServlet` is Spring MVC's front controller.

## 6. Connection Pool vs Thread Pool

**Connection pooling**

- Reuses TCP connections.
    
- Reduces repeated connection establishment.
    
- Example: OkHttp connection pool.
    

**Thread pooling**

- Reuses Java threads.
    
- Reduces repeated thread creation.
    
- Example: Tomcat worker pool.
    

One TCP connection can carry multiple HTTP requests, and those requests do not necessarily use the same worker thread.

## 7. How Distributed Tracing Fits In

```
Payment Service
    |
    | OkHttp injects traceparent
    v
TCP / HTTP
    |
    v
Tomcat HTTP Connector
    |
    v
Worker Thread
    |
    v
Tracing Instrumentation
    |
    | Extract Trace ID
    | Create Server Span
    | Activate Trace Context
    v
MDC / Logback
    |
    v
Spring MVC Controller
```

Tomcat handles the incoming HTTP request and Servlet execution.

Tracing instrumentation extracts the HTTP trace context.

The logging integration exposes Trace ID and Span ID through MDC.

Logback uses MDC values when formatting logs.

> [!important] Summary
> 
> - **TCP:** Reliable, ordered byte transport.
>     
> - **Tomcat:** HTTP parsing, connection handling, and Servlet execution.
>     
> - **Worker threads:** Execute synchronous request-processing logic.
>     
> - **DispatcherServlet:** Routes requests to Spring MVC controllers.
>     
> - **Tracing instrumentation:** Manages trace extraction and spans.
>     
> - **MDC:** Exposes active trace identifiers to the logging framework.
>     

## Further Reading

- [Apache Tomcat HTTP Connector](https://tomcat.apache.org/tomcat-11.0-doc/config/http.html)
    
- [Apache Tomcat Request Processing Architecture](https://tomcat.apache.org/tomcat-11.0-doc/architecture/requestProcess.html)
    
- [Spring Boot Embedded Web Servers](https://docs.spring.io/spring-boot/reference/how-to/webserver.html)