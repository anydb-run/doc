# anydb

`anydb` is the embedded engine crate for anydb: it assembles "one Infra/CDC/GC core + N SQL worker cores" in-process, calling the catalog, executor, and TiKV client directly, bypassing PostgreSQL Wire encode/decode.

It addresses two categories of problems:

- Applications or tests need to run a real multi-tenant SQL engine in the same process without incurring network or protocol overhead;
- The `anydbd` daemon needs a reusable runtime substrate: core selection, binding, cross-core invalidation broadcast, billing aggregation, and graceful shutdown are all centralized here.

## Quick Start

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // adds 1 Infra core, 3 cores total
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` has a single instance slot per thread. Duplicate creation returns `Error::DuplicateInstance`; the instance can be recreated after the first one is dropped.

## Core Types

- `AnyDbInstance`: owns the Infra core and `worker_core_cnt` worker cores; responsible for core selection, ordered CDC invalidation broadcast, billing, and control queues.
- `SessionHandle`: a `!Send` embedded SQL handle bound to the current reactor. Statements are executed via `anydb_parser -> anydb_plan -> anydb_exec`; virtual tables are synthesized by `anydb_sysview` and `EXPLAIN` is rendered by `anydb_gen`. Supports multi-table JOIN, `WHERE`, aggregation, window functions, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explicit transactions, and extended protocol parameters.
- `PgTenantAuth`: login resolution and connection admission based on `TenantPlane`, routing in the order of TLS SNI, `tenant` parameter, `user@tenant`, and default tenant, and enforcing connection limits at the tenant/database/role levels via `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implements `SqlSessionSpi`, allowing `pg/server` to drive it directly over PG Wire connections.
- `EmbedReplBackend`: implements `ReplBackend` from `pg/repl`; slots and snapshot watermarks use optimistic Percolator transactions for atomic compare-and-put, with the change stream sourced from CDC of the same keyspace.
- `UsageFlushMsg`: a `Copy` billing slice sent from worker cores to the Infra core via `hio::chan`.

## Feature Gates

The `pg` feature enables the full SQL execution chain, Tier-2, full-text search, and partitioning capabilities, pulling in dependencies such as `sql/*`, `anydb_fts`, and `anydb_partition`; `mariadb`, `oracle`, and `valkey` currently only register their respective `EngineModuleSpi` descriptors without pulling in the SQL stack.

When only a non-PostgreSQL engine is needed, use `--no-default-features --features valkey` (or `mariadb`, `oracle`): the embedded layer then exposes only configuration, module descriptors, runtime metrics, and billing slices, while SQL types such as `AnyDbInstance` and `EmbedSqlSession` are excluded from compilation.

## Configuration

`AnyDbConfig` covers keyspace, core selection, work_mem, TiKV 9 tuning, gRPC compression, AutoID cache, TLS, billing flush, and cold-tier placeholders. When `pd_endpoint_li` is empty, an in-process deterministic mock cluster is used; when non-empty, it connects to PD, resolves or creates the keyspace, discovers stores, and establishes a real TiKV client.

`tls_mode_explicit` records whether the mode was explicitly specified by the operator: only an inferred mode is promoted to `allow` when certificates are available, while an explicit `disabled` remains unchanged. `auto_create_keyspace` controls whether to create the keyspace when it is missing.

Key constraints:

