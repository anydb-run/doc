# anydb_sysview

Diréisear siostam fhortaill PostgreSQL 19: comh-cheangal `pg_catalog` is `information_schema` ann an àm-fhìor, gun sgrìobhadh gu diosg, gun dhàil, gun fheitheamh ri co-òrdanachadh.

Tha e a' fuasgladh dhuilgheadas leudachadh tablaidhean siostam ann an suidheachaidhean ioma-tèansaite: chan eil millean de dh'fhaidealan a' toirt gu buil millean de shreathan corporra san diréisear; tha na nithean a chì neach-dèiligidh an-còmhnaidh co-chòrdail ris an diréisear làithreach.

## Sganadh

Tha `VirtualSysTableScan` a' cur sreathan a-mach mar shruth bloca air bloca. Tha cuimhne seasmhach fad an rai-bheirh; bidh cumhaichean `oid = X`, `attrelid = X` no `(relnamespace, relname)` air an mìneachadh mar aon lorg-phuing `SYS_META_OID`, gun an àite-ainm gu lèir a thràigheadh.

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

Tha `RoleScope` aig `SessionAuth` a' dearbhadh raon an fhaicsinneachd chorporra: chan fhaic inbhean aig ìre stòrais-dàta ach an stòras-dàta làithreach, chì rianadair tèansaite an tèansant gu lèir, agus chì sàr-ùghdarras a' bhuidhinn tèansantan eile. Chan eil eadar-sgaoileadh eadar tèansantan an urra ri `WHERE` ann an SQL.

Tha faclairean staitigeach air an toirt gu buil aig ùine compaileachaidh: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` agus eile; chan eil rannsachaidhean a' cur cuimhne-staige a' dol.

## Còmhdach an diréiseir

- Tha na prìomh dhiréisearan a' gabhail a-steach leasachaidhean colbhan PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` a tha a' nochdadh suidse sàbhailteachd-sreath an taiblid, `pg_attribute.attgenerated`, agus `tableoid` is `xmin` falaichte.
- Tha OID nan sreathan, nan cumhaichean, nam prìomh-shuidheachaidhean, nam poileasaidhean agus nan trigger air an toirt gu buil le aon chlàr-gnàthaich aig ìre snapshòt ann an òrdugh seasmhach: sìol FNV-1a le rannsachadh sreathach; thèid OIDan a chaidh a stòradh a chumail an toiseach, agus cha tèil OID sam bith a chleachdadh dhaibh a-rithist.
- Tha `pg_roles`, `pg_user`, `pg_authid` is `pg_db_role_setting` air an comh-cheangal bhon diréisear-inbhe tèansaite: thèid crìochan ceangail, ùine-ghnàthaidh agus comharran cead a ghabhail bho mheata-dàta nan inbhean; thèid crìochan ùine-shùileachaidh stòrais-dàta is inbhe a riochdachadh mar shreathan-suathaidh fa leth; ma dh'fhaillig an t-ùnrà air meata-dàta-inbhe a thoirt seachad, thèid tilleadh gu inbhe fhèin a' chonaltraidh.
- Tha `pg_database.datconnlimit` a' nochdadh crìoch nan ceanglaichean airson stòrais-dàta; thèid `0` (leugh / gun chrìoch) a mhapadh gu `-1`.
- Tha seallaidhean sgrùdaidh a' còmhdach clàr-innse is craobh-nithean pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` agus eile. Tha `rolbypassrls` a' nochdadh fìor chomharra `BYPASSRLS` aig an inbhe; airson sàr-ùghdarras, thèid tilleadh gu fìor.
- `information_schema` gu lèir: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` agus eile.
- Tha `pg_trigger` a' toirt sreathan trigger-fuaimneach a-mach bho chlàran-iuchair; tha `pg_policy`/`pg_policies` a' riochdachadh òrdughan poileasaidh, modh leudach no cuingealach, agus liosta inbhean; thèid `pg_policies.schemaname` a mhìneachadh bho phàtran an taiblid; tha `information_schema.triggers` is `information_schema.sequences` air an comh-cheangal ann an àm-fhìor bhon diréisear-taiblid is sreathan.

## Seallaidhean cìse

Bho `pg_stat_tenant_usage` (9001) gu `pg_billing_current` (9005) tha na seallaidhean fhortaill leughaidh-a-mhàth, gun stòradh airson gach tèansant.

Tha `storage_byte_sec` a' cleachdadh `u128` is gluasad dàilichte: cha sgrìobh stòras-dàta falamh bputhan falamh; nuair a thèid leughadh, nì meud loidsigeach làithreach iomadachadh le na diogan a dh'fhalbh. Tha `pg_stat_tenant_usage` a' cruinneachadh gach stòras-dàta a chì tèansant gu aon sreath; tha `storage_gb_month` is `storage_gib_month` ann an `pg_billing_current` air an àireamhachadh cuideachd stèidhichte air na diogan-segonan às dèidh an gluasaid.

## Gnìomhan siostam

Tha `SysFuncEval` a' meas `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, gnìomhan cead is tuairisgeil is mar sin air adhart. Thèil tuairisgeilean trigger, riaghailtean is pàirteachaidh a lorg tro mhodhan roghnach `MetaSource` a rèir OID; tha lorg clàr-innse is cumha a' còmhdach raon-fhaicsinneachd a' chonaltraidh (faodaidh rianadair tèansaite is sàr-ùghdarras a' bhuidhinn dol thar stòrais-dàta); ma tha e a dhìth, thèil mearachd "cha deach a lorg" a thilleadh. Gabhaidh `pg_get_viewdef` OID seallaidh cuideachd; lorgaidh `pg_database_size` san stòras-dàta a chìthear an-dràhta, a' gabhail a-steach bytes nan clàr-innse. Bidh atharrachaidhean `set_config` ri fhaicinn taobh a-staigh an aon chonaltraidh.
