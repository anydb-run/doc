# anydb_pg_repl

Bidirectionele logische replicatie tussen standaard PostgreSQL 19 en TiKV.

De uitgaande richting converteert TiKV-CDC naar `pgoutput` v1–v4; een ongewijzigde PostgreSQL 19-replica kan rechtstreeks `CREATE SUBSCRIPTION` uitvoeren tegen `anydb`.

De ingaande richting consumeert een standaard primaire server, behoudt ongewijzigde TOAST-kolommen en markeert elke schrijfgering, zodat de uitgaande CDC schrijvers niet terugkaatsen naar de primaire.

## Outbound

`LsnTsoCodec` mapt een TiKV-committijdstempel af op drie PostgreSQL-posities:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

De afbeelding vormt een totale ordening over de onderste 59 bits van de TSO. Bij het opstarten keert `assert_commit_ts` tijdstempels buiten het venster af.

`PrimaryKeepalive.wal_end` overschrijdt `(min_unflushed_commit_ts - 1) << 1` niet; hartslagsignalen bevestigen nooit transacties die nog niet aan de replica zijn geleverd.

`ReplHandlerSpi` verwerkt `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` en `START_REPLICATION ... LOGICAL`. `systemid` is ingesteld op `hash64(pd_cluster_id, keyspace_id)`, zodat de PD-identiteit niet wordt onthuld.

De opties `streaming`, `two_phase` en `messages` van `START_REPLICATION` worden letterlijk doorgegeven aan `StreamSetup` en de publicatiestroom. `streaming` vereist `proto_version` ≥ 2; `two_phase` vereist ≥ 3 én dat `two_phase` bij het aanmaken van de slot was ingeschakeld, anders wordt een protocolfout geretourneerd.

De toestand van de slot wordt geschreven naar `SYS_REPL_SLOT`; de lease-epoch neemt monotoon toe. Acquisitie, bevestiging en vrijgave zijn allemaal compare-and-put-schrijvingen ten opzichte van de eerder gelezen rij, waardoor twee workers nooit gelijktijdig dezelfde epoch kunnen claimen; een verouderde worker ontvangt `LeaseFenced` en zal een reeds bevestigde positie niet overschrijven. Elke `StandbyStatusUpdate` roept PD `SetGCBarrier` aan met `confirmed_commit_ts - 1` om een GC-barrière te installeren, geïdentificeerd door de met een keyspace-voorvoegsel voorziene `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` bewaart cluster-niveaur ecords van `SNAPSHOT 'export' | 'use' | 'nothing'`, zodat de `tablesync`-worker op elke core dezelfde `snapshot_ts` kan lezen. Bij het exporteren van een snapshot wordt tevens een PD-service safe point geregistreerd om te voorkomen dat de initiële `COPY` door GC wordt herinnomen vóór deze is voltooid.

## Frame

`ResolvedHeap` combineert datastromen met `SYS_META_OBJ` / `SYS_DDL_JOB`-gebeurtenissen tot één reeks, geordend op `(commit_ts, start_ts)`.

- Het `TRUNCATE` van modus A verstuurt `Truncate ('T')` op zijn eigen commit-tijdstempel, met de `CASCADE`- en `RESTART IDENTITY`-optiebitsen van de instructie, registreert de uitgefaseerde oude scope's en onderdrukt de sleutel voor uitgestelde verwijdering van `old_scope_id`.
- Extensietypes (`i8..u128`, `vector`) sturen `Type ('Y')` vóór de eerste `Relation ('R')` die deze referentieert.
- `Relation` stelt alleen de `0x01`-hoofdsleutelvlag in; `NOT NULL` en standaardwaarden worden verstrekt door de catalogus van de replica.
- Een `OldValue` die een cold-miss is, wordt opgezocht op `commit_ts - 1`; indien deze ontbreekt, wordt een fout gegenereerd—updates worden nooit als inserts behandeld.
- Abortrecords van v4 bevatten 24 bytes aan `abort_lsn` / `abort_time`.
- Transacties worden rij voor rij verstuurd; de zendwachtrij wordt tussen rijen afgevoerd, en een enkele stream bufferiseert hooguit 64 MiB (`ReplConfig::max_buffer_len`).

## Inkomend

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

`SslMode` accepteert `disable`, `allow`, `prefer`, `require`, `verify-ca` en `verify-full`.

`PgReplSubscriber` voert in volgorde `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, de initiële `COPY` en `START_REPLICATION ... (origin 'none', proto_version '4')` uit. `applied_lsn` geeft de laatste gepersisteerde commitpositie aan, die de aanroeper kan persisteren en na het opnieuw verbinden aan `resume_from` kan doorgeven.

`InboundState` past ontvangen berichten toe op `InboundSink`. `Origin` registreert de nieuwste bronpositie upstream en wordt geconsumeerd; `Message` wordt geconsumeerd zonder de staat te wijzigen; `BeginPrepare` opent een transactie in twee fasen, en `Prepare` delegeert naar `InboundSink::prepare`. Wanneer een `'u'`-kolom wordt aangetroffen, wordt de huidige rij eerst uit TiKV gelezen en wordt de oorspronkelijke waarde teruggeschreven—deze wordt nooit als `NULL` geschreven.

De persistentiehook ontvangt ook `session_replication_role = replica`; de engine verwerkt elke transactie met `REPL_INBOUND_SOURCE = 1`, wat, in combinatie met de uitgaande `filter_loop`, een bidirectionale nulloop vormt.

## Achterkantgrens

`ReplBackend` is de enige opslagcontract. De deploylaag realiseert dit met een keyspace-client, een cataloguscache en een PD-client; `pg/repl` bevindt zich onder `pg/server` en is alleen afhankelijk van `pg/spi`.

`PgReplService` implementeert `ReplHandlerSpi`. De verbinding blijft aan de serverzijde vastgehouden, die SQL- en replicatiecommando's mengt en routeert conform de vereisten van PostgreSQL 19 `tablesync`.

## Beperkingen

- Fysieke replicatiecommando's (`BASE_BACKUP`, `UPLOAD_MANIFEST`) worden afgewezen.
- `DELETE` op tabellen met `REPLICA IDENTITY NOTHING` wordt afgewezen: `pgoutput` kan de sleutel-tuple niet leveren.
- `prefer` probeert eerst TLS en valt alleen terug op plain text wanneer de server de upgrade weigert; `allow` probeert eerst plain text en herprobeert met TLS wanneer de server plain text afwijst. Authenticatiefouten worden niet herhaald.
- De engine is ontkoppeld van de backend; end-to-end-testen van de TiKV-adapter met een PostgreSQL 19-container valt onder de deployments- en integratietlaag.
