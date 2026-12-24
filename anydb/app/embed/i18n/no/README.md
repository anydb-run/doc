# anydb

`anydb` er en innebygd motorkratt for anydb: Den setter sammen «én Infra/CDC/GC-kjerne + N SQL-arbeidskjerner» innenfor prosessen, kaller direkte på katalog, eksekutor og TiKV-klient og omgår koding/avkoding i PostgreSQL Wire.

Den adresserer to kategorier med problemer:

- Applikasjon eller test som skal kjøre en reell flerleietaker-SQL-motor i samme prosess, uten å bære nettverks- eller protokolloverhead;
- `anydbd`-bakgrunnsprosessen trenger en gjenbrukbar runtime-basis: kjernevalg, binding, feilspredning mellom kjerner, aggregering av fakturering og elegant nedstenging er alle samlet her.

## Hurtigstart

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Legg til én Infra-kjerne, totalt 3 kjerner
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` har bare én instansplass per tråd. Gjentatt opprettelse returnerer `Error::DuplicateInstance`; en ny instans kan først opprettes etter at den første er frigitt.

## Kjerntyper

- `AnyDbInstance`: har én Infra-kjerne og `worker_core_cnt` arbeidskjerner; ansvarlig for kjernevalg, ordnet spredning av CDC-feil, fakturering og kontrollkøer.
- `SessionHandle`: en `!Send`-innbygd SQL-håndtak knyttet til den aktuelle Reactoren. Setninger eksekveres via `anydb_parser -> anydb_plan -> anydb_exec`; virtuelle tabeller syntetiseres av `anydb_sysview`, og `EXPLAIN` renderes av `anydb_gen`. Støtter JOIN over flere tabeller, `WHERE`, aggregering, vindusfunksjoner, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplisitte transaksjoner og utvidede protokollparametere.
- `PgOrgAuth`: innloggingsanalyse og tilgangskontroll basert på `OrgPlane`. Routing skjer i rekkefølgen TLS SNI, `org`-parameteren, `user@org` og standardleietaker, og tilkoblingsbegrensninger håndheves på leietaker-/database-/rolle nivå via `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementerer `SqlSessionSpi`, slik at `pg/server` kan kobles direkte via PG Wire.
- `EmbedReplBackend`: implementerer `ReplBackend` i `pg/repl`; spor og øyeblikksbildets vannstandsnivå bruker optimistiske Percolator-transaksjoner for å utføre atomar sammenligning og utveksling (CAS), og endringsstrømmen kommer fra CDC for samme nøkkelrom.
- `UsageFlushMsg`: en `Copy`-faktureringsdel som sendes fra arbeidskjernene til Infra-kjernen via `hio::chan`.

## Funksjonsbrytere

`pg`-funksjonen aktiverer hele SQL-eksekveringskjeden, Tier-2, fulltekstsøk og partisjoneringsfunksjoner, og introduserer avhengigheter som `sql/*`, `anydb_fts` og `anydb_partition`. `mariadb`, `oracle` og `valkey` registrerer for øyeblikket bare sine respektive `EngineModuleSpi`-beskrivere og introduserer ikke SQL-stakken.

Når du bare trenger en ikke-PostgreSQL-motor, bruk `--no-default-features --features valkey` (eller `mariadb`, `oracle`): da eksponerer det innebygde laget bare konfigurasjon, modulbeskrivere, runtime-metrikk og faktureringsdeler, mens SQL-typer som `AnyDbInstance` og `EmbedSqlSession` ikke kompileres inn.

## Konfigurasjon

`AnyDbConfig` omfatter nøkkelrom, kjernevalg, arbeidsminne, TiKV 9-optimalisering, gRPC-komprimering, AutoID-caching, TLS, faktureringsutskrift og plassholdere for kaldlagring. Når `pd_endpoint_li` er tom, brukes en deterministisk simulert kluster i prosessen; når den ikke er tom, kobles den til PD, analyserer eller oppretter nøkkelrommet, oppdager lagringsnoder og etablerer en reell TiKV-klient.

`tls_mode_explicit` brukes til å registrere om modusen er spesifisert eksplisitt av operatøren: når sertifikater er tilgjengelige, oppgraderes bare den utledede modusen til `allow`, mens en eksplisitt spesifisert `disabled` beholdes. `auto_create_keyspace` brukes til å kontrollere om nøkkelrommet opprettes automatisk når det mangler.

Nøkkelbegrensninger:

