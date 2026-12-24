# anydb

Tha `anydb` na crate einnsean ionnsaichte do anydb: tha e a' cur ri chèile "aon chòrr Innra/CDC/GC + N còrr-obrach SQL" taobh a-staigh a' phròiseis, ag iarraidh an catalag, an neach-eacaireachd is neach-cleachdaidh TiKV gu dìreach, a' dol thar còdadh/dhì-chòdadh PostgreSQL Wire.

Tha e a' dèiligeadh ri dà roinn duilgheadasan:

- Feumaidh apliadair no deuchainn einnsean SQL ioma-iteachan fìor a ruith san aon phròiseas, gun chosgais lìonraidh no phrotocòil;
- Feumaidh an càisg `anydbd` bunait ruith riaghailteach a ghabhas a chleachdadh a-rithist: taghadh còrr, ceangal, sgaoileadh neoniachaidh eadar-còrran, cruinneachadh cunntais is stad gràsmhóireachd — uile air an cruinneachadh an seo.

## Tòimcheart luath

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Cuir 1 còrr Innra ris, 3 còrr san iomlan
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

Chan eil ach aon shuidhe-chàis innse aig gach snàith do `AnyDbInstance`. Thilleadh `Error::DuplicateInstance` ma thèid a chruthachadh dhùbailte; chan fhaodar a chruthachadh a-rithist ach às dèidh an t-innse thùsail a leigeil ma sgaoil.

## Seòrsaichean Cridhe

- `AnyDbInstance`: a' cumail aon chòrr Innra is `worker_core_cnt` còrr-obrach; urras air taghadh còrr, sgaoileadh neoniachaidh CDC òrdachail, cunntas is cuide riaghlaidh.
- `SessionHandle`: làimhseachan SQL ionnsaichte `!Send` ceangailte ris an Reactor làithreach. Thèid aonadan a chur an gnìomh tro `anydb_parser -> anydb_plan -> anydb_exec`; dh'èirichear clàran bho `anydb_sysview`, agus bidh `EXPLAIN` air a thaghadh le `anydb_gen`. Taic ri JOIN ioma-chlàr, `WHERE`, cruinneachadh, gnìomhan uinneig, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaichean soilleir is paramadairean protocòil leudaichte.
- `PgOrgAuth`: mìneachadh logaidh is cur an abhaist cheangail stèidhte air `OrgPlane`, a' stiùirichean a rèir TLS SNI, paramadair `org`, `user@org`, iteachan àbhaisteach sa cheum, agus a' cur an gnìomh cuingeachaidhean ceangail aig ìre iteachan/basa-dàta/rola tro `SYS_CONN_LEASE`.
- `EmbedSqlSession`: a' cur an gnìomh `SqlSessionSpi`, a leigeas le `pg/server` dràibheadh ceangal PG Wire gu dìreach.
- `EmbedReplBackend`: a' cur an gnìomh `ReplBackend` ann an `pg/repl`; bidh suidheachadan is loidhnichean uisge sgrùdaidhean a' cleachdadh transaich Percolator sgìthichte airson CAS (coimeas is stèidheachd) atamach, is sruth atharrachaidh a' tighinn bho CDC an aon àirne-sgìosain.
- `UsageFlushMsg`: slise cunntais `Copy` air a cur bho chòrr-obrach gu còrr Innra tro `hio::chan`.

## Sguirtean feartan

Bidh an fheart `pg` a' cur an gnìomh ceann eacaireachd SQL slàn, Tier-2, lorg teacsa slàn is feart roinneachd, agus a' toirt a-steach eisimeileachdan `sql/*`, `anydb_fts` is `anydb_partition`; fhad 's nach eil `mariadb`, `oracle` is `valkey` ach a' clàraich an `EngineModuleSpi` aca fhèin an-dràista, gun stac SQL a thèid a thogail.

Nuair nach fheum thu ach einnsean neo-PostgreSQL, cleachd `--no-default-features --features valkey` (no `mariadb`, `oracle`): bidh an t-ìre ionnsaichte a' foillseachadh dìreach rèiteachadh, tuairisgeul mòidul, tomhasan ruith is slise cunntais, agus chan tèid seòrsan SQL mar `AnyDbInstance` is `EmbedSqlSession` a chur an còd.

## Rèiteachadh

Tha `AnyDbConfig` a' cuairteachadh àrainn-sgìosain, taghadh còrr, cuimhne-obrach, smachd TiKV 9, comprangadh gRPC, stòras AutoID, TLS, sguabadh cunntais is placeholder stòr fhuar. Nuair a tha `pd_endpoint_li` falamh, cleachdar cruinn-mhìneachd dealanach sa phròiseas; nuair nach eil, ceangal ris a' PD, mìneachadh no cruthachadh an àirne-sgìosain, lorg nodan stòrachd is astar neach-cleachdaidh TiKV fìor.

