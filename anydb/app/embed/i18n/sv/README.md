# anydb

`anydb` är anydbs inbäddade motor-crate: den sätter ihop "en Infra/CDC/GC-kärna + N SQL-arbetkärnor" i processen, anropar katalog, executor och TiKV-klient direkt, och kringgår kodning/avkodning på PostgreSQL Wire.

Den adresserar två kategorier av problem:

- När en applikation eller test behöver köra en riktig multitentant-SQL-motor i samma process utan nätverks- eller protokollkostnad;
- `anydbd`-daemonen kräver en återanvändbar runtime-bas: kärnaval, bindning, invaliditetsutstrålning mellan kärnor, aggregering av fakturering och elegant stängning är alla samlade här.

## Snabbstart

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Lägg till 1 Infra-kärna, totalt 3 kärnor
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` har endast en instansslot per tråd. Dubbletskapande returnerar `Error::DuplicateInstance`; den första instansen måste släppas innan en ny kan skapas.

## Kärntyper

- `AnyDbInstance`: äger Infra-kärnan och `worker_core_cnt` arbetkärnor; ansvarar för kärnaval, ordnad CDC-invaliditetsutstrålning, fakturering och kontrollek.
- `SessionHandle`: en `!Send`-inbäddad SQL-handtagare bunden till aktuell Reactor. Uttryck exekveras via `anydb_parser -> anydb_plan -> anydb_exec`; virtuella tabeller syntetiseras av `anydb_sysview`, `EXPLAIN` renderas av `anydb_gen`. Stödjer JOIN över flera tabeller, `WHERE`, aggregationer, fönktfunktioner, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explicit transaktioner och utökade protokollparametrar.
- `PgOrgAuth`: inloggningsupplösning och anslutningsinsläpp baserat på `OrgPlane`, routing i ordningen TLS SNI, `org`-parameter, `user@org`, standardtenant, samt genomförande av anslutningsbegränsningar på tenant-/databas-/rollnivå via `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementerar `SqlSessionSpi`, vilket gör att `pg/server` kan drivas direkt via PG Wire-anslutning.
- `EmbedReplBackend`: implementerar `ReplBackend` i `pg/repl`; slotar och snapshotvattenstån använder optimistiska Percolator-transaktioner för atomar jämför-och-sätt (CAS), ändringsströmmen härrör från CDC i samma nymlutrymme.
- `UsageFlushMsg`: `Copy`-faktureringsskivor som skickas från arbetkärnor till Infra-kärnan via `hio::chan`.

## Funktionsflaggor

`pg`-funktionen kan aktivera den fullständiga SQL-exekveringskedjan, Tier-2, fulltextsökning och partitionering samt införa beroenden som `sql/*`, `anydb_fts` och `anydb_partition`; medan `mariadb`, `oracle` och `valkey` för närvarande bara registrerar sina respektive `EngineModuleSpi`-deskriptorer utan att införa SQL-stången.

När endast en icke-PostgreSQL-motor behövs, använd `--no-default-features --features valkey` (eller `mariadb`, `oracle`): inbäddat lager exponerar då bara konfiguration, moduldeskriptorer, runtimeindikatorer och faktureringsskivor, medan SQL-typer som `AnyDbInstance` och `EmbedSqlSession` inte kompileras in.

## Konfiguration

`AnyDbConfig` täcker nymlutrymme, kärnaval, arbetsminne, TiKV 9-optimering, gRPC-kompression, AutoID-cache, TLS, faktureringsskivor och kallt lagringsplaceholder. När `pd_endpoint_li` är tom, används en deterministisk simulerad kluster i processen; när den är inte tom, ansluts PD, nymlutrymme skapas eller upptäcks, lagringsnoder upptäcks och en verklig TiKV-klient etableras.

`tls_mode_explicit` dokumenterar om läget angavs explicit av operatören: när certifikat är tillgängliga, föras endast infererade lägen upp till `allow`, medan explicit angiven `disabled` förblir oförändrad. `auto_create_keyspace` styr om nymlutrymme skapas automatiskt när det saknas.

Nyckelbegränsningar:

