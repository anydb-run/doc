# anydb

`anydb` is de ingebedde engine-crate van anydb: in het proces wordt "één Infra/CDC/GC-core + N SQL-werkcores" samengesteld, die de catalogus, de executor en de TiKV-client rechtstreeks aanroept en de PostgreSQL-Wire-encodering en -decodering overslaat.

Het lost twee soorten problemen op:

- Toepassingen of tests moeten in hetzelfde proces een echte multi-tenant SQL-engine kunnen draaien zonder netwerk- en protocoloverhead;
- De achtergronddienst `anydbd` heeft een herbruikbare runtime-basis nodig: core-selectie, binding, cross-core invalidatie-broadcast, aggregatie van facturering en netjes afsluiten worden hier allemaal geconcentreerd.

## Snel aan de slag

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Voeg nog 1 Infra-core toe, in totaal 3 cores
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` heeft slechts één instantie-slot in de huidige thread. Herhaald aanmaken levert `Error::DuplicateInstance` op; nadat de eerste instantie is gedeconstrueerd, kan er opnieuw een worden aangemaakt.

## Kerntypen

- `AnyDbInstance`: beschikt over een Infra-core en `worker_core_cnt` werkcores; is verantwoordelijk voor core-selectie, geordende CDC-invalidatie-broadcast, facturering en de besturingswachtrij.
- `SessionHandle`: een `!Send` ingebedde SQL-handle, gebonden aan de huidige reactor. Instructies worden uitgevoerd via `anydb_parser -> anydb_plan -> anydb_exec`; virtuele tabellen worden samengesteld door `anydb_sysview` en `EXPLAIN` wordt gerenderd door `anydb_gen`. Ondersteunt multi-table JOIN, `WHERE`, aggregatie, windowfuncties, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, expliciete transacties en extra protocolparameters.
- `PgTenantAuth`: inloganalyse en verbindingstoegang op basis van `TenantPlane`; routeert volgens de volgorde TLS SNI, `tenant`-parameter, `user@tenant` en de standaardtenant. Via `SYS_CONN_LEASE` worden limieten voor het aantal verbindingen afgedwongen op de niveaus tenant, database en rol.
- `EmbedSqlSession`: implementeert `SqlSessionSpi` en kan rechtstreeks door `pg/server` worden aangestuurd over een PG Wire-verbinding.
- `EmbedReplBackend`: implementeert `ReplBackend` uit `pg/repl`; slots en snapshot-waterstanden worden via optimistische Percolator-transacties atomaal met compare-and-put bijgewerkt, en de wijzigingsstroom komt uit de CDC van dezelfde keyspace.
- `UsageFlushMsg`: een `Copy`-factureringsslice, die via `hio::chan` van de werkcores naar de Infra-core wordt verzonden.

## Feature-gating

De `pg`-feature activeert de volledige SQL-executieketen, Tier-2, fulltext search en partitionering, en haalt afhankelijkheden zoals `sql/*`, `anydb_fts` en `anydb_partition` op; `mariadb`, `oracle` en `valkey` registreren momenteel alleen hun eigen `EngineModuleSpi`-descriptoren en brengen geen SQL-stack mee.

Als alleen een niet-PostgreSQL-engine nodig is, kan `--no-default-features --features valkey` (of `mariadb` of `oracle`) worden gebruikt: de inbeddingslaag exposeert dan alleen configuratie, module-descriptoren, runtime-metrieken en factureringsslices; SQL-typen zoals `AnyDbInstance` en `EmbedSqlSession` worden niet gecompileerd.

## Configuratie

`AnyDbConfig` dekt keyspace, core-selectie, work_mem, TiKV-9-tuning, gRPC-compressie, AutoID-cache, TLS, factureringsschrijving en de placeholder voor de koude laag. Als `pd_endpoint_li` leeg is, wordt een deterministische mock-cluster binnen het proces gebruikt; anders wordt verbinding gemaakt met PD, wordt de keyspace geparst of aangemaakt, worden stores ontdekt en wordt een echte TiKV-client opgezet.

`tls_mode_explicit` registreert of de modus expliciet door de operator is opgegeven: alleen een afgeleide modus wordt bij volledige certificaten opgewaardeerd naar `allow`; een expliciet `disabled` blijft ongewijzigd. `auto_create_keyspace` bepaalt of een ontbrekende keyspace wordt aangemaakt.

Belangrijke beperkingen:

- `default_tenant_timeout` is slechts een sjabloon voor de aanmaakperiode van `CREATE TENANT`; de standaardwaarde `0` betekent geen limiet. Tijdens de runtime is er geen globale, harde tijdslimiet.
- De time-out van een sessie wordt bepaald door de kleinste niet-nulwaarde van de vier niveaus tenant, database, rol en sessie. Zelfs `SET ... = 0` of een extreem grote waarde kan de niet-nul limiet van een hoger niveau niet overschrijden.
- De standaardinstellingen voor `autoid` zijn `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` en `max_step_i32 = 4096`.
- `cold_store` heeft standaard de waarde `None`.

## Semantiek van instructie-uitvoering

- Een enkele `SimpleQuery` kan meerdere instructies bevatten: `execute_simple` voert ze één voor één uit volgens de door de parser vastgestelde instructiegrenzen, geeft de output van elke instructie terug en stopt bij de eerste mislukking. Een mislukking binnen een expliciete transactie rolt de huidige transactie terug en brengt de sessie in de status `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` beheren de diepte van de savepoints binnen de huidige transactie; gebruik buiten een transactie levert `25P01` op. `BEGIN ISOLATION LEVEL ...` start een transactie met het opgegeven isolatieniveau; bij een serialisatietransactie wordt een write skew bij het committen geweigerd door predicaatvalidatie, met `40001` als resultaat.
- Een uitgestelde Portal materialiseert bij de eerste `Execute` alle rijen en cacheert deze; opevolgende `Execute`-aanroepen snijden alleen op offset en spelen DML niet opnieuw af. Time-outs worden vóór de binding gecontroleerd.
- Data-modificerende CTE's voeren eerst `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` uit, materialiseren de geretourneerde rijen als een `VALUES`-relatie en voeren daarna de hoofdquery uit; CTE's met data-modificatie zonder `RETURNING` worden niet ondersteund. Bij een impliciete transactie wordt de volledige query binnen dezelfde transactie vastgezet.
- SQL-cursors worden binnen een transactie gematerialiseerd door `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` ondersteunt `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` en `BACKWARD`. `CLOSE` sluit één of alle cursors. Bij commit of rollback worden niet-gehouden cursors gesloten; `WITH HOLD` retourneert `0A000`.
- De instructietijd van `now()`, `current_timestamp` e.d. blijft consistent over alle rijen en expressies binnen dezelfde instructie.
- DML zonder `RETURNING` genereert nog steeds `INSERT 0 N`, `UPDATE N` en `DELETE N` op basis van het daadwerkelijke aantal beïnvloede rijen.
- `ON CONFLICT DO UPDATE` overschrijft vanuit de conflicterende rij uitsluitend de `SET`-kolommen; zowel `EXCLUDED` als kolommen van de doeltafel kunnen gelijktijdig in expressies worden gebruikt. Wanneer `anydb.on_conflict_defer_autoid` is ingeschakeld, worden eerst conflicten met primaire sleutels en unieke indexen gedetecteerd, waarna AutoID wordt toegewezen. Bij een mislukte schrijfactie wordt de laatste toewijzing teruggedraaid. Een tweede conflict met hetzelfde doel binnen hetzelfde commando retourneert `21000`. `DO UPDATE`, `DO SELECT` en `MERGE` dragen elk hun eigen PostgreSQL-originele melding.

## Tier-2-functionaliteit

`SessionHandle` verwerkt vóór de planner een reeks uitgebreide instructies:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` en `SELECT func()` zonder parameters worden gecompileerd en uitgevoerd door `anydb_plpgsql`. De huidige host voert uitsluitend controlestroom, toewijzingen, `RAISE` en expressies uit; ingebedde SQL in de functie-lichaam retourneert `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` registreert de beschrijver van `anydb_trigger`. Vóór en na `INSERT`/`UPDATE`/`DELETE` wordt per gebeurtenis één keer een statement-level `BEFORE`/`AFTER`-trigger geactiveerd. Eenvoudige en uitgebreide query's volgen hetzelfde triggerpad; row-level- en transition table-triggers vereisen nog steeds de rij-pipeline van de executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` creëert een `anydb_partition`-catalogus. `partition_for(table, key)` retourneert de getrofde fysieke partitie.
- `to_tsvector(...) @@ to_tsquery(...)` wordt rechtstreeks geëvalueerd door `anydb_fts`; parameters worden gesplitst op komma's op het hoogste niveau, komma's binnen stringliteralen worden niet opgesplitst. `LISTEN`/`UNLISTEN`/`NOTIFY` worden gedistribueerd via de sessie-luistertabel in de engine; `take_notification_li()` haalt en levert ze af. `NOTIFY` wordt uitsluitend bij commit van de transactie afgeleverd; bij rollback of een mislukte instructie worden de tijdelijk opgeslagen items verworpen. `rls_visible(table, cmd, ...)` bepaalt de rijzichtbaarheid met `RlsPolicy`/`RlsPlan`.

## Topologie en afsluiting

`new()` selecteert de core via `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Wanneer `pin_cpu_li` niet leeg is, wordt `Placement::PinList` gebruikt. Als een beperkte container het vastpinnen aan een CPU weigert, blijft de geselecteerde core behouden en wordt een expliciete waarschuwing geregistreerd.

`run_topology()` start met `hio::run_each` de daadwerkelijke `N + 1` gebonden threads. Elke thread roept intern `pin_verify` aan. De Infra-core verzamelt de `CoreState` van alle werkkernels, geeft de door `ChangeWatcher` afgesplitste ontvangst-eindpunten door aan de desbetreffende werkkernels, comprimeert de factureringsslices en bevordert GC-veiligheidspunten in het daadwerkelijke cluster. Elke werkcore richt een eigen engine op en voert de door de aanroeper meegegeven werkloop uit.

De Infra-core beheert exclusief de geordende catalogus-CDC-pipeline, GC-coördinatie en factureringcompressie; tussen werkcores wordt geen schrijfbare bedrijfsstatus gedeeld. `CdcPipeline` projecteert gecommitteerde wijzigingen als compacte `InvalidationKey`'s. `ChangeWatcher` levert deze in commitvolgorde af aan de catalogus-, tenant-, AutoID- en partitie-invalideringsprocessors van elke werkcore. Wanneer de ringbuffer van een werkcore vol raakt, worden de meldingen samengevoegd tot één volledige invalidering en na herstel opnieuw afgeleverd, zonder stilzwijgend pakketverlies. De ingebedde single-thread-assemblage en `run_topology` gebruiken dezelfde `ChangeWatcher`-eindpunten.

Een singleton-slot is een atomair merkteken op procesniveau: een tweede instantie binnen hetzelfde proces retourneert `Error::DuplicateInstance`; na destructie van de eerste instantie wordt het slot vrijgegeven. `shutdown()` stopt het ontvangen van werk en geeft dit merkteken vrij; er blijven geen residualle handles achter.
