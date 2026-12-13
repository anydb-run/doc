# anydb_sysview

PostgreSQL 19 ਦਾ ਵਰਚੁਅਲ ਸਿਸਟਮ ਡਾਇਰੈਕਟਰੀ: `pg_catalog` ਅਤੇ `information_schema` ਨੂੰ ਰੀਅਲ-ਟਾਈਮ ਵਿੱਚ ਸਿੰਥੇਸਾਈਜ਼ ਕਰਦਾ ਹੈ—ਡਿਸਕ ’ਤੇ ਨਹੀਂ ਲਿਖਦਾ, ਨਕਲ ਨਹੀਂ ਕਰਦਾ, ਸਿੰਕ੍ਰਨਾਈਜ਼ੇਸ਼ਨ ਦੀ ਉਡੀਕ ਨਹੀਂ ਕਰਦਾ।

ਇਹ ਮਲਟੀ-ਟੈਨੈਂਟ ਸਥਿਤੀਆਂ ਵਿੱਚ ਸਿਸਟਮ ਟੇਬਲਾਂ ਦੇ ਫੁੱਲਣ ਦੀ ਸਮੱਸਿਆ ਹੱਲ ਕਰਦਾ ਹੈ: ਦਸ ਲੱਖ ਟੇਬਲਾਂ ਨਾਲ ਭੌਤਿਕ ਡਾਇਰੈਕਟਰੀ ਵਿੱਚ ਦਸ ਲੱਖ ਲਾਈਨਾਂ ਨਹੀਂ ਬਣਦੀਆਂ, ਅਤੇ ਕਲਾਇੰਟ ਨੂੰ ਦਿਖਾਈ ਦਿੱਤੀਆਂ ਆਬਜੈਕਟਾਂ ਹਮੇਸ਼ਾ ਮੌਜੂਦਾ ਡਾਇਰੈਕਟਰੀ ਨਾਲ ਮੇਲ ਖਾਂਦੀਆਂ ਹਨ।

## ਸਕੈਨਿੰਗ

`VirtualSysTableScan` ਬਲਾਕਾਂ ਦੇ ਰੂਪ ਵਿੱਚ ਲਾਈਨਾਂ ਨੂੰ ਸਟ੍ਰੀਮ ਕਰਕੇ ਆਉਟਪੁੱਟ ਕਰਦੀ ਹੈ। ਐਨਿਊਮਰੇਸ਼ਨ ਦੌਰਾਨ ਮੈਮੋਰੀ ਸਥਿਰ ਰਹਿੰਦੀ ਹੈ; `oid = X`, `attrelid = X` ਜਾਂ `(relnamespace, relname)` ਵਰਗੇ ਪ੍ਰੀਡੀਕੇਟਾਂ ਨੂੰ ਇੱਕ `SYS_META_OID` ਪੁਆਇੰਟ-ਲੁੱਕਅੱਪ ਵਜੋਂ ਵਿਸ਼ਲੇਸ਼ਿਤ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਪੂਰੇ ਨੇਮਸਪੇਸ ਦਾ ਟ੍ਰਾਵਰਸ ਨਹੀਂ ਕੀਤਾ ਜਾਂਦਾ।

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

`SessionAuth` ਦਾ `RoleScope` ਭੌਤਿਕ ਤੌਰ ’ਤੇ ਦਿਖਾਈ ਦੇਣ ਵਾਲਾ ਡੋਮੇਨ ਨਿਰਧਾਰਤ ਕਰਦਾ ਹੈ: ਡੇਟਾਬੇਸ-ਪੱਧਰੀ ਰੋਲ ਕੇਵਲ ਮੌਜੂਦਾ ਡੇਟਾਬੇਸ ਨੂੰ ਪੜ੍ਹ ਸਕਦੇ ਹਨ, ਟੈਨੈਂਟ ਐਡਮਿਨਿਸਟ੍ਰੇਟਰ ਪੂਰੇ ਟੈਨੈਂਟ ਨੂੰ ਪੜ੍ਹ ਸਕਦੇ ਹਨ, ਕਲਸਟਰ ਸੁਪਰਯੂਜ਼ਰ ਕਈ ਟੈਨੈਂਟਾਂ ’ਤੇ ਪਹੁੰਚ ਰੱਖਦਾ ਹੈ। ਟੈਨੈਂਟਾਂ ਵਿਚਕਾਰ ਇਸੋਲੇਸ਼ਨ SQL `WHERE` ’ਤੇ ਨਿਰਭਰ ਨਹੀਂ ਕਰਦੀ।

