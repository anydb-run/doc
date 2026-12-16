# anydb

`anydb` er den innebyggde motorpakken for anydb: den samler «én Infra/CDC/GC-kjerne + N SQL-arbeiderkjerner» i prosessen, og kaller katalogen, utføreren og TiKV-klienten direkte, og omgår PostgreSQL Wire-koding/avkoding.

Den adresserer to kategorier med problemer:

- Applikasjoner eller tester må kjøre en ekte multi-org SQL-motor i samme prosess uten å påta seg nettverks- eller protokkoloverhead;
- `anydbd`-daemonen trenger en gjenbruksbar kjøringsplattform: kjerneseleksjon, binding, utstråling av skadring mellom kjerner, faktureringssamling og elegant nedstenging er alle sentralisert her.

## Hurtigstart

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // legger til 1 Infra-kjerne, 3 kjerner totalt
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` har én instans-slot per tråd. Dobbel oppretting returnerer `Error::DuplicateInstance`; instansen kan opprettes på nytt etter at den første er fjernet.

## Kjerntyper

- `AnyDbInstance`: eier Infra-kjernen og `worker_core_cnt` arbeiderkjerner; ansvarlig for kjerneseleksjon, sekvensiert CDC-skadring-utstråling, fakturering og kontrollkøer.
- `SessionHandle`: en `!Send` innebygd SQL-håndtak bundet til den aktuelle reaktoren. Uttrykk utføres via `anydb_parser -> anydb_plan -> anydb_exec`; virtuelle tabeller syntetiseres av `anydb_sysview`, og `EXPLAIN` renderes av `anydb_gen`. Støtter multi-tabell-JOIN, `WHERE`, aggregering, vindusfunksjoner, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplisitte transaksjoner og utvidede protokkolparametere.
- `PgOrgAuth`: innloggingsløsning og godkjenning av tilkobling basert på `OrgPlane`, med routing i rekkefølgen TLS SNI, `org`-parameter, `user@org` og standard organisasjon, og håndheving av tilkoblingsgrenser på organisasjon/database/rolle-nivå via `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementerer `SqlSessionSpi`, slik at `pg/server` kan styre den direkte over PG Wire-tilkoblinger.
- `EmbedReplBackend`: implementerer `ReplBackend` fra `pg/repl`; slots og snapshot-vannmerker bruker optimistiske Percolator-transaksjoner for atomar sammenlign-og-sett, med endringsstrømmen hentet fra CDC for samme nøkkelrom.
- `UsageFlushMsg`: en `Copy`-faktureringsslice som sendes fra arbeiderkjerner til Infra-kjernen via `hio::chan`.

## Funksjonsgater

`pg`-funksjonen aktiverer hele SQL-utførelseskjeden, Tier-2, fulltekstssøk og partisjoneringsevner, og trekker med avhengigheter som `sql/*`, `anydb_fts` og `anydb_partition`; `mariadb`, `oracle` og `valkey` registrerer foreløpig kun sine respektive `EngineModuleSpi`-beskrivelser uten å trekke med SQL-stakken.

Når kun en ikke-PostgreSQL-motor er nødvendig, brukes `--no-default-features --features valkey` (eller `mariadb`, `oracle`): det innebyggerte laget eksponerer da kun konfigurasjon, modulbeskrivelser, kjøretidsmålinger og fakturadelinger, mens SQL-typer som `AnyDbInstance` og `EmbedSqlSession` utelates fra kompileringen.

## Konfigurasjon

`AnyDbConfig` omfatter nøkkelplass, kjernevalg, work_mem, TiKV 9-tuning, gRPC-komprimering, AutoID-mellomlagring, TLS, fakturaspøling og plassholdere for cold-tier. Når `pd_endpoint_li` er tom, brukes en deterministisk mock-kluster i prosessen; når den er ikke-tom, kobles den til PD, løser eller oppretter nøkkelplassen, oppdager lagringsenheter og etablerer en ekte TiKV-klient.

`tls_mode_explicit` registrerer om modusen ble eksplisitt angitt av operatøren: kun en utledet modus fremmes til `allow` når sertifikater er tilgjengelige, mens en eksplisitt `disabled` forblir uforandret. `auto_create_keyspace` styrer om nøkkelplassen skal opprettes når den mangler.

Viktige begrensninger:

