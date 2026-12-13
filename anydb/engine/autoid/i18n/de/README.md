# anydb_autoid

Adaptive Zuweisung selbstinkrementierender IDs in anydb mit begrenztem Speicherfenster.

Jede Sequenz hält im Speicher einen bereits abgerufenen ID-Bereich vor. Bei normalen Einfügungen wird TiKV nicht mehr aufgerufen; erst wenn das Fenster erschöpft ist, wird der nächste Abschnitt per bedingtem Update angefordert. Die Schrittweite startet bei 8 und verdoppelt sich, wenn sie innerhalb von 1 Minute erschöpft wird. Nach einem Idle-Timeout wird sie an die tatsächliche Nutzung angepasst verkleinert. So bleiben Batch-Einfügungen mit wenigen RPCs verbunden, und Lücken nach Neustart oder Verdrängung werden auf ein Minimum reduziert.

Die Fenster werden in einem LRU mit fester Kapazität gespeichert. Pro Kern bleiben maximal `65536` Sequenzen dauerhaft im Speicher, sodass ein wachsende Anzahl von Mandanten den Heap-Speicher nicht ansteigen lässt.

## Verwendung

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Beim erneuten Versuch nach einem Konflikt wird die zuletzt nicht verbrauchte ID am Ursprungsort wiederverwendet, ohne Lücken zu hinterlassen.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Bei mehrzeiligen INSERT-Anweisungen wird in einem Durchgang ein zusammenhängender Bereich angefordert.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` wird vom Aufrufer übergeben, damit Tests die TTL-Grenzen präzise steuern können; in der Produktionsumgebung wird eine monotone Millisekunden-Uhr verwendet.

## Schnittstellen

### Fenster und Schrittweite

- `AutoIdKey`: Wird über `AutoIdKey::system(kind, tenant_id, db_id)` oder `AutoIdKey::column(tenant_id, db_id, table_id, col_id)` konstruiert. Bei Spaltensequenzen werden die 31-Bit-Tabellennummer und die 32-Bit-Spaltennummer in `seq_id` kodiert; das Systemkennzeichnungsfeld wird über das höchstwertige Bit markiert. `from_raw(tenant_id, db_id, seq_id)` rekonstruiert aus dem aus `SYS_AUTOID` dekodierten Tripel denselben Schlüssel.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` entsprechen SQL-Sequenzen; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` entsprechen den clusterweiten Kennzeichnungsbereichen.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Beim Kaltstart gilt `step = 8`; wird das Fenster innerhalb der TTL erschöpft, so wird `step = (step * 2).min(max_step)` gesetzt.
- Läuft die TTL ab, ohne dass das Fenster erschöpft ist, werden die verbleibenden IDs verworfen: Nicht verbrauchte oder länger als zwei TTLs inaktive Fenster werden auf 8 zurückgesetzt; ist mehr als die Hälfte bereits verbraucht, bleibt die ursprüngliche Schrittweite erhalten, um Oszillationen um den Schwellenwert zu vermeiden; andernfalls wird die Schrittweite um eine Stufe entsprechend `used.next_power_of_two()` verkleinert.
- Jede Zuweisung wird auf `type_max - current` begrenzt und überschreitet die Obergrenze des Spaltentyps niemals; bei tatsächlicher Erschöpfung wird `AutoIdErr::Overflow` zurückgegeben, mit dem SQLSTATE `22003`.

### Begrenzter Cache

- `BoundedAutoIdCache`: Verwendet `hio_slab::Slab`-Slots, eine intrusive doppelt verkettete Liste mit `u32`-Elementen sowie einen `ihash::HashMap`-Index; Treffer, Einfügungen und Auslagerungen laufen jeweils in O(1) ab.
- Es wird `hio::try_register_reclaim` registriert, sodass bei Speicherdruck auf die halbe Kapazität reduziert wird; `reclaim(target_cnt)` ermöglicht eine aktive Reduktion.
- `sweep_expired(now_ms)` bereinigt inaktive Fenster; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` werden für DROP und Remote-DDL-Invaliderungen verwendet; `clear()` leert den gesamten Cache.
- Gleichzeitige Zuweisungen desselben häufig verwendeten Schlüssels werden über einen lokalen `SingleFlight` zu einem einzigen Speicher-RPC zusammengefasst; wartende Aufrufer teilen sich das neue Fenster.

### Batch-Verarbeitung und Lebenszyklus

- `alloc_batch(key, kind, count, now_ms)`: Reicht der verbleibende Platz im Cache aus, wird der Bereich direkt aufgeteilt. Andernfalls wird in einem Durchgang `step.max(count.next_power_of_two()).max(count)` angefordert, um einen zusammenhängenden und streng ansteigenden Bereich zu gewährleisten. Reicht der verbleibende Spielraum des Typs nicht aus, wird `Overflow` zurückgegeben, während die im Cache verbleibenden IDs für Einzelzuweisungen erhalten bleiben.
- `try_rollback_last(key, allocated_id)`: Setzt `next` nur dann zurück, wenn diese ID noch der zuletzt übergebene Wert im lokalen Fenster ist. Dient dem Wiederholungsversuch bei `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: Erhöht die Speicher-Wasserlinie monoton und synchronisiert das lokale Fenster mit der zurückgegebenen Wasserlinie. Nach expliziten `INSERT`, `setval` oder `RESTART` kommt es zu keinen Kollisionen. Das Ende des lokalen Fensters wird entsprechend der Wasserlinie angehoben; sobald die Obergrenze des Typs erreicht ist, werden keine unnötigen Speicheranfragen mehr gestellt.

### Speicherung

- Der Schlüssel lautet `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: Liest und schreibt auf `SYS_AUTOID` mit derselben `start_ts`. Fehlt die Zeile, wird `Assertion::NotExist` verwendet; bei vorhandener Zeile `Assertion::Exist`. Bei Konflikten erfolgt ein erneuter Versuch mit einer begrenzten Jitter-Wartezeit von 1–16 Millisekunden, maximal 16 Durchgänge; bei Erschöpfung wird `40001` zurückgegeben.
- `AutoIdStore::fetch_add_budget`: Übergibt das `TimeoutBudget` des Aufrufers an Lese-, Vor- und Schreibvorgänge. Vor jeder Runde wird die Frist geprüft; bei Überschreitung wird `57014` zurückgegeben.
- `MemAutoIdStore`: Eine single-threaded Speicherimplementierung für Tests und den Betrieb auf einem einzelnen Knoten; `pause_next_fetch()` ist ein deterministischer Test-Hook, der nur von der reinen Speicherimplementierung bereitgestellt wird.
- `SysIdAllocator`: Stellt auf Basis desselben adaptiven Fenster-Caches die Zuweisung von Tabellen-, Schema-, View-, Sequenz-, OID-, Zeilen-, GIN-Dokument-, GC-Aufgaben- und DDL-Job-Nummern bereit; alle zustandslosen Knoten teilen sich dieselbe Wasserlinien-Zeile.
