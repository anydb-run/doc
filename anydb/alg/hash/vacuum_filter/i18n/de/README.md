# vacuum_filter

Dynamischer Vacuum Filter, unterstützt schreibintensive Einfüge-, Abfrage- und Löschvorgänge bei hoher Last und ist für `no_std`- sowie portable Vektorisierungsszenarien konzipiert.

Basierend auf der Alternate-Range-Adressierung und dem symmetrischen involutiven Mapping nach Wang & Zhou (VLDB) wird bei Wahrung der Lokalität eine hohe Slot-Auslastung ermöglicht. Überschreitet die Eviktionskette das Limit, werden alle Ersetzungen in umgekehrter Reihenfolge zurückgerollt und `Error::Full` zurückgegeben, sodass bereits geschriebene Schlüssel nicht verloren gehen.

Stellt `Vf8` und `Vf16` mit unterschiedlichen Fingerbreiten bereit; beide enthalten einen vektorisierten Bucket-Matching-Kernel ohne jegliches `unsafe`. In `no_std`-Umgebungen wird automatisch das Baseline-Backend der Zielplattform verwendet.

${ ./bench.md }

## Verwendung

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Löscht einen Schlüssel, während alle übrigen bereits geschriebenen Schlüssel weiterhin erreichbar bleiben.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Stapelabfragen verwenden vorab berechnete Hashwerte und setzen auf verschränktes Vektor-Matching.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 reduziert die Falsch-Positiv-Rate; die Schnittstelle bleibt zu Vf8 symmetrisch.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## Schnittstelle

`Vf8` und `Vf16` stellen jeweils dieselbe Methodensammlung bereit:

- `with_capacity(item_n)`: Weist das Bucket-Array entsprechend der Zielkapazität zu und behandelt leere sowie minimale Kapazitätsgrenzen automatisch.
- `insert_hash(hash)` / `insert_key(key)`: Schreibt einen vorab berechneten Hashwert oder den ursprünglichen Schlüssel; bei Erreichen des Eviktionslimits erfolgt ein vollständiger Rollback und `Error::Full` wird zurückgegeben.
- `contains_hash(hash)` / `contains_key(key)`: Führt parallele Abgleiche der Fingerprint-Slots im Haupt- und Ersatz-Bucket durch.
- `contains_batch(hash_li, out)`: Führt Stapelabfragen entsprechend dem gemeinsamen Präfix der Eingabe- und Ausgabeslices durch.
- `delete_hash(hash)` / `delete_key(key)`: Entfernt eine übereinstimmende Fingerprint-Kopie und gibt zurück, ob die Löschung erfolgreich war.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: Liest den aktuellen Zustand sowie den Speicherbedarf der Fingerprints aus.
- `clear()`: Leert alle Slots und behält den bereits allokierten Speicher.

## Fehlertypen

- `Error::Full`: Das Eviktionslimit wurde erreicht, sodass keine weiteren Einfügungen möglich sind; alle Änderungen wurden vollständig zurückgerollt.
- `Error::CapacityOverflow`: Die berechnete Kapazität überschreitet den adressierbaren Speicherbereich.

## Features und Abhängigkeiten

Standardmäßig ist das `std`-Feature aktiviert, um die laufzeitbasierte Auswahl von Vektorbefehlen zu ermöglichen; nach Deaktivierung des Standard-Features wird lediglich `alloc` benötigt.

- [ihash](https://crates.io/crates/ihash): Berechnung von Hashwerten für ursprüngliche Schlüssel.
- [fearless_simd](https://crates.io/crates/fearless_simd): Sicheres und portables Vektor-Matching.
