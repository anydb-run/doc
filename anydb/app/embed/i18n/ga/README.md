# anydb

Is é `anydb` an crate innibhidse d'eintéar anydb: comhtháthaíonn sé «núc amháin Infra/CDC/GC + N núc oibre SQL» laistigh den phróiseas, ag glaoch go díreach ar an gcatalog, ar an bhfeidhmí agus ar an gcliant TiKV, ag siobáil codú agus íchmiú Wire PostgreSQL.

Réitíonn sé dhá chineál fhadhb:

- Teastaíonn ó churascálacha nó tástálacha ininne eilgeoil iolartanantach a rith sa phróiseas céanna gan costas líonra ná costas prótóil a chur isteach;
- Teastaíonn uaschúis ón ngluaiseach `anydbd` bunús rith amhábhartha: roghnú núc, nasnú, braisteadh neamhionannais idir-núc, agóirithe cuntasaithe agus dúnadh grádúil – go léir lárnaithe anseo.

## Tús Tapa

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Cuir núc eile Infra leis, 3 núc go hiomlán
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

Níl ach suíomh insionse amháin ag `AnyDbInstance` sa snáithe reatha. Troidheoirt chéanna a chruthú a thilleann `Error::DuplicateInstance`; is féidir a athchruthú tar éh don chéad insionse a dhíbheachaint.

## Cineálacha Lárnacha

- `AnyDbInstance`: seachmhaíonn núc Infra agus `worker_core_cnt` núc oibre; freagraíonn sé as roghnú núc, braisteadh neamhionannais CDC ordaithe, cuntasáil agus scainnte rialaithe.
- `SessionHandle`: lámhshlabhra SQL innibhidse `!Send`, nasctha leis an réagtar reatha. Déanann na hairí dochtairí tríd `anydb_parser -> anydb_plan -> anydb_exec`; déanann `anydb_sysview` na táblaí fíorúla; déanann `anydb_gen` `EXPLAIN`; tacaíonn sé le JOIN il-thábla, `WHERE`, comhiompraíú, feidhmeanna uindinne, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, gonta soille agus paraiméadrí prótóil leathnaithe.
- `PgTenantAuth`: anailís logáil isteach agus admhainn nasctha bunaithe ar `TenantPlane`; rútaíonn sé de réir an ord TLS SNI, paraiméadar `tenant`, `user@tenant`, tennant réamhshonraithe; agus gníomhnaíonn srianta líonra nasctha trí `SYS_CONN_LEASE` ar leibhéil tennant/babhtán/pearsa.
- `EmbedSqlSession`: gníomhaíonn `SqlSessionSpi`, le haghaidh `pg/server` a chur i ngníomh go díreach ar nasc Wire PG.
- `EmbedReplBackend`: gníomhaíonn `ReplBackend` in `pg/repl`; déantar soláthairtí agus leibhéil snáipéad go hanatomach trí theagmhas Percolator optamach; tagann sruth athruithe ó CDC an spásachaois chéanna.
- `UsageFlushMsg`: gearrcheann cuntasaithe `Copy`, seolta ó núc oibre go núc Infra tríd `hio::chan`.

## Gátáin Gníomha

Gníomhaíonn gné `pg` an tslabhra rith SQL iomlán, Tier-2, lorgán iomlán téacs agus cumas roinn, agus tarraingíonn sé brath `sql/*`, `anydb_fts`, `anydb_partition` agus mar sin de; `mariadb`, `oracle`, `valkey` anois ní chruthaíonn siad ach a ndíomhairn `EngineModuleSpi` féin, gan stac SQL a chur isteach.

Nuair nach gá ach eintéar neamh-PostgreSQL, is féidir `--no-default-features --features valkey` a úsáid (nó `mariadb`, `oracle`): níos mó ná seachmáil an leighinn innibhidse – socrú, líonraí modúl, tomhas rith agus gearrcheann cuntasaithe – ní chomhcompáirtítear cineálacha SQL mar `AnyDbInstance` agus `EmbedSqlSession`.

## Socruit

Cuimsíonn `AnyDbConfig` spásachaois, roghnú núc, work_mem, TiKV 9 oiriúnú, comhbhrú gRPC, gléas AutoID, TLS, flúsáil chuntasaithe agus ionad sraithe fhuar. Nuair atá `pd_endpoint_li` folamh, úsáidtear bailchruthúnas mock áitritheach próiseas; nuair nach bhfolamh, ceanglaíonn sé le PD, parsann nó cruthaíonn spásachaois, aimsíonn stórais agus tógann sé cliant TiKV fíor.

