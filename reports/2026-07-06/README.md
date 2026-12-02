# Locust benchmark — 2026-07-06 (original run)

This is the original high-load Locust run behind the "15,000+ requests / 135.17
req/s / 0 % errors" figures. The HTML and CSV files are included here
unmodified, so the numbers can be checked instead of taken on trust.

It is published as **historical evidence**, not as a controlled benchmark. In
particular, it is the run that exposed the latency problem, so its P99 is high
on purpose.

## Recorded results

Taken verbatim from the `Aggregated` row of `locust_15299_requests.csv` and the
embedded `templateArgs` in `locust_15299.html`.

| Metric | Result |
|---|---|
| Total requests | **15,299** |
| Failed requests | **0** |
| Error rate | **0.00 %** |
| Duration | 1 m 53 s (16:45:57 → 16:47:50 UTC) |
| Throughput | **135.17 req/s** |
| Median response time | **3,400 ms** |
| Average response time | **3,676.43 ms** |
| P95 response time | **7,000 ms** |
| P99 response time | **7,400 ms** |
| Maximum response time | **8,648.39 ms** |
| Host | `http://localhost:8000` |
| Connection exceptions | 0 |
| Application 5xx responses | 0 |

Per endpoint:

| Endpoint | Requests | Failures | Median | P95 | P99 | Max | req/s |
|---|---:|---:|---:|---:|---:|---:|---:|
| `GET /api/v1/r/enqLbP` | 10,097 | 0 | 5,300 ms | 7,100 ms | 7,500 ms | 8,648.39 ms | 89.21 |
| `GET /health` | 5,202 | 0 | 2,600 ms | 3,600 ms | 3,900 ms | 4,273.95 ms | 45.96 |

`locust_15299_failures.csv` and `locust_15299_exceptions.csv` are header-only:
zero requests failed at the HTTP layer even though the tail latency was severe.

## Limits

- The HTML report stores duration, host, start/end time and statistics, but **not**
  the Locust user count or spawn rate. Those are therefore not stated here
  rather than guessed.
- The report does not record the machine, Python/Locust version, database host,
  or SQLAlchemy pool settings in effect. Those are unknown for this run.
- No database or pool instrumentation was captured during this run. That
  evidence comes from the separate, controlled rerun in
  [`reports/2026-11-12/`](../2026-11-12/README.md).
- Because the load profile is unrecorded, this run is **not** directly
  comparable to the 2026-11-12 rerun. It proves what was measured, not that two
  runs had identical conditions.

## What this run establishes

1. The service handled **15,299 requests with zero failures**.
2. Throughput reached **135.17 req/s**.
3. Under that load, tail latency was severe: **P99 7.4 s**, median **3.4 s**.
4. The slowdown was latency, not errors — nothing was failing, everything was
   queueing. That is the signature of contention somewhere below the HTTP layer,
   which is what the 2026-11-12 instrumentation then investigated.

## Files

| File | Contents |
|---|---|
| `locust_15299.html` | Original Locust HTML report, unmodified |
| `locust_15299_requests.csv` | Aggregate + per-endpoint statistics |
| `locust_15299_failures.csv` | Failure table (header only) |
| `locust_15299_exceptions.csv` | Exception table (header only) |
