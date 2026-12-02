# Pro URL Shortener API

A production-ready URL shortener REST API built with **FastAPI**, **PostgreSQL**, and **SQLAlchemy 2.0**. Designed with real-world backend engineering practices including structured logging, collision-safe code generation, atomic DB operations, and Docker-based deployment.

## Tech Stack

- **FastAPI** — async-capable Python web framework with automatic OpenAPI docs
- **PostgreSQL** — relational database with index-optimized short code lookups
- **SQLAlchemy 2.0** — ORM with modern `Mapped` type annotations
- **Alembic** — database migration management
- **Pydantic v2** — request/response validation and settings management
- **Docker + Docker Compose** — containerized local development

## Features

- Shorten any valid URL to a 6-character alphanumeric code
- Redirect with atomic click tracking (race-condition safe)
- Per-URL analytics endpoint
- Deactivate URLs without deleting them (soft delete pattern)
- Real health check that verifies DB connectivity
- Structured logging across all layers
- Environment-aware configuration (dev/staging/production)

## Project Structure

```
app/
├── api/
│   └── routes.py        # All endpoints
├── core/
│   └── config.py        # Settings via pydantic-settings
├── db/
│   └── session.py       # Engine, session, Base
├── models/
│   └── url.py           # SQLAlchemy URL model
├── schemas/
│   └── url.py           # Pydantic request/response schemas
└── main.py              # App factory, middleware, lifespan
alembic/                 # Database migrations
docker-compose.yml
Dockerfile
requirements.txt
```

## Load Testing & Database Bottleneck Analysis (Locust)

Two runs bracket the investigation: the original high-load Locust run, and a
controlled rerun with database-level instrumentation.

| Metric | Original run (2026-07-06) | Instrumented rerun (2026-11-12) |
| :--- | :--- | :--- |
| **Total Requests** | `15,299` | `15,000` |
| **Throughput** | `135.17 RPS` | `90.93 RPS` avg (`103.20` peak) |
| **Failure Rate** | `0.00%` (0 failures) | `0.00%` (0 failures) |
| **Median Latency** | `3,400 ms` | `1,200 ms` |
| **P99 Latency** | `7,400 ms` | `2,900 ms` |
| **Max Latency** | `8,648 ms` | `4,352 ms` |

- **The problem was latency, not errors.** The original run completed 15,299
  requests with zero HTTP failures, but median latency was 3.4 s and P99 was
  7.4 s. Nothing was failing; everything was queueing below the HTTP layer.
- **Profiling went to PostgreSQL, not to guesswork.** The rerun sampled
  `pg_stat_activity` and Docker stats 39 times (`pool_monitor.csv`) and captured
  157 wait-event samples (`diagnostics/wait_events.csv`). Of 1,049
  active-session samples, **900 were `Lock/transactionid`**; only 62 were CPU.
- **Root cause:** every redirect executes `url_entry.clicks += 1; db.commit()`
  ([`app/api/routes.py:85-87`](app/api/routes.py)), so all redirects serialize
  on an `UPDATE` of the same row. That row lock is the dominant measured
  blocker.
- **Pool caveat:** the pool did reach its 30-connection ceiling (32 total
  sessions, 24 active), but no `QueuePool` timeout or 5xx occurred and checkout
  wait time was not measured. The evidence therefore does **not** prove
  pool-checkout starvation; it shows pool saturation was investigated while
  row-level lock contention was the dominant measured wait.

Full write-ups: [`reports/2026-07-06/README.md`](reports/2026-07-06/README.md)
(original run and its limits) and [`reports/2026-11-12/README.md`](reports/2026-11-12/README.md)
(pool monitor, wait-event analysis, environment, reproduction commands).
Claim-by-claim mapping to artifacts: [`reports/EVIDENCE.md`](reports/EVIDENCE.md).

## Getting Started

### 1. Clone and configure

```bash
git clone https://github.com/saifu8nnn/URL_Shortner.git
cd URL_Shortner
cp .env.example .env
# Edit .env with your values
```

### 2. Start with Docker Compose

```bash
docker compose up --build
```

### 3. Run migrations

```bash
docker compose exec api alembic upgrade head
```

### 4. Access the API

- Swagger UI: http://localhost:8000/docs
- Health check: http://localhost:8000/health

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/shorten` | Create a short URL |
| `GET` | `/api/v1/r/{short_code}` | Redirect to original URL |
| `GET` | `/api/v1/analytics/{short_code}` | Get click analytics |
| `PATCH` | `/api/v1/{short_code}/deactivate` | Deactivate a URL |
| `GET` | `/health` | Server + DB health check |

## Example Usage

```bash
# Shorten a URL
curl -X POST http://localhost:8000/api/v1/shorten \
  -H "Content-Type: application/json" \
  -d '{"original_url": "https://github.com/saifu8nnn"}'

# Response
{
  "id": 1,
  "original_url": "https://github.com/saifu8nnn",
  "short_code": "aB3xYz",
  "short_url": "http://localhost:8000/api/v1/r/aB3xYz",
  "clicks": 0,
  "is_active": true,
  "created_at": "2026-04-24T10:00:00Z"
}

# Get analytics
curl http://localhost:8000/api/v1/analytics/aB3xYz
```

## Performance Benchmark

The repository includes a reproducible Locust benchmark that stops after exactly
15,000 HTTP request attempts (it does not rely on `--run-time`). The workload is
the same as `locustfile.py`: `GET /api/v1/r/enqLbP` (weight 2, expects 302) and
`GET /health` (weight 1, expects 200), with a 1-3 s wait time.

```bash
docker compose up -d --build
python -m locust -f locustfile_15000.py --headless \
  --host http://127.0.0.1:8000 --users 300 --spawn-rate 30 \
  --csv reports/urlshortener_15000 --csv-full-history \
  --html reports/urlshortener_15000.html --stop-timeout 60
```

Use `scripts/monitor_pool.py` in a separate process to sample PostgreSQL
connections and container CPU/memory while the test runs. Distributed worker
mode is not supported by the exact-request counter.

The latest results, including the aggregate statistics, connection-pool
observations and reproduction steps, are in
[`reports/2026-11-12/README.md`](reports/2026-11-12/README.md).