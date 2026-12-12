# anydb

Is `anydb` an crate einnsean embedded airson anydb: a' togail «aon chridhe Infra/CDC/GC + N cridhe-obrach SQL» taobh a-staigh a' phròiseis, a' gairm an catalog, an t-eadar-ghluasadair agus neach-dèiligidh TiKV gu dìreach, a' seachnadh sgrìobh is dealachadh PostgreSQL Wire.

Tha e a' fuasgladh dà sheòrsa duilgheadais:

- Feumaidh aplacaidean no deuchainean einnsean SQL ioma-chleachdaiche fìor a ruith taobh a-staigh an aon phròiseis, gun chosgais lìonraidh no pròtacail a chur ris;
- Feumaidh am pròiseas-faire `anydbd` bonn-ruith ath-chleachdte: tha taghadh cridhe, ceangal, craoladh fàilligeadh eadar-chridhe, cruinneachadh cunntais is dùnadh grinn uile air an cruinneachadh an seo.

## Tòiseachadh luath

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // cuir cridhe Infra eile ris, 3 cridhe gu lèir
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

Chan eil ach aon shlot eisimpleir aig `AnyDbInstance` san t-snàithlean làithreach. Ma thèid a chruthachadh a-rithist, thèid `Error::DuplicateInstance` a thoirt air ais; faodar a chruthachadh a-rithist às deidh don chiad eisimpleir a bhith air a mhìneachadh.

## Prìomh sheòrsaichean

- `AnyDbInstance`: tha cridhe Infra is `worker_core_cnt` cridhe-obrach aige; tha e os cionn taghadh cridhe, craoladh fàilligeadh CDC ann an òrdugh, cunntas is sreath smachd.
- `SessionHandle`: làimhseachair SQL embedded `!Send`, ceangailte ris an reactor làithreach. Thèid abairtean a chur an gnìomh tro `anydb_parser -> anydb_plan -> anydb_exec`; thèid tablaidean fìor-inntinneil a chur ri chèile le `anydb_sysview`, agus thèid `EXPLAIN` a thaisbeanadh le `anydb_gen`; tha e a' toirt taic do JOIN ioma-thaballaich, `WHERE`, co-aonachadh, gnìomhan-uinneig, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, cùisean soilleir is paramadairean pròtacail leudachaidh.
- `PgTenantAuth`: mìneachadh loga-inntrigidh is gabhail-a-steach ceanglaichean stèidhichte air `TenantPlane`; rèitichean a rèir SNI TLS, an paramadair `tenant`, `user@tenant` is an tenant àbhaisteach, agus a' cur crìochan air àireamh nan ceanglaichean air trì ìrean — tenant/stòr-dàta/dreuchd — tro `SYS_CONN_LEASE`.
- `EmbedSqlSession`: a' cur `SqlSessionSpi` an gnìomh, airson `pg/server` a stiùradh gu dìreach thairis air ceangal PG Wire.
- `EmbedReplBackend`: a' cur `ReplBackend` ann an `pg/repl` an gnìomh; thèid slatan is ìrean snap-shot a chur an gnìomh gu atamach le compare-and-put tro ghnìomhannan Percolator dòchasach; thig an sruth-atharrachaidh bho CDC an aon keyspace.
- `UsageFlushMsg`: sliseag cunntais `Copy` a thèid a sheoladh bho chridhe-obrach gu cridhe Infra tro `hio::chan`.

## Geataichean feartan

Cuireas am feart `pg` an slabhraidh chur an gnìomh SQL slàn, Tier-2, lorg teacsa slàn is comasan roinneadh an gnìomh, agus tarraingidh e eisimeileachdan leithid `sql/*`, `anydb_fts`, `anydb_partition`; chan eil `mariadb`, `oracle` is `valkey` an-dràsta ach a' clàrachadh nan tuairisgeul `EngineModuleSpi` aca fhèin, gun stac SQL a thàladh.

Ma tha einnsean nach e PostgreSQL a-mhàin a dhìth, faodar `--no-default-features --features valkey` (no `mariadb`, `oracle`) a chleachdadh: chan nochd an t-sreath embedded ach rèiteachadh, tuairisgeul moduil, tomhasan ruith is sliseagan cunntais; cha tèid seòrsaichean SQL leithid `AnyDbInstance` is `EmbedSqlSession` a chur an sàs san dhoigh.

## Rèiteachadh

Còmhasidh `AnyDbConfig` keyspace, taghadh cridhe, work_mem, leasachaidhean TiKV 9, brùthadh gRPC, tasgadh AutoID, TLS, sgrìobhadh-a-mach cunntais is àite-glèidhidh an t-sreath fhuar. Ma tha `pd_endpoint_li` falamh, cleachdaidh e clàr-mock cinnteach taobh a-staigh a' phròiseis; mura h-eil e falamh, ceanglaichidh e ri PD, mìnicheas no cruthaichidh e keyspace, lorgaidh e stòran agus stèidhichidh e neach-dèiligidh TiKV fìor.

