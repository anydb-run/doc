# anydb

`anydb` är anydb:s inbäddade motorkrate: den sätter ihop «en Infra/CDC/GC-kärna + N SQL-arbetskärnor» inom processen, anropar direkt katalogen, exekutorerna och TiKV-klienten och hoppar över PostgreSQL Wire-kodning/avkodning.

Den löser två typer av problem:

- applikationer eller tester som behöver köra en riktig SQL-motor med flera hyresgäster i samma process utan att introducera nätverks- och protokollöverhång;
- Bakgrundstjänsten `anydbd` behöver en återanvändbar runtime-bas: kärnval, bindning, felutlysning mellan kärnor, sammanställning av förbrukningsdata och elegant nedstängning är alla centraliserade här.

## Snabbstart

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Lägg till 1 Infra-kärna till, totalt 3 kärnor
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` har endast en instansplats i den aktuella tråden. Försök att skapa en ny returnerar `Error::DuplicateInstance`; efter att den första instansen destruerats kan en ny skapas.

## Kärntyper

- `AnyDbInstance`: äger Infra-kärnan och `worker_core_cnt` arbetskärnor; ansvarar för kärnval, ordnad CDC-felutlysning, förbrukningshantering och kontrollköer.
- `SessionHandle`: `!Send`-SQL-hanterare för inbäddning, bunden till den aktuella reaktorn. Satser exekveras via `anydb_parser -> anydb_plan -> anydb_exec`, virtuella tabeller syntetiseras av `anydb_sysview` och `EXPLAIN` renderas av `anydb_gen`; stöder JOIN över flera tabeller, `WHERE`, aggregering, fönsterfunktioner, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explicita transaktioner samt utökade protokollparametrar.
- `PgTenantAuth`: inloggningsanalys och anslutningskontroll baserad på `TenantPlane`. Routing sker i ordningen TLS SNI, `tenant`-parametern, `user@tenant` och standardhyresgästen, och anslutningsgränserna för hyresgäst/databas/roll tillämpas via `SYS_CONN_LEASE` på tre nivåer.
- `EmbedSqlSession`: implementerar `SqlSessionSpi` och används av `pg/server` för att direkt driva anslutningar via PG Wire.
- `EmbedReplBackend`: implementerar `ReplBackend` i `pg/repl`; platser och snapshotnivåer hanteras med atomära compare-and-put-operationer via optimistiska Percolator-transaktioner, och ändringsflödet hämtas från CDC för samma keyspace.
- `UsageFlushMsg`: en `Copy`-förbrukningsbit som skickas från arbetskärnan till Infra-kärnan via `hio::chan`.

## Funktionsskydd

Funktionen `pg` aktiverar den kompletta SQL-exekveringskedjan, Tier-2, fulltextsökning och partitionering samt drar in beroenden som `sql/*`, `anydb_fts` och `anydb_partition`; `mariadb`, `oracle` och `valkey` registrerar för närvarande endast sina respektive `EngineModuleSpi`-beskrivare utan att importera SQL-stacken.

Vid behov av en icke-PostgreSQL-motor kan man använda `--no-default-features --features valkey` (eller `mariadb` resp. `oracle`): inbäddningslagret exponerar då endast konfiguration, modulbeskrivningar, runtime-mätvärden och förbrukningsbitar; SQL-typer som `AnyDbInstance` och `EmbedSqlSession` inkluderas inte i kompileringen.

## Konfiguration

`AnyDbConfig` täcker keyspace, kärnval, work_mem, TiKV 9-finjustering, gRPC-komprimering, AutoID-cache, TLS, förbrukningsuppdatering och platshållare för kallt lager. Om `pd_endpoint_li` är tomt används en deterministisk mock-kluster inom processen; annars ansluts PD, keyspace parsas eller skapas, stores upptäcks och en riktig TiKV-klient etableras.

`tls_mode_explicit` registrerar om läget angetts explicit av operatören: endast ett härlett läge uppgraderas till `allow` när alla certifikat finns, medan explicit `disabled` behålls oförändrat. `auto_create_keyspace` styr om keyspace ska skapas om den saknas.

Viktiga begränsningar:

- `default_tenant_timeout` är endast en skapande-mall för `CREATE TENANT`; standardvärdet `0` innebär ingen begränsning. Under körning finns ingen global strikt tidsgräns.
- Sessionstidsgränserna bestäms som det minsta icke-nollvärdet bland de fyra nivåerna hyresgäst, databas, roll och session; varken `SET ... = 0` eller extremt stora värden kan överskrida en icke-nollgräns på en högre nivå.
- `autoid` har standardvärdena `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` har standardvärdet `None`.

## Semantik för sats-exek

- En `SimpleQuery` kan innehålla flera instruktioner: `execute_simple` exekverar dem en efter en enligt de instruktionsgränser som parsern anger, returnerar utdata för varje instruktion och stoppar vid det första felet. Ett fel inom en explicit transaktion rullar tillbaka den aktuella transaktionen och går in i `Failed`-läge. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` bibehåller sparpunkternas djup inom den aktuella transaktionen; användning utanför en transaktion returnerar `25P01`. `BEGIN ISOLATION LEVEL ...` startar en transaktion med den begärda isoleringsnivån; skrivsnedvridning i serialiserade transaktioner nekas vid commit genom predikatvalidering och returnerar `40001`.
- En pausad portal materialiserar alla rader och cachar dem vid första `Execute`; efterföljande `Execute` skivar endast utifrån offset och spelar inte upp DML på nytt. Tidsöverskridning kontrolleras före bindning.
- En datamodifierande CTE exekverar först `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` och materialiserar de returnerade raderna som en `VALUES`-relation innan huvudinstruktionen exekveras; CTE:er av modifierande typ utan `RETURNING` stöds inte. Under en implicit transaktion commitas hela instruktionen inom samma transaktion.
- SQL-kursorer materialiseras inom en transaktion med `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` stöder `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` och `BACKWARD`. `CLOSE` stänger en enskild kursor eller alla kursorer. Icke-behållna kursorer stängs vid commit eller rollback; `WITH HOLD` returnerar `0A000`.
- Stamtider som `now()` och `current_timestamp` är konsekventa för alla rader och uttryck inom samma sats.
- DML utan `RETURNING` genererar fortfarande `INSERT 0 N`, `UPDATE N` och `DELETE N` baserat på det faktiska antalet påverkade rader.
- `ON CONFLICT DO UPDATE` utgår från den konfliktande raden och uppdaterar endast de kolumner som anges i `SET`. Både `EXCLUDED` och kolumner i måltabellen kan ingå i uttryck. När `anydb.on_conflict_defer_autoid` är aktiverat detekteras först konflikter mot primärnycklar och unika index, därefter allokeras AutoID. Om skrivningen misslyckas återskapas den senaste allokeringen. Om samma konfliktmål träffas en andra gång inom samma kommando returneras `21000`. `DO UPDATE`, `DO SELECT` och `MERGE` bär var och en med sig PostgreSQLs ursprungliga felmeddelande.

## Tier-2-funktionalitet

`SessionHandle` hanterar en uppsättning utökade satser före planeraren:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` samt `SELECT func()` utan parametrar kompileras och exekveras av `anydb_plpgsql`. Den nuvarande värden exekverar endast kontrollflöde, tilldelningar, `RAISE` och uttryck. SQL som är inbäddad i en funktionskropp returnerar `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registrerar en deskriptor för `anydb_trigger`. Före och efter `INSERT`/`UPDATE`/`DELETE` utlöses en satsnivåtrigger av typen `BEFORE`/`AFTER` en gång per händelse. Enkla och utökade frågeprotokoll följer samma triggerstig. Radnivå- och transition table-triggers kräver fortfarande att exekveraren använder radpipelining.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` skapar katalogen `anydb_partition`. `partition_for(table, key)` returnerar den fysiska partition som matchar.
- `to_tsvector(...) @@ to_tsquery(...)` utvärderas direkt av `anydb_fts`. Parametrarna delas upp vid kommatecken på högsta nivå; kommatecken inuti strängar delas inte upp. `LISTEN`/`UNLISTEN`/`NOTIFY` distribueras via en sessionslyssnartabell i motorn, och `take_notification_li()` hämtar och levererar meddelandena. `NOTIFY` levereras endast vid transaktionscommit; vid rollback eller satsfel kasseras tillfälligt lagrade poster. `rls_visible(table, cmd, ...)` avgör radens synlighet med hjälp av `RlsPolicy`/`RlsPlan`.

## Topologi och nedstängning

`new()` väljer en kärna med `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Om `pin_cpu_li` inte är tom används `Placement::PinList`. Om en begränsad container nekar CPU-bindning behålls den valda kärnan och en tydlig varning loggas.

`run_topology()` använder `hio::run_each` för att starta `N + 1` faktiska bundna trådar. Inom varje tråd anropas `pin_verify`. Infra-kärnan samlar in `CoreState` från alla arbetskärnor, överför mottagningsändpunkterna från `ChangeWatcher` till motsvarande arbetskärnor, komprimerar faktureringssegmenten och driver fram GC-säkerhetspunkter i det faktiska klustret. Varje arbetskärna skapar en motor och kör den arbetscykel som anroparen tillhandahåller.

Infra-kärnan har exklusiv tillgång till den ordnade CDC-pipelinen för kataloger, GC-koordinering och komprimering av fakturering. Inga skrivbara affärstillstånd delas mellan arbetskärnorna. `CdcPipeline` projicerar redan committade ändringar till kompakta `InvalidationKey`. `ChangeWatcher` levererar dem i commit-ordning till varje arbetskärnas hanterare för ogiltigförklaring av kataloger, hyresgäster, AutoID och partitioner. När arbetskärnornas cirkulära köer blir fulla slås ogiltigförklaringarna samman till en enda fullständig ogiltigförklaring som levereras efter återhämtning, utan att tyst kassera paket. Inbäddade entrådskonfigurationer och `run_topology` använder samma uppsättning `ChangeWatcher`-ändpunkter.

En singeltonplats är en atomär markör på processnivå: en andra instans inom samma process returnerar `Error::DuplicateInstance`. När den första instansen destrueras frigörs markören. `shutdown()` stoppar mottagandet av arbete och frigör markören; inga handtag lämnas kvar.
