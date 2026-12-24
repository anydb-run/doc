# anydb_sysview

PostgreSQL 19 ਦਾ ਵਰਚੁਅਲ ਸਿਸਟਮ ਡਾਇਰੈਕਟਰੀ: `pg_catalog` ਅਤੇ `information_schema` ਨੂੰ ਰੀਅਲ-ਟਾਈਮ ਵਿੱਚ ਸਿੰਥੇਸਾਈਜ਼ ਕਰਦਾ ਹੈ—ਡਿਸਕ ’ਤੇ ਨਹੀਂ ਲਿਖਦਾ, ਨਕਲ ਨਹੀਂ ਕਰਦਾ, ਸਿੰਕ੍ਰਨਾਈਜ਼ੇਸ਼ਨ ਦੀ ਉਡੀਕ ਨਹੀਂ ਕਰਦਾ।

ਇਹ ਬਹੁ-ਸੰਗਠਨ ਸਥਿਤੀਆਂ ਵਿੱਚ ਸਿਸਟਮ ਟੇਬਲਾਂ ਦੇ ਫੁੱਲਣ ਦੀ ਸਮੱਸਿਆ ਹੱਲ ਕਰਦਾ ਹੈ: ਦਸ ਲੱਖ ਟੇਬਲ ਹੋਣ ’ਤੇ ਵੀ ਭੌਤਿਕ ਡਾਇਰੈਕਟਰੀ ਵਿੱਚ ਦਸ ਲੱਖ ਲਾਈਨਾਂ ਨਹੀਂ ਬਣਦੀਆਂ, ਅਤੇ ਕਲਾਇੰਟ ਨੂੰ ਦਿਖਣ ਵਾਲੇ ਆਬਜੈਕਟ ਹਮੇਸ਼ਾ ਮੌਜੂਦਾ ਡਾਇਰੈਕਟਰੀ ਨਾਲ ਮੇਲ ਖਾਂਦੇ ਹਨ।

## ਸਕੈਨਿੰਗ

`VirtualSysTableScan` ਬਲਾਕਾਂ ਦੇ ਰੂਪ ਵਿੱਚ ਲਾਈਨਾਂ ਨੂੰ ਸਟ੍ਰੀਮ ਕਰਕੇ ਆਉਟਪੁੱਟ ਕਰਦੀ ਹੈ। ਐਨਿਊਮਰੇਸ਼ਨ ਦੌਰਾਨ ਮੈਮੋਰੀ ਸਥਿਰ ਰਹਿੰਦੀ ਹੈ; `oid = X`, `attrelid = X` ਜਾਂ `(relnamespace, relname)` ਵਰਗੇ ਪ੍ਰੀਡੀਕੇਟਾਂ ਨੂੰ ਇੱਕ `SYS_META_OID` ਪੁਆਇੰਟ-ਲੁੱਕਅੱਪ ਵਜੋਂ ਵਿਸ਼ਲੇਸ਼ਿਤ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਪੂਰੇ ਨੇਮਸਪੇਸ ਦਾ ਟ੍ਰਾਵਰਸ ਨਹੀਂ ਕੀਤਾ ਜਾਂਦਾ।

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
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

`SessionAuth` ਦਾ `RoleScope` ਭੌਤਿਕ ਦਿੱਖ ਖੇਤਰ ਨਿਰਧਾਰਤ ਕਰਦਾ ਹੈ: ਲਾਇਬ੍ਰੇਰੀ-ਪੱਧਰੀ ਭੂਮਿਕਾਵਾਂ ਕੇਵਲ ਮੌਜੂਦਾ ਲਾਇਬ੍ਰੇਰੀ ਨੂੰ ਪੜ੍ਹਦੀਆਂ ਹਨ, ਸੰਗਠਨ ਪ੍ਰਬੰਧਕ ਪੂਰੇ ਸੰਗਠਨ ਨੂੰ ਪੜ੍ਹਦੇ ਹਨ, ਕਲਸਟਰ ਸੁਪਰਯੂਜ਼ਰ ਕਈ ਸੰਗਠਨਾਂ ਤੱਕ ਪਹੁੰਚਦੇ ਹਨ। ਸੰਗਠਨਾਂ ਵਿਚਕਾਰ ਪਰਦਾਫ਼ਾਸ਼ SQL ਦੇ `WHERE` ’ਤੇ ਨਿਰਭਰ ਨਹੀਂ ਕਰਦਾ।

