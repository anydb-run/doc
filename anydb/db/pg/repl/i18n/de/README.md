# anydb_pg_repl

Bidirektionale logische Replikation zwischen Standard-PostgreSQL 19 und TiKV.

Die ausgehende Richtung konvertiert TiKV-CDC in `pgoutput` v1–v4; ein unmodifiziertes PostgreSQL-19-Replikat kann direkt gegenüber `anydb` ein `CREATE SUBSCRIPTION` ausführen.

Die eingehende Richtung konsumiert ein Standard-Primärsystem, erhält unveränderte TOAST-Spalten und markiert jeden Write, um zu verhindern, dass ausgehendes CDC die Writes zurück zum Primärsystem leitet.

## Outbound

`LsnTsoCodec` ordnet einen TiKV-Commit-Zeitstempel drei PostgreSQL-Positionen zu:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Die Abbildung bildet eine Totalordnung über die unteren 59 Bits des TSO. Beim Start verwerft `assert_commit_ts` Zeitstempel außerhalb des Fensters.

`PrimaryKeepalive.wal_end` überschreitet nicht `(min_unflushed_commit_ts - 1) << 1`; Heartbeats bestätigen niemals Transaktionen, die noch nicht am Replikat angekommen sind.

`ReplHandlerSpi` behandelt `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` und `START_REPLICATION ... LOGICAL`. `systemid` wird auf `hash64(pd_cluster_id, keyspace_id)` gesetzt und gibt die PD-Identität nicht preis.

Die Optionen `streaming`, `two_phase` und `messages` bei `START_REPLICATION` werden unverändert in `StreamSetup` und den Publish-Stream weitergegeben. `streaming` erfordert `proto_version` ≥ 2; `two_phase` erfordert ≥ 3 und dass `two_phase` bei der Slot-Erstellung aktiviert war, andernfalls wird ein Protokollfehler zurückgegeben.

Der Slot-Status wird in `SYS_REPL_SLOT` geschrieben; die Lease-Epoch erhöht sich monoton. Akquirierung, Bestätigung und Freigabe sind allesamt Compare-and-Put-Write-Operationen gegenüber der zuvor gelesenen Zeile, sodass zwei Worker dieselbe Epoch niemals gleichzeitig gewinnen können; ein veralteter Worker erhält `LeaseFenced` und überschreibt keine bereits bestätigte Position. Jeder `StandbyStatusUpdate` ruft PD `SetGCBarrier` mit `confirmed_commit_ts - 1` auf, um eine GC-Barriere einzurichten, identifiziert durch den mit Keyspace-Präfix versehenen Bezeichner `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` speichert clusterweite Einträge für `SNAPSHOT 'export' | 'use' | 'nothing'`, sodass der `tablesync`-Worker auf jedem Core dieselbe `snapshot_ts` lesen kann. Beim Export eines Snapshots wird zusätzlich ein PD-Service-Safe-Point registriert, um zu verhindern, dass der initiale `COPY`-Befehl vor seinem Abschluss per GC freigegeben wird.

## Frame

`ResolvedHeap` fusioniert Datenströme mit `SYS_META_OBJ` / `SYS_DDL_JOB`-Ereignissen zu einer einzigen Sequenz, geordnet nach `(commit_ts, start_ts)`.

- Das `TRUNCATE` von Modus A sendet `Truncate ('T')` mit dem eigenen Commit-Zeitstempel, überträgt die Optionsbits `CASCADE` und `RESTART IDENTITY` der Anweisung, registriert zurückgezogene alte Scopes und unterdrückt den Deferred-Deletion-Key für `old_scope_id`.
- Erweiterungsdatentypen (`i8..u128`, `vector`) senden `Type ('Y')` vor dem ersten `Relation ('R')`, das sie referenziert.
- `Relation` setzt ausschließlich das `0x01`-Primärschlüssel-Flag; `NOT NULL` und Standardwerte werden vom Replikat-Katalog bereitgestellt.
- Ein `OldValue` bei einem Cold-Miss wird bei `commit_ts - 1` abgefragt; fehlt er weiterhin, wird ein Fehler gemeldet—Updates werden niemals als Inserts behandelt.
- v4-Abbruchdatensätze enthalten 24 Byte an `abort_lsn` / `abort_time`.
- Transaktionen werden zeilenweise ausgegeben; die Sendewarteschlange wird zwischen den Zeilen geleert, und ein einzelner Stream puffert maximal 64 MiB (`ReplConfig::max_buffer_len`).

## Eingehend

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

`SslMode` akzeptiert `disable`, `allow`, `prefer`, `require`, `verify-ca` und `verify-full`.

`PgReplSubscriber` führt nacheinander `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, die initiale `COPY` und `START_REPLICATION ... (origin 'none', proto_version '4')` aus. `applied_lsn` liefert die zuletzt persistierte Commit-Position, die der Aufrufer persistieren und nach einer Wiederverbindung an `resume_from` übergeben kann.

`InboundState` wendet empfangene Nachrichten auf `InboundSink` an. `Origin` erfasst die zuletzt bekannte upstream-Quellposition und wird konsumiert; `Message` wird ohne Zustandsänderung konsumiert; `BeginPrepare` öffnet eine Zweiphasen-Transaktion, und `Prepare` delegiert an `InboundSink::prepare`. Wird eine `'u'`-Spalte angetroffen, wird die aktuelle Zeile zuerst aus TiKV gelesen und der ursprüngliche Wert zurückgeschrieben—er wird niemals als `NULL` geschrieben.

Der Persistenz-Hook erhält ebenfalls `session_replication_role = replica`; die Engine versieht jede Transaktion mit `REPL_INBOUND_SOURCE = 1`, die zusammen mit dem ausgehenden `filter_loop` eine bidirektionale Nullschleife bildet.

## Backend-Grenze

`ReplBackend` ist der einzige Speicher-Vertrag. Die Deployment-Ebene implementiert ihn mit einem Keyspace-Client, einem Katalog-Cache und einem PD-Client; `pg/repl` befindet sich unter `pg/server` und hängt ausschließlich von `pg/spi` ab.

`PgReplService` implementiert `ReplHandlerSpi`. Die Verbindung bleibt serverseitig gehalten, wobei SQL- und Replikationsbefehle gemäß den `tablesync`-Anforderungen von PostgreSQL 19 gemischt und geroutet werden.

## Einschränkungen

- Physische Replikationsbefehle (`BASE_BACKUP`, `UPLOAD_MANIFEST`) werden abgelehnt.
- `DELETE` auf Tabellen mit `REPLICA IDENTITY NOTHING` wird abgelehnt: `pgoutput` kann das Schlüssel-Tupel nicht bereitstellen.
- `prefer` versucht zuerst TLS und fällt nur dann auf Klartext zurück, wenn der Server das Upgrade ablehnt; `allow` versucht zuerst Klartext und wiederholt die Verbindung mit TLS, wenn der Server Klartext ablehnt. Authentifizierungsfehler werden nicht erneut versucht.
- Die Engine ist vom Backend entkoppelt; das End-to-End-Testen des TiKV-Adapters mit einem PostgreSQL-19-Container gehört in die Bereitstellungs- und Integrationsschicht.
