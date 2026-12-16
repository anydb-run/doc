# anydb

`anydb` är anydbs inbäddningsmotorcrate: den sätter ihop "en Infra/CDC/GC-kärna + N SQL-arbetskärnor" inom processen, anropar katalogen, exekutoran och TiKV-klienten direkt och kringgår PostgreSQL Wires kodning/avkodning.

Den adresserar två kategorier av problem:

- Applikationer eller tester behöver köra en riktig SQL-motor för flera organisationer inom samma process utan nätverks- eller protokollöverhead;
- `anydbd`-demonen behöver en återanvändbar runtime-bas: kärnavälj, bindning, sändning av ogiltigförklaringar mellan kärnor, aggregering av fakturering och graciös nedstängning centraliseras alla här.

## Snabbstart

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // lägger till 1 Infra-kärna, 3 kärnor totalt
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` har en enda instansslot per tråd. Dubbel skapning returnerar `Error::DuplicateInstance`; instansen kan skapas på nytt efter att den första har släppts.

## Kärntyper

- `AnyDbInstance`: äger Infra-kärnan och `worker_core_cnt` arbetskärnor; ansvarar för kärnavälj, ordnad sändning av CDC-ogiltigförklaringar, fakturering och kontrollköer.
- `SessionHandle`: ett `!Send`-inbäddat SQL-handtag som är bundet till den aktuella reaktorn. Satser exekveras via `anydb_parser -> anydb_plan -> anydb_exec`; virtuella tabeller syntetiseras av `anydb_sysview` och `EXPLAIN` renderas av `anydb_gen`. Stöder JOIN över flera tabeller, `WHERE`, aggregering, fönsterfunktioner, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explicita transaktioner och utökade protokollparametrar.
- `PgOrgAuth`: inloggningsupplösning och anslutningsgodkännande baserat på `OrgPlane`, med routning i ordningen TLS SNI, `org`-parametern, `user@org` och standardorganisation, samt tillämpning av anslutningsgränser på organisations-/databas-/rollnivå via `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementerar `SqlSessionSpi`, vilket gör att `pg/server` kan styra den direkt via PG Wire-anslutningar.
- `EmbedReplBackend`: implementerar `ReplBackend` från `pg/repl`; slotar och ögonblicksbildens vattenmärken använder optimistiska Percolator-transaktioner för atomära jämförelse-och-sätt-operationer, där ändringsströmmen hämtas från CDC för samma nyckelutrymme.
- `UsageFlushMsg`: en `Copy`-faktureringsbit som skickas från arbetskärnor till Infra-kärnan via `hio::chan`.

## Funktionsbrytare

Funktionen `pg` aktiverar hela SQL-exekveringskedjan, Tier-2, fulltextsökning och partitioneringskapacitet och drar in beroenden som `sql/*`, `anydb_fts` och `anydb_partition`; `mariadb`, `oracle` och `valkey` registrerar för närvarande endast sina respektive `EngineModuleSpi`-beskrivare utan att dra in SQL-stacken.

När endast en icke-PostgreSQL-motor behövs, använd `--no-default-features --features valkey` (eller `mariadb`, `oracle`): det inbäddade lagret exponerar då endast konfiguration, modulbeskrivare, körtidsmått och faktureringssegment, medan SQL-typer som `AnyDbInstance` och `EmbedSqlSession` exkluderas från kompileringen.

## Konfiguration

`AnyDbConfig` omfattar nyckelutrymme, kärnval, work_mem, TiKV 9-inställningar, gRPC-komprimering, AutoID-cache, TLS, faktureringsflush och platshållare för kallt lager. När `pd_endpoint_li` är tomt används ett deterministiskt mock-kluster i processen; när det inte är tomt ansluts det till PD, löser eller skapar nyckelutrymmet, upptäcker lager och etablerar en riktig TiKV-klient.

`tls_mode_explicit` registrerar om läget uttryckligen angavs av operatören: endast ett härlett läge uppgraderas till `allow` när certifikat finns tillgängliga, medan ett uttryckligt `disabled` förblir oförändrat. `auto_create_keyspace` styr om nyckelutrymmet ska skapas när det saknas.

Nyckelbegränsningar:

