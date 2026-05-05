# Reflection

## No 1 
What are the key differences between unary, server streaming, and bi-directional streaming RPC (Remote Procedure Call) methods, and in what scenarios would each be most suitable?

Unary RPC, server streaming RPC, and bidirectional streaming RPC mainly differ in how many messages each side can send during one call. Unary RPC is the simplest form, the client sends one request and the server returns one response, so it works best for straightforward operations such as creating a payment, checking authentication, fetching a user profile, or submitting a form. Server streaming RPC starts with one client request, but the server can return many responses over time, which makes it suitable for use cases such as progress updates, payment status tracking, logs, or notifications. Bidirectional streaming RPC allows both the client and server to send multiple messages independently over the same connection, so it is most useful for interactive real-time systems such as chat applications or multiplayer games, where devices continuously send data while the server can also send commands back.

## No 2
What are the potential security considerations involved in implementing a gRPC service in Rust, particularly regarding authentication, authorization, and data encryption?

When implementing a gRPC service in Rust, security should be considered at several layers, especially authentication, authorization, and encryption. Authentication answers the question of who the caller is, and it can be implemented using JWT bearer tokens, OAuth2/OIDC tokens, API keys, or mutual TLS certificates for service-to-service communication. Authorization answers what the authenticated caller is allowed to do, so the service should check permissions before allowing actions such as creating a payment, refunding a transaction, viewing another user’s data, or subscribing to a private stream. Encryption should normally be handled using TLS, and for internal service-to-service communication, mutual TLS is often preferred because both the client and server verify each other. Beside those, a production Rust gRPC service should also consider a lot of other security aspects like rate limits, secure error messages, token expiration.

## No 3
What are the potential challenges or issues that may arise when handling bidirectional streaming in Rust gRPC, especially in scenarios like chat applications?

Handling bidirectional streaming in Rust gRPC can be challenging because both sides of the connection may send and receive messages at the same time. In a chat application, for example, the server may need to read incoming messages from one user while also broadcasting messages from other users back to that same user. This often requires multiple asynchronous tasks, shared state, channels, and careful ownership management. Backpressure is another important challenge, because one client may send or receive messages slower than the others, which can cause messages to be delayed. The service also needs to handle client disconnects or removed users from chat rooms.

## No 4
What are the advantages and disadvantages of using the tokio_stream::wrappers::ReceiverStream for streaming responses in Rust gRPC services?

The tokio_stream::wrappers::ReceiverStream type is useful in Rust gRPC because it lets a tokio::sync::mpsc::Receiver behave like a stream that tonic can return as a streaming response. This is convenient because the service can create a channel, spawn a task that produces messages, and then return the receiving side as the gRPC response stream. It helps separate the producer logic from the transport logic. However, it also has disadvantages. The developer must choose channel capacity carefully, because a bounded channel can cause senders to wait when the client is slow, while an unbounded channel can consume too much memory. Error handling and lifecycle management can also become scattered across spawned tasks, especially when many producers send into the same stream.

## No 5
In what ways could the Rust gRPC code be structured to facilitate code reuse and modularity, promoting maintainability and extensibility over time?

To have a long-term maintainability program, a Rust gRPC codebase should be cleanly modularized. A foundational step is utilizing workspace separation to isolate the .proto files and their generated Rust bindings into a dedicated, separate crate. Furthermore, the developers should adopt strict clean architecture principles by keeping all core business logic entirely out of the gRPC service handlers. The gRPC layer should act strictly as a boundary for parsing requests and formatting responses before passing data down to dedicated logic modules. Finally, leveraging dependency injection by defining external resources, such as database repositories or external APIs, as Rust traits allows those dependencies to be injected into the service structs, making the core logic highly decoupled and easy to mock during unit testing.

## No 6
In the MyPaymentService implementation, what additional steps might be necessary to handle more complex payment processing logic?

For more complex payment processing, MyPaymentService should first read the request data, then validate fields like user_id and amount. It may also need authentication, authorization, balance or payment-method checks, fraud checks, and a call to a real payment gateway. After that, it should save the transaction result to a database, handle errors properly with gRPC Status values, and make sure retries do not charge the user twice.

## No 7
What impact does the adoption of gRPC as a communication protocol have on the overall architecture and design of distributed systems, particularly in terms of interoperability with other technologies and platforms?

Using gRPC can make a distributed system more structured because services communicate through clearly defined contracts in .proto files. This helps different services understand exactly what data and methods are available. gRPC also supports many programming languages, so services written in Rust, Go, Java, Python, or other languages can still communicate easily. However, because gRPC requires Protocol Buffers and HTTP/2 support, it may need extra setup when connecting with browsers, older systems, or REST-based services.

## No 8
What are the advantages and disadvantages of using HTTP/2, the underlying protocol for gRPC, compared to HTTP/1.1 or HTTP/1.1 with WebSocket for REST APIs?

HTTP/2 gives gRPC advantages such as faster communication, multiplexing multiple requests over one connection, header compression, and built-in streaming support. This can make it more efficient than HTTP/1.1, especially for service-to-service communication. Compared to REST over HTTP/1.1 or WebSocket, gRPC is more structured and efficient, but it can be harder to inspect manually, less browser-friendly without extra tools, and not as simple to test with basic tools like a browser or curl.


## No 9
How does the request-response model of REST APIs contrast with the bidirectional streaming capabilities of gRPC in terms of real-time communication and responsiveness?

REST APIs usually follow a unary model, where the client sends one request and waits for one response from the server. This works well for normal operations like fetching data or submitting forms, but it is less natural for real-time communication. gRPC supports bidirectional streaming, meaning the client and server can continuously send messages to each other over the same connection. This makes gRPC more responsive for real-time features like chat, live updates, monitoring, or multiplayer systems.

## No 10
What are the implications of the schema-based approach of gRPC, using Protocol Buffers, compared to the more flexible, schema-less nature of JSON in REST API payloads?

gRPC uses Protocol Buffers, which require a clear schema before services communicate. This makes data contracts stricter, easier to validate, and safer across different services, but changes must be managed carefully so clients and servers remain compatible. REST APIs often use JSON, which is more flexible and easier to read, but that flexibility can also lead to inconsistent data formats or runtime errors if fields are missing or have unexpected types.