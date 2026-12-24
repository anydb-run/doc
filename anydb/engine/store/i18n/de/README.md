# anydb_store

Zeilenspeicherung und Transaktionsrouting in anydb.

Zeilendaten werden nach TiKV Row Format v2 kodiert und mit einer CRC32-Prüfsumme versehen; `values` enthält das enttagte v2-Lastsegment (Ganzzahlen in minimaler Breite Little-Endian, Gleitkommazahlen in einer 8-Byte-vergleichbaren Kodierung, Texte und Vektoren als Rohbytes), abgestimmt auf TiKVs `write_v2_as_datum`; die Prüfsummenbytes werden gemäß der `i64_le`-, `u64_le`- bzw. `u32_le(len) || raw`-Konvention von `encode_for_checksum` berechnet. Die Prüfsumme wird direkt über den Rohlast-Ausschnitt neu berechnet; eine Teilspaltenprojektion decodiert oder kopiert keine nicht angeforderten Spalten. Beim Lesen wird nach der Spaltenmaske projiziert, fehlende Spalten nehmen automatisch `ColumnMeta::default_val` an, daher ist `ADD COLUMN DEFAULT <KONSTANTE>` ohne Neuschreiben bestehender Zeilen möglich.

Bei den gemeinsam genutzten Tabellen von Mode A tragen alle Lese- und Schreibschlüssel ein `_scope_id`; das Scan-Intervall ist auf `[0x04 || scope, 0x04 || (scope + 1))` eingeschränkt, sodass kein Kreuzlesen zwischen Organisationen auftreten kann.

Die Transaktionsschicht steuert einheitlich die drei Moden – pessimistisch, optimistisch und Pipeline: Einzel-Schlüssel-Pointlocks verwenden `WakeUpModeForceLock`, Mehrschlüssel-Batchlocks verwenden `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` werden auf TiKV-9-Shared-Locks abgebildet, `FOR UPDATE` / `FOR NO KEY UPDATE` auf Exklusivlocks, jeweils mit Unterstützung von `NOWAIT` und `SKIP LOCKED`.

`READ COMMITTED` aktiviert standardmäßig `RcCheckTs`: Konflikte werden innerhalb des `TimeoutBudget` begrenzt neu versucht; paginierte Scans öffnen bei Aktualisierung des Zeitstempels den gesamten Scan neu, um zu verhindern, dass dieselbe Abfrage über Seiten hinweg unterschiedliche Snapshots sieht.

`SAVEPOINT` speichert in der lokalen Overlay-Schicht auf einer Tiefe die Schreibvorgänge, `NOTIFY`-Einträge und die Lockstärke jedes Schlüssels; das Zurückrollen einer Untertransaktion gibt nur in der eigenen Schicht neu hinzugefügte Zeilenlocks frei. Wenn die eigene Schicht ein äußeres Shared-Lock zu einem Exklusivlock hochgestuft hat, senkt der Rollback es wieder auf Shared-Lock ab, während das äußere Lock unverändert bleibt. Locks, die freigegeben werden, werden über eine Hashtabelle dedupliziert; die Rollback-Kosten skalieren linear mit der Anzahl der Locks in der eigenen Schicht.

`SERIALIZABLE` prüft über `Mutation::Lock` auf Point-Read-Schlüssel und die tabellebene `SYS_SSI_EPOCH`-Versionszeile und lehnt bei Commit parallele Write-Skew-Szenarien ab, wobei `40001` zurückgegeben wird. Read-Set-Locks und Epoch-Zeilen-Prewrites tragen beide `DoConstraintCheck`, um zu verhindern, dass TiKV 9 die Versionskonfliktprüfung überspringt. Bei direktem Aufruf von `SqlTxn::scan*` werden Epochen nach Intervall-Präfix registriert: Da unsigned- oder Shared-Handle-Primärschlüssel und Mode-A-Scopes bytegleich nicht unterscheidbar sind, werden sowohl die scopefreie als auch die kandidatenscope-Epoche registriert, um zu verhindern, dass Mode-B-Scans tabellebene Phantom-Lesevorgänge übersehen. Die Epoche einer Tabelle bzw. eines Scopes wird nur einmal gelesen.

## Verwendung

Das folgende Beispiel aktiviert das `mock`-Feature und steuert direkt eine in-Process-Simulations-Cluster:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Schreibvorgänge verbleiben in der lokalen Overlay-Schicht und gelangen erst beim Commit in TiKV.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Schnittstellen

### Zeilen-Speicher

