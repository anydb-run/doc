# anydb

`anydb` is de ingebedde engine-crate voor anydb: het assembleert "één Infra/CDC/GC-core + N SQL-workercores" in-process, waarbij de catalogus, de executor en de TiKV-client rechtstreeks worden aangeroepen, zonder de PostgreSQL Wire-encodering/decodering te gebruiken.

Het pakt twee categorieën problemen aan:

- Toepassingen of tests moeten een echte multi-org SQL-engine in hetzelfde proces kunnen uitvoeren zonder netwerk- of protocoloverhead;
- De `anydbd`-daemon heeft een herbruikbaar runtime-substraat nodig: core-selectie, binding, cross-core invalidatie-broadcast, facturatie-aggregatie en een soepele shutdown worden hier allemaal gecentraliseerd.

## Snelstart

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // voegt 1 Infra-core toe, 3 cores in totaal
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` heeft per thread één enkel instantieslot. Een dubbele creatie levert `Error::DuplicateInstance` op; de instantie kan opnieuw worden aangemaakt nadat de eerste is verwijderd.

## Core-typen

- `AnyDbInstance`: beheert de Infra-core en `worker_core_cnt` workercores; verantwoordelijk voor core-selectie, geordende CDC-invalidatie-broadcast, facturatie en besturingswachtrijen.
- `SessionHandle`: een `!Send`-ingebelde SQL-handle gekoppeld aan de huidige reactor. Instructies worden uitgevoerd via `anydb_parser -> anydb_plan -> anydb_exec`; virtuele tabellen worden gesynthetiseerd door `anydb_sysview` en `EXPLAIN` wordt gerenderd door `anydb_gen`. Ondersteunt multi-table JOIN, `WHERE`, aggregatie, windowfuncties, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, expliciete transacties en uitgebreide protocolparameters.
- `PgOrgAuth`: login-resolutie en toelating tot de verbinding op basis van `OrgPlane`, met routering in de volgorde van TLS SNI, de `org`-parameter, `user@org` en de standaardorg, en het afdwingen van verbindingslimieten op org/database/role-niveau via `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementeert `SqlSessionSpi`, waardoor `pg/server` deze rechtstreeks kan aansturen via PG Wire-verbindingen.
- `EmbedReplBackend`: implementeert `ReplBackend` uit `pg/repl`; slots en snapshot-watermerken maken gebruik van optimistische Percolator-transacties voor atomair compare-and-put, waarbij de wijzigingsstroom wordt afgeleid uit CDC van dezelfde keyspace.
- `UsageFlushMsg`: een `Copy`-facturatiefragment dat vanuit workercores naar de Infra-core wordt verzonden via `hio::chan`.

## Functieschakelaars

De `pg`-functie activeert de volledige SQL-uitvoeringsketen, Tier-2, voltextzoekfunctionaliteit en partities, en trekt afhankelijkheden aan zoals `sql/*`, `anydb_fts` en `anydb_partition`; `mariadb`, `oracle` en `valkey` registreren momenteel alleen hun respectieve `EngineModuleSpi`-beschrijvingen zonder de SQL-stack aan te trekken.

Wanneer alleen een niet-PostgreSQL-engine nodig is, gebruikt u `--no-default-features --features valkey` (of `mariadb`, `oracle`): de ingebedde laag biedt dan alleen configuratie, modulebeschrijvingen, runtime-metrics en facturatie-slices, terwijl SQL-types zoals `AnyDbInstance` en `EmbedSqlSession` uit de compilatie worden uitgesloten.

## Configuratie

`AnyDbConfig` dekt keyspace, kernselectie, work_mem, TiKV 9-tuning, gRPC-compressie, AutoID-cache, TLS, facturatie-flush en cold-tier-placeholder. Wanneer `pd_endpoint_li` leeg is, wordt een in-process deterministisch mock-cluster gebruikt; wanneer niet-leeg, verbindingt het met PD, identificeert of aanmaakt de keyspace, detecteert stores en vestigt een echte TiKV-client.

`tls_mode_explicit` registreert of de modus expliciet door de operator is gespecificeerd: alleen een afgeleide modus wordt omgezet naar `allow` wanneer certificaten beschikbaar zijn, terwijl een expliciete `disabled` ongewijzigd blijft. `auto_create_keyspace` bepaalt of de keyspace moet worden aangemaakt wanneer deze ontbreekt.

Belangrijke beperkingen:

- `default_org_timeout` is alleen een sjabloon op het moment van creatie voor `CREATE ORG`; de standaardwaarde `0` betekent geen limiet. Er is geen globale hardlimiet voor de timeout op runtime.
- De sessietimeout wordt bepaald door het niet-nul minimum over de org-, database-, rol- en sessieniveaus; `SET ... = 0` of een te grote waarde kan een niet-nul limiet op een hoger niveau niet overschrijven.
- Standaardwaarden voor `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` heeft als standaardwaarde `None`.

## Semantiek van instructie-uitvoering

