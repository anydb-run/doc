# anydb

`anydb` is de ingebedde-engine-crate van anydb: het stelt in-process "één Infra/CDC/GC-kern + N SQL-werkkernen" samen, roept de catalogus, de executor en de TiKV-client direct aan en omzeilt de codering/decodering van de PostgreSQL Wire.

Het pakt twee categorieën problemen aan:

- toepassingen of tests die in hetzelfde proces een echt multi-tenant SQL-engine moeten draaien zonder netwerk- of protocol-overhead;
- de `anydbd`-daemon vereist een herbruikbare runtime-basis: kernelselectie, binding, cross-kernel-invalidatiebroadcast, factureringsaggregatie en proper afsluiten zijn hier geconsolideerd.

## Snelstart

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // voeg 1 Infra-kern toe, 3 kernen in totaal
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` heeft per thread slechts één instantieslot. Dubbel aanmaken geeft `Error::DuplicateInstance` terug; opnieuw aanmaken kan pas nadat het eerste exemplaar is vrijgegeven.

## Core-typen

- `AnyDbInstance`: beschikt over de Infra-kern en `worker_core_cnt` werk-kernen; verantwoordelijk voor kernelselectie, geordende CDC-invalidatiebroadcast, facturering en de controle-wachtrij.
- `SessionHandle`: een `!Send` ingebedde SQL-handle gekoppeld aan de huidige Reactor. Statements worden uitgevoerd via `anydb_parser -> anydb_plan -> anydb_exec`; virtuele tabellen worden samengesteld door `anydb_sysview`, en `EXPLAIN` wordt gerenderd door `anydb_gen`. Ondersteunt multi-table JOIN, `WHERE`, aggregaties, windowfuncties, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, expliciete transacties en extensieprotocolparameters.
- `PgOrgAuth`: op `OrgPlane` gebaseerde login-resolutie en connectietoelating; routen in de volgorde TLS SNI, `org`-parameter, `user@org`, standaardtenant, en handhaving van connectielimieten op tenant-/databas-/rolniveau via `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementeert `SqlSessionSpi`, zodat `pg/server` direct via een PG Wire-connectie wordt aangedreven.
- `EmbedReplBackend`: implementeert `ReplBackend` uit `pg/repl`; slots en snapshot-watermark realiseren een atomaire compare-and-set (CAS) via optimistische Percolator-transacties, en de veranderingsstroom wordt afgeleid uit de CDC van dezelfde naamruimte.
- `UsageFlushMsg`: een `Copy`-facturatietsnufje dat door werkkernen via `hio::chan` naar de Infra-kern wordt verzonden.

## Functieschakelaars

de `pg`-functie activeert de volledige SQL-uitvoeringsketen, Tier-2, full-text search en partitiefunctionaliteit en voert afhankelijkheden zoals `sql/*`, `anydb_fts` en `anydb_partition` in; `mariadb`, `oracle` en `valkey` registreren vooralsnog alleen hun eigen `EngineModuleSpi`-descriptor en voegen geen SQL-stapel toe.

wanneer alleen een niet-PostgreSQL-engine nodig is, gebruik `--no-default-features --features valkey` (of `mariadb`, `oracle`): dan bloott de ingebedde laag alleen configuratie, module-descriptors, runtime-metingen en facturatietsnufjes, terwijl SQL-typen zoals `AnyDbInstance` en `EmbedSqlSession` niet worden gecompileerd.

## Configuratie

`AnyDbConfig` dekt naamruimtes, kernelselectie, werkgeheugen, TiKV 9-tuning, gRPC-compressie, AutoID-cache, TLS, factureringsflush en de koude-opslagplaceholder. Wanneer `pd_endpoint_li` leeg is, wordt een deterministisch in-process simulatiecluster gebruikt; wanneer niet leeg, wordt verbinding gemaakt met PD, wordt de naamruimte geresolvest of aangemaakt, worden storage-nodes ontdekt en wordt een echte TiKV-client opgezet.

`tls_mode_explicit` registreert of de modus expliciet door een operator is aangegeven: wanneer certificaten beschikbaar zijn, wordt alleen een afgeleide modus opgewaardeerd naar `allow`, terwijl een expliciet aangegeven `disabled` ongewijzigd blijft. `auto_create_keyspace` bepaalt of een naamruimte automatisch wordt aangemaakt wanneer deze ontbreekt.

Sleutelbeperkingen:

