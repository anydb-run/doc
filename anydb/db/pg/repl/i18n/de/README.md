# anydb_pg_repl

Bidirektionale logische Replikation zwischen Standard-PostgreSQL 19 und TiKV.

In Ausgeherichtung wird TiKV CDC in `pgoutput` v1–v4 umgewandelt. Unmodifizierte PostgreSQL-19-Replika können direkt auf `anydb` ein `CREATE SUBSCRIPTION` ausführen.

In Eingangerichtung werden Standard-Primärinstanzen konsumiert, unveränderte TOAST-Spalten bleiben erhalten und jeder Schreibvorgang wird markiert, damit ausgehendes CDC die Schreibvorgänge nicht zum Primärreplika zurücksendet.

## Ausgeherichtung

`LsnTsoCodec` bildet einen TiKV-Commit-Zeitstempel auf drei PostgreSQL-Positionen ab:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Diese Abbildung bildet auf den unteren 59 Bits des TSO eine Totalordnung. Beim Start werden mit `assert_commit_ts` Zeitstempel außerhalb des Fensters abgelehnt.

`PrimaryKeepalive.wal_end` überschreitet nicht `(min_unflushed_commit_ts - 1) << 1`; Heartbeats bestätigen keine Transaktionen, die noch nicht das Replika erreicht haben.

`ReplHandlerSpi` verarbeitet `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` und `START_REPLICATION ... LOGICAL`. `systemid` ergibt sich aus `hash64(pd_cluster_id, keyspace_id)`, sodass PD-Identifikatoren nicht offengelegt werden.

Die Optionen `streaming`, `two_phase` und `messages` von `START_REPLICATION` werden unverändert in `StreamSetup` und den Veröffentlichungsstrom übernommen. `streaming` erfordert `proto_version` mindestens 2, `two_phase` mindestens 3 sowie die bei der Slot-Erstellung aktivierte Option `two_phase`; andernfalls wird ein Protokollfehler zurückgegeben.

Der Slot-Zustand wird in `SYS_REPL_SLOT` geschrieben; die Lease-Epoche ist monoton steigend. Erwerb, Bestätigung und Freigabe erfolgen jeweils als Compare-and-Put auf die bereits gelesene Zeile. Zwei Worker können niemals dieselbe Epoche gewinnen; der ältere Worker erhält `LeaseFenced` und überschreibt keine bereits bestätigte Position. Jedes `StandbyStatusUpdate` ruft mit `confirmed_commit_ts - 1` `SetGCBarrier` bei PD auf, um eine GC-Barriere einzurichten, gekennzeichnet als `anydb_ks{id}_slot_{id}` mit Keyspace-Präfix.

`SYS_REPL_SNAPSHOT` speichert auf Clusterebene Einträge für `SNAPSHOT 'export' | 'use' | 'nothing'`; jeder `tablesync`-Worker auf beliebigem Kern kann denselben `snapshot_ts` lesen. Beim Snapshot-Export wird zusätzlich ein PD-Dienst-Sicherheitspunkt registriert, um ein GC-Bereinigen vor Abschluss des initialen `COPY` zu verhindern.

## Frames

`ResolvedHeap` führt Datenströme und Ereignisse aus `SYS_META_OBJ` / `SYS_DDL_JOB` nach `(commit_ts, start_ts)` zu einer einzigen sequenziellen Abfolge zusammen.

- Ein `TRUNCATE` im Modus A sendet zum eigenen Commit-Zeitstempel `Truncate ('T')` mit den Optionsbits `CASCADE` und `RESTART IDENTITY` der Anweisung, registriert die außer Kraft gesetzten alten Gültigkeitsbereiche und blockiert die verzögerten Löschschlüssel von `old_scope_id`.
- Erweiterte Typen (`i8..u128`, `vector`) werden vor der ersten sie referenzierenden `Relation ('R')` als `Type ('Y')` gesendet.
- `Relation` setzt ausschließlich das Primärschlüssel-Flag `0x01`; `NOT NULL` und Standardwerte werden vom Replika-Katalog bereitgestellt.
- Bei einem kalt fehlenden `OldValue` erfolgt eine Rückabfrage bei `commit_ts - 1`; bleibt der Wert weiterhin aus, wird ein Fehler ausgelöst. Aktualisierungen werden niemals als Einfügungen behandelt.
- Abbruchaufzeichnungen in v4 tragen ein 24-Byte-feld `abort_lsn` / `abort_time`.
- Transaktionen werden zeilenweise erzeugt; zwischen den Zeilen wird die Sendewarteschlange geleert. Ein einzelner Strom puffert maximal 64 MiB (`ReplConfig::max_buffer_len`).

## Eingangerichtung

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

`PgReplSubscriber` führt nacheinander `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, den initialen `COPY` und `START_REPLICATION ... (origin 'none', proto_version '4')` aus. `applied_lsn` liefert die zuletzt persistent geschriebene Commit-Position; der Aufrufer kann diese persistieren und nach einer erneuten Verbindung an `resume_from` übergeben.

`InboundState` wendet empfangene Nachrichten auf `InboundSink` an. `Origin` erfasst die neueste Position des Quellreplika und wird konsumiert; `Message` wird konsumiert, ändert aber den Zustand nicht; `BeginPrepare` leitet eine Zweiphasentransaktion ein, die anschließend an `InboundSink::prepare` übergeben wird. Bei einer Spalte vom Typ `'u'` wird zunächst die aktuelle Zeile aus TiKV gelesen und der ursprüngliche Wert zurückgeschrieben; niemals wird `NULL` geschrieben.

Der Persistierung-Hook erhält gleichzeitig `session_replication_role = replica`; die Engine markiert jede Transaktion mit `REPL_INBOUND_SOURCE = 1`, was zusammen mit dem ausgehenden `filter_loop` eine bidirektionale Schleife ohne Rückkopplung ergibt.

## Backend-Grenze

`ReplBackend` ist der einzige Speicher-Vertrag. Die Bereitstellungsebene implementiert ihn über Keyspace-Clients, einen Katalog-Cache und einen PD-Client; `pg/repl` liegt unterhalb von `pg/server` und hängt ausschließlich von `pg/spi` ab.

`PgReplService` implementiert `ReplHandlerSpi`. Die Verbindung verbleibt serverseitig; sie leitet SQL- und Replikationsbefehle gemäß den Anforderungen von PostgreSQL 19 `tablesync` gemischt weiter.

## Einschränkungen

- Physische Kopieranweisungen (`BASE_BACKUP`, `UPLOAD_MANIFEST`) werden abgelehnt.
- `DELETE`-Operationen auf Tabellen mit `REPLICA IDENTITY NOTHING` werden abgelehnt: `pgoutput` kann keine Schlüsseltupel bereitstellen.
- `prefer` verwendet zunächst TLS und fällt nur dann auf Klartext zurück, wenn der Server ein Upgrade ablehnt; `allow` verwendet zunächst Klartext und versucht bei Ablehnung durch den Server einen erneuten Versuch mit TLS. Bei Authentifizierungsfehlern wird kein erneuter Versuch unternommen.
- Engine und Backend sind entkoppelt; End-to-End-Tests des TiKV-Adapters mit einem PostgreSQL-19-Container gehören zur Bereitstellungs- und Integrationsebene.
