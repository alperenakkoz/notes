# Websocket

* It supports **full‑duplex communication**: once a WebSocket connection is established, both client and server can send messages independently.
* It is **stateful** in the sense of the connection: the connection remains open over time (until closed or some timeout), and the server can send messages at arbitrary times.
* WebSocket APIs in API Gateway allow you to **route incoming messages based on message context**. You define _routes_, and messages are associated with route keys.
* There are **predefined routes** you get by default (or must define):
  1. `$connect` – what happens when a new client connects
  2. `$disconnect` – when client disconnects
  3. `$default` – if a message does not match any other custom route, or you want a catch‑all route

These features enable real‑time interactive applications (chat, game updates, live dashboards, etc.).