Taifeadeann `tls_mode_explicit` an bhfuil an mód curtha le feiceáil ag an oibrí: ní mód anailithe a mhéadaítear go `allow` nuair atá siombailí slán, ach fanann `disabled` soiléir mar atá. Rialaíonn `auto_create_keyspace` a mbeidh spásachaois cruthaithe nuair atá sé in easnamh.

Srianadh ríthábhachtach:

- Is an-timthriall `default_tenant_timeout` do `CREATE TENANT` amháin; ciallaíonn an tsoicéad `0` gan srianta; níl aon srianta ualaigh iomláin ag an am rith.
- Tógtar amach aonairí srianach ó na ceithre leibhéal – tennant, babhtán, pearsa, seisiún – an luach nialasach is lú; ní féidir do `SET ... = 0` ná luach an-mhór dul thar srianta uachta nialasacha.
- Is é `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096` an réamhshocru don `autoid`.
- Is é `None` an réamhshocru do `cold_store`.

## Semaintic Rith Dhochtair

- Is féidir le `SimpleQuery` amháin dochtairí il a áirith: déanann `execute_simple` gach dochtair de réir na gcríoch dochtairí ón anailíseoir, a ghearrthéacs a thabhairt, agus stopann ag an bhfabharú céanna. I ngnó soiléir, cealaítear an gnó reatha agus téann sé isteach sa chás `Failed`. Coinníonn `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` doimhneacht phointe sábháilte sa ghno reatha; má úsáidtear seachas i ngnó, thilleann `25P01`; cuireann `BEGIN ISOLATION LEVEL ...` gno ar an leibhéal aonionnachta atá iarltaithe; i ngnó sraithiúil, diúltítear claonadh scríobha ag an am ceadaigh trí thástáil réamhshmaide agus thilleann `40001`.
- Ar an `Execute` chéanna, déanann portail atá curtha ar fosaí gach sraith a mhionú agus a ghléas; ar `Execute` ina dhiaidh, ní ghearrcheann seachas tríd an bhfhorlu, ní athchuir DML. Tastráidear srianta amach sula nasctar.
- Déanann CTE athraithe sonraí an `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ar dtús, a shaoraidí a mhionú mar dháingeach `VALUES` sula ndéanann an dochtair phríomha; ní thacaítear le CTE athraitheach gan `RETURNING`. I ngnó iomdaithe, ceadaítear an dochtair iomlán sa ghno chéanna.
- Cruthaítear cluaisne SQL go fisiciúil laistigh de thrasaction trí `DECLARE ... CURSOR FOR`; tacaíonn `FETCH`/`MOVE` le `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` agus `BACKWARD`, agus dúnann `CLOSE` cluaisne aonair nó na cluaisní go léir; nuair a chomhlánaítear nó a chuireann tú ar ais trasaction, dúnfar cluaisní nach bhfuil á gcoinneáil, agus tabharfaidh `WITH HOLD` `0A000` ar ais.
- Coinníonn ráitis amhail `now()` agus `current_timestamp` an t-am mar an gcéanna ar fud na línte agus na n-aislingí go léir sa ráiteas céanna.
- Gineann DML nach n-úsáideann `RETURNING` fós `INSERT 0 N`, `UPDATE N` agus `DELETE N` de réir líon na n-earraí a ndearnadh tionchar orthu i ndáiríre.
- Ón líne a bhfuil coinbhleacht uirthi, ní dhéanann `ON CONFLICT DO UPDATE` ach na colúin `SET` a tháscadh; féadfaidh `EXCLUDED` agus colúin an tábla sprioc bheith páirteach in aisling ag an am céanna. Nuair a chuirtear `anydb.on_conflict_defer_autoid` i bhfeidhm, déantar coinbhleachtaí eochair phríomha agus innéacs uathúil a sheiceáil ar dtús, ansin d’uimhir AutoID; mura n-éiríonn leis an scríobh, déantar an leithdháileadh deireanach a aisghabháil. Má tharlaíonn an dara buille ar an sprioc choinbhleachta céanna laistigh den chéad ordú céanna, tabharfar `21000` ar ais; cuireann `DO UPDATE`, `DO SELECT` agus `MERGE` a gcuid leideanna bunaidh PostgreSQL féin leo.

## Cumais leibhéal 2

Rialaíonn `SessionHandle` sraith ráitis leathnaithe sula n-úsáidtear an pleanálaí:

- Comhchlódaítear agus ritear `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` agus `SELECT func()` gan chomhairle ag `anydb_plpgsql`. Ní dhéanann an t-óstach reatha ach sruth rialaithe, leithdháileadh, `RAISE` agus aislingí a rith; tabharfar `0A000` ar ais má tá SQL leabaithe i gcorp an fheidhme.
- Cláraíonn `CREATE TRIGGER` / `DROP TRIGGER` tuairisceoir `anydb_trigger`; roimh agus tar éis `INSERT`/`UPDATE`/`DELETE`, spreagtar trigger leibhéal ráite `BEFORE`/`AFTER` uair amháin do gach imeacht. Leanann caingean simplí agus caingean leathnaithe an bealach spreagtha céanna; fós féin, teastaíonn sreabháin líne an fheidhmeora le haghaidh spreagtha leibhéal réad agus tábla trasdula.
- Cruthaíonn `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` an leathán `anydb_partition`, agus tabharann `partition_for(table, key)` an pháirtí fisiciúil a bhfuil teacht air.
- Ríomhann `anydb_fts` `to_tsvector(...) @@ to_tsquery(...)` go díreach; roinntear na paraiméadair de réir na gcuimiltí ag an leibhéal uachtair, ach ní scarfar cuimiltí laistigh de shruthán. Dáileann `LISTEN`/`UNLISTEN`/`NOTIFY` trí thábla faireachais seisiún laistigh den inneall, agus baintear agus seoltar iad ag `take_notification_li()`. Ní sheoltar `NOTIFY` ach nuair a chomhlánaítear trasaction; má chuirtear ar ais í nó má theipeann ar an ráiteas, scriosfar na nithe sealadacha. Úsáideann `rls_visible(table, cmd, ...)` `RlsPolicy`/`RlsPlan` chun infheictheacht na línte a chinneadh.

## Topolaíocht agus múchadh

Roghnaíonn `new()` croí trí `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; má tá `pin_cpu_li` neamhfholamh, úsáidtear `Placement::PinList`. Má dhiúltaíonn coimeádán srianta do chroí a cheangal, coinnítear an croí roghnaithe agus cláraítear rabhadh soiléir amháin.

