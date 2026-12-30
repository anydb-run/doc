# anydb_catalog

anydb's unbounded `u64` directory, single-track `phys_table_id` physical layout, and millisecond-level invalidation.

The four-level `OrgId -> DatabaseId -> SchemaId -> TableId` namespace has no upper limit. Metadata is stored in reserved system tables where `phys_table_id` ranges from `1..=1023`. Individual objects are queried on demand, and in-memory residency scales only with the number of hot tables.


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
- `SYS_META_OID`: reverse lookup from `(org, database, oid) -> obj_key`. The range `1..=16383` is reserved for built-in bootstrap objects; user objects start at `16384`.
- The CDC metadata interval is `[SYS_META_DB, 64)`, covering databases, schemas, objects, reverse OIDs, role tables, and org system tables. `meta_stream_range` uses a nine-byte table prefix as its boundary, spanning both the `_r` row space and the `_i` index space.
- Coordination tables occupy `[64, 96)`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_GC_LEASE=73`, `SYS_DDL_JOB=74`, `SYS_COLD_MANIFEST=75`, `SYS_NOTIFY_LOG=76`, `SYS_IVM_LEASE=77`, `SYS_REPL_SLOT=78`, `SYS_REPL_SNAPSHOT=79`. None of these enter the CDC metadata stream.
- Non-CDC system ranges: runtime tables occupy `[128, 192)` with `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`; usage tables occupy `[192, 256)` with `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, and the exclusive end `SYS_USAGE_TABLE_END=205`. `is_system_key` covers the entire range. Key encoding/decoding ends with `org_id_be || db_id_be || ... || node_id`, enabling lock-free per-node updates.
- Usage tables use the time-first layout in `anydb_usage`: `SYS_USAGE_RAW_HOURLY` is keyed by `hour || org || db || user || node || epoch`, `SYS_USAGE_META_LEDGER` by `hour || org || db || node || epoch`, `SYS_USAGE_DB_SUMMARY` by `org || db`, `SYS_USAGE_USER_SUMMARY` by `org || user || month`, and `SYS_USAGE_ORG_SUMMARY` by `org || month`.
- `SYS_AUTOID`: auto-increment window watermarks, keyed by `(org, database, seq)`. `autoid_org_prefix` / `autoid_org_end` define the exact range for per-org cleanup.
- `SYS_GC_LEASE`: lease for each Keyspace GC coordinator. The holder is a 128-bit process-unique identifier, and the expiration is taken from TSO physical milliseconds. `Catalog::acquire_gc_lease` uses the same `start_ts` to perform the read, expiry check, and CAS write in one pass; a missing entry follows `Assertion::NotExist`.
- `SYS_NODE_LEASE`: node heartbeat recording the node number, lease holder, applied schema version, and the oldest active transaction's `start_ts`.

All system tables follow the `b't' || encode_i64(id) || b"_r"` format and can directly use KV transactions, Row v2, and CDC. The directory and auto-increment layers share the same commit kernel: a one-phase commit is attempted when the operation touches a single shard and the key count stays within the limit; hitting `already_committed_ts` succeeds immediately; if the first phase is pending, a read-only probe checks the primary key state; after entering the second phase, no rollback is sent for secondary keys.

### Physical layout

- Every table, secondary index, and GC range is addressed solely by `phys_table_id`; there is no template-table mode or `scope_id` branch. Physical tables, schemas, views, sequences, OIDs, row numbers, GIN document numbers, GC task numbers, and DDL job numbers are all allocated via `anydb_autoid`'s stateless monotonic window. All compute nodes share the same watermark row.

### Caching and invalidation

- `BoundedLru`: `hio_slab::Slab` slots plus an intrusive doubly linked list; hit, insert, and evict are all O(1). The slot table and index grow on demand, and idle reclamation trims and releases the containers.
- `CatalogCache` stores `Rc<TableMeta>` and dialect extensions; hits are zero-copy. `get_cached` returns the shared entry directly.
- `CatalogInvalidation`: a `Copy` message containing only five `u64` values, broadcastable across cores via the `hio` mesh. A `table_id == 0` means flush the entire cache; otherwise only the target table is evicted. `apply_invalidation` borrows only `&self`.
- `MetaStream::invalidation`: projects CDC events within the nine-byte metadata interval into invalidation messages; non-metadata keys are skipped with zero allocation.

### Metadata model

- `ColumnMeta`: `col_id >= 1`; `default_val` supports zero-rewrite column addition in Row v2; `attgenerated` distinguishes between regular, stored-generated, and virtual-generated columns.
- `ConstraintMeta`: Supports first-class `NOT NULL` constraints in PostgreSQL 17+ (`contype = 'n'`), as well as `conenforced` and `conperiod`.
- `IndexMeta`: Stores the byte representation of the ordinality expression, `nulls_not_distinct`, `INCLUDE` columns, and online status.
- `OrgMeta`: `timeout_ceiling` is the org-level authoritative ceiling; `max_conn` limits the org's connection count (`0` for unlimited); `require_tls` enforces TLS per org.
- `DatabaseMeta`: Beyond database name, owner, and collation info, adds `timeout_ceiling` and `max_conn`; on write, these must not exceed the owning org's limits.
- `RoleMeta`: Stored by `(org_id, role_id)` and indexed by `(org_id, name)`; includes `scope`, `allowed_db_id`, login/create-database/create-role/audit/replication flags, `conn_limit`, `rolvaliduntil`, SCRAM verifier, and `timeout_ceiling`. Different orgs may each have identically named roles such as `app` and `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: On write, validates that child-layer limits do not exceed the org's; out-of-bounds returns SQLSTATE `42501`, and a same-name role within the same org returns `42710`; creation and rename use a not-exists assertion to guarantee name-index uniqueness; deletion and rename maintain the name index synchronously.
- `TableMeta`: Carries `org_id`, `db_id`, `schema_id`, `table_id`, `name`, `pg_oid`, `phys_table_id`, `temporary`, `unlogged`, `replica_identity`, `replica_identity_index_id`, `relallfrozen`, `table_version`, `identity_col`, `column_li`, `constraint_li`, `foreign_key_li`, `index_li`, `tier_policy`, `rls`, `force_rls`, and `owner`; `phys_table_id` is the sole physical address, and `tier_policy` defaults to `HOT_ONLY`.
- `DatabaseMeta`: Fills in `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, and `ctype`.
- Encoding has a single canonical compact format: fixed core fields followed by an optional dialect-specific TLV trailer. Array columns retain both the concrete `*Array` and the `AnyArray + elem_type` representations; `elem_type` round-trips losslessly.
- All compound write operations complete read validation and pre-write within the same `start_ts`; `register_table` records the observed invalidation watermark before writing, and backfills the cache by freshness after commit.
