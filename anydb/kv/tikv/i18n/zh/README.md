# anydb_kv

单核 TiKV 9 客户端，负责 API v2 keyspace、PD TSO、Percolator 事务、下推 Coprocessor 与 CDC。

所有状态都留在当前 `hio` 核上，使用 `Rc`、`RefCell` 与 `hio::sync`，不跨线程共享。

## 解决的问题

anydb 的其余层只处理相对逻辑键。本 crate 是唯一注入和剥离 `x{keyspace}` 前缀的层，
并在此拒绝越界键、空范围上界与跨租户销毁请求。

同一个传输层同时提供：

- 单核共享传输对象 `TiKvTransport`，集中管理 PD 客户端、`TsoBatcher`、每 Store `BatchCmdMux`、Region 缓存与健康反馈
- 轻量视图 `KeyspaceHandle`，按槽位复用同一 `TiKvTransport`，各自注入与校验 4 字节 `x{keyspace}` 前缀并独立计量开销
- 按 Region 与热点 Bucket 路由的核内缓存，Miss 合并且钳位到 keyspace 的 MemComparable 边界
- `NotLeader` 与 `EpochNotMatch` 直接更新缓存，不额外访问 PD；Bucket 版本不匹配时就地刷新边界
- 每 Store 连接池与 `BatchCmdMux`，小请求复用同一条多路复用流并回填 `slow_score`
- 单核 TSO 微批，把同一 tick 内的请求合并成一次 PD 调用
- 1PC、Async Commit、乐观 Pipelined DML 与悲观锁事务；任一 Region 回退 2PC 时整体降级
- `CheckTxnStatus`、`CheckSecondaryLocks` 与 `ResolveLock`/`ResolveLockLite` 组成的锁解析器
- 单 Region Coprocessor 与同 Store `StoreBatchTask` 调度，分页大小按几何级数增长
- `TypeChunk` 与 `TypeDefault` 两种结果解码，支持 `VectorFloat32`、空位图与变长列
- `EventFeedV2` 使用长连接变更订阅，按 `(commit_ts, start_ts)` 有序发射，旧值缺失时按 `commit_ts - 1` 回读

## 使用

`MockCluster` 是确定性的内存模拟器，只有启用 `mock` 特性时才编译；发布构建默认关闭该特性，不包含模拟集群与第三个 TiPB 解释器。启用后，多个不同 keyspace 的客户端可以共享同一个模拟集群。

```rust
use hio::MockRuntime;
use anydb_base::TimeoutBudget;
use anydb_kv::{MockCluster, TiKvTxn, TxnCfg};

let rt = MockRuntime::new()?;
rt.block_on(async {
  let cluster = MockCluster::new();
  let codec = cluster.codec("anydb")?;
  let mut txn = TiKvTxn::begin_mock(
    cluster.clone(),
    codec.clone(),
    TxnCfg::new(),
    TimeoutBudget::empty(),
  )
  .await?;
  txn.put(b"row", b"value")?;
  txn.commit().await?;
  Ok::<(), anydb_kv::KvError>(())
})?;
```

真实集群先通过 `TiKvTransport::connect_pd` 建立单核共享传输，再按槽位解析 `KeyspaceLayout` 并获取多引擎 `KeyspaceHandle` 视图：

```rust
use std::rc::Rc;
use anydb_base::{EngineKind, KeyspaceLayout, KeyspaceSlot};
use anydb_grpc::H2Cfg;
use anydb_kv::{PdClient, TiKvTransport};

let pd = Rc::new(PdClient::connect("127.0.0.1:2379", H2Cfg::default()).await?);
let transport = TiKvTransport::connect_pd(pd, H2Cfg::default()).await?;
let layout = KeyspaceLayout::new("anydb")?;
let slot_li = [
  KeyspaceSlot::Sys,
  KeyspaceSlot::Engine(EngineKind::Pg),
  KeyspaceSlot::Engine(EngineKind::Valkey),
];
transport.resolve_layout(&layout, &slot_li, true).await?;

let sys = transport.handle(KeyspaceSlot::Sys)?;
let pg = transport.handle(KeyspaceSlot::Engine(EngineKind::Pg))?;
assert!(sys.transport().same_transport(pg.transport()));
```

`resolve_keyspace` 与 `resolve_keyspace_layout` 只接受 `Enabled` 状态的 keyspace；开启自动创建时，通过 PD HTTP API v2 创建后重新加载。

`H2Cfg::compression` 会透传给 PD、按需建立的每个 Store 连接以及 CDC 长连接，默认不压缩。

