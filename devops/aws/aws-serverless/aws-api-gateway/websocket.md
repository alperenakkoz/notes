# WebSocket APIs

**Amazon API Gateway WebSocket APIs** enable stateful, real-time, bidirectional communication between clients and backend services (e.g., chat apps, multiplayer games, live dashboards).

## Key Characteristics

* **Full-Duplex Communication**: Once connected, both client and server can push messages independently at any time.
* **Stateful Connections**: Connections remain open until closed or timed out; API Gateway assigns each client a unique `connectionId` so backends can push messages back via the `@connections` API.
* **Route-Based Messaging**: Incoming JSON messages are routed to backend integrations (such as AWS Lambda or HTTP endpoints) based on a route selection expression (e.g., `$request.body.action`).

## Predefined Routes

1. **`$connect`**: Invoked when a new client initiates a WebSocket connection (ideal for authentication and storing `connectionId`).
2. **`$disconnect`**: Invoked when a client or server closes the connection (ideal for cleanup).
3. **`$default`**: Catch-all route for messages that do not match any custom route key.

Source: [Working with WebSocket APIs in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api.html)
