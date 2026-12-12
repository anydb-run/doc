# anydb

`anydb` anydb-ren motor integratuko cratea da: prozesu barruan «Infra/CDC/GC nukleo bat + N SQL lan-nukleo» batzen ditu, catalog-a, exekutorea eta TiKV bezeroa zuzenean deituz, PostgreSQL Wire-en kodetzea eta deskodetzea saihestuz.

Bi arazo mota konpontzen ditu:

- Aplikazioek edo testek prozesu berean benetako hainbat-arburadun SQL motorra exekutatu behar dute, sare- eta protokolo-gasturik sartu gabe;
- `anydbd` atzerako prozesuak berrerabil dezakeen runtime-oinar

## Hasiera azkarra

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Gehitu beste Infra nukleo bat, guztira 3 nukleo
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance`-ek instance-bajet bakarra du uneko harrian. Berriro sortzean, `Error::DuplicateInstance` itzulten da; lehenengo instancea destrekatu ondoren, berriz sor daiteke.

## Motu nagusiak

- `AnyDbInstance`: Infra nukleoa eta `worker_core_cnt` lan-nukleo ditu; nukleoa aukeratzeko, CDC desaktibazioak ordenan zabaltzeko, fakturatzeko eta kontrol-ilarak kudeatzeko arduraduna da.
- `SessionHandle`: `!Send` ezaugarriko SQL eskutresun txertatua, uneko reactorrean lotuta. Esaldiak `anydb_parser -> anydb_plan -> anydb_exec` bidez exekutatzen dira; taula birtualak `anydb_sysview`-ek sintetizatzen ditu, eta `EXPLAIN` `anydb_gen`-ek errenderizatzen du. Hainbat taularen JOINak, `WHERE`, agregazioak, leiho-funtzioak, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transakzio argiak eta protokolo-hedapeneko parametroak onartzen ditu.
- `PgTenantAuth`: `TenantPlane`-n oinarritutako saioa hasteko analisia eta konexioaren sarrera-kontrola; TLS SNI, `tenant` parametroa, `user@tenant` eta helburu lehenetsiaren arabera bideratzen du, eta `SYS_CONN_LEASE` bidez konexio-kopuruaren muga ezartzen du helburuaren, datu-basearen eta erabiltzaile-roloaren hiru mailatan.
- `EmbedSqlSession`: `SqlSessionSpi` inplementatzen du, `pg/server`-ek PG Wire konexioetan zuzenean gidatu ahal izan dezan.
- `EmbedReplBackend`: `pg/repl`-eko `ReplBackend` inplementatzen du; bajeteak eta snapshot-maila Percolator transakzio optimistaren bidez compare-and-put atomikoan jartzen dira, eta aldaketen fluxua keyspace bereko CDC-etik dator.
- `UsageFlushMsg`: `Copy`-ren fakturazio-xerra; `hio::chan` bidez lan-nukleotik Infra nukleora bidaltzen da.

## Ezaugarrien kontrola

`pg` ezaugarriak SQL exekuzio-kate osoa, Tier-2, testu-osoko bilaketa eta partizionamendu-ahalmena aktibatzen ditu, eta `sql/*`, `anydb_fts` eta `anydb_partition` bezalako mendekotasunak ekartzen ditu; `mariadb`, `oracle` eta `valkey`-k, gaur egun, beren `EngineModuleSpi` deskribatzaileak baino ez dituzte erregistratzen, eta ez dute SQL pila sartzen.

PostgreSQL ez den motorra bakarrik behar denean, `--no-default-features --features valkey` (edo `mariadb`, `oracle`) erabil daiteke: txertatutako geruzak konfigurazioa, moduluen deskribapenak, exekuzio-denborako neurketak eta fakturazio-xerrak baino ez ditu agerian jartzen; `AnyDbInstance`, `EmbedSqlSession` eta antzeko SQL motak ez dira konpilazioan sartzen.

## Konfigurazioa

`AnyDbConfig`-ek keyspace-a, nukleo-aukeraketa, work_mem, TiKV 9 optimizazioa, gRPC konpresioa, AutoID cache-a, TLS, fakturazio-flush-a eta hot-storage-arentzako markatzailea estaltzen ditu. `pd_endpoint_li` hutsik badago, prozesu barruko mock klaster determinista erabiltzen da; bestela, PD-rekin konektatzen da, keyspace-a analisatzen edo sortzen du, store-ak aurkitzen ditu eta benetako TiKV bezeroa sortzen du.

`tls_mode_explicit`-ek erregistratzen du modua operadoreak argi eman duen ala ez: inferitutako modua soilik igotzen da `allow`-ra ziurtagiri guztiak daudenean; argi ezarritako `disabled`-ek bere balioa mantentzen du. `auto_create_keyspace`-k kontrolatzen du keyspace-a falta denean sortu behar den ala ez.

Mugaketa nagusiak:

- `default_tenant_timeout` `CREATE TENANT`-ren sorrera-etaparako eredua baino ez da; balio lehenetsia `0` denez, ez dago mugarik. Exekuzio-denboran ez dago denbora-muga global gogorrik.
- Saioaren denbora-muga helburuaren, datu-basearen, erabiltzaile-roloaren eta saioaren lau mailatan hartzen da, balio ez-nuluen minimoa aukeratuz. `SET ... = 0` edo balio oso handiek ezin dute goiko mailako muga ez-nulua gainditu.
- `autoid`-ek balio lehenetsi hauek ditu: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` eta `max_step_i32 = 4096`.
- `cold_store`-ek `None` du balio lehenetsi gisa.

## Esaldien exekuzio-semantika

- `SimpleQuery` batek hainbat esaldi izan ditzake: `execute_simple`-k analisatzaileak adierazitako esaldi-mugen arabera exekutatzen ditu banan-banan, esaldi bakoitzaren irteera itzultzen du, eta lehenengo hutsaldian gelditzen da. Transakzio argi batean gertatutako hutsaldi batek uneko transakzioa atzera egiten du eta `Failed` egoerara sartzen du. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT`-ek uneko transakzio barruko gordeleku-sakonerari eusten diote; transakzioan kanpo erabiltzean, `25P01` itzultzen da. `BEGIN ISOLATION LEVEL ...`-k transakzioa hasten du eskatutako isolamendu-mailarekin; transakzio serializatuetako idazketa-biasketa commit egitean predikatu-baliatzearen bidez ukatzen da, eta `40001` itzultzen da.
- Atzera utzitako Portal batek lehen `Execute`-an lerro guztiak materializatzen eta cache-an gordetzen ditu; hurrengo `Execute`-ek desplazamenduaren arabera xerrak baino ez ditu hartzen, eta ez du DML-a berriz exekutatzen. Denbora-muga lotu aurretik egiaztatzen da.
- Datua aldatzen duten CTE-ek lehenik `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` exekutatzen dute, itzultzen diren lerroak `VALUES` erlazio gisa materializatu ondoren esaldi nagusia exekutatzen dute; ez dute `RETURNING`-rik gabeko CTE aldatzaileak onartzen. Transakzio inplizitu batean, esaldi osoa transakzio berean commit egiten da.
- SQL kurtsoreak `DECLARE ... CURSOR FOR` bidez materializatzen dira transakzioaren barruan; `FETCH`/`MOVE`-k `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` eta `BACKWARD` onartzen ditu; `CLOSE`-k kurtsor bat edo guztiak ixten ditu; commit edo rollback egitean, jabeik gabeko kurtsoreak ixten dira; `WITH HOLD`-k `0A000` itzultzen du.
- `now()`, `current_timestamp` eta antzeko esamolde-orduak esamolde bereko lerro eta adierazpen guztien artean koherente mantentzen dira.
- `RETURNING`-rik gabeko DML-ek, eragindako benetako lerro-kopuruaren arabera, `INSERT 0 N`, `UPDATE N` eta `DELETE N` sortzen ditu oraindik.
- `ON CONFLICT DO UPDATE`-k, gatazkan dagoen lerrotik abiatuta, `SET`-eko zutabeak soilik gainidazten ditu; `EXCLUDED`-ek eta helburuko taulako zutabeek batera parte har dezakete adierazpenean; `anydb.on_conflict_defer_autoid` aktibatuta badago, lehenik giltza primariaren eta indize bereizien gatazkak hautematen dira eta gero AutoID esleitzen da; idazketak huts eginez gero, azken esleipena atzerantzera egiten da. Agindu bere barruan gatazka-helburu bera bigarren aldiz aurkitzean `21000` itzultzen da; `DO UPDATE`-k, `DO SELECT`-ek eta `MERGE`-k PostgreSQL-ko jatorrizko mezuaren oharra dakarte bakoitzak.

## Tier-2 gaitasunak

`SessionHandle`-k esamolde hedatu sorta bat prozesatzen du planifikatzailearen aurretik:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` eta parametrorik gabeko `SELECT func()` esamoldeak `anydb_plpgsql`-k konpilatu eta exekutatzen ditu. Oinarrizko etxejabeak kontrol-fluxua, esleipenak, `RAISE` eta adierazpenak baino ez ditu exekutatzen; funtzioaren gorputzean txertatutako SQL-ek `0A000` itzultzen du.
- `CREATE TRIGGER` / `DROP TRIGGER`-ek `anydb_trigger`-ren deskribatzaileak erregistratzen dituzte; `INSERT`/`UPDATE`/`DELETE`-en aurretik eta ondoren, gertaera bakoitzak behin aktibatzen ditu esamolde-mailako `BEFORE`/`AFTER` triggerrak; kontsulta sinpleek eta hedatutako kontsulta-prototsoek triggerrak bideratzeko bide bera erabiltzen dute; lerro-mailako eta transition table triggerrak, ordea, exekutzailearen lerro-pipelinea behar dute.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n`-k `anydb_partition` katalogoa sortzen du, eta `partition_for(table, key)`-k baliatutako partizio fisikoa itzultzen du.
- `to_tsvector(...) @@ to_tsquery(...)` zuzenean ebaluatzen du `anydb_fts`-k; parametroak goi-mailako konkak bereizten ditu, eta kate barruko konkak ez dira bereizten; `LISTEN`/`UNLISTEN`/`NOTIFY` motorraren barruko saio-entzule-taularen bidez banatzen dira, eta `take_notification_li()`-k hartu eta entregatzen ditu. `NOTIFY` transakzioa commit egitean baino ez da entregatzen; rollback edo esamoldearen hutsak behin-behineko elementuak baztertzen ditu. `rls_visible(table, cmd, ...)`-k `RlsPolicy`/`RlsPlan` erabiltzen ditu lerroen ikusgarritasuna zehazteko.

## Topologia eta itxitura

`new()`-k `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` bidez aukeratzen du nukleoa; `pin_cpu_li` hutsa ez bada, `Placement::PinList` erabiltzen da. CPUarekin lotzea debekatzen duten edukiontzi mugatuek aukeratutako nukleoa mantentzen dute eta ohartarazpen argi bakarra erregistratzen dute.

`run_topology()`-k `hio::run_each` erabiltzen du `N + 1` lotutako hari benetakoak abiarazteko: hari bakoitzak bere barruan `pin_verify` deitzen du; Infra nukleoak lan-nukleo bakoitzaren `CoreState` biltzen du, `ChangeWatcher`-k bereizitako jasotze-azpimugak lan-nukleo dagokienari ematen dizkio, fakturazio-sliceak trinkotzen ditu, eta benetako klusterraren GC segurtasun-puntuak aurrera eramaten ditu. Lan-nukleo bakoitzak bere motorra sortzen du eta deitzaileak eskainitako lan-zikloa exekutatzen du.

Infra nukleoak katalogo CDC pipeline ordenatua, GC koordinazioa eta fakturazio-trinkotzea esklusiboki ditu; lan-nukleoen artean ez da idazteko aukera duten zerbitzu-egoera partekatzen. `CdcPipeline`-k commit egindako aldaketak `InvalidationKey` trinkoetan proiektatzen ditu; `ChangeWatcher`-k commit-ordenan banatzen ditu lan-nukleo bakoitzeko katalogo, inquilino, AutoID eta partizio baliogabetze-prozesatzaileetara; lan-nukleoaren ildo zirkularra betetzen denean, baliogabetze oso bakar batean bateratzen da, suspertzeari dagokionean entregatzen da, paketerik isilean galdu gabe. Hari bakarreko txertatutako muntaketa eta `run_topology`-k `ChangeWatcher`-ren azpimugen multzo bera erabiltzen dute.

Slot bakartua prozesu-mailako marko atomikoa da: prozesu bereko bigarren instanciak `Error::DuplicateInstance` itzultzen du, eta lehenengo instanciaren sunkiritza ondoren askatzen da. `shutdown()`-k lanak jasotzeari uzten dio eta marko hori askatzen du; ez du eskuizabalerik geratzen.
