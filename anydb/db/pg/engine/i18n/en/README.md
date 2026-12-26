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

Protocol-agnostic catalog, CDC, GC, and configuration types come from the `engine/*` crates and the `anydb_spi_*` contracts; this crate keeps its own ordered CDC feed (`cdc_feed`), and protocol server types come from `anydb_pg_server`.

## Usage

```rust
use anydb_pg_engine::PgModule;
use anydb_spi_proto::ServerModule;
use anydb_spi_type::EngineId;

assert_eq!(PgModule::ENGINE, EngineId::PG);
assert_eq!(PgModule::NAME, "pg");
assert_eq!(PgModule::DEFAULT_PORT, 5432);
```

`PgModule` is the compile-time `ServerModule` registration: it exposes `ENGINE`, `NAME`, `CONF_KEY`, `DEFAULT_PORT`, and the static PostgreSQL system-table schema list (`static_schema_li`) for protocol server assembly. The crate also provides real organizational authentication (`PgOrgAuth`), inbound replication (`EmbedInboundSink`), `pgoutput` outbound, and wire protocol server types; the application layer can register it directly—no placeholder stub code required.

## Features

- `default`: enables `builtin_all`
- `cron`: enables pg_cron job support
- `pg_abi`: links the native C extension host
- `builtin_all` and each individual extension feature (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, `pgext`): enables built-in extensions
