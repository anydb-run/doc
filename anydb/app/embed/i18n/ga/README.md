# anydb

Is é `anydb` an crate inneall ionsuite do anydb: comhcheanglaíonn sé "aon chroí Infra/CDC/GC + N croí oibrithe SQL" laistigh den phróiseas amháin, ag glaoch go díreach ar an gcatalóg, an t-eagróir agus an cliant TiKV, agus ag seachaint eacóidh/dhí-eacóidh PostgreSQL Wire.

Rinneann sé cúiteamh le dhá chineál fhadhbanna:

- Caithfidh feidhmchláir nó tástálacha inneall SQL iomlán il-eagraíochta a rith sa phróiseas céanna gan osmharc líonra nó phrótacail a bheith acu;
- Caithfidh an daonra `anydbd` bonn reatha atá in-athúsáidte a bheith aige: tá roghnú croí, nascadh, craoladh bailíochtaithe idir chroíthe, comhiomdú billí agus múchadh grástach go léir láraithe anseo.

## Tús Tapa

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // cuireann sé 1 chroí Infra leis, 3 chroí san iomlán
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

Tá sliotán aon instainse ag `AnyDbInstance` in aghaidh an tsnáithín. Má dhéantar é a chruthú arís, tugtar `Error::DuplicateInstance` ar ais; féadfar an t-instanse a chruthú arís tar éis an chéad cheann a scriosadh.

## Cineálacha Croí

- `AnyDbInstance`: is leis an gcroí Infra agus `worker_core_cnt` croí oibrithe; is é atá freagrach as roghnú croí, craoladh ordaithe bailíochtaithe CDC, billí agus scuaineanna rialaithe.
- `SessionHandle`: láimhseáil SQL ionsuite `!Send` atá nasctha leis an reactóir reatha. Déantar ráitis a chur chun cinn trí `anydb_parser -> anydb_plan -> anydb_exec`; déantar táblaí fíorúla a shintéisiú le `anydb_sysview` agus léirítear `EXPLAIN` le `anydb_gen`. Tacaíonn sé le JOIN il-thábla, `WHERE`, comhiomdú, feidhmeanna fuinneog, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, trasdornais fhollasacha agus paraiméadair fhairsinge prótacail.
- `PgOrgAuth`: réiteach logála isteach agus glacadh nasc bunaithe ar `OrgPlane`, le rútaíocht de réir TLS SNI, an pharaiméadair `org`, `user@org` agus an eagraíocht réamhshocraithe, agus teorainneacha nasc á gcur i bhfeidhm ag leibhéil eagraíochta/bunachair sonraí/ról trí `SYS_CONN_LEASE`.
- `EmbedSqlSession`: cur i bhfeidhm `SqlSessionSpi`, rud a ligeann do `pg/server` é a thiomáint go díreach trí naisc PG Wire.
- `EmbedReplBackend`: cur i bhfeidhm `ReplBackend` ó `pg/repl`; úsáideann sliotáin agus uiscephointí snáithíneachta trasdornais measúnaitheacha Percolator chun comparáid agus cur atómach a dhéanamh, agus tagann an sruth athraithe ó CDC an spáis-chuimhne céanna.
- `UsageFlushMsg`: sleamhnán billí `Copy` a sheoltar ó na croíthe oibrithe chuig an gcroí Infra trí `hio::chan`.

## Gaeth Gnéisí

Cuireann an ghné `pg` an slabhra lán cur chun feidhme SQL, Leibhéal-2, cuardach téacs iomlán, agus cumais roinnte ar fáil, agus tugann sí spleáchais isteach amhail `sql/*`, `anydb_fts` agus `anydb_partition`; faoi láthair, ní chláraíonn `mariadb`, `oracle` ná `valkey` ach a léiritheoirí `EngineModuleSpi` féin gan an t-stac SQL a tharraingt isteach.

Má theastaíonn inneall neamh-PostgreSQL amháin, úsáid `--no-default-features --features valkey` (nó `mariadb`, `oracle`): ansin ní nochtann an sraith ionsuite ach cumraíocht, léiritheoirí modúil, tomhais rith-ama, agus sciartha billíochta, agus ní chuirtear cineálacha SQL amhail `AnyDbInstance` agus `EmbedSqlSession` san áireamh sa chomhchlárú.

## Cumraíocht

Cumhdaíonn `AnyDbConfig` an eochrascéal, roghnú croí, `work_mem`, coigeartú TiKV 9, comhbhrú gRPC, taisce AutoID, TLS, flús billíochta, agus suidí leibhéil fhuaí. Nuair atá `pd_endpoint_li` folamh, úsáidtear grúpa bréige cinntitheach inmheánach; nuair nach bhfuil sé folamh, nascann sé le PD, réitíonn nó cruthaíonn an eochrascéal, aimsíonn na stórais, agus bunaíonn cliaint TiKV fíor.

