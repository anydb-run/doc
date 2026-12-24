# anydb

`anydb` je vestavěný engine crate pro anydb: v rámci jednoho procesu sestavuje „jedno jádro Infra/CDC/GC + N pracovních jader SQL", přímo volá adresář, exekutor a klient TiKV a obchází kódování/dekodování protokolu PostgreSQL Wire.

Řeší dvě kategorie problémů:

- Aplikace nebo test potřebuje v témže procesu spustit skutečný víceuživatelský SQL engine a přitom nemusí nést síťovou ani protokolovou zátěž;
- Daemon `anydbd` potřebuje znovu použitelnou základnu runtime: výběr jader, vazba, šíření neplatnosti mezi jádry, agregace účtování i elegantní vypnutí jsou soustředěny právě zde.

## Rychlý start

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Přidat 1 jádro Infra, celkem 3 jádra
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` má pro každý vlak pouze jednu pozici instance. Opakované vytvoření vrátí `Error::DuplicateInstance`; novou instanci lze vytvořit až po uvolnění té první.

## Typy jader

- `AnyDbInstance`: obsahuje jádro Infra a `worker_core_cnt` pracovních jader; odpovídá za výběr jader, seřazené šíření neplatnosti CDC, účtování a řídicí fronty.
- `SessionHandle`: vestavěný SQL handle typu `!Send` vázaný na aktuální Reactor. Příkazy se provádějí přes `anydb_parser -> anydb_plan -> anydb_exec`; virtuální tabulky syntetizuje `anydb_sysview` a `EXPLAIN` vykresluje `anydb_gen`. Podporuje JOINy více tabulek, `WHERE`, agregace, okenní funkce, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explicitní transakce i parametry rozšířených protokolů.
- `PgOrgAuth`: ověřování přihlášení a přijímání připojení založené na `OrgPlane`. Směruje podle pořadí TLS SNI, parametru `org`, `user@org` a výchozího tenantu a prostřednictvím `SYS_CONN_LEASE` vynucuje omezení připojení na úrovni tenantu/databáze/role.
- `EmbedSqlSession`: implementuje `SqlSessionSpi`, takže `pg/server` jej může přímo ovládat prostřednictvím připojení PG Wire.
- `EmbedReplBackend`: implementuje `ReplBackend` v `pg/repl`; sloty a vodítka snímku využívají optimistické transakce Percolator k atomárnímu porovnání a nastavení (CAS), přičemž tok změn pochází ze stejného prostoru klíčů CDC.
- `UsageFlushMsg`: útržka účtování `Copy`, kterou pracovní jádra odesílají přes `hio::chan` jádru Infra.

## Funkční přepínače

Funkce `pg` umožňuje kompletní řetězec provádění SQL, Tier-2, fulltextové vyhledávání a funkce particionování a zavádí závislosti jako `sql/*`, `anydb_fts` a `anydb_partition`; funkce `mariadb`, `oracle` a `valkey` v současnosti registrují pouze své deskriptory `EngineModuleSpi` a nezavádějí SQL stack.

Pokud potřebujete pouze enginy jiné než PostgreSQL, použijte `--no-default-features --features valkey` (nebo `mariadb`, `oracle`): vestavěná vrstva tehdy vystavuje pouze konfiguraci, deskriptory modulů, metriky runtime a útržky účtování; SQL typy jako `AnyDbInstance` a `EmbedSqlSession` se nezkompilují.

## Konfigurace

`AnyDbConfig` zahrnuje prostor klíčů, výběr jader, pracovní paměť, ladění TiKV 9, kompresi gRPC, mezipaměť AutoID, TLS, zapisování údajů o účtování i zástupné prvky pro chladné úložiště. Je-li `pd_endpoint_li` prázdné, použije se deterministická simulace clusteru v rámci procesu; není-li prázdné, připojí se k PD, analyzuje nebo vytvoří prostor klíčů, objeví uzly úložiště a vytvoří skutečný klient TiKV.

`tls_mode_explicit` zaznamenává, zda byl tento režim explicitně nastaven operátorem. Jsou-li k dispozici certifikáty, odvozený režim se zvýší na `allow`, zatímco explicitně nastavený `disabled` zůstane beze změny. `auto_create_keyspace` určuje, zda se prostor klíčů automaticky vytvoří, pokud chybí.

Omezení prostoru klíčů:

- `default_org_timeout` slouží pouze jako šablona při vytváření pomocí `CREATE ORG`; výchozí `0` znamená žádné omezení. V runtime neexistuje žádné globální horní omezení doby čekání.
- Časový limit relace určuje nejnižší nenulová hodnota na úrovních organizace, databáze, role a relace; `SET ... = 0` ani příliš vysoká hodnota nemohou přepsat nenulový limit nadřazené úrovně.
- Výchozí hodnoty `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` má výchozí hodnotu `None`.

## Semantika provádění instrukcí

- `SimpleQuery` může obsahovat více příkazů: `execute_simple` je provádí jeden po druhém podle hranic určených parserem, vrací výstup každého příkazu a zastaví se při prvním selhání. Selhání v rámci explicitní transakce provede rollback aktuální transakce a převede ji do stavu `Failed`. Příkazy `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` udržují hloubku záchranných bodů v rámci aktuální transakce; jejich použití mimo transakci vrátí `25P01`. `BEGIN ISOLATION LEVEL ...` zahajuje transakci s požadovanou úrovní izolace; odchylky zápisů v serializovatelných transakcích jsou při commitu odmítnuty pomocí predikátové kontroly a vrátí `40001`.
- Nevyřízený Portal se při prvním `Execute` materializuje a uloží všechny řádky do mezipaměti; následující volání `Execute` pouze oříznou výsledek podle offsetu a nespouštějí DML znovu. Časové limity se kontrolují před vazbou.
- CTE upravující data nejprve provedou `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializují vrácené řádky jako relaci `VALUES` a poté provedou hlavní příkaz; modifikační CTE bez `RETURNING` nejsou podporována. V rámci implicitní transakce se celý příkaz commitne v jedné transakci.
- SQL kurzory se v rámci transakce materializují pomocí `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` podporují `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` a `BACKWARD`. `CLOSE` zavře jeden kurzor nebo všechny kurzory. Kurzory, které nejsou drženy, se zavřou při potvrzení nebo vrácení transakce. `WITH HOLD` vrací `0A000`.
- Časová razítka příkazů (například `now()` a `current_timestamp`) zůstávají konzistentní mezi všemi řádky a výrazy v rámci jednoho příkazu.
- DML bez `RETURNING` podle skutečného počtu ovlivněných řádků stále generuje `INSERT 0 N`, `UPDATE N` a `DELETE N`.
- `ON CONFLICT DO UPDATE` přepisuje sloupce v klauzuli `SET` pouze hodnotami z konfliktního řádku. Do výpočtu výrazů lze zahrnout jak sloupce z `EXCLUDED`, tak sloupce cílové tabulky. Po povolení `anydb.on_conflict_defer_autoid` se nejprve zkontrolují konflikty primárních klíčů a unikátních indexů a až poté se přidělí AutoID. Neúspěšný zápis vrátí poslední přidělení AutoID zpět. Druhý zásah do stejného konfliktního cíle v rámci jednoho příkazu vrátí `21000`. `DO UPDATE`, `DO SELECT` a `MERGE` nesou vlastní nativní chybové zprávy PostgreSQL.

## Druhotné kapacity

`SessionHandle` zpracovává před plánovačem sadu rozšířených příkazů:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` a `SELECT func()` bez parametrů kompiluje a provádí `anydb_plpgsql`. Aktuální hostitel provádí pouze řídicí struktury, přiřazení, `RAISE` a výrazy. SQL vložený do těla funkce vrátí `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registruje deskriptory pro `anydb_trigger`. Před příkazy `INSERT`/`UPDATE`/`DELETE` a po nich se spouštěče na úrovni příkazu `BEFORE`/`AFTER` aktivují jednou pro každou událost. Protokol jednoduchých dotazů i protokol rozšířených dotazů sdílejí stejnou cestu spouštěčů. Spouštěče na úrovni řádku a spouštěče přechodných tabulek stále vyžadují podporu řádkového zpracování ze strany vykonávače.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` vytvoří adresář `anydb_partition`. `partition_for(table, key)` vrátí odpovídající fyzickou partici.
- `to_tsvector(...) @@ to_tsquery(...)` vyhodnocuje přímo `anydb_fts`. Parametry jsou odděleny čárkami na nejvyšší úrovni; čárky uvnitř řetězců se nerozdělují. `LISTEN`/`UNLISTEN`/`NOTIFY` se šíří prostřednictvím tabulky sledování relací enginu. `take_notification_li()` načítá a doručuje oznámení. `NOTIFY` doručuje oznámení pouze při potvrzení transakce. Při vrácení transakce nebo selhání příkazu se čekající položky zahodí. `rls_visible(table, cmd, ...)` určuje viditelnost řádků pomocí `RlsPolicy`/`RlsPlan`.

## Topologie a vypnutí

`new()` vybere jádro pomocí `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Je-li `pin_cpu_li` nenulové, použije se `Placement::PinList`. Pokud je vazba na CPU v omezeném kontejneru zamítnuta, vybrané jádro se ponechá a zaznamená se jednoznačná varovná zpráva do logu.

`run_topology()` pomocí `hio::run_each` spustí skutečných `N + 1` vázaných vláken. Každé vlákno uvnitř zavolá `pin_verify`. Jádro Infra shromažďuje `CoreState` ze všech pracovních jader, předává přijímací konce rozdělené z `ChangeWatcher` příslušným pracovním jádrům, dokončuje segmentaci fakturace a posouvá bezpečnostní body GC ve skutečném clusteru. Každé pracovní jádro si vytvoří vlastní engine a spustí pracovní smyčku poskytnutou volajícím.

Jádro Infra výhradně spravuje uspořádané adresářové kanály CDC, koordinaci GC a vyúčtování. Mezi pracovními jádry se nesdílejí zapisovatelné obchodní stavy. `CdcPipeline` promítá potvrzené změny do kompaktních záznamů `InvalidationKey`. `ChangeWatcher` doručuje tyto záznamy v pořadí potvrzení procesorům neplatnosti adresářů, organizací, AutoID a partií jednotlivých pracovních jader. Když se kruhová fronta konkrétního pracovního jádra zaplní, aktualizace se sloučí do jediného oznámení úplné neplatnosti a doručí se po obnovení, přičemž nedojde k jejich tichému ztracení. Vestavěné jednosmyčkové assemblery sdílejí se `run_topology` stejné konce `ChangeWatcher`.

Slot singletonu představuje atomickou vlajku na úrovni procesu. Při vytvoření druhé instance ve stejném procesu se vrátí `Error::DuplicateInstance`. Po uvolnění první instance se tato vlajka zruší. `shutdown()` zastaví příjem úloh a uvolní tuto vlajku, aniž by zanechal jakékoli zbytkové deskriptory.