```rust
use anydb_grpc::{GrpcCompression, GrpcCompressionCfg, H2Cfg};

let cfg = H2Cfg {
  compression: GrpcCompressionCfg {
    outbound: GrpcCompression::gzip(2, 1024),
    ..GrpcCompressionCfg::default()
  },
  ..H2Cfg::default()
};
let pd = PdClient::connect("127.0.0.1:2379", cfg).await?;
```

## 接口

### 事务

全仓只有一套事务状态机 `TiKvTxn<B>`，`B` 为 `MockTiKvClient`、`TiKvClient` 或统一的 `KvBackend`。启用 `mock` 特性后，`TiKvTxn::begin_mock` 直接启动内存事务，`begin` / `begin_at` 接受任意 `KvClient` 后端。

`TiKvTxn<B>` 在构造时固化 `keyspace_id`：

- `keyspace_id`、`assert_keyspace`：在提交、预写与悲观加锁入口校验单 keyspace 约束，拒绝跨 keyspace 事务
- `put`、`delete`、`lock_key`、`shared_lock_key`：写入本地缓冲
- `lock`：排他悲观锁，单键使用 `WakeUpModeForceLock`，多键使用 `WakeUpModeNormal`
- `lock_shared`：TiKV 9 共享锁，多个共享持有者可以共存，排他锁与共享锁互斥；真实客户端发送 `Op::SharedLock` 并携带 `TXN_PROTOCOL_VERSION`
- `flush_chunk`、`buffer_batch_get`：乐观 Pipelined DML 的早刷与读己之写
- `commit`：单 Region 走 1PC，跨 Region 有界事务走 Async Commit，否则 2PC
- `rollback`：释放锁并丢弃缓冲

`LockedKey::shared_lock_li` 递归展开 `LockInfo` 中的共享锁容器，`LockResolver` 会逐个解析容器内的持有者，避免只清除空容器。

`TimeoutBudget` 决定 `max_execution_duration_ms` 与等锁预算。等锁超时返回 `55P03`，
语句与事务超时分别映射 `57014` 与 `25P04`。

### keyspace

`KeyspaceCodec` 预计算四字节前缀与永不为空的上界。

- `pack_key`、`strip_key`：出站注入，入站校验
- `pack_range`：空上界替换为 keyspace 上界
- `mce_bound`：供 PD `ScanRegions` 与 CDC `ObservedRange` 钳位
- `assert_keyspace_id`：校验编解码器归属的目标 keyspace 编号
- `resolve_keyspace_layout`：按 `KeyspaceLayout` 顺序解析（并可选创建）多个 `KeyspaceSlot`
- `validate_unsafe_destroy_range`：本地拒绝跨 keyspace、空区间与系统表范围

`unsafe_destroy_range` 先校验再发往 Store，无法绕过。

### Coprocessor

`CoprClient::execute` 接收 `DagPlan`：

- 开启缓存时按 Region 发送一元 `Coprocessor`
- 未开启缓存时按 Store 合并为 `StoreBatchTask`
- 含 `TopN` 或分区 `Limit` 时把 `paging_size` 置零

`anydb_copr::compile_expr_ir` 把 `ExprIr` 编译为 `tipb::Expr`，不可下推的表达式返回本地错误；wire 类型标签统一由 `anydb_kv::field_tp` 提供，避免解码与下推编译各写一份。

### 资源计量

`RpcUsage { tikv_cpu_ns, processed_key_cnt, processed_byte_cnt, write_byte_cnt }` 汇总单个请求的 TiKV 开销。

- `RpcUsage::accumulate` 从 `ExecDetailsV2` 读取 `time_detail_v2.process_wall_time_ns`、`scan_detail_v2.*` 与 `write_detail.process_nanos`。
- 来源以 `internal_` 开头（GC、CDC、统计、DDL、计费压缩、归档）的请求不计入租户账单。
- `CoprBatch::usage`、`TiKvClient::usage` / `take_usage` 与 `KeyspaceHandle::usage` / `take_usage` 以单核 `Cell` 暴露各自累计值，多个引擎视图共享传输时互不干扰。

### CDC

`CdcClient::subscribe` 以 `KvApi::TiDb`、`OldValue` 与 keyspace 的 MemComparable 范围注册流。

每条事件都校验 keyspace 前缀并剥离后再发射；`filter_loop` 过滤低 8 位非零的复制写入。

### 垃圾回收

`GcCoordinator` 使用 PD 9 原生 GC Barrier，不再使用已废弃的安全点接口：

- barrier 标识形如 `anydb_ks{id}_slot_{slot}`
- 仅 lease holder 通过 `SetGCBarrier` 安装、`DeleteGCBarrier` 移除
- 通过 `AdvanceTxnSafePoint` 推进事务安全点，由 PD 结合 `gc_life_time` 推导 GC 安全点
- `GetGCState` 报告的事务安全点与 GC 安全点都不早于 `drop_ts` 后才允许销毁范围
