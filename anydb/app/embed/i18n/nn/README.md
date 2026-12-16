# anydb

`anydb` er den innebygde motorpakken for anydb: den set saman «éin Infra/CDC/GC-kjerne + N SQL-arbeidskjerner» i prosessen, kallar katalogen, utføraren og TiKV-klienten direkte, og går forbi PostgreSQL Wire-koding/avkoding.

Den tek for seg to kategoriar problem:

- Applikasjonar eller testar treng å køyre ein ekte SQL-motor for fleire organisasjonar i same prosess utan å pådra seg nettverks- eller protokolloverhead;
- `anydbd`-demonen treng eit gjenbrukbart køyremiljø: val av kjerner, binding, kringkasting av ugyldigering mellom kjerner, samla fakturering og skånsam nedstenging er alle sentraliserte her.

## Rask start

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // legg til 1 Infra-kjerne, 3 kjerner totalt
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` har éin instansplass per tråd. Dubbel oppretting returnerer `Error::DuplicateInstance`; instansen kan opprettast på nytt etter at den første er fjerna.

## Kjernetypar

- `AnyDbInstance`: eigar av Infra-kjerna og `worker_core_cnt` arbeidskjerner; har ansvar for val av kjerner, kringkasting av CDC-ugyldigering i rett rekkjefølgje, fakturering og kontrollkøar.
- `SessionHandle`: ein `!Send`-innebygd SQL-handsamar knytt til den noverande reaktoren. Setningar blir utførte via `anydb_parser -> anydb_plan -> anydb_exec`; virtuelle tabellar blir syntetiserte av `anydb_sysview`, og `EXPLAIN` blir rendra av `anydb_gen`. Støttar JOIN mellom fleire tabellar, `WHERE`, aggregering, vindusfunksjonar, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplisitte transaksjonar og utvida protokollparametrar.
- `PgOrgAuth`: innloggingsoppløysing og tilkoplingsgodkjenning basert på `OrgPlane`, med ruting i rekkjefølgja TLS SNI, `org`-parameter, `user@org` og standardorg, og med handheving av tilkoplingsgrensene på org-, database- og rollenivå via `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementerer `SqlSessionSpi`, slik at `pg/server` kan styre han direkte over PG Wire-tilkoplingar.
- `EmbedReplBackend`: implementerer `ReplBackend` frå `pg/repl`; slotar og vassmerke for øyeblikksbilete bruker optimistiske Percolator-transaksjonar til atomisk compare-and-put, og endringsstraumen blir henta frå CDC i same nøkkelrommet.
- `UsageFlushMsg`: ein `Copy`-faktureringsdel sendt frå arbeidskjernar til Infra-kjernen via `hio::chan`.

## Funksjonsgjerder

Funksjonen `pg` oppnar heile SQL-utføringskjeda, Tier-2, fulltekstsøk og partisjonering, og trekkjer inn avhengingar som `sql/*`, `anydb_fts` og `anydb_partition`; `mariadb`, `oracle` og `valkey` registrerer for tida berre dei respektive `EngineModuleSpi`-beskrivningane utan å trekke inn SQL-støkkjen.

Når ein berre treng ein motor som ikkje er PostgreSQL, bruk `--no-default-features --features valkey` (eller `mariadb`, `oracle`): det innebygde laget opnar då berre konfigurasjon, moduledeskriptorar, køyringsindikatorar og fakturasjonssnuttar, medan SQL-typar som `AnyDbInstance` og `EmbedSqlSession` er utelatne frå kompileringa.

## Konfigurasjon

`AnyDbConfig` dekkjer nøkkelrom, kjerneutvelging, work_mem, TiKV 9-tuning, gRPC-komprimering, AutoID-mellomlagring, TLS, fakturasjonssluss og kalde-lag-plasshaldarar. Når `pd_endpoint_li` er tom, blir ein prosessinternt deterministisk mock-klynge brukt; når ikkje tom, koplar han til PD, løyser eller opprettar nøkkelrommet, oppdagar lager og opprettar ein san TiKV-klient.

`tls_mode_explicit` registrerer om modusen vart spesifisert eksplisitt av operatøren: berre ein utleidd modus oppgraderast til `allow` når sertifikkatar er tilgjengelege, medan ein eksplisitt `disabled` er uløys. `auto_create_keyspace` styrer om nøkkelrommet skal opprettast når det manglar.

Viktige avgrensingar:

- `default_org_timeout` er berre eit opprettingsmal for `CREATE ORG`; standardverdien `0` betyr ingen grense. Det finst ingen global hard grenseverdi for tidsforhaling ved køyring.
- Sesjonstidsforhalinga bestemst ved å ta den ikkje-null minimumsverdien på org-, database-, rolle- og sesjonsnivå; `SET ... = 0` eller ein for stor verdi kan ikkje overstige ein ikkje-null øvring grense.
- Standardverdiar for `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` er standardsett til `None`.

## Semantikk ved utføring av setningar

