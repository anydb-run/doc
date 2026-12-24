# anydb_sysview

Virtual system directory ng PostgreSQL 19: real-time na pagbuo ng `pg_catalog` at `information_schema`—walang pagsulat sa disk, walang pagkopya, walang paghihintay sa synchronization.

Nilulutas nito ang problema ng pagkalaki ng mga system table sa mga multi-organization scenario: ang isang milyong table ay hindi magbubunga ng isang milyong row sa pisikal na directory, at ang mga object na nakikita ng client ay palaging tumutugma sa kasalukuyang directory.

## Pag-scan

Ang `VirtualSysTableScan` ay naglalabas ng mga linya bilang stream ayon sa bawat block. Nanatiling pareho ang memorya habang nag-e-enumerate; ang mga predicate na `oid = X`, `attrelid = X`, o `(relnamespace, relname)` ay binibigyang-kahulugan bilang isang point lookup sa `SYS_META_OID`—hindi nila ii-iterate ang buong namespace.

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

Ang `RoleScope` ng `SessionAuth` ang nagtatakda ng pisikal na saklaw ng visibility: ang mga role sa antas ng database ay nakakabasa lamang sa kasalukuyang database, ang mga administrator ng organisasyon ay nakakabasa sa buong organisasyon, at ang mga superuser ng cluster ay tumatampe sa iba't ibang organisasyon. Ang paghihiwalay sa pagitan ng mga organisasyon ay hindi umaasa sa SQL `WHERE`.

Ang mga static dictionary ay binubuo sa compile time: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace`, at iba pa—hindi nag-a-allocate ng heap memory ang mga query.

## Saklaw ng directory

- Kasama sa pangunahing directory ang ebolusyon ng mga column sa PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` na nagpapakita ng row-security switch ng table, `pg_attribute.attgenerated`, pati na rin ang mga implicit na `tableoid` at `xmin`.
- Ang mga OID para sa sequence, constraint, default value, policy, at trigger ay binubuo mula sa isang snapshot-level na allocation table ayon sa nakapirmang pagkakasunod: FNV-1a seed na may linear probing; una nitong inirereserba ang mga nakaimbak na OID, kaya hindi kailanman magkakaroon ng paulit na numero ang maraming object.
- Ang `pg_roles`, `pg_user`, `pg_authid`, at `pg_db_role_setting` ay binubuo mula sa directory ng mga role ng organisasyon: ang limitasyon sa koneksyon, panahon ng bisa, at mga flag ng pahintulot ay kinukuha mula sa metadata ng role; ang mga timeout limit para sa database at role ay ini-project nang hiwalay bilang mga row ng setting; kung hindi nagbigay ng metadata ng role ang pinagmulan, babalik ito sa sariling role ng session.
- Ang `pg_database.datconnlimit` ay nagpapakita ng connection limit ng database; ang `0` (inherit/hindi limitado) ay nagma-map sa `-1`.
- Ang mga monitoring view ay sumasaklaw sa dashboard at object tree ng pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats`, at iba pa. Ipinapakita ng `rolbypassrls` ang tunay na `BYPASSRLS` attribute ng role; para sa superuser, ito ay laging true.
- Buong `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences`, at iba pa.
- Ang `pg_trigger` ay naglililikha ng mga internal trigger row mula sa foreign key; ang `pg_policy`/`pg_policies` ay nagpo-project ng mga policy command, permissive o restrictive mode, at listahan ng mga role; ang `pg_policies.schemaname` ay nire-resolve mula sa schema kung saan kabilang ang table; ang `information_schema.triggers` at `information_schema.sequences` ay binubuo nang real-time mula sa mga directory ng table at sequence.

## Mga billing view

Mula sa `pg_stat_org_usage` (9001) hanggang `pg_billing_current` (9005), ang mga ito ay mga read-only virtual view, at bawat organisasyon ay may zero storage.

Ginagamit ng `storage_byte_sec` ang `u128` at delayed na carry-over: hindi nagsusulat ng empty bucket ang mga idle na database; kapag nagbabasa, i-multiply ang kasalukuyang logical size sa bilang ng mga segundo na lumipas. Pinagsasama-sama ng `pg_stat_org_usage` ang lahat ng nakikitang database sa iisang organisasyon sa isang row; ang `storage_gb_month` at `storage_gib_month` ng `pg_billing_current` ay kinakalkula rin batay sa mga byte-second na na-carry over na.

## Mga system function

Sinusuri ng `SysFuncEval` ang `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, pati na ang mga function para sa pahintulot at deskripsyon. Ang mga trigger, rule, at partition descriptor ay kinukuha sa pamamagitan ng mga optional method ng `MetaSource` gamit ang OID; ang paghahanap para sa mga index at constraint ay sumasaklaw sa visible scope ng session (ang mga administrator ng organisasyon at superuser ng cluster ay maaaring tumawid sa mga database), at kung wala ito, magbabalik ng not-found error. Tinatanggap din ng `pg_get_viewdef` ang OID ng view; hinahanap ng `pg_database_size` sa kasalukuyang nakikitang database at isinasama ang mga byte ng index. Ang mga pagbabago mula sa `set_config` ay nakikita sa loob ng parehong session.
