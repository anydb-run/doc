# anydb_sysview

La virtuala sistemkatalogo de PostgreSQL 19: ĝi rekte kunmetas `pg_catalog` kaj `information_schema` en reala tempo, sen skribi al disko, sen kopii, sen atendi sinkronigon.

Ĝi solvas la problemon de ŝvelado de sistemaj tabeloj en multorganizaj scenaroj: miliono da tabeloj ne generas milionon da linioj en la fizika katalogo, kaj la objektoj videblaj al la kliento ĉiam kongruas kun la nuna katalogo.

## Skanado

`VirtualSysTableScan` eldonas liniojn laŭbloke en fluo. Dum enumerado la memoruzado restas konstanta; la predikoj `oid = X`, `attrelid = X` aŭ `(relnamespace, relname)` estas analizataj kiel unuopa punkta serĉo per `SYS_META_OID` kaj ne travidas la tutan nomspacon.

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

La `RoleScope` de `SessionAuth` determinas la fizikan videblecan areon: roloj je datumbaz-nivelo legas nur la nunan datumbazon, organizaj administrantoj legas la tutan organizon, kaj klusteraj superuzantoj aliras trans organizojn. Interorganiza izolado ne dependas de SQL `WHERE`.

La statika vortaro estas generata dum kompilado: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` kaj aliaj; demandoj ne asignas memoron sur la amasigilo.

## Kataloga supermeto

- La kerna katalogo enhavas la kolumnan evoluon de PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` kiu spegulas la linian sekurecan ŝaltilon de tabelo, `pg_attribute.attgenerated`, kaj la implicitajn `tableoid` kaj `xmin`.
- La OID-oj de sekvencoj, limigoj, defaŭltaj valoroj, politikoj kaj stimuloj estas generataj de la sama tabelo de asignoj je momentŝova nivelo laŭ fiksa ordo: FNV-1a semo kun lineara sondado, unue konservas jam konservitajn OID-ojn, do pluraj objektoj neniam ricevas duoblecan numeron.
- `pg_roles`, `pg_user`, `pg_authid` kaj `pg_db_role_setting` estas kunmetitaj el la katalogo de organizaj roloj: la konekta limo, la valideca periodo kaj la permesaj flagoj estas prenitaj el la metadatoj de la rolo; la tempo-limoj de datumbazo kaj rolo estas respektive mapitaj al agordaj linioj; se la fonto ne provizas rolo-metadatojn, oni revenas al la rolo mem de la sesio.
- `pg_database.datconnlimit` spegulas la konektan limon de la bazdato; `0` (heredita/neslima) estas mapita al `-1`.
- La monitoraj vidaĵoj supermetas la kontrolpanelon kaj la objekta arbo de pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` kaj aliaj. `rolbypassrls` spegulas la veran `BYPASSRLS`-atributon de la rolo; por superuzantoj ĝi revenas al vera.
- La kompleta `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` kaj aliaj.
- `pg_trigger` generas internajn stimulajn liniojn el eksteraj ŝlosiloj; `pg_policy`/`pg_policies` projekcias la politikajn komandojn, la malstreĉan aŭ limigan reĝimon kaj la rolan liston; `pg_policies.schemaname` estas analizata el la skemo, al kiu apartenas la tabelo. `information_schema.triggers` kaj `information_schema.sequences` estas realtempe kunmetataj el la katalogoj de tabeloj kaj sekvencoj.

## Fakturaj vidaĵoj

De `pg_stat_org_usage` (9001) ĝis `pg_billing_current` (9005) estas nurlegaj virtualaj rigardoj, kun nula stoko por ĉiu organizo.

`storage_byte_sec` uzas `u128` kaj prokrastitajn transdonojn: inaktivaj datumbazoj ne skribas en malplenajn ujojn, kaj dum legado oni multiplikas la nunan logikan grandecon per la pasintaj sekundoj. `pg_stat_org_usage` kunigas ĉiujn videblajn datumbazojn de la sama organizo en unu linion; `storage_gb_month` kaj `storage_gib_month` de `pg_billing_current` ankaŭ estas kalkulitaj surbaze de la transdonitaj bajtosekundoj.

## Sistemaj funkcioj

`SysFuncEval` taksas `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` kaj funkciojn pri permesoj kaj priskriboj. Gatiloj, reguloj kaj partigpriskribantoj estas serĉataj laŭ OID per la opcionaj metodoj de `MetaSource`; indekso- kaj limigo-serĉoj ampleksas la videblan agadkampon de la sesio (organizaj administrantoj kaj klusteraj superuzantoj povas transiri datumbazojn), kaj manko rezultas en eraro „ne trovita". `pg_get_viewdef` ankaŭ akceptas OID de rigardo; `pg_database_size` serĉas en la nuna videbla datumbazo kaj enkalkulas la bajtojn de la indeksoj. Ŝanĝoj faritaj per `set_config` estas videblaj ene de la sama sesio.
