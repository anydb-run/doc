# anydb_pg_repl

Bidirektionel logisk replikering mellem standard PostgreSQL 19 og TiKV.

Den udgående retning konverterer TiKV CDC til `pgoutput` v1–v4; en uforandret PostgreSQL 19-replika kan udføre `CREATE SUBSCRIPTION` direkte mod `anydb`.

Den indgående retning forbruger en standard primær, bevarer uforandrede TOAST-kolonner og mærker hver skrivning, så udgående CDC ikke sender skrivinger tilbage til primæren.

## Udgående

`LsnTsoCodec` kortlægger et TiKV-kommit-tidspunkt til tre PostgreSQL-positioner:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Kortlægningen danner en total orden over de 59 laveste bits i TSO. Ved opstart afviser `assert_commit_ts` tidspunkter uden for intervallet.

`PrimaryKeepalive.wal_end` overstiger ikke `(min_unflushed_commit_ts - 1) << 1`; heartbeats anerkender aldrig transaktioner, der endnu ikke er leveret til replikata.

`ReplHandlerSpi` håndterer `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` og `START_REPLICATION ... LOGICAL`. `systemid` sættes til `hash64(pd_cluster_id, keyspace_id)`, uden at PD-identiteten afsløres.

Mulighederne `streaming`, `two_phase` og `messages` for `START_REPLICATION` videregives uforandret til `StreamSetup` og udsendingsstrømmen. `streaming` kræver `proto_version` ≥ 2; `two_phase` kræver ≥ 3 samt at `two_phase` var aktiveret ved slot-oprettelse, ellers returneres en protokolfejl.

Slot-tilstanden skrives til `SYS_REPL_SLOT`; leje-epoch stiger monotont. Opkvittering, bekræftelse og frigivelse er alle compare-and-put-skrivinger mod den tidligere læste række, så to arbejdere aldrig kan vinde den samme epoch samtidigt; en forældet arbejder modtager `LeaseFenced` og overskriver ikke en allerede bekræftet position. Hver `StandbyStatusUpdate` kalder PD `SetGCBarrier` med `confirmed_commit_ts - 1` for at installere en GC-barriere, identificeret ved nøgleområdets præfiks `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` lagrer cluster-niveaus posteringer for `SNAPSHOT 'export' | 'use' | 'nothing'`, så at `tablesync`-arbejderen på enhver kerne kan læse den samme `snapshot_ts`. Ved eksport af et snapshot registreres også et PD-service-sikringspunkt, så den oprindelige `COPY` ikke genindsamles af GC, før den er færdig.

## Ramme

`ResolvedHeap` samler datastrømme med `SYS_META_OBJ` / `SYS_DDL_JOB`-begivenheder til en enkelt sekvens sorteret efter `(commit_ts, start_ts)`.

- Mode A's `TRUNCATE` udsender `Truncate ('T')` ved sit eget commit-tidspunkt, med statementets `CASCADE`- og `RESTART IDENTITY`-optionsbits, registrerer de nedlagte gamle scopes, og undertrykker nøglen for udskudt sletning for `old_scope_id`.
- Udvidede typer (`i8..u128`, `vector`) sender `Type ('Y')` før den første `Relation ('R')`, der refererer til dem.
- `Relation` sætter kun `0x01`-primærnøgleflaget; `NOT NULL` og standardværdier leveres af replica-kataloget.
- En cold-miss `OldValue` slås op ved `commit_ts - 1`; hvis den stadig er fraværende, opstår en fejl — opdateringer behandles aldrig som indsætninger.
- v4-abortposter indeholder 24 bytes af `abort_lsn` / `abort_time`.
- Transaktioner udsendes række for række; send-queue'en tømmes mellem rækkerne, og en enkelt stream bufreder i højest 64 MiB (`ReplConfig::max_buffer_len`).

## Indgående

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

`SslMode` accepterer `disable`, `allow`, `prefer`, `require`, `verify-ca` og `verify-full`.

`PgReplSubscriber` udfører sekventielt `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, den indledende `COPY` og `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` angiver den sidste persistente commit-position, som kaldesiden kan persistere og videregive til `resume_from` efter genforbindelse.

`InboundState` anvender modtagne beskeder på `InboundSink`. `Origin` registrerer den seneste opstrøms kildeposition og forbruges; `Message` forbruges uden at ændre tilstanden; `BeginPrepare` åbner en to-faset transaktion, og `Prepare` delegerer til `InboundSink::prepare`. Når en `'u'`-kolonne mødes, læses den aktuelle række først fra TiKV, og den oprindelige værdi skrives tilbage — den skrives aldrig som `NULL`.

Persistering hook'en modtager også `session_replication_role = replica`; motoren stempler hver transaktion med `REPL_INBOUND_SOURCE = 1`, som sammen med den udgående `filter_loop` danner en todirektionel nulcirkel.

## Backendgrænse

`ReplBackend` er den eneste lagerkontrakt. Implementeringslaget implementerer den med en keyspace-klient, en katalogcache og en PD-klient; `pg/repl` ligger under `pg/server` og afhænger kun af `pg/spi`.

`PgReplService` implementerer `ReplHandlerSpi`. Forbindelsen holdes af serveren, som blander og dirigerer SQL- og replikationskommandoer i henhold til PostgreSQL 19's `tablesync`-krav.

## Begrænsninger

- Fysiske replikationskommandoer (`BASE_BACKUP`, `UPLOAD_MANIFEST`) afvises.
- `DELETE` på tabeller med `REPLICA IDENTITY NOTHING` afvises: `pgoutput` kan ikke levere nøgle-tuplen.
- `prefer` forsøger TLS først og falder tilbage til klear tekst kun, når serveren afviser opgraderingen; `allow` forsøger klear tekst først og prøver med TLS, når serveren afviser klear tekst. Autentificeringsfejl gentages ikke.
- Motoren er adskilt fra backenden; end-to-end-testning af TiKV-adaptøren med en PostgreSQL 19-container tilhører implementerings- og integrationslaget.
