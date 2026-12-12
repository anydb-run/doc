# anydb_plan

PostgreSQL 19 semantic binding and TiKV 9 cost-based optimizer.

It binds the AST emitted by the parser into a type-complete logical plan, then splits that plan into TiKV coprocessor DAGs and local operators, and ensures that Mode A tenant boundaries are not bypassed.

## Usage

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::{BindContext, PlanNode, RoleContext, SchemaSnapshot, bind_sql};

fn main() -> Result<(), anydb_plan::Error> {
  let schema = SchemaSnapshot::from_ddl(
    "CREATE TABLE account (id int8 PRIMARY KEY, name text NOT NULL);",
  )?;
  let ctx = BindContext::new(
    TenantId::new(1),
    DatabaseId::new(1),
    "anydb",
    "alice",
  );
  let plan = bind_sql(
    &schema,
    ctx,
    RoleContext::role(RoleId::new(1)),
    "SELECT id, name FROM account WHERE id > $1",
  )?;
  assert_eq!(plan.output_li().len(), 2);
  Ok(())
}
```

## Name resolution

- A one-part name is first looked up in CTE and subquery scopes, then in `pg_catalog`, and finally resolved via `search_path`; `$user` expands to the current user name.
- A two-part name is `schema.table`; `pg_catalog` and `information_schema` are routed to the shared virtual catalog.
- A three-part name `db.schema.table` is accepted only for the current database or system catalogs; other databases require `allow_cross_db` to be explicitly enabled, and the name is resolved by the `db_id` in the catalog. Unknown databases return SQLSTATE `3D000`.
- Every table automatically exposes `tableoid` and `xmin`, both referenceable from `SELECT` and `WHERE`.
- All 100 virtual relations in `pg_catalog` and `information_schema` are registered in `virtual_relation`; column names, types, and nullability match the scanner column by column. `NOT NULL` columns also generate a `contype = 'n'` constraint. Billing views have fixed OIDs 9001–9005.
- System catalogs and billing views are read-only: `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `COPY FROM`, `ALTER`, `DROP`, `TRUNCATE`, `CREATE INDEX`, and `FOR UPDATE`/`FOR SHARE` all return `42501`, even for superusers; `COPY (SELECT ...) TO STDOUT` remains available.
- `RoleScope` (defined in `anydb_base`) restricts visibility of metering views: reading `pg_stat_tenant_usage` under `DatabaseScoped` returns `42501`.

## DML conflicts

`INSERT ... ON CONFLICT` is bound to `OnConflictPlan`: the arbitration column or constraint name must match a unique index; `DO SELECT` preserves the lock strength of `FOR UPDATE/NO KEY UPDATE/SHARE/KEY SHARE` and the `WHERE` clause, and records the `INSERT + SELECT` permissions (plus `UPDATE` when locked) that the executor must verify.

`RETURNING` exposes the `old`/`new` pseudo-relations by default; `RETURNING WITH (OLD AS ..., NEW AS ...)` places old and new rows into two separate column slots and marks this form as `explicit`. Unqualified column names and `*` read from `NEW` per PostgreSQL semantics, while old rows are accessible only through the `OLD` alias. Referencing the `excluded` pseudo-relation returns `42P01` with the original PostgreSQL DETAIL message, but only when `ON CONFLICT` is present and the target table is not named `excluded`. If the target table is named `excluded` or a real table with that name is referenced inside a subquery, it is parsed normally. Failing to find the arbitration unique index returns `42P10`; excluding a constraint returns `42809`; `ON CONFLICT ... DO SELECT` without `RETURNING` returns `42601`.

`IDENTITY`/`SERIAL` columns not explicitly supplied by the `INSERT` and not part of the arbitration key are recorded in `DeferredAutoIdCol` so the executor probes the arbitration index before allocating AutoIDs; the conflict path produces no gaps.

## Types and overloading

Built-in functions are resolved through the `phf` table; the operator table covers comparison, arithmetic, bitwise, and vector-distance operators (`<->`, `<=>`, `<#>`, `<+>`). Full-text search `@@` is bound to `FuncId::TsvectorMatch`, yielding a `bool` result.

