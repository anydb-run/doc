# anydb_runtime

A protocol-neutral per-core cluster runtime. Every engine front end builds on it, so no front end depends on another protocol package.

- [What Problem It Solves](#what-problem-it-solves)
- [Usage](#usage)
- [Interfaces](#interfaces)
- [Features](#features)

## What Problem It Solves

Every core on a compute node must resolve its keyspaces, open the catalog, read tenants and usage, follow catalog changes, and hold GC safe points. None of this depends on a wire protocol, and burying it inside a protocol package would force the engines to depend on each other, so this crate keeps only the shared parts:

- A keyspace set with one `<prefix>_sys` control plane and one `<prefix>_<engine>` data plane per enabled engine, each view bound to exactly one backend
- The catalog, the tenant plane, and the usage store that writes every enabled engine plane
- Ordered catalog-change feeds and their projection into worker invalidations
- Per-keyspace GC safe points, barriers, and catalog GC queue advancement
- The shared configuration, error, and per-core metric types

## Usage

The storage backend and the CDC feed body are static generics, so every call is monomorphised and no storage variant is selected at run time. `slot_li` lists the control plane and each engine plane. The caller resolves one `(slot, codec, backend)` triple per enabled keyspace view, then assembles the runtime:

```rust
use std::rc::Rc;

use anydb_ddl::SafePointSet;
use anydb_runtime::{CoreClusterRuntime, CoreKeyspaceSet, Result};
use anydb_spi_kv::KvStore;
use anydb_spi_type::{KeyspaceCodec, KeyspaceLayout, KeyspaceSlot};

// The caller's KvStore implementation resolves each view triple.
fn assemble<B: KvStore + Clone>(
  layout: KeyspaceLayout,
  view_li: impl IntoIterator<Item = (KeyspaceSlot, KeyspaceCodec, B)>,
  safe_point: Rc<SafePointSet>,
) -> Result<CoreClusterRuntime<B>> {
  let keyspace = CoreKeyspaceSet::from_view_li(layout, view_li)?;
  CoreClusterRuntime::from_part(7, keyspace, safe_point)
}
```

`CoreClusterRuntime<B>` uses the background CDC feed body by default. Pass an explicit `S: CdcFeedSpi` when the deployment needs a different change feed.

## Interfaces

- `CoreKeyspaceSet<B>`: the resolved keyspace views, built by `from_view_li` from `(slot, codec, backend)` triples
- `CoreClusterRuntime<B, S = BackgroundCdcFeed>`: the node-local runtime of one core, handing out `node_id()`, `keyspace()`, `catalog()`, `safe_point()`, `tenant_plane()`, `usage_store()`, `open_usage_channel()`, `cancel_hub()`, `cancel_registry()`, and `delete_keyspace_range()`
- `CoreClusterRuntime::register_kv_barrier`: pins one keyspace watermark for the lifetime of a long job and returns a renewable handle
- `open_sys_meta_cdc` and `open_key_range_cdc`: open one ordered change feed per keyspace over the static feed body `S`
- `runtime::advance_gc` and `runtime::advance_gc_routed`: advance keyspace safe points against live barriers and drain the eligible GC tasks
- `AnyDbConfig`: the complete engine configuration; `validate` turns it into a `ValidatedConfig` that carries the proven `TlsPolicy`
- `RuntimeMetric`: per-core counters sampled by the daemon `/metrics` endpoint

## Features

The `[features]` table holds only `default = []`, with no optional feature. Behaviour is selected only through the static generics `B: KvStore` and `S: CdcFeedSpi`.
