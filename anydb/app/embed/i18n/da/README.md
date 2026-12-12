# anydb

`anydb` er anydbs indlejrede engine-crate: Den sammensætter inden for samme proces »én Infra/CDC/GC-kern + N SQL-arbejdskerner« og kalder direkte på catalog, executor og TiKV-klienten, uden at bruge PostgreSQL Wire-encoder/decoder.

Den løser to typer problemer:

- Applikationer eller tests skal kunne køre en ægte multitenant-SQL-engine i samme proces uden at medføre netværks- og protokolloverhead;
- Vagtprocessen `anydbd` har brug for en genbrugelig runtime-basis: kernevælg, binding, fejlbredning på tværs af kerner, faktureringssamling og elegant nedlukning er alle samlet her.

## Hurtig start

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Føj endnu 1 Infra-kern til, i alt 3 kerner
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` har kun én instanceplads i den aktuelle tråd. Gentagen oprettelse returnerer `Error::DuplicateInstance`, og en ny instance kan oprettes igen efter den første er destrueret.

## Kernetyper

- `AnyDbInstance`: Besidder Infra-kernen og `worker_core_cnt` arbejdskerner; står for kernevælg, ordnet CDC-fejlsbredning, fakturering og kontrolkøer.
- `SessionHandle`: Et `!Send`-indlejret SQL-håndtag bundet til den aktuelle reactor. Sætninger eksekveres via `anydb_parser -> anydb_plan -> anydb_exec`, virtuelle tabeller syntetiseres af `anydb_sysview`, og `EXPLAIN` renderes af `anydb_gen`; understøtter JOIN mellem flere tabeller, `WHERE`, aggregering, vinduesfunktioner, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplícite transaktioner og udvidede protokollparametre.
- `PgTenantAuth`: Loginanalyse og forbindelsescertificering baseret på `TenantPlane`. Routing sker i rækkefølgen TLS SNI, `tenant`-parameteren, `user@tenant` og standardtenanten, og `SYS_CONN_LEASE` håndterer grænser for antallet af forbindelser på tenant-/database-/rolle-niveau.
- `EmbedSqlSession`: Implementerer `SqlSessionSpi` og gør det muligt for `pg/server` direkte at drive PG Wire-forbindelser.
- `EmbedReplBackend`: Implementerer `ReplBackend` i `pg/repl`; slots og snapshot-niveauer håndteres atomært med optimistic Percolator-transaktioner via compare-and-put, og ændringsstrømmen stammer fra CDC i samme keyspace.
- `UsageFlushMsg`: En faktureringsbrik fra `Copy`, som sendes fra arbejdskernen til Infra-kernen via `hio::chan`.

## Funktionsgating

`pg`-feature aktiverer den fulde SQL-udførelseskæde, Tier-2, fuldtekstsøgning og partitionering samt afhængigheder som `sql/*`, `anydb_fts` og `anydb_partition`; `mariadb`, `oracle` og `valkey` registrerer i øjeblikket kun deres respektive `EngineModuleSpi`-deskriptorer og medfører ikke SQL-stacken.

Hvis der kun kræves en ikke-PostgreSQL-engine, kan man bruge `--no-default-features --features valkey` (eller `mariadb`, `oracle`): Indlejringslaget udsætter da kun konfiguration, modulbeskrivelse, runtime-metriker og faktureringsbrikker; SQL-typer som `AnyDbInstance` og `EmbedSqlSession` medtages ikke i kompileringen.

## Konfiguration

`AnyDbConfig` omfatter keyspace, kernevælg, work_mem, TiKV 9-optimering, gRPC-komprimering, AutoID-cache, TLS, faktureringsskrivning og pladsholder for koldt lager. Hvis `pd_endpoint_li` er tom, bruges en deterministisk mock-kluster inden for processen; ellers forbindes der til PD, keyspace analysere eller oprettes, stores opdages, og en ægte TiKV-klient etableres.

`tls_mode_explicit` registrerer, om tilstanden er angivet eksplícit af operatøren: Kun en udledt tilstand opgraderes til `allow`, når certifikaterne er komplette; eksplícit angivet `disabled` forbliver uændret. `auto_create_keyspace` bestemmer, om en keyspace skal oprettes, hvis den mangler.

Vigtige begrænsninger:

- `default_tenant_timeout` er kun en skabelon for oprettelsestiden ved `CREATE TENANT`; standardværdien `0` betyder ingen begrænsning, og der findes ingen global, fast timeout-grænse under kørsel.
- Sessionstimen udvælges som den mindste ikke-nul-værdi på tværs af tenant-, database-, rolle- og sessionsniveau. Hverken `SET ... = 0` eller meget store værdier kan overskride den ikke-nul-grænse, der er fastsat på et højere niveau.
- `autoid` har standardværdierne `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` og `max_step_i32 = 4096`.
- `cold_store` har standardværdien `None`.

## Semantik for sætningsudførelse

- En `SimpleQuery` kan indeholde flere sætninger: `execute_simple` eksekverer dem én efter én efter de grænser, parseren angiver, returnerer outputtet for hver sætning og stopper ved den første fejl. En fejl i en eksplícit transaktion ruller den aktuelle transaktion tilbage og fører til `Failed`-tilstanden. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` opretholder savepoint-dybden inden for den aktuelle transaktion; brug uden for en transaktion returnerer `25P01`; `BEGIN ISOLATION LEVEL ...` indleder en transaktion med det anmodede isolationsniveau, og skrive-skævhed i serialiserede transaktioner afvises ved commit via predikatkontrol og returnerer `40001`.
- En suspenderet portal materialiseres alle rækker ved den første `Execute` og cachés; efterfølgende `Execute`-kald skiver kun det angivne offsetinterval og genafspiller ikke DML. Timeout kontrolleres før binding.
- Dataændrende CTE'er eksekverer først `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialiserer de returnerede rækker som en `VALUES`-relation, hvorefter hovedsætningen eksekveres; CTE'er med ændringer uden `RETURNING` understøttes ikke. I en implicit transaktion committes hele sætningen inden for den samme transaktion.
- SQL-arkursorer materialiseres inden for en transaktion via `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` understøtter `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` og `BACKWARD`; `CLOSE` lukker en enkelt eller alle arkursorer; ved commit eller rollback lukkes arkursorer, der ikke holdes fast; `WITH HOLD` returnerer `0A000`.
- Udtryk som `now()`, `current_timestamp` og andre sætningsbårne tidsværdier forbliver konsistente på tværs af alle rækker og udtryk i den samme sætning.
- DML uden `RETURNING` genererer stadig `INSERT 0 N`, `UPDATE N` og `DELETE N` baseret på det faktiske antal påvirkede rækker.
- `ON CONFLICT DO UPDATE` tager udgangspunkt i den konfliktende række og overskrider kun `SET`-kolonner; `EXCLUDED` og kolonner i måltabellen kan begge indgå i udtrykket; når `anydb.on_conflict_defer_autoid` er aktiveret, proberes primærnøgle- og unikke-indexkonflikter først, derefter allokeres AutoID; en mislykket skrivning ruller den seneste allokering tilbage. En anden gang samme konfliktmål rammes inden for den samme kommando returneres `21000`; `DO UPDATE`, `DO SELECT` og `MERGE` medbringer hver sin oprindelige PostgreSQL-fejlmeddelelse.

## Tier-2-funktioner

`SessionHandle` behandler en række udvidede sætninger før planneren:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` og parametrelos `SELECT func()` kompileres og udføres af `anydb_plpgsql`. Den nuværende vært udfører kun kontrolflow, tildelinger, `RAISE` og udtryk; indlejret SQL i funktioner giver `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` registrerer deskriptorer i `anydb_trigger`; `INSERT`/`UPDATE`/`DELETE` udløser hver én sætningsniveau-`BEFORE`/`AFTER`-trigger per hændelse før og efter; simple forespørgsler og udvidet forespørgselsprotokol følger samme triggersti; trigger på radniveau og med transitionstabeller kræver stadig udvikkerens radpipeline.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` opretter `anydb_partition`-kataloget; `partition_for(table, key)` returnerer den ramte fysiske partition.
- `to_tsvector(...) @@ to_tsquery(...)` evalueres direkte af `anydb_fts`; parametre opdeles på top-niveau-kommaer, kommaer inde i strenge splittes ikke; `LISTEN`/`UNLISTEN`/`NOTIFY` distribueres via en sessionslyttetabel i motoren, `take_notification_li()` henter leverede meddelelser. `NOTIFY` leveres kun ved transaktionscommit; rollback eller fejl i en sætning kasserer de midlertidigt gemte elementer. `rls_visible(table, cmd, ...)` afgør rækkevisibilitet ved hjælp af `RlsPolicy`/`RlsPlan`.

## Topologi og nedlukning

`new()` vælger kerne via `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; når `pin_cpu_li` er ikke-tom, bruges `Placement::PinList`. Hvis en begrænset container afviser CPU-binding, bevares den valgte kerne, og der registreres én eksplicit advarsel.

`run_topology()` bruger `hio::run_each` til at starte de faktiske `N + 1` pindede tråde: hver tråd kalger internt `pin_verify`; Infra-kernen indsamler `CoreState` fra hver arbejdskerne, overdrager de modtagepunkter, som `ChangeWatcher` har udskilt, til den tilhørende arbejdskerne, komprimerer faktureringssegmenter og fremrykker GC-sikkerhedspunkter i det faktiske cluster. Hver arbejdskerne opretter sin egen motor og kører den arbejdscyklus, som kalderen angiver.

Infra-kernen har eksklusivt ansvar for den ordnede katalog-CDC-pipeline, GC-koordinering og faktureringskomprimering; arbejdskernerne deler ingen skrivbar forretningsstatus. `CdcPipeline` projicerer committede ændringer som kompakte `InvalidationKey`-værdier; `ChangeWatcher` leverer dem i commit-rækkefølge til hver arbejdskernes katalog-, tenant-, AutoID- og partitionsugyldighedshåndterere; når en arbejdskernes ringbuffer er fuld, slås ændringerne sammen til én omfatte nygyldiggørelse og leveres efter genopretning, uden lydløs pakketab. Den indlejrede enkelttrådsopsætning og `run_topology` bruger den samme sæt `ChangeWatcher`-endepunkter.

Singleton-slots er et procesniveaus atomært flag: en anden instans i samme proces returnerer `Error::DuplicateInstance`; flagget frigives, når den første instans destrueres. `shutdown()` stopper modtagelse af arbejde og frigiver flagget; der efterlates ingen håndtag.