- `default_org_timeout` dient uitsluitend als sjabloon bij `CREATE ORG`; de standaardwaarde `0` betekent onbeperkt. Op runtime is er geen harde globale timeoutlimiet.
- de sessietimeout wordt bepaald door de kleinste niet-nulwaarde over de niveaus organisatie, database, rol en sessie; `SET ... = 0` of een te grote waarde kan de niet-nul limiet van een hoger niveau niet overschrijven.
- `autoid`-standaardwaarden: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` heeft als standaardwaarde `None`.

## Semantiek van instructie-uitvoering

- `SimpleQuery` kan meerdere statements bevatten: `execute_simple` voert deze per parserbepaalde grens af, retourneert de output van elk statement en stopt bij de eerste fout. Een fout binnen een expliciete transactie rollt de huidige transactie terug en gaat over in de `Failed`-status. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` handhaven de savepointdiepte binnen de huidige transactie; gebruik buiten een transactie geeft `25P01` terug. `BEGIN ISOLATION LEVEL ...` start een transactie op het aangevraagde isolatieniveau; schrijfdeviaties in een serialisabelle transactie worden bij commit via predicaatvalidatie afgewezen en geven `40001` terug.
- een uitstaande Portal materialiseert en cache alle rijen bij de eerste `Execute`; opeenvolgende `Execute`-oproepen snijden uitsluitend op offset en herhalen geen DML. Timeouts worden vóór de binding gecontroleerd.
- een datamutatier-CTE voert eerst `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` uit, materialiseert de geretourneerde rijen als een `VALUES`-relatie en voert vervolgens het hoofdstatement uit; mutatie-CTEs zonder `RETURNING` worden niet ondersteund. In een impliciete transactie wordt het gehele statement in dezelfde transactie gecommit.
- SQL-cursoren worden binnen een transactie gematerialiseerd via `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` ondersteunen `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` en `BACKWARD`. `CLOSE` sluit één cursor of alle cursors. Niet-houdbare cursors worden gesloten bij commit of rollback. `WITH HOLD` geeft `0A000` terug.
- De stementimestamp (zoals `now()` en `current_timestamp`) blijft consistent over alle rijen en expressies binnen dezelfde statement.
- DML zonder `RETURNING` genereert op basis van het daadwerkelijk aantal beïnvloede rijen nog steeds `INSERT 0 N`, `UPDATE N` en `DELETE N`.
- `ON CONFLICT DO UPDATE` overschrijft uitsluitend de kolommen in de `SET`-clausule met de waarden van de conflicterende rij. Kolommen van zowel `EXCLUDED` als de doeltabel kunnen in expressieberekeningen deelnemen. Wanneer `anydb.on_conflict_defer_autoid` is ingeschakeld, worden eerst primary key- en uniek index-conflicten gedetecteerd, waarna AutoID wordt toegewezen. Een schrijffout rolt de meest recente AutoID-toewijzing terug. Een tweede treffer op hetzelfde conflictdoel binnen dezelfde commando geeft `21000` terug. `DO UPDATE`, `DO SELECT` en `MERGE` dragen elk de oorspronkelijke foutmeldingen van PostgreSQL.

## Secundaire mogelijkheden

`SessionHandle` verwerkt een reeks extensiestatements vóór de planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` en argumentloze `SELECT func()` worden gecompileerd en uitgevoerd door `anydb_plpgsql`. De huidige host voert uitsluitend controlestroom, toewijzingen, `RAISE` en expressies uit. In de functielichaam ingebedde SQL geeft `0A000` terug.
- `CREATE TRIGGER`/`DROP TRIGGER` registreert een descriptor voor `anydb_trigger`. Voor en na `INSERT`/`UPDATE`/`DELETE` wordt een `BEFORE`/`AFTER`-trigger op statementniveau één keer per gebeurtenis afgevuurd. Het eenvoudige queryprotocol en het uitgebreide queryprotocol delen hetzelfde triggerpad. Rijgebaseerde triggers en transitietafel-triggers vereisen nog steeds de rijpipeline-ondersteuning van de executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` legt een `anydb_partition`-map aan. `partition_for(table, key)` geeft de overeenkomende fysieke partitie terug.
- `to_tsvector(...) @@ to_tsquery(...)` wordt rechtstreeks geëvalueerd door `anydb_fts`. Parameters worden gescheiden door komma's op toplevel; komma's binnen strings worden niet als scheidingstrekkers gebruikt. `LISTEN`/`UNLISTEN`/`NOTIFY` worden gedistribueerd via de sessieluistertabel van de engine. `take_notification_li()` haalt berichten op en levert ze af. `NOTIFY` levert uitsluitend bij commit van de transactie. Bij rollback of statementfout worden pending items verworpen. `rls_visible(table, cmd, ...)` bepaalt rijzichtbaarheid via `RlsPolicy`/`RlsPlan`.

## Topologie en afsluiting

`new()` selecteert de core via `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Als `pin_cpu_li` niet leeg is, wordt `Placement::PinList` gebruikt. Als CPU-binding in een beperkte container wordt geweigerd, worden de geselecteerde cores behouden en wordt een explicite waarschuwing gelogd.

`run_topology()` gebruikt `hio::run_each` om de daadwerkelijke `N + 1` gebonden threads te starten. Elke thread roept intern `pin_verify` aan. De infra-core verzamelt `CoreState` van alle werkcores, doorgeeft de ontvangers van `ChangeWatcher` die zijn opgesplitst naar de bijbehorende werkcore, voltooit de facturatie-slices en drijft GC-safepoints door op een echte cluster. Elke werkcore bouwt zijn eigen engine en draait de door de aanroeper geleverde workloop.

De infra-core heeft exclusieve toegang tot de geordende catalogus-CDC-pipeline, GC-coördinatie en factuurafstrekening. Schrijfbare businessstate wordt niet gedeeld tussen werkcores. `CdcPipeline` projecteert ge-committe wijzigingen naar compacte `InvalidationKey`-items. `ChangeWatcher` distribueert items in commitvolgorde naar de catalogus-, organisatie-, AutoID- en partitie-invalideringshandlers van elke werkcore. Als de ringqueue van een werkcore vol is, worden updates samengevoegd tot één complete invalideringsmelding die na herstel wordt afgeleverd; er vindt geen stilzwijgend verlies plaats. De ingebouwde single-thread assembler en `run_topology` delen dezelfde `ChangeWatcher`-endpoints.

De singleton-slot is een atomaal vlaggenveld op procesniveau. Het aanmaken van een tweede instantie binnen hetzelfde proces geeft `Error::DuplicateInstance` terug. Nadat de eerste instantie is vrijgegeven, wordt de vlag opgeheven. `shutdown()` stopt de opname van taken en geeft de vlag vrij, zonder residuele handles achter te laten.
