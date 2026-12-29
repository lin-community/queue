# queue

[English](README.md) | 简体中文

纯 Lin 分布式后台任务队列与编排引擎（`v0.1.2`，`Lin >= 0.22.0-rc.1`）：提供可插拔的 `JobBroker` 后端、优先级调度、延迟与 Cron 周期任务、去重锁、死信队列管理、有界并发工作池与 Prometheus 指标导出。

## 核心特性

- **`JobBroker` DIP Trait 与 3 大真实适配器**：
  - `MemoryBroker`：线程安全（`sync.RwLock`）内存代理，完整支持全部调度模式、TTL 去重、延迟提升、重试与 DLQ，兼容原生平台、Linux 与 `wasm32-wasi`。
  - `RedisBroker`：基于 `lin-community/redis` 的协议适配器（生成 `SET ... PX ... NX` 去重锁、`HSET`/`HGET` 任务哈希、`ZADD`/`ZRANGEBYSCORE` 延迟与优先级集合、`RPUSH`/`LRANGE` 死信队列等 `RESP2` 命令），提供 `RedisCommandExec` DIP Trait 与 `LiveRedisExecutor`（`HAS_NET`）。
  - `SqlBroker`：基于 `lin-community/db` 的参数化 SQL 适配器（兼容 `Postgres` `$1` / `Mysql` `?` / `Sqlite` `?` 方言），附带建表 DDL 生成器（`SchemaDdl()`）。
- **严格与加权优先级队列**：
  - `QueueScheduleMode.StrictPriority`：优先完全清空高权重队列。
  - `QueueScheduleMode.WeightedPriority`：确定性加权公平轮询，避免低权重队列饿死。
  - 同一队列内按 `job.priority` 数值由高到低调度。
- **延迟任务与 `cron` 周期调度**：
  - 支持在未来时间戳（`runAtMs` / `delayMs`）入队，并通过 `PromoteScheduled(nowMs)` 提升到期任务。
  - `RecurringScheduler` 解析 Cron 表达式（`HAS_THREADS` 下使用 `lin-community/cron`，`!HAS_THREADS` / `wasm32-wasi` 下使用内置 5 字段无锁回退实现），按时间槽 `UniqueKey` 锁实现幂等入队。
- **`UniqueKey` TTL 去重锁**：锁未过期时拒绝重复提交，过期后自动回收。
- **指数退避重试与死信队列（DLQ）**：采用防溢出的饱和指数退避加抖动策略；达到最大重试次数后进入 DLQ，支持 `InspectDlq`、`ReplayDlq` 与 `PurgeDlq`。
- **有界工作池（`@file:When(BuildTarget.HAS_THREADS)`）**：`WorkerPool` 运行有界并发 worker，具备单任务错误隔离与优雅 `Shutdown()` 排空。
- **Prometheus 指标快照**：`QueueStats.FormatPrometheus(prefix)` 输出标准 Prometheus 文本格式指标（`HELP` / `TYPE` 计数器与仪表盘）。

## 安装

在 `lin.toml` 中添加依赖（要求 `lin = ">=0.22.0-rc.1"`）：

```toml
[dependencies]
queue = { pkg = "lin-community/queue", version = ">=0.1.2" }
```

## 快速上手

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

## 基准测试

实测于 Apple Silicon（`aarch64-macos`，`Lin 0.22.0-rc.1`，`lin bench . --samples 5 --time 200ms`）：

| 基准项 | `0.1.1` | `0.1.2` | 加速比 | 堆分配 (`0.1.1 -> 0.1.2`) |
| --- | --- | --- | --- | --- |
| `BenchJobQueueMemoryEnqueueDequeueAck` | `2.2 us` | **`1.5 us`** | **1.47×** | `1.1 KB / 9a` -> **`304 B / 5a`** |
| `BenchJobQueueRedisWireEncode` | `3.1 us` | **`628.9 ns`** | **4.93×** | `1.2 KB / 24a` -> **`256 B / 1a`** |
| `BenchJobQueuePrometheusStatsFormat` | `2.4 us` | **`1.7 us`** | **1.41×** | `2.2 KB / 6a` -> **`2.0 KB / 2a`** |

## 跨目标支持与状态说明

- 已通过 `native --include-tests`、`x86_64-linux --include-tests`、`x86_64-windows --include-tests`、`wasm32-wasi`、`js-none` 零警告检查（`WorkerPool` 与基于 `cron` 的 `RecurringScheduler` 仅在 `HAS_THREADS` 下启用，`!HAS_THREADS` / `wasm32-wasi` 使用内置 5 字段无锁回退调度器，`LiveRedisExecutor` 需要 `HAS_NET`）。
- 依赖：`lin-community/cron`（`>=0.1.2`）、`lin-community/db`（`>=0.2.0`）、`lin-community/redis`（`>=0.2.4`）。
- **状态与限制**：单元测试、并发工作池（`--race`）与调度测试全部通过（`7/7`）。`RedisBroker` 与 `SqlBroker` 目前通过离线协议模拟器与 `MockDriver` 验证，尚未对接真实外部 Redis/Postgres/MySQL 实例进行联调。

## 验证

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin test --no-cache .
```

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
