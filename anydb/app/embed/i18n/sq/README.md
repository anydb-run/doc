# anydb

`anydb` është kabineti i motorit të integruar për anydb: ai bashkon “një bërthamë Infra/CDC/GC + N bërthama punëtore SQL” brenda të njëjtit proces, duke thirrur drejtpërdrejt katalogun, ekzekutuesin dhe klientin TiKV, duke anashkaluar kodimin/dekodimin e PostgreSQL Wire.

Ai përballon dy kategori problemesh:

- Aplikacionet ose testet duhet të ekzekutojnë një motor SQL real me shumë organizata në të njëjtin proces, pa shkaktuar barrë shtesë rrjeti ose protokoli;
- Daemon-i `anydbd` ka nevojë për një substrat të përdorshëm runtime: zgjedhja e bërthamave, lidhja, transmetimi i pavlefshmërisë ndërbërthamore, agregimi i faturimit dhe mbyllja e rrjedhshme qendërizohen të gjitha këtu.

## Fillim i shpejtë

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // shton 1 bërthamë Infra, gjithsej 3 bërthama
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ka vetëm një slot instance për çdo thread. Krijimi i dyfishuar kthen `Error::DuplicateInstance`; instance-ja mund të krijohet përsëri pasi ajo e parë të hiqet.

## Llojet e bërthamave

