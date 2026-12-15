# anydb_grpc

运行在 `hio` 单核事件循环上的明文 HTTP/2（h2c）gRPC 客户端。

每个连接只有一条读任务和一条写任务；请求与响应都在当前核完成，没有 `tokio`、`tonic`、`hyper` 或 `ring`。

## 特性

- 直接复用 `hio_h2::mux` 的连接多路复用、流控与 HPACK，`hio_http_base::grammar` 的字段校验，读写缓冲来自 `hio_buf`。
- 响应头必须以唯一的 `:status` 开头，允许在最终响应之前收到 103 等信息性响应，拒绝切换协议的 101。尾部字段必须结束流，不能含伪头字段或 `content-length`。字段校验失败后连接关闭，后续请求需重新连接。
- 发送前检查消息与前缀的总长度、请求路径与预留空间的总长度。超过共享缓冲区的容量上限时返回 `GrpcError::Protocol`。
- 发出 `SETTINGS_HEADER_TABLE_SIZE = 0`、`SETTINGS_ENABLE_PUSH = 0` 与 4 MiB 初始窗口。
- 保留响应尾部 `HEADERS` 中的 `grpc-status` 与 `grpc-message`，也正确处理只有尾部的错误响应。
- 处理 `DATA`、`WINDOW_UPDATE`、`PING`、`RST_STREAM` 与 `GOAWAY`；超过对端最大帧的请求头自动拆为 `HEADERS` + `CONTINUATION`，流级流控错误只重置单条流。
- 连接级接收窗口独立于单流消费，读泵在帧到达时立即回补，慢消费者不会阻塞同连接上的其他流。
- 本地请求半关闭后，未收到远端 `END_STREAM` 就丢弃接收端仍会发送 `RST_STREAM(CANCEL)`，避免泄漏服务端流工作。
- `BatchCmdMux` 用 `GenSlab` 以 `request_id` 做 O(1) 分派；单帧最多 64 条且不超过 4 MiB，超时槽位在发送前被过滤，流死亡后 `is_usable()` 让新请求 O(1) 快速失败。
- 双向流支持自定义请求头，例如 CDC 的 `features: stream-multiplexing`。
- 可选 `gzip`：按帧自适应，小包与不可压缩包保持 `0x00`，大包才压缩；响应侧按 `grpc-encoding` 解包，并以 `max_decode_byte_cnt` 拦截压缩炸弹。
- 纯 Rust 压缩与解压缩（`hio_compress`），不引入 C 工具链。

## 使用

开启 `gzip`：

```rust
use anydb_grpc::{GrpcCompression, GrpcCompressionCfg, H2Cfg};

let cfg = H2Cfg {
  compression: GrpcCompressionCfg {
    outbound: GrpcCompression::gzip(2, 1024),
    accept_encoding: true,
    max_decode_byte_cnt: 64 * 1024 * 1024,
  },
  ..H2Cfg::default()
};
```

默认 `GrpcCompression::None`，现有调用无需改动。

一元调用：

```rust
use std::time::Instant;

use anydb_base::TimeoutBudget;
use anydb_grpc::{GrpcChannel, H2Cfg};
use anydb_kv_proto::{kvrpcpb::{GetRequest, GetResponse}, path};

let channel = GrpcChannel::connect("127.0.0.1", 20160, H2Cfg::default()).await?;
let req = GetRequest { key: b"k".to_vec(), version: 1, ..GetRequest::default() };
let resp: GetResponse =
  channel.unary(path::tikv::KV_GET, &req, TimeoutBudget::empty(), Instant::now()).await?;
```

双向流：

```rust
use anydb_kv_proto::{cdcpb::{ChangeDataEvent, ChangeDataRequest}, path};

let (mut tx, mut rx) =
  channel.bidi_stream(path::cdc::EVENT_FEED_V2, &[("features", "stream-multiplexing")])?;
tx.send_msg(&ChangeDataRequest::default()).await?;
let event: ChangeDataEvent = rx.recv_msg().await?;
```

批量命令：

```rust
use anydb_kv_proto::tikvpb::BatchReq;

let mut mux = BatchCmdMux::open(&channel)?;
let resp = mux.submit(BatchReq::default(), TimeoutBudget::empty(), Instant::now()).await?;
```

## 接口

### `H2Cfg`

- `initial_window`：每流接收窗口。
- `max_header_block`：可接受的最大头部块。
- `compression`：`GrpcCompressionCfg`，包含发送策略、是否接受响应压缩与单帧解压上限。

`GrpcCompression` 只有 `None` 和 `Gzip { level, min_byte_cnt }` 两种取值。`level` 会被收敛到 `1..=9`，`encoded_len < min_byte_cnt` 的帧不压缩；压缩结果不小于原包时同样回退 `0x00`。

### `GrpcChannel`

- `connect(host, port, cfg)`：经 `hio_dns` 建连，默认 h2c。
- `unary(path, req, budget, now)`：按预算调用 `hio::time::timeout_at`，超时或取消时发送 `RST_STREAM(CANCEL)`。
- `unary_with(path, req, extra_header_li, budget, now)`：附带借用形式的自定义请求头；存在截止时间时同时发送 `grpc-timeout`。
- `bidi_stream(path, extra_header_li)`：返回 `GrpcSender` 与 `GrpcReceiver`。

### `BatchCmdMux`

- `open(&channel)`：建立常驻 `tikvpb.Tikv/BatchCommands` 流。
- `submit(req, budget, now)`：按 `request_id` 等待响应；服务端漏回时预算到期并清理槽位，已取消的事务写入不会继续发往 TiKV。
- `pending_cnt()`、`health_feedback()`、`transport_layer_load()`：观测未完成请求与 Store 健康信号。
- `is_usable()`：流是否仍可承载命令；`close()` 结束请求方向。