All built-in calls are recorded in the plan as `pg_catalog.<function>` to prevent same-named functions on `search_path` from hijacking system views.

Overloading resolution order is exact match, binary compatibility, implicit-conversion preference, then `UNKNOWN` literal inference; failures return `42702`, `42703`, `42804`, or `42883`.

## Mode A boundaries

When the catalog returns `scope_id: Some(...)`, plans for table scan, index scan, `INSERT`, `UPDATE`, `DELETE`, `MERGE`, and foreign-key checks are all hard-bound to the same `scope_id`.

The optimizer then clamps all key ranges to `[0x04 || u64_be(scope_id), 0x04 || u64_be(scope_id + 1))` (capping the maximum scope at `0x05`) and registers the virtual `SCOPE_COL_ID` at handle position 0, aligning with TiKV's `DecodeCommonHandle`. Range boundaries are encoded using the comparable-datum format of `anydb_tuple`, ensuring numeric values are ordered by magnitude rather than lexicographically.

## Pushdown rules

- Scan layer: `TableScan` and `IndexScan`; when an index contains non-key `INCLUDE` columns, the scan falls back to a local `KvScan`.
- Filter layer: only `ExactPushable` predicates are pushed down; `GuardPushable` predicates are retained for local re-verification, and the rest stay in `LocalFilter`.
- Aggregation layer: `AVG` partial output is `(count, sum)`; `VAR_POP`/`VAR_SAMP` output is `(count, sum, variance)`. The local `FinalAgg` handles `count <= 1 => NULL`.
- Blacklist: `DISTINCT`, `FILTER`, `STRING_AGG`/`ARRAY_AGG` with `ORDER BY`, unbounded or precision > 38 `NUMERIC`, and unverified floating-point grouping aggregations.
- Partition TopN: generates a `TopN` with a non-null `partition_by`, disables pagination, and retains the local second-stage `WindowAgg`/`PartitionTopN`.
- Vector TopN: When no HNSW index is available, push down the distance function and `TopN(k)`, and use `paging_size = 0`.
- Red line: `Join`, `SetOp`, `Values`, table functions, full windows, sorting without `LIMIT`, `Exchange`, batch coprocessors, and MPP all stay local; operators spanning across them are no longer pushed down.
- `GuardPushable` pushes down only when the type and precision proof guards hold; floating-point expressions that may yield `NaN` are kept local for rechecking.
- Large static `IN` lists (at least 128 items) and hash-join build keys generate a `RuntimeFilterHint`, pruned with `xor_filter::FastLocalBloom`; disabled when `NULL`, `NOT IN`, or non-binary sort rules are involved.

## Read Strategy

`CopCache` and `StoreBatchTask` are mutually exclusive: enabling the cache forces a single-Region unary coprocessor. Read-only statements may carry `ReplicaRead`, `StaleRead`, `busy_threshold_ms`, and `RcCheckTs` routing hints.

`PushdownPlan` also emits request metadata: `output_offset_li`, `out_field_li` (column types of the outer projection), `primary_col_id_li` (index handle columns), `req_type`, and `scan_route`.

`ScanNode` / `IndexScanNode` carries the `tier_policy` from the catalog. `ScanRoute::{HotTiKv, ColdSegment, HybridUnion}` determines the scan source: `Cold` tables produce empty `range_li` and `exec_li` with no requests sent to TiKV; `Hybrid` includes `cold_watermark_ts`.

## Statistics and Join Reordering

`ANALYZE` produces equi-depth histograms and Count-Min Sketches, stored in `SYS_STATS`; `AnalyzePlan` carries `REQ_TYPE_ANALYZE`, sampling parameters, and the `internal_stats` resource policy, and scans do not populate the block cache. Join enumeration uses bottom-up dynamic programming for up to 8 tables and degrades to greedy from 9 tables onward; equi-joins pick `MergeJoin` when index ordering applies, otherwise `HashJoin`, and non-equi-joins degrade to `NestedLoopJoin`.

## Plan Cache

