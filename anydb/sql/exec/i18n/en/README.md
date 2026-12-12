# anydb_exec

Vectorized pull executor for PostgreSQL 19 on TiKV 9.

It turns a bound plan into a single-core pipeline: TiKV DAG and point lookups emit row batches, while local operators handle joins, aggregations, window functions, recursive CTEs, writes, `COPY`, and spill-to-disk, with cancellation and statement/transaction deadlines checked at every batch boundary.

## Usage

```rust
use hio::MockRuntime;
use anydb_base::{OwnedDatum, SqlType, TimeoutBudget};
use anydb_exec::{ExecContext, PhysExec, ValuesExec};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let rt = MockRuntime::new()?;
  rt.block_on(async {
    let mut exec = PhysExec::Values(ValuesExec::new(
      vec![SqlType::Int8],
      vec![vec![OwnedDatum::Int8(1)]],
    ));
    let mut ctx = ExecContext::new(TimeoutBudget::empty());
    let chunk = exec.next_chunk(&mut ctx).await?.expect("batch");
    assert_eq!(chunk.row_len(), 1);
    Ok::<(), Box<dyn std::error::Error>>(())
  })?;
  Ok(())
}
```

## Operators

- The extended protocol's `max_row` is applied only when the root node calls `PhysExec::pull_portal`; `next_chunk` between parent and child operators always pulls full batches.
- Hash joins use a static `xor_filter` runtime filter: negative hits skip the exact bucket lookup, while positive hits still perform equality checks. When the build side exceeds `work_mem`, it switches to Grace hash partitioning; once partitions stop shrinking, it falls back to a block nested loop to avoid infinite recursive spilling.
- Sort and spill segments use `anydb_frame` frames with CRC32; filters that fail validation are discarded outright and replaced with unfiltered scans. Ordered segments preserve the caller's `SortKeySpec` order, and descending keys disable memcomparable summaries.
- `SpillManager` writes using `hio_buf::AlignedBuf`, deletes the corresponding `spill-{id}.run` file when a segment is discarded, and releases all segments on `Drop`.
- `DmlHostSpi` is a protocol-agnostic write host contract. On the non-deferred path, `InsertExec` first allocates identifiers, runs `before_row` and generated columns, and verifies partitions before probing for arbitration; on the deferred path, it probes first and allocates and rechecks only on a miss. `UpdateExec`, `DeleteExec`, and `MergeExec` call `before_stmt`, `before_row`, generated columns, `CHECK`, partition redirection, and foreign keys in order, with custom indexes always maintained after the storage write succeeds, followed by `after_row` and `after_stmt`. Routing completes before locking and probing: the schema fence is set before writing to a subpartition, and `UPDATE` and `DELETE` remap handles using `target.projection`; when the primary key or partition key changes, the old row is deleted before the new row is inserted, and the unique key is re-probed in the target subpartition. The default implementation validates only nulls and encodes the primary key, and dialects with triggers override the corresponding hooks.
- `defer_auto_id` and `defer_default` are evaluated uniformly on `DmlHostSpi` via `target_meta`, `has_before_insert_trigger`, and `has_partition_key`, and overrides of these methods by an outer host are not silently overwritten by an inner `DmlHost`. Deferral occurs only when there is an explicit non-null arbitration, the conflict expression does not read `EXCLUDED.<column>`, and the column is not part of a `BEFORE INSERT` trigger, `CHECK`, partition key, generated column, or any unique key. An omitted column's `DEFAULT nextval(...)` can likewise wait for arbitration probing, and the sequence value is not consumed on a conflict hit; when the same row has both deferrable and non-deferrable default columns, the non-deferrable columns are evaluated before the first probe, while the deferrable columns retain empty placeholders and are evaluated only if the probe misses, following the same order even when no autonomous columns are present.
- `SysViewHostSpi` emits system views batch by batch through `open_scan`, `next_batch`, and `close_scan` handles; `SysScanExec` opens the handle on the first pull and closes it once batches are exhausted. When `LIMIT` truncates early, or a parent operator errors or is cancelled, `Drop` closes unread handles via a cold path. `PgSysViewProvider` uses a `VecDeque` to pop batches from the front, avoiding repeated slice copies.
- `DataChunk` uses one strongly typed, compact lane per column: fixed-width scalars use contiguous native arrays, text, bytes, and `jsonb` use contiguous byte buffers plus `u32` offset tables, and null bitmaps are stored alongside their columns. Filtering only rewrites the `SelVec` selection without copying column data; `CoprBatch` connects to these lanes through a single projection.
- `InsertExec` supports `ON CONFLICT DO NOTHING / DO UPDATE / DO SELECT`, `RETURNING WITH (OLD, NEW)`, conflict detection for primary and secondary unique indexes, the exact lock strength of `DO SELECT`, and allocating AutoID only after arbitration probing misses. Arbitration indexes are probed before other unique constraints: expression arbitration accepts only bound indexes, ordinary-column arbitration matches only ordinary indexes with the same column set, and when the target is empty, any primary key or unique key can match; only when arbitration misses are conflicts with the remaining constraints reported as `23505`. Entries downgraded by `NULLS DISTINCT` to ordinary records are neither locked nor included in conflict detection. When `DO UPDATE` rewrites a partition key, the row is moved from the old partition to the new partition, and rewriting a row already inserted in the same statement returns `21000`. Omitted columns are filled with catalog defaults.
- `UpdateExec` and `InsertExec` pull input chunk by chunk and stream `RETURNING WITH (OLD, NEW)`; unique index expressions are compiled once at construction, and rows whose primary key or secondary unique key changes are all moved via `replace_row`, reusing the same conflict detection. For `UPDATE ... FROM`, rewritten handles are registered only after locking rows and passing `WHERE` and `BEFORE`, and later duplicate matches are skipped outright, so `21000` is not falsely reported; when a table without a primary key moves across partitions, the host allocates a new handle.
- `UpdateExec`, `DeleteExec`, and `MergeExec` maintain primary, unique, and secondary indexes through `TableStore`, custom indexes are updated only after the storage write succeeds, and a delete miss does not touch indexes; a cross-partition `UPDATE` validates the target partition's maintained secondary unique indexes in addition to the target partition's primary key, and rejects writes on read-only layers. Unique probing in the target subpartition is compiled with the subtable's full projection, remapping both row values and column identifiers.
- `MergeExec` executes the PG 19 `MERGE` clause sequentially; equality joins probe the target via a hash index, and when a target row is matched by multiple source rows it returns `21000`. Target rows first pass through the `USING` strategy, and new rows produced by `UPDATE`/`INSERT` then pass through `WITH CHECK`; failure returns `42501`. All predicates and assignments are evaluated asynchronously; `nextval`/`currval` may be re-evaluated within the statement. `UPDATE` supports partition migration; `INSERT` allocates handles for tables without primary keys and recompiles unique probes per subpartition, while mutable default values for omitted columns are evaluated by the host. When a concurrent delete causes a locked row to vanish, the `DELETE` branch does not fire `AFTER` triggers nor emit `RETURNING` output.
- In `InsertExec`, `DO UPDATE` evaluates on `old_row || new_row`; the `EXCLUDED` column reads the row to be inserted; the new row also passes through `WITH CHECK`.
- `IndexLookUpExec` streams ordered, deduplicated index pages into a bounded `batch_get`, dynamically increasing page size and applying residual selection.
- `TableSampleExec` first intersects `LocalRegionCache` boundaries with table ranges, then strips the keyspace prefix: `REGIONS()` takes one row per Region, while `BERNOULLI` and `SYSTEM` sample by row or by entire Region, respectively.
- `AnalyzeExec` constructs a native `REQ_TYPE_ANALYZE` request, uses `internal_stats` for measurement and `not_fill_cache`, and writes histograms, FM-Sketches, and MCV statistics into `SYS_STATS`. For index statistics on the local fallback path, it directly samples secondary-index prefixes and computes NDV, MCV, and histograms per index key column.
- `CopyFromExec` incrementally parses text and CSV rows, supporting quoted multi-line fields and double-quote escaping; pipelined flushing is used only in optimistic, lock-free, savepoint-free transactions. The pessimistic path first locks the primary key and all unique probe keys; the `WITH CHECK` row strategy is enforced via asynchronous predicate evaluation. `CopyToExec` formats block by block per input batch; CSV follows RFC 4180 quoting, double-quote, and newline rules, distinguishing `NULL` markers from same-named literals; each block's formatted result is accounted in `work_mem`.