ਸਟੈਟਿਕ ਡਿਕਸ਼ਨਰੀ ਕੰਪਾਈਲ ਸਮੇਂ ਤਿਆਰ ਹੁੰਦੀ ਹੈ: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` ਆਦਿ; ਕਵੇਰੀ ਦੌਰਾਨ ਹੀਪ ਮੈਮੋਰੀ ਨਹੀਂ ਅਲਾਟ ਹੁੰਦੀ।

## ਡਾਇਰੈਕਟਰੀ ਓਵਰਰਾਈਟ

- ਮੁੱਖ ਡਾਇਰੈਕਟਰੀ ਵਿੱਚ PG 17/18/19 ਦੇ ਕਾਲਮ-ਵਿਕਾਸ ਸ਼ਾਮਲ ਹਨ: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (ਟੇਬਲ ਦੇ ਰੋ-ਸੇਫਟੀ ਸਵਿੱਚ ਨੂੰ ਦਰਸਾਉਂਦਾ ਹੈ), `pg_attribute.attgenerated`, ਅਤੇ ਅੰਦਰੂਨੀ `tableoid`, `xmin`।
- ਸੀਕਵੈਂਸ, ਕਨਸਟ੍ਰੇਂਟ, ਡਿਫਾਲਟ, ਪਾਲਿਸੀ ਅਤੇ ਟ੍ਰਿਗਰਾਂ ਦੇ OID ਇੱਕੋ ਸੈਨੈਪਸ਼ਾਟ-ਪੱਧਰੀ ਅਲਾਟਮੈਂਟ ਟੇਬਲ ਤੋਂ ਨਿਰਧਾਰਤ ਕ੍ਰਮ ਵਿੱਚ ਤਿਆਰ ਹੁੰਦੇ ਹਨ: FNV-1a ਸੀਡ ਨਾਲ ਲੀਨੀਅਰ ਪ੍ਰੋਬਿੰਗ; ਪਹਿਲਾਂ ਸਟੋਰ ਕੀਤੇ OID ਰਿਜ਼ਰਵ ਕੀਤੇ ਜਾਂਦੇ ਹਨ, ਇਸ ਲਈ ਕਈ ਆਬਜੈਕਟਾਂ ਦੇ OID ਕਦੇ ਵੀ ਦੁਬਾਰਾ ਨਹੀਂ ਬਣਦੇ।
- `pg_roles`, `pg_user`, `pg_authid` ਅਤੇ `pg_db_role_setting` ਨੂੰ ਸੰਗਠਨ ਭੂਮਿਕਾ ਡਾਇਰੈਕਟਰੀ ਤੋਂ ਸੰਸ਼ਲੇਸ਼ਿਤ ਕੀਤਾ ਜਾਂਦਾ ਹੈ: ਕਨੈਕਸ਼ਨ ਦੀ ਉੱਪਰੀ ਹੱਦ, ਵੈਧਤਾ ਅਵਧੀ ਅਤੇ ਅਧਿਕਾਰ ਫਲੈਗ ਭੂਮਿਕਾ ਮੈਟਾਡਾਟਾ ਤੋਂ ਲਏ ਜਾਂਦੇ ਹਨ; ਡੇਟਾਬੇਸ ਅਤੇ ਭੂਮਿਕਾ ਦੀਆਂ ਟਾਈਮਆਉਟ ਉੱਪਰੀਆਂ ਹੱਦਾਂ ਨੂੰ ਕ੍ਰਮਵਾਰ ਸੈਟਿੰਗ ਲਾਈਨਾਂ ਵਜੋਂ ਪ੍ਰੋਜੈਕਟ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਸਰੋਤ ਭੂਮਿਕਾ ਮੈਟਾਡਾਟਾ ਪ੍ਰਦਾਨ ਨਾ ਕਰੇ ਤਾਂ ਸੈਸ਼ਨ ਦੀ ਆਪਣੀ ਭੂਮਿਕਾ ’ਤੇ ਵਾਪਸ ਆ ਜਾਂਦਾ ਹੈ।
- `pg_database.datconnlimit` ਡੇਟਾਬੇਸ ਦੀ ਕਨੈਕਸ਼ਨ ਸੀਮਾ ਨੂੰ ਦਰਸਾਉਂਦਾ ਹੈ; `0` (ਵਿਰਾਸਤ/ਅਸੀਮਿਤ) ਨੂੰ `-1` ਵਿੱਚ ਮੈਪ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- ਮੌਨਿਟਰਿੰਗ ਵਿਊਜ਼ pgAdmin 4 ਦੇ ਡੈਸ਼ਬੋਰਡ ਅਤੇ ਆਬਜੈਕਟ ਟ੍ਰੀ ਨੂੰ ਓਵਰਰਾਈਟ ਕਰਦੇ ਹਨ: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` ਆਦਿ। `rolbypassrls` ਰੋਲ ਦੇ ਅਸਲ `BYPASSRLS` ਗੁਣ ਨੂੰ ਦਰਸਾਉਂਦਾ ਹੈ; ਸੁਪਰਯੂਜ਼ਰਾਂ ਲਈ ਇਹ ਵਾਪਸ `true` ’ਤੇ ਆ ਜਾਂਦਾ ਹੈ।
- `information_schema` ਦਾ ਪੂਰਾ ਸੈੱਟ: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` ਆਦਿ।
- `pg_trigger` ਫੌਰਿਨ ਕੀ ਦੇ ਆਧਾਰ ’ਤੇ ਅੰਦਰੂਨੀ ਟ੍ਰਿਗਰ ਲਾਈਨਾਂ ਤਿਆਰ ਕਰਦਾ ਹੈ; `pg_policy`/`pg_policies` ਪਾਲਿਸੀ ਕਮਾਂਡ, ਲੂਜ਼ ਜਾਂ ਰਿਸਟ੍ਰਿਕਟਿਡ ਮੋਡ ਅਤੇ ਰੋਲ ਸੂਚੀ ਨੂੰ ਪ੍ਰੋਜੈਕਟ ਕਰਦੇ ਹਨ, ਅਤੇ `pg_policies.schemaname` ਟੇਬਲ ਦੇ ਸਕੀਮਾ ਤੋਂ ਵਿਸ਼ਲੇਸ਼ਿਤ ਹੁੰਦਾ ਹੈ; `information_schema.triggers` ਅਤੇ `information_schema.sequences` ਟੇਬਲ ਅਤੇ ਸੀਕਵੈਂਸ ਡਾਇਰੈਕਟਰੀ ਤੋਂ ਰੀਅਲ-ਟਾਈਮ ਵਿੱਚ ਸਿੰਥੇਸਾਈਜ਼ ਹੁੰਦੇ ਹਨ।

## ਬਿਲਿੰਗ ਵਿਊਜ਼

`pg_stat_org_usage`（9001） ਤੋਂ `pg_billing_current`（9005） ਤੱਕ ਵਿਊਜ਼ ਕੇਵਲ-ਪੜ੍ਹਨਯੋਗ ਵਰਚੁਅਲ ਵਿਊਜ਼ ਹਨ, ਹਰ ਸੰਗਠਨ ਲਈ ਸਟੋਰੇਜ਼ ਜ਼ੀਰੋ ਹੈ।

`storage_byte_sec` `u128` ਅਤੇ ਮੁਲਤਵੀ ਅੰਤਰ-ਸੰਚਾਰਣ ਦੀ ਵਰਤੋਂ ਕਰਦਾ ਹੈ: ਜ਼ਰੂਰਤ-ਨਾ-ਮੰਗੀਆਂ ਲਾਇਬ੍ਰੇਰੀਆਂ ਖਾਲੀ ਬਕੈਟ ਨਹੀਂ ਲਿਖਦੀਆਂ, ਪੜ੍ਹਦੇ ਸਮੇਂ ਮੌਜੂਦਾ ਤਾਰਕਿਕ ਆਕਾਰ ਨੂੰ ਬੀਤੇ ਸਕਿੰਟਾਂ ਨਾਲ ਗੁਣਾ ਕੀਤਾ ਜਾਂਦਾ ਹੈ। `pg_stat_org_usage` ਇੱਕੋ ਸੰਗਠਨ ਦੀਆਂ ਸਾਰੀਆਂ ਦਿਖਣਯੋਗ ਲਾਇਬ੍ਰੇਰੀਆਂ ਨੂੰ ਇੱਕ ਲਾਈਨ ਵਿੱਚ ਇਕੱਠਾ ਕਰਦਾ ਹੈ; `pg_billing_current` ਦੇ `storage_gb_month` ਅਤੇ `storage_gib_month` ਵੀ ਅੰਤਰ-ਸੰਚਾਰਣ ਬਾਅਦ ਬਾਈਟ-ਸਕਿੰਟਾਂ ’ਤੇ ਅਧਾਰਤ ਹਨ।

## ਸਿਸਟਮ ਫੰਕਸ਼ਨ

`SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` ਅਤੇ ਅਧਿਕਾਰ-ਵੇਰਵਾ ਫੰਕਸ਼ਨਾਂ ਆਦਿ ਦਾ ਮੁਲਾਂਕਣ ਕਰਦਾ ਹੈ। ਟ੍ਰਿਗਰ, ਰੂਲ ਅਤੇ ਪਾਰਟੀਸ਼ਨ ਡਿਸਕ੍ਰਿਪਟਰ `MetaSource` ਦੀਆਂ ਵਿਕਲਪਿਕ ਵਿਧੀਆਂ ਰਾਹੀਂ OID ਅਨੁਸਾਰ ਕੁਇਰੀ ਕੀਤੇ ਜਾਂਦੇ ਹਨ; ਇੰਡੈਕਸ ਅਤੇ ਬੰਧਨ ਖੋਜ ਸੈਸ਼ਨ ਦੇ ਦਿਖਣਯੋਗ ਖੇਤਰ ਨੂੰ ਕਵਰ ਕਰਦੀ ਹੈ（ਸੰਗਠਨ ਪ੍ਰਬੰਧਕ ਅਤੇ ਕਲਸਟਰ ਸੁਪਰਯੂਜ਼ਰ ਕਈ ਲਾਇਬ੍ਰੇਰੀਆਂ ਤੱਕ ਪਹੁੰਚ ਸਕਦੇ ਹਨ）; ਜੇ ਕੁਝ ਮੌਜੂਦ ਨਾ ਹੋਵੇ, ਤਾਂ “ਨਹੀਂ ਮਿਲਿਆ” ਦੀ ਗਲਤੀ ਵਾਪਸ ਕੀਤੀ ਜਾਂਦੀ ਹੈ। `pg_get_viewdef` ਵਿਊ ਦਾ OID ਵੀ ਸਵੀਕਾਰ ਕਰਦਾ ਹੈ; `pg_database_size` ਮੌਜੂਦਾ ਦਿਖਣਯੋਗ ਲਾਇਬ੍ਰੇਰੀ ਵਿੱਚ ਖੋਜ ਕਰਦਾ ਹੈ ਅਤੇ ਇੰਡੈਕਸ ਬਾਈਟਾਂ ਨੂੰ ਵੀ ਗਿਣਦਾ ਹੈ। `set_config` ਦੇ ਬਦਲਾਅ ਉਸੇ ਸੈਸ਼ਨ ਦੌਰਾਨ ਦਿਖਾਈ ਦਿੰਦੇ ਹਨ।
