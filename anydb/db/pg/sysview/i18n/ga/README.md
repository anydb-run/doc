# anydb_sysview

Comhad córais fhíorúil PostgreSQL 19: comhcheanglaíonn sé `pg_catalog` agus `information_schema` i bhfíor-am, gan iad a scríobh ar dhiosca, gan iad a chóipeáil, gan fanacht le comhchruinneáil.

Réitíonn sé an fhadhb mhéadaithe na gclár córais i gcásanna il-iascánta: ní gheobhaidh milliún clár milliún ráiteas fisiciúil chomhaid, agus beidh na nithe a fheiceann an t-úsáideoir clioánta i gcónaí ag teacht leis an gcomhad reatha.

## Scanadh

Tugann `VirtualSysTableScan` ráitis amach mar shruthanna blúirí. Fanann cuimhne seasta le linn liostaithe; paraiseáiltear na réamhghníomhartha `oid = X`, `attrelid = X` nó `(relnamespace, relname)` mar cheist phointe amháin `SYS_META_OID`, gan an spás-ainm ar fad a thrasnú.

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

Socraíonn `RoleScope` i `SessionAuth` an raon fisiciúil infheicthe: ní fheiceann ról ar leibhéal an bhunachair ach an bunachar reatha; léann riarthóirí iasctach an t-iascántas ar fad; téann sárhúsáideoirí comhchuibhrithe thar iasctais. Ní bhraitheann an scaradh idir iasctais ar `WHERE` i SQL.

Gintear na stóráin fhocail statacha le linn comhchlúda: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` agus eile; ní dhéannann fiosrúcháin cuimhne stac a leithdháileadh.

## Clúdach an chomhaid

- Áirítear sa phríomhchomhad forbairt na gcolún in PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` a léiríonn scaosán sábháilteachta ráiteas an chláir, `pg_attribute.attgenerated`, in éagmaise le `tableoid` agus `xmin` folaigh.
- Gintear OID na seicheamh, na srianta, na luachanna réamhshocraithe, na beartais agus na spreagthóirí ó thábla leithdháilte ar leibhéal snáipéada amháin, i seicheamh seasta: síol FNV-1a le taisteal líneach; coinnítear na OID atá stóráilte cheana ar dtús, agus ní bhronnfar uimhir dhúbailte ar dhá nith riamh.
- Comhcheanglaítear `pg_roles`, `pg_user`, `pg_authid` agus `pg_db_role_setting` ó chomhad ról an iasctáin: baintear teorainn naisc, tréimhse bailíochta agus bratacha ceadanna ó mheiteashonraí an ról; taispeántar teorainneacha ama an bhunachair agus an ról mar ráitis socraithe ar leith; nuair nach soláthraíonn an fhoinse meiteashonraí ról, tagraítear ar ais do ról an tseisiúin féin.
- Léiríonn `pg_database.datconnlimit` teorainn naisc an bhunachair; mapáiltear `0` (óidhreacht/gan teorainn) go `-1`.
- Clúdaíonn radharcanna monatóireachta táblaí bord agus crann nithe pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` agus eile. Léiríonn `rolbypassrls` an ghné `BYPASSRLS` fhíor an ról; tagraíonn sárhúsáideoirí ar ais go fíor.
- An `information_schema` iomlán: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` agus eile.
- Gineann `pg_trigger` ráitis spreagthóir inmheánacha ó chluichíochtaí eile; taispeánann `pg_policy`/`pg_policies` orduithe beartais, mód scaoilte nó srianta agus liosta rólanna; paraiseáiltear `pg_policies.schemaname` ón scéim a bhaineann leis an gclár; comhcheanglaítear `information_schema.triggers` agus `information_schema.sequences` i bhfíor-am ó chomhaid clár agus seicheamh.

## Radharcanna táille

Is radharcanna fíorúla léiteamháin iad `pg_stat_tenant_usage` (9001) go `pg_billing_current` (9005), agus stóráil nialasach in aghaidh an iasctáin.

Úsáideann `storage_byte_sec` `u128` agus iompar moillithe: ní scríobhann bunachair shuaimhneacha bairillí folmha; nuair a léirtear, iolraítear an méid loighciúil reatha le líon na soicindí a d'imaigh. Cruinníonn `pg_stat_tenant_usage` gach bunachar infheicthe den iasctas céanna in aon ráiteas amháin; ríomhtar `storage_gb_month` agus `storage_gib_month` in `pg_billing_current` as na soicind-bhearta tar éis an iompair freisin.

## Feidhmeanna córais

Measúnóidh `SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, feidhmeanna ceadanna agus cur síos, agus eile. Fiosraítear tuairiscí spreagthóirí, rialacha agus páirteanna de réir OID trí mhodhanna roghnach `MetaSource`; clúdaíonn cuardach innéacsanna agus srianta an raon infheicthe an tseisiúin (is féidir le riarthóirí iasctach agus sárhúsáideoirí comhchuibhrithe dul thar bhunachair); má tá siad in easnamh, tugtar earráid "níl sé le fáil". Glacann `pg_get_viewdef` le OID radhairc freisin; cuardaíonn `pg_database_size` sa bhunachar infheicthe reatha agus áirítear baithe innéacsanna. Feictear athruithe `set_config` laistigh den seisiún céanna.
