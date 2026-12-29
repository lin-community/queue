# job-queue

Pure-Lin background job queue and orchestration engine with swappable `JobBroker` backends, priority scheduling, delayed & recurring cron jobs, deduplication locks, dead-letter management, bounded concurrent workers, and Prometheus exposition metrics.

## Features

- **`JobBroker` DIP Trait & 3 Real Adapters**:
  - `MemoryBroker`: Thread-safe (`sync.RwLock`) in-memory broker supporting all scheduling modes, TTL dedup, delayed promotion, retries, and DLQ (works across native, Linux, and `wasm32-wasi`).
  - `RedisBroker`: Protocol adapter built on `lin-community/redis` (`RESP2` wire command encoding for `SET ... PX ... NX` dedup locks, `HSET`/`HGET` job hashes, `ZADD`/`ZRANGEBYSCORE` delayed & priority sets, `RPUSH`/`LRANGE` DLQ) with `RedisCommandExec` DIP trait and `LiveRedisExecutor` (`HAS_NET`).
  - `SqlBroker`: Parameterized SQL adapter built on `lin-community/db` (`Postgres` `$1` / `Mysql` `?` / `Sqlite` `?` dialects) with DDL generator (`SchemaDdl()`).
- **Strict & Weighted Priority Queues**:
  - `QueueScheduleMode.StrictPriority`: Drains highest-priority queues first.
  - `QueueScheduleMode.WeightedPriority`: Deterministic weighted fair scheduling so lower-weight queues are never starved.
  - Within each queue, higher numeric `job.priority` runs before lower priority.
- **Delayed `RunAt` Jobs & `cron` Recurring Scheduler**:
  - Schedule jobs at future timestamps (`runAtMs` / `delayMs`) and promote due jobs via `PromoteScheduled(nowMs)`.
  - `RecurringScheduler` parses cron expressions (`lin-community/cron` on `HAS_THREADS`, built-in 5-field evaluator on `wasm32-wasi`) and enqueues due recurring jobs idempotently using per-slot `UniqueKey` locks.
- **`UniqueKey` Deduplication Lock with TTL**:
  - Prevents duplicate job submission while lock is unexpired; automatically reclaims expired locks.
- **Exponential Backoff Retry & Dead Letter Queue**:
  - Overflow-safe saturating exponential backoff with jitter; failed jobs retry up to `maxAttempts`, then transition to DLQ with `InspectDlq`, `ReplayDlq`, and `PurgeDlq`.
- **Bounded Worker Pool (`@file:When(BuildTarget.HAS_THREADS)`)**:
  - `WorkerPool` runs a bounded number of concurrent workers with per-job error isolation and graceful `Shutdown()` drain.
- **Prometheus Stats Snapshot**:
  - `QueueStats.FormatPrometheus(prefix)` renders Prometheus text exposition metrics (`# HELP` / `# TYPE` counters & gauges).

## Verification

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin test --no-cache .
lin bench .
```

## License

Apache-2.0
