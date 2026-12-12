# anydb_kv

Single-core TiKV 9 client, responsible for API v2 keyspace, PD TSO, Percolator transactions, pushed-down Coprocessor, and CDC.

All state remains on the current `hio` core, using `Rc`, `RefCell`, and `hio::sync`; no cross-thread sharing.

## Problems addressed

The remaining layers of anydb only handle relative logical keys. This crate is the only layer that injects and strips the `x{keyspace}` prefix,
and here rejects out-of-bounds keys, empty range upper bounds, and cross-tenant destroy requests.

The same transport layer provides:

- A single-core shared transport object `TiKvTransport`, centrally managing the PD client, `TsoBatcher`, per-Store `BatchCmdMux`, Region cache, and health feedback
- A lightweight view `KeyspaceHandle`, reusing the same `TiKvTransport` per slot, each injecting and validating its 4-byte `x{keyspace}` prefix and independently accounting for overhead
- In-core caching routed by Region and hot Bucket, with Misses coalesced and clamped to the keyspace's MemComparable boundary
- `NotLeader` and `EpochNotMatch` directly update the cache without additional PD access; when a Bucket version mismatches, the boundary is refreshed in place
- Per-Store connection pool and `BatchCmdMux`, reusing the same multiplexed stream for small requests and feeding back `slow_score`
- Single-core TSO micro-batching, merging requests within the same tick into one PD call
- 1PC, Async Commit, optimistic Pipelined DML, and pessimistic lock transactions; if any Region falls back to 2PC, the whole transaction is downgraded
- A lock resolver composed of `CheckTxnStatus`, `CheckSecondaryLocks`, and `ResolveLock`/`ResolveLockLite`
- Single-Region Coprocessor and per-Store `StoreBatchTask` scheduling, with page sizes growing geometrically
- Two result decoders, `TypeChunk` and `TypeDefault`, supporting `VectorFloat32`, null bitmaps, and variable-length columns
- `EventFeedV2` uses long-lived connections for change subscriptions, emitting events in `(commit_ts, start_ts)` order; when old values are missing, it backreads using `commit_ts - 1`

## Usage

`MockCluster` is a deterministic in-memory simulator, compiled only when the `mock` feature is enabled. Release builds disable this feature by default and do not include the simulated cluster or the third TiPB interpreter. When enabled, multiple clients from different keyspaces can share the same simulated cluster.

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

For a real cluster, first establish a single-core shared transport via `TiKvTransport::connect_pd`, then parse the `KeyspaceLayout` by slot to obtain multi-engine `KeyspaceHandle` views:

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

`resolve_keyspace` and `resolve_keyspace_layout` only accept keyspaces in the `Enabled` state; when auto-creation is enabled, they create the keyspace via the PD HTTP API v2 and then reload.

`H2Cfg::compression` is transparently passed to the PD client, each Store connection established on demand, and the CDC long-lived connection; compression is disabled by default.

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

## Interfaces

### Transactions

The entire repository has a single transaction state machine `TiKvTxn<B>`, where `B` is `MockTiKvClient`, `TiKvClient`, or the unified `KvBackend`. With the `mock` feature enabled, `TiKvTxn::begin_mock` directly starts an in-memory transaction, while `begin` / `begin_at` accept any `KvClient` backend.

`TiKvTxn<B>` fixes the `keyspace_id` at construction:

- `keyspace_id`, `assert_keyspace`: Enforce the single-keyspace constraint at commit, prewrite, and pessimistic lock entry points, rejecting cross-keyspace transactions
- `put`, `delete`, `lock_key`, `shared_lock_key`: Write to the local buffer
- `lock`: Exclusive pessimistic lock; uses `WakeUpModeForceLock` for a single key and `WakeUpModeNormal` for multiple keys
- `lock_shared`: TiKV 9 shared lock; multiple shared holders can coexist, while exclusive and shared locks are mutually exclusive. The real client sends `Op::SharedLock` with `TXN_PROTOCOL_VERSION`
- `flush_chunk`, `buffer_batch_get`: Early flush and read-your-writes for optimistic Pipelined DML
- `commit`: Single-Region uses 1PC, bounded cross-Region transactions use Async Commit, otherwise 2PC
- `rollback`: Release locks and discard the buffer

`LockedKey::shared_lock_li` recursively expands the shared lock container within `LockInfo`; `LockResolver` resolves the holders inside each container one by one, avoiding clearing only empty containers.

`TimeoutBudget` determines `max_execution_duration_ms` and the lock-wait budget. Lock-wait timeouts return `55P03`,
while statement and transaction timeouts map to `57014` and `25P04` respectively.

### keyspace

`KeyspaceCodec` precomputes the four-byte prefix and a never-empty upper bound.

- `pack_key`, `strip_key`: Inject on egress, validate on ingress
- `pack_range`: Replace an empty upper bound with the keyspace upper bound
- `mce_bound`: Used by PD's `ScanRegions` and CDC's `ObservedRange` for clamping
- `assert_keyspace_id`: Validates that the codec's target keyspace ID is correct
- `resolve_keyspace_layout`: Parse (and optionally create) multiple `KeyspaceSlot` in the order defined by `KeyspaceLayout`
- `validate_unsafe_destroy_range`: Locally rejects cross-keyspace ranges, empty ranges, and system table ranges

`unsafe_destroy_range` is validated before being sent to Store and cannot be bypassed.

### Coprocessor

`CoprClient::execute` receives a `DagPlan`:

- When caching is enabled, sends a single `Coprocessor` per Region.
- When caching is disabled, merges requests per Store into a `StoreBatchTask`.
- If `TopN` or a partitioned `Limit` is present, sets `paging_size` to zero.

`anydb_copr::compile_expr_ir` compiles `ExprIr` into `tipb::Expr`; expressions that cannot be pushed down return a local error. Wire type tags are uniformly provided by `anydb_kv::field_tp`, avoiding separate implementations for decoding and pushdown compilation.

### Resource Metering

`RpcUsage { tikv_cpu_ns, processed_key_cnt, processed_byte_cnt, write_byte_cnt }` aggregates the TiKV cost of a single request.

- `RpcUsage::accumulate` reads `time_detail_v2.process_wall_time_ns`, `scan_detail_v2.*`, and `write_detail.process_nanos` from `ExecDetailsV2`.
- Requests whose source begins with `internal_` (GC, CDC, statistics, DDL, billing compression, archiving) are not counted toward tenant billing.
- `CoprBatch::usage`, `TiKvClient::usage` / `take_usage`, and `KeyspaceHandle::usage` / `take_usage` expose their respective accumulated values via single-core `Cell`s, so that multiple engine views sharing a transport do not interfere with each other.

### CDC

`CdcClient::subscribe` registers streams using MemComparable ranges for `KvApi::TiDb`, `OldValue`, and the keyspace.

Each event is validated against the keyspace prefix, stripped of it, and then emitted. `filter_loop` filters out replicated writes whose low 8 bits are non-zero.

### Garbage Collection

`GcCoordinator` uses PD 9's native GC Barrier and no longer uses the deprecated safe-point interface:

- Barrier identifiers have the form `anydb_ks{id}_slot_{slot}`.
- Only the lease holder installs barriers via `SetGCBarrier` and removes them via `DeleteGCBarrier`.
- The transaction safe point is advanced via `AdvanceTxnSafePoint`, and PD derives the GC safe point based on `gc_life_time`.
- Ranges may only be destroyed once both the transaction safe point and GC safe point reported by `GetGCState` are no earlier than `drop_ts`.
