# anydb

`anydb` er anydbs indlejrede motor-kredsløb: det sammensætter "én Infra/CDC/GC-kern + N SQL-arbejdskerner" i proces, kalder direkte på kataloget, eksekutoren og TiKV-klienten, og omgår PostgreSQL Wire-kodning/afkodning.

Det løser to kategorier af problemer:

- Applikationer eller tests skal kunne køre en ægte SQL-motor med flere organisationer i samme proces uden netværks- eller protokolloverhead;
- `anydbd`-dæmonen har brug for et genanvendeligt runtime-underlag: kernevalg, binding, broadcast af kryds-kerne-ugyldiggørelse, faktureringsaggregering og gradvis nedlukning er alt sammen centraliseret her.

## Hurtig start

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // tilføjer 1 Infra-kern, 3 kerner i alt
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` har én enkelt instansplads pr. tråd. Forsøg på at skabe en duplikeret instans returnerer `Error::DuplicateInstance`; instansen kan genskabes efter, at den første er fjernet.

## Kerntyper

- `AnyDbInstance`: ejer Infra-kernen og `worker_core_cnt` arbejdskerner; ansvarlig for kernevalg, ordnet CDC-broadcast af ugyldiggørelse, fakturering og kontrolkøer.
- `SessionHandle`: et `!Send`-indlejret SQL-håndtag bundet til den aktuelle reaktor. Sætninger eksekveres via `anydb_parser -> anydb_plan -> anydb_exec`; virtuelle tabeller syntetiseres af `anydb_sysview`, og `EXPLAIN` gengives af `anydb_gen`. Understøtter JOIN mellem flere tabeller, `WHERE`, aggregering, vinduesfunktioner, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplícite transaktioner og udvidede protokolparametre.
- `PgOrgAuth`: login-afklaring og forbindelsesadgang baseret på `OrgPlane`, routing i rækkefølgen TLS SNI, `org`-parameter, `user@org` og standardorganisation samt håndhævelse af forbindelsesgrænser på organisations-/database-/rolle-niveau via `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementerer `SqlSessionSpi`, så `pg/server` direkte kan styre den over PG Wire-forbindelser.
- `EmbedReplBackend`: implementerer `ReplBackend` fra `pg/repl`; slots og snapshot-watermarks bruger optimistiske Percolator-transaktioner til atomær compare-and-put, hvor ændringsstrømmen stammer fra CDC for det samme nøgleområde.
- `UsageFlushMsg`: et `Copy`-faktureringssegment, der sendes fra arbejdskerner til Infra-kernen via `hio::chan`.

## Funktionsgates

`pg`-funktionen aktiverer den fulde SQL-udførelseskæde, Tier-2, fuldtekstsøgning og partitioneringsmuligheder, samt trækker afhængigheder som `sql/*`, `anydb_fts` og `anydb_partition` ind; `mariadb`, `oracle` og `valkey` registrerer i øjeblikket kun deres respektive `EngineModuleSpi`-beskrivere uden at trække SQL-stakken ind.

Når der kun er behov for en ikke-PostgreSQL-motor, skal du bruge `--no-default-features --features valkey` (eller `mariadb`, `oracle`): Det indlejrede lag udsætter da kun konfiguration, modulbeskrivere, kørselsmålinger og faktureringssegmenter, mens SQL-typer som `AnyDbInstance` og `EmbedSqlSession` udelades fra kompileringen.

## Konfiguration

`AnyDbConfig` omfatter nøgleområde, kernevalg, work_mem, TiKV 9-optimering, gRPC-komprimering, AutoID-cache, TLS, faktureringsflush og pladsholdere til koldt lager. Når `pd_endpoint_li` er tom, bruges et deterministisk mock-cluster i processen; når den er ikke-tom, oprettes der forbindelse til PD, nøgleområdet løses eller oprettes, lagrene opdages, og der etableres en reel TiKV-klient.

`tls_mode_explicit` registrerer, om tilstanden blev angivet eksplicit af operatøren: Kun en udledt tilstand opgraderes til `allow`, når certifikater er tilgængelige, mens en eksplicit `disabled` forbliver uændret. `auto_create_keyspace` styrer, om nøgleområdet skal oprettes, hvis det mangler.

Vigtige begrænsninger:

- `default_org_timeout` er kun en skabelon ved oprettelse af `CREATE ORG`; standardværdien `0` betyder ingen begrænsning. Der findes ingen global hård øvre tidsgrænse under kørsel.
- Sessionens timeout bestemmes ved at tage det mindste ikke-nulbeløb blandt organisations-, database-, rolle- og sessionsniveauet; `SET ... = 0` eller en for stor værdi kan ikke overskrive en øvre grænse på et højere niveau.
- Standardværdier for `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` har standardværdien `None`.

## Semantik for udførelse af udsagn

