# crc32c_simd

Biblioteka kontroli Castagnoli z akceleracją sprzętową, obsługująca strumieniowe obliczenia inkrementalne bez alokacji oraz bezpieczne przełączanie na implementację opartą na tabelach w środowiskach bez biblioteki standardowej.

## Główne cechy

- Szybka ścieżka z instrukcjami sprzętowymi: na architekturze aarch64 wykorzystuje potrójnie równoległe instrukcje CRC oraz składaną w czasie kompilacji tabelę przesunięć, a na x86_64 stosuje potrójne instrukcje SSE4.2 w połączeniu z automatycznym doborem implementacji na podstawie wykrywania możliwości w czasie wykonania.
- Bezpieczne przełączanie w czasie kompilacji: na celach bez obsługi akceleracji sprzętowej lub z wyłączoną opcją std automatycznie przełącza się na wygenerowaną w czasie kompilacji ośmiokrotnie równoległą implementację opartą na tablicach wyszukiwania dla wycinków.
- Strumieniowy interfejs o zerowej alokacji: oferuje jednorazowe wyliczenie crc32c, inkrementalne kontynuowanie obliczeń przez crc32c_append oraz wielorazową maszynę stanów Crc32cHasher.

## Przykład użycia

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Jednorazowe obliczenie standardowego wektora testowego
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Wynik kontynuacji obliczeń na segmentach jest zgodny z wynikiem strumieniowego haszerowania
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
