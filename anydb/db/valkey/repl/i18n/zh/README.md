# 接收 Valkey 复制流

`ReplicaCfg` 指定上游和已提交的复制位置。`replica_connect` 建立连接，`replicaof_run` 处理握手、快照与增量流。存储侧通过 `ReplicaApply` 写入数据并返回可确认的位置。

## 恢复与确认

首次同步从完整快照开始。重连时按已持久化的复制标识和字节偏移请求续传。上游不能续传时，重新接收快照。

引擎将快照写入独立代次，校验成功后发布。增量命令与复制断点同事务提交。跨包的 `MULTI` 等到 `EXEC` 才确认。遇到不支持的命令、校验失败或存储错误时，从最后成功提交的位置重连。

## 运行示例

在 `db/valkey` 目录运行 `cargo run --example handshake`。

```rust
use anydb_valkey_repl::{ReplicaCfg, ReplicaClient, Result};

fn main() -> Result<()> {
  let cfg = ReplicaCfg::new("127.0.0.1", 6380, 6379);
  let mut client = ReplicaClient::new(cfg)?;
  assert_eq!(client.start()?, b"*1\r\n$4\r\nPING\r\n");
  assert!(client.feed(b"+PO")?.is_empty());
  assert!(!client.feed(b"NG\r\n")?.is_empty());
  Ok(())
}
```
