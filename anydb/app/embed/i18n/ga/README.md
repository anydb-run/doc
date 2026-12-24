# anydb

`anydb` ná crate innibhirteach do anydb: cuireann sé "bunúil amháin Infra/CDC/GC + N bhunúil oibre SQL" le chéile sa phróiseas, ag glaoch díreach ar an nglafán, ar an ngníomhaí agus ar an n-éileamhóir TiKV, agus ag seachaint codáil/dhíchodáil ar an PostgreSQL Wire.

Rinneann sé cúiteamh le dhá chineál fhadhbanna:

- Teastaíonn ó chlárláithreacht nó ó thástálacha innil SQL ilchumaisc fíor a rith sa phróiseas céanna, gan costas líonra nó comhshuite a bheith orthu;
- Teastaíonn bonn-runtime athúsáideach ó phróiseas cinnithe `anydbd`: roghnú bunúil, ceangal, scaipeadh neamhluaithreach idirbhunúil, cáith billiú agus dúnadh grástaíteach — tá gach rud lárnaithe anseo.

## Tús Tapa

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Cuir 1 bhunúil Infra leis, 3 bhunúil go hiomlán
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

Níl ach slat insteige amháin ag `AnyDbInstance` in aghaidh an tsnáithin. Fillear `Error::DuplicateInstance` ar chruthú atháite; ní féidir insteann nua a chruthú go dtí go scaoiltear an chéad insteann.

## Cineálacha Croí

- `AnyDbInstance`: bunúil Infra agus `worker_core_cnt` bunúil oibre ina shéan; freagrach as roghnú bunúil, scaipeadh neamhluaithreach CDC ordaithe, billiú agus ceantair rialaithe.
- `SessionHandle`: lámh chomhainn `!Send` innibhirteach do SQL atá ceangailte leis an gComhfhreagair reatha. Gníomharaítear na hairteanna trí `anydb_parser -> anydb_plan -> anydb_exec`; comhdaítear táblaí fíorúla ag `anydb_sysview`, agus déantar `EXPLAIN` a léiriú ag `anydb_gen`. Tacaítear le JOIN ilthábla, `WHERE`, cáith, feidhmeanna fuinneoige, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, idirghníomhaíochtaí soiléir agus paraiméadair comhshuite síneadh.
- `PgOrgAuth`: parsáil logáil isteach agus glacadh ceangail bunaithe ar `OrgPlane`, ag rútháil de réir TLS SNI, an t-ábhar `org`, `user@org`, an chumaisc réamhshocraithe, agus ag cur srianacha ceangail i bhfebhraíocht ar leibhéal cumaisc/bhunsocair/ainmne trí `SYS_CONN_LEASE`.
- `EmbedSqlSession`: curann sé `SqlSessionSpi` chun feidhme, a ligeann do `pg/server` ceangal díreach trí PG Wire.
- `EmbedReplBackend`: curann sé `ReplBackend` i `pg/repl` chun feidhme; úsáideann slotaí agus uisceanna léaráid trasghníomhaíochtaí Percolator optaisteach chun comparáid agus socrait adamhach (CAS) a dhéanamh, agus tagann an sruth athruithe ó CDC sa spás eochrach céanna.
- `UsageFlushMsg`: slais billiú `Copy` a sheolann na bunúile oibre go bunúil Infra trí `hio::chan`.

## Cluaisíní Gníse

Is féidir le gné `pg` an tslabhra gníomhaithe SQL iomlán, Tier-2, cuardaigh slánuirbhe agus gníomhartha roinnte a chumasú, agus baineann sé le ceangaltóirí cosúil le `sql/*`, `anydb_fts` agus `anydb_partition`; ach ar láthair, níl ag `mariadb`, `oracle` agus `valkey` ach a ndearbhaitheoirí `EngineModuleSpi` féin a chláriú, gan slabhra SQL a chur isteach.

Nuair a theastaíonn ach innil neamh-PostgreSQL, bain úsáid as `--no-default-features --features valkey` (nó `mariadb`, `oracle`): sa chás sin, ní dhísealtann an t-adhar innibhirteach ach cumraíocht, dearbhaitheoirí comhpháirte, tomhasáin runtime agus sléibh billiú, agus ní ghearrtar seadúin SQL mar `AnyDbInstance` agus `EmbedSqlSession`.

## Cumraíocht

Cuimsíonn `AnyDbConfig` spásanna eochrach, roghnú bunúil, cuimhne oibre, díriú TiKV 9, compradh gRPC, glactha AutoID, TLS, flúisceadh billiú agus áiteanna gonta stóráiste fuar. Nuair atá `pd_endpoint_li` folamh, úsáidtear glúpa simplithe uathánach sa phróiseas; nuair atá sé neamhfolamh, ceanglaíonn sé ar PD, parsálann nó cruthaíonn sé an spás eochrach, aimsíonn easnóga stóráiste agus bunnaíonn éileamhóir TiKV fíor.

