# anydb

`anydb` je vestavěný engineový crate pro anydb: sestavuje „jedno jádro Infra/CDC/GC + N pracovních jader SQL“ v rámci jednoho procesu, přímo volá katalog, exekutor a klienta TiKV a obchází kódování a dekódování protokolu PostgreSQL Wire.

Řeší dvě kategorie problémů:

- Aplikace nebo testy potřebují spustit skutečný víceuživatelský SQL engine ve stejném procesu bez síťové ani protokolové zátěže;
- Démon `anydbd` potřebuje znovu použitelné runtimeové zázemí: výběr jader, jejich vazba, vysílání neplatnosti mezi jádry, agregace fakturace a plynulé vypnutí jsou zde centralizovány.

## Rychlý start

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // přidá 1 jádro Infra, celkem 3 jádra
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` má na každý vláken pouze jeden instanční slot. Duplicitní vytvoření vrátí `Error::DuplicateInstance`; instanci lze znovu vytvořit po zrušení té první.

## Typy jader

- `AnyDbInstance`: vlastní jádro Infra a `worker_core_cnt` pracovních jader; odpovídá za výběr jader, seřazené vysílání neplatnosti CDC, fakturaci a řídicí fronty.
- `SessionHandle`: vestavěný SQL handle typu `!Send` vázaný na aktuální reactor. Příkazy se provádějí přes `anydb_parser -> anydb_plan -> anydb_exec`; virtuální tabulky syntetizuje `anydb_sysview` a `EXPLAIN` vykresluje `anydb_gen`. Podporuje JOIN více tabulek, `WHERE`, agregace, okenní funkce, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explicitní transakce a rozšířené parametry protokolu.
- `PgOrgAuth`: rozlišení přihlášení a přijímání připojení na základě `OrgPlane`, směrování v pořadí TLS SNI, parametr `org`, `user@org` a výchozí org, a vynucování limitů připojení na úrovni org/databáze/role prostřednictvím `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementuje `SqlSessionSpi`, takže `pg/server` jej může přímo ovládat přes připojení PG Wire.
- `EmbedReplBackend`: implementuje `ReplBackend` z `pg/repl`; sloty a vodítka snímku využívají optimistické transakce Percolator pro atomické porovnání a zápis, přičemž tok změn pochází z CDC stejného keyspaceu.
- `UsageFlushMsg`: `Copy` řádek fakturace odesílaný z pracovních jader do jádra Infra prostřednictvím `hio::chan`.

## Přepínače funkcí

Funkce `pg` povolí celý řetězec provádění SQL, úroveň Tier-2, fulltextové vyhledávání a funkce segmentace, přičemž přetahuje závislosti jako `sql/*`, `anydb_fts` a `anydb_partition`; `mariadb`, `oracle` a `valkey` zatím pouze registrují své popisky `EngineModuleSpi` bez přetahování SQLového stacku.

Pokud je potřeba pouze databázový engine jiný než PostgreSQL, použijte `--no-default-features --features valkey` (nebo `mariadb`, `oracle`): zabudovaná vrstva pak poskytuje pouze konfiguraci, popisky modulů, metriky za běhu a billingové úseky, zatímco SQL typy jako `AnyDbInstance` a `EmbedSqlSession` jsou vyloučeny z kompilace.

## Konfigurace

`AnyDbConfig` pokrývá keyspace, výběr jader, work_mem, ladění TiKV 9, kompresi gRPC, mezipaměť AutoID, TLS, proplachování billingu a placeholdery pro studenou úroveň. Je-li `pd_endpoint_li` prázdné, použije se deterministická mocková cluster v procesu; je-li neprázdné, připojí se k PD, vyřeší nebo vytvoří keyspace, objeví store a zřídí skutečného klienta TiKV.

`tls_mode_explicit` zaznamenává, zda byl režim explicitně stanoven operátorem: pouze odvozený režim se povýší na `allow`, jsou-li dostupné certifikáty, zatímco explicitní `disabled` zůstává beze změny. `auto_create_keyspace` řídí, zda se keyspace vytvoří, pokud chybí.

Klíčová omezení:

