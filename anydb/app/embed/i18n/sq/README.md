# anydb

`anydb` është crate-i i motorit të integruar të anydb: ai ndërton brenda procesit "një bërthamë Infra/CDC/GC + N bërthama pune SQL", duke thirrur drejtpërdrejt katalogun, ekzekutuesin dhe klientin TiKV, duke anashkaluar kodimin/dekodimin e PostgreSQL Wire.

Ai përballon dy kategori problemesh:

- Aplikacioni ose testimi duhet të ekzekutojë në të njëjtin proces një motor SQL të vërtetë me shumë qira, pa përburë barrën e rrjetit ose të protokollit;
- Procesi i pasiv `anydbd` ka nevojë për një bazë të ripërdorshme të rrethit të ekzekutimit: zgjedhja e bërthamave, lidhja, transmetimi i invalidimeve ndërbërthamore, agregimi i tarifimit dhe fikja e rregullt përqendrohen të gjitha këtu.

## Fillim i shpejtë

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Shton 1 bërthamë Infra, gjithsej 3 bërthama
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ka vetëm një vend për instancë në çdo fije. Krijimi i përsëritur kthen `Error::DuplicateInstance`; instanca mund të rikrijohet vetëm pasi instanca e parë të lirohet.

## Llojet e bërthamave

- `AnyDbInstance`: zotëron një bërthamë Infra dhe `worker_core_cnt` bërthama pune; përgjegjohet për zgjedhjen e bërthamave, transmetimin e renditur të invalidimeve CDC, tarifimin dhe radhën e kontrollit.
- `SessionHandle`: një dorezë SQL e integruar `!Send` e lidhur me Reactor-in aktual. Urdhërat ekzekutohen përmes `anydb_parser -> anydb_plan -> anydb_exec`; tabelat virtuale sintetizohen nga `anydb_sysview`, ndërsa `EXPLAIN` paraqitet nga `anydb_gen`. Mbështet JOIN me shumë tabela, `WHERE`, agregimet, funksionet dritare, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaksionet e qarta dhe parametrat e zgjerimit të protokollit.
- `PgOrgAuth`: analizim hyrjeje dhe pranim lidhjeje bazuar në `OrgPlane`, me rrugëtim sipas rendit TLS SNI, parametrit `org`, `user@org` dhe qirasë parazgjedhëse; përmes `SYS_CONN_LEASE` zbaton me forcë kufizimet e lidhjeve në nivel qiraje/databaze/roli.
- `EmbedSqlSession`: implementon `SqlSessionSpi`, duke i lejuar `pg/server` të drejtojë lidhjen drejtpërdrejt përmes PG Wire.
- `EmbedReplBackend`: implementon `ReplBackend` në `pg/repl`; vendet dhe nivelin e snapshot-it i realizon me transaksionet optimiste Percolator përmes krahasimit dhe vendosjes atomike (CAS), ndërsa rrjedha e ndryshimeve buron nga CDC-ja e të njëjtës hapësire çelësash.
- `UsageFlushMsg`: një segment tarifimi `Copy` që bërthamat e punës e dërgojnë te bërthama Infra përmes `hio::chan`.

## Ndriçues funksionalë

Funksioni `pg` mund të aktivizojë zinxhirin e plotë të ekzekutimit SQL, Tier-2, kërkimin e plotë të tekstit dhe funksionet e ndarjes, duke sjellë edhe varësi si `sql/*`, `anydb_fts` dhe `anydb_partition`; ndërsa `mariadb`, `oracle` dhe `valkey` aktualisht regjistrojnë vetëm përshkruesit e tyre `EngineModuleSpi` dhe nuk sjellin grumbullin SQL.

Kur nevojitet vetëm një motor jashtë PostgreSQL, përdorni `--no-default-features --features valkey` (ose `mariadb`, `oracle`): në këtë rast, shtresa e integruar shpalos vetëm konfigurimin, përshkruesit e moduleve, treguesit e rrethit të ekzekutimit dhe segmentet e tarifimit, ndërsa llojet SQL si `AnyDbInstance` dhe `EmbedSqlSession` nuk kompjilohen.

## Konfigurimi

