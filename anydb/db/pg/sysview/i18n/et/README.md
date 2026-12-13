# anydb_sysview

PostgreSQL 19 virtuaalne süsteemikataloog: sünteesib reaalajas `pg_catalog` ja `information_schema`, ilma et andmed kirjutataks kettale, kopeeritaks või sünkroonimist oodataks.

Lahendab süsteemitabelite paisumise probleemi mitme rentniku stsenaariumides: miljon tabelit ei tekita miljonit füüsilist kataloogirida ning klientidele kuvatud objektid vastavad alati praegusele kataloogile.

## Skaneerimine

`VirtualSysTableScan` toodab read plokkide kaupa voogedastusrežiimis. Loenduse ajal püsib mälu maht muutumatuna; predikaadid `oid = X`, `attrelid = X` või `(relnamespace, relname)` analüüsitakse üheks `SYS_META_OID` punktipäringuks, ilma kogu nimeruumi läbimata.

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

`SessionAuth` objekti `RoleScope` määrab füüsilise nähtavuspiiri: andmebaasitasandi roll näeb ainult oma andmebaasi, rentniku administraator kogu rentniku ja klasteri superkasutaja kõiki rentnikke. Rentnikevaheline isoleerimine ei sõltu SQL-i `WHERE`-tingimustest.

Staatiline sõnastik genereeritakse kompyleerimise ajal: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` jt; päringud ei eralda heap-mälu.

## Kataloogide kattuvus

- Põhikataloog hõlmab PG 17/18/19 veergude arengut: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (kuvab tabeli ridade turvalisuse lüliti), `pg_attribute.attgenerated` ning varjatud `tableoid` ja `xmin`.
- Jadade, piirangute, vaikimissätete, poliitikate ja käivitajate OID-d genereeritakse ühe ja sama hetktõmmise tasandi eraldustabeli järgi kindlas järjekorras: FNV-1a seeme koos lineaarse otsinguga. Esmalt säilitatakse juba salvestatud OID-d ning mitu objekti ei saa kunagi sama numbrit.
- `pg_roles`, `pg_user`, `pg_authid` ja `pg_db_role_setting` sünteesitatakse rentniku rollide kataloogist: ühenduste ülempiir, kehtivusaeg ja õiguste märgid võetakse rolli metainfolest, andmebaasi ja rolli aegumistähtajad projitseeritakse eraldi seadistusridadena; kui allikast rolli metainfot ei ole, kasutatakse istungi enda rolli.
- `pg_database.datconnlimit` kajastab andmebaasi ühenduste ülempiiri; `0` (pärilikkus/piiranguteta) kaardistatakse väärtuseks `-1`.
- Järelevalvevaated kattuvad pgAdmin 4 juhtpaneeli ja objektipuu andmetega: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` jt. `rolbypassrls` kajastab rolli tegelikku `BYPASSRLS` atribuuti; superkasutajate puhul tagastatakse `true`.
- Terve `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` jt.
- `pg_trigger` genereerib välisvõtmete põhjal sisemisi käivitajaridu; `pg_policy`/`pg_policies` projitseerib poliitika käsklused, leebem või rangem režiimi ning rollide loetelu, `pg_policies.schemaname` analüüsitakse tabeli kuuluvuse põhjal skeemist; `information_schema.triggers` ja `information_schema.sequences` sünteesitatakse reaalajas tabelite ja jadade kataloogidest.

## Arveldusvaated

`pg_stat_tenant_usage` (9001) kuni `pg_billing_current` (9005) on ainult lugemisega virtuaalsed vaated, mis ei võta ühegi rentniku puhul salvestusruumi.

`storage_byte_sec` kasutab `u128`-tühikut ja edasilükatud ümberarvestust: hõivatud andmebaasid ei kirjuta tühje kaste ning lugemisel korrutatakse praegune loogiline suurus möödunud sekundite arvuga. `pg_stat_tenant_usage` koondab sama rentniku kõik nähtavad andmebaasid üheks reaks; `pg_billing_current` väärtused `storage_gb_month` ja `storage_gib_month` arvutatakse samuti ümberarvestatud bait-sekundite põhjal.

## Süsteemifunktsioonid

`SysFuncEval` hindab funktsioone `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` ning õiguste ja kirjelduste funktsioone. Käivitajate, reeglite ja partitsioneerimisdeskriptorite kohta tehakse päringud `MetaSource` valikuliste meetodite kaudu OID järgi; indeksite ja piirangute otsing hõlmab istungi nähtavat ulatust (rentniku administraatorid ja klasteri superkasutajad võivad otsida üle andmebaasipiiride). Andmete puudumisel tagastatakse vea „ei leitud". `pg_get_viewdef` võtab vastu ka vaate OID; `pg_database_size` otsib praeguselt nähtavalt andmebaasilt ning arvestab ka indeksite baitide suuruse. `set_config` tehtud muudatused on nähtavad samas istungis.