- En `SimpleQuery` kan indeholde flere udsagn: `execute_simple` udfører dem ét ad gangen ved de grænser, parseren angiver, returnerer outputtet for hvert udsagn og stopper ved den første fejl. En fejl inden for en eksplicit transaktion ruller den aktuelle transaktion tilbage og overgår til `Failed`-tilstanden. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` vedligeholder savepoint-dybde inden for den aktuelle transaktion; brug af dem uden for en transaktion returnerer `25P01`. `BEGIN ISOLATION LEVEL ...` starter en transaktion på den anmodede isolationsniveau; write-skew i serialiserbare transaktioner afvises ved commit via predikatvalidering og returnerer `40001`.
- En afventende Portal materialiserer og cacher alle rækker ved den første `Execute`; efterfølgende `Execute`-opkald udsletter kun efter offset og genafspiller ikke DML. Timeouts kontrolleres før binding.
- Data-ændrende CTE'er udfører først `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialiserer de returnerede rækker til en `VALUES`-relation og udfører derefter hovedudsagnet; ændrende CTE'er uden `RETURNING` understøttes ikke. Under implícite transaktioner committes hele udsagnet inden for samme transaktion.
- SQL-cursorer materialiseres inden for en transaktion via `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` understøtter `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` og `BACKWARD`. `CLOSE` lukker en enkelt cursor eller alle cursorer. Ikke-holdte cursorer lukkes ved commit eller rollback. `WITH HOLD` returnerer `0A000`.
- Udsagnstidsstempler som `now()` og `current_timestamp` forbliver konsistente på tværs af alle rækker og udtryk inden for samme udsagn.
- DML uden `RETURNING` genererer stadig `INSERT 0 N`, `UPDATE N` og `DELETE N` baseret på det faktiske antal påvirkede rækker.
- `ON CONFLICT DO UPDATE` overskriver kun de `SET`-kolonner fra den konfliktende rækne. Både `EXCLUDED`- og måltabelkolonner kan deltage i udtryk. Når `anydb.on_conflict_defer_autoid` er aktiveret, registreres primærnøgle- og unikke indekskonflikter først, før AutoID tildeles. En skrivefejl ruller den sidste AutoID-tildeling tilbage. Et andet hit på samme konfliktmål inden for samme kommando returnerer `21000`. `DO UPDATE`, `DO SELECT` og `MERGE` har hver sin PostgreSQL-native fejlbesked.

## Tier-2-funktionaliteter

`SessionHandle` behandler et sæt udvidelsesudsagn før planlæggeren:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` og parameterløse `SELECT func()` kompileres og udføres af `anydb_plpgsql`. Værten udfører i øjeblikket kun kontrolstrøm, tildelinger, `RAISE` og udtryk. Indlejret SQL i en funktionsbrødkrop returnerer `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registrerer deskriptorer til `anydb_trigger`. Før og efter `INSERT`/`UPDATE`/`DELETE` udløses udregningstrins-`BEFORE`/`AFTER`-triggere én gang pr. hændelse. Enkelt- og udvidede queryprotokoller deler samme triggersti. Linjestrins- og overgangstable-triggere kræver stadig udførersens linjestrømspipeline.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` opretter en `anydb_partition`-katalogstruktur. `partition_for(table, key)` returnerer den tilhørende fysiske partition.
- `to_tsvector(...) @@ to_tsquery(...)` evalueres direkte af `anydb_fts`. Parametre opdeles på topniveau-kommaer. Kommaer inde i strenge opdeles ikke. `LISTEN`/`UNLISTEN`/`NOTIFY` udsendes via motorens sessionsovervågningsbord. `take_notification_li()` henter og leverer notifikationer. `NOTIFY` leveres kun ved transaktionsgennemføring. Afventende elementer kasseres ved rollback eller udfald. `rls_visible(table, cmd, ...)` bestemmer linjesynlighed ud fra `RlsPolicy`/`RlsPlan`.

## Topologi og nedlukning

`new()` vælger en kerne via `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Når `pin_cpu_li` ikke er tom, bruges `Placement::PinList`. Hvis CPU-binding afvises i en begrænset container, beholdes den valgte kerne, og en enkelt eksplicit advarsel udmeldes i loggen.

`run_topology()` bruger `hio::run_each` til at starte de faktiske `N + 1` tildelte tråde. Hver tråd kaller intern `pin_verify`. Infra-kernen indsamler `CoreState` fra alle worker-kerner, udlever modtageendepunkterne opsplittet fra `ChangeWatcher` til de tilsvarende worker-kerner, afslutter faktureringsstykkerne og fremrykker GC-sikre punkter på den faktiske cluster. Hver worker-kerne bygger sin egen motor og kører arbejdsløkken leveret af kalleren.

Infra-kernen ejer udelukkende den ordnede katalog-CDC-pipeline, GC-koordinering og afslutning af fakturering. Arbejderkerner deler ikke skrivbar forretningsstatus. `CdcPipeline` projicerer kommitterede ændringer til kompakte `InvalidationKey`-poster. `ChangeWatcher` leverer dem i kommitteringsrækkefølge til hver arbejderkernes katalog-, org-, AutoID- og partition-invalideringsbehandlere. Når en arbejderkernes ringkø er fuld, slås opdateringer sammen til én samlet invalidering og leveres efter genopretning, uden stille tab. Den indbyggede enkelttrådede samling og `run_topology` deler de samme `ChangeWatcher`-slutpunkter.

Singleton-pladsen er et atomisk flag på procesniveau. En anden instans i samme proces returnerer `Error::DuplicateInstance`. Flaget frigives, efter at den første instans er fjernet. `shutdown()` stopper med at acceptere arbejde og frigiver flaget. Der produceres ingen resterende håndtag.
