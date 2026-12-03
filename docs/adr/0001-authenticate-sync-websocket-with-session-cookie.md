---
status: accepted
---

# Authenticate the Sync WebSocket with the Session Cookie

Clients sync on `/sync/<userId>`. The backend accepts a connection only if its `Origin` is an allowed web app origin and the Better Auth session cookie belongs to the User in the path. Otherwise TinyBase closes it with `1008`, and the client re-checks its Session and keeps reconnecting with backoff until the server confirms the Session has ended.

## Considered Options

- Query-string token: needs a token endpoint and leaks into logs. Browsers can't set WebSocket headers.

## Consequences

- The `Origin` check is required because browsers don't apply CORS to WebSockets.
- The Session is checked only on connect. User deletion closes the User's connections.