Clàraichidh `tls_mode_explicit` an do dh'fhoillsich an neach-obrach am modh gu soilleir: chan eil ach am modh a chaidh a dhearbhadh a thogail gu `allow` nuair a bhios na teisteanasan uile ann; mairidh `disabled` soilleir mar a tha e. Smachdaichidh `auto_create_keyspace` an tèid keyspace a chruthachadh ma tha e a dhìth.

Cuingealachaidhean cudromach:

- Chan eil `default_tenant_timeout` ach na thiodhlac airson ùine cruthachaidh `CREATE TENANT`; mar as àbhaist, ciallaicheas `0` gun chrìoch; chan eil crìoch-ùine cruaidh iomlan ann rè ruith.
- Thèid ùine-earrainn nan seiseanan a thomhas mar an luach as lugha nach eil `0` bho na ceithir ìrean — tenant, stòr-dàta, dreuchd, seisean; cha bhi e comasach do `SET ... = 0` no do luach mòr sam bith an crìoch-ùine àrd nach eil `0` a bhriseadh.
- Mar as àbhaist, tha `autoid` air a shuidheachadh gu `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Mar as àbhaist, tha `cold_store` air a shuidheachadh gu `None`.

## Semantach cur an gnìomh abairtean

- Faodaidh aon `SimpleQuery` iomadh abairt a ghabhail a-steach: cuiridh `execute_simple` gach abairt an gnìomh fa leth a rèir nan crìochan-abairt a thug am mìnicheair, tillidh e toradh gach abairt, agus stadaidh e aig a' chiad fàilligeadh. Ma thachras fàilligeadh ann an cùis shoilleir, thèid an cùis làithreach a thilleadh agus thèid an siostam a chur ann an staid `Failed`. Cumaidh `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` doimhneachd nan puingean-glèidhidh taobh a-staigh na cùise làithriche; ma chleachdar iad taobh a-muigh cùis, thèid `25P01` a thoirt air ais. Fosglaidh `BEGIN ISOLATION LEVEL ...` cùis a rèir ìre sgaraidh an iarrtais; thèid claonadh-sgrìobh ann an cùisean sreathach a dhiùltadh aig ùine cur an gnìomh le dearbhadh prìdhead is `40001` a thoirt air ais.
- Nuair a thèid Portal a chumail fosgailte, thèid a h-uile sreath a dhèanamh fìor agus a chasachadh aig a' chiad `Execute`; airson `Execute` às deidh sin, thèid dìreach sliseachadh a rèir an t-suidheachaidh, gun DML ath-chluich. Thèid ùine-earrainn a sgrùdadh mus tèid a cheangal.
- Thèid CTEan atharrachaidh-dàta an toiseach a chur an gnìomh mar `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, agus thèid na sreathan a thillear a dhèanamh fìor mar dàta-realtachd `VALUES` mus tèid an abairt phrìomh a chur an gnìomh; chan eil CTEan atharrachaidh gun `RETURNING` air an toirt a-steach. Fo ghnìomh falaichte, thèid an abairt gu lèir a chur an gnìomh taobh a-staigh an aon chùis.
- Tha cursor SQL air a mhatamorfachadh taobh a-staigh ghnìomh le `DECLARE ... CURSOR FOR`; tha `FETCH`/`MOVE` a’ toirt taic do `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` agus `BACKWARD`, agus tha `CLOSE` a’ dùnadh aon cursor no iad uile; nuair a thèid gnìomh a chur air adhart no a thilleadh air ais, thèid cursors nach eil air an cumail a dhùnadh, agus ma chleachdar `WITH HOLD` thèid `0A000` a thilleadh.
- Tha amannan bho bheachdan mar `now()` agus `current_timestamp` cunbhalach eadar a h-uile loidhne agus abairt taobh a-staigh an aon abairt.
- Gineadh DML nach eil a’ cleachdadh `RETURNING` fhathast `INSERT 0 N`, `UPDATE N` agus `DELETE N` a rèir an àireamh fhìor de loidhnichean a chaidh a bualadh.
- Tha `ON CONFLICT DO UPDATE` a’ tòiseachadh bho na loidhnichean far an do thachair an còmhstri agus a’ sgrìobhadh thairis air na colbhan `SET` a-mhàin; faodaidh `EXCLUDED` agus colbhan a’ chlàir-amaileachd pàirt a ghabhail còmhla ann an abairt. Nuair a thèid `anydb.on_conflict_defer_autoid` a chur air, thèid còmhstri air prìomh-chlàr agus clàran-sgrùdaidh sònraichte a sgrùdadh an toiseach, agus an uair sin thèid AutoID a shònrachadh; ma dh’fhàilligeas an sgrìobhadh, thèid an sònrachadh mu dheireadh a thilleadh air ais. Ma thachras an aon amas còmhstriach a’ dàrna turas taobh a-staigh an aon òrduigh, thèid `21000` a thilleadh; tha `DO UPDATE`, `DO SELECT` agus `MERGE` uile a’ giùlan am beachdan thùsail PostgreSQL fhèin.

