# anydb

Tha `anydb` na chrate einnsean amalaichte airson anydb: tha e a' co-aonadh "aon chridhe Infra/CDC/GC + N cridhe obrachair SQL" taobh a-staigh aon phròiseis, a' gairm a' chatalog, an eiteagair agus neach-dèiligidh TiKV gu dìreach, a' seachnadh còdachadh/ì-chodachadh PostgreSQL Wire.

Tha e a' dèiligeadh ri dà roinn duilgheadasan:

- Feumaidh aplacaidean no deuchainnean einnsean SQL ioma-organach fìor a ruith san aon phròiseas gun chosgais lìonraidh no pròtacail;
- Feumaidh an daemon `anydbd` bonn-ruith ath-chleachdte: tha taghadh chridhean, ceangal, craoladh mì-dhligheachaidh eadar chridhean, cruinneachadh còmhdaireachd, agus dùnadh grinn uile air an meadhanaichte an seo.

## Tòiseachadh Luath

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // a' cur 1 chridhe Infra ris, 3 chridhean san iomlan
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

Tha sliotan aonair suidhichte aig `AnyDbInstance` gach snàithleach. Ma thèil cruthachadh dùbla a dhèanamh, thillidh e `Error::DuplicateInstance`; faodar an suidheachadh ath chruthachadh às dèidh don chiad fhear a bhith air a leigeil às.

## Seòrsaichean Cridhe

- `AnyDbInstance`: tha e na shealbhadair air a' chridhe Infra agus air `worker_core_cnt` cridhe obrachair; tha e os cionn taghadh chridhean, craoladh mì-dhligheachaidh CDC òrdaichte, còmhdaireachd agus sreathan-smachd.
- `SessionHandle`: làimhseachair SQL amalaichte `!Send` ceangailte ris an ath-bhualadair làithreach. Thathar a' cur buntainnean an gnìomh tro `anydb_parser -> anydb_plan -> anydb_exec`; thathar a' dèanamh tablaidean fìor-ghhluaiseach le `anydb_sysview` agus thathar a' cruthachadh `EXPLAIN` le `anydb_gen`. Tha e a' toirt taic do JOIN ioma-thabaid, `WHERE`, cruinneachadh, gnìomhan uinneig, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, iomairtean soilleir agus paramadairean pròtacail leudaichte.
- `PgOrgAuth`: fuasgladh logaidh-inntrigidh agus gabhail ceanglaichean stèidhichte air `OrgPlane`, a' ruatharadh ann an òrdugh TLS SNI, paramadair `org`, `user@org`, agus an org àbhaisteach, agus a' cur cuingealaidhean ceanglaichean an gnìomh aig ìrean org/databais/rola tro `SYS_CONN_LEASE`.
- `EmbedSqlSession`: a' cur `SqlSessionSpi` an gnìomh, a' leigeil le `pg/server` a stiùireadh gu dìreach tro cheanglaichean PG Wire.
- `EmbedReplBackend`: a' cur `ReplBackend` bho `pg/repl` an gnìomh; bidh sliotan agus uachdar-lìn snapshoth a' cleachdadh iomairtean Percolator dòchasach airson coimeas-is-cur an àite atamach, leis an sruth atharrachaidh a' tighinn bho CDC an aon spàs-euchaillean.
- `UsageFlushMsg`: sliseag còmhdaireachd `Copy` a chaidh a chur bho chridhean obrachair chun a' chridhe Infra tro `hio::chan`.

## Geataichean Feartan

Tha am feart `pg` a' comasachadh a' ghnàth shlabhraidh ghnìomhachaidh SQL lán, Ìre-2, rannsachadh làn-teacsa, agus comasan roinneadh, a' tarraing a-steach eisimeileachdan leithid `sql/*`, `anydb_fts`, agus `anydb_partition`; an-dràtha, chan eil `mariadb`, `oracle`, agus `valkey` ach a' clàradh nan dearbhbheachdan `EngineModuleSpi` aca fa leth gun a bhith a' tarrainn a-steach stac SQL.

Nuair nach eil feum air ach einnsean nach eil PostgreSQL, cleachd `--no-default-features --features valkey` (no `mariadb`, `oracle`): an uair sin, cha nochd an t-ìre in-ghabhaidh ach rèiteachadh, dearbhbheachdan moduil, tomhasan ruith-ùine, agus sliseagan cìse, fhad 's a thathar a' cur seachad seòrsaichean SQL leithid `AnyDbInstance` agus `EmbedSqlSession` bhon cho-dhèanamh.

## Rèiteachadh

Tha `AnyDbConfig` a' cuairteachadh spàs-iuchair, taghadh chridhean, `work_mem`, co-chofhurtachadh TiKV 9, brùthadh gRPC, tasgadan AutoID, TLS, fhlùsadh cìsean, agus àiteachan-glèidh ìre fhuar. Nuair a tha `pd_endpoint_li` falamh, thathar a' cleachdadh cruinne-chleachd in-phròiseas cinnteach; nuair nach eil e falamh, ceanglaicheas e ri PD, fuasglaicheas no cruthaicheas e an spàs-iuchair, lorgaicheas e stòran, agus stèidhicheas e teachdaiche TiKV fìor.