Úsáidtear `tls_mode_explicit` chun taifead a dhéanamh an raibh an mód sin sainaitheanta go soiléir ag an oibreoir: nuair atá deimhneáin ar fáil, ní bhíonn ach an mód inchumaisc a mhéadaítear go `allow`, agus fanann `disabled` sainaitheanta gan athrú. Rialaíonn `auto_create_keyspace` an bhcruthaítear spás eochrach go huathoibríoch nuair atá sé in easnamh.

Srianacha eochrach:

- Níl `default_org_timeout` ach teimpléad nuair a chruthaítear `CREATE ORG`; ciallaíonn an réamhshocruit `0` gá gan srian. Níl srian deireach uasta uile-ghinearálta ann ag am feidhme.
- Rialaíonn an luach is lú neamhfholamh ar leibhéal eagraíochta, bhunsocair, ainmne agus seisiún an t-uasta seisiúin; ní féidir le `SET ... = 0` nó luach ró-mhór na srianta neamhfholama ar leibhéal níos airde a bhriseadh.
- Réamhshocruithe `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Is é `None` an réamhshocruit do `cold_store`.

## Semeantachtaí Cur chun Feidhme Abairtí

- Is féidir le `SimpleQuery` níos mó ná aonairt a bheirtear: ríomhaíonn `execute_simple` gach airt ar leith de réir na gclúdaí a sholáthraítear ag an bparsálaí, filltear aschur gach airte, agus stopaíonn sé ag an chéad theip. Teipeann laistigh d'idirghníomhaíocht soiléir a athghlacadh an t-idirghníomhaíocht reatha agus dul isteach sa stad `Failed`. Coimeádann `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` doimhneacht phointí sábháilte laistigh den idirghníomhaíocht reatha; iad a úsáid lasmuigh d'idirghníomhaíocht, filltear `25P01`. Osdann `BEGIN ISOLATION LEVEL ...` idirghníomhaíocht ar an leibhéal dialail a iarrtar; diúltaítear scaoileadh scríbhne sna hidirghníomhaíochtaí inoirbhíthe ag an gcomhsholáthar trí sheiceanna ráiteas, agus filltear `40001`.
- Déanann Portal a cheadaítear a dhéanamh gach rí a dhéanamh agus a stóráil sa chéad `Execute`; gach glaoch `Execute` eile ní dhéanann ach an toradh a ghearradh de réir an bhogaill, gan DML a athrith. Seiceáiltear uastaim in aghaidh an gceangail.
- Déanann CTEanna athraithe sonraí an chéad `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` a rith, déanann siad na ríonna a fhilltear a dhéanamh mar dháithreachas `VALUES`, ansin a rith an phríomhairt; ní thacaítear le CTEanna athraithe gan `RETURNING`. Faoin idirghníomhaíocht neamhshoiléir, déantar an tairisigh ar leith a sholáthar san idirghníomhaíocht chéanna.
- Cruthaítear cluaisní SQL go fisiciúil laistigh de thrasacht trí `DECLARE ... CURSOR FOR`. Tacaíonn `FETCH`/`MOVE` le `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` agus `BACKWARD`. Díoscaítear cluaisne aonair nó na cluaisní go léir le `CLOSE`. Díoscaítear cluaisní nach bhfuil i seilbh ag an tráth a ndéantar commit nó rollback. Tugann `WITH HOLD` `0A000` ar ais.
- Fanann stampáilí ama ráitis (ar nós `now()` agus `current_timestamp`) comhsheasmhach idir gach sraith agus gach slonn laistigh den ráiteas céanna.
- Gineann DML gan `RETURNING` fós `INSERT 0 N`, `UPDATE N` agus `DELETE N` de réir líon na n-earraí a ndearnadh tionchar orthu i ndáiríre.
- Ní dhéanfaidh `ON CONFLICT DO UPDATE` ach colúin i gcláus `SET` a fhorghabhail le luachanna na líne choinbhleachta. Is féidir le colúin `EXCLUDED` agus le colúin an tábla sprioc araon a bheith rannpháirteach i ríomh slonn. Nuair a chuirtear `anydb.on_conflict_defer_autoid` i bhfeidhm, seiceáiltear coinbhleachtaí príomhghluaiste agus innéacs uathúil ar dtús, ansin sainlíontar AutoID. Má theipeann ar an scríobh, dhíghairfear an sainlíniú AutoID is déanaí. Aisghabhann an dara buille ar an sprioc choinbhleachta céanna laistigh den ordú céanna `21000`. Tugann `DO UPDATE`, `DO SELECT` agus `MERGE` gach ceann díobh a bhfearrtha bhunaidh PostgreSQL féin.

## Cumais leibhéal a dó

Láimhseálann `SessionHandle` sraith abairtí leathnaithe sula n-éiríonn an pleanálaí:

- Iompraítear agus feidhmítear `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` agus `SELECT func()` gan airgid le `anydb_plpgsql`. Ní dhéanann an t-óstach reatha ach sreabhadh rialaithe, leithdháileadh, `RAISE` agus slonn a fheidhmiú. Aisghairtear `0A000` do SQL atá leabaithe i gcorp feidhme.
- Cláraíonn `CREATE TRIGGER`/`DROP TRIGGER` tuairisceoirí do `anydb_trigger`. Sula ndéantar `INSERT`/`UPDATE`/`DELETE` agus ina dhiaidh sin, spreagtar brathairí leibhéal abairt `BEFORE`/`AFTER` uair amháin in aghaidh gach eachtra. Comhroinneann an prótacal cuardaigh shimplí agus an prótacal cuardaigh leathnaithe an bealach brathairí céanna. Fós féin, teastaíonn tacaíocht sreafa línte ón bhfeadhmaí do bhrathairí leibhéal líne agus do bhrathairí tábla trasdula.
- Cruthaíonn `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` chláir `anydb_partition`. Aisghairtear an páirtí fisiciúil a oiriúnaithe do `partition_for(table, key)`.
- Ríomhtar `to_tsvector(...) @@ to_tsquery(...)` go díreach le `anydb_fts`. Deighiltear na hairgid de réir na gcuimiltí ar an leibhéal uachtair; ní dhéantar cuimiltí laistigh de shloinne a dheighilt. Dáiltear `LISTEN`/`UNLISTEN`/`NOTIFY` trí thábla éisteachta seisiúin na hinne. Aisghabhann `take_notification_li()` fógraí agus seolann iad. Ní sheoltar `NOTIFY` ach nuair a chomhlíontar an t-iontas. Má dhíghairtear nó má theipeann ar an abairt, díbrítear na nithe atá fós le déileáil. Úsáideann `rls_visible(table, cmd, ...)` `RlsPolicy`/`RlsPlan` chun infheictheacht na línte a chinneadh.

## Topolaíocht agus múchadh

Roghnaíonn `new()` croí trí `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Nuair nach bhfuil `pin_cpu_li` folamh, úsáidtear `Placement::PinList`. Má dhiúltaitheann an coinnéall teoranta an ceangal CPU, coinnítear an croí roghnaithe agus cláraítear log rabhaidh soiléir.

