# anydb_sysview

Diréisear siostam fhortaill PostgreSQL 19: comh-cheangal `pg_catalog` is `information_schema` ann an àm-fhìor, gun sgrìobhadh gu diosg, gun dhàil, gun fheitheamh ri co-òrdanachadh.

Tha e a' fuasgladh duilgheadas leudachadh mìrean siostam ann an suidheachaidhean ioma-eagrachaidh: cha dèan millean mìrean millean loidhne ann an catagair fhisiceach, agus bidh na nithean a

## Sganadh

Tha `VirtualSysTableScan` a' cur sreathan a-mach mar shruth bloca air bloca. Tha cuimhne seasmhach fad an rai-bheirh; bidh cumhaichean `oid = X`, `attrelid = X` no `(relnamespace, relname)` air an mìneachadh mar aon lorg-phuing `SYS_META_OID`, gun an àite-ainm gu lèir a thràigheadh.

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

Dearbhaicheas raon fhaicsinneachd corporra le `RoleScope` aig `SessionAuth`: chan fhaic dreuchdan aig ìre stòrais-dàta ach an stòras-dàta làithreach, leughaidh rianadair eagrachaidh an eagrachadh gu lèir, agus leughaidh cleachdaiche sàr-ùghdarras clustair thar eagrachaidhean. Chan eil sgaradh eadar-eagrachaidh an urra ri `WHERE` ann an SQL.

Tha faclairean staitigeach air an toirt gu buil aig ùine compaileachaidh: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` agus eile; chan eil rannsachaidhean a' cur cuimhne-staige a' dol.

## Còmhdach an diréiseir

- Tha na prìomh dhiréisearan a' gabhail a-steach leasachaidhean colbhan PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` a tha a' nochdadh suidse sàbhailteachd-sreath an taiblid, `pg_attribute.attgenerated`, agus `tableoid` is `xmin` falaichte.
- Tha OID nan sreathan, nan cumhaichean, nam prìomh-shuidheachaidhean, nam poileasaidhean agus nan trigger air an toirt gu buil le aon chlàr-gnàthaich aig ìre snapshòt ann an òrdugh seasmhach: sìol FNV-1a le rannsachadh sreathach; thèid OIDan a chaidh a stòradh a chumail an toiseach, agus cha tèil OID sam bith a chleachdadh dhaibh a-rithist.
- Thèid `pg_roles`, `pg_user`, `pg_authid` agus `pg_db_role_setting` a chur ri chèile bho chatalog dreuchdan an eagrachaidh: ghabhaidh crìoch ceangail, ùine-ghineamhainn agus comharran ceadan bho mheata-dàta na dreuchd, agus thèid crìochan ùine-earrann an stòrais-dàta agus na dreuchd a phròiseactadh gu loidhnichean suidheachaidh fa leth; mura h-eil meata-dàta dreuchd air a sholair leis an tùs, thillear gu dreuchd fhèin a' chonaltraidh.
- Tha `pg_database.datconnlimit` a' nochdadh crìoch nan ceanglaichean airson stòrais-dàta; thèid `0` (leugh / gun chrìoch) a mhapadh gu `-1`.
- Tha seallaidhean sgrùdaidh a' còmhdach clàr-innse is craobh-nithean pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` agus eile. Tha `rolbypassrls` a' nochdadh fìor chomharra `BYPASSRLS` aig an inbhe; airson sàr-ùghdarras, thèid tilleadh gu fìor.
- `information_schema` gu lèir: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` agus eile.
- Tha `pg_trigger` a' toirt sreathan trigger-fuaimneach a-mach bho chlàran-iuchair; tha `pg_policy`/`pg_policies` a' riochdachadh òrdughan poileasaidh, modh leudach no cuingealach, agus liosta inbhean; thèid `pg_policies.schemaname` a mhìneachadh bho phàtran an taiblid; tha `information_schema.triggers` is `information_schema.sequences` air an comh-cheangal ann an àm-fhìor bhon diréisear-taiblid is sreathan.

## Seallaidhean cìse

Seallaidhean bhràiste leughadh-a-mhàin is iad `pg_stat_org_usage` (9001) gu `pg_billing_current` (9005), le stòradh niallach aig gach eagrachadh.

Cleachdaidh `storage_byte_sec` `u128` agus iomlaid dàilichte: cha sgrìobh stòras-dàta falamh bhoiteagan falamh, agus nuair a leughar, iomadaichidh e an meud loidsigeach làithreach le na diogan a chaidh seachad. Cruinnichidh `pg_stat_org_usage` na stòrasan-dàta ri fhaicinn uile san aon eagrachadh gu aon loidhne; thèid `storage_gb_month` agus `storage_gib_month` ann an `pg_billing_current` a chomharrachadh cuideachd stèidhichte air na diogan-segonan às dèidh an iomlaid.

## Gnìomhan siostam

`SysFuncEval` a' luachadh `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, functionan deiseil is tuairisgeul, msaa. Thèid trugairan, riaghaltan is tuairisgeul eadar-roinne a lorg tro dhòighean roghainneil aig `MetaSource` a rèir OID; lorg innleatan is crìochen a' còmhdh sgaoileadh faicteach an t-seisein (faodaidh riaghailtearan eagràraidhean is super-users a' chlùis obair eadar stòran), a' tilleadh mearachd nach deach fhaighinn nuair nach eil ann. Gabhaidh `pg_get_viewdef` OID tuairisgeul cuideachd; lorgaidh `pg_database_size` san stòr faicteach làithreach, a' gabhail a-steach baidhseanan innleatan. Chì atharraichean `set_config` san aon sheisean.
