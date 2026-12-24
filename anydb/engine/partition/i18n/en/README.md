# anydb_partition

The declarative partitioning layer of anydb.

`RANGE`, `LIST`, `HASH`, and multi-level subpartitioning share a single partition directory. Each partition has its own `phys_table_id`, and `DROP PARTITION` only needs to destroy a single physical range, with execution time independent of historical row count.

Partition pruning does not depend on `TypePartitionTableScan`, which TiKV has yet to implement. The planner first prunes according to predicates, then expands the matching partitions into bounded-concurrency `Append` operations. Range routing performs a binary search over contiguous boundaries, list routing performs a single normalized tuple lookup, and hash routing performs a single modulo-based lookup.

For cross-partition `UPDATE`, one-phase commit is prohibited when the source and target physical tables differ; all such operations follow a single Percolator transaction. For materialized view refresh and CDC incremental maintenance, see `anydb_ddl`.

## Usage

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // Only a single scan is issued when one partition is matched; when tens of thousands of partitions are matched, the window still stays within budget.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interfaces

### Partition Directory

- `SchemeCfg`, `PartitionScheme::new`: Declare the partition key, strategy, and root table identity; validate boundary width, type, and overlaps during construction.
- `PartitionMeta`: Partition name, logical table ID, physical table ID, optional `TierPolicy` override, and lifecycle state.
- `PartitionDirectory::route`: Route to leaf partitions based on the partition key at each level, for use by `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: Prune according to `PartPred` and return a list of leaves sorted by range order; `Detached` partitions are automatically excluded.
- `PartitionDirectory::attach`, `create_default`: Before adding a new partition, scan the existing rows in the `DEFAULT` partition and reject the operation if the new boundary or an explicit partition is hit.
- `PartitionDirectory::set_tier_policy`: Override table-level policies on a per-partition basis; `Hash` partitions reject range-based automatic tiering.
- `begin_detach`, `poll_detach`, `drop_partition`: Two-phase detachment; first reject new writes and wait for all outstanding transactions in the partition and its sub-tree leaf physical tables to drain, then destroy those physical tables. Retriable on failure.
- `PartitionDirectory::publication_identity`: When `publish_via_partition_root` is true, the logical table ID is taken from the root table, while the physical table ID always points to the leaf partition.

### Fanout and Ordered Early Termination

- `FanoutBudget`: Wraps the adaptive window from `kv/flow`; `max_in_flight` determines the per-window concurrency cap.
- `AppendPlan::execute`: Submit scans in windows; the host executes them concurrently within each window. The number of windows grows linearly with the number of partitions, while the number of in-flight scans remains bounded.
- `AppendPlan::execute_stream`: Pass each completed page to the caller for consumption without retaining historical partition rows. If the callback returns `ControlFlow::Break`, stop immediately without scanning subsequent partitions, and check the statement budget at the start of each window.
- `OrderedAppendPlan`: When `ORDER BY` begins with the full range partition key and no residual filter predicates exist, scan partitions in order and terminate early. Default partitions, non-range strategies, or misaligned sort orders automatically fall back to a regular `Append`. An unconsumed short page is treated as a host violation.

### Cross-Partition Row Movement

- `MovePlan`: Source/target paths, two-level partition keys, old and new rows along with their index entries, and unique constraints requiring revalidation.
- `move_row`: Lock the old row and verify its values match the planned old row. Delete the old row and its indexes, validate the target boundary and unique constraints, then insert the new row and its indexes. Fire `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT`, and `RETURNING` triggers in PostgreSQL order; `BEFORE UPDATE` events carry both OLD and NEW values. If the locked row's values do not match, return `40001` to avoid moving a row that has been concurrently modified.
- When the source and target physical tables differ, `MoveTxnReq::forbid_one_pc` is always true; the backend still returns an error for one-phase commit.
- `MoveHost`: The `!Send` host responsible for locking, reading and writing rows and indexes, uniqueness probing, and trigger firing within a transaction.
