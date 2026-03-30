# Distributed Rate Limiter

A rate limiting service written in Go and backed by Redis. Your applications ask it over HTTP whether a request should be allowed. Because all state lives in Redis, any number of service instances can enforce the same limits.

- **Three algorithms:** token bucket, sliding window and fixed window, chosen per request
- **Atomic checks:** token bucket and sliding window run as Lua scripts inside Redis
- **No pre-registration:** each request carries its own key, limit and window
- **Fails open:** if Redis goes down while the service is running, requests are allowed
- **Operational basics:** health check, JSON logs, graceful shutdown and endpoints for inspecting state

> **Status:** Phase 1, the core service, is in place. Metrics, a dashboard and automated tests are not built yet. See [Limitations](#limitations) and [Roadmap](#roadmap).

## How it works

```mermaid
flowchart LR
    A[Your application] -->|POST /api/v1/ratelimit| B[Rate limiter instance 1]
    A -->|POST /api/v1/ratelimit| C[Rate limiter instance 2]
    B --> D[(Redis)]
    C --> D
```

The service makes the decision, and your application enforces it, for example by returning `429 Too Many Requests` to its own caller.

## Quick start

You need Go 1.24.5 or later, and Docker (or your own Redis on `localhost:6379`).

```bash
git clone https://github.com/correia-jilson/distributed-rate-limiter.git
cd distributed-rate-limiter

docker compose up -d redis
go run cmd/server/main.go
```

The server listens on port 8080. In another terminal, check a request:

```bash
curl -X POST http://localhost:8080/api/v1/ratelimit \
  -H "Content-Type: application/json" \
  -d '{"key": "user_123", "limit": 10, "window": 60}'
```

```json
{
  "allowed": true,
  "remaining": 9,
  "reset_time": 1767093240,
  "algorithm": "token_bucket",
  "tokens": 9
}
```

## API

### `POST /api/v1/ratelimit`

Checks a request against a limit and, if it is allowed, counts it.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | string | Yes | Who or what is being limited, such as a user ID, API key or IP address |
| `limit` | integer | Yes | Requests allowed per window, or the bucket's capacity |
| `window` | integer | Yes | Window length in seconds |
| `algorithm` | string | No | `token_bucket` (default), `sliding_window` or `fixed_window` |
| `tokens` | integer | No | Cost of this request, default 1. Only `token_bucket` uses it |

| Response field | Description |
| --- | --- |
| `allowed` | Whether the request should go ahead |
| `remaining` | Requests or tokens left |
| `reset_time` | Unix timestamp. For `fixed_window`, when the current window ends. For the others, simply the current time plus `window` |
| `retry_after` | Seconds to wait before retrying. Returned by `token_bucket` and `sliding_window` when a request is denied |
| `algorithm` | The algorithm used |
| `tokens` | Whole tokens left. Only for `token_bucket`, and omitted when zero |

**A denied request also returns `200 OK`, so check `allowed` rather than the status code:**

```json
{
  "allowed": false,
  "remaining": 0,
  "reset_time": 1767093240,
  "retry_after": 6,
  "algorithm": "token_bucket"
}
```

A missing field, a zero `limit` or `window`, or an unknown algorithm returns `400` with an `error` message.

### Other endpoints

| Endpoint | Description |
| --- | --- |
| `GET /health` | `200` when Redis is reachable, `503` when it is not |
| `GET /api/v1/bucket/:key` | Stored token bucket state for a key |
| `GET /api/v1/sliding/:key` | Requests stored in a key's sliding window |
| `GET /metrics` | Placeholder, returns no metrics yet |

## Choosing an algorithm

| | Token bucket | Sliding window | Fixed window |
| --- | --- | --- | --- |
| **Good for** | General API limits that should tolerate bursts | Strict limits | Simple, approximate limits |
| **Behaviour** | Refills steadily at `limit / window` tokens per second | Counts requests in the last `window` seconds | Counts requests per clock-aligned window |
| **Redis storage per key** | One small hash | One sorted-set entry per allowed request | One counter per window |
| **Atomic** | Yes | Yes | No |
| **Trade-off** | A full bucket can be spent at once | Memory grows with the limit | Up to twice the limit can pass around a window boundary |

Each algorithm keeps separate state, so the same `key` under two algorithms is counted twice, independently.

## Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `8080` | Port the server listens on |

The Redis connection is currently hardcoded to `localhost:6379`, with no password and database 0. To use another Redis, change `NewServer()` in `cmd/server/main.go`. The service exits at startup if it cannot reach Redis.

## Development

| Command | Description |
| --- | --- |
| `make run` | Run the server |
| `make build` | Build to `bin/server` |
| `make lint` | Run `golangci-lint`, which must be installed |
| `make deps` | Download and tidy modules |
| `make clean` | Remove build output |
| `./scripts/status.sh` | Show service, container and port status |

The `benchmark`, `migrate-up` and `migrate-down` targets refer to code that is not in the repository yet.

> **Warning:** `scripts/shutdown.sh` does more than stop the service. It also commits every change in your working tree, force-kills whatever is using port 8080, and shuts down any local Redis. To stop only this project, press `Ctrl+C` and run `docker compose down`.

### Project structure

```text
cmd/server/main.go      The whole service: routes, algorithms and Redis access
docker-compose.yml      Redis, plus PostgreSQL for planned features
makefile                Development commands
scripts/                Restart, shutdown and status helpers
web/                    Dependencies for the planned React dashboard
```

## Limitations

- **Fixed window can exceed its limit under concurrency.** It reads the counter and then increments it in separate steps. Use another algorithm when the limit must hold.
- **There is no authentication.** Anyone who can reach the service can use up or inspect any key, so keep it on a private network.
- **Negative numbers are not rejected.** A negative `tokens` value adds tokens to a bucket, even beyond its capacity.
- **Windows over one hour can reset early.** Token bucket and sliding window state expires after an hour without updates.
- **Failing open means no limiting while Redis is down.** Watch `/health` if that matters to you.

## Roadmap

- Automated tests and benchmarks
- Configurable Redis connection and file-based configuration
- Prometheus metrics and Grafana dashboards
- React dashboard
- More algorithms, such as leaky bucket

## More documentation

- [Installation guide](installation_guide.md)
- [Shutdown and restart guide](Stop_Restart_doc.md)
- [Phase 1 design notes](phase_1.md), which also cover planned features

## License

[MIT](LICENSE)