`PlanCache` is shared per-core via `Rc<RefCell<...>>`, evicted by CLOCK, with capacity and hit rate directly readable. `PlanKey` pins the dialect engine, catalog epoch, tenant, database, role, row-level-security bypass, `search_path`, time zone, parameter types, and normalized SQL; a change in any one of these yields a separate entry. `PlanScope::new` explicitly takes the engine to prevent plans from being defaulted to PostgreSQL when multiple dialects share the cache. `retain_epoch` discards plans from old epochs after DDL or statistics updates.

## Interface

- `SchemaSnapshot`: Builds an offline catalog from DDL, using the same `anydb_catalog` row model as the online catalog.
- `Binder` and `bind_sql`: Bind a SQL statement into a `PlanIr`.
- `TiKvPushdownSplitter` and `split_per_leaf`: Split a logical plan into `TiKvExec` and `LocalExec`, maintaining separate index and range contexts for each leaf according to join barriers.
- `prune_scan`, `scope_range`, and `register_scope_col`: Key-range pruning and alignment with Mode A handles.
- `analyze_aggregate`, `detect_partition_top_n`, and `detect_vector_top_n`: Pushdown validity checks.
- `OptimizerPipeline`: The statistics-driven entry point that reads `SYS_STATS`, responsible for cardinality estimation, join reordering, and point selectivity.
- `select_index`, `IndexProbe`, and `IndexPredicate`: Score and select secondary indexes based on equality prefixes, ranges, coverage, and sort order; completely unrelated indexes return `None`.
- `Histogram`, `CountMinSketch`, `ColumnStat`, `TableStat`, and `reorder`: Cardinality estimation and join ordering.
- `AnalyzePlan`: Metadata for column- or index-statistics requests of type `REQ_TYPE_ANALYZE`.
- `PlanCache`, `PlanKey`, `PlanScope`, and `shared_plan_cache`: A per-core shared cache for parameterized plans; the key includes the dialect engine, catalog epoch, tenant, database, role, `search_path`, time zone, and parameter types.
- `evaluate_policy`, `select_policy`, `select_using_policy`, `select_check_policy`, and `PolicySelection`: Protocol-agnostic row-level-security policy selection.

## Grouping and Row Locks

`GROUP BY` supports `GROUPING SETS`, `ROLLUP`, `CUBE`, and `GROUP BY DISTINCT`. The binder expands each top-level element into candidate grouping sets and computes their Cartesian product. After deduplication, it records each set's position in `group_li` via `AggregateNode.grouping_set_li`; a single complete set collapses to the default semantics; the parenthesized combinations in `GROUPING SETS ((a, b), (a))` remain as one group and are not split into multiple alternatives.

Regular `GROUP BY` columns and aggregates still go through the original validation. `FOR UPDATE`, `FOR NO KEY UPDATE`, `FOR SHARE`, and `FOR KEY SHARE`, together with `NOWAIT` and `SKIP LOCKED`, are bound to specific base-table scans and recorded in the lock table of `PlanIr` for the executor to read; row-lock requests on system catalogs and billing views still return `42501`.

## Row-Level Security

The binder filters policies by `PolicyCommand` (`SELECT`/`INSERT`/`UPDATE`/`DELETE`/`ALL`) and role name; `PolicyOp` additionally covers cross-command statements such as `MERGE` and `INSERT ... ON CONFLICT DO UPDATE`.

`PolicySelection` splits matching policies into two groups: `permissive_li` and `restrictive_li`. Predicates in `permissive_using_li` and `permissive_check_li` are ORed together; predicates in `restrictive_using_li` and `restrictive_check_li` are ANDed together; the two groups are then ANDed as a whole. Policies without `USING` do not participate in read filtering; policies without a valid `WITH CHECK` do not participate in write validation. If any branch lacks a permissive policy, it is denied by default and will not be allowed through with an empty condition. Superusers and roles with `BYPASSRLS` skip all policies.

Target rows of `MERGE` first pass through the `USING` of `UPDATE`/`DELETE`; the `UPDATE` and `INSERT` actions each carry a `WITH CHECK`. Policy predicates and the user's `WHERE` remain layered: user expressions pushed down to TiKV must match the leak-proof whitelist; the rest stay as local filtering above the policy. Key-range pruning and runtime filters also skip user predicates that are not part of the leak-proof mechanism.