- `default_org_timeout` je pouze šablona pro okamžik vytváření pro `CREATE ORG`; výchozí hodnota `0` znamená žádné omezení. Globální tvrdý limit timeoutu za běhu neexistuje.
- Timeout relace se určuje výběrem nenulového minima napříč úrovněmi org, databáze, role a relace; příkaz `SET ... = 0` ani přehnaná hodnota nemohou překonat nenulový limit vyšší úrovně.
- Výchozí hodnoty `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Výchozí hodnota `cold_store` je `None`.

## Semantika provádění instrukcí

- Objekt `SimpleQuery` může obsahovat více výroků: `execute_simple` je provádí postručně na hranicích stanovených parserem, vrací výstup každého výrodu a zastaví se při první chybě. Chyba v explicitní transakci způsobí rollback aktuální transakce a přejde do stavu `Failed`. Příkazy `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` udržují hloubku savepointu v rámci aktuální transakce; jejich použití mimo transakci vrací `25P01`. Příkaz `BEGIN ISOLATION LEVEL ...` zahájí transakci na požadované úrovni izolace; write-skew v seriovatelných transakcích je v okamžiku commitu zamítnut validací predikátu a vrací `40001`.
- Čekající Portál materializuje a ukládá do mezipaměti všechny řádky při prvním `Execute`; následující volání `Execute` pouze vrací část podle offsetu a neopakuje DML. Časové limity se kontrolují před vazbou.
- CTE s úpravami dat nejprve provedou `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializují vrácené řádky do relace `VALUES` a teprve poté provedou hlavní výrok; CTE s úpravami bez `RETURNING` nejsou podporovány. V implicitních transakcích se celý výrok potvrzuje v rámci téže transakce.
- SQL kurzory se v rámci transakce materializují prostřednictvím `DECLARE ... CURSOR FOR`. Příkazy `FETCH`/`MOVE` podporují `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` a `BACKWARD`. Příkaz `CLOSE` zavře jeden kurzor nebo všechny kurzory. Nezadržené kurzory se zavřou při commitu nebo rollbacks. `WITH HOLD` vrací `0A000`.
- Časové značky výrodu, například `now()` a `current_timestamp`, zůstávají konzistentní napříč všemi řádky a výrazy v rámci téhož výrodu.
- DML bez `RETURNING` i tak generuje `INSERT 0 N`, `UPDATE N` a `DELETE N` na základě skutečného počtu ovlivněných řádků.
- `ON CONFLICT DO UPDATE` přepisuje pouze sloupce `SET` z řádku, který způsobil konflikt. Do výrazů se mohou zapojovat jak sloupce `EXCLUDED`, tak sloupce cílové tabulky. Když je zapnuto `anydb.on_conflict_defer_autoid`, konflikty primárního klíče a unikátních indexů se detekují před přiřazením AutoID. Chyba zápisu způsobí rollback posledního přiřazení AutoID. Druhá kolize se stejným cílem konfliktu v rámci téhož příkazu vrací `21000`. `DO UPDATE`, `DO SELECT` a `MERGE` každý nesou vlastní nativní chybovou zprávu PostgreSQL.

## Funkce 2. úrovně

`SessionHandle` zpracovává sadu rozšířených výroků před plánovačem:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` a `SELECT func()` bez parametrů jsou kompilovány a spuštěny prostřednictvím `anydb_plpgsql`. Aktuální hostitel provádí pouze řízení toku, přiřazení, `RAISE` a výrazy. SQL vložený do těla funkce vrací `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registruje deskriptory pro `anydb_trigger`. Před `INSERT`/`UPDATE`/`DELETE` i po nich se vyvolá příkazová úroveň `BEFORE`/`AFTER` spouštěč jednou za každou událost. Jednoduchý i rozšířený protokol dotazů sdílejí stejnou cestu spouštěčů. Řádkové a přechodové tabulkové spouštěče stále vyžadují řádkovou pipeline interpreta.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` vytvoří adresář `anydb_partition`. `partition_for(table, key)` vrací odpovídající fyzickou partici.
- `to_tsvector(...) @@ to_tsquery(...)` je vyhodnocen přímo prostřednictvím `anydb_fts`. Parametry se dělí podle horní úrovně čárek. Čárky uvnitř řetězců se nedělí. `LISTEN`/`UNLISTEN`/`NOTIFY` se zpracovávají přes tabulku naslouchání relace v jádře. `take_notification_li()` načte a doručí oznámení. `NOTIFY` je doručeno až při commitu transakce. Nevyřízené položky se zahodí při rollbacku nebo selhání příkazu. `rls_visible(table, cmd, ...)` určuje viditelnost řádků pomocí `RlsPolicy`/`RlsPlan`.

## Topologie a vypnutí

`new()` vybere jádro pomocí `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Pokud `pin_cpu_li` není prázdné, použije se `Placement::PinList`. Pokud je vazba CPU v omezeném kontejneru odmítnuta, vybrané jádro se zachová a zaloguje se jedna explicitní výstraha.

`run_topology()` pomocí `hio::run_each` spustí skutečných `N + 1` vázaných vláken. Každé vlákno interně volá `pin_verify`. Jádro Infra shromažďuje `CoreState` ze všech pracovních jader, předává přijímací koncové body rozdělené z `ChangeWatcher` odpovídajícím pracovním jádrům, finalizuje účtové úseky a posouvá bezpečné body GC na skutečním clusteru. Každé pracovní jádro si sestaví vlastní engine a spustí pracovní smyčku dodanou volajícím.

Infra core výhradně vlastní pořadovaný katalogový pipeline CDC, koordinaci GC i dokončení fakturace. Worker cores nesdílejí zápisové obchodní stavy. `CdcPipeline` projektuje commitnuté změny do kompaktních záznamů `InvalidationKey`. `ChangeWatcher` je doručuje v pořadí commitů do invalidačních handlerů katalogu, org, AutoID a partice každého worker core. Když je ring queue worker core plná, aktualizace se sjednotí do jediné plné invalidace a jsou doručeny po obnovení, bez tiché ztráty. Vložená jednovláknová sestava a `run_topology` sdílejí stejné koncové body `ChangeWatcher`.

Singleton slot je atomická vlajka na úrovni procesu. Druhá instance ve stejném procesu vrací `Error::DuplicateInstance`. Vlajka se uvolní po uvolnění první instance. `shutdown()` přestane přijímat práci a uvolní vlajku. Nevznikají zbytkové handlery.