- Ein `SimpleQuery` kan innehalde fleire setningar: `execute_simple` køyrer dei éin etter éin ved grensene parseren oppgjev, returnerer utdataa frå kvar setning og stansar ved den første feilen. Ein feil innanfor ein eksplisitt transaksjon ruller tilbake den gjeldande transaksjonen og går inn i tilstanden `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` handterer sparpunktdjupna innanfor den gjeldande transaksjonen; bruk utanfor ein transaksjon returnerer `25P01`. `BEGIN ISOLATION LEVEL ...` startar ein transaksjon på det omsytte isolasjonsnivået; write-skew i serialiserbare transaksjonar blir avvist ved commit gjennom predikatvalidering og returnerer `40001`.
- Ein ventande Portal materialiserer og cachar alle radene ved den første `Execute`; seinare `Execute`-kall skjær berre ut etter offset og spelar ikkje DML om. Tidsavbrot blir kontrollerte før binding.
- Dataendrande CTE-ar køyrer først `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialiserer dei returnerte radene i ein `VALUES`-relasjon og køyrer deretter hovudsetninga; endrande CTE-ar utan `RETURNING` er ikkje støtta. Under implisitte transaksjonar commitar heile setninga innanfor den same transaksjonen.
- SQL-kursorar blir materialiserte innanfor ein transaksjon via `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` støttar `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` og `BACKWARD`. `CLOSE` lukkar éin kursor eller alle kursorar. Kursorar som ikkje er haldne, blir lukka ved commit eller rollback. `WITH HOLD` returnerer `0A000`.
- Tidsstemplar for setningar, som `now()` og `current_timestamp`, er konsistente på tvers av alle rader og uttrykk innanfor den same setninga.
- DML utan `RETURNING` genererer likevel `INSERT 0 N`, `UPDATE N` og `DELETE N` basert på det faktiske talet på påverka rader.
- `ON CONFLICT DO UPDATE` overskriv berre `SET`-kolonnane frå den konfliktande rada. Både `EXCLUDED`-kolonnar og kolonnar i måltabellen kan inngå i uttrykk. Når `anydb.on_conflict_defer_autoid` er aktivert, blir primærnøkkel- og unikindeks-konfliktar oppdaga før AutoID blir tildelt. Ein skrivefeil ruller tilbake den siste AutoID-tildelinga. Ein andre treff på det same konfliktmålet innanfor den same kommandoen returnerer `21000`. `DO UPDATE`, `DO SELECT` og `MERGE` har kvar sin PostgreSQL-eige feilmelding.

## Tier-2-funksjonar

`SessionHandle` handsamar ei samling utvidingssetningar før planleggjaren:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` og parameterfrie `SELECT func()` blir kompilerte og køyrde av `anydb_plpgsql`. Den noverande verten køyrer berre kontrollflyt, tildelingar, `RAISE` og uttrykk. SQL bygd inn i ein funksjonskropp returnerer `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registrerer deskriptorar for `anydb_trigger`. Før og etter `INSERT`/`UPDATE`/`DELETE` blir setningsnivåutløysarar for `BEFORE`/`AFTER` utløyste éin gong per hending. Enkle og utvida spørringsprotokollar deler same utløysarveg. Radnivåutløysarar og overgangstabellutløysarar krev framleis radrøyrleidninga til køyraren.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` opprettar ein `anydb_partition`-katalog. `partition_for(table, key)` returnerer den samsvarande fysiske partisjonen.
- `to_tsvector(...) @@ to_tsquery(...)` blir evaluert direkte av `anydb_fts`. Parametrar blir delte ved komma på øvste nivå. Komma inne i strengar blir ikkje delte. `LISTEN`/`UNLISTEN`/`NOTIFY` blir sende gjennom lyttetafla til økta i motoren. `take_notification_li()` hentar og leverer varsel. `NOTIFY` blir berre levert ved commit av transaksjonen. Vente element blir kasta ved rollback eller setningsfeil. `rls_visible(table, cmd, ...)` avgjer radvisibilitet ved hjelp av `RlsPolicy`/`RlsPlan`.

## Topologi og nedstenging

`new()` vel ein kjerne via `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Når `pin_cpu_li` ikkje er tom, blir `Placement::PinList` brukt. Dersom CPU-tilknyting blir avvist i ein avgrensa container, blir den valde kjernen beholden, og eitt eksplisitt åtvaringsvarsel blir logga.

`run_topology()` bruker `hio::run_each` til å starte dei faktiske `N + 1` binde trådane. Kvar tråd kallar internt `pin_verify`. Infra-kjerna samlar inn `CoreState` frå alle arbeidskjernene, handsar mottaksavslutningane som er delte frå `ChangeWatcher` til dei samsvarande arbeidskjernene, ferdigstiller faktureringsdelane og flyttar fram GC-sikkerheitspunkta på den faktiske klyngja. Kvar arbeidskjerne byggjer sin eigen motor og køyrer arbeidsløkken som er levert av tilkallaren.

Infra-kjernen eigar utelukkande CDC-rørleddinga for den ordinerte katalogen, GC-koordineringa og ferdigstillinga av faktureringa. Arbeidskjernar deler ikkje skrivbar forretningsstatus. `CdcPipeline` projiserer kommiterte endringar til kompakte `InvalidationKey`-postar. `ChangeWatcher` leverer dei i commit-rekkjefølgje til kataloghandteraren, org-handteraren, AutoID-handteraren og partition-handteraren for kvar arbeidskjerne. Når ringkøa til ein arbeidskjerne er full, blir oppdateringane slått saman til éi fullstendig ugyldiggjering og levert etter gjenoppretting, utan stille tap. Den innebygde eintråda samlinga og `run_topology` deler dei same `ChangeWatcher`-endepunkta.

Singleton-plassen er eit atomisk flagg på prosessnivå. Ei andre instans i same prosess returnerer `Error::DuplicateInstance`. Flagget blir frigjeve etter at den første instansen er kasta. `shutdown()` sluttar å ta imot arbeid og frigjev flagget. Det blir ikkje danna noka resterande handtak.
