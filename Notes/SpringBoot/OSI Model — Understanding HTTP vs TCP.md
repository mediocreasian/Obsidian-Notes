# OSI Model — Understanding HTTP vs TCP

**Tags:** #Networking #OSIModel #TCP #HTTP #Java #SpringBoot #Microservices

> [!abstract] Overview  
> The OSI model describes network communication using seven conceptual layers.
> 
> For Spring Boot backend development, Layers 3 (Network), 4 (Transport), and 7 (Application) are especially important.

## OSI Layers

|Layer|Name|Examples|
|---|---|---|
|7|Application|HTTP, DNS|
|6|Presentation|Encoding, encryption|
|5|Session|Session management|
|4|Transport|TCP, UDP|
|3|Network|IP, routing|
|2|Data Link|Ethernet, Wi-Fi frames|
|1|Physical|Cables, radio signals|

## HTTP vs TCP

**HTTP (Layer 7)** defines how applications communicate using requests and responses.

**TCP (Layer 4)** provides reliable, ordered transmission of bytes between endpoints.

**IP (Layer 3)** handles addressing and packet routing across networks.

``` mermaid
flowchart TD
    A["Spring Boot / OkHttp"] --> B["HTTP Request + Trace Headers"]
    B --> C["TCP: Reliable Byte Stream"]
    C --> D["IP: Packet Routing"]
    D --> E["Network"]
    E --> F["Destination IP"]
    F --> G["TCP Receiver"]
    G --> H["HTTP Server"]
    H --> I["Spring Boot Controller"]
```

_The diagram represents HTTP over TCP, with intermediate networking details simplified._

## Distributed Tracing

Trace IDs are propagated using HTTP headers, not TCP metadata.

- HTTP carries `traceparent`.
    
- TCP transports HTTP bytes.
    
- Spring Boot tracing instrumentation extracts the trace context.
    
- Separate services can share the same Trace ID and create different Span IDs.
    

## Key Technical Detail

A TCP connection can be reused for multiple HTTP requests.

Each request may have a different Trace ID even when sharing the same underlying TCP connection.

HTTP/3 uses QUIC over UDP rather than TCP.

> [!important] Key Takeaway  
> **HTTP defines the application communication, TCP provides reliable transport, and IP handles routing.**
> 
> Understanding these responsibilities helps explain how Spring Boot microservices communicate and how distributed tracing works.