# URL Shortener (Go + Echo)

A small URL-shortening REST API written in Go. It stores short codes in MySQL through GORM, serves HTTP with [Echo v4](https://echo.labstack.com/), and runs as a [Cobra](https://github.com/spf13/cobra) CLI (`./main server`). A background scheduler checks the database health endpoint at a fixed interval.

## Features

- **Shorten a URL.** The short code is either generated or chosen by the caller:
  - Generated: SHA-256 of the URL, Base62-encoded, first 8 characters. The same URL always gets the same code.
  - Custom: 4–8 characters.
- **Resolve a short code** back to its original URL.
- **Health endpoints:** a liveness `HEAD /health` and a database `GET /db-health`.
- **DB health scheduler:** an in-process job that calls `/db-health` every `DB_HEALTH_INTERVAL` (default `10m`) and logs the result.
- **Admin endpoints** (`/migrate`, `/clear`), protected by a configurable header key.
- **Graceful shutdown** on `SIGINT` / `SIGTERM`, with a 5 s drain timeout.

> **Not implemented yet:**
> - Delete, update and list for short URLs are empty stubs in the controller, service and repository.
> - Redis is in `docker-compose.yml` and has a client in `internal/redis`, but the server does not connect to it (it is commented out in `internal/server/server.go`).

## Tech stack

| Concern       | Library                                                    |
|---------------|------------------------------------------------------------|
| Language      | Go 1.25.6                                                  |
| HTTP          | `github.com/labstack/echo/v4`                              |
| ORM / DB      | `gorm.io/gorm` + `gorm.io/driver/mysql` (MySQL)            |
| CLI           | `github.com/spf13/cobra`                                   |
| Validation    | `github.com/go-ozzo/ozzo-validation/v4`                    |
| Short codes   | `crypto/sha256` + `github.com/jxskiss/base62`              |
| Config        | `github.com/joho/godotenv` (auto-loads `.env`)             |
| Cache (unused)| `github.com/redis/go-redis/v9`                             |
| Tests         | `testing`, `testcontainers-go` (MySQL module)              |

## Project structure

```
.
├── main.go                     # Entry point → cmd.Execute()
├── cmd/
│   ├── root.go                 # Root cobra command (prints a usage hint)
│   └── server.go               # `server` command: HTTP server, scheduler, graceful shutdown
├── internal/
│   ├── server/                 # http.Server setup, dependency wiring, route registration
│   ├── controller/             # Echo handlers (request binding, validation, status codes)
│   ├── service/                # Business logic (short-code generation, duplicate check)
│   ├── repository/             # GORM data access for the `urls` table
│   ├── entity/                 # GORM model `Url`
│   ├── models/                 # Request/response DTOs and validation
│   ├── middleware/             # CustomAuth: header-key guard for admin routes
│   ├── database/               # MySQL connection, health, migration, clear
│   ├── scheduler/              # Periodic DB health checker
│   └── redis/                  # Redis client (currently not wired in)
├── Dockerfile                  # Multi-stage build (build → prod)
├── docker-compose.yml          # app + MySQL + Redis
├── Makefile                    # Dev commands
└── .air.toml                   # Live-reload config
```

**Request flow:** `routes.go` → `controller` → `service` → `repository` → GORM → MySQL. Everything is wired by hand in `server.NewServer()`.

## Prerequisites

- Go **1.25+**
- Docker with Compose (for the MySQL/Redis containers and the integration tests)
- Optional: [`air`](https://github.com/air-verse/air) for live reload. `make watch` offers to install it.

## Configuration

The app reads its configuration from environment variables. A `.env` file in the working directory is loaded automatically (`godotenv/autoload`), and `docker compose` reads the same file for variable substitution. `.env` and `*.env` are gitignored, so never commit real credentials.

| Variable             | Used by        | Description                                                                 |
|----------------------|----------------|-----------------------------------------------------------------------------|
| `PORT`               | app, compose   | HTTP port the server listens on                                             |
| `APP_ENV`            | compose        | Environment name (e.g. `local`); passed to the container, not read by code  |
| `DB_HOST`            | app            | MySQL host                                                                  |
| `DB_PORT`            | app, compose   | MySQL port. Compose also publishes MySQL on this host port                  |
| `DB_DATABASE`        | app, compose   | Database name                                                               |
| `DB_USERNAME`        | app, compose   | Database user                                                               |
| `DB_PASSWORD`        | app, compose   | Database password                                                           |
| `DB_ROOT_PASSWORD`   | compose        | MySQL root password for the container                                       |
| `DB_HEALTH_INTERVAL` | app            | Scheduler interval as a Go duration (`30s`, `10m`, `1h`). Default `10m`; an invalid value falls back to `10m` |
| `APP_KEY_HEADER`     | app            | Name of the header that carries the admin key (e.g. `X-App-Key`)            |
| `APP_KEY`            | app            | Admin key required on `/migrate` and `/clear`                               |
| `REDIS_ADDRESS`      | (unused)       | Redis `host:port`                                                           |
| `REDIS_USER`         | (unused)       | Redis username                                                              |
| `REDIS_PASS`         | (unused)       | Redis password                                                              |
| `REDIS_DB`           | (unused)       | Redis DB index (defaults to `0`)                                            |

Example `.env` for running the binary on your machine against the compose MySQL:

```dotenv
PORT=8080
APP_ENV=local

DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=url_shortener
DB_USERNAME=app_user
DB_PASSWORD=change-me
DB_ROOT_PASSWORD=change-me-too
DB_HEALTH_INTERVAL=10m

APP_KEY_HEADER=X-App-Key
APP_KEY=some-long-random-secret

REDIS_ADDRESS=localhost:6380
REDIS_PASS=
REDIS_DB=0
```

> **Running the app inside compose:** the app container reaches MySQL over the compose network, so set `DB_HOST=mysql_url_shortener` and `DB_PORT=3306` (MySQL listens on 3306 inside its container). Redis is published on host port `6380`; inside the network it is `redis_url_shortener:6379`.

> **Security:** `CustomAuth` compares the value of the `APP_KEY_HEADER` header with `APP_KEY`. If **both are empty**, the comparison is empty == empty and every request passes, which leaves `/migrate` and `/clear` open. Always set both.

## Getting started

### Option A: run locally, with the DB in Docker

```bash
git clone git@github.com:sun01822/url_shortener_using_golang_echo.git
cd url_shortener_using_golang_echo
cp <your-env-file> .env            # see Configuration above

docker compose up -d mysql_url_shortener redis_url_shortener
go mod download
make run                           # = go run main.go server
```

### Option B: run everything in Docker

```bash
make docker-run                    # builds the app image and starts app + MySQL + Redis
make docker-down                   # stops and removes the containers
```

### First run: create the table

There is **no automatic migration**. Call `/migrate` once after the server starts:

```bash
curl -H "X-App-Key: some-long-random-secret" http://localhost:8080/migrate
# {"message":"Migration successful"}
```

Use the header name and value from your `APP_KEY_HEADER` / `APP_KEY`.

## CLI

```bash
go build -o main main.go
./main            # prints: Please use command server. Like go run main.go server
./main server     # starts the HTTP server and the DB health scheduler
./main --help
```

On `SIGINT` / `SIGTERM` the server stops accepting connections and gives in-flight requests up to 5 seconds to finish. Then it stops the scheduler and exits. A second Ctrl+C forces the exit.

Server timeouts: read 10 s, write 30 s, idle 60 s.

## API reference

Base URL: `http://localhost:$PORT`. Every response is JSON.

| Method | Path                     | Auth        | Description                              |
|--------|--------------------------|-------------|------------------------------------------|
| GET    | `/`                      | none        | Hello-world check                        |
| HEAD   | `/health`                | none        | Liveness probe (always 200)              |
| GET    | `/db-health`             | none        | Pings MySQL                              |
| GET    | `/migrate`               | admin key   | Creates the `urls` table if missing      |
| GET    | `/clear`                 | admin key   | Soft-deletes every URL                   |
| POST   | `/api/v1/shorten`        | none        | Create a short code                      |
| GET    | `/api/v1/shorten/:code`  | none        | Look up the original URL for a code      |

Global middleware: request logger, panic recovery and CORS. CORS allows any `http://` or `https://` origin with credentials; methods `GET, POST, PUT, DELETE, OPTIONS, PATCH`; headers `Accept, Authorization, Content-Type, X-CSRF-Token`.

### `GET /`

```json
200 {"message": "Hello World"}
```

### `HEAD /health`

Returns `200` with no body. Use it for load balancer and uptime monitors.

### `GET /db-health`

Always returns HTTP `200`. Check the `status` field:

```json
{"status": "healthy"}
{"status": "unhealthy", "error": "dial tcp ...: connection refused"}
```

### `GET /migrate` and `GET /clear` (admin)

Both require the header `<APP_KEY_HEADER>: <APP_KEY>`.

| Status | Body                                                                         |
|--------|------------------------------------------------------------------------------|
| 200    | `{"message":"Migration successful"}` / `{"message":"Clear all url successful"}` |
| 403    | `{"message":"Has no permission to operate"}`                                 |
| 500    | `{"error":"..."}`                                                            |

`/clear` does not delete rows. It sets `deleted_at = NOW()` on every row.

### `POST /api/v1/shorten`

Request:

```json
{
  "original_url": "https://example.com/some/long/path",
  "custom_short_url": "mycode"
}
```

| Field              | Rules                                                                 |
|--------------------|-----------------------------------------------------------------------|
| `original_url`     | Required. Must be a valid URL. Stored as `VARCHAR(255)`               |
| `custom_short_url` | Optional. 4–8 characters. If omitted, an 8-character code is generated |

```bash
curl -X POST http://localhost:8080/api/v1/shorten \
  -H "Content-Type: application/json" \
  -d '{"original_url":"https://example.com/some/long/path"}'
```

| Status | Body                                                                                                   |
|--------|--------------------------------------------------------------------------------------------------------|
| 201    | `{"short_url":"3kTMd9aQ","created_at":"2026-01-01T10:00:00Z","created_by":"system","status":"success"}` |
| 400    | `{"error":"Invalid request"}` (bad JSON) or a validation message, e.g. `{"error":"original_url: must be a valid URL."}` |
| 500    | `{"error":"Url already exists"}`: the code is taken. Generated codes are deterministic, so shortening the same URL twice also returns this |

### `GET /api/v1/shorten/:code`

```bash
curl -i http://localhost:8080/api/v1/shorten/3kTMd9aQ
```

| Status | Body                                                       |
|--------|------------------------------------------------------------|
| 308    | `{"original_url":"https://example.com/some/long/path"}`    |
| 400    | `{"error":"Invalid short URL code"}`: the code is shorter than 4 chars |
| 404    | `{"error":"Url not found"}`                                |

> The success response uses status `308` but sends the URL in the JSON body, **not** in a `Location` header. Browsers will not follow it automatically, so clients must read `original_url` and redirect themselves.

## Data model

Created by `GET /migrate` (`internal/database/database.go`). It mirrors `internal/entity/url.go`:

```sql
CREATE TABLE IF NOT EXISTS urls (
  id           BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
  original_url VARCHAR(255) NOT NULL,
  short_url    VARCHAR(8)   NOT NULL UNIQUE,
  created_at   TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at   TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  deleted_at   TIMESTAMP    NULL
);
```

Rows are soft-deleted (`deleted_at`). Lookups ignore deleted rows.

## DB health scheduler

`internal/scheduler` starts in a goroutine together with the server:

1. Runs one check immediately, then one every `DB_HEALTH_INTERVAL` (default `10m`).
2. Each check sends `GET http://localhost:$PORT/db-health` with a 5 s timeout.
3. Logs `database is live` when the response is `200` with `status == "healthy"`, and logs an error otherwise.
4. Stops when the server shuts down.

## Make targets

| Target             | What it does                                                  |
|--------------------|---------------------------------------------------------------|
| `make all`         | `build` + `test`                                              |
| `make build`       | `go build -o main main.go`                                    |
| `make run`         | `go run main.go server`                                       |
| `make watch`       | Live reload with `air` (offers to install it if missing)      |
| `make test`        | `go test ./... -v` (needs Docker, see Testing)                |
| `make itest`       | Integration tests for `internal/database` (needs Docker)      |
| `make docker-run`  | `docker compose up --build`: app + MySQL + Redis              |
| `make docker-down` | `docker compose down`                                         |
| `make clean`       | Removes the `main` binary                                     |

## Testing

```bash
make test     # all packages
make itest    # database package only
```

The `internal/database` tests start a throwaway **`mysql:8.0.36` container via testcontainers**, so Docker must be running for `make test` and `make itest`.

Tests that run without Docker:

```bash
go test ./internal/scheduler/... ./internal/server/...
```

| Package              | Covers                                                        |
|----------------------|---------------------------------------------------------------|
| `internal/database`  | `New`, `Health`, `Close` against a real MySQL container       |
| `internal/scheduler` | `checkDB` with healthy/unhealthy/non-200 responses, connection errors, `DB_HEALTH_INTERVAL` parsing |
| `internal/server`    | `HelloWorldHandler`                                           |

## Deployment

The `Dockerfile` is a two-stage build:

1. **build** (`golang:1.25.6-alpine`): downloads modules and runs `go build -o main main.go`.
2. **prod** (`alpine:3.20.1`): copies only the binary and runs `./main server`.

```bash
docker build --target prod -t url-shortener .
docker run --env-file .env -p 8080:8080 url-shortener
```

When the app runs in a container, `DB_HOST` must be reachable from inside the container (`localhost` won't work), the `-p` mapping must match `PORT`, and values in `--env-file` must not be quoted.

After the first deploy, call `/migrate` once with the admin key.
