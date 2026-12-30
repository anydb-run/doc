# ultra_loglog

UltraLogLog-Bibliothek zur Kardinalitätsschätzung mit `no_std`- und `alloc`-Unterstützung, implementiert die von Otmar Ertl auf VLDB 2024 vorgeschlagene 8-Bit-Registerkodierung und den geschlossenen FGRA-Schätzer.

Vektorisierte Beschleunigung des Register-Merge mittels [fearless_simd](https://crates.io/crates/fearless_simd), stdlose mathematische Funktionen über [libm](https://crates.io/crates/libm) und Standard-Byte-Hashierung über [ihash](https://crates.io/crates/ihash).

## Performance-Benchmarks

Die folgenden Messwerte wurden im Release-Build auf Apple Silicon durch Benchmark-Läufe ermittelt.

Merge-Durchsatz (Vektorisiert vs. skalare Referenzimplementierung):

- `p=10` (1024-Byte-Register): vektorisiert `91.5 ns` (`11.19 GB/s`), skalar `941.9 ns`, Speedup `10.30x`
- `p=12` (4096-Byte-Register): vektorisiert `370.9 ns` (`11.04 GB/s`), skalar `4150.9 ns`, Speedup `11.19x`
- `p=14` (16384-Byte-Register): vektorisiert `1488.4 ns` (`11.01 GB/s`), skalar `26190.1 ns`, Speedup `17.60x`

Durchsatz für Einzel-Insertion und 4-fach-ausgerollte Batch-Insertion (1 Mio. zufällige 64-Bit-Hashes):

- `p=10`: Einzel `1.75 ns/op` (`570.5 M/s`), Batch `1.59 ns/op` (`630.5 M/s`)
- `p=12`: Einzel `2.32 ns/op` (`431.2 M/s`), Batch `2.16 ns/op` (`463.4 M/s`)
- `p=14`: Einzel `3.79 ns/op` (`263.6 M/s`), Batch `3.44 ns/op` (`290.7 M/s`)

Genauigkeitsbewertung (Kardinalität `100000`, 256 unabhängige Versuche):

- `p=10` (1024 Byte Speicher): mittlere Abweichung `-0.034%`, gemessene relative Standardabweichung `2.304%`, theoretisch `2.444%`, HyperLogLog (gleicher Speicher) theoretisch `3.250%`
- `p=12` (4096 Byte Speicher): mittlere Abweichung `-0.162%`, gemessene relative Standardabweichung `1.200%`, theoretisch `1.222%`, HyperLogLog (gleicher Speicher) theoretisch `1.625%`

## Features

- Der Präzisionsparameter ist auf den Bereich `4..=20` beschränkt; bei Grenzüberschreitung oder Präzisionsunvereinbarkeit wird ein Fehler explizit zurückgegeben
- Einzelbyte-Register werden nach `(k << 2) | h` kodiert, `0` steht für einen leeren Slot, die oberen 6 Bit speichern den primären Rang, die unteren 2 Bit die sekundären History-Bits
- Einfügen und Mergen teilen sich dieselben Register-Übergangsregeln, die Kommutativität, Assoziativität und Idempotenz erfüllen
- Der Merge-Kernel wird mit branchfreien Vektorinstruktionen implementiert und ist bytegenau mit der skalaren Referenzimplementierung äquivalent
- Eingebautes Serialisierungsformat mit Magic-Number, Versionsfeld, reservierten Feldern und Register-Validitätsprüfung; unterstützt Zero-Copy-Borrow-Views für direkte Schätzung
- Rein sicherer Rust-Code, ohne `unsafe`

## Verwendungsdemo

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Schlüsselsets mit Überlappung in zwei unabhängige Skizzen schreiben.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Vektorisierten Register-Merge verwenden.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serialisieren und über einen Zero-Copy-Borrow-View validieren und lesen.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## API-Referenz

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: Konstanten für Präzisionsgrenzen und Serialisierungs-Header-Länge
- `UltraLogLog`: mutabler Kardinalitätsschätzungssketch, stellt `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref` bereit
- `UltraLogLogRef`: Zero-Copy-Read-only-View auf der Basis von serialisierten Bytes, stellt `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty` bereit
- `merge_bytes`: Inplace-Register-Byte-Merge-Funktion auf Basis von Vektorinstruktionen
- `merge_bytes_scalar`, `merge_reg_scalar`: skalare Referenz-Merge-Funktionen für Äquivalenzprüfung und Vergleichsbewertung
- `Error`: Fehler-Enum, das bei Parameter-Validierung, Merge- und Deserialisierungsfehlern zurückgegeben wird; implementiert `Display` und `core::error::Error`