## Boundaries

- `NULL` does not enter the equality-join filter; when the build side contains `NULL`, the `NOT IN` short-circuit is disabled. In merge joins, `(NULL, NULL)` is never equal; an empty build side still preserves `NULL` probe rows for `Left`, `Full`, and `Anti`.
- Never use `xor_filter` for exact deduplication.
- `PointGet` and `IndexLookUp` always retain residual selection, Mode A scope prefixes, and pessimistic locks; every wait on TiKV, KV, or lock acquisition races against cancellation and the deadline.

## Compilation and Hot Paths

`compile::compile` lowers `PlanIr` to `PhysExec`: filters, projections, limits, deduplication, sorting, aggregation (including grouping sets and `HAVING`), windowing (including `QUALIFY`), hash joins, set operations, CTE references, correlated `LATERAL`, and recursive CTEs are generated directly by the compiler; leaves that require storage handles—TiKV DAG, point queries, index table lookups, system catalogs, DML, and `ANALYZE`—are injected via the `LeafBuilder` static contract. `LeafBuilder` is shared by the compiler and the executor: correlated `LATERAL` rebuilds the right subtree per left row, and recursive CTEs rebuild the recursive step iteratively per working-table iteration.

- Compound `ON` predicates are split into equality keys on columns from both sides and residual predicates: keys go into hash buckets, and residuals are validated on `left_row || right_row`, with consistent semantics across `INNER`/`OUTER`/`SEMI`/`ANTI`.
- Scalar, `EXISTS`, and constant-left-value `IN` subqueries are executed once before the first fetch, with results written to slots shared across expressions; correlated subqueries that require outer rows are evaluated per row. On the query side, `CorrelatedSubqueryExec` replays the subplan; correlated subqueries within DML are refreshed by `DmlCorrelatedSubquery` after locking the current row, and `wrap_subquery` excludes these references from one-shot pre-evaluation.
- `HAVING`, `QUALIFY`, and projections above aggregates or windows read result columns appended by operators through slot channels.