Tha `tls_mode_explicit` a' clàradh an deach am modh a shònrachadh gu soilleir leis an neach-obrach: chan eil ach modh air a bheith air a thuigsinn air a thogail gu `allow` nuair a tha teisteanasan rim faighinn, agus fuiricheas `disabled` soilleir gun atharrachadh. Smachdaicheas `auto_create_keyspace` an tèid an spàs-iuchair a chruthachadh nuair a tha e a dhìth.

Cuingealachaidhean iuchair:

- Chan eil `default_org_timeout` ach teimplid aig àm cruthachaidh airson `CREATE ORG`; tha an luach bunaiteach `0` a' ciallachadh gun chrìoch. Chan eil crìoch shàbhaidheach uachdarach air ùine-dhùnadh aig àm ruith.
- Tha ùine-dhùnadh an t-suidse air a dhearbhadh le bhith a' gabhail a' chaichit as lugha nach eil neoni thar ìrean an eagraich, an stòr-dàta, a' bhuidhinn, agus an t-suidse; chan urrainn do `SET ... = 0` no luach ro mhòr cur an aghaidh chrìoch neo-nuaineil air ìre nas àirde.
- Luchdan bunaiteach `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Tha `cold_store` gu bunaiteach air `None`.

## Semantachd Gníomhachaidh Abairtean

- 'S urrainn do `SimpleQuery` iomadh staitse a chumail: nì `execute_simple` iad aon nuair gach tè aig na crìochan a shuidhich am parser, a' tilleadh toradh gach staitse, 's a' stad aig a' chiad dhìth-easbhaidh. Dìth-easbhaidh taobh a-staigh transachain soilleir a' dol air ais an transachain làithil 's a' dol a-steach don staid `Failed`. Bidh `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` a' cumail doimhneachd savepoint taobh a-staigh na transachain làithil; a' cleachdadh dhiubh a-mach air transachain a' tilleadh `25P01`. Bidh `BEGIN ISOLATION LEVEL ...` a' tòiseachadh transachain aig ìre eadar-ghnàthachaidh a thathar ag iarraidh; thèid write-skew ann an transachain sèirieleachable a dhìùrachadh aig ùine cùmhaigheadh le dearbhadh predicate 's a' tilleadh `40001`.
- Bidh Portal a tha a' feitheamh a' dèanamh stuthaicheach 's a' cur ann an cache na h-uile rèidh aig a' chiad `Execute`; chan eil gairmean `Execute` a leanas ach a' gearradh le offset 's chan eil iad a' cluich DML a-rithist. Thèid ùinean-mach a dhearbhadh ro bhind.
- Thèid CTEs a tha a' dèanamh atharrachaidh air dàta a chur an gnìomh an toiseach `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, a' dèanamh stuthaicheach nan rèidhean a chaidh a thilleadh gu dàimh `VALUES`, agus an uair sin a' cur an gnìomh na prìomh staitse; chan eil CTEs atharrachaidh gun `RETURNING` air an taicheadh. Ann an trasachain fho-shàbhailte, thèid an staitse gu lèir a chumhachdachadh taobh a-staigh an aon transachain.
- Thèid cursaichean SQL a dhèanamh stuthaicheach taobh a-staigh transachain tro `DECLARE ... CURSOR FOR`. Bidh `FETCH`/`MOVE` a' taicheadh `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, agus `BACKWARD`. Bidh `CLOSE` a' dùnadh aon cursor no gach cursor. Thèid cursaichean gun `WITH HOLD` a dhùnadh air cùmhaigheadh no air dol air ais. Bidh `WITH HOLD` a' tilleadh `0A000`.
- Tha stuth-tìmean staitse mar `now()` agus `current_timestamp` a' fuireach co-chòrdail thar nan h-uile rèidh agus abairt taobh a-staigh an aon staitse.
- Bidh DML gun `RETURNING` fhathast a' gineadh `INSERT 0 N`, `UPDATE N`, agus `DELETE N` stèidhichte air an àireamh fhìor de rèidhean a chaidh buaidh a chur orra.
- Bidh `ON CONFLICT DO UPDATE` a' còmhdach nan colbh `SET` bho an rèidh chòmhnaidhteach a-mhàin. Faodaidh colbhan `EXCLUDED` agus colbhan an clàra-dhùil a ghabhail pàirt ann an abairtean. Nuair a tha `anydb.on_conflict_defer_autoid` air a chur air, thèid còmhnaidhean eileamaid prìomh-chueil agus eileamaid uniq a lorg an toiseach mus tèid AutoID a sònrachadh. Bidh dìth-easbhaidh sgrìobhaidh a' dol air ais an toghail AutoID mu dheireadh. Bidh buileag an dàrna uair air an aon mheadhan còmhnaidh taobh a-staigh an aon àrdaigh a' tilleadh `21000`. Bidh `DO UPDATE`, `DO SELECT`, agus `MERGE` gach aca a' giùlain an teachdaiche mearachd PostgreSQL-fhoghla aca fhèin.

