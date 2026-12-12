# anydb

`anydb` je vložený engine crate pre anydb: v rámci procesu zostavuje „jedno jadro Infra/CDC/GC + N pracovných jadier SQL“, priamo volá katalog, exekútor a klienta TiKV a preskakuje kódovanie/dekódovanie protokolu PostgreSQL Wire.

Rieši dva typy problémov:

- Aplikácia alebo test potrebuje v rovnakom procese spúšťať skutočný viaczáväzkový SQL engine bez navyšovania nákladov na sieť a protokol;
- Démon `anydbd` potrebuje opakovane použiteľnú runtime základňu: výber jadra, priradenie, vysielanie výpadkov medzi jadrami, zbiehanie účtovania aj elegantné ukončenie sú sústredené práve tu.

## Rýchly štart

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Pridať ešte 1 jadro Infra, celkom 3 jadrá
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` má v aktuálnom vlákne iba jednu štrbinu na inštanciu. Opakované vytvorenie vráti `Error::DuplicateInstance`; po zničení prvej inštancie možno vytvoriť novú.

## Kľúčové typy

- `AnyDbInstance`: obsahuje jadro Infra a `worker_core_cnt` pracovných jadier; zodpovedá za výber jadra, usporiadané vysielanie výpadkov CDC, účtovanie a riadiace fronty.
- `SessionHandle`: vložený SQL handle typu `!Send` viazaný na aktuálny reactor. Výrazy sa vykonávajú cez `anydb_parser -> anydb_plan -> anydb_exec`, virtuálne tabuľky syntetizuje `anydb_sysview`, `EXPLAIN` renderuje `anydb_gen`; podporuje JOIN viacerých tabuľiek, `WHERE`, agregácie, okenné funkcie, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explicitné transakcie a rozšírené parametre protokolu.
- `PgTenantAuth`: analýza prihlásenia a vstupná kontrola pripojenia založená na `TenantPlane`. Podľa poradia TLS SNI, parametra `tenant`, `user@tenant` a predvoleného tenantu smeruje pripojenie a prostredníctvom `SYS_CONN_LEASE` uplatňuje strop počtu pripojení na úrovni tenantu, databázy a role.
- `EmbedSqlSession`: implementuje `SqlSessionSpi` a umožňuje `pg/server` priamo ovládať pripojenie PG Wire.
- `EmbedReplBackend`: implementuje `ReplBackend` z `pg/repl`; sloty a hladiny snapshotov sa pomocou optimistických transakcií Percolator atomárne upravujú cez compare-and-put, pričom tok zmien pochádza z CDC rovnakého keyspaceu.
- `UsageFlushMsg`: rez účtovania pre `Copy`, ktorý sa cez `hio::chan` posiela z pracovného jadra na jadro Infra.

## Funkcionálne prepínače

Funkcionalita `pg` aktivuje kompletný reťazec vykonávania SQL, Tier-2, fulltextové vyhľadávanie a možnosti partícií a zároveň sťahuje závislosti ako `sql/*`, `anydb_fts` a `anydb_partition`. `mariadb`, `oracle` a `valkey` v súčasnosti registrujú iba vlastné deskriptory `EngineModuleSpi` a neimportujú SQL stack.

Ak je potrebný iba engine iný než PostgreSQL, možno použiť `--no-default-features --features valkey` (alebo `mariadb` či `oracle`): vstavaná vrstva potom vystavuje iba konfiguráciu, deskriptory modulov, runtime metriky a rezy účtovania; SQL typy ako `AnyDbInstance` a `EmbedSqlSession` sa do kompilácie nezahŕňajú.

## Konfigurácia

`AnyDbConfig` prepisuje keyspace, výber jadra, work_mem, 9 optimalizácií TiKV, kompresiu gRPC, vyrovnávaciu pamäť AutoID, TLS, zapisovanie účtovných údajov a zástupný prvok chladnej vrstvy. Ak je `pd_endpoint_li` prázdne, použije sa deterministický mock cluster v rámci procesu; ak nie je prázdne, pripojí sa k PD, analyzuje alebo vytvorí keyspace, objaví store a vytvorí skutočného klienta TiKV.

`tls_mode_explicit` zaznamenáva, či bol režim explicitne nastavený používateľom: iba odvodzený režim sa pri úplných certifikátoch zvýši na `allow`, zatiaľ čo explicitne nastavené `disabled` zostáva nezmenené. `auto_create_keyspace` určuje, či sa keyspace vytvorí, ak chýba.

Hlavné obmedzenia:

- `default_tenant_timeout` slúži iba ako šablóna doby vytvorenia pre `CREATE TENANT`; predvolená hodnota `0` znamená neobmedzenú dobu a počas prevádzky neexistuje žiadny globálny pevný strop časového limitu.
- Časový limit relácie sa určuje ako najmenšia nenulová hodnota zo štyroch úrovní – tenantu, databázy, role a relácie. Ani `SET ... = 0`, ani mimoriadne vysoká hodnota nedokážu prekročiť nenulový strop vyššej úrovne.
- `autoid` má predvolene `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` a `max_step_i32 = 4096`.
- `cold_store` má predvolene hodnotu `None`.

## Sémantika vykonávania výrazov

- `SimpleQuery` môže obsahovať viacero výrazov: `execute_simple` ich vykonáva jeden po druhom podľa hraníc určených parserom, vracia výstup každého výrazu a zastaví sa pri prvom zlyhaní. Zlyhanie v rámci explicitnej transakcie túto transakciu odvolá a prejde do stavu `Failed`. `SAVEPOINT`, `RELEASE SAVEPOINT` a `ROLLBACK TO SAVEPOINT` udržiavajú hĺbku záchranných bodov v rámci aktuálnej transakcie; mimo transakcie vrátia `25P01`. `BEGIN ISOLATION LEVEL ...` spustí transakciu s požadovanou úrovňou izolácie; pri konkurenčnom zápise do serializable transakcie sa pri commitovaní kontrola predikátu nepodarí, transakcia sa odmietne a vráti sa `40001`.
- Pozastavený Portal pri prvom `Execute` zmaterializuje všetky riadky a uloží ich do vyrovnávacej pamäte; pri nasledujúcich `Execute` iba odoberá rezy podľa posunu a DML nezopakuje. Časový limit sa kontroluje ešte pred viazaním.
- Modifikačné CTE sa najprv vykonajú ako `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, pričom vrátené riadky sa zmaterializujú ako vzťah `VALUES` a až potom sa vykoná hlavný výraz; modifikačné CTE bez `RETURNING` nie sú podporované. V rámci implicitnej transakcie sa celý výraz odovzdá v jednej transakcii.
- SQL kurzory sa v rámci transakcie materializujú príkazom `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` podporujú `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` a `BACKWARD`, pričom `CLOSE` zatvára jeden alebo všetky kurzory; pri potvrdení alebo odvolaní transakcie sa zatvoria kurzory, ktoré nie sú držané, a `WITH HOLD` vráti `0A000`.
- Časové hodnoty príkazov ako `now()` a `current_timestamp` zostávajú konzistentné medzi všetkými riadkami a výrazmi v rámci jedného príkazu.
- DML bez `RETURNING` stále generuje `INSERT 0 N`, `UPDATE N` a `DELETE N` podľa skutočného počtu ovplyvnených riadkov.
- `ON CONFLICT DO UPDATE` vychádza z konfliktového riadka a prepisuje iba stĺpce uvedené v `SET`; `EXCLUDED` a stĺpce cieľovej tabuľky môžu súčasne sa podieľať na výraze. Po zapnutí `anydb.on_conflict_defer_autoid` sa najprv zistia konflikty primárnych kľúčov a unikátnych indexov a až potom sa pridelí AutoID; pri zlyhaní zápisu sa posledné pridelenie odvolá. Druhé zasiahnutie rovnakého cieľa konfliktu v rámci toho istého príkazu vráti `21000`; `DO UPDATE`, `DO SELECT` a `MERGE` nesú vlastné pôvodné hlášky PostgreSQL.

## Schopnosti Tier-2

`SessionHandle` pred plánovačom spracúva súbor rozšírených príkazov:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` a `SELECT func()` bez parametrov sa kompilujú a vykonávajú prostredníctvom `anydb_plpgsql`. Aktuálny hostiteľ vykonáva iba riadenie toku, priraďovanie, `RAISE` a výrazy; SQL vložený do tela funkcie vráti `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` registruje deskriptory `anydb_trigger`; pred a po `INSERT`/`UPDATE`/`DELETE` sa podľa udalosti spustí raz príkazový spúšťač `BEFORE`/`AFTER`; jednoduché dopyty a rozšírený protokol dopytov používajú rovnakú cestu spúšťačov, zatiaľ čo spúšťače na úrovni riadkov a prechodné tabuľky stále vyžadujú riadkovú pipeline vykonávača.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` vytvorí adresár `anydb_partition` a `partition_for(table, key)` vráti príslušnú fyzickú partíciu.
- `to_tsvector(...) @@ to_tsquery(...)` sa vyhodnocuje priamo prostredníctvom `anydb_fts`; parametre sa rozdeľujú podľa čiarky na najvyššej úrovni, pričom čiarky v reťazcoch sa nerozdeľujú. `LISTEN`/`UNLISTEN`/`NOTIFY` sa distribuujú prostredníctvom tabuľky relácií počúvania v engine a `take_notification_li()` preberá a doručuje notifikácie. `NOTIFY` sa doručuje iba pri potvrdení transakcie; pri odvolaní alebo zlyhaní príkazu sa uložené položky zahodia. `rls_visible(table, cmd, ...)` určuje viditeľnosť riadkov pomocou `RlsPolicy`/`RlsPlan`.

## Topológia a vypínanie

`new()` vyberá jadro pomocou `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; ak `pin_cpu_li` nie je prázdne, použije sa `Placement::PinList`. Ak ohraničený kontajner odmieta viazanie CPU, vybrané jadro sa zachová a zaznamená sa jedno explicitné varovanie.

`run_topology()` pomocou `hio::run_each` spustí skutočných `N + 1` viazaných vlákien: každé vlákno vo vnútri zavolá `pin_verify`, infraštruktúrne jadro zhromaždí `CoreState` jednotlivých pracovných jadier, odovzdá prijímacie body oddelené od `ChangeWatcher` príslušným pracovným jadrám, konsoliduje účtovacie segmenty a na skutočnom klasteri posúva bezpečnostné body GC. Každé pracovné jadro si vytvorí vlastný engine a spustí pracovný cyklus poskytnutý volajúcim.

Infraštruktúrne jadro výlučne spravuje usporiadanú pipeline CDC katalógu, koordináciu GC a konsolidáciu účtovania; pracovné jadrá si medzi sebou nezdieľajú zapisovateľný prevádzkový stav. `CdcPipeline` premietne potvrdené zmeny do kompaktných `InvalidationKey`, pričom `ChangeWatcher` ich v poradí potvrdenia doručuje procesorom neplatnosti katalógu, tenantov, AutoID a partícií každého pracovného jadra; keď sa kruhová fronta pracovného jadra zaplní, zmeny sa zlúčia do jednorazovej úplnej neplatnosti a po obnovení sa doručia, bez tichého strácania balíkov. Vstavaná jednovláknová konfigurácia a `run_topology` používajú rovnaké prijímacie body `ChangeWatcher`.

Jednotlivý slot je atomická značka na úrovni procesu: druhá inštancia v tom istom procese vráti `Error::DuplicateInstance` a po zničení prvej inštancie sa značka uvoľní. `shutdown()` zastaví prijímanie práce a uvoľní túto značku; nezanecháva žiadne zostávajúce úchopy.
