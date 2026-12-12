# anydb

`anydb` er en innebygd motorkrate for anydb: Den setter sammen «én Infra/CDC/GC-kjerne + N SQL-arbeidskjerner» innenfor én prosess, kaller katalogen, utføreren og TiKV-klienten direkte og hopper over koding/avkoding av PostgreSQL Wire.

Den løser to typer problemer:

- Applikasjoner eller tester trenger å kjøre en reell flertileier-SQL-motor i samme prosess, uten å legge til nettverks- og protokolloverhead;
- Vaktholdprosessen `anydbd` trenger en gjenbrukbar runtime-basis: valg av kjerne, binding, spredning av feil mellom kjerner, samling av forbruksstatistikk og elegant nedstenging er alle samlet her.

## Kom i gang raskt

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Legg til 1 Infra-kjerne til, totalt 3 kjerner
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` har bare én instansplass i den aktuelle tråden. Gjentatt opprettelse returnerer `Error::DuplicateInstance`, og instansen kan opprettes på nytt etter at den første er destruert.

## Kernetyper

- `AnyDbInstance`: Eier én Infra-kjerne og `worker_core_cnt` arbeidskjerner; ansvarlig for valg av kjerne, ordnet spredning av CDC-feil, forbruksstatistikk og kontrollkøer.
- `SessionHandle`: En `!Send` innebygd SQL-håndtak, knyttet til den aktuelle reaktoren. Setninger kjøres via `anydb_parser -> anydb_plan -> anydb_exec`, virtuelle tabeller syntetiseres av `anydb_sysview`, og `EXPLAIN` renderes av `anydb_gen`; støtter JOIN over flere tabeller, `WHERE`, aggregering, vindusfunksjoner, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplisitte transaksjoner og utvidede protokollparametere.
- `PgTenantAuth`: Innloggingsanalyse og tilgangskontroll basert på `TenantPlane`. Routing skjer i rekkefølgen TLS SNI, `tenant`-parameter, `user@tenant` og standardtileier, og antall tillatte forbindelser håndteres på tre nivåer – tileier, database og rolle – gjennom `SYS_CONN_LEASE`.
- `EmbedSqlSession`: Implementerer `SqlSessionSpi` og lar `pg/server` styre den direkte over en PG Wire-forbindelse.
- `EmbedReplBackend`: Implementerer `ReplBackend` i `pg/repl`; plasser og snapshotnivåer utføres som atomære compare-and-put-operasjoner med optimistiske Percolator-transaksjoner, og endringsstrømmen kommer fra CDC for samme keyspace.
- `UsageFlushMsg`: En forbruksbrikke for `Copy`, sendt fra arbeidskjernen til Infra-kjernen via `hio::chan`.

## Funksjonskontroll

`pg`-funksjonen aktiverer den fullstendige SQL-utføringskjeden, Tier-2, fulltekstsøk og partisjonering, og henter med seg avhengigheter som `sql/*`, `anydb_fts` og `anydb_partition`; `mariadb`, `oracle` og `valkey` registrerer for øyeblikket bare sine egne `EngineModuleSpi`-beskrivere og inkluderer ikke SQL-stakken.

Når bare en ikke-PostgreSQL-motor er nødvendig, kan man bruke `--no-default-features --features valkey` (eller `mariadb` eller `oracle`): Innebygningslaget eksponerer da bare konfigurasjon, modulbeskrivelser, runtime-metrikk og forbruksbrikker; SQL-typer som `AnyDbInstance` og `EmbedSqlSession` inkluderes ikke i kompileringen.

## Konfigurasjon

`AnyDbConfig` dekker keyspace, valg av kjerne, work_mem, finjustering av TiKV 9, gRPC-komprimering, AutoID-caching, TLS, oppdatering av forbruksstatistikk og plassholdere for kaldt lag. Hvis `pd_endpoint_li` er tom, brukes en deterministisk mock-kluster innenfor prosessen; hvis den ikke er tom, kobles den til PD, analyserer eller oppretter keyspace, oppdager store og etablerer en reell TiKV-klient.

`tls_mode_explicit` registrerer om modusen er angitt eksplisitt av operatøren: Bare en utledet modus oppgraderes til `allow` når sertifikatene er komplette; eksplisitt `disabled` beholdes uendret. `auto_create_keyspace` styrer om keyspace skal opprettes når den mangler.

Nøkkelbegrensninger:

- `default_tenant_timeout` er bare en mal for opprettelsestiden til `CREATE TENANT`; standardverdien `0` betyr ingen begrensning. Under kjøring finnes det ingen global, hard tidsavbruddsgrense.
- Tidsavbrudd for økter beregnes som den minste ikke-null-verdien blant de fire nivåene tileier, database, rolle og økt. Verken `SET ... = 0` eller svært store verdier kan overstige en ikke-null-grense på et høyere nivå.
- `autoid` har standardverdiene `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` og `max_step_i32 = 4096`.
- `cold_store` har standardverdien `None`.

## Semantikk for setningsutførelse

- En `SimpleQuery` kan inneholde flere setninger: `execute_simple` kjører dem én etter én etter setningsgrensene som parseren angir, returnerer utdataene for hver setning og stanser ved den første feilen. En feil i en eksplisitt transaksjon ruller tilbake den aktuelle transaksjonen og fører økten til `Failed`-tilstanden. `SAVEPOINT`, `RELEASE SAVEPOINT` og `ROLLBACK TO SAVEPOINT` styrer dybden på lagringspunktene innenfor den aktuelle transaksjonen; bruk utenfor en transaksjon returnerer `25P01`. `BEGIN ISOLATION LEVEL ...` åpner en transaksjon med det forespurte isolasjonsnivået; skjevhet i skrivetilgang for serialiserte transaksjoner avslås ved commit gjennom predikatsjekk og returnerer `40001`.
- En suspendert portal materialiserer alle rader og cacher dem ved første `Execute`; senere `Execute`-kall deler bare ut data basert på offset og gjenspiller ikke DML. Tidsavbrudd kontrolleres før binding.
- CTE-er som endrer data, kjører først `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` og materialiserer de returnerte radene som en `VALUES`-relasjon før hovedsetningen kjøres; CTE-er som endrer data uten `RETURNING` støttes ikke. I en implisitt transaksjon committes hele setningen innenfor én og samme transaksjon.
- SQL-arkursorer materialiseres innenfor en transaksjon med `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` støtter `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` og `BACKWARD`, mens `CLOSE` lukker én eller alle arkursorer. Ved commit eller rollback lukkes arkursorer som ikke holdes, og `WITH HOLD` returnerer `0A000`.
- Stamtidsverdier som `now()` og `current_timestamp` er konsistente over alle rader og uttrykk innenfor samme kommando.
- DML uten `RETURNING` genererer fortsatt `INSERT 0 N`, `UPDATE N` og `DELETE N` basert på antallet rader som faktisk ble påvirket.
- `ON CONFLICT DO UPDATE` dekker bare `SET`-kolonnene ut fra konfliktrekken, og både `EXCLUDED` og kolonnene i måltabellen kan inngå i uttrykkene. Når `anydb.on_conflict_defer_autoid` er aktivert, oppdages først konflikter med primærnøkler og unike indekser, og deretter tildeles AutoID. Hvis innskrivningen mislykkes, tilbakestilles den siste tildelingen. Dersom samme konfliktmål treffes en andre gang innenfor samme kommando, returneres `21000`. `DO UPDATE`, `DO SELECT` og `MERGE` bærer hver sin opprinnelige PostgreSQL-feilmelding.

## Tier-2-funksjonalitet

`SessionHandle` behandler en gruppe utvidede kommandoer før planleggeren:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` og `SELECT func()` uten parametere kompileres og kjøres av `anydb_plpgsql`. Den aktuelle verten utfører bare kontrollflyt, tildelinger, `RAISE` og uttrykk. SQL som er innebygd i en funksjonskropp, returnerer `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` registrerer deskriptor for `anydb_trigger`, og utløser ett setningsnivå-`BEFORE`/`AFTER`-utløser per hendelse før/etter `INSERT`/`UPDATE`/`DELETE`; enkle forespørsler og utvidet forespørselsprotokoll følger samme utløsersti, mens radnivå- og transition table-utløsere krever fortsatt utførers radpipeline.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` etablerer katalogen `anydb_partition`, og `partition_for(table, key)` returnerer den fysiske partisjonen som treffes.
- `to_tsvector(...) @@ to_tsquery(...)` evalueres direkte av `anydb_fts`; parametre deles ved toppnivå-kommaer, men kommaer innenfor strenger deles ikke; `LISTEN`/`UNLISTEN`/`NOTIFY` distribueres via øktlyttertabel i motoren, og `take_notification_li()` henter og leverer dem. `NOTIFY` leveres kun ved transaksjonskommitering; tilbakestilling eller setningssvikt kaster midlertidige elementer. `rls_visible(table, cmd, ...)` bruker `RlsPolicy`/`RlsPlan` til å avgjøre radsynlighet.

## Topologi og nedstenging

`new()` velger kjerne via `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; bruker `Placement::PinList` når `pin_cpu_li` ikke er tom. Når begrensede containere nekter CPU-binding, beholde valgt kjerne og logge én tydelig advarsel.

`run_topology()` bruker `hio::run_each` til å starte de faktiske `N + 1` bundne trådene: hver tråd kaller internt `pin_verify`, Infra-kjernen samler inn `CoreState` fra hver arbeidskjerne, leverer mottakspunktene som `ChangeWatcher` har delt ut til tilsvarende arbeidskjerne, komprimerer faktureringsdelene, og fremrykker GC-sikkerhetspunkt i den faktiske klyngen. Hver arbeidskjerne etablerer sin motor og kjører arbeidsløkken levert av kaller.

Infra-kjernen eier eksklusivt den ordnede CDC-pipelinen for kataloger, GC-koordinering og faktureringskomprimering; arbeidskjernene deler ikke skrivbar forretningsstatus. `CdcPipeline` projiserer kommitterte endringer som kompakte `InvalidationKey`-er, og `ChangeWatcher` leverer dem i kommitteringsrekkefølge til hver arbeidskjernes katalog-, leietaker-, AutoID- og partisjons-ugyldiggjøringsbehandlere; når en arbeidskjernes ringkø er full, slås ugyldiggjøringene sammen til én fullstendig ugyldiggjøring, leveres på nytt etter gjenopprettelse, uten stiller pakketap. Innebygd enkelttrådsoppsett og `run_topology` bruker samme sett `ChangeWatcher`-endepunkter.

Enkeltinstanssporet er et prosessnivå atomært flagg: en annen instans i samme prosess returnerer `Error::DuplicateInstance`, og flagget frigis når første instans destrueres. `shutdown()` stopper mottak av arbeid og frigir flagget; ingen gjenstående håndtak produseres.