Taifeadeálann `tls_mode_explicit` an raibh an mód sainráite ag an oibreoir: ní bhíonn mód tugtha le tuiscint á fhadánú go `allow` ach nuair a bhíonn teastálacha ar fáil, agus fanann `disabled` sainráite gan athrú. Rialaíonn `auto_create_keyspace` an gcruthófar an eochrascéal nuair atá sé in easnamh.

Srianta eochracha:

- Is teimpléad ag an am cruthaithe amháin é `default_org_timeout` do `CREATE ORG`; ciallaíonn an luach réamhshocraithe `0` nach bhfuil teorainn ann. Níl uasteorainn dhomhanda tiomanta ag an am rith-ama.
- Socraítear teorainn ama seisiúin trí íosluach neamh-nialasach a ghlacadh ar fud leibhéil an eagraíochta, an bhunachair sonraí, an ról agus an seisiúin; ní féidir le `SET ... = 0` nó luach ró-mhór uasteorainn neamh-nialasach ag leibhéal níos airde a shárú.
- Luachanna réamhshocraithe `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Is é `None` an luach réamhshocraithe do `cold_store`.

## Semeantachtaí Cur chun Feidhme Abairtí

- Is féidir le `SimpleQuery` roinnt ráitis a áireamh: riteann `execute_simple` iad ceann ar cheann ag na teorainneacha a sholáthraíonn an t-analaitheoir, tugann sé aschur gach ráiteais ar ais, agus stopann sé ag an gcéad theip. Má tharlaíonn teip laistigh de thrasascéal follasach, aisghabhann sé an trasascéal reatha agus téitear isteach i stát `Failed`. Coinníonn `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` doimhneacht na bpointí sábhála laistigh den trasascéal reatha; má úsáidtear iad lasmuigh de thrasascéal, tugtar `25P01` ar ais. Tosaíonn `BEGIN ISOLATION LEVEL ...` trasascéal ag an leibhéal insliúcháin atá iarrtha; diúltófar do shcriosadh-scríbhneoireachta in thrasascéalta in-inaithris ag am an chomhlánaigh trí bhailíochtú briathar agus tugtar `40001` ar ais.
- Déanann Portal foscailte mataríocht agus cásca istigh gach oireann ar an gcéad `Execute`; ní dhéanann glaoiteanna `Execute` ina dhiaidh sin ach scoilteadh de réir an t-íosfheidhm agus ní athsheinntear DML. Seiceáiltear na teorainneacha ama roimh an gceangal.
- Ritheann CTEanna a athraíonn sonraí `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ar dtús, dhéanann siad mataríocht na n-oirbeanna a thugadh ar ais i gcaidreamh `VALUES`, agus ansin rith siad an phríomhráiteas; ní thacaítear le CTEanna athraitheacha gan `RETURNING`. Faoi thrasascéalta neamhfholasacha, comhlánaítear an ráiteas ar fad sa trasascéal céanna.
- Déantar iompróirí SQL a mhataríocht laistigh de thrasascéal trí `DECLARE ... CURSOR FOR`. Tacaíonn `FETCH`/`MOVE` le `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, agus `BACKWARD`. Dúnann `CLOSE` iompróir amháin nó gach iompróir. Dúnfar iompróirí neamhchoinnthe ag an gcomhlánú nó ag an aisghabháil. Tugann `WITH HOLD` `0A000` ar ais.
- Fanann amchlónna ráiteas ar nós `now()` agus `current_timestamp` comhsheasmhach thar gach oireann agus slonn laistigh den ráiteas céanna.
- Gineann DML gan `RETURNING` fós `INSERT 0 N`, `UPDATE N`, agus `DELETE N` bunaithe ar líon iarbhír na n-oirbeanna a ndearnadh difear dóibh.
- Ní sháraíonn `ON CONFLICT DO UPDATE` ach na colúin `SET` ón oireann chonflicte. Is féidir le colúin `EXCLUDED` agus colúin an tábla sprioc araon páirt a ghlacadh i slonna. Nuair atá `anydb.on_conflict_defer_autoid` cumasaithe, braitear coinbhleachtaí eochair-phríomha agus eochair-uathúla ar dtús sula n-aisígnítear AutoID. Má tharlaíonn teip scríbhneoireachta, aisghabhtar an t-aisíoc AutoID deireanach. Má tharlaíonn an dara buille ar an sprioc choinbhleachta céanna laistigh den chomharsa céanna, tugtar `21000` ar ais. Tá teachtaireacht earráid dúchasach PostgreSQL dá cuid féin ag gach ceann de `DO UPDATE`, `DO SELECT`, agus `MERGE`.

## Cumais leibhéal 2

Próiseálann `SessionHandle` tacar ráiteas sínte roimh an bplánaí:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, agus `SELECT func()` gan paraiméad a chompailtear agus a ritheann `anydb_plpgsql`. Ní dhéanann an t-óstach reatha ach sreabhadh rialaithe, curadh luachanna, `RAISE`, agus slonnanna a rith. Iompaitheann SQL leabaithe i gcorp feidhme `0A000`.
- Cuartaíonn `CREATE TRIGGER`/`DROP TRIGGER` tuaslagairí do `anydb_trigger`. Sula ndéantar agus tar éis `INSERT`/`UPDATE`/`DELETE`, fíreann truaigh `BEFORE`/`AFTER` leibhéal an eagnóna uair amháin in aghaidh an imeachta. Roinneann prótacóil anfhréamhacha agus leathnaithe an céim truaigh chéanna. Ní mór fós líne tionscnaimh an riththeoraí do thruaigh leibhéal an róna agus ábhartha aistrithe.
- Cruthaíonn `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` eolaí a `anydb_partition`. Iompaitheann `partition_for(table, key)` an páirteáil fhisiceach a bhaineann leis.
- Mheastann `anydb_fts` go díreach `to_tsvector(...) @@ to_tsquery(...)`. Roinntear paraiméadair ag cinn comharthaí ar an leibhéal uachtair. Ní rointear cinn comharthaí laistigh de shlann. Seoladhar `LISTEN`/`UNLISTEN`/`NOTIFY` trí thábla éisteachta seisiúin an innill. Tugann `take_notification_li()` agus soláthraíonn sé fiosruithe. Soláthraítear `NOTIFY` ar chomhshó trasghearrtha amháin. Faiscítear eintreachtaí péindéiseacha ar athghearradh nó teip eagnóna. Cinneann `rls_visible(table, cmd, ...)` feictheacht rónanna ag baint úsáide as `RlsPolicy`/`RlsPlan`.

## Toipeolacht agus dúntach

Rognaíonn `new()` núicléamh trína `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Nuair atá `pin_cpu_li` neamh-fholamh, úsáidtear `Placement::PinList`. Má dhiúltaítear ceangal CPU i gcoitís srianta, coinnítear an núicléamh roghnaithe agus taifeadtar rabhaidh shonrach aonair.