- `AnyDbInstance`: zotëron bërthamën Infra dhe `worker_core_cnt` bërthama punëtore; përgjegjëse për zgjedhjen e bërthamave, transmetimin e renditur të pavlefshmërisë CDC, faturimin dhe radhët e kontrollit.
- `SessionHandle`: një dorezë SQL e integruar `!Send`, e lidhur me reaktorin aktual. Deklaratat ekzekutohen përmes `anydb_parser -> anydb_plan -> anydb_exec`; tabelat virtuale sintezohen nga `anydb_sysview`, ndërsa `EXPLAIN` paraqitet nga `anydb_gen`. Mbështet JOIN me shumë tabela, `WHERE`, agregimin, funksionet dritare, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaksionet e qarta dhe parametrat e zgjeruar të protokollit.
- `PgOrgAuth`: zgjidhja e identifikimit dhe pranimi i lidhjeve bazuar në `OrgPlane`, me rrugëtim sipas rendit TLS SNI, parametrit `org`, `user@org` dhe organizatës parazgjedhëse, si dhe zbatimi i kufizimeve të lidhjeve në nivelet e organizatës/databazës/rolit përmes `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementon `SqlSessionSpi`, duke lejuar që `pg/server` ta drejtojë drejtpërdrejt përmes lidhjeve PG Wire.
- `EmbedReplBackend`: implementon `ReplBackend` nga `pg/repl`; slot-et dhe shenjat e ujit të snapshot-it përdorin transaksione Percolator optimiste për compare-and-put atomik, me rrjedhën e ndryshimeve të marrë nga CDC i të njëjtit keyspace.
- `UsageFlushMsg`: një copë faturimi `Copy` e dërguar nga bërthamat punëtore te bërthama Infra përmes `hio::chan`.

## Portat e veçorive

Veçoria `pg` aktivizon zinxhirin e plotë të ekzekutimit SQL, Tier-2, kërkimin e plotë të tekstit dhe aftësitë e ndarjes, duke tërhequr varësi si `sql/*`, `anydb_fts` dhe `anydb_partition`; `mariadb`, `oracle` dhe `valkey` aktualisht regjistrojnë vetëm përshkruesit e tyre përkatës `EngineModuleSpi`, pa tërhequr shtresën SQL.

Kur nevojitet vetëm një motor që nuk është PostgreSQL, përdorni `--no-default-features --features valkey` (ose `mariadb`, `oracle`): shtresa e integruar atëherë ofron vetëm konfigurimin, përshkruesit e moduleve, metrikat e kohës së ekzekutimit dhe segmentet e faturimit, ndërsa llojet SQL si `AnyDbInstance` dhe `EmbedSqlSession` përjashtohen nga kompilimi.

## Konfigurimi

`AnyDbConfig` përfshin hapësirën e çelësave, përzgjedhjen e bërthamave, work_mem, rregullimin e TiKV 9, kompresimin gRPC, keshën AutoID, TLS, spastrimin e faturimit dhe mbajtësit e vendit për shtresën e ftohtë. Kur `pd_endpoint_li` është bosh, përdoret një klaster mock determinist brenda procesit; kur nuk është bosh, lidhet me PD-në, zgjidh ose krijon hapësirën e çelësave, zbulon magazinat dhe krijon një klient real TiKV.

`tls_mode_explicit` regjistron nëse mënyra është përcaktuar eksplicitisht nga operatori: vetëm një mënyrë e nxjerrur automatikisht promovohet në `allow` kur certifikatat janë të disponueshme, ndërsa një vlerë eksplicite `disabled` mbetet e pandryshuar. `auto_create_keyspace` kontrollon nëse hapësira e çelësave duhet të krijohet kur mungon.

Kufizimet kryesore:

- `default_org_timeout` është vetëm një model kohor i krijimit për `CREATE ORG`; vlera parazgjedhëse `0` do të thotë pa kufi. Nuk ka kufi absolut të përgjithshëm të kohepushimit në kohën e ekzekutimit.
- Kohepushimi i seancës përcaktohet duke marrë minimumin jo-zero nëpër nivelet e organizatës, bazës së të dhënave, rolit dhe seancës; `SET ... = 0` ose një vlerë e tepërt nuk mund të tejkalojë një kufi jo-zero të një niveli më të lartë.
- `autoid` vlerat parazgjedhëse: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` parazgjedh te `None`.

## Semantika e ekzekutimit të deklaratave

- Një `SimpleQuery` mund të përmbajë shumë deklaratë: `execute_simple` i ekzekuton ato një nga një në kufijtë që i ofron analizuesi, kthen dallgën e secilës deklaratë dhe ndalet te dështimi i parë. Një dështim brenda një transaksioni të shprehur e anullon transaksionin aktual dhe e kalon sistemin në gjendjen `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` ruajnë thellësinë e pikave të ruajtjes brenda transaksionit aktual; përdorimi i tyre jashtë një transaksioni kthen `25P01`. `BEGIN ISOLATION LEVEL ...` nis një transaksion me nivelin e kërkuar të izolimit; shkërdila shkrime në transaksionet e serializuara refuzohet gjatë komitimit nga validimi i predikateve dhe kthen `40001`.
- Një Portal i vënë në pritje i materializon dhe i ruan në keshë të gjitha rreshtat gjatë `Execute`-it të parë; thirrjet e mëvonshme të `Execute`-it vetëm bëjnë prerje sipas zhvendosjes dhe nuk i përsërisin operacionet DML. Kohëzgjatjet kontrollohen përpara lidhjes.
- CTE-të që modifikojnë të dhëna fillimisht ekzekutojnë `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, i materializojnë rreshtat e kthyer në një relacion `VALUES` dhe më pas ekzekutojnë deklaratën kryesore; CTE-të modifikuese pa `RETURNING` nuk mbështeten. Nën transaksionet e nënkuptuara, e gjithë deklarata komitet brenda të njëjtit transaksion.
- Kursorët SQL materializohen brenda një transaksioni përmes `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` mbështesin `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` dhe `BACKWARD`. `CLOSE` mbyll një kursor të vetëm ose të gjithë kursorët. Kursorët pa mbajtje mbyllen gjatë komitimit ose anullimit. `WITH HOLD` kthen `0A000`.
- Vulat kohore të deklaratave si `now()` dhe `current_timestamp` mbeten të koherente për të gjitha rreshtat dhe shprehjet brenda së njëjtës deklaratë.
- DML-ja pa `RETURNING` prapë gjeneron `INSERT 0 N`, `UPDATE N` dhe `DELETE N` bazuar në numrin real të rreshtave të prekura.
- `ON CONFLICT DO UPDATE` zëvendëson vetëm kolonat `SET` nga rreshti konfliktues. Si kolonat `EXCLUDED`, ashtu edhe kolonat e tabelës synuese mund të përfshihen në shprehje. Kur `anydb.on_conflict_defer_autoid` është aktivizuar, konfliktet e çelësit parësor dhe të indeksit unik zbulohen para se të caktohet AutoID. Një dështim shkrimi e anullon caktimin e fundit të AutoID-së. Një goditje e dytë në të njëjtin objekt konflikti brenda së njëjtës komandë kthen `21000`. `DO UPDATE`, `DO SELECT` dhe `MERGE` secili mban mesazhin e vet të gabimit nativ të PostgreSQL.

## Aftësi të nivelit të dytë

`SessionHandle` përpunon një grup deklaratash shtesë përpara planifikuesit:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` dhe `SELECT func()` pa parametra kompjilohen dhe ekzekutohen nga `anydb_plpgsql`. Hosti aktual ekzekuton vetëm rrjedhën e kontrollit, caktimet, `RAISE` dhe shprehjet. SQL-i i integruar në trupin e një funksioni kthen `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` regjistrojnë deskriptorë për `anydb_trigger`. Para dhe pas `INSERT`/`UPDATE`/`DELETE`, triggerat `BEFORE`/`AFTER` në nivel deklarimi aktivizohen një herë për çdo ngjarje. Protokollat e thjeshta dhe të zgjeruara të kërkesave ndajnë të njëjtën rrugë të triggerit. Triggerat në nivel rreshti dhe me tabela tranzicioni ende kërkojnë pipeline-in e rreshtave të ekzekutuesit.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` krijon një direktorë `anydb_partition`. `partition_for(table, key)` kthen pjesën fizike përkatëse.
- `to_tsvector(...) @@ to_tsquery(...)` vlerësohet drejtpërdrejt nga `anydb_fts`. Parametrat ndahen sipas presjeve në nivelin më të lartë. Presjet brenda vargjeve nuk ndahen. `LISTEN`/`UNLISTEN`/`NOTIFY` përcillen përmes tabelës së seancave të motorit që dëgjon. `take_notification_li()` merr dhe dorëzon njoftimet. `NOTIFY` dorëzohet vetëm gjatë komitimit të transaksionit. Elementet në pritje hidhen gjatë rollback-ut ose dështimit të deklaratës. `rls_visible(table, cmd, ...)` përcakton dukshmërinë e rreshtave duke përdorur `RlsPolicy`/`RlsPlan`.

## Topologjia dhe mbyllja

`new()` zgjedh një bërthamë përmes `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Kur `pin_cpu_li` nuk është bosh, përdoret `Placement::PinList`. Nëse lidhja me CPU-në refuzohet në një kontejner me kufizime, bërthama e zgjedhur ruhet dhe regjistrohet vetëm një paralajmërim i qartë.

`run_topology()` përdor `hio::run_each` për të nisur fijet e vërteta `N + 1` të lidhura. Çdo fil i thërrll brenda `pin_verify`. Bërthama Infra mbledh `CoreState` nga të gjitha bërthamat punëtore, ua dorëzon bërthamave përkatëse punëtore skajet e marrjes të ndara nga `ChangeWatcher`, përfundon fettë faturimi dhe i zhvendos pikat e sigurta të GC-së në klasterin real. Çdo bërthamë punëtore ndërton motorin e vet dhe ekzekuton ciklin e punës të dhënë nga thirrësi.

Thelbi i Infra-së zotëron në mënyrë ekskluzive përpilimin CDC të katalogut të renditur, bashkërendimin e GC-së dhe përfundimin e faturimit. Thelbet punëtore nuk ndajnë gjendje të shkruajtshme biznesi. `CdcPipeline` i projekton ndryshimet e konfirmuara në hyrje kompakte `InvalidationKey`. `ChangeWatcher` i dërgon ato sipas rendit të konfirmimit te trajtuesit e pavlefshmërisë së katalogut, organizatës, AutoID-së dhe ndarjes së secilit thelb punëtor. Kur radha unazore e një thelbi punëtor është e mbushur, përditësimet bashkohen në një pavlefshmëri të vetme të plotë dhe dërgohen pas rikuperimit, pa humbje të heshtur. Montazhi i integruar me një tel dhe `run_topology` ndajnë të njëjtat pika përfundimi të `ChangeWatcher`.

Vendndodhja singleton është një flamur atomik në nivel procesi. Një instancë e dytë në të njëjtin proces kthen `Error::DuplicateInstance`. Flamuri çlirohet pasi instanca e parë hiqet. `shutdown()` ndalon pranimin e punës dhe çliron flamurin. Nuk prodhohen doreza të mbetura.
