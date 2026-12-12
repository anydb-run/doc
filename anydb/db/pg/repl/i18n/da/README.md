# anydb_pg_repl

To-vejs logisk replikering mellem standard PostgreSQL 19 og TiKV.

I udgående retning konverteres TiKV CDC til `pgoutput` v1–v4, og en uændret PostgreSQL 19-slavedatabase kan direkte udføre `CREATE SUBSCRIPTION` mod `anydb`.

I indgående retning konsumeres standardhoveddatabasen, uændrede TOAST-søjler bevares, og hver indsættelse mærkes, så udgående CDC ikke sender skriftsætningerne tilbage til hoveddatabasen.

## Udgående

`LsnTsoCodec` kortlægger et TiKV-afslutningstidspunkt til tre PostgreSQL-positioner:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Kortlægningen etablerer en totalordning over de 59 laveste bit i TSO. Ved opstart afvises tidspunkter uden for vinduet med `assert_commit_ts`.

`PrimaryKeepalive.wal_end` overskrider ikke `(min_unflushed_commit_ts - 1) << 1`, så hjerteslag bekræfter ikke transaktioner, der endnu ikke er leveret til slavedatabasen.

`ReplHandlerSpi` behandler `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` og `START_REPLICATION ... LOGICAL`. `systemid` er `hash64(pd_cluster_id, keyspace_id)` og afslører ikke PD-identifikatoren.

Indstillingerne `streaming`, `two_phase` og `messages` i `START_REPLICATION` føres uændret videre til `StreamSetup` og publiceringsstrømmen. `streaming` kræver `proto_version` på mindst 2, mens `two_phase` kræver mindst 3 og at `two_phase` var aktiveret ved slotoprettelse; ellers returneres en protokolf fejl.

Slottets status skrives til `SYS_REPL_SLOT`, og lejeperiodens epoch øges monotont. Hentning, bekræftelse og frigivelse udføres alle som compare-and-put-skrivninger til allerede læste rækker, så to workers aldrig kan vinde samme epoch; den gamle worker modtager `LeaseFenced` og overskriver ikke den bekræftede position. Hver `StandbyStatusUpdate` kalder PD's `SetGCBarrier` med `confirmed_commit_ts - 1` for at installere en GC-barriere, identificeret som `anydb_ks{id}_slot_{id}` med keyspace-præfiks.

`SYS_REPL_SNAPSHOT` gemmer på klyngeplan poster for `SNAPSHOT 'export' | 'use' | 'nothing'`, så enhver `tablesync`-worker på enhver kerne kan læse den samme `snapshot_ts`. Ved eksport af et snapshot registreres desuden et sikkerhedspunkt i PD-tjenesten, så det ikke genindsamles af GC, før den indledende `COPY` er afsluttet.

## Rammer

`ResolvedHeap` slår datastrømme og hændelser fra `SYS_META_OBJ` / `SYS_DDL_JOB` sammen til én sekventiel strøm efter `(commit_ts, start_ts)`.

- En `TRUNCATE` i mønster A udsender ved sit eget afslutningstidspunkt `Truncate ('T')` med sætningsmulighederne `CASCADE` og `RESTART IDENTITY` som bits, registrerer det udfasede gamle scope og blokerer de udsatte sletningsnøgler for `old_scope_id`.
- Udvidede typer (`i8..u128`, `vector`) sender `Type ('Y')`, før den første `Relation ('R')`, der refererer til dem, sendes.
- `Relation` sætter kun primærnøgleflaget `0x01`; `NOT NULL` og standardværdier leveres af slavedatabasens katalog.
- Ved en kold manglende `OldValue` udføres en tilbagesøgning ved `commit_ts - 1`; hvis den stadig mangler, returneres en fejl, og en opdatering behandles aldrig som en indsættelse.
- Et annulleringspost i v4 indeholder 24 bytes til `abort_lsn` / `abort_time`.
- Transaktioner produceres række for række, og sendekøen tømmes mellem hver række; én strøm kan højst buffre 64 MiB (`ReplConfig::max_buffer_len`).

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

`PgReplSubscriber` udfører efter tur `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, den indledende `COPY` og `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` angiver den seneste afsluttede position på disk, som kalderen kan vedvare gemme og sende til `resume_from` efter genopretning.

`InboundState` anvender modtagne meddelelser på `InboundSink`. `Origin` registrerer den seneste position fra upstream-kilden og konsumerer den, `Message` konsumeres uden at ændre status, `BeginPrepare` indleder en to-faset transaktion, og `Prepare` videresendes til `InboundSink::prepare`. Ved en `'u'`-søjle læses den aktuelle TiKV-række først, hvorefter den oprindelige værdi skrives tilbage; der skrives aldrig `NULL`.

Når posten på disk samtidig modtager `session_replication_role = replica`, mærker motoren hver transaktion med `REPL_INBOUND_SOURCE = 1`, hvilket sammen med den udgående `filter_loop` etablerer en tovejs loop-fri forbindelse.

## Backendgrænse

`ReplBackend` er den eneste lagringsaftale. Implementeringslaget realiserer den med keyspace-klienter, katalogcaching og PD-klienter; `pg/repl` ligger under `pg/server` og afhænger kun af `pg/spi`.

`PgReplService` implementerer `ReplHandlerSpi`, mens forbindelsen fortsat holdes af serveren, som blander SQL og replikeringskommandoer efter PostgreSQL 19's krav til `tablesync`.

## Begrænsninger

- Afvis fysiske replikationskommandoer (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` på tabeller med `REPLICA IDENTITY NOTHING` afvises: `pgoutput` kan ikke levere nøgle-tupler.
- `prefer` forsøger først TLS og falder kun tilbage til klartekst, hvis serveren afviser opgraderingen; `allow` forsøger først klartekst og genforsøger med TLS, hvis serveren afviser klarteksten. Godkendelsesfejl medfører ikke et genforsøg.
- Motoren er decouplet fra backenden; end-to-end-tester med TiKV-adapteren og PostgreSQL 19-containeren hører til distributions- og integrationslaget.
