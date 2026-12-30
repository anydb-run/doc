# 工作核用量汇总

每个工作核按引擎分别创建 `UsageBuffer`，把同一租户、数据库、用户和 UTC 小时内的用量增量合并。请求只更新本地计数，采集端负责持久化。

## 接入

用 `set_tx` 绑定专用队列，或在刷新和停机时传入共享的 `UsageSink`。同时配置时优先使用专用队列。采集端应与该缓冲使用相同的引擎标识。

```rust
use std::error::Error;

use anydb_base::{DatabaseId, OrgId, RawUsageDelta, UserId};
use anydb_usage_worker::UsageBuffer;
use hio_chan::spsc;
use hio_mock::MockRuntime;

fn main() -> Result<(), Box<dyn Error>> {
  let usage = UsageBuffer::default();
  let (tx, rx) = spsc::bounded_async(8);
  usage.set_tx(tx);
  let key = (OrgId::new(1), DatabaseId::new(2), UserId::new(3), 500_000);
  for size in [128, 256] {
    let delta = RawUsageDelta::default().with_io_byte(size, 16);
    let (accepted, due) = usage.record(key, delta);
    assert!(accepted);
    if due {
      usage.flush(None);
    }
  }

  MockRuntime::new()?.block_on(usage.shutdown(None))?;
  let batch = rx.try_recv().expect("pending usage");
  assert_eq!(batch[&key], RawUsageDelta::default().with_io_byte(384, 32));
  Ok(())
}
```

## 刷新与停机

- `record` 返回是否接收增量、是否需要立即刷新。达到容量上限后，已存在的分组仍可累加，新分组可能被拒绝。
- 阈值触发时调用 `flush`，并按 `FLUSH_INTERVAL_MS` 定期刷新。队列满时保留待发用量，直到下次周期刷新再重试。低流量也需定期刷新。
- `flush_cnt` 统计成功交接的批次数，`deferred_cnt` 统计队列或接收端不可用导致的推迟次数，`dropped_cnt` 只统计硬上限后的丢弃。
- 停止接收请求后调用 `shutdown`，等待成功再关闭采集端。若发送超时、通道关闭或等待被取消，未发送的用量仍保留在当前缓冲。恢复通道后用原缓冲重试。
- 发送成功只表示已入队。采集端仍须排空队列并完成持久化。
- Valkey 的生产者和收集器在同一工作线程。停机时先用 `finish_input` 排空队列，再用 `shutdown` 交出本地批次，最后强制写入。这样即使写入失败触发背压，生产者也能获得队列空位。
