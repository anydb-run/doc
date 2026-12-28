# anydb_store

Row storage and transaction routing for anydb.

Row data is encoded in Row Format v2 with a CRC32 checksum; `values` carries tagless v2 payloads (integers in minimal-width little-endian, floats in an 8-byte comparable encoding, text and vectors as raw bytes), aligned with `anydb_tuple`. Checksum bytes are computed per the `i64_le`, `u64_le`, `u32_le(len) || raw` convention in `encode_for_checksum`. Checksums are recomputed directly on raw payload slices, so partial-column projections do not decode or copy unrequested columns. On reads, projection is applied via a column mask; missing columns automatically take `ColumnMeta::default_val`, so `ADD COLUMN DEFAULT <constant>` does not require rewriting existing rows.

The transaction layer uniformly drives three modes: pessimistic, optimistic, and pipeline, built directly on `anydb_spi_kv::KvStore`. `FOR SHARE` / `FOR KEY SHARE` map to `LockMode::Shared`, and `FOR UPDATE` / `FOR NO KEY UPDATE` map to `LockMode::Exclusive`; both support `LockWaitPolicy::NoWait` and `LockWaitPolicy::SkipLocked`.

`READ COMMITTED` refreshes statement-level snapshots via `begin_stmt_snapshot` by default: conflicts are retried with a bounded budget within `TimeoutBudget`; paginated scans reopen the entire scan when refreshing timestamps, preventing a single statement from observing different snapshots across pages.

`SAVEPOINT` saves writes, `NOTIFY` calls, and per-key lock strengths in the local overlay layer by depth. Rolling back a subtransaction releases only the row locks newly added in this layer; when this layer upgrades an outer-layer shared lock to an exclusive lock, rollback downgrades it back to a shared lock while the outer-layer lock remains untouched. Locks to be released are deduplicated via a hash set, and rollback cost is proportional to the number of locks in this layer.

`SERIALIZABLE` uses point-read locks and table-level `_s` range-epoch checks to reject concurrent write skew at commit time and returns `40001`. Both read-set locks and epoch-row prewrites validate live locks and committed range epochs before commit; single-row writes without predicate ranges retain the single-shard fast path. When calling `SqlTxn::scan*` directly, the epoch is registered per range prefix: unsigned or common-handle primary keys and Mode A scopes are indistinguishable at the byte level, so both an unscoped and a candidate-scoped epoch are registered simultaneously to prevent Mode B scans from missing table-level phantom reads. The epoch for the same table or scope is read only once.

## Relational Indexes and Ranges

Secondary-index point lookups and range scans read through the current transaction's `lookup` and `range`, sharing the same snapshot and write set as the base table. Partitioned tables must explicitly provide the shard key. Calling `lookup_in_shard_bounded` bounds the number of returned rows and reports whether more matching rows remain.

The engine's `fetch_range(table, col, budget)` independently reserves half-open `[start, end)` ID ranges. Transaction rollbacks leave gaps. A zero budget reads only the current watermark without advancing it on overflow.

## Usage

The following example drives transactions directly against the in-memory backend `MemKvStore`:

```rust
use anydb_mock_kv::spi::MemKvStore;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(store: MemKvStore) -> Result<(), Error> {
  let mut txn = SqlTxn::begin(store, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Writes remain in the local overlay layer and enter the KV store only at commit time.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interfaces

### Row Storage

- `TableStore::new`: Binds the table descriptor and primary-key columns, and validates the physical table ID and Mode A scope.
- `TableStore::row_key`, `row_range`: Scoped row keys and ranges.
- `TableStore::get`, `batch_get`, `scan`: Read by column mask, filling missing columns with catalog defaults. `batch_get` first consults the transaction overlay, then merges the remaining keys into a single snapshot batch read for `BatchPointGet` and `IndexLookUp` table lookups.
- `TableStore::scan_index`: Scans a secondary index. Under `SERIALIZABLE`, it also registers the table-level predicate version. Key ranges convert `Included` / `Excluded` endpoints into half-open scan boundaries.
- `TableStore::put_row`, `insert`, `update`, `delete`: Writes and secondary index maintenance. `put_row` does not maintain indexes. When `tier_policy` rejects a write, `Error::ReadOnlyTier` (`25006`) is returned. `insert` attaches `Assertion::NotExist` to the primary row key and non-downgraded `NULL` unique-index keys; duplicate inserts are rejected by prewrite. Deletions and updates reuse the length of the already-read original row; deletion decodes only the key and predicate-required columns. Covering-index deletion uses only `IndexSpec::key_of` to construct the key, so `INCLUDE` columns need not enter the deletion projection.
- `TableStore::prepare_backfill`: Generates a reusable index specification for online index creation, to be reused row-by-row by DDL backfill.
- `encode_row`, `decode_row`: Row v2 encoding and decoding. Payloads are untagged; `decode_row` recomputes CRC32 on the raw payload.

### Transactions

- `SqlTxn::begin`, `begin_with_start_ts`: Creates a transaction backed by any `anydb_spi_kv::KvStore`. `SqlTxnCfg` specifies the isolation level, concurrency mode, `txn_source`, and timeout budget.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: Point reads consult the overlay first, then read the KV snapshot. `batch_get` sends only keys that missed the overlay into a single batch snapshot read. Scans read in pages and merge local writes; local deletions do not cause the result to fall below `limit`. Range scans after pipeline flushing return unsupported.
- `SqlTxn::lock_key_li`, `get_for_update`: Acquire locks according to `LockStrength` and `LockWait`. `NoWait` returns `55P03`; `SkipLocked` skips conflicting keys.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: Subtransaction writes and notification buffering. The base depth does not record undo logs for the overlay layer above it. `RELEASE` and `ROLLBACK TO` directly move subtransaction logs into the parent layer without per-key cloning.
- `SqlTxn::flush_chunk`: Enables pipelined flushing only when no pessimistic locks or savepoints are held; after flushing, `ROLLBACK TO SAVEPOINT` is rejected.
- `SqlTxn::commit`, `rollback`: Performs SSI validation before commit; rollback immediately releases all locks. Reads and commits advance monotonically via `HlcTs` timestamps provided by the underlying `KvStore`.
- `SqlTxn::attach_schema_validator`: Attaches a node-local lease proof; if the lease is valid and the version matches, the commit skips directory reads, otherwise (expired lease or version mismatch) it falls back to the authoritative directory fence check.
- `SqlTxn::meter_reads`: Meters successfully read keys and values within the scope. Scans merge local writes first, then meter the final returned pages. Base-table reads count both row count and bytes, while secondary-index reads count only bytes. Empty results, writes by the current transaction (including flushed values), pages discarded by conflict retries, and duplicate reads during lock checks are not counted.
- `SqlTxn::record_usage`: Accumulates `RawUsageDelta` per savepoint depth; `usage_pending` inspects the current increment. `RELEASE` merges increments, `ROLLBACK TO` discards the rolled-back portion, and `COMMIT` returns the result via `TxnOutcome.usage`.

### State and Errors

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; after failure, only rollback is permitted, error code `25P02`.
- `Error::sqlstate`: `40001` serialization failure, `55P03` lock unavailable, `57014` statement timeout, `25P04` transaction timeout, `25P03` idle-in-transaction timeout, `25006` read-only tier, `0A000` unsupported; wrapped directory and index errors retain their own SQLSTATE, consistent with `to_pg_diag().sqlstate`.
