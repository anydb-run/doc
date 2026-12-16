# anydb

`anydb` je vložený modul motora pre anydb: v rámci jedného procesu zostavuje „jedno jadro Infra/CDC/GC + N pracovných jadier SQL", pričom priamo volá katalog, exekútor a klienta TiKV a obchádza kódovanie/dekódovanie protokolu PostgreSQL Wire.

Rieši dve kategórie problémov:

- Aplikácie alebo testy potrebujú spustiť skutočný viacorganizizačný SQL motor v rovnakom procese bez dodatočnej sietovej alebo protokolovej záťaže;
- Démon `anydbd` potrebuje opakovane použiteľnú runtimeovú základňu: výber jadier, viazanie, medzijadrové vysielanie neplatnosti, agregáciu účtovania a plynulé ukončenie sú tu centralizované.

## Rýchly štart

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // pridá 1 jadro Infra, celkom 3 jadrá
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` má na každé vlákno iba jeden slot inštancie. Pokus o duplicitné vytvorenie vráti `Error::DuplicateInstance`; inštanciu možno vytvoriť znova po zrušení prvej.

## Jadrové typy

- `AnyDbInstance`: vlastní jadro Infra a `worker_core_cnt` pracovných jadier; zodpovedá za výber jadier, usporiadané vysielanie neplatnosti CDC, účtovanie a riadiace fronty.
- `SessionHandle`: vložený SQL handle typu `!Send` viazaný na aktuálny reaktor. Výrazy sa vykonávajú prostredníctvom `anydb_parser -> anydb_plan -> anydb_exec`; virtuálne tabuľky syntetizuje `anydb_sysview` a `EXPLAIN` vykresľuje `anydb_gen`. Podporuje JOIN viacerých tabuľiek, `WHERE`, agregáciu, okenné funkcie, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explicitné transakcie a rozšírené parametre protokolu.
- `PgOrgAuth`: rozlišovanie prihlasovacích údajov a povoľovanie pripojení na základe `OrgPlane`; smerovanie v poradí podľa TLS SNI, parametra `org`, `user@org` a predvolenej organizácie, a uplatňovanie limitov pripojení na úrovni organizácie/databázy/roly prostredníctvom `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementuje `SqlSessionSpi`, takže `pg/server` ho môže priamo ovládať cez pripojenia PG Wire.
- `EmbedReplBackend`: implementuje `ReplBackend` z `pg/repl`; sloty a vodné značky snímok používajú optimistické transakcie Percolator na atomické porovnanie a zápis, pričom tok zmien pochádza z CDC rovnakého kľúčového priestoru.
- `UsageFlushMsg`: bloček účtovania typu `Copy` odosielaný z pracovných jadier do jadra Infra prostredníctvom `hio::chan`.

## Brány funkcií

Funkcia `pg` povoľuje celý reťazec vykonávania SQL, úroveň 2, fulltextové vyhľadávanie a funkcie rozdelenia do partií a zahrňa závislosti, napr. `sql/*`, `anydb_fts` a `anydb_partition`; `mariadb`, `oracle` a `valkey` zatiaľ iba registrujú svoje príslušné deskriptory `EngineModuleSpi` bez zahŕnutia SQL stohu.

Ak sa potrebuje iba nepostgreSQL-ový motor, použite `--no-default-features --features valkey` (alebo `mariadb`, `oracle`): vložená vrstva potom ponúka iba konfiguráciu, deskriptory modulov, metriky behu a úseky fakturácie, zatiaľ čo SQL typy, napr. `AnyDbInstance` a `EmbedSqlSession`, sú vylúčené z kompilácie.

## Konfigurácia

`AnyDbConfig` pokrýva kľúčový priestor, výber jadier, work_mem, ladenie TiKV 9, kompresiu gRPC, medzistornú pamäť AutoID, TLS, vyprázdnenie fakturácie a zástupné hodnoty pre studenú úroveň. Ak je `pd_endpoint_li` prázdny, používa sa deterministická falošná klastra vo procese; ak nie je prázdny, pripojí sa k PD, vyrieši alebo vytvorí kľúčový priestor, zistí úložiská a vytvorí skutočného klienta TiKV.

