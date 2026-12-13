# anydb_sysview

Virtual system directory ng PostgreSQL 19: real-time na pagbuo ng `pg_catalog` at `information_schema`—walang pagsulat sa disk, walang pagkopya, walang paghihintay sa synchronization.

Nilulutas nito ang paglaki ng system tables sa multi-tenant na konteksto: isang milyong table ay hindi lilikha ng isang milyong linya sa pisikal na directory; palaging tumutugma ang mga object na nakikita ng client sa kasalukuyang directory.

## Pag-scan

Ang `VirtualSysTableScan` ay naglalabas ng mga linya bilang stream ayon sa bawat block. Nanatiling pareho ang memorya habang nag-e-enumerate; ang mga predicate na `oid = X`, `attrelid = X`, o `(relnamespace, relname)` ay binibigyang-kahulugan bilang isang point lookup sa `SYS_META_OID`—hindi nila ii-iterate ang buong namespace.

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

Ang `RoleScope` ng `SessionAuth` ang nagtatakda ng pisikal na saklaw ng visibility: ang mga role sa antas ng database ay nakakakita lamang sa kasalukuyang database, ang mga tenant administrator ay nakakakita sa buong tenant, at ang mga cluster superuser ay lumalabas sa pagitan ng mga tenant. Ang paghihiwalay sa pagitan ng mga tenant ay hindi umaasa sa SQL `WHERE`.

Ang mga static dictionary ay binubuo sa compile time: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace`, at iba pa—hindi nag-a-allocate ng heap memory ang mga query.

## Saklaw ng directory

- Kasama sa pangunahing directory ang ebolusyon ng mga column sa PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` na nagpapakita ng row-security switch ng table, `pg_attribute.attgenerated`, pati na rin ang mga implicit na `tableoid` at `xmin`.
- Ang mga OID para sa sequence, constraint, default value, policy, at trigger ay binubuo mula sa isang snapshot-level na allocation table ayon sa nakapirmang pagkakasunod: FNV-1a seed na may linear probing; una nitong inirereserba ang mga nakaimbak na OID, kaya hindi kailanman magkakaroon ng paulit na numero ang maraming object.
- Ang `pg_roles`, `pg_user`, `pg_authid`, at `pg_db_role_setting` ay binubuo mula sa tenant role directory: ang connection limit, validity period, at permission flag ay kinukuha mula sa role metadata; ang mga timeout limit ng database at role ay magkakaibang projected na setting row; kapag walang ibinigay na role metadata ang source, babalik ito sa sariling role ng session.
- Ang `pg_database.datconnlimit` ay nagpapakita ng connection limit ng database; ang `0` (inherit/hindi limitado) ay nagma-map sa `-1`.
- Ang mga monitoring view ay sumasaklaw sa dashboard at object tree ng pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats`, at iba pa. Ipinapakita ng `rolbypassrls` ang tunay na `BYPASSRLS` attribute ng role; para sa superuser, ito ay laging true.
- Buong `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences`, at iba pa.
- Ang `pg_trigger` ay naglililikha ng mga internal trigger row mula sa foreign key; ang `pg_policy`/`pg_policies` ay nagpo-project ng mga policy command, permissive o restrictive mode, at listahan ng mga role; ang `pg_policies.schemaname` ay nire-resolve mula sa schema kung saan kabilang ang table; ang `information_schema.triggers` at `information_schema.sequences` ay binubuo nang real-time mula sa mga directory ng table at sequence.

## Mga billing view

Mula `pg_stat_tenant_usage` (9001) hanggang `pg_billing_current` (9005) ay mga read-only na virtual view na may zero storage bawat tenant.

Ginagamit ng `storage_byte_sec` ang `u128` at delayed carry-over: hindi nagsusulat ng mga empty bucket ang idle na database; kapag nagbabasa, i-multiply ang kasalukuyang logical size sa mga segundo na lumipas. Pinagsasama ng `pg_stat_tenant_usage` ang lahat ng nakikitang database sa iisang tenant sa iisang row; ang `storage_gb_month` at `storage_gib_month` ng `pg_billing_current` ay kinakalkula rin batay sa na-carry-over na byte-seconds.

## Mga system function

Sinusuri ng `SysFuncEval` ang `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, at iba pang permission at description function. Ang mga trigger, rule, at partition descriptor ay kinukuha ayon sa OID sa pamamagitan ng mga optional method ng `MetaSource`; ang paghahanap sa index at constraint ay sumasaklaw sa visible scope ng session (ang tenant administrator at cluster superuser ay maaaring tumawid sa iba't ibang database), at kung wala ito, magbabalik ng not-found error. Tinatanggap din ng `pg_get_viewdef` ang view OID; hinahanap ng `pg_database_size` sa kasalukuyang nakikitang database at isinasama ang mga byte ng index. Ang mga pagbabago sa `set_config` ay nakikita sa loob ng parehong session.
