# crc32c_simd

Hardverski ubrzana Castagnoli biblioteka za provjeru, podržava strujno proračunavanje bez alokacije i sigurno tabelarno povlačenje u okruženjima bez standardne biblioteke.

## Ključne značajke

- Brzi put hardverskim naredbama: Na aarch64 koriste se trostruke paralelne CRC naredbe sa sklapanjem tabele pomaka u trenutku prevodenja, na x86_64 trostruke SSE4.2 naredbe uz automatsko raspoređivanje kombinovano sa detekcijom sposobnosti u toku rada.
- Sigurno povlačenje u trenutku prevodenja: Na ciljevima koji ne podržavaju hardversko ubrzanje ili imaju onemogućenu std osobinu automatski se prelazi na osmoslicnu tabelarnu implementaciju generisanu u trenutku prevodenja.
- Strujni interfejs bez alokacije: Pruža jednokratnu provjeru crc32c, inkrementalno nastavak proračuna crc32c_append i ponovo iskorišćivu mašinu stanja Crc32cHasher.

## Demo korištenja

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Jednokratno proračunavanje standardnog testnog vektora
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Naknadni proračun po segmentima i strujni hash daju isti rezultat
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
