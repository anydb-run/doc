# anydb

`anydb` er ein crate med ein innebygd motor for anydb: Han set saman «éin Infra/CDC/GC-kjerne + N SQL-arbeidskjerner» innanfor prosessen, kallar katalogen, utøvaren og TiKV-klienten direkte, og hoppar over kodering og dekoding av PostgreSQL Wire.

Han løyser to typar problem:

- Applikasjonar eller testar treng å køyre ein reell fleirleigetakarsql-motor i same prosess utan å leggje til nettverks- og protokolloverhead;
- Vaktprosessen `anydbd` treng ein gjenbrukbar runtime-grunnmur: kjerneval, binding, spreiing av feil mellom kjerner, samla fakturering og elegant nedstenging er alt samla her.

## Kom i gang raskt

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Legg til éin Infra-kjerne til, totalt 3 kjerner
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` har berre éin instansplass i den noverande tråden. Fleire opprettingar gir `Error::DuplicateInstance`, men ein kan opprette instansen på nytt etter at den første er destruert.

## Kernetypar

- `AnyDbInstance`: Har éin Infra-kjerne og `worker_core_cnt` arbeidskjerner; står for kjerneval, ordna spreiing av CDC-feil, fakturering og kontrollkøar.
- `SessionHandle`: ein `!Send`-innebygd SQL-handtak, bunden til den noverande reaktoren. Setningar blir utøvde via `anydb_parser -> anydb_plan -> anydb_exec`, virtuelle tabellar blir syntetiserte av `anydb_sysview`, `EXPLAIN` blir rendra av `anydb_gen`; støtter JOIN over fleire tabellar, `WHERE`, aggregering, vindusfunksjonar, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplisitte transaksjonar og utvidingsprotokollparametrar.
- `PgTenantAuth`: innloggingsanalyse og sambandstilgang basert på `TenantPlane`, ruting i rekkjefølgd TLS SNI, `tenant`-parameter, `user@tenant`, standardleigetakar, og gjennomføring av sambandstak i leigetakar/database/rolle-nivå via `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementerer `SqlSessionSpi`, gjev moglegheit for `pg/server` til å drive direkte på eit PG Wire-samband.
- `EmbedReplBackend`: implementerer `ReplBackend` i `pg/repl`; slot og snapshot-vassstand utfører atomisk compare-and-put via optimistiske Percolator-transaksjonar, endringsstraumen kjem frå CDC i same keyspace.
- `UsageFlushMsg`: `Copy`-bataljeslise, send via `hio::chan` frå arbeidskjernen til Infra-kjernen.

## Egenskapsportar

`pg`-egenskapen aktiverer den fullstendige SQL-utføringskjeda, Tier-2, fulltekstsøking og partisjonering, og hentar med seg avhengnader som `sql/*`, `anydb_fts` og `anydb_partition`; `mariadb`, `oracle` og `valkey` registrerer førebels berre sine respektive `EngineModuleSpi`-deskriptorar og tek ikkje med SQL-stakken.

Når ein berre treng ikkje-PostgreSQL-motorar kan ein bruke `--no-default-features --features valkey` (eller `mariadb`, `oracle`): innebygdslaget opnar berre konfigurasjon, modulskiljeringar, køyringstidsmålingar og bataljeslisar, SQL-typer som `AnyDbInstance`, `EmbedSqlSession` medlèt ikkje i kompileringa.

## Konfigurasjon

`AnyDbConfig` dekkjer keyspace, kjerneval, work_mem, finjustering av TiKV 9, gRPC-komprimering, AutoID-mellomlagring, TLS, faktureringsflush og kaldlagerplasshaldar. Når `pd_endpoint_li` er tom, blir det brukt ein deterministisk mock-kluster i prosessen; når han ikkje er tom, blir PD kopla til, keyspace blir analysert eller oppretta, store blir oppdaga, og ein ekte TiKV-klient blir oppretta.

`tls_mode_explicit` registrerer om modusen er oppgjeven eksplisitt av operatøren: Berre den utleidde modusen blir oppgradert til `allow` når sertifikata er komplette; eksplisitt `disabled` blir ståande uendra. `auto_create_keyspace` styrer om keyspace skal opprettast når han manglar.

Viktige avgrensingar:

- `default_tenant_timeout` er berre ein mal for opprettingsperioden til `CREATE TENANT`; standardverdien `0` tyder at det ikkje finst nokon avgrensing. I køyringstida finst det ingen global, fast øvre grense for timeout.
- Sessionstimeouten tek den minste ikkje-null-verdien blant dei fire nivåa leigetakar, database, rolle og sesjon. Verken `SET ... = 0` eller svært store verdiar kan bryte gjennom den ikkje-null-øvre grensa på eit høgare nivå.
- `autoid` har standardverdiar `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` og `max_step_i32 = 4096`.
- `cold_store` har standardverdien `None`.

## Semantikk for setningseksekvering

