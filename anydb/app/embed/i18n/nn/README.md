# anydb

`anydb` er den innebygde motor-crate i anydb: Han set saman «éin Infra/CDC/GC-kjerne + N SQL-arbeidskjerner» innanfor prosessen, kallar direkte på katalogen, utføraren og TiKV-klienten, og går rundt kodinga og dekodinga for PostgreSQL Wire.

Den tek for seg to kategoriar problem:

- Programmet eller testen må køyre ein reell fleirbrukar-SQL-motor i same prosess utan nettverks- eller protokollkostnad.
- `anydbd`-vakten treng ein gjenbrukbar runtime-grunnmur: kjerneval, binding, feilspreiing mellom kjerner, samla fakturering og elegant nedstenging er samla her.

## Snarstart

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Legg til éin Infra-kjerne, totalt 3 kjerner
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance`: Éin instansplass per tråd. Gjenteken oppretting gjev `Error::DuplicateInstance`; instansen kan først opprettast på nytt etter at den føraste er frigjord.

## Kjernetypar

- `AnyDbInstance`: Har éin Infra-kjerne og `worker_core_cnt` arbeidskjerner; står for kjerneval, ordna CDC-feilspreiing, fakturering og kontrollkøar.
- `SessionHandle`: `!Send`-innebygd SQL-handtak knytt til den gjeldande Reactoren. Setningar blir utfyrde via `anydb_parser -> anydb_plan -> anydb_exec`; virtuelle tabellar blir syntetiserte av `anydb_sysview`, og `EXPLAIN` blir rendra av `anydb_gen`. Støttar fleirtabel-JOIN, `WHERE`, aggregering, vindusfunksjonar, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplisitte transaksjonar og utvidingsprotokollparametrar.
- `PgOrgAuth`: Innloggingstolking og tilgangskontroll basert på `OrgPlane`. Rutting skjer i rekkjefølgja TLS SNI, `org`-parameter, `user@org` og standardbrukar, og tilgangsgrenser blir handheva på nivå for brukar/database/rolle via `SYS_CONN_LEASE`.
- `EmbedSqlSession`: Implementerer `SqlSessionSpi`, slik at `pg/server` kan kjørast direkte via PG Wire.
- `EmbedReplBackend`: Implementerer `ReplBackend` i `pg/repl`; spor og snapshot-vassmerke nyttar optimistiske Percolator-transaksjonar for atomar samanlikning og utveksling (CAS), og endringsstraumen kjem frå CDC i same nøkkelrom.
- `UsageFlushMsg`: Ein `Copy`-faktureringsbit som arbeidskjernene sender til Infra-kjerna via `hio::chan`.

## Funksjonsbrytarar

`pg`-funksjonen aktiverer den fullstendige SQL-utføringskjeda, Tier-2, fulltekstsøking og partisjonering, og innfører avhengnader som `sql/*`, `anydb_fts` og `anydb_partition`; medan `mariadb`, `oracle` og `valkey` for tida berre registrerer sine eigne `EngineModuleSpi`-deskriptorar utan å innføre SQL-stakken.

Når du berre treng ein ikkje-PostgreSQL-motor, bruk `--no-default-features --features valkey` (eller `mariadb` eller `oracle`): Då eksponerer det innebygde laget berre konfigurasjon, moduldeskriptorar, runtime-indikatorar og faktureringsbitar, medan SQL-typar som `AnyDbInstance` og `EmbedSqlSession` ikkje blir kompilerte inn.

## Konfigurasjon

`AnyDbConfig` omfattar nøkkelrom, kjerneval, arbeidsminne, TiKV 9-finjustering, gRPC-komprimering, AutoID-mellomlager, TLS, faktureringsoppdatering og ein kaldlagrings-placeholder. Når `pd_endpoint_li` er tom, blir det brukt ein deterministisk simulert kluster i prosessen; når han ikkje er tom, koplar han til PD, tolkar eller oppretter nøkkelrommet, finnar lagringsnoder og etablerer ein reell TiKV-klient.

`tls_mode_explicit` blir brukt til å registrere om modusen er eksplisitt spesifisert av operatøren: når eit sertifikat er tilgjengeleg, blir berre den infererte modusen oppgradert til `allow`, medan eksplisitt angitt `disabled` blir uendra. `auto_create_keyspace` styrer om eit nøkkelrom vert oppretta automatisk når det manglar.

Nøkkelrestriksjonar:

- `default_org_timeout` vert berre brukt som mal ved oppretting med `CREATE ORG`; standardverdien `0` betyr ubegrensa. Det finst ingen global hard øvre tidstengjing på køyrings tid.
- Sesjonstidstenging blir bestemt av den minste nullfråverdien på organisasjons-, databas-, roll- og sesjonsnivå; `SET ... = 0` eller for store verdiar kan ikkje overstige nullfråverdene på overordna nivå.
- Standardverdiar for `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Standardverdien for `cold_store` er `None`.

## Semantikk ved utføring av setningar

- `SimpleQuery` kan innehalde fleire setningar: `execute_simple` køyrer desse setningane eitt og eitt etter granskararane parseren leverer, returnerer utskrifta for kvar setning og stannar ved den første feilen. Ein feil innanfor ein eksplisitt transaksjon rullar tilbake gjeldande transaksjon og set statusen til `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` vedlikeheld sparepunkt-djupne innanfor gjeldande transaksjon; bruk utanfor ein transaksjon returnerer `25P01`. `BEGIN ISOLATION LEVEL ...` startar transaksjonen med det etterspurt isolasjonsnivå; skriveavvik i serialiserbare transaksjonar vert avvist ved commit gjennom predikatvalidering, og `40001` vert returnert.
- Pendande Portal-objekt materialiserer og cached alle rader ved fyrste `Execute`; seinare `Execute`-kall plukkar berre ut resultatet etter offset utan å gjenta DML. Tidstenging blir kontrollera før binding.
- Datamodifiserande CTE-er køyrar fyrst `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialiserer dei returnerte radene som ein `VALUES`-relasjon og køyrer deretter hovudsetninga; modifiserande CTE-er utan `RETURNING` er ikkje støtta. Under ein implisitt transaksjon vert heile setninga commit-a i same transaksjon.
- SQL-utvisarar blir materialiserte innanfor ein transaksjon med `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` støttar `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` og `BACKWARD`. `CLOSE` stengjer éin utvisar eller alle utvisarar. Utvisarar som ikkje er i bruk, blir stengde ved commit eller rollback. `WITH HOLD` returnerer `0A000`.
- Tidsstemplar for setningar (som `now()` og `current_timestamp`) er konsistente mellom alle rekkjer og uttrykk innanfor den same setninga.
- DML utan `RETURNING` genererer likevel `INSERT 0 N`, `UPDATE N` og `DELETE N` basert på talet på rekkjer som faktisk blei påverka.
- `ON CONFLICT DO UPDATE` overskriv berre kolonnane i `SET`-delen med verdiane frå den konfliktarande rekkja. Både `EXCLUDED` og kolonnane i måltabellen kan inngå i uttrykk. Når `anydb.on_conflict_defer_autoid` er aktivert, blir konflikter med primærnøkkel og unike indeksar først kontrollerte, og deretter blir AutoID tildelt. Dersom skrivinga mislykkast, blir den siste AutoID-tildelinga rulla tilbake. Det andre treffet på det same konfliktmålet innanfor den same kommandoen returnerer `21000`. `DO UPDATE`, `DO SELECT` og `MERGE` har kvar sin opphavlege feilmelding frå PostgreSQL.

## Sekundære funksjonar

`SessionHandle` handsamar ei rekkje utvida setningar før planleggjaren:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` og `SELECT func()` utan parametrar blir kompilerte og køyrde av `anydb_plpgsql`. Den noverande verten køyrer berre kontrollflyt, tildelingar, `RAISE` og uttrykk. SQL som er bygd inn i funksjonskroppen, returnerer `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registrerer deskriptorar for `anydb_trigger`. Før og etter `INSERT`/`UPDATE`/`DELETE` blir triggerar på setningsnivå med `BEFORE`/`AFTER` utløyste éin gong for kvar hending. Protokollane for enkle og utvida spørringar deler same triggerbana. Triggerar på rekkjenivå og triggerar med overgangstabell krev framleis støtte for rekkjestrøyming i utføraren.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` opprettar ein `anydb_partition`-katalog. `partition_for(table, key)` returnerer den fysiske partisjonen som svarar til nøkkelen.
- `to_tsvector(...) @@ to_tsquery(...)` blir evaluert direkte av `anydb_fts`. Parametrane blir skilde med komma på toppnivå, medan komma inne i strengar ikkje blir skilde. `LISTEN`/`UNLISTEN`/`NOTIFY` blir distribuerte gjennom lyttartabellen for økter i motoren. `take_notification_li()` hentar og leverer varsel. `NOTIFY` blir berre levert når transaksjonen blir committa. Ubehandla element blir kasta ved rollback eller feil i setninga. `rls_visible(table, cmd, ...)` avgjer synlegheita til rekker ved hjelp av `RlsPolicy`/`RlsPlan`.

## Topologi og nedstenging

`new()` vel ein kjerne med `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Når `pin_cpu_li` ikkje er tom, blir `Placement::PinList` brukt. Dersom CPU-tilknyting blir avvist i ein avgrensa container, blir den valde kjernen halden fast, og det blir skrive ein tydeleg åtvaring til loggen.

`run_topology()` startar dei faktiske `N + 1` tilknytte trådane med `hio::run_each`. Kvar tråd kallar `pin_verify` internt. Infra-kjernen samlar inn `CoreState` frå alle arbeidskjernene, overfører mottakspunkta som er skilde ut frå `ChangeWatcher` til dei tilhøyrande arbeidskjernene, fullfører faktureringsdelinga og framdriftar GC-sikkerheitspunkta i den faktiske klyngja. Kvar arbeidskjerne byggjer sin eigen motor og køyrer arbeidsloopen som kallaren leverer.

Infra-kjernen har eksklusiv tilgang til den ordna katalogrøyrleidninga for CDC, GC-koordinering og fakturering. Arbeidskjernene deler ikkje skrivbar forretningsstatus. `CdcPipeline` projiserer committa endringar som kompakte `InvalidationKey`-postar. `ChangeWatcher` distribuerer postane i committa rekkjefølgje til katalog-, organisasjons-, AutoID- og partisjonsinvalidiseringsprosessar på kvar arbeidskjerne. Når den ringforma køen til ein arbeidskjerne blir full, blir oppdateringane slått saman til éin full invalidiseringsmelding og leverte etter gjenoppretting, utan at noko går tapt i det stille. Den innebygde einsprosessar-assemblyen deler same `ChangeWatcher`-punkt som `run_topology`.

Eit singleton-stikkontakt er eit atomært flagg på prosessnivå. Dersom ein andre instans blir oppretta i same prosess, blir `Error::DuplicateInstance` returnert. Når den første instansen blir frigjord, blir flagget òg fjerna. `shutdown()` stansar mottakinga av oppgåver og frigjer flagget utan å etterlate nokon handtak.