- Een `SimpleQuery` kan meerdere statements bevatten: `execute_simple` voert deze één voor één uit op de door de parser aangegeven grenzen, retourneert de output van elk statement en stopt bij het eerste falen. Een falen binnen een expliciete transactie rolt de huidige transactie terug en gaat over in de `Failed`-status. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` behouden de savepointdiepte binnen de huidige transactie; gebruik buiten een transactie levert `25P01` op. `BEGIN ISOLATION LEVEL ...` start een transactie op het gevraagde isolatieniveau; write-skew in serialiseerbare transacties wordt bij de commit afgekeurd door predicate-validatie en levert `40001` op.
- Een uitgestelde Portal materialiseert en cacheert alle rijen bij de eerste `Execute`; opeenvolgende `Execute`-aanroepen snijden alleen per offset en spelen DML niet opnieuw af. Time-outs worden vóór binding gecontroleerd.
- Data-wijzigende CTE's voeren eerst `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` uit, materialiseren de teruggegeven rijen in een `VALUES`-relatie en voeren daarna het hoofdstatement uit; wijzigende CTE's zonder `RETURNING` worden niet ondersteund. Bij impliciete transacties wordt het volledige statement ge-commit binnen dezelfde transactie.
- SQL-cursors worden binnen een transactie gerealiseerd via `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` ondersteunen `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` en `BACKWARD`. `CLOSE` sluit één cursor of alle cursors. Niet-gehouden cursors worden gesloten bij commit of rollback. `WITH HOLD` levert `0A000` op.
- Statement-timestamps zoals `now()` en `current_timestamp` blijven consistent over alle rijen en expressies binnen hetzelfde statement.
- DML zonder `RETURNING` genereert nog steeds `INSERT 0 N`, `UPDATE N` en `DELETE N` op basis van het daadwerkelijke aantal beïnvloede rijen.
- `ON CONFLICT DO UPDATE` overschrijft alleen de `SET`-kolommen van de conflictrij. Zowel `EXCLUDED`- als doeltabell-kolommen kunnen deelnemen in expressies. Wanneer `anydb.on_conflict_defer_autoid` is ingeschakeld, worden primary-key- en unique-index-conflicten eerst gedetecteerd voordat AutoID wordt toegekend. Een schrijfmislukking rolt de laatste AutoID-toekenning terug. Een tweede botsing op hetzelfde conflictdoel binnen hetzelfde commando levert `21000` op. `DO UPDATE`, `DO SELECT` en `MERGE` hebben elk hun eigen PostgreSQL-eigen foutmelding.

## Tier-2-faciliteiten

`SessionHandle` verwerkt een reeks extensie-statements vóór de planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` en parameterloze `SELECT func()` worden gecompileerd en uitgevoerd door `anydb_plpgsql`. De huidige host voert alleen controlestromen, toewijzingen, `RAISE` en uitdrukkingen uit. SQL dat in een functielichaam is ingebed, geeft `0A000` terug.
- `CREATE TRIGGER`/`DROP TRIGGER` registreert descriptors voor `anydb_trigger`. Vóór en ná `INSERT`/`UPDATE`/`DELETE` worden statement-niveau-`BEFORE`/`AFTER`-triggers eenmaal per gebeurtenis afgevuurd. Eenvoudige en uitgebreide queryprotocollen delen dezelfde triggerroute. Rij-niveau- en transitietafeltiggers vereisen nog steeds de rijpipeline van de executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` maakt een `anydb_partition`-map aan. `partition_for(table, key)` retourneert de bijbehorende fysieke partitie.
- `to_tsvector(...) @@ to_tsquery(...)` wordt direct geëvalueerd door `anydb_fts`. Parameters worden gesplitst op topniveau-komma's. Komma's binnen strings worden niet gesplitst. `LISTEN`/`UNLISTEN`/`NOTIFY` worden doorgestuurd via de sessieluistertabel van de engine. `take_notification_li()` haalt notificaties op en levert ze af. `NOTIFY` wordt alleen afgeleverd bij het commiten van een transactie. Wachtrij-items worden bij een rollback of statement-fout verworpen. `rls_visible(table, cmd, ...)` bepaalt de rijzichtbaarheid met behulp van `RlsPolicy`/`RlsPlan`.

## Topologie en afsluiting

`new()` selecteert een core via `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Als `pin_cpu_li` niet leeg is, wordt `Placement::PinList` gebruikt. Als CPU-binding wordt afgewezen in een beperkte container, wordt de geselecteerde core behouden en wordt een enkele expliciete waarschuwing gelogd.

`run_topology()` gebruikt `hio::run_each` om daadwerkelijke `N + 1` gebonden threads te starten. Elke thread roept intern `pin_verify` aan. De Infra-core verzamelt `CoreState` van alle worker-cores, reikt de ontvangst-eindpunten die uit `ChangeWatcher` zijn afgesplitst door aan de bijbehorende worker-cores, finaliseert facturatie-slices en verschopt GC-safe-punten op het daadwerkelijke cluster. Elke worker-core bouwt zijn eigen engine en voert de workloop uit die door de aanroeper is geleverd.

De Infra-core beheert exclusief de gerangschikte catalogus-CDC-pijplijn, de GC-coördinatie en de afsluiting van de facturering. Worker-cores delen geen beschrijfbare bedrijfsstatus. `CdcPipeline` projecteert vastgestelde wijzigingen naar compacte `InvalidationKey`-vermeldingen. `ChangeWatcher` levert ze op in commit-volgorde aan de catalogus-, org-, AutoID- en partitie-invalideringshandlers van elke worker-core. Wanneer de ringwachtrij van een worker-core vol is, worden updates samengevoegd tot één volledige invalidering en na herstel geleverd, zonder stille gegevensverlies. De ingebedde single-threaded assembly en `run_topology` delen dezelfde `ChangeWatcher`-eindpunten.

De singleton-slot is een atomische vlag op procesniveau. Een tweede instantie in hetzelfde proces retourneert `Error::DuplicateInstance`. De vlag wordt vrijgegeven nadat de eerste instantie is opgeheven. `shutdown()` stopt met het accepteren van werk en geeft de vlag vrij. Er worden geen resterende handles gegenereerd.
