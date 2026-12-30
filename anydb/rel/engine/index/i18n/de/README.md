# anydb_index

Sekundärindizes, Clustering-Werte, Vektorindizes und Online-Backfill von anydb.

Die Schlüssel-Wert-Kodierung ist strikt mit TiKV 9 `IndexScanExecutor` abgestimmt: Eindeutige Cluster-Indizes schreiben in `IndexValueForClusteredIndexVersion1`, normale Indizes hängen das Handle ans Schlüsselende an; die PostgreSQL-Semantik von `NULLS DISTINCT` und `NULLS NOT DISTINCT` ist jeweils definiert. Teilindizes und Ausdrucksindizes werden vor dem Schreiben lokal ausgewertet, `INCLUDE`-Überlagerungsspalten werden als lokale Werte gespeichert und von `KvScan` dekodiert, ohne an TiKV weitergereicht zu werden.

Vektorindizes stellen eine KV-Adjaszenzstruktur und ein `VectorFloat32`-Binär-Layout bereit, partitioniert nach Mode A über `[0x04, scope]`, und unterstützen L2-, Kosinus- und Skalarprodukt-Suche. Der Online-Indexaufbau verwendet den Zustandsautomaten `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; nur `Public` ist für den Optimierer sichtbar.

## Verwendung

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // Dekodiert auf Schlüsselspalten, INCLUDE-Spalten und Handle, ohne Tabellensuche.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Schnittstelle

### Schlüssel und Werte

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` fest acht Bytes; `Common` (einschließlich aller Mode-A-Tabellen) verwendet einen versionierten Kopf `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: Legt je nach `UNIQUE NULLS [NOT] DISTINCT` fest, ob Handle und Wertmarkierung angehängt werden; `IndexSpec::key_of` kodiert nur den Schlüssel und wird von Löschen und Überlagerungsindizes wiederverwendet.
- `IndexSpec` cached beim ersten Gebrauch den gemeinsamen Schlüsselpräfix; nachfolgende Einträge und Dekodierungen validieren das Layout nicht erneut.
- `IndexSpec::decode`: Stellt Schlüsselspalten, `INCLUDE`-Spalten und Handle wieder her.
- `supports_tikv_index_pushdown`: Gibt `false` zurück, wenn `INCLUDE`-Spalten vorhanden sind.

### Teilindizes und Ausdrucksindizes

- `ExprPlan`: Wird von `compile_expr` aus Bytes im Katalog kompiliert und nutzt die flache IR-Auswertung von `anydb_expr`.
- `Maintainer::on_update`: Ändert sich der Prädikat zwischen `false/NULL <-> true`, werden nur die entsprechenden Einträge hinzugefügt oder entfernt.

### Vektorindizes

- `KvHnsw`: Schlüsselintervalle für Adjaszenz-, Vektor-, Tombstone- und zusammenzuführende-Queue-Zeilen; der Mode-A-Scope isoliert diese von Natur aus.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: Schreiben, Zusammenführen, Tombstone und Suche; die Suche ergänzt auf spärlichen Graphen per begrenzter Nachbarschaft und degeneriert nicht zu einem Vollvektorscan.
- `KvHnswIndex::with_logical_prefix`: Ersetzt den physischen Tabellenpräfix des SQL durch den logischen Präfix des Aufrufer, damit nicht-SQL-Engines wie Valkey Search dieselbe Implementierung in eigenständigen Organisations- und Reclaimedomänen gemeinsam nutzen können.
- `KvHnswIndex::with_hnsw_params`: Legt `M` und `EF_CONSTRUCTION` fest, die beim ersten Schreiben der Konfigurationszeile verwendet werden.
- `UpperLayerCache`: Nur-Lese-Cache für Adjaszenzzeilen auf Basis von `BoundedLru`; bei Treffer werden keine zusätzlichen Tombstone-Zeilen gelesen, das Zusammenführen invalidiert nur die überschriebenen Schlüssel.

### Online-Backfill

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: Entscheidet je nach Zustand, ob Schreiben und Löschen aufrechterhalten werden.
- `write_reorg_batch`: Schreibt in einer TiKV-Transaktion eine begrenzte Anzahl historischer Einträge; wenn Ein-Phasen-Commit `one_pc_commit_ts` zurückgibt, wird direkt beendet, ohne `Commit` nachzusenden. Zwei-Phasen-Commit nimmt den größeren Wert aus `min_commit_ts` und `tso`; bei Commit-Fehlschlag wird bestrebt, die Sperren zurückzurollen. `NULLS DISTINCT`-Degradierungseinträge tragen kein `Assertion::NotExist` mehr an, wiederholtes Backfill führt nicht zu falschen Eindeutigkeitskonflikten.
