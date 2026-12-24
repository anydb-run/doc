# anydb_sysview

PostgreSQL 19 virtuaalne süsteemikataloog: sünteesib reaalajas `pg_catalog` ja `information_schema`, ilma et andmed kirjutataks kettale, kopeeritaks või sünkroonimist oodataks.

See lahendab mitmeorganisatsiooni stsenaariumis süsteemitablede paisumise probleemi: miljon tablit ei tooda miljonit füüsilisi kataloogi kirjeid ning klientide nähtavad objektid vastavad alati jooksvale katalogile.

## Skaneerimine

`VirtualSysTableScan` toodab read plokkide kaupa voogedastusrežiimis. Loenduse ajal püsib mälu maht muutumatuna; predikaadid `oid = X`, `attrelid = X` või `(relnamespace, relname)` analüüsitakse üheks `SYS_META_OID` punktipäringuks, ilma kogu nimeruumi läbimata.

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

`SessionAuth` `RoleScope` määrab füüsilise nähtavuspiirkonna: andmebaasitaseme rollid loevad ainult jooksva andmebaasi, organisatsiooni haldurid loevad kogu organisatsiooni ja klastrisuperkasutajad toimivad organisatsioonide vahel. Organisatsioonidevaheline eraldatus ei põhine SQL `WHERE`-l.

Staatiline sõnastik genereeritakse kompyleerimise ajal: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` jt; päringud ei eralda heap-mälu.

## Kataloogide kattuvus

- Põhikataloog hõlmab PG 17/18/19 veergude arengut: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (kuvab tabeli ridade turvalisuse lüliti), `pg_attribute.attgenerated` ning varjatud `tableoid` ja `xmin`.
- Jadade, piirangute, vaikimissätete, poliitikate ja käivitajate OID-d genereeritakse ühe ja sama hetktõmmise tasandi eraldustabeli järgi kindlas järjekorras: FNV-1a seeme koos lineaarse otsinguga. Esmalt säilitatakse juba salvestatud OID-d ning mitu objekti ei saa kunagi sama numbrit.
- `pg_roles`, `pg_user`, `pg_authid` ja `pg_db_role_setting` sünteesitakse organisatsiooni rollikataloogist: ühenduste ülempiirangud, kehtivusajad ja lubamislippud võetakse rolli meetaandmetest; andmebaasi ja rolli ootusajapiirangud projitseeritakse vastavalt seadustea ridadeks. Kui allikas ei paku rolli meetaandmeid, tagasilanguseks on sessiooni enda roll.
- `pg_database.datconnlimit` kajastab andmebaasi ühenduste ülempiiri; `0` (pärilikkus/piiranguteta) kaardistatakse väärtuseks `-1`.
- Järelevalvevaated kattuvad pgAdmin 4 juhtpaneeli ja objektipuu andmetega: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` jt. `rolbypassrls` kajastab rolli tegelikku `BYPASSRLS` atribuuti; superkasutajate puhul tagastatakse `true`.
- Terve `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` jt.
- `pg_trigger` genereerib välisvõtmete põhjal sisemisi käivitajaridu; `pg_policy`/`pg_policies` projitseerib poliitika käsklused, leebem või rangem režiimi ning rollide loetelu, `pg_policies.schemaname` analüüsitakse tabeli kuuluvuse põhjal skeemist; `information_schema.triggers` ja `information_schema.sequences` sünteesitatakse reaalajas tabelite ja jadade kataloogidest.

## Arveldusvaated

`pg_stat_org_usage`（9001）kuni `pg_billing_current`（9005）on lugemisvirtuaalvaated, igale organisatsioonile nulli salvestuskoht.

`storage_byte_sec` kasutab `u128`-i ja lõuendatud ülekannet: inaktiivsed andmebaasid ei kirjuta tühje kausse, lugemisel korrutatakse jooksev loogiline suurus möödunud sekunditega. `pg_stat_org_usage` koondab sama organisatsiooni kõik nähtavad andmebaasid üheks reaks; `pg_billing_current` `storage_gb_month` ja `storage_gib_month` arvutatakse samamoodi ülekantud baidisekundite põhjal.

## Süsteemifunktsioonid

`SysFuncEval` hindab `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, lubamis- ja kirjeldusfunktsioonid jm. Triggerid, reeglid ja partitsioneerimisdeskriptorid küsitakse OID-i kaudu `MetaSource` valikuliste meetoditega; indeksite ja piirangute otsing hõlmab sessiooni nähtavat piirkonda (organisatsiooni haldurid ja klastrisuperkasutajad võivad toimida andmebaaside vahel), puudumisel tagastatakse leidumatuse viga. `pg_get_viewdef` aktsepteerib samuti vaate OID-i; `pg_database_size` otsitakse jooksvas nähtavas andmebaasis ning arvestatakse indeksi baidisid. `set_config` muudatused on nähtavad samas sessioonis.