Úsáideann `run_topology()` `hio::run_each` chun na `N + 1` snáithe cheangailte iarbhír a thosú. Glaoitear `pin_verify` laistigh de gach snáithe. Bailíonn an croí Infra `CoreState` ó gach croí oibre, tugann sé na deiridh glactha a scoiltear ó `ChangeWatcher` chuig na croíthe oibre comhfhreagracha, críochnaíonn sé na sleamhnáin bhileáilte, agus cuireann sé pointí sábháilteachta GC chun cinn ar an bhfíorchlár. Tógann gach croí oibre a innill féin agus rithíonn sé an timthriall oibre a sholáthraíonn an gairmitheoir.

Tá úinéaracht eisiach leis an gcroí Infra ar an bpíopaí CDC clár ordaithe, ar chomhordú GC agus ar shocrú cuntas. Ní chomhroinntear stádas gnó in-scríobha idir na croíthe oibre. Prójseálann `CdcPipeline` na hathruithe a chomhlíontar mar iontrálacha dlútha `InvalidationKey`. De réir ord comhlíonadh, dáilann `ChangeWatcher` na hiontrálacha ar phróiseálaithe bailbhe na gclár, eagraíochtaí, AutoID agus páirtí gach croí oibre. Nuair a bhíonn ciseán ciorclach croí oibre lán, comhcheanglaítear na nuashonruithe ina n-aon fhógra bailbhe iomláine agus seoltar iad tar éis an athchóirithe, gan iad a chailleadh go ciúin. Comhroinneann an t-asambláin aonasnáithithe ionsúil an deireadh `ChangeWatcher` céanna le `run_topology`.

Is comhartha adamhach ar leibhéal próisis é slat aonar. Má cruthaítear dara sampla sa phróiseas céanna, aisghairtear `Error::DuplicateInstance`. Nuair a scaoiltear an chéad shampla, baintear an comhartha freisin. Múchann `shutdown()` an glacadh tascanna agus scaoileann sé an comhartha, gan aon láimhseáil fágtha.
