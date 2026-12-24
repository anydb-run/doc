# anydb

`anydb` anydb-ren motor integratuko crate bat da: prozesuaren barruan «Infra/CDC/GC nukleo bat + N SQL lan-nuklo» osatzen ditu, eta zuzenean deitzen die direktoriari, exekutzaileari eta TiKV bezeroari, PostgreSQL Wire-ren kodetzea/deskodetzea saihestuz.

Arazo bi mota konpontzen ditu:

- Aplikazioek edo testek prozesu berean SQL motor multitenante benetan bat exekutatu behar dute, sare- edo protokolo-gasturik gabe;
- `anydbd` atzerrariak berrerabilgarria den runtime-oinarri bat behar du: nukleoak hautatzea, lotzea, nukleo arteko hutsegiteak zabaltzea, fakturazioa bateratzea eta itzalpen garbia, dena hemen biltzen da.

## Hasiera azkarra

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Gehitu 1 Infra nukleo, guztira 3 nuklo
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance`-ek hari bakoitzeko instantezia-zirrikitu bakarra du. Berriro sortzeak `Error::DuplicateInstance` itzuliko du; lehenengo instantezia askatu ondoren soilik sor daiteke berriro.

## Nukleo motak

- `AnyDbInstance`: Infra nuklo bat eta `worker_core_cnt` lan-nuklo ditu; nukleoak hautatzeko, CDC hutsegiteak ordenan zabaltzeko, fakturaziorako eta kontrol-ilarak kudeatzeko arduraduna da.
- `SessionHandle`: uneko Reactor-arekin lotutako `!Send` SQL helduleku integratua. Esaldiak `anydb_parser -> anydb_plan -> anydb_exec` bidez exekutatzen dira; taula birtualak `anydb_sysview`-ek sintetizatzen ditu, eta `EXPLAIN` `anydb_gen`-ek errenderizatzen du. Taula anitzeko JOINak, `WHERE`, agregazioa, leiho-funtzioak, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transakzio argiak eta protokolo-hedapeneko parametroak onartzen ditu.
- `PgOrgAuth`: `OrgPlane`-n oinarritutako saio-hasieraren analisia eta konexioaren onarpena; TLS SNIaren, `org` parametroaren, `user@org`-ren eta helburu-lehenetsiaren ordenan bideratzen ditu konexioak, eta `SYS_CONN_LEASE` bidez konexio-mugak nahitaez ezartzen ditu helburuaren/datu-basearen/erabiltzaile-rolaren mailan.
- `EmbedSqlSession`: `SqlSessionSpi` inplementatzen du, `pg/server`-ek PG Wire bidez gidariarekin zuzenean konektatu ahal izan dezan.
- `EmbedReplBackend`: `pg/repl`-eko `ReplBackend` inplementatzen du; zirrikituak eta instantzia-puntuak Percolator transakzio optimistaren bidez konparatu eta ordezkatzen dira atomikoki (CAS), eta aldaketa-fluxua giltza-espazio bereko CDC-etik dator.
- `UsageFlushMsg`: lan-nukleok `hio::chan` bidez Infra nukloari bidaltzen dioten `Copy` fakturazioko zatiki bat da.

## Ezaugarrien etengailuak

`pg` ezaugarriak SQL exekuzio-kate osoa, Tier-2, testu-osoko bilaketa eta partizionamendua aktiba ditzake, eta `sql/*`, `anydb_fts` eta `anydb_partition` bezalako mendekotasunak sartzen ditu; `mariadb`, `oracle` eta `valkey`, berriz, une honetan beren `EngineModuleSpi` deskribatzaileak soilik erregistratzen dituzte, eta ez dute SQL stackik sartzen.

PostgreSQL-ek kanpoko motorra besterik ez behar denean, erabili `--no-default-features --features valkey` (edo `mariadb`, `oracle`): kasu horretan, geruza integratuak konfigurazioa, moduluen deskribatzaileak, runtimen neurketak eta fakturazioko zatikiak soilik eskaintzen ditu; `AnyDbInstance` eta `EmbedSqlSession` bezalako SQL motak ez dira konpilatuko.

## Konfigurazioa

`AnyDbConfig`-ek giltza-espazioa, nuklo-hautaketa, lan-memoria, TiKV 9 optimizazioa, gRPC konpresioa, AutoID cachea, TLS, fakturazioen garbiketa eta hotz-biltegirako zirrikituak hartzen ditu barne. `pd_endpoint_li` hutsik badago, prozesu barruko kluster simulazio determinista erabiliko da; hutsik ez badago, PD-rekin konektatuko du, giltza-espazioa analisatuko edo sortuko du, biltegizaleak aurkituko ditu eta TiKV bezero benetako bat eratuko du.

`tls_mode_explicit` erabiltzen da modu hori operadoreak argi esan duen ala ez erregistratzeko: ziurtagiriak eskuragarri daudenean, modu ondorioztatua soilik igotzen da `allow` mailara; argi esandako `disabled` modua, berriz, aldatu gabe geratzen da. `auto_create_keyspace` erabiltzen da giltza-espaziorik ez dagoenean automatikoki sortu behar den kontrolatzeko.

Giltza-murrizketak:

- `default_org_timeout` `CREATE ORG` bidez sortzean erabiltzen da eredugisa soilik; `0` balio lehenetsiak mugarik ez duela adierazten. Runtimean ez dago denboraldi globalaren goren-muga gogorrik.
- Saioaren denboraldia organizazioaren, datu-basearen, erabiltzaile-rolaren eta saioaren mailako balio ez-zeroetako txikienak zehazten du; `SET ... = 0` edo balio handiegiek ezin dute maila goreneko ez-zero muga gainidatzi.
- `autoid`-en balio lehenetsiak: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` lehenetsiz `None` da.

## Esaldiak exekutatzearen semantika

- `SimpleQuery`-k esaldi anitz har ditzake: `execute_simple`-k esaldi horiek analisatzaileak emandako mugen arabera banan-banan exekutatzen ditu, esaldi bakoitzaren irteera itzuliz eta lehenengo hutsaldian geldituz. Transakzio argi baten barruko hutsaldi batek uneko transakzioa atzera egiten du eta `Failed` egoerara igarotzen du. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT`-ek uneko transakzioaren barruan gordeleku-sakonerari eusten diote; transakziorik gabeko testuinguruan erabiliz gero, `25P01` itzuliko dute. `BEGIN ISOLATION LEVEL ...`-ek transakzio bat hasten du eskatutako isolamendu-mailarekin; transakzio serializagarrietako idazte-desbideratzeak proposizio-balidazioaren bidez baztertzen dira commit egitean, eta `40001` itzultzen dute.
- Prozesatzeko zain dauden Portal-ak lehen `Execute` egitean materializatzen dituzte eta cachean gordetzen dituzte errenkada guztiak; hurrengo `Execute` deiak emaitzak desplazamenduaren arabera moztu besterik ez ditu egiten, eta ez ditu DMLak berriz exekutatzen. Denboraldiak lotu aurretik egiaztatzen dira.
- Datuen aldaketa-CTEk lehenik `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` exekutatzen du, itzultzen diren errenkadak `VALUES` erlazio gisa materializatzeko, eta gero esaldi nagusia exekutatzen du; `RETURNING`-rik gabeko aldaketa-CTEk ez dute onartzen. Transakzio inplizitu baten barruan, esaldi osoa transakzio berean commit egiten da.
- SQL kursorak `DECLARE ... CURSOR FOR` bidez materializatzen dira transakzioaren barruan. `FETCH`/`MOVE`-k `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` eta `BACKWARD` aukerak onartzen ditu. `CLOSE`-k kursor bakarra edo kursor guztiak ixten ditu. Edozein kursor ez dagoeneko helduta dagoenean, commit edo rollback egitean ixten da. `WITH HOLD`-k `0A000` itzultzen du.
- Esaldiaren zigilua (adibidez, `now()` eta `current_timestamp`) koherente mantentzen da esaldi bereko ildo eta espression guztien artean.
- `RETURNING` gabe dagoen DML-ak ere `INSERT 0 N`, `UPDATE N` eta `DELETE N` sortzen ditu, eragindako benetako ildoen arabera.
- `ON CONFLICT DO UPDATE`-k gatazkako ildoen balioak baino ez ditu `SET` klausulako zutabeetan idazten. `EXCLUDED`-ek eta helburuko taulako zutabeek espressionen kalkuluan parte har dezakete. `anydb.on_conflict_defer_autoid` aktibatuta dagoenean, lehenik giltza primariaren eta indize bakartuen gatazkak egiaztatzen dira, eta ondoren AutoID esleitzen da. Idazketa huts eginez gero, azken AutoID esleipena atzera egiten da. Agindu bere barruan gatazka-helburu bera bigarren aldiz ukitzean, `21000` itzultzen da. `DO UPDATE`, `DO SELECT` eta `MERGE` bakoitzak berezko PostgreSQL errore-mezuak dakartzate.

## Bigarren mailako gaitasunak

`SessionHandle`-k esaldi hedatu multzo bat prozesatzen du plangintza-eragilearen aurretik:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` eta parametrorik gabeko `SELECT func()` esaldiak `anydb_plpgsql`-k konpilatu eta exekutatzen ditu. Oraingo ostalariak kontrol-fluxua, esleipenak, `RAISE` eta espressionak baino ez ditu exekutatzen. Funtzioaren gorputzean txertatutako SQL-ak `0A000` itzuliko du.
- `CREATE TRIGGER`/`DROP TRIGGER`-k deskriptoreak erregistratzen ditu `anydb_trigger`-entzat. `INSERT`/`UPDATE`/`DELETE` aurretik eta ondoren, esaldi-mailako `BEFORE`/`AFTER` triggerrak gertaera bakoitzean behin aktibatzen dira. Kontsulta-protokolo sinpleak eta hedatuek triggerraren bide bera partekatzen dute. Ildo-mailako triggerrak eta trantsizio-taulako triggerrak oraindik exekutzailearen ildo-pipelinearen euskarria behar dute.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n`-k `anydb_partition` direktorio bat sortzen du. `partition_for(table, key)`-k bat datorren partizio fisikoa itzultzen du.
- `to_tsvector(...) @@ to_tsquery(...)` zuzenean ebaluatzen du `anydb_fts`-k. Parametroak goi-mailako konbak bereizten ditu; kate barruko konbak ez dira bereizketa-puntu gisa hartzen. `LISTEN`/`UNLISTEN`/`NOTIFY` motorraren saio-entzute-taularen bidez banatzen dira. `take_notification_li()`-k jakinarazpenak bilatu eta entregatzen ditu. `NOTIFY` transakzioa commit egin ondoren baino ez da entregatzen. Rollback edo esaldiaren huts eginaren ondoren, kudeatzeko zain dauden elementuak baztertzen dira. `rls_visible(table, cmd, ...)`-k `RlsPolicy`/`RlsPlan` erabiltzen ditu ildoen ikusgarritasuna zehazteko.

## Topologia eta ixketa

`new()`-k nukleo bat aukeratzen du `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` bidez. `pin_cpu_li` ez hutsa denean, `Placement::PinList` erabiltzen da. Kutsatutako kontainer batean CPUarekin lotzea ukatzen bada, aukeratutako nukleoa mantentzen da eta abisuko log-sarrera argi bat erregistratzen da.

`run_topology()`-k `hio::run_each` erabiltzen du benetako `N + 1` lotutako ildoak abiarazteko. Ildo bakoitzak bere barruan `pin_verify` deitzen du. Infra-nukleoak `CoreState` biltzen ditu lan-nukleo guztietatik, `ChangeWatcher`-k bereizitako jasotze-azpimugak lan-nukleo bakoitzari ematen dizkie, fakturazio-sliceak osatzen ditu eta benetako klusterraren GC segurtasun-puntuak aurrera eramaten ditu. Lan-nukleo bakoitzak bere motorra eraikitzen du eta deitzaileak eskainitako lan-zikloa exekutatzen du.

Infra-nukleoak exclusiboki kudeatzen ditu ordenatutako direktorioetako CDC pipelinea, GC koordinazioa eta fakturazioaren akaberak. Lan-nukleoen artean ez da idazteko moduko enpresa-egoerarik partekatzen. `CdcPipeline`-k commit egindako aldaketak `InvalidationKey` sarrera trinko gisa proiektatzen ditu. `ChangeWatcher`-k sarrerak commit-ordenan banatzen ditu lan-nukleo bakoitzeko direktorio, antolaketa, AutoID eta partizio-baliogabetze-prozesatzaileetara. Lan-nukleo baten ildo zirkularra betetzen denean, eguneratzeak baliogabetze-abisu oso bakar batean bateratzen dira, berreskuratzearen ondoren entregatzen dira, isilean galdu gabe. Txertatutako ildo bakarreko asmakuntzak eta `run_topology`-k `ChangeWatcher`-ren azpimuga bera partekatzen dute.

Slot bakarra prozesu-mailako atomo-seinale bat da. Prozesu berean bigarren instantzia sortzen denean, `Error::DuplicateInstance` itzuliko da. Lehenengo instantzia askatzean, seinalea ere desaktibatzen da. `shutdown()`-k zereginak jasotzeari uzten dio eta seinalea askatzen du, inolako helduleku geratzerik utzi gabe.
