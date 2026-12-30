# crc32c_simd

Hardwareacceleret Castagnoli-kontrollbibliotek med understøttelse af strømbaseret inkremental beregning uden allokering samt sikker tabellstyret nedgradering i miljøer uden standardbibliotek.

## Kernegenskaber

- Hurtig vej med hardwareinstruktioner: På aarch64 bruges tre parallelle CRC-instruktioner med foldning af forskydningstabeller ved kompilering, mens x86_64 bruger tre parallelle SSE4.2-instruktioner kombineret med automatisk fordeling via runtime-detektion af egenskaber.
- Sikker nedgradering ved kompilering: På mål uden hardwareacceleration eller hvor std-funktionen er deaktiveret, nedgraderes automatisk til en ved kompilering genereret slice-8 tabellimplementering.
- Grænseflade uden allokering i strøm: Tilbyder engangs-verifikation crc32c, inkremental fortsættelse crc32c_append samt genanvendelig tilstandsmaskine Crc32cHasher.

## Brugsdemo

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Beregn standardtestvektor én gang
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Resultater fra segmenteret fortsættelse og strømbaseret hashmaskine er identiske
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
