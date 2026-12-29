# job-queue

English | [简体中文](README.zh-CN.md)

Pure-Lin background job queue and orchestration engine (`v0.1.0`, `Lin >= 0.22.0`) with swappable `JobBroker` backends, priority scheduling, delayed and recurring cron jobs, deduplication locks, dead-letter management, bounded concurrent workers, and Prometheus exposition metrics.

## Features

- **`JobBroker` DIP Trait & 3 Real Adapters**:
  - `MemoryBroker`: Thread-safe (`sync.RwLock`) in-memory broker supporting all scheduling modes, TTL dedup, delayed promotion, retries, and DLQ across native, Linux, and `wasm32-wasi`.
  - `RedisBroker`: Protocol adapter built on `lin-community/redis` (`RESP2` wire encoding for `SET ... PX ... NX` dedup locks, `HSET`/`HGET` job hashes, `ZADD`/`ZRANGEBYSCORE` delayed & priority sets, `RPUSH`/`LRANGE` DLQ) with `RedisCommandExec` DIP trait and `LiveRedisExecutor` (`HAS_NET`).
  - `SqlBroker`: Parameterized SQL adapter built on `lin-community/db` (`Postgres` `$1` / `Mysql` `?` / `Sqlite` `?` dialects) with DDL generator (`SchemaDdl()`).
- **Strict & Weighted Priority Queues**:
  - `QueueScheduleMode.StrictPriority`: Drains higher-weight queues completely before lower-weight queues.
  - `QueueScheduleMode.WeightedPriority`: Deterministic weighted fair round-robin so lower-weight queues are never starved.
  - Within each queue, higher numeric `job.priority` runs first.
- **Delayed `RunAt` Jobs & `cron` Recurring Scheduler**:
  - Schedule future jobs (`runAtMs` / `delayMs`) and promote due jobs via `PromoteScheduled(nowMs)`.
  - `RecurringScheduler` parses cron expressions (`lin-community/cron` on `HAS_THREADS`, built-in 5-field lock-free fallback on `!HAS_THREADS` / `wasm32-wasi`) and enqueues due jobs idempotently using per-slot `UniqueKey` locks.
- **`UniqueKey` Deduplication Lock with TTL**: Prevents duplicate submissions while the lock is unexpired and reclaims expired locks automatically.
- **Exponential Backoff Retry & DLQ**: Overflow-safe saturating exponential backoff with jitter; exhausted jobs transition to DLQ with `InspectDlq`, `ReplayDlq`, and `PurgeDlq`.
- **Bounded Worker Pool (`@file:When(BuildTarget.HAS_THREADS)`)**: `WorkerPool` runs a bounded number of concurrent workers with per-job error isolation and graceful `Shutdown()` drain.
- **Prometheus Stats Snapshot**: `QueueStats.FormatPrometheus(prefix)` renders Prometheus text exposition metrics (`HELP` / `TYPE` counters and gauges).

## Installation

Add `job-queue` to your `lin.toml` (requires `lin = ">=0.22.0"`):

```toml
[dependencies]
job_queue = { pkg = "lin-community/job-queue", version = ">=0.1.0" }
```

## Quick Start

```lin
import job_queue

let broker = job_queue.MemoryBroker.New()
let nowMs: I64 = 1700000000000

let job = job_queue.Job.New("job-1", "critical", "email.send", "{\"to\":\"dev@example.com\"}")
_ = try broker.Enqueue(job, nowMs)

let queues: List[job_queue.QueueWeight] = [
	job_queue.QueueWeight{ queue: "critical"; weight: 4 },
	job_queue.QueueWeight{ queue: "default"; weight: 1 },
]

match try broker.Dequeue(queues, .StrictPriority, nowMs) {
	.Some(item) => {
		try broker.Ack(item.id, nowMs + 10)
	}
	.None => {}
}

let stats = try broker.Stats(nowMs + 10)
let promText = stats.FormatPrometheus("app_jobs")
```

## Benchmarks

Verified on `Lin 0.22.0-dev` snapshot (native, commit `c3b948d`, measured with default compiler optimization settings):

| Benchmark | Time |
| --- | --- |
| `BenchJobQueueMemoryEnqueueDequeueAck` | `2.7 us` |
| `BenchJobQueueRedisWireEncode` | `3.2 us` |
| `BenchJobQueuePrometheusStatsFormat` | `2.4 us` |

## Cross-Target Support & Status

- Checked with zero warnings on `native --include-tests`, `x86_64-linux`, and `wasm32-wasi` (`WorkerPool` and `cron`-backed `RecurringScheduler` use `HAS_THREADS`; a built-in 5-field lock-free `RecurringScheduler` fallback runs on `!HAS_THREADS` / `wasm32-wasi`, and `LiveRedisExecutor` requires `HAS_NET`).
- Dependencies: `lin-community/cron` (`>=0.1.2`), `lin-community/db` (`>=0.2.0`), `lin-community/redis` (`>=0.2.4`).
- **Status / Honest Limits**: Unit, worker concurrency (`--race`), and scheduling tests pass (`4/4`). `RedisBroker` and `SqlBroker` are currently verified via offline protocol simulators and `MockDriver` rather than live external Redis/Postgres/MySQL servers.

## Verification

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin test --no-cache .
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
