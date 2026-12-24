# anydb

`anydb` is the embedded engine crate for anydb: it assembles "one Infra/CDC/GC core + N SQL worker cores" in-process, directly invoking the catalog, executor, and TiKV client, and bypassing PostgreSQL Wire encoding/decoding.

It addresses two categories of problems:

- Applications or tests that need to run a real multi-tenant SQL engine in the same process without incurring network or protocol overhead;
- The `anydbd` daemon requires a reusable runtime foundation: core selection, binding, cross-core invalidation broadcast, billing aggregation, and graceful shutdown are all centralized here.

## Quick Start

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // add 1 Infra core, 3 cores total
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` has one instance slot per thread. Duplicate creation returns `Error::DuplicateInstance`; a new instance can only be created after the first one is released.

## Core Types

- `AnyDbInstance`: owns the Infra core and `worker_core_cnt` worker cores; responsible for core selection, ordered CDC invalidation broadcast, billing, and the control queue.
- `SessionHandle`: a `!Send` embedded SQL handle bound to the current Reactor. Statements are executed through `anydb_parser -> anydb_plan -> anydb_exec`; virtual tables are synthesized by `anydb_sysview`, and `EXPLAIN` is rendered by `anydb_gen`. Supports multi-table JOIN, `WHERE`, aggregation, window functions, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explicit transactions, and extended protocol parameters.
- `PgOrgAuth`: login resolution and connection admission based on `OrgPlane`, routing in the order of TLS SNI, `org` parameter, `user@org`, and default tenant, and enforcing connection limits at the tenant/database/role level via `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implements `SqlSessionSpi`, enabling `pg/server` to drive connections directly over PG Wire.
- `EmbedReplBackend`: implements `ReplBackend` in `pg/repl`; slots and snapshot watermarks use optimistic Percolator transactions for atomic compare-and-swap (CAS), and the change stream is sourced from CDC in the same keyspace.
- `UsageFlushMsg`: `Copy` billing slices sent from worker cores to the Infra core via `hio::chan`.

## Feature Flags

The `pg` feature enables the full SQL execution chain, Tier-2, full-text search, and partitioning, and pulls in dependencies such as `sql/*`, `anydb_fts`, and `anydb_partition`; whereas `mariadb`, `oracle`, and `valkey` currently only register their respective `EngineModuleSpi` descriptors without pulling in the SQL stack.

When only a non-PostgreSQL engine is needed, use `--no-default-features --features valkey` (or `mariadb`, `oracle`): the embedded layer then exposes only configuration, module descriptors, runtime metrics, and billing slices, and SQL types such as `AnyDbInstance` and `EmbedSqlSession` are not compiled in.

## Configuration

`AnyDbConfig` covers keyspace, core selection, working memory, TiKV 9 tuning, gRPC compression, AutoID caching, TLS, billing flush, and cold-storage placeholders. When `pd_endpoint_li` is empty, an in-process deterministic simulated cluster is used; when non-empty, it connects to PD, resolves or creates the keyspace, discovers storage nodes, and establishes a real TiKV client.

`tls_mode_explicit` records whether the mode was explicitly specified by the operator: when certificates are available, only inferred modes are promoted to `allow`, while an explicitly specified `disabled` remains unchanged. `auto_create_keyspace` controls whether a keyspace is automatically created when one is missing.

Key constraints:

