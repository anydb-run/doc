# anydb

`anydb` është crate-i i motorit të integruar të anydb: brenda procesit ndërton «një bërthamë Infra/CDC/GC + N bërthama pune SQL», thërret drejtpërdrejt katalogun, ekzekutuesin dhe klientin TiKV, duke anashkaluar kodimin/dekodimin e PostgreSQL Wire.

Ai zgjidh dy lloje problemesh:

- Aplikacionet ose testimet duhet të ekzekutojnë në të njëjtin proces një motor SQL real me shumë qira, pa sjellë barrë shtesë nga rrjeti dhe protokolli;
- Procesi shërbimtar `anydbd` ka nevojë për një bazë të ripërdorshme të runtime-it: zgjedhja e bërthamave, lidhja, transmetimi i dështimeve ndërbërthamë, mbledhja e tarifimit dhe mbyllja e rregullt përqendrohen të gjitha këtu.

## Fillimi i shpejtë

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Shto edhe 1 bërthamë Infra, gjithsej 3 bërthama
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ka vetëm një vend në telasin aktual. Krijimi i përsëritur kthen `Error::DuplicateInstance`; pas shkatërrimit të instancës së parë, mund të krijohet përsëri.

## Llojet kryesore

- `AnyDbInstance`: zotëron një bërthamë Infra dhe `worker_core_cnt` bërthama pune; përgjigjet për zgjedhjen e bërthamave, transmetimin e renditur të dështimeve CDC, tarifimin dhe radhët e kontrollit.
- `SessionHandle`: një dorëzë SQL e integruar `!Send`, e lidhur me reactor-in aktual. Urdhërat ekzekutohen përmes `anydb_parser -> anydb_plan -> anydb_exec`; tabelat virtuale sintezohen nga `anydb_sysview`, ndërsa `EXPLAIN` paraqitet nga `anydb_gen`; mbështet JOIN me shumë tabela, `WHERE`, agregimin, funksionet dritare, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaksionet e qarta dhe parametrat e zgjerimit të protokollit.
- `PgTenantAuth`: analizë hyrjeje dhe pranim lidhjeje bazuar në `TenantPlane`; rrugëzon sipas rendit TLS SNI, parametrit `tenant`, `user@tenant` dhe qirasë parazgjedhur, ndërsa përmes `SYS_CONN_LEASE` zbaton kufijtë e numrit të lidhjeve në tri nivelet: qira, bazë të dhënash dhe rol.
- `EmbedSqlSession`: implementon `SqlSessionSpi`, për ta drejtuar drejtpërdrejt nga `pg/server` mbi lidhjet PG Wire.
- `EmbedReplBackend`: implementon `ReplBackend` të `pg/repl`; vendet dhe niveli i snapshot-it realizohen me compare-and-put atomik përmes transaksioneve optimiste Percolator, ndërsa rrjedha e ndryshimeve vjen nga CDC i të njëjtit keyspace.
- `UsageFlushMsg`: feta tarifimi për `Copy`, të dërguar nga bërthamat e punës te bërthama Infra përmes `hio::chan`.

## Kontrolli i veçorive

Veçoria `pg` aktivizon zinxhirin e plotë të ekzekutimit SQL, Tier-2, kërkimin e plotë të tekstit dhe aftësitë e ndarjes, si dhe tërheq varësi si `sql/*`, `anydb_fts` dhe `anydb_partition`; `mariadb`, `oracle` dhe `valkey` aktualisht regjistrojnë vetëm përshkruesit e tyre `EngineModuleSpi`, pa sjellë stivën SQL.

Kur nevojitet vetëm një motor jashtë PostgreSQL, mund të përdoret `--no-default-features --features valkey` (ose `mariadb`, `oracle`): shtresa e integruar shpalos vetëm konfigurimin, përshkruesit e moduleve, treguesit e runtime-it dhe feta tarifimi; llojet SQL si `AnyDbInstance` dhe `EmbedSqlSession` nuk përfshihen në kompilim.

## Konfigurimi

