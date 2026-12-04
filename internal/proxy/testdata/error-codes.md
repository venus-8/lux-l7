## Error codes

Authoritative list for the package test in this folder. When wire error codes
change, update this table in the same change as the handlers.

| `error` | Status | Modes | Meaning |
|---|---|---|---|
| `bad_target` | 400 | header, path, tunnel | Target host, port or scheme is missing or malformed, or `http` is disabled. |
| `unauthorized` | 401 | header, path | Missing or invalid `X-L7-Proxy-Token`. |
| `proxy_auth_required` | 407 | tunnel | Missing or invalid `Proxy-Authorization` (sets `Proxy-Authenticate`). |
| `forbidden` | 403 | header, path, tunnel | Host not allowed, port not allowed, or the resolved upstream address is not public. |
| `no_route` | 404 | route | No route matches host and path. |
| `method_not_allowed` | 405 | route, tunnel | Route mode: `CONNECT`. Tunnel: anything except `CONNECT` (sets `Allow: CONNECT`). |
| `body_too_large` | 413 | header, path, route | Request body above `UPSTREAM_MAX_BYTES`. |
| `bad_path` | 400 | route | A path segment is `.` or `..` (also percent-encoded). |
| `bad_hops` | 400 | route | `X-L7-Hops` is not an integer `>= 0`. |
| `loop_detected` | 508 | route | Incoming hops `>= ROUTE_MAX_HOPS`. |
| `upstream_timeout` | 504 | header, path, route, tunnel | Upstream dial or response timed out. |
| `bad_gateway` | 502 | header, path, route, tunnel | Any other upstream dial or transport failure. |
| `shutting_down` | 503 | tunnel | The proxy is draining. |
| `tunnel_capacity` | 503 | tunnel | `TUNNEL_MAX_CONNECTIONS` reached (sets `Retry-After: 1`). |
| `internal` | 500 | tunnel | The connection cannot be hijacked. |