- Ei `SimpleQuery` kan innehalde fleire setningar: `execute_simple` køyrer dei éin etter éin etter setningsgrensene som parseren har fastsett, returnerer utdataa for kvar setning og stansar der den første setninga mislykkast. Ei feil i ein eksplisitt transaksjon rullar tilbake den gjeldande transaksjonen og fører til `Failed`-tilstand. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` held orden på djupna til sparringane innanfor den gjeldande transaksjonen; utanfor ein transaksjon returnerer dei `25P01`. `BEGIN ISOLATION LEVEL ...` opnar ein transaksjon med det oppgjevne isolasjonsnivået; skriveavvik i serialiserte transaksjonar blir avviste ved innsending gjennom predikatsjekk og returnerer `40001`.
- Ein hengande Portal blir ved første `Execute` materialisert med alle radene og lagra i hurtigminnet; seinare `Execute`-kall deler berre ut radene etter forskyving og spelar ikkje DML på nytt. Timeout blir kontrollert før binding.
- CTE-ar som endrar data, køyrer først `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialiserer deretter dei returnerte radene som eit `VALUES`-forhold før hovudsetninga blir køyrd. Endrings-CTE-ar utan `RETURNING` er ikkje støtta. I ein implisitt transaksjon blir heile setninga send inn i same transaksjon.
- SQL-utvisarar blir materialiserte innanfor ein transaksjon med `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` støttar `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` og `BACKWARD`. `CLOSE` stengjer éin eller alle utvisarar. Ikkje-eigde utvisarar blir stengde ved commit eller rollback. `WITH HOLD` returnerer `0A000`.
- Uttrykkstid som `now()` og `current_timestamp` er konsistente mellom alle rader og uttrykk i same setning.
- DML utan `RETURNING` genererer framleis `INSERT 0 N`, `UPDATE N` og `DELETE N` basert på talet på faktisk påverka rader.
- `ON CONFLICT DO UPDATE` tek utgangspunkt i konflikt rada og overskriv berre kolonnane i `SET`. Både `EXCLUDED` og kolonnar i måltabellen kan inngå i uttrykk. Når `anydb.on_conflict_defer_autoid` er aktivert, blir konflikter med primærnøkklar og unike indeksar først undersøkte og deretter blir AutoID tildelt. Dersom skrivinga mislykkast, blir den siste tildelinga angreid. Dersom same konfliktmål blir treft ein andre gong i same kommando, returnerer det `21000`. `DO UPDATE`, `DO SELECT` og `MERGE` fører kvar for seg med PostgreSQL-meldingar frå originalen.

## Tier-2-kapasitetar

`SessionHandle` handsamar ei gruppe utvida setningar før planleggjaren:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` og `SELECT func()` utan parametrar blir kompilerte og køyrde av `anydb_plpgsql`. Den noverande verten køyrer berre kontrollflyt, tildelingar, `RAISE` og uttrykk. Innbygd SQL i funksjonskroppen returnerer `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registrerer skildrarar for `anydb_trigger`. Før og etter `INSERT`/`UPDATE`/`DELETE` blir det utløyst ein setningsnivå-`BEFORE`/`AFTER`-utløysar for kvar hending. Enkle og utvida spørringsprotokollar følgjer same utløysingsveg. Utløysarar på radenivå og med overgangstabellar krev framleis radpipelining i køyremotoren.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` opprettar katalogen `anydb_partition`. `partition_for(table, key)` returnerer den fysiske partisjonen som treff.
- `to_tsvector(...) @@ to_tsquery(...)` blir evaluert direkte av `anydb_fts`. Parametrane blir delte ved komma på toppnivå. Komma inne i strengar blir ikkje skilde. `LISTEN`/`UNLISTEN`/`NOTIFY` blir distribuerte gjennom samtalelyttartabellen i motoren. `take_notification_li()` hentar og leverer dei. `NOTIFY` blir berre levert ved transaksjoncommit. Rollback eller setjingsfeil kastar mellombelse element. `rls_visible(table, cmd, ...)` avgjer radvisibilitet med `RlsPolicy`/`RlsPlan`.

## Topologi og nedstenging

`new()` vel ein kjerne med `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Dersom `pin_cpu_li` ikkje er tom, blir `Placement::PinList` brukt. Dersom ein avgrensa container nektar CPU-tilknyting, blir den valde kjernen halden fast, og det blir logga éin uttrykkeleg åtvaring.

`run_topology()` bruker `hio::run_each` til å starte dei faktiske `N + 1` tilknytte trådane. Kvar tråd kallar `pin_verify` internt. Infra-kjerna samlar inn `CoreState` frå alle arbeidskjernene, overfører mottakspunkta som `ChangeWatcher` har delt ut til dei tilhøyrande arbeidskjernene, fastset faktureringsdelane og driv fram GC-sikkerheitspunkt i den faktiske klyngja. Kvar arbeidskjerne opprettar sin eigen motor og køyrer arbeidsloopen som kallaren har levert.

Infra-kjerna har eksklusivt ansvar for den ordna CDC-pipelina for katalogen, GC-koordinering og faktureringsfastsetjing. Arbeidskjernene deler ikkje skrivbar forretningsstatus. `CdcPipeline` projiserer committa endringar som kompakte `InvalidationKey`. `ChangeWatcher` leverer dei i commit-rekkjefølgje til katalog-, teneste-, AutoID- og partisjonsugyldiggjeringshandterarane i kvar arbeidskjerne. Når den ringforma køen til ei arbeidskjerne blir full, blir endringane samla til éi full ugyldiggjering og leverte på nytt etter gjenoppretting, utan at pakkar kastast i det stille. Den innebygde einsprosestrådsmonteringa og `run_topology` bruker dei same `ChangeWatcher`-mottakspunkta.

Eit singleton-spor er eit atomisk merke på prosessnivå: ei andre instans i same prosess returnerer `Error::DuplicateInstance`, og merket blir frigjeve når den første instansen blir destruert. `shutdown()` stansar mottakinga av arbeid og frigjer merket utan å etterlate handtak.
