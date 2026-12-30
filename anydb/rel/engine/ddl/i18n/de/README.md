# anydb_ddl

Die Online-DDL- und materialisierte-Ansicht-Refresh-Ebene von anydb.

`DdlJob` wird über `hash64(org_id)` auf mehrere Shards von `SYS_DDL_JOB` verteilt; `CREATE`, `ALTER` und `DROP` verschiedener Organisationen nutzen jeweils eigene Keys – es gibt weder Globallocks noch Hot Rows.

`TRUNCATE` und `DROP TABLE` tauschen ausschließlich in einer einzigen Katalogtransaktion die physische Tabellen-ID oder den Scope, entfernen die Tabellendefinition und schreiben die alten Zeilenbereiche sowie sämtliche Indexbereiche in die GC-Queue. Die Bereichsdestruktion wird vom `GcCoordinator` pro Keyspace gesteuert: `unsafe_destroy_range` wird erst aufgerufen, wenn sowohl der GC-Safepoint der PD-API v2 als auch der Service-Safepoint `drop_ts` überschritten haben, sodass die Frontend-Latenz unabhängig von der Tabellengröße bleibt.

`CREATE INDEX` wird in vier Phasen über `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` vorangetrieben: Ab `WriteOnly` werden neue Schreibvorgänge im Index fortgeführt, während `WriteReorg` werden die bestehenden Zeilen in begrenzten Transaktionen nachgetragen; nur `Public` ist für den Optimierer sichtbar, und der Fortschritt jeder Phase wird in `SYS_DDL_JOB` protokolliert.

`ADD COLUMN DEFAULT <Konstante>` aktualisiert lediglich `ColumnMeta::default_val` und inkrementiert `table_version`; die Leseseite füllt die Spalte mit dem Standardwert auf, ohne einen Scan auszulösen. Flüchtige Standardwerte wie `random()` oder Sequenzen werden stattdessen in begrenzten Batches nachgetragen.

`ALTER TABLE` schreibt ausschließlich die Katalogbeschreibung und die OID-Zuordnung neu; eine Änderung der physischen Tabellen-ID oder des Scopes ist untersagt. Eine Änderung der physischen Identität erfordert zwingend `TRUNCATE`.

Tabellen im Modus A mit geteilter Region nutzen `StaleRead(target_ts)` mit transaktionaler Differenz-Zurückschreibung, ohne die Region einzufrieren. Ein Region-Flashback wird nur für dedizierte physische Tabellen aufgerufen, sofern eine Admin-Autorisierung vorliegt und `target_ts >= gc_safe_point` gilt.

Materialisierte Ansichten unterstützen einen atomaren Tabellenaustausch für den Voll-Refresh sowie einen konkurrenten Refresh über einen Outer Join auf den eindeutigen Schlüssel. Der konkurrente Refresh liest beide Snapshots seitenweise über den eindeutigen Schlüssel, committed die minimale Differenz in begrenzten Transaktionen und lädt keinen der Snapshots vollständig in den Speicher. Die inkrementelle CDC-Pflege akzeptiert ausschließlich algebraisch pflegbare Abfragen und nutzt die `SYS_IVM_LEASE`-Single-Writer-Lease, um mehrknotige Refreshes abzugrenzen.

Alle Katalogschreibvorgänge werden in derselben Transaktion wie ihr `commit_ts` committet; strukturelle Änderungen und DML, die von CDC beobachtet werden, sind strikt nach Commit-Reihenfolge geordnet.

## Verwendung

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // DDL derselben Organisation werden seriell ausgeführt; andere Shards bleiben unberührt.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Schnittstelle

### Shard-Queue

- `DdlQueue::new`, `shard_of`: Verteilung auf einen festen Shard per Organisation-Hash.
- `DdlQueue::submit`, `next`, `pending`, `complete`: Einreichen, Lesen und Löschen von Aufgaben innerhalb eines Shards.
- `DdlQueue::try_lease`: Leasing eines einzelnen Shards; verschiedene Shards können gleichzeitig gemietet werden.

### Tabellenaufbau und -recycling

