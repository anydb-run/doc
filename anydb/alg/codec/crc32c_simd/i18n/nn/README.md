# crc32c_simd

Maskinvareakselerert Castagnoli-sjekksumsbibliotek som støttar strømbasert inkrementell utrekning utan minnetilvising og tryggt tabellstyrt tilbakeslag i miljø utan standardbibliotek.

## Kjerneeigenskapar

- Maskinvare-instruksjonssnarveg: På aarch64 brukar ein tre parallelle CRC-instruksjonar saman med kompileringstid-forskyvingstabellfolding, medan ein på x86_64 brukar tre parallelle SSE4.2-instruksjonar i kombinasjon med kjøretid-eigenskapsdetektering for automatisk sending.
- Tryggt kompileringstid-tilbakeslag: På mål utan maskinvareakselerering eller med deaktiverte std-eigenskapar fell ein automatisk tilbake til ein ved kompilering generert implementasjon med åtte-vegs delt opptabell.
- Strømgrensesnitt utan minnetilvising: gir enkelsjekk crc32c, inkrementell vidareutrekning crc32c_append og gjenbruksbar tilstandsmaskin Crc32cHasher.

## Brukseksempel

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Enkel utrekning av standardtestvektorar
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Segmentert vidareutrekning gir same resultat som strømbasert hashar
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
