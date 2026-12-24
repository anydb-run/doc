# anydb_sysview

Virtualni sistemski imeniki PostgreSQLa 19: v realnem času združita `pg_catalog` in `information_schema`, ne pišeta na disk, ne kopirata in ne čakata na sinhronizacijo.

Rešuje problem napihnjenosti sistemskih tabel v večorganizacijskih scenarijih: milijon tabel ne ustvari milijona vrstic v fizičnem imeniku, objekti, ki jih vidi odjemalec, pa so vedno usklajeni s trenutnim imenikom.

## Skeniranje

`VirtualSysTableScan` vrstice pretaka in izpisuje po blokih. Med naštevanjem ostaja poraba pomnilnika konstantna; predikati `oid = X`, `attrelid = X` ali `(relnamespace, relname)` se razčlenijo v eno samo točkovno poizvedbo `SYS_META_OID` in ne prečkajo celotnega prostora imen.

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

`RoleScope` v `SessionAuth` določa fizično vidno območje: vloge na ravni zbirke podatkov berejo samo trenutno zbirko, organizacijski skrbniki celotno organizacijo, superuporabniki klasterja pa več organizacij. Izolacija med organizacijami ni odvisna od SQL-ovega `WHERE`.

Statični slovar se ustvari že med prevajanjem: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` in drugi; poizvedbe ne prirejajo pomnilnika na kupu.

## Prekrivanje imenikov

- Osrednji imenik vključuje razvoj stolpcev v PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (ki odraža preklop varnosti vrstic tabele), `pg_attribute.attgenerated` ter implicitni `tableoid` in `xmin`.
- OID-ji zaporedij, omejitev, privzetih vrednosti, politik in sprožilcev se ustvarjajo iz iste tabele na ravni posnetka po določenem vrstnem redu: z začetno vrednostjo FNV-1a in linearno iskalno metodo. Najprej se ohranijo že shranjeni OID-ji, zato se več objektom nikoli ne dodeli iste številke.
- `pg_roles`, `pg_user`, `pg_authid` in `pg_db_role_setting` se sestavljajo iz imenika organizacijskih vlog: omejitve povezav, roki veljavnosti in zastavice dovoljenj se črpajo iz metapodatkov vlog, roki za zbirko podatkov in vlogo pa se ločeno preslikata v vrstice nastavitev; kadar izvorni metapodatki vlog niso na voljo, se uporabi vloga same seje.
- `pg_database.datconnlimit` odraža zgornjo mejo povezav zbirke podatkov; `0` (podedovano/brez omejitve) se preslika v `-1`.
- Nadzorni pogledi pokrivajo nadzorno ploščo in drevo objektov v pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` in drugi. `rolbypassrls` odraža dejansko lastnost `BYPASSRLS` vloge; pri superuporabnikih se vrne `true`.
- Celoten `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` in drugi.
- `pg_trigger` ustvari notranje vrstice sprožilcev iz zunanjih ključev, `pg_policy`/`pg_policies` preslikujeta ukaze politik, način prožnosti ali omejenosti ter seznam vlog; `pg_policies.schemaname` se razčleni iz sheme, ki ji pripada tabela. `information_schema.triggers` in `information_schema.sequences` se v realnem času združujeta iz imenikov tabel in zaporedij.

## Pogledi za obračunavanje

Od `pg_stat_org_usage` (9001) do `pg_billing_current` (9005) so samo za branje virtualni pogledi, ki na organizacijo ne porabijo nobenega prostora.

`storage_byte_sec` uporablja `u128` in odloženo prenašanje: neaktivne zbirke podatkov ne pišejo praznih posod, ob branju pa se trenutna logična velikost pomnoži s preteklimi sekundami. `pg_stat_org_usage` vse vidne zbirke podatkov iste organizacije združi v eno vrstico; `storage_gb_month` in `storage_gib_month` v `pg_billing_current` se prav tako izračunata na podlagi prenesenih bajt-sekund.

## Sistemske funkcije

`SysFuncEval` ovrednoti `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, funkcije za dovoljenja in opise ter drugo. Sprožilce, pravila in opisovalce razdelkov se prek opcionalnih metod `MetaSource` poizvedujejo po OID-ih, iskanje indeksov in omejitev pa zajema vidno območje seje (organizacijski skrbniki in superuporabniki klasterja lahko dostopajo med zbirkami podatkov); ob manjkajočem podatku se vrne napaka, da element ni bil najden. `pg_get_viewdef` sprejema tudi OID pogleda; `pg_database_size` poišče podatke v trenutno vidni zbirki podatkov in vključi bajte indeksov. Spremembe, ki jih izvede `set_config`, so vidne v isti seji.
