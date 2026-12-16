# anydb

`anydb` anydb-rako motor integratua da: prozesu berean "Infra/CDC/GC nukleo bat + N SQL langile-nukleo" osatzen ditu, katalogoa, exekutorea eta TiKV bezeroa zuzenean deituz, PostgreSQL Wire-en kodetzea/deskodetzea saihestuz.

Arazo bi mota konpontzen ditu:

- Aplikazioek edo testek prozesu berean organitzatuko anitzeko SQL motor benetako bat exekutatu behar dute, sare- edo protokolo-gainkarga gabe;
- `anydbd` demonioak berrerabilgarria den runtime-oinarria behar du: nukleoak hautatzea, lotzea, nukleo arteko baliogabetze-iragazketa, fakturazio-agregazioa eta itxiere leuna, dena hemen zentralizatuta.

## Abiarazpen azkarra

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Infra nukleo 1 gehitzen du, guztira 3 nukleo
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance`-ek hari bakoitzeko instantzia-banaketa bakarra du. Sorkuntza bikoitzak `Error::DuplicateInstance` itzultzen du; lehen instantzia bota ondoren, berriro sortu daiteke.

## Nukleo motak

- `AnyDbInstance`: Infra nukleoa eta `worker_core_cnt` langile-nukleoak ditu; nukleoak hautatzeko, CDC baliogabetze-iragazketa ordenatua egiteko, fakturaziorako eta kontrol-ilarak kudeatzeko arduraduna da.
- `SessionHandle`: `!Send` SQL eskubide integratua da, uneko reactorrean lotuta. Esaldiak `anydb_parser -> anydb_plan -> anydb_exec` bidez exekutatzen dira; taula birtualak `anydb_sysview`-ek sintetizatzen ditu, eta `EXPLAIN` `anydb_gen`-ek errendatzen du. Taula anitzeko JOINa, `WHERE`, agregazioa, leiho-funtzioak, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transakzio esplizituak eta protokolo-parametro hedatuak onartzen ditu.
- `PgOrgAuth`: `OrgPlane`-n oinarritutako saio-hasieraren ebazpena eta konexioaren onarpena; TLS SNI, `org` parametroa, `user@org` eta org lehenetsiaren arabera bideratzen du, eta konexio-mugak org/datu-basea/rol mailetan ezartzen ditu `SYS_CONN_LEASE` bidez.
- `EmbedSqlSession`: `SqlSessionSpi` inplementatzen du, `pg/server`-ek PG Wire konexioen bidez zuzenean gidatu ahal izan dezan.
- `EmbedReplBackend`: `pg/repl`-eko `ReplBackend` inplementatzen du; slotek eta snapshot-aren ur-markak Percolator transakzio optimistak erabiltzen dituzte konpara-eta-put atomikoetarako, eta aldaketa-fluxua keyspace beraren CDC-tik dator.
- `UsageFlushMsg`: langile-nukleotik Infra nukleora `hio::chan` bidez bidalitako `Copy` fakturazio-txanpona.

## Ezaugarri-ateak

`pg` ezaugarriak SQLen exekuzio-kate osoa, Tier-2, testu osoaren bilaketa eta partizio-ahalmenak aktibatzen ditu, `sql/*`, `anydb_fts` eta `anydb_partition` bezalako mendekotasunak sartzen dituela; `mariadb`, `oracle` eta `valkey`ek, gaur egun, beren `EngineModuleSpi` deskribatzaileak soilik erregistratzen dituzte, SQL stack-a sartu gabe.

PostgreSQLez kanpoko motor bakarra behar denean, erabili `--no-default-features --features valkey` (edo `mariadb`, `oracle`): orduan, geruza integratuak konfigurazioa, moduluen deskribatzaileak, exekuzio-denborako neurriak eta fakturazio-tarteak baino ez ditu eskaintzen; `AnyDbInstance` eta `EmbedSqlSession` bezalako SQL motak, berriz, konpilaziotan kanpo geratzen dira.

## Konfigurazioa

`AnyDbConfig`-ek keyspace-a, nukleo-hautaketa, work_mem, TiKV 9 doikuntzak, gRPC konpresioa, AutoID cache-a, TLS, fakturazio-flush-a eta cold-tier-erako ordezkoak hartzen ditu barne. `pd_endpoint_li` hutsik dagoenean, prozesu-barreko klaster simulatu determinista bat erabiltzen da; hutsik ez dagoenean, PD-ra konektatzen da, keyspace-a ebazten edo sortzen du, biltegiak aurkitzen ditu eta benetako TiKV bezero bat ezartzen du.

`tls_mode_explicit`-ek erregistratzen du modua operadoreak berariaz zehaztu zuela ala ez: ziurtagiriak daudenean, soilik ondorioztatutako modua igotzen da `allow` mailara; berariaz `disabled`-a, berriz, aldatu gabe geratzen da. `auto_create_keyspace`-ek kontrolatzen du keyspace-a sortu behar den ala ez, falta denean.

Muga nagusiak:

- `default_org_timeout`-ak `CREATE ORG` sortzeko uneko txantiloi gisa bakarrik balio du; `0` balio lehenetsiak ez dagoela mugarik esan nahi du. Exekuzio-denboran ez dago denbora-mugaren goi-muga globalik.
- Saioaren denbora-muga org-, datu-base-, rola- eta saio-mailen artean zero ez den gutxieneko balioa hartuz zehazten da; `SET ... = 0` edo gehiegizko balio batek ezin du goi-mailako zero ez den muga gainidatzi.
- `autoid`-en balio lehenetsiak: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store`-k `None` du balio lehenetsi gisa.

## Esaldiak exekutatzearen semantika

- A `SimpleQuery` batek agindutza anitz izan ditzake: `execute_simple`-k parseatzaileak emandako mugen arabera banaka exekutatzen ditu, agindu bakoitzaren irteera itzultzen du, eta lehen porrotasunean gelditzen da. Transakzio esplikitu batean porrotasunak transakzio unikoarek rollback-a egitea eragin du eta `Failed` estatuan sartzen du. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT`-k transakzio unikoan savepoint sakonera mantentzen dute; transakzio batetik kanpo erabiltzeak `25P01` itzultzen du. `BEGIN ISOLATION LEVEL ...`-k eskatutako isolazio mailan hasten du transakzioa; transakzio serializagarrietako write-skew commit unean predicate egiaztapen bidez baztertzen da eta `40001` itzultzen du.
- Portal zaindariak lehenengo `Execute`-an materializatzen eta cache-ean gordetzen ditu lerro guztiak; `Execute` jarraikoenek offset-arekin zatitzen dute soilik eta ez dute DML berriz exekutatzen. Timeout-ak binding aurretik egiaztatzen dira.
- Datuen aldaketarako CTE-ek lehenengo `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` exekutatzen dute, itzultzen dituen lerroak `VALUES` er
- SQL cursorak transakzio baten barruan materializatzen dira `DECLARE ... CURSOR FOR` bidez. `FETCH`/`MOVE`-k `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` eta `BACKWARD` euskarri dute. `CLOSE`-k cursor bat edo cursor guztiak ixten ditu. Ez mantendutako cursorak commit edo rollback unean ixten dira. `WITH HOLD`-k `0A000` itzultzen du.
- `now()` eta `current_timestamp` bezalako agindu-denbora markak koherenteak dira agindu bere barruko ilara eta adierazpen guztietan.
- `RETURNING` gabe dagoen DML-ak oraindik ere `INSERT 0 N`, `UPDATE N` eta `DELETE N` sortzen ditu, eragindako ilara kopuruaren arabera.
- `ON CONFLICT DO UPDATE`-k gatazkako ilarako `SET` zutabeak baino ez ditu ordezkatzen. `EXCLUDED` eta taula helburuko zutabeak adierazpenetan parte har dezakete. `anydb.on_conflict_defer_autoid` aktibatuta dagoenean, AutoID esleitu aurretik lehenik identifikatzen dira primariako-klavearen eta indize bereizien gatazkak. Idazteko porrotasunak azken AutoID esleipena erretiratzen du. Agindu berean gatazka-helburu berean bigarren aldiz ukitzeak `21000` itzultzen du. `DO UPDATE`, `DO SELECT` eta `MERGE` bakoitzak bere PostgreSQL-jatorrizko errore-mezuak daramatzat.

## Tier-2 gaitasunak

`SessionHandle`-k estentsio-agindu multzo bat prozesatzen du plangailuaren aurretik:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` eta parametrorik gabeko `SELECT func()` `anydb_plpgsql`-k konpilatu eta exekutatzen ditu. Gaur egungo ostalariak kontrol-fluxua, esleipenak, `RAISE` eta adierazpenak baino ez ditu exekutatzen. Funtzio baten gorputzean sartutako SQLk `0A000` itzultzen du.
- `CREATE TRIGGER`/`DROP TRIGGER`-k `anydb_trigger`-rako deskribatzaileak erregistratzen ditu. `INSERT`/`UPDATE`/`DELETE` aurretik eta ondoren, eskaera-mailako `BEFORE`/`AFTER` trigerrek behin pizten dira gertaera bakoitzeko. Galdera-protokolo sinpleak eta hedatuek triger-bide bera partekatzen dute. Errenkada-mailako eta trantsizio-taulako trigerrek oraindik exekutzailearen errenkada-pipelinea behar dute.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n`-k `anydb_partition` direktorio bat sortzen du. `partition_for(table, key)`-k bat datorren partizio fisikoa itzultzen du.
- `to_tsvector(...) @@ to_tsquery(...)` zuzenean ebaluatzen du `anydb_fts`-k. Parametroak goi-mailako konkak bereizten ditu. Kaden barruko konkak ez dira bereizten. `LISTEN`/`UNLISTEN`/`NOTIFY` motorraren saioaren entzute-taularen bidez bidaltzen dira. `take_notification_li()`-k jakinarazpenak lortu eta entregatzen ditu. `NOTIFY` transakzioaren konmituan bakarrik entregatzen da. Zain dauden elementuak baztertzen dira rollbackean edo eskaeraren hutsegitean. `rls_visible(table, cmd, ...)`-k errenkaden ikusgarritasuna zehazten du `RlsPolicy`/`RlsPlan` erabiliz.

## Topologia eta itzalpena

`new()`-k nukleo bat aukeratzen du `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` bidez. `pin_cpu_li` ez-hutsa denean, `Placement::PinList` erabiltzen da. CPUarekin lotzea kontainer mugatu batean baztertzen bada, aukeratutako nukleoa mantentzen da eta ohartarazpen esplizitu bakarra erregistratzen da.

`run_topology()`-k `hio::run_each` erabiltzen du benetako `N + 1` lotutako hariak abiarazteko. Hari bakoitzak barnean `pin_verify` deitzen du. Infra nukleoa `CoreState` biltzen du langile-nukleo guztietatik, `ChangeWatcher`-tik bereizitako jasotze-azpimarrak langile-nukleo dagokizenei ematen dizkie, fakturazio-tarteak amaitzen ditu eta GC puntu seguruak aurrera eramaten ditu benetako klustean. Langile-nukleo bakoitzak bere motorra eraikitzen du eta deitzaileak emandako lan-zikloa exekutatzen du.

Infra nuklearrak esklusiboki kudeatzen ditu ordenatutako katalogo CDC linealitatea, GC koordinazioa eta fakturazioaren azken fasea. Langile-nukleoek ez dute idazteko moduko negozio-egoerarik partekatzen. `CdcPipeline`-k konprometitutako aldaketak `InvalidationKey` sarrera trinkotuetan proiektatzen ditu. `ChangeWatcher`-k konpromisoaren ordenan banatzen ditu aldaketa horiek langile-nukleo bakoitzaren katalogoaren, erakundeen, AutoIDaren eta partizioen baliogabetze-kudeatzaileetara. Langile-nukleo baten eraztun-ilara beteta dagoenean, eguneratzeak baliogabetze oso bakarrean biltzen dira eta berreskuratzearen ondoren banatzen dira, isil-isilik galderik gerta gabe. Txertatutako hari bakarreko muntaketak eta `run_topology`-k `ChangeWatcher`-ren amaiera-puntu berberak partekatzen dituzte.

Singletonaren slota prozesu-mailako atomo-bandera bat da. Prozesu berean bigarren instancia bat sortzean, `Error::DuplicateInstance` itzultzen da. Lehen instancia suntsitu ondoren, bandera askatzen da. `shutdown()`-ek lanak onartzeari uzten dio eta bandera askatzen du. Ez da inolako erreferentzia hondarrik sortzen.
