# crc32c_simd

Hardeware-versnelde Castagnoli-kontrole-biblioteek wat stroomtelling met nul-toewysing toekomsberekening en 'n veilige tabelgedrewe terugval in 'n sonder-standaardbibliotek-omgewing ondersteun.

## Kern-funksies

- Hardeware-instruksie-snelpad: Op aarch64 word drie-parallelle CRC-instruksies met kompiltietyd-verskuiwings-tabelvouing gebruik; op x86_64 word drie-parallelle SSE4.2-instruksies saam met loopstertyd-funksie-ontdekking vir outomatiese verspreiding gebruik.
- Kompiltietyd-veilige terugval: Op teikens wat hardeware-akselerasie nie ondersteun nie of waar std-funksies gedeaktiveer is, word outomaties teruggevval na 'n kompiltietyd-gegenereerde ag-parallelle skyf-opsoektabel-ontwerp.
- Nul-toewysing stroomtelling-koppelvlak: Verskaf enkelvoudige kontrole crc32c, toekomsberekening crc32c_append en 'n herbruikbare toestandsmasjien Crc32cHasher.

## Gebruik-demonstrasie

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Enkelslag-berekening van standaardtoestellingsvektor
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Segment-aflopende berekening en stroomtelling-ontsluiter gee ooreenstemmende resultate
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