- `default_org_timeout` fungerar enbart som mall vid skapning med `CREATE ORG`; standardvärdet `0` innebär obegränsad. Det finns ingen global tidsgräns i körning.
- Sessions tidsgräns bestäms av det minsta icke-nollvärdet över organisation-, databas-, roll- och sessionströtter; `SET ... = 0` eller för stora värden kan inte åsidosätta icke-nollvärden på överordnade trötter.
- `autoid` standardvärden: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` är som standard `None`.

## Semantik för satsutkörning

- `SimpleQuery` kan innehålla flera uttryck: `execute_simple` exekverar dessa uttryck ett i taget enligt gränserna som parsern anger, returnerar varje uttrycks utdata och stannar vid första fel. Ett fel inom en explicit transation rullar tillbaka den aktuella transationen och sätter status till `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` upprätthåller sparpostdjup inom den aktuella transationen; att använda dem utan transation returnerar `25P01`. `BEGIN ISOLATION LEVEL ...` startar transationen med den efterfrågade isoleringsnivån; skrivavvikelser i serialiserbara transationer avvisas vid commit genom predikatvalidering och `40001` returneras.
- En väntande Portal materialiseras och cachar alla rader vid första `Execute`-anrop; senare `Execute`-anrop klipper endast resultatet efter offset utan att spela om DML. Tidsgräns kontrolleras före bindning.
- Dataändrande CTE exekverar först `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialiserar de returnerade raderna som en `VALUES`-relation och exekverar sedan huvuduttrycket; ändrande CTE utan `RETURNING` stöds inte. Under implicit transation commitas hela uttrycket i samma transation.
- SQL-kursorer materialiseras inom en transaktion med `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` stöder `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` och `BACKWARD`. `CLOSE` stänger en enskild kursor eller alla kursorer. Kursorer som inte hålls öppna stängs vid commit eller rollback. `WITH HOLD` returnerar `0A000`.
- Tidsstämplar för satser (t.ex. `now()` och `current_timestamp`) är konsekventa mellan alla rader och uttryck inom samma sats.
- DML utan `RETURNING` genererar ändå `INSERT 0 N`, `UPDATE N` och `DELETE N` baserat på det faktiska antalet påverkade rader.
- `ON CONFLICT DO UPDATE` skriver endast över kolumnerna i `SET`-klausulen med värden från den konfliktande raden. Både `EXCLUDED` och kolumnerna i måltabellen kan ingå i uttrycksberäkningar. När `anydb.on_conflict_defer_autoid` är aktiverat detekteras konflikter i primärnycklar och unika index först, och AutoID allokeras därefter. Om skrivningen misslyckas återvinds den senaste AutoID-allokeringen. En andra träff på samma konfliktmål inom samma kommando returnerar `21000`. `DO UPDATE`, `DO SELECT` och `MERGE` bär var och en med sig PostgreSQL:s inbyggda felmeddelanden.

## Sekundära förmågor

`SessionHandle` hanterar en uppsättning utökade satser före planeraren:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` samt `SELECT func()` utan parametrar kompileras och exekveras av `anydb_plpgsql`. Den nuvarande värden exekverar endast kontrollflöde, tilldelningar, `RAISE` och uttryck. SQL som är inbäddat i en funktionskropp returnerar `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registrerar deskriptorer för `anydb_trigger`. Före och efter `INSERT`/`UPDATE`/`DELETE` utlöses satsnivåtriggare av typen `BEFORE`/`AFTER` en gång per händelse. Protokollen för enkla frågor och utökade frågor delar samma trigger-sökväg. Radnivåtriggare och triggare för övergångstabeller kräver fortfarande stöd för radpipelining från exekveraren.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` skapar en `anydb_partition`-katalog. `partition_for(table, key)` returnerar den fysiska partition som matchar.
- `to_tsvector(...) @@ to_tsquery(...)` utvärderas direkt av `anydb_fts`. Parametrarna separeras med kommatecken på högsta nivån; kommatecken inuti strängar behandlas inte som separatorer. `LISTEN`/`UNLISTEN`/`NOTIFY` distribueras via motorns sessionslyssningstabell. `take_notification_li()` hämtar och levererar aviseringar. `NOTIFY` levereras endast vid transaktionscommit. Väntande poster kasseras vid rollback eller satsfel. `rls_visible(table, cmd, ...)` avgör radvisibilitet med hjälp av `RlsPolicy`/`RlsPlan`.

## Topologi och nedstängning

`new()` väljer en kärna med `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Om `pin_cpu_li` inte är tom används `Placement::PinList`. Om CPU-bindning nekas i en begränsad container behålls den valda kärnan och en tydlig varningslogg skrivs.

`run_topology()` använder `hio::run_each` för att starta de faktiska `N + 1` bundna trådarna. Inom varje tråd anropas `pin_verify`. Infra-kärnan samlar in `CoreState` från alla arbetskärnor, överför mottagningsändpunkterna som delats ut från `ChangeWatcher` till motsvarande arbetskärnor, slutför faktureringssegmenteringen och driver fram GC-säkerhetspunkter i det verkliga klustret. Varje arbetskärna bygger sin egen motor och kör den arbetsloop som anroparen tillhandahåller.

Infra-kärnan har exklusiv tillgång till den ordnade katalog-CDC-pipelinen, GC-koordinering och faktureringsavräkning. Inga skrivbara affärsstatusar delas mellan arbetskärnorna. `CdcPipeline` projicerar committade ändringar som kompakta `InvalidationKey`-poster. `ChangeWatcher` distribuerar posterna i commit-ordning till arbetskärnornas katalog-, organisations-, AutoID- och partitionsogiltigförklaringshanterare. När en arbetskärnas cirkulära kö blir full slås uppdateringar samman till en enda fullständig ogiltigförklaringsavisering och levereras efter återhämtning, utan att tyst gå förlorade. Inbäddad entråds-assembly delar samma `ChangeWatcher`-ändpunkt med `run_topology`.

En singleton-plugg är en atomär flagga på processnivå. Om en andra instans skapas inom samma process returneras `Error::DuplicateInstance`. När den första instansen frigörs tas flaggan bort. `shutdown()` stoppar mottagandet av uppgifter och frigör flaggan utan att lämna några handtag kvar.