- `default_org_timeout` serves only as a template at `CREATE ORG` time; the default `0` means unlimited. There is no global timeout hard cap at runtime.
- Session timeout is determined by the minimum non-zero value across the organization, database, role, and session levels; `SET ... = 0` or an excessively large value cannot override a non-zero upper-level limit.
- `autoid` defaults: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` defaults to `None`.

## Statement Execution Semantics

- `SimpleQuery` can contain multiple statements: `execute_simple` executes them one by one according to the boundaries provided by the parser, returns the output of each statement, and stops at the first failure. A failure within an explicit transaction rolls back the current transaction and enters the `Failed` state. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` maintain savepoint depth within the current transaction; using them outside a transaction returns `25P01`. `BEGIN ISOLATION LEVEL ...` starts a transaction at the requested isolation level; write skew in a serializable transaction is rejected via predicate validation at commit time, returning `40001`.
- A pending Portal materializes and caches all rows on the first `Execute`;
- Data-modification CTEs first execute `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialize the returned rows as a `VALUES` relation, and then execute the main statement; modifying CTEs without `RETURNING` are not supported. Under an implicit transaction, the entire statement is committed within the same transaction.
- SQL cursors are materialized within a transaction via `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` supports `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, and `BACKWARD`. `CLOSE` closes a single cursor or all cursors. Non-held cursors are closed on commit or rollback. `WITH HOLD` returns `0A000`.
- Statement timestamps (e.g. `now()` and `current_timestamp`) remain consistent across all rows and expressions within the same statement.
- DML without `RETURNING` still generates `INSERT 0 N`, `UPDATE N`, and `DELETE N` based on the actual number of affected rows.
- `ON CONFLICT DO UPDATE` overwrites only the columns in the `SET` clause using values from the conflicting row. Both `EXCLUDED` and target-table columns can participate in expression evaluation. When `anydb.on_conflict_defer_autoid` is enabled, primary-key and unique-index conflicts are detected before AutoID allocation. A write failure rolls back the most recent AutoID allocation. A second hit on the same conflict target within the same command returns `21000`. `DO UPDATE`, `DO SELECT`, and `MERGE` each carry PostgreSQL's native error messages.

## Secondary capabilities

`SessionHandle` processes a set of extended statements before the planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, and parameterless `SELECT func()` are compiled and executed by `anydb_plpgsql`. The current host executes only control flow, assignments, `RAISE`, and expressions. Embedded SQL within function bodies returns `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registers descriptors for `anydb_trigger`. Before and after `INSERT`/`UPDATE`/`DELETE`, statement-level `BEFORE`/`AFTER` triggers fire once per event. The simple query protocol and the extended query protocol share the same trigger path. Row-level triggers and transition-table triggers still require executor row-pipeline support.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` creates an `anydb_partition` directory. `partition_for(table, key)` returns the matching physical partition.
- `to_tsvector(...) @@ to_tsquery(...)` is evaluated directly by `anydb_fts`. Arguments are split on top-level commas; commas within string literals are not treated as delimiters. `LISTEN`/`UNLISTEN`/`NOTIFY` are dispatched through the engine's session listener table. `take_notification_li()` retrieves and delivers notifications. `NOTIFY` is delivered only at transaction commit. Pending items are discarded on rollback or statement failure. `rls_visible(table, cmd, ...)` determines row visibility using `RlsPolicy`/`RlsPlan`.

## Topology and shutdown

`new()` selects a core via `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. When `pin_cpu_li` is non-empty, `Placement::PinList` is used. If CPU pinning is rejected in a restricted container, the selected core is retained and an explicit warning log is emitted.

`run_topology()` uses `hio::run_each` to start the actual `N + 1` pinned threads. Each thread internally calls `pin_verify`. The Infra core collects `CoreState` from all worker cores, hands the receiver endpoints split from `ChangeWatcher` to the corresponding worker cores, completes billing slices, and advances GC safe points on the real cluster. Each worker core builds its own engine and runs the caller-provided work loop.

The Infra core exclusively owns the ordered catalog CDC pipeline, GC coordination, and billing settlement. Worker cores do not share writable business state. `CdcPipeline` projects committed changes into compact `InvalidationKey` entries. `ChangeWatcher` distributes entries in commit order to each worker core's catalog, organization, AutoID, and partition invalidation handlers. When a worker core's ring queue is full, updates are coalesced into a single full invalidation notification and delivered after recovery, without silent loss. The embedded single-threaded assembly shares the same `ChangeWatcher` endpoints as `run_topology`.

The singleton slot is a process-level atomic flag. Creating a second instance in the same process returns `Error::DuplicateInstance`. The flag is released when the first instance is dropped. `shutdown()` stops accepting tasks and releases the flag, leaving no dangling handles.
