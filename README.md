# lux-l7

L7 reverse proxy: clients send the upstream target in-band (per request), the service validates policy, optionally authenticates, and forwards to allowed hosts. It is not a fixed ingress upstream list. Modes cover header-based targeting, path-based targeting, a static route table, and an optional CONNECT tunnel for raw TLS. Stateless single binary and container image.

## Requirements

- Go toolchain matching `version.txt` / the `go` line in `go.mod`
- Optional: Docker, for the image targets

## Quick start

**Docker** (images are published on git tags; tags are `X.Y.Z`, `X.Y.Z-<sha7>`, `latest`, and the same with a `-host` suffix for the file capability that binds ports below 1024 under `network_mode: host`):

```sh
docker pull venus-8/lux-l7:latest
docker run --rm -p 8080:8080 venus-8/lux-l7:latest
```

Local image build from this directory: `make docker` (then `make docker-host` for the `-host` variant).

**From source** (run commands from this directory):

```sh
cp .env.example test.env   # optional; gitignored; does not override real env
go run ./cmd/lux-l7
# or: make run
```

With no environment set, it listens on `:8080` in header mode with auth off — fine for a local run, not for a public exposure.

```sh
curl -H 'X-L7-Target-Host: example.com' http://localhost:8080/
```

Probes: `GET /healthz`, `GET /readyz`, `GET /version`.

## Configuration

Everything is environment variables. Nothing is required to start; blank values are treated as unset. Copy-paste defaults and comments: [`.env.example`](.env.example).

Common knobs:

| Variable | Role |
|---|---|
| `PROXY_MODE` | `header` (default), `path`, `route`, or `tunnel` |
| `LISTEN_ADDR` | Listen address; default `:8080` |
| `PROXY_AUTH_TOKEN` | Shared token; when set, clients send `X-L7-Proxy-Token` |
| `UPSTREAM_ALLOW_HOSTS` / `UPSTREAM_ALLOW_SUFFIXES` | Upstream allow lists |
| `UPSTREAM_ALLOW_PRIVATE` | Allow non-public upstream IPs when `true` |
| `ROUTES` | JSON route table for `route` mode |
| `TUNNEL_ADDR` / `TUNNEL_TLS_*` | CONNECT tunnel listener and certs |

Fail-fast: an invalid value exits at startup naming the variable. No hot reload (tunnel TLS cert pair excepted).

## Protocol (client contract)

- **Header mode:** `X-L7-Target-Host` (required), optional `X-L7-Target-Scheme`, optional `X-L7-Proxy-Token` when auth is on.
- **Path mode:** target encoded in the request path (`/h/...`).
- **Route mode:** upstream from `Host` + path via `ROUTES`; no `X-L7-*` routing headers.
- **Tunnel mode:** HTTP `CONNECT` on the tunnel listener.
- Proxy-generated errors set `X-L7-Proxy: 1` and a JSON body with an `error` code (`bad_target`, `unauthorized`, `forbidden`, `bad_gateway`, …). Upstream responses never carry that header.

## Make targets

- `make run` — `go run ./cmd/lux-l7`
- `make test` — `go test -race ./...`
- `make lint` — `golangci-lint run ./...`
- `make check` — `check-go-version`, `lint`, `test`, `vuln`
- `make docker` / `make docker-host` — local images `venus-8/lux-l7:local-<sha7>` (+ `-host`)

## License

MITNC-1.0 — see [`LICENSE`](LICENSE).
