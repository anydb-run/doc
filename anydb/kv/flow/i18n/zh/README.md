# anydb_flow

KV 扫描、Coprocessor 分页、CDC 消费与执行层共用的单核流控原语。

缓冲、背压、唤醒、取消与排空全部来自 `hio`：通道用 `hio_sync::mpsc`，单值回执用 `hio_sync::oneshot`，并发配额用 `hio_sync::Semaphore`，中断用 `AbortToken`，有序收尾用 `Gate`，超时用 `hio::time::timeout_at`。本 crate 只补充领域策略：TiKV `HealthFeedback` 驱动的 AIMD 窗口、平台无关的重试分类，以及带截止时间的流包装。

所有类型都是 `!Send`，与 thread-per-core 模型一致，不使用 `Arc`、锁或原子类型。

## 使用

```rust
use anydb_flow::{AdaptiveWindow, HealthSignal, WindowCfg};

let window = AdaptiveWindow::new(WindowCfg::new());
assert_eq!(window.limit(), 8);

// slow_score 大于 1 时按分数收缩窗口与分页大小。
window.record_feedback(4, 500);
assert_eq!(window.limit(), 2);

// 恢复健康后按步长回升。
window.record(HealthSignal::Healthy);
assert_eq!(window.limit(), 3);
```

## 接口

### 自适应窗口

- `AdaptiveWindow`：按值持有 `hio_sync::Semaphore`，共享时由调用方包装为 `Rc<AdaptiveWindow>`；`cwnd` 即信号量容量，调整窗口只调用一次 `update_limit`。
- `record_feedback(slow_score, rtt_us)`：`slow_score > 1` 时按分数除法收缩 `cwnd` 与 `paging_size`，否则加法增长；配置 RTT 上限后，超限样本也按慢节点处理。
- `record(HealthSignal)`：应用已分类的健康信号。
- `acquire_permit(budget, now, abort)`：取一个在途配额，受 `TimeoutBudget` 与 `AbortToken` 约束；预算耗尽返回对应 `TimeoutKind`，中断返回 `Canceled`。

### 重试

- `RetryClass`：`RegionStale`、`LeaderChanged`、`StoreBusy`、`ServerIsBusy { backoff_ms }`、`MaxTimestampNotSynced`、`ReadIndexNotReady`、`DataIsNotReady`、`LockConflict`、`DiskFull { allowed_on_almost_full }`、`UndeterminedResult`、`TransientIo`、`Fatal`。
- `RetryClass::server_delay()`：返回 TiKV 在 `ServerIsBusy` 中报告的等待时间，本地指数退避不会早于服务端建议重试。
- `RetryClass::requires_leader()` / `needs_txn_status_check()`：分别标记需要回退 Leader 的读错误，以及写结果未知、必须先走 `CheckTxnStatus` 的类别。
- `RetryCfg`：基础延迟、最大延迟、总尝试次数与抖动百分比。
- `RetryBackoff::delay(class, attempt, remain)`：服务端等待优先，其余走指数退避加 `fastrand` 抖动，结果不超过剩余预算；`Fatal` 与零预算返回 `None`。
- `run_with_retry(cfg, budget, abort, now, op)`：先检查预算与中断，失败后睡眠也被裁剪到剩余预算；`Fatal` 立即返回原错误，尝试用尽返回 `RetryExhausted`。

### 流与扇出

- `flow_channel(cap)`：有界 `FlowTx`/`FlowRx`，`send_budget` 与 `recv_budget` 带截止时间与中断。
- `oneshot_pair()`：单值应答槽 `Oneshot`，同样支持预算与中断。
- `bounded_fanout(window, jobs, budget, abort, worker)`：每个任务先取得窗口配额，再并行执行；`Gate` 在全部 guard 释放后完成，结果保持作业顺序。

## 错误映射

`FlowError` 转为 `anydb_base::Error` 时保留 SQLSTATE：`Statement` 为 `57014`，`Transaction` 为 `25P04`，`Lock` 为 `55P03`；取消沿用 `57014`，通道关闭映射为协议错误。
