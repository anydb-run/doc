# crc32c_simd

Knihovna Castagnoliho kontrolných súčtov s hardvérovou akceleráciou, ktorá podporuje prúdové inkrementálne výpočty bez alokácie aj bezpečný tabuľkou riadený núdzový režim v prostredí bez štandardnej knižnice.

## Hlavné funkcie

- Rýchla cesta hardvérových inštrukcií: na aarch64 využíva tri paralelné inštrukcie CRC a zloženie posunových tabuľok v čase kompilácie, na x86_64 používa tri inštrukcie SSE4.2 spolu s automatickým priraďovaním na základe detekcie vlastností v čase spustenia.
- Bezpečný núdzový režim v čase kompilácie: na cieľoch bez podpory hardvérovej akcelerácie alebo so zakázanou funkciou std sa automaticky prepne na implementáciu vyhľadávania v tabuľke s ôsmimi cestami vygenerovanú v čase kompilácie.
- Prúdové rozhranie bez alokácie: poskytuje jednorazové overenie crc32c, inkrementálne pokračovanie crc32c_append a opakovane použiteľný stavový automat Crc32cHasher.

## Ukážka použitia

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Jednorazový výpočet štandardného testovacieho vektora
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Výsledky segmentovaného pokračovania aj prúdového hashovača sú zhodné
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
