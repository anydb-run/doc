# anydb_kv_proto

`anydb_kv_proto`（位于 `kv/proto`）提供 TiKV 9、PD 9 与 TiCDC 的 protobuf 消息和 gRPC 方法路径，直接以 Rust 源码检入。

字段号与 kvproto `08fddd37`、tipb `cf70966b` 逐字节一致，构建时不需要 `protoc`、`build.rs` 或代码生成器。

## 特性

- 只依赖 `prost`，没有 C 库、`tonic` 或 `tokio`。
- 结构体字段遵循工作区命名：单值用单数，重复值加 `_li` 后缀；`#[prost]` 标签保持上游字段号。
- `path` 模块给出全部 gRPC 路径，大小写与线上一致，例如 `/tikvpb.Tikv/KVPessimisticRollback`。
- GC 安全点同时提供 PD 9 的 `GetGCState`、`SetGCBarrier`、`DeleteGCBarrier`、`AdvanceGCSafePoint`、`AdvanceTxnSafePoint` 与 `GetAllKeyspacesGCStates`；Keyspace 是独立的 `keyspacepb.Keyspace` 服务。
- `tipb::ScalarFuncSig` 覆盖 TiKV 9 使用的全部标量函数签名。
- `coprocessor::{REQ_TYPE_DAG, REQ_TYPE_ANALYZE}` 与 `tipb::{AnalyzeReq, AnalyzeColumnsReq, AnalyzeIndexReq, AnalyzeType}` 支持 DAG 与 `ANALYZE`；同时提供 `AnalyzeColumnsResp`、`AnalyzeIndexResp`、`AnalyzeMixedResp`、`Histogram` 与采样结构。
- 冷字段使用 `Option<Box<_>>` 存放，`KvPair` 使用 `Vec<u8>`，避免每行与每个响应携带数百字节的空槽。
- `tikvpb::batch_req::Cmd` 与 `tikvpb::batch_resp::Cmd` 对称描述 `BatchCommands` 请求与响应；`cdcpb::Event` 覆盖 tag 5 的区域错误帧。

## 使用

结构体实现 `prost::Message`，可直接编码与解码：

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

## 模块

| 模块 | 内容 |
| --- | --- |
| `metapb` | Store、Region、Peer、Buckets |
| `errorpb` | Region 级错误 |
| `kvrpcpb` | 事务读写请求、Context、错误与执行详情 |
| `coprocessor` | DAG、`ANALYZE` 与批量协处理器请求及请求类型常量 |
| `tikvpb` | `BatchCommands` 消息与请求/响应命令 |
| `pdpb` | PD 元数据、TSO 与 GC 安全点、GC Barrier |
| `keyspacepb` | Keyspace 服务 |
| `cdcpb` | CDC 事件流 |
| `tipb` | DAG 执行器、表达式、`ANALYZE` 请求与响应 |