ਸਟੈਟਿਕ ਡਿਕਸ਼ਨਰੀ ਕੰਪਾਈਲ ਸਮੇਂ ਤਿਆਰ ਹੁੰਦੀ ਹੈ: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` ਆਦਿ; ਕਵੇਰੀ ਦੌਰਾਨ ਹੀਪ ਮੈਮੋਰੀ ਨਹੀਂ ਅਲਾਟ ਹੁੰਦੀ।

## ਡਾਇਰੈਕਟਰੀ ਓਵਰਰਾਈਟ

- ਮੁੱਖ ਡਾਇਰੈਕਟਰੀ ਵਿੱਚ PG 17/18/19 ਦੇ ਕਾਲਮ-ਵਿਕਾਸ ਸ਼ਾਮਲ ਹਨ: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (ਟੇਬਲ ਦੇ ਰੋ-ਸੇਫਟੀ ਸਵਿੱਚ ਨੂੰ ਦਰਸਾਉਂਦਾ ਹੈ), `pg_attribute.attgenerated`, ਅਤੇ ਅੰਦਰੂਨੀ `tableoid`, `xmin`।
- ਸੀਕਵੈਂਸ, ਕਨਸਟ੍ਰੇਂਟ, ਡਿਫਾਲਟ, ਪਾਲਿਸੀ ਅਤੇ ਟ੍ਰਿਗਰਾਂ ਦੇ OID ਇੱਕੋ ਸੈਨੈਪਸ਼ਾਟ-ਪੱਧਰੀ ਅਲਾਟਮੈਂਟ ਟੇਬਲ ਤੋਂ ਨਿਰਧਾਰਤ ਕ੍ਰਮ ਵਿੱਚ ਤਿਆਰ ਹੁੰਦੇ ਹਨ: FNV-1a ਸੀਡ ਨਾਲ ਲੀਨੀਅਰ ਪ੍ਰੋਬਿੰਗ; ਪਹਿਲਾਂ ਸਟੋਰ ਕੀਤੇ OID ਰਿਜ਼ਰਵ ਕੀਤੇ ਜਾਂਦੇ ਹਨ, ਇਸ ਲਈ ਕਈ ਆਬਜੈਕਟਾਂ ਦੇ OID ਕਦੇ ਵੀ ਦੁਬਾਰਾ ਨਹੀਂ ਬਣਦੇ।
- `pg_roles`, `pg_user`, `pg_authid` ਅਤੇ `pg_db_role_setting` ਟੈਨੈਂਟ ਰੋਲ ਡਾਇਰੈਕਟਰੀ ਤੋਂ ਸਿੰਥੇਸਾਈਜ਼ ਹੁੰਦੇ ਹਨ: ਕਨੈਕਸ਼ਨ ਸੀਮਾ, ਮਿਆਦ ਅਤੇ ਅਧਿਕਾਰ ਫਲੈਗ ਰੋਲ ਮੈਟਾਡਾਟਾ ਤੋਂ ਲਏ ਜਾਂਦੇ ਹਨ; ਡੇਟਾਬੇਸ ਅਤੇ ਰੋਲ ਦੀਆਂ ਟਾਈਮਆਉਟ ਸੀਮਾਵਾਂ ਨੂੰ ਕ੍ਰਮਵਾਰ ਸੈਟਿੰਗ ਲਾਈਨਾਂ ਵਜੋਂ ਪ੍ਰੋਜੈਕਟ ਕੀਤਾ ਜਾਂਦਾ ਹੈ। ਜੇ ਸਰੋਤ ਰੋਲ ਮੈਟਾਡਾਟਾ ਉਪਲਬਧ ਨਾ ਹੋਵੇ, ਤਾਂ ਸੈਸ਼ਨ ਦੇ ਆਪਣੇ ਰੋਲ ’ਤੇ ਵਾਪਸ ਆ ਜਾਂਦਾ ਹੈ।
- `pg_database.datconnlimit` ਡੇਟਾਬੇਸ ਦੀ ਕਨੈਕਸ਼ਨ ਸੀਮਾ ਨੂੰ ਦਰਸਾਉਂਦਾ ਹੈ; `0` (ਵਿਰਾਸਤ/ਅਸੀਮਿਤ) ਨੂੰ `-1` ਵਿੱਚ ਮੈਪ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- ਮੌਨਿਟਰਿੰਗ ਵਿਊਜ਼ pgAdmin 4 ਦੇ ਡੈਸ਼ਬੋਰਡ ਅਤੇ ਆਬਜੈਕਟ ਟ੍ਰੀ ਨੂੰ ਓਵਰਰਾਈਟ ਕਰਦੇ ਹਨ: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` ਆਦਿ। `rolbypassrls` ਰੋਲ ਦੇ ਅਸਲ `BYPASSRLS` ਗੁਣ ਨੂੰ ਦਰਸਾਉਂਦਾ ਹੈ; ਸੁਪਰਯੂਜ਼ਰਾਂ ਲਈ ਇਹ ਵਾਪਸ `true` ’ਤੇ ਆ ਜਾਂਦਾ ਹੈ।
- `information_schema` ਦਾ ਪੂਰਾ ਸੈੱਟ: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` ਆਦਿ।
- `pg_trigger` ਫੌਰਿਨ ਕੀ ਦੇ ਆਧਾਰ ’ਤੇ ਅੰਦਰੂਨੀ ਟ੍ਰਿਗਰ ਲਾਈਨਾਂ ਤਿਆਰ ਕਰਦਾ ਹੈ; `pg_policy`/`pg_policies` ਪਾਲਿਸੀ ਕਮਾਂਡ, ਲੂਜ਼ ਜਾਂ ਰਿਸਟ੍ਰਿਕਟਿਡ ਮੋਡ ਅਤੇ ਰੋਲ ਸੂਚੀ ਨੂੰ ਪ੍ਰੋਜੈਕਟ ਕਰਦੇ ਹਨ, ਅਤੇ `pg_policies.schemaname` ਟੇਬਲ ਦੇ ਸਕੀਮਾ ਤੋਂ ਵਿਸ਼ਲੇਸ਼ਿਤ ਹੁੰਦਾ ਹੈ; `information_schema.triggers` ਅਤੇ `information_schema.sequences` ਟੇਬਲ ਅਤੇ ਸੀਕਵੈਂਸ ਡਾਇਰੈਕਟਰੀ ਤੋਂ ਰੀਅਲ-ਟਾਈਮ ਵਿੱਚ ਸਿੰਥੇਸਾਈਜ਼ ਹੁੰਦੇ ਹਨ।

## ਬਿਲਿੰਗ ਵਿਊਜ਼

`pg_stat_tenant_usage` (9001) ਤੋਂ `pg_billing_current` (9005) ਤੱਕ ਸਿਰਫ਼-ਪੜ੍ਹਨਯੋਗ ਵਰਚੁਅਲ ਵਿਊਜ਼ ਹਨ, ਅਤੇ ਹਰ ਟੈਨੈਂਟ ਲਈ ਸਿਫ਼ਰ ਸਟੋਰੇਜ਼।

`storage_byte_sec` `u128` ਅਤੇ ਲੇਟ ਕੰਵਰਜਨ ਦੀ ਵਰਤੋਂ ਕਰਦਾ ਹੈ: ਖਾਲੀ ਡੇਟਾਬੇਸ ਖਾਲੀ ਬਕੇਟ ਨਹੀਂ ਲਿਖਦੇ; ਪੜ੍ਹਦੇ ਸਮੇਂ ਮੌਜੂਦਾ ਲੌਜਿਕਲ ਸਾਈਜ਼ ਨੂੰ ਬੀਤੇ ਸਕਿੰਟਾਂ ਨਾਲ ਗੁਣਾ ਕੀਤਾ ਜਾਂਦਾ ਹੈ। `pg_stat_tenant_usage` ਇੱਕੋ ਟੈਨੈਂਟ ਦੇ ਸਾਰੇ ਦਿਖਾਈ ਦੇਣਯੋਗ ਡੇਟਾਬੇਸ ਨੂੰ ਇੱਕ ਲਾਈਨ ਵਿੱਚ ਜੋੜਦਾ ਹੈ; `pg_billing_current` ਦੇ `storage_gb_month`, `storage_gib_month` ਵੀ ਕੰਵਰਟ ਕੀਤੇ ਬਾਈਟ-ਸਕਿੰਟਾਂ ਦੇ ਆਧਾਰ ’ਤੇ ਗਣਨਾ ਕੀਤੇ ਜਾਂਦੇ ਹਨ।

## ਸਿਸਟਮ ਫੰਕਸ਼ਨ

`SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, ਅਧਿਕਾਰ ਅਤੇ ਵੇਰਵਾ ਫੰਕਸ਼ਨ ਆਦਿ ਦਾ ਮੁਲਾਂਕਣ ਕਰਦਾ ਹੈ। ਟ੍ਰਿਗਰ, ਰੂਲ ਅਤੇ ਪਾਰਟੀਸ਼ਨ ਡਿਸਕ੍ਰਿਪਟਰਾਂ ਨੂੰ `MetaSource` ਦੇ ਵਿਕਲਪਿਕ ਮੈਥਡਾਂ ਰਾਹੀਂ OID ਅਨੁਸਾਰ ਕਵੇਰੀ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਇੰਡੈਕਸ ਅਤੇ ਕਨਸਟ੍ਰੇਂਟ ਲੱਭਣਾ ਸੈਸ਼ਨ ਦੇ ਦਿਖਾਈ ਦੇਣਯੋਗ ਸਕੋਪ ਨੂੰ ਕਵਰ ਕਰਦਾ ਹੈ (ਟੈਨੈਂਟ ਐਡਮਿਨਿਸਟ੍ਰੇਟਰ ਅਤੇ ਕਲਸਟਰ ਸੁਪਰਯੂਜ਼ਰ ਕਈ ਡੇਟਾਬੇਸਾਂ ਵਿੱਚ ਪਹੁੰਚ ਸਕਦੇ ਹਨ); ਗੁੰਮ ਹੋਣ ’ਤੇ "ਨਹੀਂ ਮਿਲਿਆ" ਤਰੁੱਟੀ ਵਾਪਸ ਕੀਤੀ ਜਾਂਦੀ ਹੈ। `pg_get_viewdef` ਵਿਊ OID ਵੀ ਸਵੀਕਾਰ ਕਰਦਾ ਹੈ; `pg_database_size` ਮੌਜੂਦਾ ਦਿਖਾਈ ਦੇਣਯੋਗ ਡੇਟਾਬੇਸ ਵਿੱਚ ਲੱਭਦਾ ਹੈ ਅਤੇ ਇੰਡੈਕਸ ਬਾਈਟਾਂ ਨੂੰ ਵੀ ਸ਼ਾਮਲ ਕਰਦਾ ਹੈ। `set_config` ਦੇ ਬਦਲਾਅ ਉਸੇ ਸੈਸ਼ਨ ਵਿੱਚ ਦਿਖਾਈ ਦਿੰਦੇ ਹਨ।