- `default_org_timeout` er kun en mal ved opprettelsestidspunktet for `CREATE ORG`; standardverdien `0` betyr ingen grense. Det finnes ingen global hard timeout-grense ved kjøretid.
- Sesjonstimeout bestemmes ved å ta det ikke-null-minimumet over organisasjons-, database-, rolle- og sesjonsnivå; `SET ... = 0` eller en for stor verdi kan ikke overskrive en ikke-null øvre grense.
- `autoid` standardverdier: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` er standard satt til `None`.

## Semantikk for setningsutførelse

- En `SimpleQuery` kan inneholde flere uttalelser: `execute_simple` utfører dem én etter én ved grensene parseren angir, returnerer utdataene for hver uttalelse og stopper ved den første feilen. En feil i en eksplisitt transaksjon ruller tilbake den gjeldende transaksjonen og går inn i `Failed`-tilstanden. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` vedlikeholder savepoint-dybde innenfor den gjeldende transaksjonen; bruk av dem utenfor en transaksjon returnerer `25P01`. `BEGIN ISOLATION LEVEL ...` starter en transaksjon på det forespurte isolasjonsnivået; write-skew i serializable-transaksjoner forkastes ved commit-tidspunktet ved predikatvalidering og returnerer `40001`.
- En ventende Portal materialiserer og cacher alle rader ved første `Execute`; påfølgende `Execute`-kall kutter bare ved offset og gjengir ikke DML. Tidsavbrudd kontrolleres før binding.
- Dataendrende CTE-er utfører først `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialiserer de returnerte radene til en `VALUES`-relasjon og utfører deretter hoveduttalelsen; endrende CTE-er uten `RETURNING` støttes ikke. Under implisitte transaksjoner kommitteres hele uttalelsen innenfor samme transaksjon.
- SQL-kursorer materialiseres innenfor en transaksjon via `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` støtter `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` og `BACKWARD`. `CLOSE` lukker en enkelt kursor eller alle kursorer. Ikke holdte kursorer lukkes ved commit eller rollback. `WITH HOLD` returnerer `0A000`.
- Uttalelsetidsstempler som `now()` og `current_timestamp` forblir konsistente gjennom alle rader og uttrykk innenfor samme uttalelse.
- DML uten `RETURNING` genererer fortsatt `INSERT 0 N`, `UPDATE N` og `DELETE N` basert på det faktiske antallet berørte rader.
- `ON CONFLICT DO UPDATE` overskriver kun `SET`-kolonnene fra den konfliktende raden. Både `EXCLUDED` og måltabellens kolonner kan delta i uttrykk. Når `anydb.on_conflict_defer_autoid` er aktivert, oppdages primærnøkkel- og unike-indekskonflikter først før AutoID tildeles. En skrivefeil ruller tilbake den siste AutoID-tildelingen. En annen treff på samme konfliktmål innenfor samme kommando returnerer `21000`. `DO UPDATE`, `DO SELECT` og `MERGE` har hver sin egen PostgreSQL-native feilmelding.

## Tier-2-funksjoner

`SessionHandle` behandler et sett med utvidelsesuttalelser før planleggeren:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` og `SELECT func()` uten parametere kompileres og utføres av `anydb_plpgsql`. Den gjeldende verten utfører kun kontrollflyt, tildelinger, `RAISE` og uttrykk. SQL innebygd i en funksjonskropp returnerer `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registrerer deskriptorer for `anydb_trigger`. Før og etter `INSERT`/`UPDATE`/`DELETE` utløses uttalelsenivåets `BEFORE`/`AFTER`-utløsere én gang per hendelse. Enkle og utvidede forespørselsprotokoller deler den samme utløserveien. Radnivåets og overgangstabellens utløsere krever fortsatt utføreren sin radpipe.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` oppretter en `anydb_partition`-katalog. `partition_for(table, key)` returnerer den tilsvarende fysiske partisjon.
- `to_tsvector(...) @@ to_tsquery(...)` evalueres direkte av `anydb_fts`. Parametre deles på toppnivå-komma. Komma inne i streng deles ikke. `LISTEN`/`UNLISTEN`/`NOTIFY` fordeles gjennom motorens sesjonslyttebord. `take_notification_li()` henter og leverer varsler. `NOTIFY` leveres kun ved commit av transaksjonen. Påvente elementer forkastes ved tilbakerulling eller uttalelsessvikt. `rls_visible(table, cmd, ...)` bestemmer radsynlighet ved hjelp av `RlsPolicy`/`RlsPlan`.

## Topologi og nedstenging

`new()` velger en kjerne via `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Når `pin_cpu_li` er ikke-tom, brukes `Placement::PinList`. Hvis CPU-fastbinding avvises i en begrenset container, beholdes den valgte kjernen, og en enkelt eksplisitt advarsel logges.

`run_topology()` bruker `hio::run_each` til å starte de faktiske `N + 1` bundne trådene. Hver tråd kaller internt `pin_verify`. Infra-kjernen samler inn `CoreState` fra alle arbeidskjernene, overlever mottakspunktene utskilt fra `ChangeWatcher` til de tilsvarende arbeidskjernene, finaliserer faktureringssegmentene og skyver frem GC-sikkerhetspunkter på det faktiske clusteret. Hver arbeidskjern bygger sin egen motor og kjører arbeidsløkken som gis av kalleren.

Infra-kjernen har enerett på den ordnede katalog-CDC-pipelinen, GC-koordinering og finalisering av fakturering. Arbeidskjerner deler ikke skrivbar forretningsstatus. `CdcPipeline` projiserer kommiterte endringer til kompakte `InvalidationKey`-oppføringer. `ChangeWatcher` leverer dem i kommiteringsrekkefølge til hver arbeidskjernes katalog-, org-, AutoID- og partisjonsinvalidiseringsbehandlere. Når en arbeidskjernes ringkø er full, slås oppdateringene sammen til én full invalidisering og leveres etter gjenoppretting, uten stille tap. Den innebygde enkelttrådede monteringen og `run_topology` deler de samme `ChangeWatcher`-endepunktene.

Singleton-plassen er et atomært flagg på prosessnivå. En annen instans i samme prosess returnerer `Error::DuplicateInstance`. Flagget frigis etter at den første instansen er fjernet. `shutdown()` slutter å ta imot arbeid og frigir flagget. Ingen resterende håndtak produseres.
