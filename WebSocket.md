# WebSockets

Serve market data to internal clients over WebSocket.

### Implementation:
* Multiple WebSocket server instances for real-time and delayed data feeds.
* Authenticates clients (TBD)
* Manages client connections and maintains connection states.
* Stream market data to connected clients.
* Collects performance metrics, including latency.