Cleachdar `tls_mode_explicit` airson a chlàradh an do mhodal a chuir an gnìomh gu soilleir no nach do: nuair a tha dearbhadh ri fhaighinn, chan eil ach am modal a mhìneachadh air a phròg gu `allow`, fhad 's a bha `disabled` a chuir gu soilleir mar as aithghearr. Cleachdar `auto_create_keyspace` airson smachd a chumail a bheir e cruthachadh fèin-ghnìomhach nuair a tha àrainn-sgìosain a dhìth.

Cuingeachaidhean eucail:

- Tha `default_org_timeout` na theimplid a-mhàin nuair a chruthaichear tro `CREATE ORG`; 's e "gun chrìoch" a tha `0` àbhaisteach a' ciallachadh. Chan eil crìoch ghnàthanach ùine-sùir aig an ìre shiostam nuair a bhios e a' ruith.
- Bithear a' cùramachadh ùine-sùir seòin le an luach as lugha nach eil nialas aig gach ìre (eileagais, bas-àrainneachd, rola, seòin); chan urrainn `SET ... = 0` no luach ro mhòr crìoch àbhaisteach aig ìre nas àirde a bhriseadh.
- Luachan àbhaisteach `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Tha `cold_store` `None` àbhaisteach.

## Semantachd Gníomhachaidh Abairtean

- Faodaidh `SimpleQuery` iomadh aonad a ghabhail: bidh `execute_simple` a' cur an gnìomh nan aonadan aon ri aon a rèir nan crìochan a bheir am mìniche, a' tilleadh toradh gach aonaid, agus a' sgaoth aig a' chiad theip. Bidh teip taobh a-staigh transaich soilleir a' tilleadh an transaich làithreach agus a' togail gu staid `Failed`. Bidh `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` a' cumail domhainn phuing-sàbhail taobh a-staigh na transaich làithreach; ma chleachdar iad taobh a-muigh transaich, tilleadh `25P01`. Bidh `BEGIN ISOLATION LEVEL ...` a' fosgladh transaich aig an ìre fa leth a thathar a' iarraidh; caolachadh sgrìobhaidh ann an transaich seirialach air a dhiùltadh aig an àm a bheir e seachad tro dhearbhadh briathrach, a' tilleadh `40001`.
- Bithear a' stuthachadh is a' cùramachadh gach roinn nuair a nì Portal an aon `Execute` chiad; tha gach `Execute` nas fhaide a' gair a-mach toradh a rèir diof a-mhàin, gun DML a chur a-rèir a-rithist. Thèid ùine-sùir a sgrùdadh ro cheangal.
- Bidh CTE a' modhadh dàta a' cur an gnìomh `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` an toiseach, a' stuthachadh nan roinn a thillear mar dàimh `VALUES`, agus an uair sin a' cur an gnìomh na prìomh aonaid; chan eil CTE modhaidh gun `RETURNING` air a sheirbhealachd. Fo thransaich fhillte, thèid an aonad gu lèir a chur air fàid anns an aon transaich.
- Tha cuarsaich SQL air an stuthachadh tro `DECLARE ... CURSOR FOR` taobh a-staigh transachd. Tha `FETCH`/`MOVE` a' cur taic ris `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` agus `BACKWARD`. Bidh `CLOSE` a' dùnadh cuarsach singilte no gach cuarsach. Thèid cuarsaichean nach eil air an cumail a dhùnadh nuair a thèid cur air dòigh no tilgeadh air ais. Bidh `WITH HOLD` a' tilleadh `0A000`.
- Tha comharr-ama na h-àbairt (leithid `now()` agus `current_timestamp`) seasmhach eadar gach loidhne agus gach foirmle anns an aon àbairt.
- Tha DML gun `RETURNING` fhathast a' gineadh `INSERT 0 N`, `UPDATE N` agus `DELETE N` stèidhichte air an àireamh de loidhnichean a chaidh buaidheachadh gu dearbhach.
- Tha `ON CONFLICT DO UPDATE` a' còmhdach colannan sa chlaos `SET` le luachan na loidhne a bha a' cunnrtachadh a-mhàin. Faodaidh colannan `EXCLUDED` is an clàr-targaid a bhith a' gabhail pàirt ann an àireamhachd fhoirmlean. Nuair a bhios `anydb.on_conflict_defer_autoid` air a chur an gnìomh, thathar a' lorg cunnrtean euslainteach prìomh-chiùb is euslainteach aon-ùire an toiseach, an uair sin a' sònrachadh AirtoID. Ma theid an sgrìobhadh, thèil AirtoID as ùire air ais. Bidh an dàrna buaidh air an aon spèir-cunnairt san aon àbairt a' tilleadh `21000`. Bidh `DO UPDATE`, `DO SELECT` agus `MERGE` gach fear a' toirt le iad faighlilean mearachdan PostgreSQL tùsail.

## Comasan dàrna ìre

Bidh `SessionHandle` a' pròiseasadh seata de àbairtean leudachaidh ron phlanneadair:

- Tha `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` agus `SELECT func()` gun argamaidean air an co-thaobhadh is air an cur an gnìomh le `anydb_plpgsql`. Bidh an òst làithreach a' cur an gnìomh sreabhadh smachd, sònrachadh, `RAISE` is foirmlean a-mhàin. Bidh SQL a tha air a shuidheachadh san earrainn foincsein a' tilleadh `0A000`.
- Tha `CREATE TRIGGER`/`DROP TRIGGER` a' clàradh tuairgseachan airson `anydb_trigger`. Ro dheireadh is às dèidh `INSERT`/`UPDATE`/`DELETE`, bidh trigger `BEFORE`/`AFTER` aig ìre na h-àbairt a' bualadh aon uair gach tachairt. Tha am pròtacal sgiobalta is am pròtacal leudachaidh a' roinn an aon slighe trigger. Feumaidh trigger loidhne is trigger clàr-eadar-theachdach taic bhon phìoba loidhnichean aig an ghnìomhaiche fhathast.
- Cruthaichidh `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` mhacar `anydb_partition`. Thilleas `partition_for(table, key)` a' phàirteachadh corporra a tha a' freagairt.
- Tha `anydb_fts` a' cur luach air `to_tsvector(...) @@ to_tsquery(...)` gu dìreach. Tha argamaidean air an sgaradh le comha aig a' mhòr-ìre, chan eil comhannan taobh a-staich teacsa air an sgaradh. Thèid `LISTEN`/`UNLISTEN`/`NOTIFY` a sgaoileadh tro làrach-luchd-clos an t-seisein aig an innlein. Gheibh `take_notification_li()` is lìbhrigidh e fiosan. Chan eil `NOTIFY` a' lìbhrigeadh ach nuair a thèid transachd a chur air dòigh. Thèid nitichean ann an càip a leaghadh nuair a thilleas air ais no nuair a thilleas àbairt. Bidh `rls_visible(table, cmd, ...)` a' cleachdadh `RlsPolicy`/`RlsPlan` gach loidhne a bhith faicsinneach no nach eil a dhearbhadh.

## Tòpach is Dùnadh

Tha `new()` a' taghadh còran tro `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Nuair nach eil `pin_cpu_li` folamh, thathar a' cleachdadh `Placement::PinList`. Ma chuireas co-chruinneachd chuingealaichte an aghaidh ceangal CPU, gheibhear na còran taghte sa bhàrr agus sgrìobhear log rabhaidh soilleir.

