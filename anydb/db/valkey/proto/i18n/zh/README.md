# Valkey 请求和响应

`RequestDecoder` 从接收缓冲区解码 RESP 帧和内联命令。`CmdArgLi` 直接借用可用的参数字节，保留二进制键和值。

连续调用 `next_request` 处理流水线。`position` 指向下一条请求的起点。遇到 `Error::Incomplete`，保留该位置之后的字节，下次接收后继续解析。

`command_spec` 提供参数数量和命令元数据。实际可执行的命令由引擎决定。`put_reply_frame` 根据协商的协议版本写入响应缓冲区。

## 运行示例

在 `db/valkey` 目录运行 `cargo run --example frames`。

```rust
use anydb_valkey_proto::{Error, RequestDecoder, Result};

fn main() -> Result<()> {
  let raw = b"GET team:x\r\nGET team:";
  let mut decoder = RequestDecoder::new(raw);
  assert!(decoder.next_request()?.is_some());
  assert!(matches!(decoder.next_request(), Err(Error::Incomplete)));
  assert_eq!(&raw[decoder.position()..], b"GET team:");
  Ok(())
}
```
