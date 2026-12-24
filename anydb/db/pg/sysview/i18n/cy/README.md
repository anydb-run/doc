# anydb_sysview

Cyfeiriadur system rhithiol PostgreSQL 19: yn cyfansoddi `pg_catalog` a `information_schema` mewn amser real, heb eu sgrinio i ddisg, heb eu copïo ac heb aros am gydamseru.

Mae'n datrys problem ehangu tablau'r system mewn senarios aml-sefydliadol: ni fydd un mil o filoedd o dablau'n cynhyrchu un mil o filoedd o resydd yn y catalog ffisegol, ac mae'r gwrthrychau y mae'r cleient yn eu gweld bob amser yn gyson â'r catalog cyfredol.

## Sganio

Mae `VirtualSysTableScan` yn llifo resiau mewn blociau. Mae cof yn aros yn gyson wrth rifoli; mae'r rhagdybiaethau `oid = X`, `attrelid = X` neu `(relnamespace, relname)` yn cael eu dehongli fel un ymholiad pwynt i `SYS_META_OID`, heb ymdrin â'r holl ofod enwau.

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

Mae `RoleScope` `SessionAuth` yn pennu'r parth gwelededd ffisegol: dim ond y gronfa ddata gyfredol y gall rôl ar lefel gronfa ddata ei darllen, gall gweinyddwr sefydliad darllen yr sefydliad cyfan, a gall defnyddiwr uwch y clwstwr fynd y tu hwnt i sefydliadau. Nid yw gwahanu rhwng sefydliadau'n dibynnu ar `WHERE` SQL.

Cynhyrchir y geiriadur sefydlog yn ystod y cyfnod cyfieithu: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` ac ati; nid yw ymholiadau'n neilltuo cof heap.

## Gorchuddio cyfeiriadur

- Mae'r cyfeiriadur craidd yn cynnwys esblygiad colofnau PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` yn adlewyrchu switsh diogelwch rhes ar gyfer tablau, `pg_attribute.attgenerated`, yn ogystal â `tableoid` a `xmin` ymddwybodol.
- Mae OIDau dilyniannau, cyfyngiadau, gwerthoedd rhagosodedig, polisïau a thrigerau yn cael eu neilltuo gan yr un tabl neilltuo ar lefel newidyn o'r un drefn sefydlog: sêl FNV-1a gyda phrofiad llinol, gan gadw OIDau a storwyd yn barod yn gyntaf, fel nad yw gwrthrychau amrywiol byth yn cael yr un rhif.
- Cynhyrchir `pg_roles`, `pg_user`, `pg_authid` a `pg_db_role_setting` o gatalog rôl y sefydliad: tynnir terfyn y cysylltiadau, cyfnod dilysrwydd a baneri hawliau o fetaddata'r rôl; cynrychiolir terfyn amser y gronfa ddata a'r rôl yn unigol fel rhesedd gosodiad; os nad yw'r ffynhonnell wedi darparu metaddata rôl, mae'n dychwelyd i rôl y sesiwn ei hun.
- Mae `pg_database.datconnlimit` yn adlewyrchu terfyn cysylltu'r banc data; mae `0` (etifeddu/heb derfyn) yn cael ei fapio i `-1`.
- Mae golwg monitro yn gorchuddio panel mesur a choeden gwrthrychau pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` ac ati. Mae `rolbypassrls` yn adlewyrchu priodwedd wirioneddol `BYPASSRLS` y rôl; mae uwch-ddefnyddwyr yn dychwelyd i `true`.
- Holl set `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` ac ati.
- Mae `pg_trigger` yn cynhyrchu resiau trigerau mewnol o allgyfeiriadau; mae `pg_policy`/`pg_policies` yn taflu gorchmynion polisi, modd llyfn neu gyfyngedig a rhestr rolau, ac mae `pg_policies.schemaname` yn cael ei ddehongli o'r patrwm y mae'r tabl yn perthyn iddo; mae `information_schema.triggers` a `information_schema.sequences` yn cael eu cyfansoddi mewn amser real o gyfeiriaduron tablau a dilyniannau.

## Golwg cyfraddu

Mae `pg_stat_org_usage`（9001）hyd at `pg_billing_current`（9005）yn rhagolwg rhithwir darllen-unig, heb unrhyw storio fesul sefydliad.

Mae `storage_byte_sec` yn defnyddio `u128` gyda chario drosodd oediol: nid yw dataestyn anweithredol yn ysgrifennu cwtgyddiau gwag; wrth ddarllen, caiff maint llennol presennol ei luosi â nifer yr eiliadau a drechodd. Mae `pg_stat_org_usage` yn cyfuno pob dataestyn gweledig o un sefydliad i un rhes; mae `storage_gb_month` a `storage_gib_month` yn `pg_billing_current` hefyd yn seiliedig ar eiliadau-bwytho wedi eu cario drosodd.

## Ffwythiannau system

Mae `SysFuncEval` yn gwerthuso `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, ffwythiannau hawliau a disgrifiadol, ac yn y blaen. Caiff trigrwyr, rheolau a disgrifwyr rhannu eu holi trwy OID drwy ddulliau dewisol `MetaSource`; mae chwiliad mynegion a chyfyngiadau yn cwmpasu ystod weledig yr sesiwn (gall gweinyddwyr sefydliadau a superddefnyddwyr clwstir groesi dataestynau), gan ddychwelyd gwall 'heb ei ganfod' pan fo gollwng. Mae `pg_get_viewdef` yn derbyn OID golygfa hefyd; mae `pg_database_size` yn chwilio o fewn y dataestyn gweledig cyfredol ac yn cyfrif bythau mynegai. Gwelir newidiadau `set_config` o fewn yr un sesiwn.
