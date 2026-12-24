# anydb

`anydb` er anydbs indlejrede motor-crate: Den sammensætter "en Infra/CDC/GC-kernemotor + N SQL-arbejdskernemotorer" inden for processen og kalder direkte på kataloget, eksekutøren og TiKV-klienten, og undgår dermed PostgreSQL Wires kodning/afkodning.

Det løser to kategorier af problemer:

- En applikation eller test skal køre en ægte SQL-motor med flere lejere i samme proces uden at skulle bære netværks- eller protokolloverhead;
- `anydbd`-dæmonen kræver en genanvendelig runtime-basis: Valg af kernemotorer, binding, spredning af invalidering tværs ad kernemotorer, samlet fakturering og elegant nedlukning er alle koncentreret her.

## Hurtig start

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Tilføj 1 Infra-kernemotor, i alt 3 kernemotorer
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` har kun én instanceplads pr. tråd. Gentagen oprettelse returnerer `Error::DuplicateInstance`; en ny instance kan først oprettes, efter at den første er frigivet.

## Kerntyper

- `AnyDbInstance`: Besidder en Infra-kernemotor og `worker_core_cnt` arbejdskernemotorer; den står for valg af kernemotorer, sekventiel spredning af CDC-invalidering, fakturering og kontrolkøer.
- `SessionHandle`: Et `!Send`-indlejret SQL-håndtag bundet til den aktuelle Reactor. Sætninger eksekveres via `anydb_parser -> anydb_plan -> anydb_exec`; virtuelle tabeller syntetiseres af `anydb_sysview`, og `EXPLAIN` gengives af `anydb_gen`. Understøtter JOIN mellem flere tabeller, `WHERE`, aggregering, vinduesfunktioner, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplíc
- `PgOrgAuth`: Loginanalyse og forbindelsesadgang baseret på `OrgPlane`; routing sker i rækkefølgen TLS SNI, `org`-parameteren, `user@org` og standardtenant, og forbindelsesbegrænsninger håndhæves strengt på tenant-, database- og rolle-niveau via `SYS_CONN_LEASE`.
- `EmbedSqlSession`: Implementerer `SqlSessionSpi`, så `pg/server` kan drive forbindelser direkte via PG Wire.
- `EmbedReplBackend`: Implementerer `ReplBackend` i `pg/repl`; slots og snapshot-vandstande bruger optimistiske Percolator-transaktioner til atomar sammenlign og udskift (CAS), og ændringsstrømmen stammer fra CDC i det samme nøgleområde.
- `UsageFlushMsg`: Sendes af arbejdskernen til Infra-kernens `Copy`-afregningssektion via `hio::chan`.

## Funktionsbrydere

`pg`-funktionen kan aktivere den fulde SQL-udeføringskæde, Tier-2, fuldtekstsøgning og partitioneringsfunktioner samt indføre afhængigheder som `sql/*`, `anydb_fts` og `anydb_partition`; `mariadb`, `oracle` og `valkey` registrerer derimod i øjeblikket kun deres respektive `EngineModuleSpi`-deskriptorer og indfører ikke SQL-stakken.

Når der kun kræves en ikke-PostgreSQL-motor, skal du bruge `--no-default-features --features valkey` (eller `mariadb`, `oracle`): I dette tilfælde eksponerer det indlejrede lag kun konfiguration, moduldeskriptorer, runtime-metriker og afregningssektioner, mens SQL-typer som `AnyDbInstance` og `EmbedSqlSession` ikke kompileres ind.

## Konfiguration

`AnyDbConfig` omfatter nøgleområde, kernevælg, arbejdsmemory, TiKV 9-optimering, gRPC-komprimering, AutoID-cache, TLS, afregningsscrubning og pladsholdere til koldlager. Hvis `pd_endpoint_li` er tom, anvendes en deterministisk in-process simuleret klynge; hvis den ikke er tom, oprettes der forbindelse til PD, nøgleområdet tolkes eller oprettes, lagernoder opdages, og der etableres en ægte TiKV-klient.

`tls_mode_explicit` registrerer, om tilstanden er angivet eksplicit af operatøren: Når certifikater er tilgængelige, opgraderes kun den udledte tilstand til `allow`, mens en eksplicit angivet `disabled` forbliver uændret. `auto_create_keyspace` styrer, om nøgleområdet automatisk oprettes, hvis det mangler.

Nøglebegrænsninger:

- `default_org_timeout` fungerer kun som skabelon ved oprettelse med `CREATE ORG`; standardværdien `0` betyder ingen begrænsning. Der findes ingen global hård timeout-grænse i runtime.
- Sessionstimeout bestemmes af den mindste ikke-nul-værdi på organisations-, database-, rolle- og sessionsniveau; `SET ... = 0` eller en for stor værdi kan ikke overskrive en ikke-nul-grænse på et overordnet niveau.
- `autoid`-standardværdier: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` er som standard `None`.

## Semantik for udførelse af udsagn

- `SimpleQuery` kan indeholde flere sætninger: `execute_simple` udfører dem én ad gangen efter de grænser, som parseren angiver, returnerer output for hver sætning og stopper ved første fejl. En fejl inden for en eksplicit transaktion ruller den aktuelle transaktion tilbage og overgår til `Failed`-status. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` vedligeholder savepoint-dybde inden for den aktuelle transaktion; brug uden for en transaktion returnerer `25P01`. `BEGIN ISOLATION LEVEL ...` indleder en transaktion med den anmodede isolationsgrad; skriveafvigelse i serialiserbare transaktioner afvises ved commit via predikatvalidering og returnerer `40001`.
- Enventerende portaler materialiseres og cachelagres ved første `Execute`, så alle rækker gemmes; efterfølgende `Execute`-kald klipper kun resultatet efter offset og genafspiller ikke DML. Timeout kontrolleres før binding.
- Dataændrende CTE'er udfører først `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialiserer de returnerede rækker som et `VALUES`-forhold og udfører derefter hovedsætningen; ændrende CTE'er uden `RETURNING` understøttes ikke. Under en implicit transaktion committes hele sætningen i samme transaktion.
- SQL-cursors materialiseres inden for en transaktion via `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` understøtter `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` og `BACKWARD`. `CLOSE` lukker en enkelt cursor eller alle cursors. Cursors, der ikke holdes, lukkes ved commit eller rollback. `WITH HOLD` returnerer `0A000`.
- Tidsstempler for sætninger (såsom `now()` og `current_timestamp`) forbliver konsistente mellem alle rækker og udtryk inden for den samme sætning.
- DML uden `RETURNING` genererer stadig `INSERT 0 N`, `UPDATE N` og `DELETE N` baseret på det faktiske antal påvirkede rækker.
- `ON CONFLICT DO UPDATE` overskriver kun kolonnerne i `SET`-sætningen med værdierne fra den konfliktende række. Både `EXCLUDED` og kolonnerne i måltabellen kan indgå i udtryksberegninger. Når `anydb.on_conflict_defer_autoid` er aktiveret, detekteres primærnøgle- og unike-indekskonflikter først, hvorefter AutoID allokeres. Ved skrivefejl rulleres den seneste AutoID-allokering tilbage. Et andet hit på det samme konfliktmål inden for samme kommando returnerer `21000`. `DO UPDATE`, `DO SELECT` og `MERGE` medbringer hver deres native PostgreSQL-fejlmeddelelse.

## Sekundære funktioner

`SessionHandle` behandler en række udvidede sætninger før planlæggeren:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` samt parameterfri `SELECT func()` kompileres og udføres af `anydb_plpgsql`. Den aktuelle vært udfører kun kontrolflow, tildelinger, `RAISE` og udtryk. SQL indlejret i funktionskroppen returnerer `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registrerer deskriptorer for `anydb_trigger`. Før og efter `INSERT`/`UPDATE`/`DELETE` udløses sætningsniveaus `BEFORE`/`AFTER`-triggere én gang pr. hændelse. Protokollen for simple forespørgsler og protokollen for udvidede forespørgsler deler den samme triggersti. Triggere på rækkeniveau og triggere med overgangstabeller kræver stadig støtte til rækkepipeline i executioneren.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` opretter et `anydb_partition`-katalog. `partition_for(table, key)` returnerer den fysiske partition, der matcher.
- `to_tsvector(...) @@ to_tsquery(...)` evalueres direkte af `anydb_fts`. Parametre adskilles af kommaer på topniveau, mens kommaer i strenge ikke bruges til adskillelse. `LISTEN`/`UNLISTEN`/`NOTIFY` distribueres via motorens session-lytningstabel. `take_notification_li()` henter og leverer notifikationer. `NOTIFY` leveres kun, når transaktionen committes. Ved rollback eller sætningsfejl kasseres afventende elementer. `rls_visible(table, cmd, ...)` bruger `RlsPolicy`/`RlsPlan` til at afgøre rækkevisibilitet.

## Topologi og lukning

`new()` vælger kerne via `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Når `pin_cpu_li` ikke er tom, bruges `Placement::PinList`. Hvis CPU-binding afvises i en begrænset container, bevares den valgte kerne, og der logges en tydelig advarselsbesked.

`run_topology()` starter de faktiske `N + 1` kernbundne tråde via `hio::run_each`. Inden i hver tråd kaldes `pin_verify`. Infra-kernen indsamler `CoreState` fra alle arbejds-kerner, overdrager modtagerenden af `ChangeWatcher` til den tilhørende arbejds-kern, fuldfører faktureringssegmenter og fremrykker GC-sikkerhedspunkter i det faktiske cluster. Hver arbejds-kern opbygger sin egen motor og kører den arbejdscyklus, som kalderen angiver.

Infra-kernen har eksklusivt ansvar for den ordnede katalog-CDC-pipeline, GC-koordinering og fakturaafregning. Arbejds-kerner deler ikke skrivbar forretningsstatus med hinanden. `CdcPipeline` projicerer committede ændringer som kompakte `InvalidationKey`-poster. `ChangeWatcher` distribuerer posterne i commit-rækkefølge til de enkelte arbejds-kerners katalog-, organisations-, AutoID- og partitionsugyldiggørelsesbehandlere. Når en arbejds-kerns ringkø er fuld, slås opdateringer sammen til én fuldstændig ugyldiggørelsesnotifikation og leveres efter genoptagelse uden stille tab. Indlejret entrådet samling deler den samme `ChangeWatcher`-endepunkt som `run_topology`.

Singleton-slots er procesniveaus atomære flag. Hvis en anden instans oprettes i den samme proces, returneres `Error::DuplicateInstance`. Når den første instans frigives, frigives flaget tilsvarende. `shutdown()` stopper modtagelsen af opgaver og frigiver flaget uden at efterlade nogen resterende håndtag.