`AnyDbConfig` mbulon keyspace, zgjedhjen e bërthamave, work_mem, optimizimin e TiKV 9, kompresimin gRPC, koshin AutoID, TLS, shkrimin e tarifimit dhe mbajtësin e shtresës së ftohtë. Kur `pd_endpoint_li` është bosh, përdoret një grup mock determinist brenda procesit; kur nuk është bosh, lidhet me PD, analizon ose krijon keyspace, zbulon store dhe krijon një klient real TiKV.

`tls_mode_explicit` regjistron nëse mënyra është caktuar qartë nga operatorët: vetëm mënyra e nxjerrë me inferencë përmirësohet në `allow` kur certifikatat janë të plota; `disabled` i caktuar qartë mbetet i pandryshuar. `auto_create_keyspace` kontrollon nëse keyspace krijohet kur mungon.

Kufizime kryesore:

- `default_tenant_timeout` është vetëm një model për fazën e krijimit të `CREATE TENANT`; vlera parazgjedhuse `0` do të thotë pa kufi; gjatë ekzekutimit nuk ekziston asnjë kufi i fortë global i kohëzgjatjes.
- Koha e skadimit të seancës merr vlerën më të vogël jozero nga katër nivelet: qira, bazë të dhënash, rol dhe seancë; as `SET ... = 0` as vlerat jashtëzakonisht të mëdha nuk mund ta tejkalojnë kufirin jozero të shtresës së sipërme.
- `autoid` ka si parazgjedhje `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` dhe `max_step_i32 = 4096`.
- `cold_store` është `None` si parazgjedhje.

## Semantika e ekzekutimit të urdhrave

- Një `SimpleQuery` mund të përmbajë shumë urdhra: `execute_simple` i ekzekuton një nga një sipas kufijve të urdhrave të dhënë nga parser-i, kthen rezultatin e secilit urdhër dhe ndalet te dështimi i parë. Një dështim brenda një transaksioni të qartë e kthen transaksionin aktual dhe e fut atë në gjendjen `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mbajnë thellësinë e pikave të ruajtura brenda transaksionit aktual; jashtë transaksionit kthejnë `25P01`; `BEGIN ISOLATION LEVEL ...` hap një transaksion sipas nivelit të izolimit të kërkuar, ndërsa pjerrësia e shkrimit në transaksionet serializuese refuzohet gjatë komitit nga verifikimi i predikateve dhe kthen `40001`.
- Kur një Portal i pezulluar përdoret për herë të parë me `Execute`, materializohen të gjitha rreshtat dhe ruhen në kosh; `Execute`-et e mëvonshme presin vetëm feta sipas ofsetit dhe nuk e përsërisin DML-në. Koha e skadimit kontrollohet përpara lidhjes.
- CTE-të që modifikojnë të dhëna ekzekutojnë fillimisht `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` dhe i materializojnë rreshtat e kthyera si një relacion `VALUES`, pastaj ekzekutojnë urdhrin kryesor; nuk mbështeten CTE-të modifikuese pa `RETURNING`. Nën transaksionin e fshehtë, i gjithë urdhri komitet brenda të njëjtit transaksion.
- Kursorët SQL materializohen brenda transaksionit me `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` mbështetin `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` dhe `BACKWARD`; `CLOSE` mbyll një ose të gjithë kursorët; gjatë commit-it ose rollback-it mbyllen kursorët e pa mbajtur; `WITH HOLD` kthen `0A000`.
- Kohët e deklaratave si `now()`, `current_timestamp` mbeten konstante midis të gjitha rreshtave dhe shprehjeve brenda të njëjtës deklaratë.
- DML-ja pa `RETURNING` ende gjeneron `INSERT 0 N`, `UPDATE N`, `DELETE N` sipas numrit real të rreshtave të prekura.
- `ON CONFLICT DO UPDATE` nis nga rreshti i konfliktit dhe mbulon vetëm kolonat e `SET`; `EXCLUDED` dhe kolonat e tabelës synuese mund të marrin pjesë njëkohësisht në shprehje. Kur `anydb.on_conflict_defer_autoid` është aktiv, fillimisht detektohen konfliktet e çelësit kryesor dhe të indekseve unike, pastaj caktohet AutoID; nëse shkrimi dështon, anulohet caktimi i fundit. Prekja e dytë e të njëjtit objekt konflikti brenda të njëjtës komande kthen `21000`; `DO UPDATE`, `DO SELECT` dhe `MERGE` secila mban mesazhin origjinal të PostgreSQL.

## Aftësi e nivelit 2

`SessionHandle` përpunon një grup deklaratesh të zgjeruara përpara planner-it:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` dhe `SELECT func()` pa parametra kompilozen dhe ekzekutohen nga `anydb_plpgsql`. Hosti aktual ekzekuton vetëm rrjedhën e kontrollit, caktimet, `RAISE` dhe shprehjet; SQL e ngulitur brenda trupit të funksionit kthen `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` regjistrojnë deskriptorët e `anydb_trigger`; përpara dhe pas `INSERT`/`UPDATE`/`DELETE`, secili ngjarje aktivizon një herë trigger-in e nivelit të deklaratës `BEFORE`/`AFTER`. Protokollat e kërkesave të thjeshta dhe të zgjeruara ndjekin të njëjtën rrugë të trigger-ave; trigger-at e nivelit të rreshtit dhe me tabela transition kërkojnë ende pipeline-in e rreshtave të ekzekutorit.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` krijon direktorin `anydb_partition`; `partition_for(table, key)` kthen pjesën fizike që përputhet.
- `to_tsvector(...) @@ to_tsquery(...)` vlerësohet drejtpërdrejt nga `anydb_fts`; argumentet ndahen sipas presjeve të nivelit më të lartë, ndërsa presjet brenda vargjeve nuk ndahen. `LISTEN`/`UNLISTEN`/`NOTIFY` shpërndahen përmes tabelës së monitorimit të seancave brenda motorit; `take_notification_li()` i merr dhe i dorëzon. `NOTIFY` dorëzohet vetëm gjatë commit-it të transaksionit; rollback-u ose dështimi i deklaratës hedh elementet e ruajtura përkohësisht. `rls_visible(table, cmd, ...)` përdor `RlsPolicy`/`RlsPlan` për të përcaktuar dukshmërinë e rreshtave.

## Topologji dhe mbyllje

`new()` zgjedh bërthamën përmes `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; kur `pin_cpu_li` nuk është bosh, përdoret `Placement::PinList`. Kur një kontejner i kufizuar refuzon lidhjen me CPU-në, ruhet bërthama e zgjedhur dhe regjistrohet një paralajmërim i qartë.