- `default_org_timeout` brukes bare som mal ved opprettelse med `CREATE ORG`; standardverdien `0` betyr ingen begrensning. Det finnes ingen global hard tidsavbruddsgrense i runtime.
- Tidsavbruddet for økten bestemmes av den minste verdien som er større enn null på organisasjons-, database-, rolle- og øktnivå. `SET ... = 0` eller en verdi som er for stor, kan ikke overskrive en ikke-null-grense på et overordnet nivå.
- `autoid`-standardverdier: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` er som standard `None`.

## Semantikk for setningsutførelse

- `SimpleQuery` kan inneholde flere setninger: `execute_simple` eksekverer dem én etter én i henhold til grensene parseren oppgir, returnerer utdataene for hver setning og stopper ved den første feilen. En feil innenfor en eksplisitt transaksjon ruller tilbake den aktuelle transaksjonen og går inn i `Failed`-tilstand. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` opprettholder dybden på lagringspunktene innenfor den aktuelle transaksjonen; bruk utenfor en transaksjon returnerer `25P01`. `BEGIN ISOLATION LEVEL ...` starter en transaksjon med den forespurte isolasjonsgraden. Skrivavvik i serialiserbare transaksjoner avslås ved commit gjennom predikatsjekk og returnerer `40001`.
- Ubehandlede portaler materialiserer og cacher alle rader ved første `Execute`; senere `Execute`-kall klipper bare resultatet i henhold til offset og gjenspiller ikke DML. Tidsavbrudd kontrolleres før binding.
- CTE-er som endrer data, eksekverer først `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` og materialiserer de returnerte radene som et `VALUES`-forhold, før hovedsetningen eksekveres. Modifiserende CTE-er uten `RETURNING` støttes ikke. I en implisitt transaksjon committes hele setningen i én og samme transaksjon.
- SQL-kursorer materialiseres innenfor en transaksjon ved hjelp av `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` støtter `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` og `BACKWARD`. `CLOSE` lukker én eller alle kursorer. Ikke-holdende kursorer lukkes ved commit eller rollback. `WITH HOLD` returnerer `0A000`.
- Setningstidsstempler (som `now()` og `current_timestamp`) er konsistente mellom alle rader og uttrykk innenfor den samme setningen.
- DML uten `RETURNING` genererer likevel `INSERT 0 N`, `UPDATE N` og `DELETE N` basert på antall faktisk påvirkte rader.
- `ON CONFLICT DO UPDATE` overskriver kun kolonnene i `SET`-setningen med verdiene fra den konfliktende raden. Både `EXCLUDED` og kolonnene i måltabellen kan inngå i uttrykksberegninger. Når `anydb.on_conflict_defer_autoid` er aktivert, detekteres først konflikter i primærnøkler og unike indekser før AutoID tildeles. Ved skrivefeil rulles den siste AutoID-tildelingen tilbake. Det andre treffet på samme konfliktmål innenfor samme kommando returnerer `21000`. `DO UPDATE`, `DO SELECT` og `MERGE` bærer hver sin opprinnelige PostgreSQL-feilmelding.

## Sekundære funksjoner

`SessionHandle` behandler en gruppe utvidede setninger før planleggeren:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` og `SELECT func()` uten parametere kompileres og kjøres av `anydb_plpgsql`. Den gjeldende verten utfører kun kontrollflyt, tildelinger, `RAISE` og uttrykk. SQL innebygd i funksjonskroppen returnerer `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registrerer deskriptorer for `anydb_trigger`. Før og etter `INSERT`/`UPDATE`/`DELETE` utløses setningsnivåtriggerne `BEFORE`/`AFTER` én gang per hendelse. Protokollene for enkle forespørsler og utvidede forespørsler deler samme triggersti. Trigger på radnivå og trigger med overgangstabell krever fortsatt støtte for radpipeline i utføreren.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` oppretter en `anydb_partition`-katalog. `partition_for(table, key)` returnerer den fysiske partisjonen som samsvarer.
- `to_tsvector(...) @@ to_tsquery(...)` evalueres direkte av `anydb_fts`. Parametrene skilles med komma på toppnivå, mens komma inne i strenger ikke deles. `LISTEN`/`UNLISTEN`/`NOTIFY` distribueres via motorens lyttetabell for økter. `take_notification_li()` henter og leverer varsler. `NOTIFY` leveres kun ved transaksjonscommit. Ved rollback eller setningsfeil forkastes ubehandlede elementer. `rls_visible(table, cmd, ...)` avgjør radens synlighet ved hjelp av `RlsPolicy`/`RlsPlan`.

## Topologi og nedstenging

`new()` velger kjerne ved hjelp av `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Når `pin_cpu_li` ikke er tom, brukes `Placement::PinList`. Hvis CPU-tilknytning avslås i en avgrenset container, beholdes den valgte kjernen og en tydelig advarsel logges.

`run_topology()` bruker `hio::run_each` til å starte de faktiske `N + 1` tilknyttede trådene. Hver tråd kaller internt `pin_verify`. Infra-kjernen samler inn `CoreState` fra alle arbeidskjernene, overleverer mottakspunktene skilt ut fra `ChangeWatcher` til de respektive arbeidskjernene, fullfører faktureringsdelingen og fremmer GC-sikkerhetspunktene i den virkelige klyngen. Hver arbeidskjerne bygger sin egen motor og kjører arbeidssyklusen som kalleren leverer.

Infra-kjernen har eksklusivt eierskap over den ordnede katalog-CDC-pipelinen, GC-koordinering og fakturaavregning. Arbeidskjernene deler ikke skrivbar forretningsstatus. `CdcPipeline` projiserer committede endringer som kompakte `InvalidationKey`-poster. `ChangeWatcher` distribuerer postene i commit-rekkefølge til katalog-, organisasjons-, AutoID- og partisjonsinvalidatorer på de respektive arbeidskjernene. Når en arbeidskjerne får full ringkø, samles oppdateringene til én fullstendig invalidiseringsmelding som leveres etter gjenoppretting, uten stilltavlegg. Den innebygde enkelttrådsasamblingen deler det samme `ChangeWatcher`-endepunktet som `run_topology`.

Enkeltinstanssporet er et prosessnivå-atomflagg. Ved opprettelse av en andre instans i samme prosess returneres `Error::DuplicateInstance`. Når den første instansen frigis, opphører flagget. `shutdown()` stopper mottak av oppgaver og frigir flagget uten å etterlate noen håndtak.
