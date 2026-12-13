# anydb_pg_repl

To-sided logisk replikering mellom standard PostgreSQL 19 og TiKV.

I utgående retning konverteres TiKV CDC til `pgoutput` v1–v4. Uendrede PostgreSQL 19-replikaer kan direkte utføre `CREATE SUBSCRIPTION` mot `anydb`.

I inngående retning konsumeres standardhovedbasen, uendrede TOAST-kolonner bevares, og hver innskriving merkes for å hindre at utgående CDC sender innskrivingene tilbake til hovedbasen.

## Utgående

`LsnTsoCodec` avbilder et TiKV-innsendingstidsstempel til tre PostgreSQL-posisjoner:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Denne avbildningen etablerer en totalordning over TSOs 59 laveste biter. Ved oppstart brukes `assert_commit_ts` til å avvise tidsstempler som ligger utenfor vinduet.

`PrimaryKeepalive.wal_end` overskrider ikke `(min_unflushed_commit_ts - 1) << 1`, og hjerteslag bekrefter ikke transaksjoner som ennå ikke er levert til replikaen.

`ReplHandlerSpi` håndterer `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` og `START_REPLICATION ... LOGICAL`. `systemid` settes til `hash64(pd_cluster_id, keyspace_id)` og avdekker ikke PD-identifikatoren.

Alternativene `streaming`, `two_phase` og `messages` i `START_REPLICATION` føres uendret videre til `StreamSetup` og publiseringsstrømmen. `streaming` krever at `proto_version` er minst 2, mens `two_phase` krever minst 3 og at `two_phase` var aktivert ved opprettelse av sporet; ellers returneres en protokollfeil.

Sporets status skrives til `SYS_REPL_SLOT`, og leieperiodens epoch øker monotonisk. Henting, bekreftelse og frigjøring utføres alle som compare-and-put-innskrivninger på allerede leste poster. To arbeidere kan umulig vinne samme epoch samtidig; den eldre arbeideren får `LeaseFenced` og overskriver ikke den bekreftede posisjonen. Hver `StandbyStatusUpdate` kaller PDs `SetGCBarrier` med `confirmed_commit_ts - 1` for å installere en GC-barriere, identifisert som `anydb_ks{id}_slot_{id}` med keyspace-prefix.

`SYS_REPL_SNAPSHOT` lagrer på klusternivå poster for `SNAPSHOT 'export' | 'use' | 'nothing'`. En `tablesync`-arbeider på hvilken som helst kjerne kan lese samme `snapshot_ts`. Ved eksport av øyeblikksbildet registreres dessuten en sikkerhetspunkt-tjeneste i PD for å hindre at data slettes av GC før den innledende `COPY`-en er fullført.

## Rammer

`ResolvedHeap` slår sammen datastrømmen med hendelser i `SYS_META_OBJ` / `SYS_DDL_JOB` til én sekvens basert på `(commit_ts, start_ts)`.

- I mønster A sender `TRUNCATE` et `Truncate ('T')` ved sitt eget innsendingstidsstempel, med bitflaggene for setningens `CASCADE`- og `RESTART IDENTITY`-alternativer. Den registrerer det utrangerte gamle omfanget og blokkerer forsinket sletting av nøkler med `old_scope_id`.
- Utvidede typer (`i8..u128`, `vector`) sender `Type ('Y')` før den første `Relation ('R')` som refererer til dem.
- `Relation` setter bare hovednøkkelflagget `0x01`; `NOT NULL` og standardverdier leveres av replikaens katalog.
- En `OldValue` som mangler ved kald start, hentes ved et bakoversøk på `commit_ts - 1`; dersom den fortsatt mangler, returneres en feil. Oppdateringer behandles aldri som innsettinger.
- Avbruddsposter i v4 inneholder 24 byte med `abort_lsn` / `abort_time`.
- Transaksjoner produseres rad for rad, og sendekøen tømmes mellom hver rad. Én strøm kan buffre opptil 64 MiB (`ReplConfig::max_buffer_len`).

## Inngående

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` godtar `disable`, `allow`, `prefer`, `require`, `verify-ca` og `verify-full`.

`PgReplSubscriber` utfører i rekkefølge `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, den innledende `COPY`-en og `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` angir den siste posisjonen som er skrevet til disk, og kallen kan lagre den permanent og sende den til `resume_from` etter gjenopptakelse.

`InboundState` anvender mottatte meldinger på `InboundSink`. `Origin` registrerer den nyeste posisjonen til oppstrømskilden og konsumerer den, mens `Message` konsumeres uten å endre tilstanden. `BeginPrepare` innleder en transaksjon i to faser, og `Prepare` overleveres deretter til `InboundSink::prepare`. Ved en `'u'`-kolonne leses først den aktuelle TiKV-posten, og deretter skrives originalverdien tilbake; `NULL` skrives aldri.

Når lagringshaken samtidig mottar `session_replication_role = replica`, merker motoren hver transaksjon med `REPL_INBOUND_SOURCE = 1`. Sammen med den utgående `filter_loop` danner dette en tosidig ringfri løsning.

## Backend-grense

`ReplBackend` er den eneste lagringskontrakten. Implementeringslaget realiserer den med keyspace-klienter, katalogcaching og PD-klienter; `pg/repl` ligger under `pg/server` og avhenger bare av `pg/spi`.

`PgReplService` implementerer `ReplHandlerSpi`, mens forbindelsen fortsatt holdes av serveren. Serveren miksler og dirigerer SQL og replikeringsinstruksjoner i samsvar med kravene til PostgreSQL 19s `tablesync`.

## Begrensninger

- Avviser fysiske kopieringsinstruksjoner (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE`-operasjoner på tabeller med `REPLICA IDENTITY NOTHING` blir avvist: `pgoutput` kan ikke levere nøkkeltupler.
- `prefer` prøver først TLS og går tilbake til klartekst kun når serveren avslår oppgraderingen; `allow` prøver først klartekst og bytter til TLS ved avvisning. Godkjenningsfeil medfører ikke nytt forsøk.
- Motoren og backenden er frikoblet; end-to-end-tester av TiKV-adapteren mot en PostgreSQL 19-container tilhører distribusjons- og integrasjonslaget.
