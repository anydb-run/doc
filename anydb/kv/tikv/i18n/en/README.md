# anydb_kv

Single-core TiKV 9 client, responsible for API v2 keyspace, PD TSO, Percolator transactions, pushed-down Coprocessor, and CDC.

All state remains on the current `hio` core, using `Rc`, `RefCell`, and `hio::sync`; no cross-thread sharing.

## Problems addressed

The remaining layers of anydb only handle relative logical keys. This crate is the only layer that injects and strips the `x{keyspace}` prefix,
And reject out-of-bounds keys, empty range upper bounds, and cross-organization destruction requests here.

The same transport layer provides:

- A single-core shared transport object `TiKvTransport`, centrally managing the PD client, `TsoBatcher`, per-Store `BatchCmdMux`, Region cache, and health feedback
- A lightweight view `KeyspaceHandle`, reusing the same `TiKvTransport` per slot, each injecting and validating its 4-byte `x{keyspace}` prefix and independently accounting for overhead
- Route by region and hotspot bucket. Batch point lookups send only cache-missed keys to PD, deduplicate in encoding order, and request in batches. A single operation holds the resolved region; cache eviction does not affect requests currently being grouped.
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

`resolve_keyspace` and `resolve_keyspace_layout` accept only enabled keyspaces. During automatic creation, the query, creation, and wait-for-enablement for each name share a 15-second timeout. If PD reports that a name already exists, re-query by name and verify the ID. While waiting for partition splitting, gradually increase the query interval.

Only when PD explicitly reports a transaction conflict that has been rolled back, and the name is still not found after backoff, will the creation request be resent, with a maximum of 5 retries. Permission and configuration errors are returned directly.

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
- `lock_shared` requests a shared lock. The client declares transaction protocol version 2, encoding shared pessimistic locking and shared prewriting separately. The outer layer of a shared lock represents a group of holders and must not be treated as a single holder. Only single-key exclusive locks can use forced-wakeup mode. Multi-key exclusive locks use normal mode; the return value is determined by the caller's read-value request.
- Optimistic transactions can use `flush_chunk` to write in batches. Before commit, the current transaction's scan can still read rows it has already flushed. Overwriting the same key again returns only the latest value; after deletion, the row is no longer returned.
- `commit`: Single-Region uses 1PC, bounded cross-Region transactions use Async Commit, otherwise 2PC
- `rollback`: Release locks and discard the buffer

If commit is canceled during region lookup, writes and locks remain in the transaction. Once prewriting for fast commit is issued, rollback is prohibited until the outcome is clear. After the server explicitly transitions to normal two-phase commit, cancellation while waiting for the commit timestamp is still rollable.

`TimeoutBudget` determines `max_execution_duration_ms` and the lock-wait budget. Lock-wait timeouts return `55P03`,
while statement and transaction timeouts map to `57014` and `25P04` respectively.

### keyspace

`KeyspaceCodec` precomputes the four-byte prefix and a never-empty upper bound.

- `pack_key`, `strip_key`: Inject on egress, validate on ingress
- `pack_range`: Replace an empty upper bound with the keyspace upper bound
- `mce_bound`: used for clamping PD's `BatchScanRegions` and CDC's `ObservedRange`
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
- Requests whose source begins with `internal_` (GC, CDC, statistics, DDL, billing compression, archiving) are not counted toward organizational billing.
- `CoprBatch::usage`, `TiKvClient::usage` / `take_usage`, and `KeyspaceHandle::usage` / `take_usage` expose their respective accumulated values via single-core `Cell`s, so that multiple engine views sharing a transport do not interfere with each other.

### CDC

`CdcClient::subscribe` registers streams using MemComparable ranges for `KvApi::TiDb`, `OldValue`, and the keyspace.

Each event is validated against the keyspace prefix, stripped of it, and then emitted. `filter_loop` filters out replicated writes whose low 8 bits are non-zero.

### Garbage Collection

Physical deletion must wait until neither old snapshots nor replication readers still reference the range. The replica read safety time cannot be used as permission for deletion.

After PD's mainline commit `9bb55e9acb1e` adopts the `nextgen` compilation option, it supports setting GC barriers per keyspace. The classic kernel in the same commit rejects this configuration. The system keyspace is queried by the name SYSTEM; its ID must not be assumed to be zero. When creating a new keyspace, explicitly specify `gc_management_type=keyspace_level`. The client rejects states of the global or other keyspaces. Validate the 24-bit keyspace ID before the request. Both setting and deleting a barrier must match its owning keyspace; after a barrier expires, it can be deleted repeatedly.

`GcCoordinator` advances only the transaction safety point. After lock cleanup is complete, the physical GC safety point must be advanced separately, and it must be confirmed that TiKV's GC threads operate within the same scope. Enabling physical GC based on this is prohibited until verification is complete.
