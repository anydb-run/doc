# anydb_catalog

anydb's unbounded `u64` directory, dual-mode physical layout, and millisecond-level invalidation.

The four-level namespace `OrgId -> DatabaseId -> SchemaId -> TableId` has no upper limit; metadata is stored in reserved system tables whose `phys_table_id` ranges over `1..=1023`, with on-demand point lookups for individual objects, so the resident memory footprint scales only with the number of hot tables.

The directory supports two physical forms simultaneously. Mode A lets multiple logical tables share a single template physical table, using a globally unique `scope_id` as a leading isolation prefix. Mode B assigns each table its own independent `phys_table_id`. After a DDL commit, the CDC metadata stream broadcasts fixed-length invalidation messages, and each SQL core precisely evicts a single cache entry without triggering a full rebuild.

## Usage

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Global identifiers are uniformly allocated by `anydb_autoid::SysIdAllocator`. The directory layer no longer holds a local allocator.

## Interfaces

### Namespaces and system tables

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: point-lookup rows organized by `(org, database, schema, table)`.
- `SYS_META_OID`: reverse lookup `(org, database, oid) -> obj_key`; the range `1..=16383` is reserved for built-in bootstrap objects, and user objects start at `16384`.
- The CDC metadata range is `[SYS_META_DB, 64)`, covering databases, schemas, objects, reverse OID, role tables, and organization system tables; `meta_stream_range` uses a nine-byte table prefix as the boundary, spanning both `_r` row space and `_i` index space.
- Coordination tables occupy `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; the high-frequency `SYS_SSI_EPOCH=72`. None of these enter the CDC metadata stream.
- The non-CDC system range `[128, 1024)`: `SYS_USAGE_CURRENT=128`, `SYS_USAGE_BUCKET=129`, `SYS_USAGE_TABLE=130`, `SYS_USAGE_LEASE=131`, `SYS_STATS=132`, `SYS_AUTOID=133`; `is_system_key` covers the entire range, and key encoding/decoding ends with `org_id_be || db_id_be || ... || node_id`, enabling lock-free per-node updates.
- `SYS_AUTOID`: auto-increment window watermark, keyed by `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` define the exact range for per-organization cleanup.
- `SYS_GC_LEASE`: lease for each Keyspace GC coordinator. The holder is a 128-bit process-unique identifier, and the expiration is taken from PD TSO physical milliseconds. `Catalog::acquire_gc_lease` uses the same `start_ts` to perform the read, expiry check, and CAS write in one pass; a missing entry follows `Assertion::NotExist`.
- `SYS_NODE_LEASE`: node heartbeat recording the node number, lease holder, applied schema version, and the oldest active transaction's `start_ts`.

All system tables follow the `b't' || encode_i64(id) || b"_r"` format and can directly use TiKV transactions, Row v2, and CDC. The directory and auto-increment layers share the same commit kernel: a one-phase commit is attempted when the operation touches a single region and the key count stays within the limit; hitting `already_committed_ts` succeeds immediately; if the first phase is pending, a read-only probe checks the primary key state; after entering the second phase, no rollback is sent for secondary keys.

### Dual-mode physical layout

- When `TableMeta::scope_id` is `Some`, Mode A is in effect: the leading `Datum::U64` is encoded as `[0x04, u64_be(scope_id)]`, and `scope_range` yields the exact boundary `[scope, scope + 1)`.
- When `scope_id` is `None`, Mode B is in effect: `phys_table_id` falls in `1024..=i64::MAX`.
- Physical tables, schemas, views, sequences, OIDs, row numbers, GIN document numbers, GC task numbers, and DDL job numbers are all allocated via `anydb_autoid`'s stateless monotonic window. All compute nodes share the same watermark row.

### Caching and invalidation

- `BoundedLru`: `hio_slab::Slab` slots plus an intrusive doubly linked list; hit, insert, and evict are all O(1). The slot table and index grow on demand, and idle reclamation trims and releases the containers.
- `CatalogCache` stores `Rc<TableMeta>` and dialect extensions; hits are zero-copy. `get_cached` returns the shared entry directly.
- `CatalogInvalidation`: a `Copy` message containing only five `u64` values, broadcastable across cores via the `hio` mesh. A `table_id == 0` means flush the entire cache; otherwise only the target table is evicted. `apply_invalidation` borrows only `&self`.
- `MetaStream::invalidation`: projects CDC events within the nine-byte metadata interval into invalidation messages; non-metadata keys are skipped with zero allocation.

### Metadata model

- `TableMeta`: `pg_oid`, `phys_table_id`, `scope_id`, `temporary`, `unlogged`, `replica_identity`, `relallfrozen`, `table_version`, columns, constraints, and indexes.
- `ColumnMeta`: `col_id >= 1`; `default_val` supports zero-rewrite column addition in Row v2; `attgenerated` distinguishes between regular, stored-generated, and virtual-generated columns.
- `ConstraintMeta`: Supports first-class `NOT NULL` constraints in PostgreSQL 17+ (`contype = 'n'`), as well as `conenforced` and `conperiod`.
- `IndexMeta`: Stores the byte representation of the ordinality expression, `nulls_not_distinct`, `INCLUDE` columns, and online status.
- `OrgMeta`: `timeout_ceiling` is the authoritative org-level bound, `max_conn` limits the organization's connection count (`0` means unlimited), and `require_tls` enforces TLS at the organization level.
- `DatabaseMeta`: in addition to database name, owner, and ordering information, new fields `timeout_ceiling` and `max_conn` are added; on write, they must not be wider than the owning organization.
- `RoleMeta`: stored by `(org_id, role_id)` with a name index on `(org_id, name)`; includes `scope`, `allowed_db_id`, login and create-database / create-role / audit / replication flags, `conn_limit`, `rolvaliduntil`, SCRAM verifier sub, and `timeout_ceiling`. Different organizations may each own same-named roles such as `app`, `readonly`, and so on.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: on write, validates that no child layer is wider than the organization; out-of-bounds returns SQLSTATE `42501`, and a same-named role within the same organization returns `42710`; creation and renaming rely on a not-exists assertion to guarantee name-index uniqueness, while deletion and renaming keep the name index in sync.
- `TableMeta.tier_policy`: Hot/cold tiering and write policy; defaults to `HOT_ONLY`.
- `DatabaseMeta`: Fills in `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, and `ctype`.
- Encoding has a single canonical compact format: fixed core fields followed by an optional dialect-specific TLV trailer. Array columns retain both the concrete `*Array` and the `AnyArray + elem_type` representations; `elem_type` round-trips losslessly.
- All compound write operations complete read validation and pre-write within the same `start_ts`; `register_table` records the observed invalidation watermark before writing, and backfills the cache by freshness after commit.
