# Tovegs logisk replikasjon mellom standard PostgreSQL 19 og TiKV.

Tovegs logisk replikasjon mellom standard PostgreSQL 19 og TiKV.

Utgåande retninga konverterer TiKV CDC til `pgoutput` v1–v4; ein uendra PostgreSQL 19-replika kan køyre `CREATE SUBSCRIPTION` mot `anydb` direkte.

Inngåande retninga tek imot ein standard primær, verner uendra TOAST-spaltar og merkjer kvar skriving for å hindre at utgåande CDC sender skriftar tilbake til primæren.

## Utgåande

`LsnTsoCodec` koplar eit TiKV commit-tidsstempel til tre PostgreSQL-posisjonar:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Avbiletjinga danner ei total orden over dei nedste 59 bitta i TSO. Ved oppstart avslår `assert_commit_ts` tidsstemplar utanfor vindauget.

`PrimaryKeepalive.wal_end` overskjyt ikkje `(min_unflushed_commit_ts - 1) << 1`; hjartebankar kjenner aldri att transaksjonar som enno ikkje er leverte til replikaka.

`ReplHandlerSpi` handterer `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` og `START_REPLICATION ... LOGICAL`. `systemid` blir sett til `hash64(pd_cluster_id, keyspace_id)`, utan å avsløre PD-identiteten.

Alternativa `streaming`, `two_phase` og `messages` på `START_REPLICATION` blir vidaregitt uendra inn i `StreamSetup` og publikumstrømmen. `streaming` krev `proto_version` ≥ 2; `two_phase` krev ≥ 3 og at `two_phase` var aktivert ved slotskaping, elles blir det returnert ein protokollfeil.

Slotstatusen blir skriven til `SYS_REPL_SLOT`; leasaeoken aukar monotont. Opptaking, anerkjening og frigjering er alle samanlikn-og-set-skrivingar mot førre læste rad, slik at to arbeidarar aldri kan vinne same epoke samstundes; ein gamal arbeidar mottar `LeaseFenced` og vil ikkje overskrive ein allereie anerkjend posisjon. Kvart `StandbyStatusUpdate` kallar PD `SetGCBarrier` med `confirmed_commit_ts - 1` for å installere ei GC-barrier, identifisert av det nøkkelordsprefikserte `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` lagrar opptakar på klusternivå av `SNAPSHOT 'export' | 'use' | 'nothing'`, slik at `tablesync`-arbeidarar på kva som helst kjerne kan lese same `snapshot_ts`. Ved eksport av eit snapshot blir det også registrert eit PD safepunkt for å hindre at den første `COPY`-operasjonen blir henta bort av GC før ho er fullført.

## Ramme

`ResolvedHeap` slår saman datastrøymar med `SYS_META_OBJ` / `SYS_DDL_JOB`-hendingar i ein enkelt sekvens ordna etter `(commit_ts, start_ts)`.

- Modus A sin `TRUNCATE` sender ut `Truncate ('T')` ved sitt eige commit-tidspunkt, med dei valgebitane `CASCADE` og `RESTART IDENTITY` frå setninga, registrerer nedlagde gamle skular og undertrykkar den utsette sletting-nøkkelen for `old_scope_id`.
- Utvidingsstypar (`i8..u128`, `vector`) sender `Type ('Y')` før den første `Relation ('R')` som viser til dei.
- `Relation` setjer berre `0x01`-hovudnøkkelmerket; `NOT NULL` og standardverdar leverast av replikkkatalogen.
- Ei `OldValue` ved kaldmis blir søkt opp ved `commit_ts - 1`; om den framleis manglar, blir det gitt ein feil—oppdateringar blir aldri behandla som insettingar.
- v4-avbrutt-postar bærar 24 bytes med `abort_lsn` / `abort_time`.
- Transaksjonar blir sendte ut rad for rad; sendekøen blir tømt mellom radane, og ein enkelt straum bufrer atterlvise 64 MiB (`ReplConfig::max_buffer_len`).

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

`PgReplSubscriber` utfører sekvensielt `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, den første `COPY` og `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` gir den siste varige commit-posisjonen, som kalleren kan lagre og overlevere til `resume_from` etter omkopling.

`InboundState` handsamar mottone meldingar i `InboundSink`. `Origin` registrerer den siste oppgåande kjelderposisjon og blir konsumert; `Message` blir konsumert utan å endre tilstand; `BeginPrepare` opnar ein tofasetransaksjon, og `Prepare` overleir til `InboundSink::prepare`. Når ein `'u'`-kolonne vert møtt, blir den gjeldande rada fyrst lese frå TiKV og den opphavlege verdien skrivast attende—den blir aldri skrive som `NULL`.

Vedvaringskroken mottar òg `session_replication_role = replica`; motoren stemplar kvar transaksjon med `REPL_INBOUND_SOURCE = 1`, som, i kombinasjon med den utgåande `filter_loop`, danner ein todireksjonell nullesirkel.

## Bakgrunsgrense

`ReplBackend` er den einaste lageravtalen. Utrullingslaget implementerer den med ein keyspace-klient, ein katalogbuffer og ein PD-klient; `pg/repl` ligg under `pg/server` og avheng berre av `pg/spi`.

`PgReplService` implementerar `ReplHandlerSpi`. Tilskodinga haldast open på tenarsida, som blandar og sender SQL- og replikasjonskommandoar i samsvar med `tablesync`-krava i PostgreSQL 19.

## Begrensningar

- Avslår fysiske replikasjonskommandoar (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` på tabellar med `REPLICA IDENTITY NOTHING` blir avslått: `pgoutput` kan ikkje levere nøkkeltupelen.
- `prefer` prøver TLS først og fell tilbake til klartekst berre når tenaren nektar oppgraderinga; `allow` prøver klartekst først og prøver med TLS når tenaren forkastar klartekst. Autentiseringsfeil blir ikkje prøvde att.
- Motoren er kopla av frå backenden; ende-til-ende-testar av TiKV-adapteren med ein PostgreSQL 19-container høyrer til utrollsings- og integrasjonslaget.