## Comasan Ìre-2

`SessionHandle` a’ làimhseachadh seata de bheachdan leudaichte mus tèid an planner a chleachdadh:

- Tha `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` agus `SELECT func()` gun phàramadairean air an coileanadh le `anydb_plpgsql` an dèidh an co-dhèanamh. Chan eil an àrainneachd host làithreach a’ coileanadh ach sruth-smachd, suidheachaidhean, `RAISE` agus abairtean; ma tha SQL am broinn bodhaig a’ ghnìomha, thèid `0A000` a thilleadh.
- `CREATE TRIGGER` / `DROP TRIGGER` a’ clàradh tuairisgeul `anydb_trigger`; ron `INSERT`/`UPDATE`/`DELETE` agus às dèidh, thèid trigger aig ìre an abairt `BEFORE`/`AFTER` a thionndadh aon turas airson gach tachartas. Bidh ceistean sìmplidh agus ceistean leudaichte a’ leantainn an aon slighe trigger; tha trigger aig ìre loidhne agus transition table fhathast ag iarraidh pipeline loidhneach an inneal-coileanaidh.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` a’ cruthachadh pasgan `anydb_partition`; thèid am pàirt fizigeach a chaidh a lorg a thilleadh le `partition_for(table, key)`.
- `to_tsvector(...) @@ to_tsquery(...)` a’ coileanadh gu dìreach le `anydb_fts`; thèid na paramadairean a roinn aig comaichean aig an ìre as àirde, ach cha tèid comaichean taobh a-staigh sreathan a sgaradh. Thèid `LISTEN`/`UNLISTEN`/`NOTIFY` a sgaoileadh tro chlàr èisteachd seisean an einnsein, agus thèid `take_notification_li()` a chleachdadh gus an toirt a-mach agus an lìbhrigeadh. Cha tèid `NOTIFY` a lìbhrigeadh ach nuair a thèid an gnìomh a chur air adhart; ma thèid a thilleadh air ais no ma dh’fhàilligeas an abairt, thèid na nithean stòraichte a chur às. Bidh `rls_visible(table, cmd, ...)` a’ dearbhadh follaiseachd loidhne le `RlsPolicy`/`RlsPlan`.

## Topology agus dùnadh

`new()` a’ taghadh cridhe tro `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; ma tha `pin_cpu_li` neo-fhalamh, thèid `Placement::PinList` a chleachdadh. Ma dhiùltas còmhdaich chuingealaichte ceangal ri CPU, thèid an cridhe a chaidh a thaghadh a chumail agus thèid rabhadh soilleir a chlàradh aon turas.

`run_topology()` a’ cleachdadh `hio::run_each` gus `N + 1` snàithlean ceangailte fìor a thòiseachadh: taobh a-staigh gach snàithlean thèid `pin_verify` a ghairm; cruinnichidh cridhe Infra `CoreState` bho gach cridhe-obrach; thèid na deireadh-faighinn a sgaradh bho `ChangeWatcher` a thoirt don chridhe-obrach iomchaidh; thèid na sliseagan cunntais a dhlùthachadh; agus thèid puingean-sàbhailteachd GC a chur air adhart air an fhìor chruinneachadh. Cruthaichidh gach cridhe-obrach an einnsean fhèin agus ruithidh e an cearcall-obrach a thug an gairmiche seachad.

Tha cridhe Infra a’ cumail a-mhàin air pipeline CDC catalog òrdaichte, co-òrdanachadh GC agus dlùthachadh cunntais; chan eil cridhean-obrach a’ co-roinn staid ghnìomhachais sgrìobhaidh. Bidh `CdcPipeline` a’ tionndadh atharrachaidhean a chaidh a chur air adhart gu `InvalidationKey` dlùth; bidh `ChangeWatcher` a’ lìbhrigeadh iad a rèir òrdugh an cur air adhart gu pròiseasaichean mì-èifeachdachais catalog, tenant, AutoID agus pàirtidh gach cridhe-obrach. Nuair a bhios an sreath-cuairteachaidh aig cridhe-obrach làn, thèid iad aonachadh gu aon mì-èifeachdachadh iomlan agus, an dèidh ath-bheothachadh, thèid an lìbhrigeadh a-rithist gun phacaid a chall gu sàmhach. Bidh an t-uidheamachd aon-snàithleach amalaichte agus `run_topology` a’ cleachdadh an aon deireadh `ChangeWatcher`.

Tha slot aon-sheata na chomharra atamach aig ìre pròiseis: ma thèid an dàrna eisimpleir a chruthachadh san aon phròiseas, thèid `Error::DuplicateInstance` a thilleadh; an dèidh don chiad eisimpleir a dhol à bith, thèid an comharra a leigeil ma sgaoil. Bidh `shutdown()` a’ stad gabhail ri obair agus a’ leigeil ma sgaoil an comharra sin; cha tèid gin làimhseachair fàgail air adhart.