- `default_tenant_timeout` is only a creation-time template for `CREATE TENANT`; the default `0` means no limit. There is no global timeout hard cap at runtime.
- Session timeout is determined by taking the non-zero minimum across the tenant, database, role, and session levels; `SET ... = 0` or an oversized value cannot override a non-zero upper-level cap.
- `autoid` defaults: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` defaults to `None`.

## Statement Execution Semantics

- A `SimpleQuery` may contain multiple statements: `execute_simple` executes them one by one at the boundaries provided by the parser, returns the output of each statement, and stops at the first failure. A failure within an explicit transaction rolls back the current transaction and enters the `Failed` state. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` maintain savepoint depth within the current transaction; using them outside a transaction returns `25P01`. `BEGIN ISOLATION LEVEL ...` starts a transaction at the requested isolation level; write-skew in serializable transactions is rejected at commit time by predicate validation and returns `40001`.
- A pending Portal materializes and caches all rows on the first `Execute`; subsequent `Execute` calls only slice by offset and do not replay DML. Timeouts are checked before binding.
- Data-modifying CTEs first execute `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialize the returned rows into a `VALUES` relation, and then execute the main statement; modifying CTEs without `RETURNING` are not supported. Under implicit transactions, the entire statement commits within the same transaction.
- SQL cursors are materialized within a transaction via `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` support `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, and `BACKWARD`. `CLOSE` closes a single cursor or all cursors. Non-held cursors are closed on commit or rollback. `WITH HOLD` returns `0A000`.
- Statement timestamps such as `now()` and `current_timestamp` remain consistent across all rows and expressions within the same statement.
- DML without `RETURNING` still generates `INSERT 0 N`, `UPDATE N`, and `DELETE N` based on the actual number of rows affected.
- `ON CONFLICT DO UPDATE` overrides only the `SET` columns from the conflicting row. Both `EXCLUDED` and target-table columns can participate in expressions. When `anydb.on_conflict_defer_autoid` is enabled, primary-key and unique-index conflicts are detected first before AutoID is assigned. A write failure rolls back the last AutoID assignment. A second hit on the same conflict target within the same command returns `21000`. `DO UPDATE`, `DO SELECT`, and `MERGE` each carry their own PostgreSQL-native error message.

## Tier-2 capabilities

`SessionHandle` processes a set of extension statements before the planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, and parameterless `SELECT func()` are compiled and executed by `anydb_plpgsql`. The current host executes only control flow, assignments, `RAISE`, and expressions. SQL embedded in a function body returns `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registers descriptors for `anydb_trigger`. Before and after `INSERT`/`UPDATE`/`DELETE`, statement-level `BEFORE`/`AFTER` triggers fire once per event. Simple and extended query protocols share the same trigger path. Row-level and transition-table triggers still require the executor's row pipeline.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` creates an `anydb_partition` directory. `partition_for(table, key)` returns the matching physical partition.
- `to_tsvector(...) @@ to_tsquery(...)` is evaluated directly by `anydb_fts`. Parameters are split on top-level commas. Commas inside strings are not split. `LISTEN`/`UNLISTEN`/`NOTIFY` are dispatched through the engine's session listening table. `take_notification_li()` retrieves and delivers notifications. `NOTIFY` is delivered only on transaction commit. Pending items are discarded on rollback or statement failure. `rls_visible(table, cmd, ...)` determines row visibility using `RlsPolicy`/`RlsPlan`.

## Topology and shutdown

`new()` selects a core via `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. When `pin_cpu_li` is non-empty, `Placement::PinList` is used. If CPU binding is rejected in a restricted container, the selected core is retained and a single explicit warning is logged.

`run_topology()` uses `hio::run_each` to launch the actual `N + 1` bound threads. Each thread internally calls `pin_verify`. The Infra core collects `CoreState` from all worker cores, hands the receive endpoints split from `ChangeWatcher` to the corresponding worker cores, finalizes billing slices, and advances GC safe points on the real cluster. Each worker core builds its own engine and runs the work loop provided by the caller.

The Infra core exclusively owns the ordered catalog CDC pipeline, GC coordination, and billing finalization. Worker cores do not share writable business state. `CdcPipeline` projects committed changes into compact `InvalidationKey` entries. `ChangeWatcher` delivers them in commit order to each worker core's catalog, tenant, AutoID, and partition invalidation handlers. When a worker core's ring queue is full, updates are coalesced into a single full invalidation and delivered after recovery, without silent loss. The embedded single-threaded assembly and `run_topology` share the same `ChangeWatcher` endpoints.

The singleton slot is a process-level atomic flag. A second instance in the same process returns `Error::DuplicateInstance`. The flag is released after the first instance is dropped. `shutdown()` stops accepting work and releases the flag. No residual handles are produced.
