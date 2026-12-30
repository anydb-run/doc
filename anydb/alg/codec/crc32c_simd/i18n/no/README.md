# crc32c_simd

Maskinvareakselerert Castagnoli-prøketallbibliotek med støtte for strømbasert inkrementell utregning uten allokeringer og sikker tabellstyrt tilbakefall i no_std-miljøer.

## Kjerneegenskaper

- Hurtigspor med maskinvareinstruksjoner: Bruker treveis parallelle CRC-instruksjoner med kompiltidsbasert felling av forskjuttingstabeller på aarch64, og treveis SSE4.2-instruksjoner med kjøretidsbasert kapasitetsdeteksjon for automatisk delegering på x86_64.
- Sikker tilbakefall ved kompilering: Faller automatisk tilbake til en kompiltidsgenerert 8-veis skivebasert tabelloppslagsimplementasjon på mål som ikke støtter maskinvareakselerasjon eller som har std-funksjonen deaktivert.
- Nullallokerende strømmegrensesnitt: Tilbyr enkel utregning crc32c, inkrementell fortsettelse crc32c_append og gjenbrukbar tilstandsmaskin Crc32cHasher.

## Brukseksempler

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Enkel utregning av standard testvektorer
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Stykkvis fortsettelse og strømmehasker gir konsistente resultater
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
