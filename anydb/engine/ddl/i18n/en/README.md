# anydb_ddl

The online DDL and materialized-view refresh layer of anydb.

`DdlJob` is distributed across multiple shards of `SYS_DDL_JOB` via `hash64(org_id)`; `CREATE`, `ALTER`, and `DROP` from different organizations each use their own keys, with no global lock and no hot rows.

`TRUNCATE` allocates a replacement physical table ID and `DROP TABLE` detaches the table description, both within a single catalog transaction; the retired physical range (rows and all secondary index entries) is written into the GC queue. Range destruction is driven by `GcQueue::drain` and `GcQueue::advance_and_drain` (also exposed through `anydb_runtime::runtime::advance_gc`): `KvStore::delete_range` is invoked only after the GC safe point has passed `drop_ts`, so the foreground cost is independent of the table size.

`CREATE INDEX` advances through four stages: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. From `WriteOnly` onward, new writes maintain the index; during `WriteReorg`, existing rows are backfilled in bounded transactions; only the `Public` state is visible to the optimizer, and the progress of each stage is recorded in `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <constant>` only updates `ColumnMeta::default_val` and increments `table_version`; the read side fills in the column with the default value without requiring a scan. Volatile defaults such as `random()` and sequences are backfilled in bounded batches instead.

`ALTER TABLE` only rewrites the catalog descriptor and OID mapping; changing the physical table ID is prohibited. To change the physical identity, `TRUNCATE` must be used.

Table flashback (`DdlExecutor::flashback_shared`) fences concurrent DML with an exclusive durable table lock and pins the GC safe point at `target_ts` through a unique GC barrier in both the data and control-plane keyspaces; the barrier is re-read to prove it took effect, and rows plus all secondary indexes are restored in bounded diff transactions. `target_ts` must be in the past and not below the GC safe point.

Materialized views support atomic table-swap full refresh and concurrent refresh based on unique-key outer joins. The concurrent refresh reads snapshots on both sides paged by unique key and commits the minimal delta in bounded transactions, without loading either snapshot into memory in its entirety. CDC incremental maintenance accepts only algebraically maintainable queries and uses the `SYS_IVM_LEASE` single-writer lease to fence multi-node refreshes.

All catalog writes are committed in the same transaction as their `commit_ts`, so structural changes and DML observed by CDC are strictly ordered by commit sequence.

## Usage

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_mock_kv::spi::MemKvStore;

async fn demo(
  store: MemKvStore,
  queue: DdlQueue<MemKvStore>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(store, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // DDL from the same organization is serialized; other shards are unaffected.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interface

### Sharded Queue

- `DdlQueue::new`, `shard_of`: hash organizations into fixed shards.
- `DdlQueue::submit`, `next`, `pending`, `complete`: Write, read, and remove tasks within a shard.
- `DdlQueue::try_lease`: Lease a single shard; different shards can be leased concurrently.

### Table Rebuild and Reclamation

- `DdlExecutor::truncate_table`: Allocates a replacement physical table ID, increments `table_version`, and returns the GC task covering the retired physical range.
- `DdlExecutor::drop_table`: Detaches the table descriptor and OID mapping, and registers all ranges.
- `DdlExecutor::alter_table`: Increments the table version and atomically rewrites the descriptor and OID mapping; changes to the physical identity are rejected.
- `DdlExecutor::create_index`: Creates an index online; returns the final descriptor, backfilled row count, `job_id`, and shard. On failure, the job is marked `Failed`, and already-committed stages can be resumed from that point.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` and `TRUNCATE` zero out the logical byte counter for the affected table at commit time, so the billing side does not need to wait for drift reconciliation.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: Remove ranges only after the safe point has passed `drop_ts`.
- `GcQueue::acquire_lease`: Acquire or renew the lease via compare-and-write on the catalog row; under concurrent contention, only one core succeeds, and expired leases are fenced with a higher `lease_epoch`.
- `prefix_next`, `table_range`: Overflow-free range upper bound; at `i64::MAX`, the range ends at `b'u'`.

### Columns and Recovery

- `DdlExecutor::add_column`: Constant defaults are written directly to the catalog; volatile defaults return a `BackfillJob`.
- Index backfilling uses `loser_tree` to merge ordered segments by key and value. Each segment only needs to retain its current candidate item, and identical entries are emitted in segment order.
- `DdlExecutor::run_backfill`: Rewrites existing rows in batches over the table range. Requests carry `not_fill_cache` and `internal_ddl` provenance; on write conflicts the batch is shrunk and retried. The loop cooperatively yields between iterations, and the whole operation is bounded by a `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: Fences concurrent DML with an exclusive durable table lock, pins the GC safe point at `target_ts` with a unique GC barrier, and restores rows and all secondary indexes in bounded diff transactions.
- `load_table`: Reads the latest table descriptor by catalog object key.

### Materialized Views and Incremental Maintenance

- `MatView`: view identifier, name, visible physical table, monotonically increasing refresh generation, whether populated, and a list of candidate unique indexes. `MatView::new` creates a populated view; `MatView::new_without_data` creates an unpopulated view.
- `UniqueIndex`, `UniqueIndexSpec`: Unique index descriptors required for concurrent refresh; only valid, non-partial, non-deferred, non-expression single-column unique indexes can be used for delta matching.
- `validate_concurrent`: Rejects concurrent refresh on unpopulated views or views lacking a suitable unique index, returning `55000`.
- `refresh_full`: Atomically swaps `phys_table_id`, hands the old table's ranges to `DestroyHost` for deferred reclamation, and advances the refresh generation.
- `refresh_concurrently`: Reads new and old snapshots in pages keyed by unique keys and commits the minimal diff within a bounded transaction; `begin_refresh` first acquires a per-view refresh fence, a second concurrent refresh immediately receives `RefreshEpochChanged`, and on mid-way failure the fence is released and the view is marked for a full reload, preventing the visible table from lingering in an unmarked half-refreshed state.
- `MatViewHost`: The host responsible for table swapping, shared read timestamps, paged snapshot scanning, single-transaction diff application, and refresh-fence acquisition and failure release; diff application must validate `expected_phys_table_id` and `expected_refresh_epoch`.
- `ViewShape`, `action_for`: Determines whether a query is incrementally maintainable; single-table filter-projection, bounded primary-foreign-key inner joins, and `COUNT`/`SUM`/`AVG` produce a `Delta`; all other cases fall back to a full refresh.
- `ivm_lease_key`: The incremental maintenance lease resides in `SYS_IVM_LEASE`, keyed by organization, database, and view.
- `acquire`, `renew`, `mark_applied`, `release`: Maintains the lease via compare-and-write; `acquire` rejects a zero-owner sentinel (returns `22023`), an expired lease is taken over at a higher epoch, and the old writer is fenced on its next write.
