# crc32c_simd

Hardwarebeschleunigte Castagnoli-Prüfsummenbibliothek, die streambasierte, nullallokative Inkrementalberechnung sowie einen sicheren, tabellenbasierten Fallback in standardlibrary-freien Umgebungen unterstützt.

## Kernmerkmale

- Hardware-Befehl-Optimierung: Auf aarch64 werden dreifach parallele CRC-Befehle und eine zur Kompilierzeit gefaltete Verschiebungstabelle verwendet; auf x86_64 kommen dreifach parallele SSE4.2-Befehle mit automatischer Verteilung auf Basis von Laufzeit-Feature-Detection zum Einsatz.
- Compilerseitiger sicherer Fallback: Auf Zielen ohne Hardwarebeschleunigung oder mit deaktivierten std-Features wird automatisch auf eine zur Kompilierzeit generierte achtfache Slice-Tabellenimplementierung zurückgefallen.
- Nullallokative Stream-Schnittstelle: Bietet die Einzelprüfung crc32c, die inkrementelle Fortsetzung crc32c_append sowie die wiederverwendbare Zustandsmaschine Crc32cHasher.

## Anwendungsbeispiel

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Einmalige Berechnung des Standard-Testvektors
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Segmentierte Fortsetzung und Stream-Hasher liefern konsistente Ergebnisse
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
