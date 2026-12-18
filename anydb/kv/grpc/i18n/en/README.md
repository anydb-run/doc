# anydb_grpc

A plaintext HTTP/2 (h2c) gRPC client running on the `hio` single-core event loop.

Each connection has exactly one read task and one write task; requests and responses are all handled on the current core, with no `tokio`, `tonic`, `hyper`, or `ring`.

## Features

- Directly reuse the connection multiplexing, flow control, and HPACK from `hio_h2::mux`, field validation from `hio_http_base::grammar`, and read/write buffers from `hio_buf`.
- Response headers must begin with a unique `:status` field. Informational responses such as 103 are permitted before the final response; 101 responses for protocol switch are rejected. Trailers must terminate the stream and must not contain pseudo-headers or `content-length`. After a field validation failure, the connection is closed and subsequent requests require reconnection.
- Before sending, check the total length of the message and its prefix, and the total length of the request path and reserved space. Return `GrpcError::Protocol` if the shared buffer capacity limit is exceeded.
- Sends `SETTINGS_HEADER_TABLE_SIZE = 0`, `SETTINGS_ENABLE_PUSH = 0`, and a 4 MiB initial window.
- Preserves `grpc-status` and `grpc-message` in response trailer `HEADERS`, and correctly handles error responses that carry only trailers.
- Handles `DATA`, `WINDOW_UPDATE`, `PING`, `RST_STREAM`, and `GOAWAY`; request headers exceeding the peer's maximum frame size are automatically split into `HEADERS` + `CONTINUATION`, and stream-level flow-control errors reset only the single stream.
- The connection-level receive window is independent of per-stream consumption; the read pump replenishes it as soon as frames arrive, so a slow consumer does not block other streams on the same connection.
- After a local request half-close, the receiving side still sends `RST_STREAM(CANCEL)` to discard even if the remote `END_STREAM` has not yet arrived, preventing leaked server-side stream work.
- `BatchCmdMux` uses `GenSlab` with `request_id` for O(1) dispatch; each frame carries at most 64 entries and does not exceed 4 MiB. Expired slots are filtered before sending, and after the stream dies, `is_usable()` lets new requests fail fast in O(1).
- Bidirectional streams support custom request headers, e.g., CDC's `features: stream-multiplexing`.
- Optional `gzip`: adaptive per frame—small and incompressible packets stay `0x00`, only large ones are compressed; on the response side, decompression follows `grpc-encoding`, and `max_decode_byte_cnt` guards against compression bombs.
- Pure Rust compression and decompression (`hio_compress`), without introducing a C toolchain.

## Usage

Enable `gzip`:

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

Defaults to `GrpcCompression::None`; existing callers need no changes.

Unary call:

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

Bidirectional stream:

```rust
use anydb_kv_proto::{cdcpb::{ChangeDataEvent, ChangeDataRequest}, path};

let (mut tx, mut rx) =
  channel.bidi_stream(path::cdc::EVENT_FEED_V2, &[("features", "stream-multiplexing")])?;
tx.send_msg(&ChangeDataRequest::default()).await?;
let event: ChangeDataEvent = rx.recv_msg().await?;
```

Batch commands:

```rust
use anydb_kv_proto::tikvpb::BatchReq;

let mut mux = BatchCmdMux::open(&channel)?;
let resp = mux.submit(BatchReq::default(), TimeoutBudget::empty(), Instant::now()).await?;
```

## Interface

### `H2Cfg`

- `initial_window`: per-stream receive window.
- `max_header_block`: maximum acceptable header block.
- `compression`: a `GrpcCompressionCfg` containing the send policy, whether to accept response compression, and a per-frame decompression limit.

`GrpcCompression` has only two variants: `None` and `Gzip { level, min_byte_cnt }`. `level` is clamped to `1..=9`; frames where `encoded_len < min_byte_cnt` are not compressed; if the compressed result is not smaller than the original, it also falls back to `0x00`.

### `GrpcChannel`

- `connect(host, port, cfg)`: establishes the connection via `hio_dns`, defaulting to h2c.
- `unary(path, req, budget, now)`: invokes `hio::time::timeout_at` per the budget; sends `RST_STREAM(CANCEL)` on timeout or cancellation.
- `unary_with(path, req, extra_header_li, budget, now)`: carries custom request headers in borrowed form; also sends `grpc-timeout` when a deadline is present.
- `bidi_stream(path, extra_header_li)`: returns a `GrpcSender` and a `GrpcReceiver`.

### `BatchCmdMux`

- `open(&channel)`: opens a persistent `tikvpb.Tikv/BatchCommands` stream.
- `submit(req, budget, now)`: awaits the response keyed by `request_id`; if the server fails to reply, the budget expires and the slot is cleaned up; cancelled transactional writes are not forwarded to TiKV.
- `pending_cnt()`, `health_feedback()`, `transport_layer_load()`: observe outstanding requests and Store health signals.
- `is_usable()`: whether the stream can still carry commands; `close()` terminates the request direction.
