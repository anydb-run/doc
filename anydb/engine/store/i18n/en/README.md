# anydb_store

Row storage and transaction routing for anydb.

Row data is encoded in TiKV Row Format v2 with a CRC32 checksum; `values` carries tagless v2 payloads (integers in minimal-width little-endian, floats in an 8-byte comparable encoding, text and vectors as raw bytes), aligned with TiKV's `write_v2_as_datum`. Checksum bytes are computed per the `i64_le`, `u64_le`, `u32_le(len) || raw` convention in `encode_for_checksum`. Checksums are recomputed directly on raw payload slices, so partial-column projections do not decode or copy unrequested columns. On reads, projection is applied via a column mask; missing columns automatically take `ColumnMeta::default_val`, so `ADD COLUMN DEFAULT <constant>` does not require rewriting existing rows.

Each read/write key in Mode A's shared table includes an `_scope_id`, and the scan range is clamped to `[0x04 || scope, 0x04 || (scope + 1))`, preventing cross-organization reads.

The transaction layer uniformly drives three modes: pessimistic, optimistic, and pipeline. Single-key point locks use `WakeUpModeForceLock`; multi-key batch locks use `WakeUpModeNormal`. `FOR SHARE` / `FOR KEY SHARE` map to TiKV 9 shared locks, and `FOR UPDATE` / `FOR NO KEY UPDATE` map to exclusive locks. Both support `NOWAIT` and `SKIP LOCKED`.

`READ COMMITTED` enables `RcCheckTs` by default: conflicts are retried with a bounded budget within `TimeoutBudget`; paginated scans reopen the entire scan when refreshing timestamps, preventing a single statement from observing different snapshots across pages.

`SAVEPOINT` saves writes, `NOTIFY` calls, and per-key lock strengths in the local overlay layer by depth. Rolling back a subtransaction releases only the row locks newly added in this layer; when this layer upgrades an outer-layer shared lock to an exclusive lock, rollback downgrades it back to a shared lock while the outer-layer lock remains untouched. Locks to be released are deduplicated via a hash set, and rollback cost is proportional to the number of locks in this layer.

`SERIALIZABLE` uses `Mutation::Lock` on point-read keys and table-level `SYS_SSI_EPOCH` version-row checks to reject concurrent write skew at commit time and returns `40001`. Both read-set locks and epoch-row prewrites carry `DoConstraintCheck` to prevent TiKV 9 from skipping version-conflict checks. When calling `SqlTxn::scan*` directly, the epoch is registered per range prefix: unsigned or common-handle primary keys and Mode A scopes are indistinguishable at the byte level, so both an unscoped and a candidate-scoped epoch are registered simultaneously to prevent Mode B scans from missing table-level phantom reads. The epoch for the same table or scope is read only once.

## Usage

The following example enables the `mock` feature and drives an in-process simulated cluster directly:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Writes remain in the local overlay layer and enter TiKV only at commit time.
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
- `encode_row`, `decode_row`: Row v2 encoding and decoding. Payloads are untagged; `decode_row` recomputes CRC32 on the raw payload per the TiKV specification.

### Transactions

- `SqlTxn::begin_mock`, `begin_tikv`: Creates a transaction. `SqlTxnCfg` specifies the isolation level, concurrency mode, `txn_source`, and timeout budget. `begin_mock` is compiled only when the `mock` feature is enabled; production builds do not include the in-process simulated cluster by default.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: Point reads consult the overlay first, then read the TiKV snapshot. `batch_get` sends only keys that missed the overlay into a single batch snapshot read. Scans read in pages and merge local writes; local deletions do not cause the result to fall below `limit`. Range scans after pipeline flushing return unsupported.
- `SqlTxn::lock_key_li`, `get_for_update`: Acquire locks according to `LockStrength` and `LockWait`. `NoWait` returns `55P03`; `SkipLocked` skips conflicting keys.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: Subtransaction writes and notification buffering. The base depth does not record undo logs for the overlay layer above it. `RELEASE` and `ROLLBACK TO` directly move subtransaction logs into the parent layer without per-key cloning.
- `SqlTxn::flush_chunk`: Enables pipelined flushing only when no pessimistic locks or savepoints are held; after flushing, `ROLLBACK TO SAVEPOINT` is rejected.
- `SqlTxn::commit`, `rollback`: Performs SSI validation before commit; rollback immediately releases all locks. Real TiKV uses the `RcCheckTs` point-read set at `start_ts` to detect concurrent commits in a single pass, without requesting additional PD timestamps; the simulator queries the local version table.
- `SqlTxn::attach_schema_validator`: Attaches a node-local lease proof; if the lease is valid and the version matches, the commit skips directory reads, otherwise (expired lease or version mismatch) it falls back to the authoritative directory fence check.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Records `UsageDelta` (row bytes, index bytes, rows written) per savepoint depth; `RELEASE` merges, `ROLLBACK TO` discards, and values are folded only into `TxnOutcome.usage` on `COMMIT`.

### State and Errors

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; after failure, only rollback is permitted, error code `25P02`.
- `Error::sqlstate`: `40001` serialization failure, `55P03` lock unavailable, `57014` statement timeout, `25P04` transaction timeout, `25P03` idle-in-transaction timeout, `25006` read-only transaction, `0A000` unsupported; wrapped directory and index errors retain their own SQLSTATE, consistent with `to_pg_diag().sqlstate`.