`AnyDbConfig` përfshin hapësirën e çelësave, zgjedhjen e bërthamave, memorien e punës, optimizimin e TiKV 9, kompresimin gRPC, koshin AutoID, TLS, shkrimin e tarifimit dhe mbajtësit e vendit për ruajtjen e ftohtë. Kur `pd_endpoint_li` është bosh, përdoret një klaster simulues deterministik brenda procesit; kur nuk është bosh, lidhet me PD-në, analizon ose krijon hapësirën e çelësave, zbulon nyjat e ruajtjes dhe vendos një klient të vërtetë TiKV.

`tls_mode_explicit` përdoret për të regjistruar nëse ky modalitet është caktuar qartë nga operatori: kur certifikatat janë të disponueshme, vetëm modaliteti i nxjerrë përmes përpjetës ngritet në `allow`, ndërsa `disabled` i caktuar qartë mbetet i pandryshuar. `auto_create_keyspace` përdoret për të kontrolluar nëse hapësira e çelësave krijohet automatikisht kur mungon.

Kufizimet e çelësave:

- `default_org_timeout` shërben vetëm si model gjatë krijimit me `CREATE ORG`; vlera parazgjedhëse `0` nënkupton pa kufizim. Në kohën e ekzekutimit nuk ekziston një kufi i fortë global i kohëzgjatjes.
- Kohëzgjatja e sesionit përcaktohet nga vlera më e vogël jozero mes niveleve të organizatës, databazës, rolit dhe sesionit; `SET ... = 0` ose vlerat tepër të mëdha nuk mund të tejkalojnë kufijtë e niveleve më të larta që janë jozero.
- Vlerat parazgjedhëse të `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` parazgjedhësisht është `None`.

## Semantika e ekzekutimit të deklaratave

- `SimpleQuery` mund të përmbajë shumë urdhra: `execute_simple` i ekzekuton këta urdhra një nga një sipas kufijve të ofruar nga analizuesi, kthen rezultatin e çdo urdhri dhe ndalet te dështimi i parë. Një dështim brenda një transaksioni të qartë e kthen transaksionin aktual dhe e fut atë në gjendjen `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` ruajnë thellësinë e pikave të ruajtura brenda transaksionit aktual; përdorimi i tyre jashtë transaksionit kthen `25P01`. `BEGIN ISOLATION LEVEL ...` hap një transaksion me nivelin e izolimit të kërkuar; devijimet e shkrimit në transaksionet e serializuara refuzohen gjatë dorëzimit përmes verifikimit të predikateve dhe kthejnë `40001`.
- Portalët që presin të përpunohen materializohen dhe ruhen në kosh të gjitha rreshtat gjatë `Execute`-it të parë; thirrjet e mëvonshme të `Execute` thjesht presin rezultatin sipas ofsetit, pa e riprodhuar DML-në. Kohëzgjatjet kontrollohen përpara lidhjes.
- CTE-të që modifikojnë të dhëna ekzekutojnë fillimisht `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` dhe i materializojnë rreshtat e kthyera si një relacion `VALUES`, pastaj ekzekutojnë urdhrin kryesor; CTE-të ndryshuese pa `RETURNING` nuk mbështeten. Nën transaksionin e fshehtë, i gjithë urdhri dorëzohet në të njëjtin transaksion.
- Cursorët e SQL materializohen brenda transaksionit përmes `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` mbështesin `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` dhe `BACKWARD`. `CLOSE` mbyll një cursor të vetëm ose të gjithë cursorët. Cursorët jo-të mbajtur mbyllen gjatë commit-it ose rollback-it. `WITH HOLD` kthen `0A000`.
- Vula kohore e deklaratës (si `now()` dhe `current_timestamp`) mbetet e njëjtë për të gjitha rreshtat dhe shprehjet brenda së njëjtës deklaratë.
- DML-ja pa `RETURNING` prapë gjeneron `INSERT 0 N`, `UPDATE N` dhe `DELETE N` sipas numrit real të rreshtave të prekura.
- `ON CONFLICT DO UPDATE` mbulon kolonat në nenin `SET` vetëm me vlerat e rreshtave në konflikt. Si `EXCLUDED`, ashtu edhe kolonat e tabelës synuese mund të përfshihen në llogaritjet e shprehjeve. Kur aktivizohet `anydb.on_conflict_defer_autoid`, fillimisht detektohen konfliktet e çelësit kryesor dhe të indekseve unike, dhe pastaj caktohet AutoID. Një dështim shkrimi tërheq caktimin e fundit të AutoID. Goditja e dytë ndaj të njëjtit synim konflikti brenda së njëjtës komande kthen `21000`. `DO UPDATE`, `DO SELECT` dhe `MERGE` secili sjell mesazhe origjinale gabimi të PostgreSQL.

