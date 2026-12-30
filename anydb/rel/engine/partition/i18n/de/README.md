# anydb_partition

Die deklarative Partitionsschicht von anydb.

`RANGE`, `LIST`, `HASH` und mehrstufige Subpartitionen teilen ein gemeinsames Partitionsverzeichnis. Jede Partition besitzt eine eigene `phys_table_id`; `DROP PARTITION` vernichtet lediglich einen physischen Bereich, die Laufzeit ist unabhängig von der historischen Zeilenanzahl.

Das Partitions-Pruning stützt sich nicht auf den in TiKV noch nicht implementierten `TypePartitionTableScan`: Der Planner schneidet zunächst anhand von Prädikaten ab und expandiert die erfassten Partitionen anschließend in ein `Append` mit begrenzter Parallelität. Die Bereichsrouting ist eine Binärsearch über zusammenhängende Grenzen, das Listen-Routing eine kanonische Tupelsuche, das Hash-Routing eine Modulo-Suche.

Bei partitionenübergreifenden `UPDATE`-Operationen ist der Ein-Phasen-Commit verboten, wenn sich die physischen Quell- und Zieltabellen unterscheiden; stattdessen wird durchgehend eine Percolator-Transaktion verwendet. Das Aktualisieren materialisierter Ansichten und die inkrementelle CDC-Wartung sind in `anydb_ddl` beschrieben.

## Verwendung

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // Wird nur eine Partition erfasst, wird genau ein Scan ausgelöst; werden Zehntausende Partitionen erfasst, überschreitet das Fenster das Budget dennoch nicht.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Schnittstelle

### Partitionsverzeichnis

- `SchemeCfg`, `PartitionScheme::new`: Definiert den Partitionsschlüssel, die Strategie und die Identität der Wurzeltabelle; bei der Konstruktion werden die Breiten der Grenzen, der Typ und Überlappungen geprüft.
- `PartitionMeta`: Partitionsname, logische Tabellen-ID, physische Tabellen-ID, optionale `TierPolicy`-Überschreibung und Lebenszyklusstatus.
- `PartitionDirectory::route`: Führt anhand des Partitionsschlüssels jeder Ebene zum Blatteilknoten; dient für `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: Schneidet anhand von `PartPred` ab und liefert eine in Bereichsreihenfolge sortierte Liste der Blatteilknoten; `Detached`-Partitionen werden automatisch ausgeschlossen.
- `PartitionDirectory::attach`, `create_default`: Scannt vor dem Hinzufügen einer Partition die vorhandenen Zeilen der `DEFAULT`-Partition; bei Treffern an neuen Grenzen oder expliziten Partitionen wird abgelehnt.
- `PartitionDirectory::set_tier_policy`: Überschreibt die tabellenebene Strategie pro Partition; `Hash`-Partitionen lehnen die auf Bereichen basierende automatische Schichtung ab.
- `begin_detach`, `poll_detach`, `drop_partition`: Zwei-Phasen-Ausgliederung; zunächst werden neue Schreibvorgänge abgewiesen und auf das Ablaufen alter Transaktionen in jeder physischen Tabelle unterhalb des Blattes dieser Partition gewartet, dann werden diese physischen Tabellen vernichtet; bei Fehlschlag ist ein erneuter Aufruf möglich.
- `PartitionDirectory::publication_identity`: Ist `publish_via_partition_root` wahr, wird die logische Tabellen-ID der Wurzeltabelle zugeordnet, die physische Tabellen-ID verweist stets auf die Blatteil-Partition.

### Fan-out und geordnetes vorzeitiges Beenden

- `FanoutBudget`: Umschließt das adaptive Fenster von `kv/flow`; `max_in_flight` bestimmt das Parallelitätsmaximum pro Fenster.
- `AppendPlan::execute`: Sendet Scans Fenster für Fenster ab; der Host führt sie innerhalb des Fensters parallel aus. Die Anzahl der Fenster wächst linear mit der Partitionszahl, die Anzahl der gleichzeitig laufenden Scans bleibt jedoch beschränkt.
- `AppendPlan::execute_stream`: Übergibt jede abgeschlossene Seite sofort an den Aufrufer; historische Partitionszeilen werden nicht zwischengespeichert. Gibt der Callback `ControlFlow::Break` zurück, wird sofort gestoppt, es werden keine weiteren Partitionen gescannt, und zu Beginn jedes Fensterrunds wird das Anfragesbudget geprüft.
- `OrderedAppendPlan`: Beginnt `ORDER BY` mit dem vollständigen Bereichs-Partitionsschlüssel und es bleiben keine Filterprädikate, werden die Partitionen in ihrer Reihenfolge gescannt und vorzeitig abgebrochen; bei einer Standard-Partition, einer nicht auf Bereichen basierenden Strategie oder einer nicht ausgerichteten Sortierung wird automatisch auf ein normales `Append` zurückgefallen. Nicht vollstellig konsumierte Kurzseiten gelten als Verstoß des Hosts.

### Zeilenverschiebung über Partitionen hinweg

- `MovePlan`: Quell-/Zielpfad, Partitionsschlüssel beider Ebenen, alte und neue Zeile samt Indexeinträgen sowie eindeutigkeitsbedingungen, die nachgeprüft werden müssen.
- `move_row`: Sperrt die alte Zeile und prüft, ob ihre Werte mit der im Plan vorgesehenen alten Zeile übereinstimmen; löscht die alte Zeile und deren Indizes, validiert die Zielgrenzen und Eindeutigkeitsbedingungen, fügt die neue Zeile und Indizes ein und löst Trigger in der PostgreSQL-Reihenfolge aus: `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` und `RETURNING`; das `BEFORE UPDATE`-Ereignis enthält sowohl OLD- als auch NEW-Werte. Weichen die gesperrten Werte ab, wird `40001` zurückgegeben, um das Verschieben bereits konkurrenzmodifizierter Zeilen zu verhindern.
- Unterscheiden sich die physischen Quell- und Zieltabellen, ist `MoveTxnReq::forbid_one_pc` stets wahr; meldet das Backend dennoch einen Ein-Phasen-Commit, wird ein Fehler ausgegeben.
- `MoveHost`: Die `!Send`-Host-Instanz, die innerhalb der Transaktion sperrt, Zeilen und Indizes liest und schreibt, Eindeutigkeiten prüft und Trigger auslöst.
