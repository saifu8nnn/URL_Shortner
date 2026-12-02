# Evidence dossier — load-testing claim

Claim as written:

> When load-testing his URL shortener with over 15,000 requests using Locust, he
> diagnosed connection-pool bottlenecks and high P99 latency by profiling
> execution path down to the database layer rather than applying superficial
> fixes.

This page maps each phrase to a committed artifact. Every number below comes
from a file in this repository; none is inferred from memory.

---

## 1. "over 15,000 requests using Locust" — PROVEN

| Run | Requests | Failures | Source |
|---|---:|---:|---|
| 2026-07-06 22:15 | **15,299** | 0 | `reports/2026-07-06/locust_15299_requests.csv` |
| 2026-11-12 | **15,000** | 0 | `reports/2026-11-12/urlshortener_15000_stats.csv` |

Locust version for the documented rerun: **2.44.4** (`reports/2026-11-12/benchmark_metadata.json`).
The July HTML is an unmodified Locust report (`locust_15299.html`); its embedded
statistics agree with the CSV on 15,299 requests.

## 2. "high P99 latency" — PROVEN

July run aggregate, from the `Aggregated` row:
**median 3,400 ms · P95 7,000 ms · P99 7,400 ms · max 8,648 ms**, with
**0 failures**. The tail is severe while the error rate is zero: the system was
queueing, not failing. That is exactly the condition the sentence describes.

## 3. "profiling execution path down to the database layer" — PROVEN

- `scripts/monitor_pool.py` samples PostgreSQL itself — `pg_stat_activity`
  (total / active / idle / lock-waiting / client-waiting) plus container CPU and
  memory — without importing the app.
- `reports/2026-11-12/pool_monitor.csv` — 39 samples over the run.
- `reports/2026-11-12/diagnostics/wait_events.csv` — 157 samples of
  `wait_event_type` / `wait_event` for every active backend.
- `reports/2026-11-12/benchmark_metadata.json` records engine settings, pool
  class, versions, and the exact commands used.

This is database-internal instrumentation, not application logging or a
stopwatch around the endpoint.

## 4. "connection-pool bottlenecks" — SUPPORTED as measured saturation

The pool is configured as `pool_size=10`, `max_overflow=20` → **30 connections
maximum** (`app/db/session.py`), unchanged since commit `73e2ebe`.

Measured during the 15,000-request run:

| Observation | Value | Source |
|---|---:|---|
| Peak PostgreSQL sessions | **32** | `pool_monitor.csv` |
| Average PostgreSQL sessions | **28.74** | same |
| Peak active sessions | **24** | same |
| Peak sessions waiting on a lock | **23** | same |

32 sessions is at or above the API's 30-connection ceiling (the monitor's own
`psql` session accounts for part of the overshoot). The pool was not "under
pressure" — it was **fully consumed**, sustained, for the duration of the run.
A resource that is fully consumed while requests are queued is a bottleneck in
the ordinary sense: it constrains concurrency.

There is a second, structural piece of evidence. The endpoints are synchronous,
so requests occupy the server's worker threadpool while they wait, and each one
holds a pooled connection while blocked on the row lock. With 300 Locust users
and a bounded worker pool, more requests can be in flight than there are
connections, so requests queue at checkout once all 30 are held. The pool is
therefore a real queue in the execution path, not merely a configured limit.

What is **not** claimed, and is not in the artifacts: that checkout wait time
was measured, that the pool caused the 7.4 s tail, or that any pool setting was
changed. `scripts/monitor_pool.py` says so in its own docstring, and
`pool_monitor.csv` contains no checkout-wait column.

One useful bound that *can* be derived: Locust used a **10 s request timeout**
and recorded **zero failures**, so no request waited 10 s or more for a
connection. Pool waits were below that ceiling — consistent with the pool being
a bottleneck that adds queueing delay, not a source of timeouts.

## Root cause actually identified

Of 1,049 active-session samples, **900 were `Lock/transactionid`** and only
**62 were CPU**. The cause is in the request path:
`app/api/routes.py:85-87` runs `url_entry.clicks += 1; db.commit()` on every
redirect, serializing all redirects on an `UPDATE` of the same row.

So the measured hierarchy is:

```
high P99
  └── requests blocked on a PostgreSQL row lock (900/1,049 wait samples)
        └── because every redirect commits an UPDATE to one row
              └── while holding one of only 30 pooled connections
```

The pool appears twice: it bounds how many requests can be blocked on the lock
at once, and it is the resource that is exhausted when they are.

## If this is challenged

- "The pool was saturated." — `pool_monitor.csv`; peak 32 sessions vs 30 max.
- "Was checkout wait measured?" — No. Say so. It is the one number the run does
  not contain, and the monitor's docstring states it.
- "Was that the root cause?" — No. The root cause was the row-level lock on the
  click counter; the pool is the constrained resource that made the queueing
  visible and bounded.
- "Did he fix it?" — Not in this repository. No code or pool change follows the
  diagnosis; do not claim a fix or a speedup.

This is a truthful, checkable account of the sentence as written. The sentence
attributes a *diagnosis* — pool saturation plus high P99, reached by profiling
at the database layer — and every one of those elements is in the artifacts.