## Aftësi të nivelit të dytë

`SessionHandle` përpunon një grup deklaratash të zgjeruara përpara planifikuesit:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` dhe `SELECT func()` pa argumente kompjilohen dhe ekzekutohen nga `anydb_plpgsql`. Hosti aktual ekzekuton vetëm rrjedhën e kontrollit, caktimet, `RAISE` dhe shprehjet. SQL-i i integruar brenda trupit të funksionit kthen `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` regjistrojnë deskriptorë për `anydb_trigger`. Para dhe pas `INSERT`/`UPDATE`/`DELETE`, triggerat në nivel deklaratë `BEFORE`/`AFTER` aktivizohen një herë për çdo ngjarje. Protokolli i thjeshtë i kërkesave dhe protokolli i zgjeruar i kërkesave ndajnë të njëjtën rrugë të triggerave. Triggerat në nivel rreshti dhe triggerat e tabelave kalimtare ende kërkojnë mbështetje të pipeline-it të rreshtave të ekzekutuesit.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` krijon një direktori `anydb_partition`. `partition_for(table, key)` kthen pjesën fizike përkatëse.
- `to_tsvector(...) @@ to_tsquery(...)` vlerësohet drejtpërdrejt nga `anydb_fts`. Argumentet ndahen sipas presjeve të nivelit kryesor; presjet brenda vargjeve nuk ndajnë argumentet. `LISTEN`/`UNLISTEN`/`NOTIFY` shpërndahen përmes tabelës së monitorimit të seancave të motorit. `take_notification_li()` merr dhe dorëzon njoftimet. `NOTIFY` dorëzohet vetëm kur transaksioni bëhet commit. Elementet në pritje hidhen gjatë rollback-it ose dështimit të deklaratës. `rls_visible(table, cmd, ...)` përdor `RlsPolicy`/`RlsPlan` për të përcaktuar dukshmërinë e rreshtave.

## Topologji dhe mbyllje

`new()` zgjedh një bërthamë përmes `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Kur `pin_cpu_li` nuk është bosh, përdoret `Placement::PinList`. Nëse lidhja me CPU refuzohet brenda një kontejneri me kufizime, ruhet bërthama e zgjedhur dhe regjistrohet një paralajmërim i qartë në log.

`run_topology()` përdor `hio::run_each` për të nisur në fakt `N + 1` fije të lidhura. Brenda çdo fije thirret `pin_verify`. Bërthama Infra mblidh `CoreState` nga të gjitha bërthamat punëtore, ua dorëzon pikat përfundimtare të marrjes të shkëputura nga `ChangeWatcher` bërthamave përkatëse punëtore, përfundon ndarjet e faturimit dhe i shtyn përpara pikat e sigurisë të GC-së në klasterin real. Çdo bërthamë punëtore ndërton motorin e vet dhe ekzekuton ciklin e punës të dhënë nga thirrësi.

Bërthama Infra zotëron në mënyrë ekskluzive pipeline-in CDC të katalogut të renditur, koordinimin e GC-së dhe përmbylljen e faturave. Bërthamat punëtore nuk ndajnë gjendje operative të shkrueshme. `CdcPipeline` i projeton ndryshimet e komituara si enë kompakte `InvalidationKey`. `ChangeWatcher` ua shpërndan enët sipas rendit të komitimit përpunuesve të invalidimit të katalogut, organizatës, AutoID dhe pjesëzimit në çdo bërthamë punëtore. Kur radha rrethore e një bërthame punëtore plotësohet, përditësimet bashkohen në një njoftim invalidimi të plotë, i cili dorëzohet pas rikuperimit dhe nuk humbet në heshtje. Asambleja e integruar me një fije ndan të njëjtat pike përfundimtare të `ChangeWatcher` me `run_topology`.

Sloti i singleton-it është një flamur atomik në nivel procesi. Krijimi i një instance të dytë brenda të njëjtit proces kthen `Error::DuplicateInstance`. Pasi çlirohet instanceja e parë, ky flamur çaktivizohet. `shutdown()` ndalon marrjen e detyrave dhe çliron flamurin, pa lënë asnjë dorezë.
