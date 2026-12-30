# Deduplizierungszählung im Streaming

`sampled_ndv` empfängt gleichverteilte 64-Bit-Hashes und speichert Stichproben gemäß dem Kapazitätslimit. Geeignet für die shard-basierte Zählung von Besuchern, Indexschlüsseln oder Ereignistypen.

## Verwendung

Zwei Shards weisen teilweise dieselben Schlüssel auf. Nach dem Zusammenführen wird jeder Hash nur einmal gezählt.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Genauigkeit und Zusammenführung

Bis die Kapazität zum ersten Mal überschritten wird, entspricht das Ergebnis der Anzahl verschiedener Hashes. Hash-Kollisionen führen zum Zusammenfassen verschiedener Schlüssel. Nach der Überschreitung wird die Anforderung an fortlaufende Nullen im unteren Bitbereich schrittweise erhöht; die Kardinalität wird geschätzt, indem die Anzahl der gespeicherten Einträge mit dem Kehrwert der Stichprobenrate multipliziert wird. Bei sehr kleiner Kapazität kann die Stichprobe leer sein und das Ergebnis null betragen. Keine aufeinanderfolgenden Nummern direkt als Eingabe verwenden.

Alle Shards verwenden dieselbe Kapazität, dieselbe Schlüsselkodierung, denselben Hash-Algorithmus und dieselbe Saat. `merge` wählt die strengere Stichprobebedingung aus und dedupliziert anschließend. Das wiederholte Zusammenführen derselben Stichprobe führt nicht zur Doppelzählung.

Mittels `mask()` und `sample()` wird der Zustand gespeichert; die Iterationsreihenfolge ist nicht determiniert. `Sketch::restore` lehnt diskontinuierliche untere Bitmasken, doppelte Hashes, Hashes, die die Stichprobebedingung nicht erfüllen, sowie Schnappschüsse ab, die die Kapazität überschreiten. Der Aufrufende ist dafür verantwortlich, Algorithmus, Saat und Kapazität zu dokumentieren.
