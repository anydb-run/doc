# anydb_sysview

Sýnd skráarkerfi kerfisins í PostgreSQL 19: `pg_catalog` og `information_schema` eru samsett í rauntíma, án skráningar á disk, án afrita og án biðar eftir samstillingu.

Það leysir vandamálið við þynningu kerfisfylkja í fjölleigustarfsemi: milljón töfla mynda ekki milljón línu í eiginlegu skráarkerfi og hlutirnir sem viðskiptavinur sér samsvara alltaf núverandi skrá.

## Skönnun

`VirtualSysTableScan` skilar línum sem streymi eftir blokkum. Minnisnotkun er föst við upptalningu; skilyrðin `oid = X`, `attrelid = X` eða `(relnamespace, relname)` eru greind sem einn punktsleit í `SYS_META_OID` og fer ekki yfir allan nafnrýmið.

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

`RoleScope` í `SessionAuth` ákvarðar eiginleg sjónarsvið: hlutverk á gagnagrunnsstíga geta aðeins lesið núverandi gagnagrunn, stjórnendur leiguþjóna geta lesið allan leiguþjóninn en ofurstjór klustersins geta farið milli leiguþjóna. Aðskilnaður milli leiguþjóna byggist ekki á SQL-`WHERE`.

Stöðug orðabók er myndað við þýðingartíma: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` o.s.frv.; fyrirspurnir beita ekki úti neinum hlaðminni.

## Yfirlit skráarkerfis

- Kjarnaskráin inniheldur þróun dálka í PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` sem endurspeglar stillingu línuöryggis töflunnar, `pg_attribute.attgenerated`, og falna `tableoid` og `xmin`.
- OID raða, takmarkana, sjálfgefnra vídda, stefna og virkja eru myndaðir úr sömu skrá yfir úthlutanir á stigi skjámynda, í föstu röð: FNV-1a-fræ með línulegri leit. Fyrst eru varðveittar fyrirfram geymdar OID og fleiri hlutir fá aldrei sama númer.
- `pg_roles`, `pg_user`, `pg_authid` og `pg_db_role_setting` eru samsett úr hlutverkaskrá leiguþjóna: hámark tenginga, gildistími og leyfismerki eru tekin úr upplýsingum hlutverksins; tímamörk gagnagrunns og hlutverks eru sýnd sem stillingar; ef upplýsingar um hlutverk eru ekki tiltækar er snúið aftur til hlutverks samsetningarinnar sjálfrar.
- `pg_database.datconnlimit` endurspeglar hámark tenginga gagnagrunns; `0` (erft/engin takmörkun) er vörpuð yfir í `-1`.
- Eftirlitssýnir yfirlita pgAdmin 4-stýriborðs og hlutatrés: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` o.s.frv. `rolbypassrls` endurspeglar raunverulega `BYPASSRLS`-eiginleika hlutverks; ofurstjórnum er skilað `true`.
- Fullt `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` o.s.frv.
- `pg_trigger` myndar innri virkjalínu úr ytri lyklum; `pg_policy`/`pg_policies` sýna skipan stefnu, lausa eða takmarkaða stillingu og lista yfir hlutverk; `pg_policies.schemaname` er greind út frá skema sem töflan tilheyrir; `information_schema.triggers` og `information_schema.sequences` eru samsett í rauntíma úr skráarkerfi talna og raða.

## Reikningaviðmið

`pg_stat_tenant_usage` (9001) til `pg_billing_current` (9005) eru aðeins-lestrar sýndarviðmið sem taka engin geymslupláss fyrir hvern leiguþjón.

`storage_byte_sec` notar `u128` og seinkaða skráningu: tómir gagnagrunnar skrifa ekki í tómum körfum; við lestur er núverandi rökfræðileg stærð margfalduð með liðnum sekúndum. `pg_stat_tenant_usage` sameinar alla sýnilega gagnagrunna sama leiguþjóns í eina línu; `storage_gb_month` og `storage_gib_month` í `pg_billing_current` eru einnig reiknuð út frá skráðum bíta-sekúndum.

## Kerfisföll

`SysFuncEval` metur `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, fell fyrir leyfi og lýsingar o.s.frv. Lýsingar á virkjum, reglum og skiptingum eru fengnar með valfrjálsum aðferðum `MetaSource` eftir OID; leitir á vísum og takmörkunum ná yfir sjónarsvið samsetningarinnar (stjórnendur leiguþjóna og ofurstjór klustersins geta farið milli gagnagrunna); ef ekkert finnst er skilað villu „ekki fundið“. `pg_get_viewdef` tekur einnig við OID sýnar; `pg_database_size` leitar í sýnilega gagnagrunninum og tekur vísuminni með í útreikninginn. Breytingar frá `set_config` eru sýnilegar innan sömu samsetningar.
