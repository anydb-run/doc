# anydb_pg_repl

Tweerichtingslogische replicatie tussen standaard PostgreSQL 19 en TiKV.

In de uitgaande richting wordt TiKV CDC omgezet naar `pgoutput` v1–v4; ongewijzigde PostgreSQL 19-replikas kunnen rechtstreeks `CREATE SUBSCRIPTION` uitvoeren op `anydb`.

In de inkomende richting wordt de standaardhoofddatabase geconsumeerd, ongewijzigde TOAST-kolommen worden behouden en elke schrijfactie wordt gemarkeerd om te voorkomen dat de uitgaande CDC de schrijfactie terugstuurt naar de hoofddatabase.

## Uitgaande richting

`LsnTsoCodec` mapt een TiKV-commit-timestamp naar drie PostgreSQL-posities:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Deze mapping vormt een totale ordening over de onderste 59 bits van de TSO. Bij het opstarten worden timestamps buiten het venster geweigerd met `assert_commit_ts`.

`PrimaryKeepalive.wal_end` overschrijdt `(min_unflushed_commit_ts - 1) << 1` niet; de heartbeat bevestigt geen transacties die nog niet naar de replica zijn bezorgd.

`ReplHandlerSpi` verwerkt `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` en `START_REPLICATION ... LOGICAL`. De `systemid` is afgeleid van `hash64(pd_cluster_id, keyspace_id)` en onthult geen PD-identificatie.

De opties `streaming`, `two_phase` en `messages` van `START_REPLICATION` worden ongewijzigd doorgegeven aan `StreamSetup` en de publicatiestroom. `streaming` vereist een `proto_version` van minstens 2; `two_phase` vereist minstens 3 en dat `two_phase` is ingeschakeld bij het aanmaken van de slot, anders wordt een protocolfout geretourneerd.

De slotstatus wordt geschreven naar `SYS_REPL_SLOT`; de lease-epoch is monotoon stijgend. Verkrijgen, bevestigen en vrijgeven zijn allemaal compare-and-put-schrijvingen op reeds gelezen rijen; twee workers kunnen nooit tegelijk dezelfde epoch winnen. Een oude worker ontvangt `LeaseFenced` en overschrijft geen reeds bevestigde posities. Elke `StandbyStatusUpdate` roept `SetGCBarrier` aan bij PD met `confirmed_commit_ts - 1` om een GC-barrière in te stellen, geïdentificeerd als `anydb_ks{id}_slot_{id}` met een keyspace-prefix.

`SYS_REPL_SNAPSHOT` slaat op clusterniveau records op voor `SNAPSHOT 'export' | 'use' | 'nothing'`; elke `tablesync`-worker op elke core leest dezelfde `snapshot_ts`. Bij het exporteren van een snapshot wordt ook een PD-service veiligheidsinterval geregistreerd, zodat het niet wordt opgeruimd door GC voordat de initiële `COPY` is voltooid.

## Frames

`ResolvedHeap` voegt datastromen en `SYS_META_OBJ`-/`SYS_DDL_JOB`-events samen tot één sequentiële stroom op basis van `(commit_ts, start_ts)`.

- Een `TRUNCATE` in patroon A zendt op zijn eigen commit-timestamp een `Truncate ('T')`, inclusief de `CASCADE`- en `RESTART IDENTITY`-opties van de instructie, registreert de afgedankte oude scope en blokkeert de vertraagde verwijderingssleutels van `old_scope_id`.
- Uitgebreide typen (`i8..u128`, `vector`) worden als `Type ('Y')` verzonden voordat de eerste `Relation ('R')` ernaar verwijst.
- `Relation` stelt alleen de hoofdsleutelvlag `0x01` in; `NOT NULL`-beperkingen en standaardwaarden worden geleverd door de replicamap.
- Een `OldValue` die bij een koude miss ontbreekt, wordt op `commit_ts - 1` opnieuw opgezocht; ontbreekt deze nog steeds, dan wordt een fout geretourneerd — een update wordt nooit als een insert behandeld.
- Aborts in v4 bevatten 24 bytes aan `abort_lsn` / `abort_time`.
- Transacties worden rij voor rij gegenereerd; tussen elke rij wordt de verzendwachtrij geleegd. Een enkele stroom buffert maximaal 64 MiB (`ReplConfig::max_buffer_len`).

## Inkomende richting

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

`PgReplSubscriber` voert achtereenvolgens `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, de initiële `COPY` en `START_REPLICATION ... (origin 'none', proto_version '4')` uit. `applied_lsn` geeft de laatst op schijf geschreven commitpositie; de aanroeper kan deze persistent opslaan en na een herverbinding doorgeven aan `resume_from`.

`InboundState` past ontvangen berichten toe op `InboundSink`. `Origin` registreert de meest recente upstream-bronpositie en consumeert deze; `Message` wordt geconsumeerd zonder de status te wijzigen; `BeginPrepare` start een tweefasentransactie die vervolgens wordt doorgegeven aan `InboundSink::prepare`. Bij een `'u'`-kolom wordt eerst de huidige rij in TiKV gelezen en de oorspronkelijke waarde teruggeschreven — `NULL` wordt nooit geschreven.

Wanneer de opschrijfhook tegelijkertijd `session_replication_role = replica` ontvangt, markeert de engine elke transactie met `REPL_INBOUND_SOURCE = 1`; samen met de uitgaande `filter_loop` vormt dit een tweerichtingslus zonder terugkoppeling.

## Backendgrens

`ReplBackend` is het enige opslagcontract. De implementatielaag realiseert dit met keyspace-clients, een mapcache en een PD-client; `pg/repl` bevindt zich onder `pg/server` en is alleen afhankelijk van `pg/spi`.

`PgReplService` implementeert `ReplHandlerSpi`. De verbinding blijft in handen van de server, die SQL en replicatie-instructies combineert en routeert volgens de eisen van PostgreSQL 19 `tablesync`.

## Beperkingen

- Weiger fysieke replicatie-instructies (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` op tabellen met `REPLICA IDENTITY NOTHING` wordt geweigerd: `pgoutput` kan geen sleutel-tuple leveren.
- `prefer` gebruikt eerst TLS en valt alleen terug op onversleuteld verkeer wanneer de server de upgrade weigert; `allow` begint met onversleuteld verkeer en probeert het opnieuw met TLS wanneer de server dit weigert. Mislukte authenticatie wordt niet herhaald.
- De engine is ontkoppeld van de backend; end-to-end tests van de TiKV-adapter met de PostgreSQL 19-container vallen onder de implementatie- en integratielaag.
