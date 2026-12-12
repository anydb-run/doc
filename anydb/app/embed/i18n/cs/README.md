# anydb

`anydb` je vestavěný engine crate pro anydb: v rámci jednoho procesu sestavuje „jedno jádro Infra/CDC/GC + N pracovních jader SQL", přímo volá katalog, exekutor a klient TiKV a přeskočí kódování/dekódování protokolu PostgreSQL Wire.

Řeší dva typy problémů:

- Aplikace nebo testy potřebují v rámci téhož procesu spouštět skutečný víceuživatelský SQL engine bez přidaných nákladů za síť a protokoly;
- Démon `anydbd` potřebuje znovu použitelnou běhovou základnu: výběr jader, vazba, vysílání neplatnosti mezi jádry, agregace účtování a elegantní ukončení jsou soustředěny právě zde.

## Rychlý start

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // přidat ještě 1 jádro Infra, celkem 3 jádra
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` má v aktuálním vlákně pouze jednu slotovou pozici pro instanci. Opakované vytvoření vrátí `Error::DuplicateInstance`; po zničení první instance lze vytvořit novou.

## Klíčové typy

- `AnyDbInstance`: obsahuje jádro Infra a `worker_core_cnt` pracovních jader; odpovídá za výběr jader, seřazené vysílání neplatnosti CDC, účtování a řídicí fronty.
- `SessionHandle`: vestavěný SQL handle typu `!Send` vázaný na aktuální reactor. Příkazy se provádějí přes `anydb_parser -> anydb_plan -> anydb_exec`, virtuální tabulky syntetizuje `anydb_sysview` a `EXPLAIN` vykresluje `anydb_gen`; podporuje JOINy více tabulek, `WHERE`, agregace, okenní funkce, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explicitní transakce a parametry rozšířených protokolů.
- `PgTenantAuth`: analýza přihlášení a přístupová kontrola založená na `TenantPlane`. Směruje podle TLS SNI, parametru `tenant`, `user@tenant` a výchozího tenantu a prostřednictvím `SYS_CONN_LEASE` uplatňuje limity počtu připojení na třech úrovních: tenant, databáze a role.
- `EmbedSqlSession`: implementuje `SqlSessionSpi` a umožňuje `pg/server` přímo ovládat připojení PG Wire.
- `EmbedReplBackend`: implementuje `ReplBackend` z `pg/repl`; sloty a hladiny snímků se pomocí optimistických transakcí Percolator atomicky upravují operací compare-and-put a tok změn pochází z CDC stejného keyspace.
- `UsageFlushMsg`: řez účtování pro `Copy`, který se přes `hio::chan` odesílá z pracovního jádra do jádra Infra.

## Funkcionální přepínače

Funkcionalita `pg` aktivuje kompletní řetězec provádění SQL, Tier-2, fulltextové vyhledávání a možnosti particionování a stahuje závislosti jako `sql/*`, `anydb_fts` a `anydb_partition`; `mariadb`, `oracle` a `valkey` v současnosti registrují pouze své deskriptory `EngineModuleSpi` a nezavádějí SQL stack.

Pokud je zapotřebí pouze engine jiný než PostgreSQL, lze použít `--no-default-features --features valkey` (nebo `mariadb`, `oracle`): vestavěná vrstva pak vystavuje pouze konfiguraci, deskriptory modulů, běhové metriky a řezy účtování; SQL typy jako `AnyDbInstance` a `EmbedSqlSession` se do kompilace nezahrnou.

## Konfigurace

`AnyDbConfig` přepisuje keyspace, výběr jader, work_mem, ladění TiKV 9, kompresi gRPC, mezipaměť AutoID, TLS, zapisování údajů o účtování a zástupce pro chladnou vrstvu. Je-li `pd_endpoint_li` prázdné, použije se deterministický mock cluster v rámci procesu; není-li prázdné, připojí se k PD, analyzuje nebo vytvoří keyspace, objeví store a založí skutečný klient TiKV.

`tls_mode_explicit` zaznamenává, zda byl režim nastaven operátorem explicitně: pouze odvozený režim se při úplných certifikátech zvýší na `allow`, zatímco explicitně nastavený `disabled` zůstane beze změny. `auto_create_keyspace` určuje, zda se keyspace vytvoří, pokud chybí.

Hlavní omezení:

- `default_tenant_timeout` je pouze šablonou pro dobu vytvoření při `CREATE TENANT`; výchozí hodnota `0` znamená neomezenou dobu. Během provozu neexistuje žádný globální pevný limit doby čekání.
- Doba vypršení platnosti relace se určuje jako nejnižší nenulová hodnota ze čtyř úrovní: tenant, databáze, role a relace. Nastavení `SET ... = 0` ani příliš vysoká hodnota nemohou překročit nenulový limit vyšší úrovně.
- `autoid` má výchozí hodnoty `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` a `max_step_i32 = 4096`.
- `cold_store` má výchozí hodnotu `None`.

## Sémantika provádění příkazů

- Jeden `SimpleQuery` může obsahovat více příkazů: `execute_simple` je provádí jeden po druhém podle hranic příkazů určených analyzátorem, vrací výstup každého příkazu a zastaví se při selhání prvního. Selhání v rámci explicitní transakce provede rollback aktuální transakce a převede ji do stavu `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` udržují hloubku záchranných bodů v rámci aktuální transakce; použití mimo transakci vrátí `25P01`. `BEGIN ISOLATION LEVEL ...` zahájí transakci s požadovanou izolační úrovní; zápisové zkreslení u serializačních transakcí se při komitaci zamítne kontrolou predikátu a vrátí se `40001`.
- Pozastavený Portal při prvním `Execute` zmaterializuje všechny řádky a uloží je do mezipaměti; následné `Execute` pouze odebírá řádky podle posunu a rozsahu a DML znovu nespouští. Časový limit se kontroluje před vazbou.
- CTE s datovými úpravami nejprve provede `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, zmaterializuje vrácené řádky jako relaci `VALUES` a poté provede hlavní příkaz; CTE s úpravami bez `RETURNING` nejsou podporována. V implicitní transakci se celý příkaz komituje v rámci jedné transakce.
- SQL kurzory jsou v rámci transakce materializovány pomocí `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` podporují `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` a `BACKWARD`. `CLOSE` zavře jeden nebo všechny kurzory; při potvrzení nebo vrácení se zavřou kurzory, které nejsou drženy. `WITH HOLD` vrací `0A000`.
- Čas vracený příkazy jako `now()` a `current_timestamp` zůstává konzistentní mezi všemi řádky a výrazy v rámci jednoho příkazu.
- DML bez `RETURNING` stále generuje `INSERT 0 N`, `UPDATE N` a `DELETE N` podle skutečného počtu ovlivněných řádků.
- `ON CONFLICT DO UPDATE` vychází z konfliktního řádku a přepisuje pouze sloupce uvedené v `SET`; `EXCLUDED` i sloupce cílové tabulky mohou současně účastnit výrazu. Po zapnutí `anydb.on_conflict_defer_autoid` se nejprve zjistí konflikty primárního klíče a unikátních indexů a poté se přidělí AutoID; při neúspěšném zápisu se poslední přidělení vrátí. Druhé zasažení stejného konfliktního cíle v rámci stejného příkazu vrací `21000`; `DO UPDATE`, `DO SELECT` a `MERGE` přitom nesou původní upozornění PostgreSQL.

## Schopnosti úrovně Tier-2

`SessionHandle` před plánovačem zpracovává sadu rozšířených příkazů:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` a `SELECT func()` bez parametrů kompiluje a provádí `anydb_plpgsql`. Současný hostitelský modul provádí pouze řídicí struktury, přiřazení, `RAISE` a výrazy; SQL vložený do těla funkce vrací `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` registruje deskriptory `anydb_trigger`; před `INSERT`/`UPDATE`/`DELETE` a po nich se podle události spustí po jednom příkazovém spouštěči `BEFORE`/`AFTER`. Jednoduché i rozšířené dotazy procházejí stejnou cestou spouštění; spouštěče na úrovni řádku a s přechodovou tabulkou však stále vyžadují řádkový zpracovatelský průchod vykonávače.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` vytvoří adresář `anydb_partition`; `partition_for(table, key)` vrátí fyzickou partici, na kterou klíč dopadá.
- `to_tsvector(...) @@ to_tsquery(...)` vyhodnocuje přímo `anydb_fts`; parametry se rozdělují podle čárek na nejvyšší úrovni, čárky uvnitř řetězců se nerozdělují. `LISTEN`/`UNLISTEN`/`NOTIFY` se šíří prostřednictvím tabulky přihlášení relací uvnitř enginu a `take_notification_li()` je odebírá a doručuje. `NOTIFY` se doručuje pouze při potvrzení transakce; při vrácení nebo selhání příkazu se dočasně uložené položky zahodí. `rls_visible(table, cmd, ...)` určuje viditelnost řádků pomocí `RlsPolicy`/`RlsPlan`.

## Topologie a vypnutí

`new()` vybírá jádro pomocí `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; pokud je `pin_cpu_li` nenulové, použije se `Placement::PinList`. Omezené kontejnery odmítnou svázání s CPU, ponechají vybrané jádro a zaznamenají jedno explicitní varování.

`run_topology()` pomocí `hio::run_each` spustí skutečných `N + 1` svázaných vláken. Každé vlákno uvnitř zavolá `pin_verify`; infrastrukturní jádro shromáždí `CoreState` všech pracovních jader, předá přijímací koncové body oddělené z `ChangeWatcher` příslušným pracovním jádrům, finalizuje účtovatelné řezy a na skutečném clusteru posouvá bezpečnostní body GC. Každé pracovní jádro si založí vlastní engine a spustí pracovní cyklus předaný volajícím.

Infrastrukturní jádro výhradně spravuje seřazený pipeline CDC katalogu, koordinaci GC a finalizaci účtování; pracovní jádra si mezi sebou nesdílejí zapisovatelný provozní stav. `CdcPipeline` promítá potvrzené změny do kompaktních `InvalidationKey`, zatímco `ChangeWatcher` je v pořadí potvrzení doručuje procesorům neplatnosti katalogu, tenantů, AutoID a partií každého pracovního jádra. Když se kruhová fronta pracovního jádra zaplní, změny se sloučí do jednorázové úplné neplatnosti a po obnovení se znovu doručí; balíčky se tiše neztrácejí. Vestavěná jednosoupravová konfigurace i `run_topology` používají stejné koncové body `ChangeWatcher`.

Jednotlivý slot je atomická značka na úrovni procesu: druhá instance v témže procesu vrátí `Error::DuplicateInstance` a po zničení první instance se značka uvolní. `shutdown()` zastaví příjem úloh a uvolní tuto značku; nezanechá žádné rezidua.