Úsáideann `run_topology()` `hio::run_each` chun `N + 1` snáithe cheangailte fíor a thosú: glaoitear `pin_verify` laistigh de gach snáithe; bailíonn croí Infra `CoreState` gach croí oibre; tugtar na deiridh glactha a scaradh ó `ChangeWatcher` chuig na croíthe oibre comhfhreagracha; déantar na sleamhnáin táille a dhlúthú; agus forbraítear pointí sábháilteachta GC ar an gcrannchur fíor. Cruthaíonn gach croí oibre a inneall féin agus reáchtálann sé an timthriall oibre a sholáthraíonn an glaoiteoir.

Úsáideann croí Infra go heisiach an tsreabhán ordaithe catalog CDC, comhordú GC agus dhlúthú táille; ní roinneann croíthe oibre staid ghnó in-scríofa. Tiontaíonn `CdcPipeline` na hathruithe a comhlánaíodh ina `InvalidationKey` dlúth; seolann `ChangeWatcher` iad de réir ord na gcomhlánuithe chuig próiseálaithe bailítear, sealbhóirí, AutoID agus bailítear páirteanna gach croí oibre. Nuair a bhíonn culaith chiorclach croí oibre lán, comhcheanglaítear iad ina bhailítear iomlán amháin; tar éis athbhunaithe, seoltar iad arís gan pacáistí a chailleadh go ciúin. Úsáideann an t-earráid aon-snáithe ionsuite agus `run_topology` an tsraith chéanna deiridh `ChangeWatcher`.

Is marc atamach ar leibhéal próisis é sliotán aon-eiseamláire: má thagann dara heiseamláire sa phróiseas céanna, tabharfar `Error::DuplicateInstance` ar ais; tar éis do chéad eiseamláir scriosadh, scaoiltear an sliotán. Múchann `shutdown()` an ghlacadh oibre agus scaoileann sé an marc sin; ní fhágann sé aon láimhseálaithe fágtha.
