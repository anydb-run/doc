# anydb

`anydb` je vložený engine crate pre anydb: v rámci procesu zostavuje „jedno jadro Infra/CDC/GC + N pracovných jadier SQL", priamo volá adresár, spúšťač a klienta TiKV a obchádza kódovanie/dekódovanie protokolu PostgreSQL Wire.

Rieši dve kategórie problémov:

- Aplikácia alebo test potrebuje v rovnakom procese spustiť skutočný viaczákaznícky SQL engine, a to bez preberania sieťových ani protokolových nákladov;
- Démon `anydbd` potrebuje opakovane použiteľnú základňu runtime: výber jadra, väzba, vysielanie výpadkov medzi jadrami, agregácia účtovania a elegantné vypínanie sú všetky sústredené práve tu.

## Rýchly štart

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Pridať 1 jadro Infra, celkovo 3 jadrá
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` má pre každé vlákno iba jednu štrbinu inštancie. Opakované vytvorenie vráti `Error::DuplicateInstance`; novú inštanciu možno vytvoriť až po uvoľnení prvej.

## Jadrové typy

- `AnyDbInstance`: obsahuje jadro Infra a `worker_core_cnt` pracovných jadier; zodpovedá za výber jadra, usporiadané vysielanie výpadkov CDC, účtovanie a riadiace fronty.
- `SessionHandle`: vložený SQL handle typu `!Send` viazaný na aktuálny Reactor. Výrazy sa vykonávajú cez `anydb_parser -> anydb_plan -> anydb_exec`; virtuálne tabuľky syntetizuje `anydb_sysview` a `EXPLAIN` vykresľuje `anydb_gen`. Podporuje JOIN viacerých tabuľiek, `WHERE`, agregácie, okenné funkcie, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explicitné transakcie a rozšírené parametre protokolu.
- `PgOrgAuth`: analýza prihlásenia a autorizácia pripojenia založená na `OrgPlane`. Podľa poradia TLS SNI, parametra `org`, `user@org` a predvoleného zákazníka smeruje pripojenie a prostredníctvom `SYS_CONN_LEASE` vynucuje obmedzenia pripojení na úrovni zákazníka, databázy alebo úlohy.
- `EmbedSqlSession`: implementuje `SqlSessionSpi`, takže `pg/server` ho môže priamo ovládať prostredníctvom pripojenia PG Wire.
- `EmbedReplBackend`: implementuje `ReplBackend` v `pg/repl`; sloty a hladiny snímok využívajú optimistické transakcie Percolator na atomické porovnanie a nastavenie (CAS), pričom tok zmien pochádza z CDC rovnakého kľúčového priestoru.
- `UsageFlushMsg`: úseky účtovania `Copy`, ktoré pracovné jadrá odosielajú do jadra Infra cez `hio::chan`.

## Funkčné prepínače

Funkcia `pg` umožňuje celý reťazec vykonávania SQL, Tier-2, full-textové vyhľadávanie a funkcie časti a zavádza závislosti ako `sql/*`, `anydb_fts` a `anydb_partition`; `mariadb`, `oracle` a `valkey` zatiaľ registrujú iba vlastné deskriptory `EngineModuleSpi` a nezavádzajú SQL stack.

Ak potrebujete iba engine iný než PostgreSQL, použite `--no-default-features --features valkey` (alebo `mariadb`, `oracle`): v takom prípade vložená vrstva odhaľuje iba konfiguráciu, deskriptory modulov, metriky runtime a úseky účtovania, zatiaľ čo SQL typy ako `AnyDbInstance` a `EmbedSqlSession` sa nezakompilujú.

## Konfigurácia

`AnyDbConfig` zahŕňa kľúčový priestor, výber jadra, pracovnú pamäť, ladenie TiKV 9, kompresiu gRPC, vyrovnávaciu pamäť AutoID, TLS, zapisovanie údajov o účtovaní a zástupné prvky chladného úložiska. Ak je `pd_endpoint_li` prázdne, použije sa deterministický simulovaný cluster v rámci procesu; ak nie je prázdne, pripojí sa k PD, analyzuje alebo vytvorí kľúčový priestor, objaví uzly úložiska a vytvorí skutočného klienta TiKV.

`tls_mode_explicit` zaznamenáva, či bol tento režim explicitne určený operátorom: ak sú k dispozícii certifikáty, režim určený odvodnením sa zvýši na `allow`, zatiaľ čo explicitne určený `disabled` zostane nezmenený. `auto_create_keyspace` určuje, či sa má kľúčový priestor automaticky vytvoriť, ak chýba.

Obmedzenia kľúčov:

- `default_org_timeout` slúži iba ako šablóna pri vytváraní pomocou `CREATE ORG`; predvolená hodnota `0` znamená žiadne obmedzenie. V runtime neexistuje globálny pevný horný limit časového limitu.
- Časový limit relácie určuje najmenšia nenulová hodnota na úrovni organizácie, databázy, úlohy alebo relácie; príkaz `SET ... = 0` ani príliš vysoká hodnota nemôžu prepísať nenulový horný limit nadradenej úrovne.
- Predvolené hodnoty `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` má predvolene hodnotu `None`.

## Semantika vykonávania výkazov

- `SimpleQuery` môže obsahovať viacero výrazov: `execute_simple` ich vykonáva po jednom podľa hraníc určených analyzátorom, vracia výstup každého výrazu a zastaví sa pri prvom zlyhaní. Zlyhanie v rámci explicitnej transakcie spôsobí odrolovanie aktuálnej transakcie a prechod do stavu `Failed`. Príkazy `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` udržiavajú hĺbku záchranných bodov v rámci aktuálnej transakcie; ich použitie mimo transakcie vráti `25P01`. `BEGIN ISOLATION LEVEL ...` začína transakciu s požadovanou úrovňou izolácie; odchýlky zápisov v serializovateľných transakciách sa pri potvrdení odmietnu pomocou predikátovej kontroly a vrátia `40001`.
- Čakajúci Portal sa pri prvom `Execute` zmaterializuje a uloží všetky riadky do vyrovnávacej pamäte; nasledujúce volania `Execute` iba orežú výsledok podľa posunu a neopätovne nevykonajú DML. Časový limit sa kontroluje pred naviazaním.
- CTE meniace údaje sa najprv vykonajú ako `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, pričom vrátené riadky sa zmaterializujú ako vzťah `VALUES`, a potom sa vykoná hlavný výraz; modifikačné CTE bez `RETURNING` nie sú podporované. V rámci implicitnej transakcie sa celý výraz potvrdí v jednej transakcii.
- SQL kurzory sa v rámci transakcie materializujú prostredníctvom `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` podporujú `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` a `BACKWARD`. `CLOSE` zatvorí jeden kurzor alebo všetky kurzory. Kurzory bez držania sa zatvoria pri potvrdení alebo vrátení transakcie. `WITH HOLD` vráti `0A000`.
- Časové pečiatky príkazov (napr. `now()` a `current_timestamp`) zostávajú konzistentné medzi všetkými riadkami a výrazmi v rámci toho istého príkazu.
- DML bez `RETURNING` podľa skutočného počtu ovplyvnených riadkov stále generuje `INSERT 0 N`, `UPDATE N` a `DELETE N`.
- `ON CONFLICT DO UPDATE` prepíše stĺpce v klauzuli `SET` iba hodnotami z konfliktnejho riadka. Do výpočtu výrazov môžu byť zapojené stĺpce z `EXCLUDED` aj z cieľovej tabuľky. Ak je povolené `anydb.on_conflict_defer_autoid`, najprv sa detekujú konflikty primárnych kľúčov a unikátnych indexov, až potom sa pridelí AutoID. Zlyhanie zápisu spôsobí vrátenie posledného pridelenia AutoID. Druhé zasiahnutie toho istého cieľa konfliktu v rámci toho istého príkazu vráti `21000`. `DO UPDATE`, `DO SELECT` a `MERGE` nesú vlastné natívne chybové správy PostgreSQL.

## Druhotné schopnosti

`SessionHandle` pred plánovačom spracúva súbor rozšírených príkazov:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` a `SELECT func()` bez parametrov kompiluje a vykonáva `anydb_plpgsql`. Aktuálny hostiteľ vykonáva iba riadenie toku, priraďovanie, `RAISE` a výrazy. SQL zabudovaný do tela funkcie vráti `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` pre `anydb_trigger` registruje deskriptory. Pred a po `INSERT`/`UPDATE`/`DELETE` sa spúšťače na úrovni príkazu `BEFORE`/`AFTER` aktivujú pri každej udalosti raz. Jednoduchý protokol dopytov aj rozšírený protokol dopytov zdieľajú rovnakú cestu spúšťačov. Spúšťače na úrovni riadka a spúšťače prechodných tabuliek stále vyžadujú podporu potrubia riadkov vykonávača.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` vytvorí adresár `anydb_partition`. `partition_for(table, key)` vráti zodpovedajúcu fyzickú partíciu.
- `to_tsvector(...) @@ to_tsquery(...)` vyhodnocuje priamo `anydb_fts`. Parametre sa delia čiarkami na najvyššej úrovni; čiarky v reťazcoch sa nerozdeľujú. `LISTEN`/`UNLISTEN`/`NOTIFY` sa rozdeľujú prostredníctvom tabuľky relácie enginu. `take_notification_li()` načíta a doručí upozornenia. `NOTIFY` sa doručí až pri potvrdení transakcie. Pri vrátení transakcie alebo zlyhaní príkazu sa čakajúce položky zahodia. `rls_visible(table, cmd, ...)` pomocou `RlsPolicy`/`RlsPlan` určuje viditeľnosť riadkov.

## Topológia a ukončenie

`new()` pomocou `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` vyberie jadro. Ak `pin_cpu_li` nie je prázdne, použije sa `Placement::PinList`. Ak sa v obmedzenom kontajneri viazanie na CPU odmietne, vybrané jadro sa zachová a zaznamená sa jednoznačné varovné hlásenie.

`run_topology()` pomocou `hio::run_each` spustí skutočne `N + 1` viazaných vlákien. Každé vlákno vo svojom vnútri volá `pin_verify`. Infra jadro zhromažďuje `CoreState` zo všetkých pracovných jadier, odovzdáva prijímacie body oddelené od `ChangeWatcher` príslušným pracovným jadrám, dokončí rezovanie fakturácie a posúva bezpečnostné body GC v skutočnom klasteri. Každé pracovné jadro si vytvorí vlastný engine a spustí pracovný cyklus poskytnutý volajúcou stranou.

Infra jadro výlučne vlastní usporiadané adresárové potrubie CDC, koordináciu GC a zúčtovanie. Medzi pracovnými jadrami sa nezdieľa žiadny zapisovateľný prevádzkový stav. `CdcPipeline` premietne potvrdené zmeny do kompaktných položiek `InvalidationKey`. `ChangeWatcher` v poradí potvrdenia rozdeľuje položky procesorom neplatnosti adresára, organizácie, AutoID a partícií jednotlivých pracovných jadier. Ak sa kruhová fronta jedného pracovného jadra zaplní, aktualizácie sa zlúčia do jedného oznámenia o úplnej neplatnosti a po obnovení sa doručia bez tichej straty. Vložená jedno-vláknová asémbláž zdieľa ten istý bod `ChangeWatcher` ako `run_topology`.

Singleton slot je atomická vlajka na úrovni procesu. Vytvorenie druhej inštancie v rovnakom procese vráti `Error::DuplicateInstance`. Po uvoľnení prvej inštancie sa táto vlajka odstráni. `shutdown()` zastaví prijímanie úloh a uvoľní vlajku bez vytvorenia akýchkoľvek zostávajúcich identifikátorov.