## Comas ìre-2

Bidh `SessionHandle` a' pròiseasachadh seata de staitsean leudachaidh ro phlanaiche:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, agus `SELECT func()` gun pharamadairean air an coileanadh agus an ruith le `anydb_plpgsql`. Chan eil an t-ocstair làithreach a' ruith ach sruth-smachd, sònrachaidhean, `RAISE`, agus abairtean. Thugaidh SQL a tha am broinn bodhaig gnìomh `0A000` air ais.
- Clàraicheas `CREATE TRIGGER`/`DROP TRIGGER` tuairisgeuladairean airson `anydb_trigger`. Ron `INSERT`/`UPDATE`/`DELETE` agus às dèidh, losgaidh triggirean `BEFORE`/`AFTER` aig ìre a' bheachd aon uair airson gach tachartas. Tha pròtacalan ceistean sìmplidh agus leudaichte a' co-roinn an aon shlighe triggir. Feumaidh triggirean aig ìre sreath agus triggirean clàr-gluaisidh fhathast pìobaire sreath an neach-ruith.
- Cruthaicheas `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` pasgan `anydb_partition`. Thugaidh `partition_for(table, key)` air ais am pàirt fhiosaigeach a fhreagras.
- Measaidh `anydb_fts` `to_tsvector(...) @@ to_tsquery(...)` gu dìreach. Roinnear na paramadairean aig na comaichean aig an ìre as àirde. Cha tèid comaichean taobh a-staigh sreathan a roinn. Thèid `LISTEN`/`UNLISTEN`/`NOTIFY` a chur tron chlàr èisteachd seisein an einnsein. Thugaidh `take_notification_li()` fiosan air ais agus lìbhrigidh iad. Cha tèid `NOTIFY` a lìbhrigeadh ach aig co-dhùnadh iomlaid. Thèid nithean fosgailte a chaitheamh air ais-ghlacadh no mura soirbhich am beachd. Bidh `rls_visible(table, cmd, ...)` a' dearbhadh nochdadh sreathan le `RlsPolicy`/`RlsPlan`.

## Top-eòlas agus dùnadh

Taghaidh `new()` niùclas tro `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Ma tha `pin_cpu_li` neo-fhalamh, thèid `Placement::PinList` a chleachdadh. Ma thèid ceangal CPU a dhiùltadh ann am bogsa cuibhrichte, cumaidh e an niùclas a chaidh a thaghadh agus clàraichidh e aon rabhadh soilleir.

Cleachdaidh `run_topology()` `hio::run_each` gus na fìor shnàithleanan `N + 1` ceangailte a thòiseachadh. Gairmidh gach snàithlean `pin_verify` gu h-ìosal. Cruinnichidh niùclas Infra `CoreState` bho gach niùclas obrachaidh, lìbhrigidh e na deireadh-fairean gabhail a chaidh a sgaradh bho `ChangeWatcher` chun na niùclasan obrachaidh iomchaidh, crìochnaichidh e na sliseagan cunntais, agus adhartachaidh e puingean sàbhailte GC air a' chruinneachadh fhìor. Togaidh gach niùclas obrachaidh an einnsein fhèin agus ruithidh e lùb-obrach a chaidh a thoileachadh le an neach-gairm.

Tha prìomh-chridhe Infra a' cumail seilbh eòlaiche air pìobairidh CDC a' chatalog òrdaichte, co-òrdanachadh GC, agus crìochnachadh cìsean. Chan eil cridheachan obrach a' co-roinn staid ghnìomhachais sgrìobhaidh. Bidh `CdcPipeline` a' cur atharrachaidhean comharrichte gu clàran beaga `InvalidationKey`. Bidh `ChangeWatcher` gan lìbhrigeadh ann an òrdugh nan comharrachaidhean gu làimhsealaichean mì-dhligheachaidh catalog, eagrachaidh, AutoID agus roinneadh gach cridhe obrach. Nuair a bhios sloc-cuairteachaidh cridhe obrach làn, thèid ùrachaidhean a chur còmhla gu aon mhì-dhligheachadh iomlan agus an lìbhrigeadh às dèidh ath-bheothachaidh, gun chall sàmhach. Tha an t-assemblach aon-snàithleach amalaichte agus `run_topology` a' co-roinn na h-aon chrìochan `ChangeWatcher`.

Tha an t-sloc aon-èifeachd na chomharra atamach aig ìre phròiseis. Ma thèid dàrna eisimplear a chruthachadh san aon phròiseas, thèil `Error::DuplicateInstance` a thilleadh. Thèid an comharra a leigeil às às dèidh don chiad eisimplear a bhith air a leigeil seachad. Bidh `shutdown()` a' stad gabhail ri obair agus a' leigeil às an comharra. Cha tèid làimhseachaidhean fuigheall sam bith a chruthachadh.
