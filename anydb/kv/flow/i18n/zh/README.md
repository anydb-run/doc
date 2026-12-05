# anydb_flow

KV 扫描、Coprocessor 分页、CDC 消费与执行层共用的单核流控原语。

缓冲、背压、唤醒、取消与排空全部来自 `hio`：通道与单值回执用 `hio::sync`，并发配额用 `Semaphore`，中断用 `AbortToken`，有序收尾用 `Gate`，超时用 `hio::time::timeout_at`。本 crate 只补充领域策略：TiKV `HealthFeedback` 驱动的 AIMD 窗口、平台无关的重试分类，以及带截止时间的组合子。

所有类型都是 `!Send`，与 thread-per-core 模型一致，不使用 `Arc`、锁或原子类型。

## 使用

```rust
use anydb_flow::{AdaptiveWindow, HealthSignal, WindowCfg};

let window = AdaptiveWindow::new(WindowCfg::new());
assert_eq!(window.limit(), 8);

// slow_score 大于 1 时按有界比例收缩窗口与分页大小。
window.record_feedback(4, 500);
assert_eq!(window.limit(), 4);

// 恢复健康后按步长回升。
window.record(HealthSignal::Healthy);
assert_eq!(window.limit(), 5);
```

## 接口

### 自适应窗口

- `AdaptiveWindow`：按值持有 `hio_sync::Semaphore`，共享时由调用方包装为 `Rc<AdaptiveWindow>`；`cwnd` 即信号量容量，调整窗口只调用一次 `update_limit`。
- `record_feedback(slow_score, rtt_us)`：`slow_score` 按 `2..=100` 映射为 50% 到 90% 的有界衰减比例，避免轻微分数把窗口直接压到 1；配置 RTT 上限后，超限样本也按慢节点处理。
- `record_feedback_seq(feedback_seq_no, slow_score, rtt_us)`：按单调递增的 `feedback_seq_no` 去重，重复返回的缓存快照不会连续缩窗。
- `record(HealthSignal)`：应用已分类的健康信号；低于 `ssthresh` 时慢启动翻倍，否则按步长增长。
- `acquire_permit(budget, now, abort)`：取一个在途配额，受 `TimeoutBudget` 与 `AbortToken` 约束；预算耗尽返回对应 `TimeoutKind`，中断返回 `Canceled`。

### 重试

- `RetryClass`：`RegionStale`、`LeaderChanged`、`StoreBusy`、`ServerIsBusy { backoff_ms }`、`MaxTimestampNotSynced`、`ReadIndexNotReady`、`DataIsNotReady`、`LockConflict`、`DiskFull { allowed_on_almost_full }`、`UndeterminedResult`、`TransientIo`、`Fatal`。
- `RetryClass::server_delay()`：返回 TiKV 在 `ServerIsBusy` 中报告的等待时间，本地指数退避不会早于服务端建议重试。
- `RetryClass::requires_leader()` / `needs_txn_status_check()`：分别标记需要回退 Leader 的读错误，以及写结果未知、必须先走 `CheckTxnStatus` 的类别。
- `RetryCfg`：基础延迟、最大延迟、总尝试次数与抖动百分比。
- `RetryClass::is_retryable()`：`Fatal`、`UndeterminedResult` 与 `allowed_on_almost_full == false` 的 `DiskFull` 都不可盲目重放；`UndeterminedResult` 必须由上层先执行 `CheckTxnStatus`。
- `RetryBackoff::delay(class, attempt, remain)`：服务端等待优先，其余走指数退避并减掉 `fastrand` 抖动；到达 `max_delay` 后仍保留向下抖动，结果不超过剩余预算。
- `run_with_retry(cfg, budget, abort, now, op)`：每次尝试都被预算与中断竞争包围；失败后先检查取消与截止时间，再检查尝试上限。停止重试时返回最后一次失败的错误，保留根因；`max_attempt == 0` 不执行 `op`。

### 组合子与扇出

- `with_budget(fut, budget, now, abort)`：公开的超时与取消组合子，可包裹任意 `hio` Future。
- `bounded_fanout(window, jobs, budget, abort, worker)`：固定 `O(cwnd)` 工作池共享作业游标；每个作业先取得窗口配额，执行体同样受预算与中断约束；结果保持作业顺序，运行器被丢弃时统一取消工作池。

## 错误映射

`FlowError` 转为 `anydb_base::Error` 时保留语义：`Statement` 为 `57014`，`Transaction` 为 `25P04`，`Lock` 为 `55P03`；`Canceled` 映射为 `Canceled`（`57014`，与语句超时区分），`Fatal` 映射为内部错误（`XX000`），通道关闭映射为协议错误。