- `EvalScratch` is attached to `ScalarExpr::Bound` to reuse literal slots and uses `SmallVec` to reuse column and parameter channels, so per-row evaluation performs no further allocation.
- `SUM` accumulates in `i128` or `BigDecimal`, keeping sliding-window rollback and overflow switching symmetric; `sum(int2/int4)` is widened to `int8` per PG rules, `sum(int8)` and 128-bit inputs return `numeric`, with non-saturating truncation.
- `HierarchyExec` decomposes `CONNECT BY` equality conjunctions into `PRIOR` columns and child-row pairs, building a parent-key adjacency index in a single scan; depth-first traversal uses an active-path set for cycle detection, and `SYS_CONNECT_BY_PATH` is incrementally concatenated from a path buffer with retractable length, yielding overall complexity of linear scan plus output size.
- `AggregateExec` folds the hash table directly upon receiving input and meters `work_mem` in bytes, covering grouping-key heap memory, the `DISTINCT` set, and mutable state such as `string_agg`, `array_agg`, and `jsonb_agg`; on exceeding the limit, it flushes to spill partitions by group hash. When output has not spilled, it pages from the in-memory table; when spilled, it loads partitions one by one—if a single partition still exceeds `work_mem` after folding, it is rehashed into subpartitions with increasing depth and independent salts, then streamed out subpartition by subpartition so that skewed data does not remain entirely in memory; when neither recursive spill devices nor a spill directory are available, a single partition exceeding `work_mem` returns an out-of-memory error directly, with no unbounded retention. Multiple grouping sets are likewise constrained by `work_mem` or the spill directory.
- `SequenceExec` steps through `START`, `INCREMENT`, `MIN`, `MAX`, and `CYCLE` for each sequence via its independent `SequenceMeta`, using `checked_add` to handle the `i64::MAX` and `i64::MIN` boundaries. When a distributed `AutoIdCache` is configured, any valid metadata is deterministically mapped to its corresponding value from a cross-node persistent monotonic tick; past a boundary it wraps precisely per `CYCLE` or reports exhaustion. Without a cache, a local cursor is used.
- `SortedExec::with_limit` uses a `BinaryHeap` to retain the smallest N rows, immediately evicting any row that exceeds the limit.
- Unique-conflict detection compiles and evaluates the expression key and partial-index predicates, checking only the rows that actually enter the index.
