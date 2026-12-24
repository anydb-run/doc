# anydb_pg_engine

An embedded PostgreSQL 19 engine. It consolidates catalog, sessions, DDL, DML, routines, secondary state, and logical replication into a single static module driven by the wire protocol server.

## Updating Statistics

`ANALYZE` samples physical tables; the optimizer looks up statistics by logical table. Column-level sampling can be updated independently; when a table is dropped or truncated, cleanup is performed using the old physical table prefix.

The loader batch-reads cache-miss tables, then batch-fills missing columns. Both batches correlate return values in request order; an error is returned on count mismatch, corrupt records, or snapshot close failure. When filling columns, the physical table ID and the requested column ID are also cross-checked. The cache is updated only if the entire batch parses successfully and the cache has not been invalidated during the read. If the cache is invalidated, the current query still uses its own snapshot; subsequent queries re-read.

`SYS_STATS` accepts only `PST0` version 5. When upgrading an existing database, first clear the old table-level and column-level statistics and cache, then run `ANALYZE` on the whole table. Old-format or corrupt records cause plan generation to fail; resampling only some columns may leave stale records behind.

Use `wsieve` for statistics caching to limit both the number of entries and the total byte size. Lookup is by organization, database, and physical table number; on a hit, no storage key needs to be constructed. Single-table invalidation deletes the corresponding item directly.

Cache usage counts both the original payload and the restored column data. After restoration, each column of a sparsely stored numeric count table occupies 32 KiB. Single-table statistics that exceed the whole-core cache budget serve only the current query. After statistics are invalidated, you can run `EXPLAIN` to compare estimated and actual row counts for equality, prefix, and range conditions on tables other than the high-frequency ones.

## The Problem

The PostgreSQL execution stack is far more extensive than the wire protocol itself. Mixing the engine and protocol server into the same application-layer crate forces every other engine to link this parser and executor, causing the application layer to bloat and become difficult to audit.

This crate retains only the PostgreSQL engine portion:

- Catalog persistence, organized catalog and descriptor caching
- Session execution: the full `parser -> plan -> exec -> sysview -> gen` pipeline
- DDL, DML, partitioning, indexes, triggers, and PL/pgSQL routines
- Secondary state (HNSW, GIN, full-text search, overflow)
- Bidirectional logical replication and the plugin extension host

Protocol-agnostic Keyspace, catalog change subscription, GC, and configuration come from [`anydb_runtime`](https://crates.io/crates/anydb_runtime); the wire protocol server comes from `anydb_pg_server`.

## Usage

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` wires up real organizational authentication, inbound replication, `pgoutput` outbound, and wire protocol server types; the application layer can register it directly—no placeholder stub code required.

## Features

- No features enabled: engine core
- `mock`: enables the embedded TiKV/PD simulator for testing and single-node debugging
- `pg_abi`: links the native C extension host
- `builtin_all` and each individual extension feature (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): enables built-in extensions

`mock` is excluded from release builds.