Úsáideann `run_topology()` `hio::run_each` chun na snáithíní ceangailte `N + 1` a thosaíocht. Glaoíonn gach snáithín `pin_verify` go hinmheánach. Bailíonn an núicléamh Infra `CoreState` ó gach núicléamh oibreora, cuimil na pointí faighte a roinneadh ó `ChangeWatcher` chuig na núicléimh oibreora comhfhreagracha, críochnaíonn sliceanna billiúcháin, agus cheannaíonn pointe sábháilte GC ar an gclúdar fíor. Cothlaíonn gach núicléamh oibreora ina inneall féin agus rithann an luath oibre a sholáthraíonn an glaochóir.

Tá úinéireacht eisiach ag croí an tInfra ar phíblíne CDC chatalóige ordaithe, ar chomhordú GC, agus ar chríochnú an bhilleála. Ní roinneann croíthe oibrí staid ghnó inbhéartaithe. Tionscadalaíonn `CdcPipeline` na hathruithe a comhaithníodh ina n-iontrálacha `InvalidationKey` dlútha. Seolann `ChangeWatcher` iad, i n-ord na gcomhaithintí, chuig láimhseálaithe neamhbhailíochta catalóig, eagraíochta, AutoID agus páirtitiúin gach croí oibrí. Nuair a bhíonn scuaine fáinne croí oibrí lán, comhtháthaítear na nuashonruithe ina neamhbhailíocht iomlán amháin agus seoltar iad tar éis téarnachta, gan aon chailliúint shuaimhneach. Roinneann an t-assembléir aon-théadaithe ionsuite agus `run_topology` deiridh `ChangeWatcher` céanna.

Is bratach adamhach ar leibhéal an phróisis é an sliotán aonair. Má thagann dara sampla isteach sa phróiseas céanna, tugtar `Error::DuplicateInstance` ar ais. Scaoiltear an bratach tar éis an chéad shamhail a bheith scriosta. Cuirann `shutdown()` stop le glacadh le hobair agus scaoileann sé an bratach. Ní tháirgtear aon láimhseálacha fós.