Bidh `run_topology()` a' toirt air `hio::run_each` na `N + 1` snàithlean ceangailte fìor a thòiseachadh. Taobh a-staigh gach snàithlean, thathar a' gairm `pin_verify`. Bidh an còra Infra a' cruinneachadh `CoreState` bho gach còra-obrach, a' toirt puingean-gabhail `ChangeWatcher` don còra-obrach freagarrach, a' crìochnachadh gheàrr-chunntais, agus a' gluasad puing-tuigse GC air a' chàrta fìor. Bidh gach còra-obrach a' togail a innlìn fhèin agus a' ruith a' chearcall-obrach a sheallas an neach-gairm.

Tha an còra Infra a' gabhail os a chionn pìoba CDC làrach-ord, co-rèiteachadh GC is geàrr-chunntas cunntais gu sònraichte. Chan eil staid gnìomhach a ghabhas a sgrìobhadh air a roinn eadar còraichean-obrach. Bidh `CdcPipeline` a' pròiseigeadh atharrachaidhean air an cur air dòigh na buill-`InvalidationKey` ciùin. Bidh `ChangeWatcher` a' sgaoileadh bùilean gu làraich, eagrachadh, AirtoID is pròisealaichean neamh-chumail pàirteachaidh gach còra-obrach a rèir òrdugh an cur air dòigh. Nuair a bhios cearcall-chuairt còra-obrach làn, thèid ùrachaidhean a chur an sàs mar aon chiallach neamh-chumail iomlan, agus gheibhear air a lìbhrigeadh às deidh ath-thaghte, gun a bhith air a chall gu ciùin. Bidh co-dhèantaighear aon-shnàithlean aonadach is `run_topology` a' roinn na h-aon phuinge `ChangeWatcher`.

Is e comharra atomach aig ìre a' phròiseis a th' ann an slot singilte. Nuair a thèir dàrna eisemplid a chruthachadh anns an aon phròiseis, tillear `Error::DuplicateInstance`. Nuair a thèid an toiseach eisemplid a sgaoileadh, thèid a' chomharra sin a sgaoileadh cuideachd. Bidh `shutdown()` a' cur stad air tasan a ghabhail a-steach agus a' sgaoileadh a' chomharrain sin, gun aon làmh-faire a dh'fhaodas fàgail.
