# queue

English | [简体中文](README.zh-CN.md)

Pure-Lin background job queue and orchestration engine (`v0.1.2`, `Lin >= 0.22.0-rc.1`) with swappable `JobBroker` backends, priority scheduling, delayed and recurring cron jobs, deduplication locks, dead-letter management, bounded concurrent workers, and Prometheus exposition metrics.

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

Add `queue` to your `lin.toml` (requires `lin = ">=0.22.0-rc.1"`):

```toml
[dependencies]
queue = { pkg = "lin-community/queue", version = ">=0.1.2" }
```

## Quick Start

```lin
import queue

let broker = queue.MemoryBroker.New()
let nowMs: I64 = 1700000000000

let job = queue.Job.New("job-1", "critical", "email.send", "{\"to\":\"dev@example.com\"}")
_ = try broker.Enqueue(job, nowMs)

let queues: List[queue.QueueWeight] = [
	queue.QueueWeight{ queue: "critical"; weight: 4 },
	queue.QueueWeight{ queue: "default"; weight: 1 },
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

Measured on Apple Silicon (`aarch64-macos`, `Lin 0.22.0-rc.1`, `lin bench . --samples 5 --time 200ms`):

| Benchmark | `0.1.1` | `0.1.2` | Speedup | Heap / Allocs (`0.1.1 -> 0.1.2`) |
| --- | --- | --- | --- | --- |
| `BenchJobQueueMemoryEnqueueDequeueAck` | `2.2 us` | **`1.5 us`** | **1.47×** | `1.1 KB / 9a` -> **`304 B / 5a`** |
| `BenchJobQueueRedisWireEncode` | `3.1 us` | **`628.9 ns`** | **4.93×** | `1.2 KB / 24a` -> **`256 B / 1a`** |
| `BenchJobQueuePrometheusStatsFormat` | `2.4 us` | **`1.7 us`** | **1.41×** | `2.2 KB / 6a` -> **`2.0 KB / 2a`** |

## Cross-Target Support & Status

- Checked with zero warnings on `native --include-tests`, `x86_64-linux --include-tests`, `x86_64-windows --include-tests`, `wasm32-wasi`, and `js-none` (`WorkerPool` and `cron`-backed `RecurringScheduler` use `HAS_THREADS`; a built-in 5-field lock-free `RecurringScheduler` fallback runs on `!HAS_THREADS` / `wasm32-wasi`, and `LiveRedisExecutor` requires `HAS_NET`).
- Dependencies: `lin-community/cron` (`>=0.1.2`), `lin-community/db` (`>=0.2.0`), `lin-community/redis` (`>=0.2.4`).
- **Status / Honest Limits**: Unit, worker concurrency (`--race`), and scheduling tests pass (`7/7`). `RedisBroker` and `SqlBroker` are currently verified via offline protocol simulators and `MockDriver` rather than live external Redis/Postgres/MySQL servers.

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
