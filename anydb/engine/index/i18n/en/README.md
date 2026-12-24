# anydb_index

Secondary indexes, clustered values, vector indexes, and online backfilling in anydb.

Key-value encoding strictly aligns with TiKV 9's `IndexScanExecutor`: unique clustered indexes are written as `IndexValueForClusteredIndexVersion1`, while ordinary indexes append the handle to the end of the key. Both PostgreSQL's `NULLS DISTINCT` and `NULLS NOT DISTINCT` have well-defined semantics. Partial and expression indexes are evaluated locally before writing; `INCLUDE` covered columns are stored as local values, decoded by `KvScan` without being pushed down to TiKV.

Vector indexes provide a KV adjacency list and a `VectorFloat32` binary layout, partitioned by Mode A's `[0x04, scope]`, supporting L2, cosine, and inner-product retrieval. Online index creation follows the `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` state machine; only `Public` is visible to the optimizer.

## Usage

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // Decode key columns, INCLUDE columns, and handles without a table lookup.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfaces

### Keys and Values

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` is a fixed eight bytes; `Common` (covering all Mode A tables) uses the versioned header `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: decides whether to append the handle and value marker based on `UNIQUE NULLS [NOT] DISTINCT`; `IndexSpec::key_of` encodes only the key, for reuse by deletion and covering-index operations.
- `IndexSpec` caches the shared key prefix on first use; subsequent entries and decoding no longer re-validate the layout.
- `IndexSpec::decode`: restores key columns, `INCLUDE` columns, and handles.
- `supports_tikv_index_pushdown`: returns `false` when `INCLUDE` columns are present.

### Partial and Expression Indexes

- `ExprPlan`: compiled from the directory's bytes by `compile_expr`, reusing `anydb_expr`'s flat IR evaluation.
- `Maintainer::on_update`: when a predicate flips between `false/NULL` and `true`, only the corresponding entries are added or removed.

### Vector Indexes

- Cosine distance uses `vec_dist::l2_norm_f32` to compute the norm. Both the norm and dot product are accumulated in double precision, preserving the neighbor ranking order.
- `KvHnsw`: key ranges for adjacency rows, vector rows, tombstone rows, and the pending-merge queue; Mode A scopes provide natural isolation.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: writes, merges, tombstones, and retrieval. Retrieval completes searches on the sparse graph using bounded neighborhoods and will not degrade into a full vector scan.
- `KvHnswIndex::with_logical_prefix`: Replaces the SQL physical table prefix with the caller's logical prefix, enabling non-SQL engines such as Valkey Search to share the same implementation across independent organizations and recycling domains.
- `KvHnswIndex::with_hnsw_params`: specifies the `M` and `EF_CONSTRUCTION` parameters used when writing the initial configuration row.
- `UpperLayerCache`: a read-only adjacency-row cache backed by `BoundedLru`. On a hit, no additional tombstone-row read is issued; merges invalidate only the keys that were rewritten.

### Online Backfilling

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: decide whether to maintain writes and deletions based on the current state.
- `write_reorg_batch`: writes a bounded number of historical entries within a single TiKV transaction. When a one-phase commit returns `one_pc_commit_ts`, it finishes directly without sending a `Commit`. Two-phase commit uses the greater of `min_commit_ts` and `tso`; on commit failure it best-effort rolls back locks. Downgraded `NULLS DISTINCT` entries no longer carry `Assertion::NotExist`, so repeated backfilling will not trigger a spurious unique-constraint conflict.
