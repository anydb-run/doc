# anydb_runtime

A protocol-agnostic, per-core shared cluster runtime. PostgreSQL, MariaDB, Oracle, and Valkey frontends all share this layer, preventing any frontend from reverse-depending on another protocol package.

## What Problem It Solves

Every core on a compute node must parse Keyspaces, open directories, read organization and usage, subscribe to directory changes, and advance GC safe points. These capabilities are independent of the wire protocol; embedding them inside a protocol package would force inter-engine dependencies.

This crate keeps only the protocol-agnostic parts:

- Five-view Keyspace resolution (`<prefix>_sys` and four `<prefix>_<engine>` variants)
- Directory, Organizational Plane, and Cross-Engine Usage Aggregation
- Ordered catalog-change subscription and cross-core invalidation projection
- PD safety-point registration and catalog GC queue advancement

## Usage

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

For real clusters, use `CoreClusterRuntime::connect_real`; all other interfaces remain unchanged.

## Features

- No features enabled: only the real TiKV/PD path
- `mock`: enables an in-process TiKV/PD simulator for testing and single-node debugging
- `sql`: includes a protocol-agnostic SQL runtime environment `SqlRuntimeEnv` for reuse by SQL-dialect frontends

`mock` is excluded from release builds; `sql` only pulls in execution context, dialect, tokenization, partitioning, and tuple keys — no protocol parsers.
