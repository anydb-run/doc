# anydb_sysview

Direktoria virtuale e sistemit në PostgreSQL 19: sintetizohet në kohë reale `pg_catalog` dhe `information_schema`, pa shkruar në disk, pa kopjuar, pa pritur sinkronizim.

Zgjidh problemin e fryrjes së tabelave të sistemit në skenarë me organizata të shumta: një milion tabela nuk prodhojnë një milion rreshta në katalogun fizik, ndërsa objektet që shfaq klienti përputhen gjithmonë me katalogun aktual.

## Skanimi

`VirtualSysTableScan` nxjerr rreshtat në rrjedhë, sipas blloqeve. Gjatë enumerimit, memoria mbetet konstante; predikatet `oid = X`, `attrelid = X` ose `(relnamespace, relname)` interpretohen si një kërkim i vetëm me pikë `SYS_META_OID`, pa e përshkuar të gjithë hapësirën e emërtimit.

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

`RoleScope`-i i `SessionAuth` përcakton domenin fizik të dukshmërisë: rolet në nivel të bazës së të dhënave lexojnë vetëm bazën aktuale, administratorët e organizatës lexojnë të gjithë organizatën, ndërsa superpërdoruesit e klasterit operojnë ndëroorganizatë. Izolimi ndëroorganizatë nuk mbështetet te `WHERE`-i i SQL-it.

Fjalorët statikë gjenerohen gjatë kompilimit: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` e të tjerë; kërkimet nuk alokojnë memorie në grumbull.

## Mbulimi i direktorive

- Direktoria kryesore përfshin evolucionin e kolonave të PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` që pasqyron ndezjen e sigurisë së rreshtave të tabelës, `pg_attribute.attgenerated`, si edhe `tableoid` dhe `xmin` implicitë.
- OID-et e sekuencave, kufizimeve, vlerave parazgjedhëse, politikave dhe ndezuesve gjenerohen nga e njëjta tabelë e nivelit të snapshot-it, sipas një rendi të fiksuar: farë FNV-1a me eksplorim linear; ruhen fillimisht OID-et e ruajtura, objektet e shumta nuk përdorin kurrë të njëjtin numër.
- `pg_roles`, `pg_user`, `pg_authid` dhe `pg_db_role_setting` sintetizohen nga katalogu i roleve të organizatës: kufiri i lidhjeve, afati i vlefshmërisë dhe shenjat e lejeve merren nga meta-datat e rolit, ndërsa kufijtë e skadencës së bazës së të dhënave dhe të rolit projektohen përkatësisht si rreshta konfigurimi; kur burimi nuk ofron meta-data të rolit, përdoret roli i vetë seancës.
- `pg_database.datconnlimit` pasqyron kufirin e lidhjeve të bazës së dhënave; `0`（trashëgimi/pa kufi）mapohet në `-1`.
- Pamjetat e monitorimit mbulojnë panelin e kontrollit dhe pemën e objekteve të pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` e të tjerë. `rolbypassrls` pasqyron vetinë reale `BYPASSRLS` të rolit; për superpërdoruesin kthehet si e vërtetë.
- E gjithë `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` e të tjerë.
- `pg_trigger` gjeneron rreshta të brendshëm ndezës nga çelësat e huaj; `pg_policy`/`pg_policies` projektojnë komandat e politikave, modalitetin e lirë ose të kufizuar dhe listën e roleve, `pg_policies.schemaname` analizohet nga skema ku i përket tabela; `information_schema.triggers` dhe `information_schema.sequences` sintetizohen në kohë reale nga direktoriat e tabelave dhe sekuencave.

## Pamjetat e faturimit

Nga `pg_stat_org_usage` (9001) deri te `pg_billing_current` (9005) janë pamje virtuale vetëm për lexim, me ruajtje zero për çdo organizatë.

`storage_byte_sec` përdor `u128` dhe transferim të shtyrë: bazat e papërdorura nuk shkruajnë kosh të zbrazët, ndërsa gjatë leximit madhësia logjike aktuale shumëzohet me sekondat e kaluara. `pg_stat_org_usage` i bashkon të gjitha bazat e dukshme të së njëjtës organizatë në një rresht; `storage_gb_month` dhe `storage_gib_month` të `pg_billing_current` llogariten gjithashtu mbi bazën e sekondave-bajtë të transferuara.

## Funksionet e sistemit

`SysFuncEval` vlerëson `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` si dhe funksione të tjera për lejet dhe përshkrimet. Përshkrimet e triggerave, rregullave dhe ndarjeve kërkohen sipas OID-it përmes metodave opsionale të `MetaSource`-it; kërkimi i indekseve dhe kufizimeve mbulon domenin e dukshëm të seancës (administratorët e organizatës dhe superpërdoruesit e klasterit mund të kërkojnë ndërbazë), ndërsa kur nuk gjendet kthehet një gabim se elementi nuk u gjet. `pg_get_viewdef` pranon gjithashtu OID-in e pamjes; `pg_database_size` kërkon në bazën e dukshme aktuale dhe përfshin bajtet e indekseve. Ndryshimet e `set_config`-it bëhen të dukshme brenda së njëjtës seancë.