`run_topology()` përdor `hio::run_each` për të nisur `N + 1` thërrave të lidhura reale: secila therrë thërret `pin_verify` brenda vetes; bërthama Infra mbledh `CoreState`-in e bërthamave punëtore, ua dorëzon pika përfundimtare të marrjes, të shkëputura nga `ChangeWatcher`, bërthamave përkatëse, kompaktizon feta të faturimit dhe përparon pikat e sigurisë të GC-së në klasterin real. Secila bërthamë punëtore krijon motorin e vet dhe ekzekuton ciklin e punës të dhënë nga thirrësi.

Bërthama Infra zotëron ekskluzivisht pipeline-in e renditur CDC të katalogut, koordinimin e GC-së dhe kompaktizimin e faturimit; bërthamat punëtore nuk ndajnë gjendje biznesi të shkruajtshme. `CdcPipeline` i projekton ndryshimet e komituara në `InvalidationKey` të kompaktuara; `ChangeWatcher` i dorëzon sipas rendit të commit-it përpunuesve të pavizionimit për katalogun, tenant-in, AutoID-në dhe pavizionin e secilës bërthamë punëtore. Kur radha rrethore e bërthamës punëtore mbushet, ndryshimet bashkohen në një pavizionim të plotë dhe dorëzohen përsëri pas rikuperimit, pa humbur paketa në heshtje. Montimi i integruar me një thirrë dhe `run_topology` përdorin të njëjtat pika përfundimtare të `ChangeWatcher`.

Sloti i instancës së vetme është një shenjë atomike në nivel procesi: instanca e dytë e të njëjtit proces kthen `Error::DuplicateInstance`, ndërsa shenja çlirohet pas shkatërrimit të instancës së parë. `shutdown()` ndalon pranimin e punës dhe çliron këtë shenjë, pa lënë handle-e të mbetura.
