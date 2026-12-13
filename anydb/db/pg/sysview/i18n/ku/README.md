# anydb_sysview

Peldankên sîstemê virtual ê PostgreSQL 19: `pg_catalog` û `information_schema` di dema rastîn de tên sentezkirin; li ser dîskê tên hilanîn nakin, tên kopîkirin nakin û li benda hevahengkirinê namînin.

Pirsgirêka mezinbûna tabloyên sîstemê di senaryoyên pir-xwedîderhêner de çareser dike: ji milyon tabloyan, milyon rêzên peldanka fîzîkî çênabin; tiştên ku kuncî dibînin her tim bi peldanka heyî re li hev tên.

## Skankirin

`VirtualSysTableScan` rêzan bi awayê herikbar û li gorî blokan derdixe. Di dema hejmartinê de bîranînê sabît dimîne; şertên `oid = X`, `attrelid = X` an `(relnamespace, relname)` tên şîfrekirin wekî yek lêgerîna xalî ya `SYS_META_OID`, tevahiya navberê nayê gerandin.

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

`RoleScope` ya `SessionAuth` qada dîtbariya fîzîkî diyar dike: rola asta bingehê tenê bingeha heyî dixwîne, rêveberê xwedîderhêner tevahiya xwedîderhênerê dixwîne, û superkariya klasterê di navbera xwedîderhêneran de derbas dibe. Veqetandina di navbera xwedîderhêneran de bi `WHERE` ya SQL ve girêdayî nîne.

Navgînên statîk di dema derbirînê de tên çêkirin: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` û hwd.; lêgerîn bîranînê heapê veqetandin nake.

## Vegirtina peldankê

- Peldanka sereke pêşketina stûnên PG 17/18/19 dihewîne: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` ku rewşa çalakkera ewlehiya rêzan a tabloyê nîşan dide, `pg_attribute.attgenerated`, herwiha `tableoid` û `xmin` ên veşartî.
- OIDên rêz, sînorkirin, nirxên standard, polîtîkayên ewlehiyê û tetmînkaran ji heman tabloya veqetandina asta snapshotê bi rêzeke sabît tên çêkirin: tofana FNV-1a bi lêgerîna xêzikî; pêşî OIDên berê hatine hilanîn tên parastin, gelek tişt qet heman hejmarê nagirin.
- `pg_roles`, `pg_user`, `pg_authid` û `pg_db_role_setting` ji peldanka rola xwedîderhêner tên sentezkirin: sînorê girêdanê, dema derbasbûnê û aliyên destûran ji metadaya rolê tên standin; sînorên dema derbasbûnê yên bingehê û rolê bi serê xwe tên veguhestin wekî rêzên mîhengê; dema metadaya rolê ji çavkaniyê neyê peyda kirin, vegere ser rola xwe ya civînê.
- `pg_database.datconnlimit` sînorê girêdanên bingehê nîşan dide; `0` (mîrasgirtî/bê sînor) wekî `-1` tê veguhestin.
- Înîsên çavdêriyê panela kontrolê û dara tiştan a pgAdmin 4 digirin nav xwe: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` û hwd. `rolbypassrls` taybetmendiya rastîn a `BYPASSRLS` ya rolê nîşan dide; ji bo superkaran ev nirx wekî rast tê vegerandin.
- Tevahiya `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` û hwd.
- `pg_trigger` ji kilîdên derveyî rêzên tetmînkara hundirîn çêdike; `pg_policy`/`pg_policies` fermanên polîtîkayê, moda nerm an sînorî û lîsteya rolan derdixe, û `pg_policies.schemaname` ji pola ku tablo têkildar e tê çareserkirin; `information_schema.triggers` û `information_schema.sequences` ji peldankên tablo û rêzan di dema rastîn de tên sentezkirin.

## Înîsên hesabkirinê

`pg_stat_tenant_usage` (9001) heta `pg_billing_current` (9005) înîsên virtual ên tenê-xwendinê ne û ji bo her xwedîderhênerê depokirina sifir e.

`storage_byte_sec` `u128` û veguhastina derengbixwe bi kar tîne: bingehên bêkar qutiyeke vala nadin; di dema xwendinê de mezinahiya mentiqî ya heyî bi çirkeyên derbasbûyî re tê zêdekirin. `pg_stat_tenant_usage` hemû bingehên dîtbar ên heman xwedîderhênerê di yek rêzê de kom dike; `storage_gb_month` û `storage_gib_month` yên `pg_billing_current` jî li ser bingeha byte-çirkeyên piştî veguhastinê tên hesabkirin.

## Fonksiyonên sîstemê

`SysFuncEval` fonksiyonên `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` û fonksiyonên destûr û danasînê dinirxîne. Deskrîptorên tetmînkaran, rêzik û parçeyan bi rêya rêbazên vebijarkî yên `MetaSource` li gorî OID tên lêgerîn; lêgerîna indeks û sînorkirinan qada dîtbar a civînê digire nav xwe (rêveberên xwedîderhêner û superkarên klasterê dikarin di navbera bingehan de derbas bibin), û dema tiştek tune be, xeletiya «nehat dîtin» tê vegerandin. `pg_get_viewdef` herwiha OIDê dîmenê qebûl dike; `pg_database_size` di bingeha heyî ya dîtbar de digere û byteên indeksan jî di hesabê de dihewîne. Guhertinên `set_config` di heman civînê de dîtinbar in.