- `TableStore::new`: Bindet Tabellendescription und Primärschlüsselspalten; validiert physikalische Tabellennr. und Mode-A-Scope.
- `TableStore::row_key`, `row_range`: Scope-basierte Zeilenschlüssel und -intervalle.
- `TableStore::get`, `batch_get`, `scan`: Lesen nach Spaltenmaske, fehlende Spalten werden mit dem Katalog-Defaultwert aufgefüllt; `batch_get` prüft zuerst die Transaktions-Overlay-Schicht, verbleibende Schlüssel werden zu einem einzelnen Snapshot-Batch-Lesezugriff gebündelt, bereitgestellt für `BatchPointGet` und `IndexLookUp`-Back-to-Table.
- `TableStore::scan_index`: Scan von Sekundärindizes; unter `SERIALIZABLE` wird gleichzeitig die tabellebene Prädikatsversion registriert. Schlüsselintervalle wandeln `Included` / `Excluded`-Endpunkte in halboffene Scan-Grenzen um.
- `TableStore::put_row`, `insert`, `update`, `delete`: Schreibvorgänge und Sekundärindex-Wartung; `put_row` pflegt keine Indizes; lehnt die `tier_policy` Schreiben ab, wird `Error::ReadOnlyTier` (`25006`) zurückgegeben. `insert` hängt für den Primärzeilenschlüssel und Nicht-Degraded-`NULL`-Unique-Index-Schlüssel `Assertion::NotExist` an; doppelte Einschiebungen werden vom Pre-Write abgelehnt. Löschen und Aktualisieren wiederverwenden die bereits gelesene Rohzeilenlänge; Löschen dekodiert nur Schlüssel und für den Prädikat benötigte Spalten; bei covering-Index-Löschungen wird der Schlüssel ausschließlich über `IndexSpec::key_of` konstruiert, daher müssen `INCLUDE`-Spalten nicht in die Löschprojektio
- `TableStore::prepare_backfill`: Erzeugt eine wiederverwendbare Index-Spezifikation für den Online-Indexaufbau, die DDL-Backfill zeilenweise wiederverwendet.
- `encode_row`, `decode_row`: Row-v2-Kodierung und -Dekodierung; Lastsegment entaggt; `decode_row` berechnet die CRC32 gemäß TiKV-Konvention über das Rohlastsegment neu.

### Transaktionen

- `SqlTxn::begin_mock`, `begin_tikv`: Erstellen einer Transaktion; `SqlTxnCfg` legt Isolation Level, Konkurranzmodus, `txn_source` und Timeouts- budget fest. `begin_mock` wird nur kompiliert, wenn das `mock`-Feature aktiviert ist; Produktionsbuilds integrieren standardmäßig keine In-Process-Simulations-Cluster.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: Point-Reads prüfen zuerst die Overlay-Schicht, dann das TiKV-Snapshot; `batch_get` leitet nur Schlüssel, die in der Overlay-Schicht nicht vorliegen, in einen einzelnen Batch-Snapshot-Lesezugriff; Scans lesen paginiert und vereinigen lokale Schreibvorgänge, lokale Löschungen verringern das Ergebnis nicht unterhalb `limit`; Bereichsscans nach Pipeline-Flush werden als nicht unterstützt zurückgegeben.
- `SqlTxn::lock_key_li`, `get_for_update`: Verriegelung gemäß `LockStrength` und `LockWait`; `NoWait` gibt `55P03` zurück, `SkipLocked` überspringt kollidierende Schlüssel.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: Untertransaktions-Schreibvorgänge und Notify-Puffer; auf Basis-Tiefe wird kein Undo-Log für übergeordnete Overlay-Ebenen aufgezeichnet; `RELEASE` und `ROLLBACK TO` entfernen den Untertransaktions-Log direkt und fügen ihn in die Elternebene ein, ohne pro Schlüssel zu klonen.
- `SqlTxn::flush_chunk`: nur, wenn weder pessimistische Sperren noch Savepoints vorhanden sind, wird das Pipeline-Flushing aktiviert; nach dem Flushing wird `ROLLBACK TO SAVEPOINT` abgelehnt.
- `SqlTxn::commit`, `rollback`: Vor dem Commit wird eine SSI-Prüfung ausgeführt, bei einem Rollback werden alle Sperren sofort freigegeben. Im echten TiKV wird ein punktweises Leseset auf Basis von `RcCheckTs` auf `start_ts` verwendet, um gleichzeitige Commits in einem Durchgang zu erkennen, ohne zusätzlich einen PD-Zeitstempel anzufordern; der Emulator fragt die lokale Versionstabelle ab.
- `SqlTxn::attach_schema_validator`: hängt den lokalen Lease-Nachweis des Knotens an; ist der Lease gültig und die Version konsistent, überspringt der Commit die Verzeichnislesung; bei Ablauf oder Versionseinweichung wird auf die autoritative Verzeichnis-Barriereprüfung zurückgefallen.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: zeichnet `UsageDelta` (Zeilen-Bytes, Index-Bytes, geschriebene Zeilen) entsprechend der Savepoint-Tiefe auf; `RELEASE` fasst zusammen, `ROLLBACK TO` verwirft, nur in `TxnOutcome.usage` bei `COMMIT` wird zusammengeklappt.

### Zustand und Fehler

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; nach einem Fehler ist nur ein Rollback zulässig, Fehlercode `25P02`.
- `Error::sqlstate`: `40001` Serialisierungsfehler, `55P03` Sperre nicht verfügbar, `57014` Anweisungszeitüberschreitung, `25P04` Transaktionszeitüberschreitung, `25P03` Inaktivitätszeitüberschreitung in der Transaktion, `25006` Read-Only-Schichtung, `0A000` nicht unterstützt; verpackte Verzeichnis- und Indexfehler behalten ihren eigenen SQLSTATE bei und stimmen mit `to_pg_diag().sqlstate` überein.
