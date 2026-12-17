# anydb_pg_engine

An embedded PostgreSQL 19 engine. It consolidates catalog, sessions, DDL, DML, routines, secondary state, and logical replication into a single static module driven by the wire protocol server.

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
