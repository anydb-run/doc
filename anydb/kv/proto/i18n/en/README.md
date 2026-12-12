# anydb_kv_proto

`anydb_kv_proto` (located at `kv/proto`) provides the protobuf messages and gRPC method paths for TiKV 9, PD 9, and TiCDC, checked in directly as Rust source code.

Field numbers are byte-for-byte consistent with kvproto `08fddd37` and tipb `cf70966b`; no `protoc`, `build.rs`, or code generator is required at build time.

## Features

- Depends only on `prost`; no C libraries, `tonic`, or `tokio`.
- Struct fields follow workspace naming conventions: singular for single values, `_li` suffix for repeated values; `#[prost]` attributes preserve upstream field numbers.
- The `path` module lists all gRPC paths, matching the exact casing used in production, e.g., `/tikvpb.Tikv/KVPessimisticRollback`.
- GC safe point covers PD 9's `GetGCState`, `SetGCBarrier`, `DeleteGCBarrier`, `AdvanceGCSafePoint`, `AdvanceTxnSafePoint`, and `GetAllKeyspacesGCStates`; Keyspace is a separate `keyspacepb.Keyspace` service.
- `tipb::ScalarFuncSig` covers all scalar function signatures used by TiKV 9.
- `coprocessor::{REQ_TYPE_DAG, REQ_TYPE_ANALYZE}` and `tipb::{AnalyzeReq, AnalyzeColumnsReq, AnalyzeIndexReq, AnalyzeType}` support DAG and `ANALYZE`; `AnalyzeColumnsResp`, `AnalyzeIndexResp`, `AnalyzeMixedResp`, `Histogram`, and sampling structs are also provided.
- Cold fields are stored as `Option<Box<_>>`, and `KvPair` uses `Vec<u8>`, avoiding hundreds of bytes of empty slots in every row and every response.
- `tikvpb::batch_req::Cmd` and `tikvpb::batch_resp::Cmd` symmetrically describe `BatchCommands` requests and responses; `cdcpb::Event` covers tag-5 region error frames.

## Usage

Structs implement `prost::Message` and can be encoded and decoded directly:

```rust
use anydb_kv_proto::{kvrpcpb::{ApiVersion, Context}, path};
use prost::Message;

let ctx = Context {
  region_id: 9,
  api_version: ApiVersion::V2 as i32,
  keyspace_id: 3,
  ..Context::default()
};
let raw = ctx.encode_to_vec();
if let Ok(back) = Context::decode(raw.as_slice()) {
  assert_eq!(back.keyspace_id, 3);
}
assert_eq!(path::tikv::KV_GET, "/tikvpb.Tikv/KvGet");
```

## Modules

| Module | Contents |
| --- | --- |
| `metapb` | Store, Region, Peer, Buckets |
| `errorpb` | Region-level errors |
| `kvrpcpb` | Transactional read/write requests, Context, errors, and execution details |
| `coprocessor` | DAG, `ANALYZE`, and batch coprocessor requests plus request-type constants |
| `tikvpb` | `BatchCommands` messages and request/response commands |
| `pdpb` | PD metadata, TSO and GC safe point, GC Barrier |
| `keyspacepb` | Keyspace service |
| `cdcpb` | CDC event stream |
| `tipb` | DAG executor, expressions, `ANALYZE` requests and responses |