- `DdlExecutor::truncate_table`: Im Modus B wird eine neue physische Tabellen-ID vergeben, im Modus A der Scope vorangetrieben; es wird die GC-Aufgabe für den alten Bereich zurückgegeben.
- `DdlExecutor::drop_table`: Entfernt die Tabellendefinition und die OID-Zuordnung und registriert sämtliche Bereiche.
- `DdlExecutor::alter_table`: Inkrementiert die Tabellenversion und schreibt die Definition sowie die OID-Zuordnung atomar neu; Änderungen der physischen Identität werden abgewiesen.
- `DdlExecutor::create_index`: Erzeugt den Index online und liefert die finale Definition, die nachgetragene Zeilenzahl, die `job_id` und den Shard zurück; bei einem Fehler wird die Aufgabe als `Failed` markiert, bereits committete Phasen können fortgesetzt werden.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` und `TRUNCATE` nullen bei Commit den logischen Byte-Zähler der betroffenen Tabelle; die Abrechnung muss nicht auf einen Drift-Abgleich warten.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: Bereiche werden erst gelöscht, nachdem der Safepoint `drop_ts` überschritten hat.
- `GcQueue::acquire_lease`: Erwerb oder Verlängerung der Lease über einen Compare-and-Write auf der Katalogzeile; bei parallelem Wettbewerb ist nur ein Kern erfolgreich, abgelaufene Leases werden per höherer `lease_epoch` abgegrenzt.
- `prefix_next`, `table_range`: Overflowfreie Bereichsobergrenze; bei `i64::MAX` endet sie auf `b'u'`.

### Spalten und Wiederherstellung

- `DdlExecutor::add_column`: Konstante Standardwerte werden direkt in den Katalog geschrieben; flüchtige Standardwerte liefern eine `BackfillJob`.
- `DdlExecutor::run_backfill`: Zerlegt Scan-Aufgaben entlang des lokalen Region-Caches, schreibt bestehende Zeilen batchweise neu; die Anfragen tragen die Quellen `not_fill_cache` und `internal_ddl`, bei Schreibkonflikten wird die Batchgröße verkleinert und wiederholt, zwischen Iterationen wird kooperativ der Scheduler abgeben, und insgesamt wird der Vorgang durch ein `TimeoutBudget` begrenzt.
- `DdlExecutor::flashback_shared`: `StaleRead`-Scan mit Differenz-Zurückschreibung; Zeilen und sämtliche sekundären Indexe werden in derselben Transaktion wiederhergestellt, die Region wird nicht eingefroren.
- `DdlExecutor::flashback_isolated`: Ruft nach Validierung der Admin-Autorisierung und des Safepoints `RegionFlashbackHook` auf.
- `load_table`: Liest die neueste Tabellendefinition per Katalogobjektschlüssel.

### Materialisierte Ansichten und inkrementelle Pflege

- `MatView`: Ansichtskennung, Name, sichtbare physische Tabelle, monotone Refresh-Generation, Füllstatus und Liste der Kandidaten-Eindeutigkeitsindizes; `MatView::new` erzeugt eine gefüllte Ansicht, `MatView::new_without_data` eine ungefüllte.
- `UniqueIndex`, `UniqueIndexSpec`: Beschreibung des Eindeutigkeitsindex, der für den konkurrenten Refresh erforderlich ist; nur gültige, nicht teilweise, nicht verzögerte, nicht expressionelle einfache Spalten-Eindeutigkeitsindizes eignen sich zur Differenzerkennung.
- `validate_concurrent`: Lehnt einen konkurrenten Refresh ab, wenn die Ansicht nicht gefüllt ist oder ein geeigneter Eindeutigkeitsindex fehlt; liefert `55000` zurück.
- `refresh_full`: Tauscht `phys_table_id` atomar aus, übergibt den Bereich der alten Tabelle an den `DestroyHost` zum verzögerten Recycling und inkrementiert die Refresh-Generation.
- `refresh_concurrently`: liest neue und alte Snapshots über Paginierung anhand des eindeutigen Schlüssels aus und reicht die minimale Differenz in einer begrenzten Transaktion ein; `begin_refresh` belegt zuerst die ansichtsbezogene Aktualisierungsbarriere, die zweite parallele Aktualisierung erhält unmittelbar `RefreshEpochChanged`, und bei einem Fehler auf halbem Weg wird die Barriere freigegeben und die Ansicht für einen vollständigen Neuladevorgang markiert, damit die sichtbare Tabelle nicht in einem unmarkierten halbaktualisierten Zustand verbleibt.
- `MatViewHost`: Hostrolle für den Tabellentausch, den gemeinsamen Lesezeitstempel, den paginierten Snapshotscan, die Differenzanwendung in einer einzelnen Transaktion sowie die Belegung und die Freigabe bei einem Fehlschlag der Aktualisierungsbarriere; bei der Differenzanwendung müssen `expected_phys_table_id` und `expected_refresh_epoch` validiert werden.
- `ViewShape`, `action_for`: bestimmen, ob eine Abfrage inkrementell gewartet werden kann; Filterprojektionen auf einer einzelnen Tabelle, begrenzte innere Joins anhand von Primär- und Fremdschlüsseln sowie `COUNT`/`SUM`/`AVG` erzeugen `Delta`, in allen anderen Fällen wird auf eine vollständige Aktualisierung zurückgegriffen.
- `ivm_lease_key`: Die Leases für die inkrementelle Wartung befinden sich in `SYS_IVM_LEASE`; der Schlüssel besteht aus Organisation, Datenbank und Ansicht.
- `acquire`, `renew`, `mark_applied` und `release`: pflegen die Leases per Compare-and-Write; `acquire` lehnt den Null-Eigner-Sentinel ab (gibt `22023` zurück), abgelaufene Leases werden mit einem höheren Epoch-Wert übernommen, und der bisherige Schreiber wird beim nächsten Schreibzugriff durch einen Fence blockiert.
