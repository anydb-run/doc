# anydb_pg_repl

Toveis logisk replikering mellom standard PostgreSQL 19 og TiKV.

Utgående retning konverterer TiKV CDC til `pgoutput` v1–v4; en uendret PostgreSQL 19-replika kan kjøre `CREATE SUBSCRIPTION` direkte mot `anydb`.

Inngående retning forbruker en standard primær, bevarer uendrede TOAST-kolonner og merker hver skriving for å forhindre at utgående CDC sender skrivingene tilbake til primæren.

## Utgående

`LsnTsoCodec` mapper et TiKV-committ-tidspunkt til tre PostgreSQL-posisjoner:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Mappingen danner en total orden over de 59 laveste bitene i TSO. Ved oppstart avviser `assert_commit_ts` tidspunkter utenfor vinduet.

`PrimaryKeepalive.wal_end` overstiger ikke `(min_unflushed_commit_ts - 1) << 1`; hjerteslag bekrefter aldri transaksjoner som ennå ikke er levert til replikaen.

`ReplHandlerSpi` håndterer `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` og `START_REPLICATION ... LOGICAL`. `systemid` settes til `hash64(pd_cluster_id, keyspace_id)` og avslører dermed ikke PD-identiteten.

Alternativene `streaming`, `two_phase` og `messages` i `START_REPLICATION` sendes ordrett videre til `StreamSetup` og publiseringsstrømmen. `streaming` krever `proto_version` ≥ 2; `two_phase` krever ≥ 3 og at `two_phase` var aktivert ved opprettelse av replikasjonsstedet, ellers returneres en protokollfeil.

Replikasjonstedets tilstand skrives til `SYS_REPL_SLOT`; leieperioden øker monotonisk. Ervervelse, bekreftelse og frigjøring utføres alle som sammenlignings-og-sett-skrivinger mot den tidligere leste raden, slik at to arbeidere aldri kan vinne samme periode samtidig; en foreldet arbeider mottar `LeaseFenced` og overskriver ikke en allerede bekreftet posisjon. Hver `StandbyStatusUpdate` kaller PDs `SetGCBarrier` med `confirmed_commit_ts - 1` for å installere en GC-barriere, identifisert med `anydb_ks{id}_slot_{id}` med keyspace-prefix.

`SYS_REPL_SNAPSHOT` lagrer klusternivåposter for `SNAPSHOT 'export' | 'use' | 'nothing'`, slik at `tablesync`-arbeideren på enhver kjerne kan lese samme `snapshot_ts`. Ved eksport av et øyeblikksbilde registreres også et PD-tjenestesikkerhetspunkt for å forhindre at den første `COPY`-operasjonen fjernes av GC før den er fullført.

## Ramme

`ResolvedHeap` slår sammen datastrømmer med `SYS_META_OBJ` / `SYS_DDL_JOB`-hendelser til én sekvens ordnet etter `(commit_ts, start_ts)`.

- Modus A sin `TRUNCATE` sender `Truncate ('T')` ved sitt eget commit-tidstempel, med utsagnet sine `CASCADE`- og `RESTART IDENTITY`-valgbitene, registrerer avskrevne gamle områder og undertrykker nøkkelen for utsett sletting for `old_scope_id`.
- Utvidede typer (`i8..u128`, `vector`) sender `Type ('Y')` før den første `Relation ('R')` som refererer til dem.
- `Relation` setter bare `0x01`-primernøkkel-flagget; `NOT NULL` og standardverdier leveres av repletikkatalogen.
- Et kaldt treffmisk på `OldValue` slås opp ved `commit_ts - 1`; hvis den fortsatt mangler, reises en feil – oppdateringer behandles aldri som innsettinger.
- v4-avbruddsposter bærer 24 bytes med `abort_lsn` / `abort_time`.
- Transaksjoner sendes ut rad for rad; sendekøen tømmes mellom radene, og en enkelt strøm buffrer maksimalt 64 MiB (`ReplConfig::max_buffer_len`).

## Innkommende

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

`SslMode` aksepterer `disable`, `allow`, `prefer`, `require`, `verify-ca` og `verify-full`.

`PgReplSubscriber` utfører sekvensielt `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, den første `COPY`-operasjonen og `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` gir den siste persisterte committ-posisjonen, som kalleren kan persistere og overlevere til `resume_from` etter gjenoppkobling.

`InboundState` legger de mottatte meldingene inn i `InboundSink`. `Origin` registrerer den nyeste oppstrøms kildeposisjonen og forbrukes; `Message` forbrukes uten å endre tilstanden; `BeginPrepare` åpner en to-fasetransaksjon, og `Prepare` delegerer til `InboundSink::prepare`. Når en `'u`-kolonne møtes, leses den aktuelle raden først fra TiKV, og den opprinnelige verdien skrives tilbake – den skrives aldri som `NULL`.

Persisteringshoken mottar også `session_replication_role = replica`; motoren stempler hver transaksjon med `REPL_INBOUND_SOURCE = 1`, som sammen med den utgående `filter_loop` danner en toveks nullsløyfe.

## Backend-grense

`ReplBackend` er den eneste lagringskontrakten. Utrolagslaget implementerer den med en keyspaceslient, en katalogbuffer og en PD-client; `pg/repl` ligger under `pg/server` og er avhengig kun av `pg/spi`.

`PgReplService` implementerer `ReplHandlerSpi`. Tilkoblingen beholdes på serveren, som blander og ruter SQL- og replikasjonskommandoer i samsvar med PostgreSQL 19 `tablesync`-kravene.

## Begrensninger

- Fysiske replikasjonskommandoer (`BASE_BACKUP`, `UPLOAD_MANIFEST`) blir avvist.
- `DELETE` på tabeller med `REPLICA IDENTITY NOTHING` blir avvist: `pgoutput` kan ikke levere nøkkeltupelen.
- `prefer` forsøker TLS først og faller tilbake til klartekst kun når serveren nekter oppgradering; `allow` forsøker klartekst først og prøver på nytt med TLS når serveren avviser klartekst. Autentiseringsfeil prøves ikke på nytt.
- Motoren er avkoblet fra bakenden; end-to-end-tester av TiKV-adapteren med en PostgreSQL 19-kontainer hører til i utleverings- og integreringslaget.