`tls_mode_explicit` zaznamenáva, či bol režim explicitne špecifikovaný operátorom: iba odvodený režim sa povýši na `allow`, ak sú dostupné certifikáty, zatiaľ čo explicitné `disabled` zostáva nezmenené. `auto_create_keyspace` riadi, či sa kľúčový priestor vytvorí, keď chýba.

Kľúčové obmedzenia:

- `default_org_timeout` je iba šablóna pri vytváraní pre `CREATE ORG`; výchozí hodnota `0` znamená neobmedzené. Počas behu neexistuje tvrdý globálny limit časovača.
- Časovač relácie sa určuje ako nenulové minimum z hladín organizácie, databázy, roly a relácie; `SET ... = 0` alebo nadmerne veľká hodnota nemôže prekročiť nenulovú hornú hranicu vyššej hladiny.
- `autoid` – výchozí hodnoty: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` má výchozu hodnotu `None`.

## Semantika vykonávania výkazov

- `SimpleQuery` môže obsahovať viacero príkazov: `execute_simple` ich vykonáva jeden po druhom na hraniciach určených analyzátorom, vráti výstup každého príkazu a zastaví sa pri prvej chybe. Chyba v rámci explicitnej transakcie spôsobí zrušenie aktuálnej transakcie a prechod do stavu `Failed`. Príkazy `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` udržiavajú hĺbku záchranných bodov v rámci aktuálnej transakcie; ich použitie mimo transakcie vráti `25P01`. Príkaz `BEGIN ISOLATION LEVEL ...` spustí transakciu s požadovanou úrovňou izolácie; write-skew v serializovateľných transakciách je počas potvrdenia odmietnutý overením predikátov a vráti `40001`.
- Čakajúci portál pri prvom príkaze `Execute` zmaterializuje a uloží do vyrovnávacej pamäte všetky riadky; nasledujúce volania `Execute` iba vyberajú podiel podľa posunu a neopätovne nevykonávajú DML. Časové limity sa kontrolujú pred naviazaním.
- CTE upravujúce údaje najprv vykonajú `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, zmaterializujú vrátené riadky do relácie `VALUES` a potom vykonajú hlavný príkaz; CTE upravujúce údaje bez `RETURNING` nie sú podporované. Pri implicitných transakciách sa celý príkaz potvrdí v rámci rovnakej transakcie.
- SQL kurzory sa zmaterializujú v rámci transakcie pomocou `DECLARE ... CURSOR FOR`. Príkazy `FETCH`/`MOVE` podporujú `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` a `BACKWARD`. Príkaz `CLOSE` zatvorí jeden kurzor alebo všetky kurzory. Kurzory bez udržiavania sa zatvoria pri potvrdení alebo zrušení transakcie. `WITH HOLD` vráti `0A000`.
- Časové pečiatky príkazov, ako sú `now()` a `current_timestamp`, zostávajú konzistentné vo všetkých riadkoch a výrazoch v rámci rovnakého príkazu.
- DML bez `RETURNING` napriek tomu generuje `INSERT 0 N`, `UPDATE N` a `DELETE N` podľa skutočného počtu ovplyvnených riadkov.
- `ON CONFLICT DO UPDATE` prepíše iba stĺpce `SET` z riadku vyvolávajúceho konflikt. Vo výrazoch môžu zúčastňovať stĺpce z `EXCLUDED` aj z cieľovej tabuľky. Keď je zapnutá možnosť `anydb.on_conflict_defer_autoid`, konflikty primárneho kľúča a jedinečných indexov sa zistia ešte pred priradením AutoID. Zlyhanie zápisu spôsobí zrušenie posledného priradenia AutoID. Druhé zasiahnutie rovnakého cieľa konfliktu v rámci rovnakého príkazu vráti `21000`. Príkazy `DO UPDATE`, `DO SELECT` a `MERGE` majú každé vlastnú natívnu chybovú správu PostgreSQL.

