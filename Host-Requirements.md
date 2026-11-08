# 📏 Host requirements & scaling to a large fleet

*Sizing debcontrol's own host (web, worker, beat, Postgres, Redis) — for the
managed machines see [Machine Requirements](Machine-Requirements).*

Load grows with **fleet size** (rows, Celery tasks, SSH concurrency) and
**concurrent admins** (every open tab polls every 20–60 s). A few dozen
machines and one admin run fine on the defaults.

## 📊 Quick reference

At default intervals (facts, packages, services and update checks every
10 min, monitoring every 2 min, reachability every minute) and 90-day
retention:

| Fleet | vCPU | RAM | Postgres storage | What to change |
|---|---|---|---|---|
| ≤ 100 | 2 | 4 GB | 1–2 GB | nothing |
| 100–500 | 4 | 8 GB | 5–8 GB | raise `DB_POOL_SIZE`/`DB_MAX_OVERFLOW`; above ~200 machines lengthen the facts interval or add a worker |
| 500–1 500 | 4–8 | 8–16 GB | 15–22 GB | plus reachability concurrency and [database tuning](#database-tuning) |
| 1 500–5 000+ | 8–16 | 16–32 GB | 50–70 GB+ | plus database tuning, several workers, shorter monitoring retention / downsampling; consider TimescaleDB |

Monitoring history dominates storage at every real scale.

## 🧮 The math

The intervals, timeouts and concurrency below are set in **Settings →
Checks & retention** (the names are the old environment-variable names).

**1. The reachability sweep must fit inside its interval.** It checks every
machine with a bounded concurrency (default 20); worst case every machine
times out:

```
sweep ≈ ceil(machines / concurrency) × SSH_CONNECT_TIMEOUT
concurrency ≥ machines × SSH_CONNECT_TIMEOUT / (REACHABILITY_CHECK_INTERVAL_SECONDS × 2)
```

2 000 machines, 10 s timeout, 60 s interval → concurrency ≈ 170 (use 200).

**2. Workers must keep up with the fan-out.** Five sweeps enqueue one task
per machine every facts interval, and monitoring one per machine every
monitoring interval:

```
tasks/hour ≈ 5 × machines × 3600 / FACTS_REFRESH_INTERVAL_SECONDS
           + machines × 3600 / MONITORING_INTERVAL_SECONDS
capacity/hour ≈ worker replicas × concurrency × 3600 / avg_task_seconds
```

One worker (`CELERY_WORKER_CONCURRENCY=10`, ~3 s per task) handles about
12 000 tasks/hour — comfortable up to roughly 200 machines at default
intervals. Beyond that, lengthen intervals (also per machine: **Machine →
Settings → Overwrite check intervals**) or scale out:

```bash
docker compose up -d --scale worker=3
```

Never scale `beat` beyond one.

`CELERY_WORKER_CONCURRENCY` is the *maximum*: the worker grows to it only
while jobs wait and shrinks to `CELERY_WORKER_MIN_CONCURRENCY` (default 2)
when quiet — see [Worker memory](#worker-memory).

**3. Database connections.** Postgres `max_connections` (default 100) must
exceed

```
DB_POOL_SIZE + DB_MAX_OVERFLOW          (web, default 10 + 20)
+ worker replicas × concurrency          (NullPool: one per running task)
+ a few for beat, migrate and psql
```

With the default web pool and one worker that is 30 + 10 + a few, well
under 100. `POSTGRES_MAX_CONNECTIONS` in `.env` raises the limit of the
bundled database (see the table below); each connection costs a few MB
of RAM, so raise it with the need, not "just in case".

## Worker memory

Each worker child process costs roughly 100–150 MB resident, much of it
shared with its siblings (see [Architecture](Architecture#worker-memory-few-children-shared-pages-recycling)
for why). Expect about **250–400 MB** for an idle worker and up to
**~1 GB** while all 10 children are busy. The knobs, all in `.env`
(`docker compose up -d` applies them):

| Variable | Default | What it does |
|---|---|---|
| `CELERY_WORKER_CONCURRENCY` | 10 | Most jobs at once (children). Raise for a big fleet (math above). |
| `CELERY_WORKER_MIN_CONCURRENCY` | 2 | Children kept while idle. Set equal to the maximum for a fixed pool (no start-up delay for a burst, more idle RAM). |
| `CELERY_WORKER_MAX_TASKS_PER_CHILD` | 200 | Replace a child after this many jobs. `0` = never. |
| `CELERY_WORKER_MAX_MEMORY_PER_CHILD_MB` | 400 | Replace a child once a job leaves it above this. `0` = never. |

On a small host lower `CELERY_WORKER_CONCURRENCY` to 4–6 (a fleet of a
few dozen machines rarely has more jobs at once); with the AI assistant
in heavy use keep the memory limit at 400 or above, since a child that
loaded an AI SDK is ~110 MB bigger.

## Database tuning

The bundled PostgreSQL and TimescaleDB read the same `POSTGRES_*`
variables from `.env`, active from the first start, with defaults sized
for **about 100 machines** on a modest host; autovacuum runs more often
than stock (scale factors 0.05 / 0.02) so the nightly purges don't leave
dead rows behind. Change a value in `.env`, then `docker compose up -d`
(the database restarts with it). With your own PostgreSQL set the same
parameters in its `postgresql.conf`.

Rough values per fleet (at default intervals; the database's share of
the host's RAM in the first row):

| Variable (PostgreSQL setting) | ~100 (default) | ~500 | ~1 000 | ~5 000 |
|---|---|---|---|---|
| RAM for the database | ~1 GB | 2–4 GB | 4–8 GB | 16–32 GB |
| `POSTGRES_SHARED_BUFFERS` (`shared_buffers`, ~25 % of it) | 256MB | 1GB | 2GB | 6GB |
| `POSTGRES_EFFECTIVE_CACHE_SIZE` (`effective_cache_size`, ~75 %) | 768MB | 3GB | 6GB | 18GB |
| `POSTGRES_WORK_MEM` (`work_mem`) | 8MB | 16MB | 16MB | 32MB |
| `POSTGRES_MAINTENANCE_WORK_MEM` (`maintenance_work_mem`) | 128MB | 256MB | 512MB | 1GB |
| `POSTGRES_MAX_CONNECTIONS` (`max_connections`) | 100 | 100 | 150 | 300 |
| `DB_POOL_SIZE` / `DB_MAX_OVERFLOW` (web) | 10 / 20 | 15 / 30 | 20 / 40 | 30 / 60 |
| worker replicas × `CELERY_WORKER_CONCURRENCY` | 1 × 10 | 2 × 10 | 3 × 10 | 6–8 × 20 |
| TimescaleDB: `TIMESCALEDB_MAX_BACKGROUND_WORKERS` | 4 | 4 | 8 | 16 |
| TimescaleDB: `TIMESCALEDB_MAX_WORKER_PROCESSES` (`max_worker_processes`) | 16 | 16 | 24 | 32 |

How the numbers come about, to adjust for your host:

- **`max_connections`** ≥ `DB_POOL_SIZE + DB_MAX_OVERFLOW` + worker
  replicas × concurrency + ~10 (beat, migrate, psql). Re-check whenever
  you add workers.
- **`shared_buffers`** about a quarter of the RAM the database may use,
  **`effective_cache_size`** about three quarters (it only tells the
  planner how much the OS caches; it allocates nothing).
- **`work_mem`** is per sort/hash per query, so it multiplies with
  connections: keep `work_mem × max_connections` well under the
  database's RAM.
- **`maintenance_work_mem`** speeds up autovacuum and index builds
  (migrations); up to ~1GB helps on big tables.
- **TimescaleDB background workers** run its compression and retention
  jobs; `max_worker_processes` must cover them plus PostgreSQL's own
  parallel workers (8) and a few spare.
- Disk: SSD/NVMe. The database is mostly writes (samples) and big
  deletes or chunk drops at night; see [Disk growth](#-disk-growth).

Signs it needs more: `SELECT count(*) FROM pg_stat_activity;` close to
`max_connections`; slow pages with nothing failing; autovacuum constantly
running on the sample tables (`pg_stat_user_tables.last_autovacuum`).

## 💾 Disk growth

- **`machine_monitoring_samples`** — the big one: ~720 rows per machine per
  day at 2-minute sampling (~1 GB/day per 10 000 machines). Use
  **downsampling** first (Settings → Checks & retention → Monitoring,
  default: after 7 days keep one sample per 60 min — charts already
  average old data), then shorter retention (also per machine). On
  TimescaleDB the history is also compressed after 7 days, typically to
  a fifth or less of its size
  ([Installation](Installation#-what-runs-compose-profiles)).
- **`machine_update_runs`** — up to ~200 KB of output per run; frequent
  scheduled updates add up. Retention in Settings → Checks & retention
  (default 90 days).
- **`machine_packages`** — replaced on each refresh, ~100–250 KB per
  machine.
- The audit log grows with activity, not fleet size, and has its own
  retention ([Audit Log](Audit-Log)).
- Every retention purge deletes in batches of 5 000 rows, each its own
  transaction (since 0.127.0), so a first purge after shortening retention
  never holds one huge lock. The sample tables have BRIN indexes on their
  time column and time-ordered UUIDv7 keys for new rows.

## 🚦 Signs you're under-provisioned

- Sweeps overlap in the worker logs → raise reachability concurrency or
  add workers.
- Facts/updates lag behind their interval → add workers or lengthen the
  interval.
- Pages slow with nothing failing → compare `SELECT count(*) FROM
  pg_stat_activity;` with `max_connections`; raise the pool and the limit
  together.
- `pg_data` (or `ts_data`) growing fast → check monitoring and update-run retention.

## 🖧 Network

Bandwidth is negligible. What needs headroom is concurrent outbound SSH
from `worker` (replicas × concurrency). Periodic checks reuse one open
connection per machine (Machine Management → *Keeping the journal quiet*),
so steady-state logins stay low.
