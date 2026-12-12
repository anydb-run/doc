# anydb_pg_engine

In-process PostgreSQL 19 engine. It assembles catalog, session, DDL, DML, routines, second-tier state, and logical replication into a static module driven by the wire-protocol server.

## The Problem It Solves

PostgreSQL's execution stack is far larger than the wire protocol itself. Mixing the engine and the protocol server into a single application-layer crate forces other engines to link this parser and executor, and bloats the application layer until it is difficult to audit.

This crate retains only the PostgreSQL engine portion:

- Catalog persistence, tenant catalog, and descriptor cache
- Session execution: the full `parser -> plan -> exec -> sysview -> gen` pipeline
- DDL, DML, partitioning, indexes, triggers, and PL/pgSQL routines
- Second-tier state (HNSW, GIN, full-text search, spill)
- Bidirectional logical replication and the plugin extension host

Protocol-agnostic Keyspace, catalog change subscription, GC, and configuration come from [`anydb_runtime`](https://crates.io/crates/anydb_runtime); the wire-protocol server comes from `anydb_pg_server`.

## Usage

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` wires up real tenant authentication, inbound replication, `pgoutput` outbound, and wire-protocol server types; the application layer registers it directly—no placeholder stubs required.

## Features

- No features enabled: the engine core
- `mock`: enables an in-process TiKV/PD simulator for testing and single-node debugging
- `pg_abi`: links the native C extension host
- `builtin_all` and individual extension features (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): enable built-in extensions

`mock` is excluded from release builds.