## Schopnosti úrovne 2

`SessionHandle` pred plánovačom spracuje súbor príkazov rozšírení:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` a bezparametrový `SELECT func()` sa kompilujú a vykonávajú pomocou `anydb_plpgsql`. Aktuálny hostiteľ vykonáva iba riadenie toku, priradenia, `RAISE` a výrazy. SQL vložený do tela funkcie vracia `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registruje deskriptory pre `anydb_trigger`. Pred a po `INSERT`/`UPDATE`/`DELETE` sa spúšťače na úrovni príkazu `BEFORE`/`AFTER` spustia raz za udalosť. Jednoduchý a rozšírený protokol dotazov zdieľajú rovnakú cestu spúšťača. Spúšťače na úrovni riadka a prechodové tabuľky stále vyžadujú potrubie riadkov vykonávača.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` vytvorí adresár `anydb_partition`. `partition_for(table, key)` vracia zodpovedajúcu fyzickú partíciu.
- `to_tsvector(...) @@ to_tsquery(...)` vyhodnocuje priamo `anydb_fts`. Parametre sa rozdeľujú podľa čiarky na najvyššej úrovni. Čiarky vnútri reťazcov sa nerozdeľujú. `LISTEN`/`UNLISTEN`/`NOTIFY` sa odosielajú prostredníctvom tabuľky počúvania relácií enginu. `take_notification_li()` načíta a doručí upozornenia. `NOTIFY` sa doručí iba pri potvrdení transakcie. Čakajúce položky sa pri vrátení transakcie alebo zlyhaní príkazu zahodia. `rls_visible(table, cmd, ...)` určuje viditeľnosť riadkov pomocou `RlsPolicy`/`RlsPlan`.

## Topológia a vypnutie

`new()` vyberie jadro pomocou `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Ak `pin_cpu_li` nie je prázdny, použije sa `Placement::PinList`. Ak sa viazanie na CPU v obmedzenom kontajneri odmietne, vybrané jadro sa zachová a zaznamená sa jedno explicitné varovanie.

`run_topology()` použije `hio::run_each` na spustenie skutočných `N + 1` viazaných vlákien. Každé vlákno interné vola `pin_verify`. Jadro Infra zhromaždí `CoreState` zo všetkých pracovných jadier, odovzdá prijímacie koncové body rozdelené z `ChangeWatcher` príslušným pracovným jadram, finalizuje fakturačné intervaly a posúva bezpečné body GC v skutočnom klasteri. Každé pracovné jadro si vytvorí vlastný engin a spustí pracovný cyklus poskytnutý volajúcim.

Jadro Infra výhradne vlastní pipeline CDC usporiadaného katalógu, koordináciu GC a finalizáciu fakturácie. Pracovné jadrá nezdieľajú zapisovateľný obchodný stav. `CdcPipeline` premietá potvrdené zmeny do kompaktných záznamov `InvalidationKey`. `ChangeWatcher` ich doručuje v poradí potvrdenia do obsluh invalidácie katalógu, org, AutoID a častí každého pracovného jadra. Keď je prstencová fronta pracovného jadra plná, aktualizácie sa zlúčia do jednej úplnej invalidácie a doručia sa po obnove, bez tichej straty. Zabudovaná jednovláknová zostava a `run_topology` zdieľajú rovnaké koncové body `ChangeWatcher`.

Slot singletonu je atomická vlajka na úrovni procesu. Druhá inštancia v tom istom procese vráti `Error::DuplicateInstance`. Vlajka sa uvoľní po zrušení prvej inštancie. `shutdown()` zastaví prijímanie práce a uvoľní vlajku. Nevytvoria sa žiadne zvyškové rukoväte.
