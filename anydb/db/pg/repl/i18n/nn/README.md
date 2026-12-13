# anydb_pg_repl

To-veg logisk replikering mellom standard PostgreSQL 19 og TiKV.

Utgåande retning konverterer TiKV CDC til `pgoutput` v1–v4; ein uendra PostgreSQL 19-replikk kan køyre `CREATE SUBSCRIPTION` direkte mot `anydb`.

Inngåande retning konsumerer standardhoveddatabasen, bevarer uendra TOAST-kolonner og merkar kvar skriving for å hindre at utgåande CDC sender skriveoperasjonane tilbake til hoveddatabasen.

## Utgåande

`LsnTsoCodec` avbildar eit TiKV-innsendingstidsstempel til tre PostgreSQL-posisjonar:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Avbildinga dannar ei fullstendig orden på dei lågaste 59 bitane av TSO. Ved oppstart brukar ein `assert_commit_ts` til å avvise tidsstempel som ligg utanfor vindauget.

`PrimaryKeepalive.wal_end` overstig ikkje `(min_unflushed_commit_ts - 1) << 1`; hjarteslag stadfestar ikkje transaksjonar som enno ikkje er leverte til replikken.

`ReplHandlerSpi` handsamar `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` og `START_REPLICATION ... LOGICAL`. `systemid` hentar `hash64(pd_cluster_id, keyspace_id)` og avdekkjer ikkje PD-identifikatoren.

Alternativa `streaming`, `two_phase` og `messages` i `START_REPLICATION` går uendra vidare til `StreamSetup` og publiseringsstraumen. `streaming` krev at `proto_version` er minst 2, medan `two_phase` krev minst 3 og at `two_phase` var aktivert då sporet vart oppretta; elles returnerer han ein protokollfeil.

Sporetilstanden skrivast til `SYS_REPL_SLOT`, og leigeepochen aukar monotonisk. Henting, stadfesting og frigjeving er alle compare-and-put-skrivingar på rekker som alt er lese; to workerar kan ikkje vinne same epoch samstundes. Den gamle workeren får `LeaseFenced` og overskriv ikkje stadfesta posisjonar. Kvar `StandbyStatusUpdate` kallar `SetGCBarrier` i PD med `confirmed_commit_ts - 1` for å installere ein GC Barrier, identifisert som `anydb_ks{id}_slot_{id}` med keyspace-prefiks.

`SYS_REPL_SNAPSHOT` lagrar på klusternivå postar for `SNAPSHOT 'export' | 'use' | 'nothing'`. Kvar `tablesync`-worker på kva som helst kjerne kan lese same `snapshot_ts`. Ved eksport av øyeblikksbiletet registrerast òg ein tryggleikspunkt for PD-tenesta, slik at det ikkje blir samla inn av GC før den innleiande `COPY`-en er ferdig.

## Ramar

`ResolvedHeap` slår saman datastraumen med hendingar i `SYS_META_OBJ` / `SYS_DDL_JOB` til éi sekvens etter `(commit_ts, start_ts)`.

- `TRUNCATE` i mønster A sender `Truncate ('T')` ved sitt eige innsendingstidsstempel, med bitane for `CASCADE` og `RESTART IDENTITY` frå setninga, registrerer det utrangerte gamle omfanget og blokkerer forsinka sletting av nøklar med `old_scope_id`.
- Utvida typar (`i8..u128`, `vector`) sender `Type ('Y')` før den første `Relation ('R')` som refererer til dei.
- `Relation` set berre hovudnøkkelflagget `0x01`; `NOT NULL` og standardverdiar blir leverte av replikk-katalogen.
- Ei kald manglande `OldValue` blir slått opp på nytt ved `commit_ts - 1`; dersom ho framleis manglar, blir det rapportert feil, og oppdateringar blir aldri handsama som innsettingar.
- Avbrotspostar i v4 inneheld 24 byte med `abort_lsn` / `abort_time`.
- Transaksjonar blir produserte rad for rad, og sendekøen blir tømd mellom kvar rad. Éin straum kan buffre høgst 64 MiB (`ReplConfig::max_buffer_len`).

## Inngåande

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

`SslMode` godtek `disable`, `allow`, `prefer`, `require`, `verify-ca` og `verify-full`.

`PgReplSubscriber` køyrer rekkjefølgjeleg `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, den innleiande `COPY`-en og `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` oppgjev den sist lagde innsendingsposisjonen, og kalla parten kan lagre han permanent og sende han til `resume_from` etter gjenkopling.

`InboundState` nyttar mottatte meldingar på `InboundSink`. `Origin` registrerer den nyaste posisjonen til oppstrømskjelda og konsumerer han, `Message` blir konsumert utan å endre tilstanden, `BeginPrepare` startar ein tofasest transaksjon, og `Prepare` blir deretter sendt vidare til `InboundSink::prepare`. Når ein støyt på ein `'u'`-kolonne, les han først den gjeldande TiKV-raden og skriv deretter tilbake originalverdien; han skriv aldri `NULL`.

Når lagringskroken samstundes får `session_replication_role = replica`, merkar motoren kvar transaksjon med `REPL_INBOUND_SOURCE = 1`. Saman med `filter_loop` i utgåande retning dannar dette ei tosidig ring utan tilbakekopling.

## Bakendegrense

`ReplBackend` er den einaste lagringskontrakten. Distributionslaget implementerer han med keyspace-klientar, katalogcaching og PD-klientar; `pg/repl` ligg under `pg/server` og er berre avhengig av `pg/spi`.

`PgReplService` implementerer `ReplHandlerSpi`, medan tilkoplinga framleis blir halde av tenestaren. Tenestaren blander og dirigerer SQL og replikeringsinstruksjonar i samsvar med krava til `tablesync` i PostgreSQL 19.

## Avgrensingar

- Avvis fysiske replikasjonsinstruksar (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE`-operasjonar på tabellar med `REPLICA IDENTITY NOTHING` blir avviste: `pgoutput` kan ikkje gje nøkkeltupla.
- `prefer` prøver først TLS og fell berre tilbake til klartekst når tenaren avslår oppgraderinga; `allow` prøver først klartekst, og dersom tenaren avslår klartekst, prøvast det på nytt med TLS. Mislykka autentisering blir ikkje prøvd på nytt.
- Motoren og backenden er frikopla; end-to-end-testar med TiKV-adapteren og PostgreSQL 19-kontainaren høyrer til utrollsings- og integrasjonslaget.
