# crc32c_simd

Castagnolijeva provjerovna biblioteka s hardverskim ubrzavanjem, podržava strujno inkrementalno izračunavanje bez dodjele memorije i sigurno povlačenje na tabličnu implementaciju u okruženjima bez standardne biblioteke.

## Ključne značajke

- Brza putanja hardverskih uputa: na aarch64 koriste se tri paralelne CRC upute sa sklapanjem tablice pomaka u vrijeme kompilacije, na x86_64 koriste se tri SSE4.2 upute uz automatsku raspodjelu temeljenu na detekciji značajki u vrijeme izvršavanja.
- Sigurno povlačenje u vrijeme kompilacije: na ciljevima koji ne podržavaju hardversko ubrzavanje ili imaju deaktiviranu značajku std automatski se prelazi na osmerostruku implementaciju tabličnog pretraživanja rezača generiranu u vrijeme kompilacije.
- Strujno sučelje bez dodjele memorije: pruža jednokratnu provjeru crc32c, inkrementalno nastavljeno izračunavanje crc32c_append i ponovno upotrebljiv stanjski automat Crc32cHasher.

## Primjer uporabe

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Jednokratno izračunavanje standardnih testnih vektora
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Segmentirano nastavljeno izračunavanje daje rezultate usklađene sa strujnim hašerom
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
