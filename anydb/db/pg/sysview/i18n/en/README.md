# anydb_sysview

Virtual system catalog for PostgreSQL 19: real-time synthesis of `pg_catalog` and `information_schema` with no disk writes, no replication, and no sync waits.

It addresses system-table bloat in multi-tenant scenarios: one million tables do not produce one million physical catalog rows, and objects visible to clients always reflect the current catalog state.

## Scan

`VirtualSysTableScan` streams rows block by block. Memory usage stays constant during enumeration; predicates such as `oid = X`, `attrelid = X`, or `(relnamespace, relname)` are resolved into a single `SYS_META_OID` point lookup, without traversing the entire namespace.

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    TenantId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "tenant_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

The `RoleScope` in `SessionAuth` determines the physical visibility domain: database-level roles read only the current database, tenant administrators read the entire tenant, and cluster superusers span tenants. Cross-tenant isolation does not rely on SQL `WHERE` clauses.

Static dictionaries are generated at compile time: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace`, and others. Queries against them allocate no heap memory.

## Catalog Coverage

- Core catalogs incorporate column evolution across PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (reflecting the table's row-level security switch), `pg_attribute.attgenerated`, as well as implicit `tableoid` and `xmin`.
- OIDs for sequences, constraints, defaults, policies, and triggers are generated in a fixed order by a single snapshot-level allocation table: FNV-1a seeding with linear probing, reserving already-stored OIDs first so that multiple objects never collide.
- `pg_roles`, `pg_user`, `pg_authid`, and `pg_db_role_setting` are synthesized from the tenant role catalog: connection limits, validity periods, and privilege flags are taken from role metadata, while database and role timeout limits are projected as setting rows respectively; when the source does not provide role metadata, the session's own role is used as a fallback.
- `pg_database.datconnlimit` reflects the database connection limit; `0` (inherited / unlimited) maps to `-1`.
- Monitoring views cover the pgAdmin 4 dashboards and object tree: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats`, and more. `rolbypassrls` reflects a role's actual `BYPASSRLS` attribute; for superusers it falls back to true.
- Full `information_schema` suite: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences`, and more.
- `pg_trigger` generates internal trigger rows from foreign keys; `pg_policy` / `pg_policies` project policy commands, permissive or restrictive mode, and role lists; `pg_policies.schemaname` is resolved from the table's owning schema; `information_schema.triggers` and `information_schema.sequences` are synthesized in real time from the table and sequence catalogs.

## Billing Views

`pg_stat_tenant_usage` (9001) through `pg_billing_current` (9005) are read-only virtual views with zero per-tenant storage.

`storage_byte_sec` uses `u128` with lazy carry-forward: idle databases do not write empty buckets; on read, the current logical size is multiplied by the elapsed seconds. `pg_stat_tenant_usage` aggregates all visible databases of a given tenant into a single row; `pg_billing_current`'s `storage_gb_month` and `storage_gib_month` are likewise computed from the carried-forward byte-seconds.

## System Functions

`SysFuncEval` evaluates `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, privilege and description functions, and more. Triggers, rules, and partition descriptors are queried by OID through optional `MetaSource` methods; index and constraint lookups cover the session's visible scope (tenant administrators and cluster superusers can span databases), returning a not-found error when absent. `pg_get_viewdef` also accepts a view OID; `pg_database_size` searches within the currently visible database and includes index bytes. Modifications made by `set_config` are visible within the same session.
