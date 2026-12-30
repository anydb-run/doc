# crc32c_simd

Aparata-accelita Castagnoli-kontrolsuma biblioteko, kiu subtenas fluigan nul-allocan inkrementan kalkulon kaj sekuran tabel-drevenan malantaŭeniron en medioj sen norma biblioteko.

## Ĉefaj ecoj

- Rapida vojo per aparataj instrukcioj: sur aarch64 ĝi uzas tri paralelajn CRC-instrukciojn kaj faldas translokan tablon dum kompilado; sur x86_64 ĝi uzas tri SSE4.2-instrukciojn kaj, kun funkcio-detekto dum funkciado, aŭtomate distribuas la taŭgan vojon.
- Sekura malantaŭeniro dum kompilado: sur celplatformoj, kiuj ne subtenas aparatan akcelon aŭ havas malŝaltitajn std-ecojn, ĝi aŭtomate malantaŭeniras al okvoja tabel-serĉa implemento generita dum kompilado.
- Fluiga interfaco sen alokado: ĝi ofertas unufojan kontrolsumon per crc32c, inkrementan plilongigon per crc32c_append kaj re-uzeblan statmaŝinon Crc32cHasher.

## Ekzemplo de uzo

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Unufoja kalkulo de norma testvektoro
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // La rezulto de segmenta plilongigo kongruas kun tiu de la fluiga hachilo
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
