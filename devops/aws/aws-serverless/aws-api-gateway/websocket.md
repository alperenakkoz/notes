# WebSocket APIs

**Amazon API Gateway WebSocket APIs** enable stateful, real-time, bidirectional communication between clients and backend services (e.g., chat apps, multiplayer games, live dashboards).

```text
Client ◀════════ Persistent WSS Connection ════════▶ API Gateway (tracks connectionId)
                                                          │
                         Incoming JSON (route key) ───────┤──────▶ Backend (Lambda / HTTP)
                                                          │
                         Backend push via @connections ◀──┘
```

---

## WebSocket API vs. REST / HTTP API

| Dimension | WebSocket API | REST / HTTP API |
| --- | --- | --- |
| **Connection State** | **Stateful** — persistent connection stays open until closed or timed out | **Stateless** — independent request-response pairs |
| **Communication Direction** | **Full-duplex** — both client and server can push messages independently at any time | **Client-initiated** — server only responds to client requests |
| **Routing Mechanism** | Evaluates a **route selection expression** on incoming JSON messages (e.g., `$request.body.action`) | Routes by HTTP method and URL path |
| **Server-to-Client Push** | Backend calls the **`@connections` API** with the client's unique `connectionId` | Not natively supported |

---

## Key Characteristics

* **Full-Duplex Communication**: Once connected, both client and server can push messages independently at any time.
* **Stateful Connections**: Connections remain open until closed or timed out; API Gateway assigns each client a unique `connectionId` so backends can push messages back via the `@connections` API.
* **Route-Based Messaging**: Incoming JSON messages are routed to backend integrations (such as AWS Lambda or HTTP endpoints) based on a route selection expression (e.g., `$request.body.action`).

---

## Predefined & Custom Routes

| Route Key | Trigger | Common Use Case |
| --- | --- | --- |
| **`$connect`** | Invoked when a new client initiates a WebSocket connection | Authenticate clients and persist `connectionId` (e.g., in DynamoDB) |
| **`$disconnect`** | Invoked when a client or server closes the connection | Clean up connection state and remove `connectionId` |
| **`$default`** | Catch-all route for messages that do not match any custom route key | Fallback handling or unknown-action error responses |
| **Custom Routes** | Matched via the route selection expression (e.g., `$request.body.action`) | Route application-specific actions (e.g., `sendMessage`) to dedicated integrations |

Source: [Working with WebSocket APIs in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api.html)