- `default_org_timeout` är endast en mall vid skapandet av `CREATE ORG`; standardvärdet `0` innebär ingen begränsning. Det finns ingen global hård tidsgräns vid körning.
- Sessionstiden bestäms genom att ta det minsta nollskilda värdet över nivåerna org, databas, roll och session; `SET ... = 0` eller ett överdrivet värde kan inte åsidosätta en nollskild övre gräns på en högre nivå.
- `autoid`-standardvärden: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` har standardvärdet `None`.

## Semantik för satsutkörning

- En `SimpleQuery` kan innehålla flera instruktioner: `execute_simple` exekverar dem en efter en vid de gränser som parsern tillhandahåller, returnerar utdata från varje instruktion och stoppar vid första misslyckandet. Ett misslyckande inom en explicit transaktion rullar tillbaka den aktuella transaktionen och går in i `Failed`-läget. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` bibehåller sparpunktsdjupet inom den aktuella transaktionen; att använda dem utanför en transaktion returnerar `25P01`. `BEGIN ISOLATION LEVEL ...` startar en transaktion på den begärda isoleringsnivån; write-skew i serialiserbara transaktioner avvisas vid commit-tid genom predikatvalidering och returnerar `40001`.
- En väntande portal materialiseras och cachas för alla rader vid första `Execute`-anropet; efterföljande `Execute`-anrop skivar endast med offset och spelar inte upp DML igen. Tidsöverskridningar kontrolleras före bindning.
- Datamodifierande CTE:er exekverar först `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialiserar de returnerade raderna till en `VALUES`-relation och exekverar sedan huvudinstruktionen; modifierande CTE:er utan `RETURNING` stöds inte. Under implicita transaktioner commitas hela instruktionen inom samma transaktion.
- SQL-kursorer materialiseras inom en transaktion via `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` stöder `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` och `BACKWARD`. `CLOSE` stänger en enskild kursor eller alla kursorer. Icke-bevarade kursorer stängs vid commit eller rollback. `WITH HOLD` returnerar `0A000`.
- Instruktionstidsstämplar som `now()` och `current_timestamp` förblir konsekventa över alla rader och uttryck inom samma instruktion.
- DML utan `RETURNING` genererar ändå `INSERT 0 N`, `UPDATE N` och `DELETE N` baserat på det faktiska antalet påverkade rader.
- `ON CONFLICT DO UPDATE` skriver endast över `SET`-kolumnerna från den konfliktande raden. Både `EXCLUDED`-kolumner och måltabellens kolumner kan ingå i uttryck. När `anydb.on_conflict_defer_autoid` är aktiverat upptäcks konflikter med primärnyckel och unika index först innan AutoID tilldelas. Ett skrivfel rullar tillbaka den senaste AutoID-tilldelningen. En andra träff på samma konfliktmål inom samma kommando returnerar `21000`. `DO UPDATE`, `DO SELECT` och `MERGE` har var och en sitt eget PostgreSQL-native felmeddelande.

## Tier-2-förmågor

`SessionHandle` bearbetar en uppsättning extension-instruktioner före planeraren:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` och parameterlösa `SELECT func()` kompileras och exekveras av `anydb_plpgsql`. Den aktuella värden exekverar endast kontrollflöde, tilldelningar, `RAISE` och uttryck. SQL som är inbäddad i en funktionskropp returnerar `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registrerar deskriptorer för `anydb_trigger`. Före och efter `INSERT`/`UPDATE`/`DELETE` utlöses instruktionsnivåtriggers med `BEFORE`/`AFTER` en gång per händelse. Enkla och utökade frågeprotokoll delar samma trigger-sökväg. Radnivåtriggers och övergångstabelltriggers kräver fortfarande exekverarens radpipeline.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` skapar en `anydb_partition`-katalog. `partition_for(table, key)` returnerar den matchande fysiska partitionen.
- `to_tsvector(...) @@ to_tsquery(...)` utvärderas direkt av `anydb_fts`. Parametrar delas upp vid kommatecken på översta nivån. Kommatecken inuti strängar delas inte upp. `LISTEN`/`UNLISTEN`/`NOTIFY` skickas vidare via motorns sessionslyssningstabell. `take_notification_li()` hämtar och levererar aviseringar. `NOTIFY` levereras endast vid transaktionscommit. Väntande poster kasseras vid rollback eller misslyckad instruktion. `rls_visible(table, cmd, ...)` avgör radvisibilitet med hjälp av `RlsPolicy`/`RlsPlan`.

## Topologi och nedstängning

`new()` väljer en kärna via `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. När `pin_cpu_li` inte är tom används `Placement::PinList`. Om CPU-bindning nekas i en begränsad container behålls den valda kärnan och en enda explicit varning loggas.

`run_topology()` använder `hio::run_each` för att starta de faktiska `N + 1` bundna trådarna. Varje tråd anropar internt `pin_verify`. Infra-kärnan samlar in `CoreState` från alla arbetarkärnor, överlämner mottagningsändpunkterna som delats från `ChangeWatcher` till motsvarande arbetarkärnor, slutför faktureringssegment och flyttar fram GC-säkra punkter i det verkliga klustret. Varje arbetarkärna bygger sin egen motor och kör den arbetsloop som anroparen tillhandahåller.

Infra-kärnan har exklusivt ansvar för den ordnade katalog-CDC-pipelinen, GC-koordinering och slutgärning av fakturering. Worker-kärnarna delar inget skrivbart affärstillstånd. `CdcPipeline` mappar åtgjorda ändringar till kompakta `InvalidationKey`-poster. `ChangeWatcher` levererar dem i commitordning till respektive worker-kärnas katalog-, org-, AutoID- och partitionsinvalidationshantering. När en worker-kärnas ringkö är full sammanslås uppdateringarna till en enda fullständig invalidering och levereras efter återhämtning, utan tysta dataförluster. Den inbyggda enkeltrådade sammansättningen och `run_topology` delar samma `ChangeWatcher`-slutpunkter.

Singleton-slottet är en atomär flagg på processnivå. En andra instans i samma process returnerar `Error::DuplicateInstance`. Flaggan släpps efter att den första instansen har släppts. `shutdown()` slutar acceptera arbete och släpper flaggan. Inga återstående handtag skapas.
