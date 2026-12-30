# ultra_loglog

Biblioteka estymacji kardynalności UltraLogLog wspierająca `no_std` i `alloc`, implementująca 8-bitowe kodowanie rejestrów i estymator FGRA w postaci zamkniętej zaproponowane przez Otmara Ertla na VLDB 2024.

Wykorzystuje [fearless_simd](https://crates.io/crates/fearless_simd) do wektoryzowanego przyspieszania scalania rejestrów, [libm](https://crates.io/crates/libm) do obliczeń matematycznych bez biblioteki standardowej, a [ihash](https://crates.io/crates/ihash) do domyślnego hashowania bajtów.

## Ocena wydajności

Poniżej przedstawiono wyniki pomiarów benchmarku uruchomionego w kompilacji wydania na Apple Silicon.

Przepustowość scalania (porównanie wersji wektoryzowanej z referencyjną wersją skalarną):

- `p=10` (rejestry 1024-bajtowe): wersja wektoryzowana `91.5 ns` (`11.19 GB/s`), skalar `941.9 ns`, przyspieszenie `10.30x`
- `p=12` (rejestry 4096-bajtowe): wersja wektoryzowana `370.9 ns` (`11.04 GB/s`), skalar `4150.9 ns`, przyspieszenie `11.19x`
- `p=14` (rejestry 16384-bajtowe): wersja wektoryzowana `1488.4 ns` (`11.01 GB/s`), skalar `26190.1 ns`, przyspieszenie `17.60x`

Przepustowość pojedynczego wstawiania oraz wstawiania wsadowego z rozwinięciem czterokierunkowym (1 000 000 losowych 64-bitowych skrótów):

- `p=10`: pojedynczo `1.75 ns/op` (`570.5 M/s`), wsadowo `1.59 ns/op` (`630.5 M/s`)
- `p=12`: pojedynczo `2.32 ns/op` (`431.2 M/s`), wsadowo `2.16 ns/op` (`463.4 M/s`)
- `p=14`: pojedynczo `3.79 ns/op` (`263.6 M/s`), wsadowo `3.44 ns/op` (`290.7 M/s`)

Ocena dokładności (kardynalność `100000`, 256 niezależnych prób):

- `p=10` (pamięć 1024 bajty): średnie odchylenie `-0.034%`, zmierzony względny błąd standardowy `2.304%`, wartość teoretyczna `2.444%`, teoretyczna wartość HyperLogLog przy tej samej pamięci `3.250%`
- `p=12` (pamięć 4096 bajtów): średnie odchylenie `-0.162%`, zmierzony względny błąd standardowy `1.200%`, wartość teoretyczna `1.222%`, teoretyczna wartość HyperLogLog przy tej samej pamięci `1.625%`

## Cechy

- Zakres parametru precyzji ograniczono do `4..=20`; poza zakresem lub przy niezgodnej precyzji jawnie zwracany jest błąd
- Rejestr jednobajtowy jest kodowany jako `(k << 2) | h`, `0` oznacza pusty slot, górne 6 bitów przechowuje rangę główną, a dolne 2 bity — wtórne bity historii
- Wstawianie i scalanie współdzielą ten sam zestaw reguł przejścia rejestrów, spełniających prawo przemienności, łączności i idempotencji
- Jądro scalania zaimplementowano za pomocą bezgałęziowych instrukcji wektorowych; jest ono bajtowo równoważne implementacji referencyjnej skalarnej
- Wbudowany format serializacji z liczbą magiczną, wersją, polami zarezerwowanymi i walidacją poprawności rejestrów, umożliwiający bezpośrednią estymację na podstawie zerokopiowego widoku zapożyczonego
- Implementacja w czystym bezpiecznym Rust, zero `unsafe`

## Przykład użycia

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Zapisuje zbiór kluczy z częścią wspólną do dwóch niezależnych szkiców.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Używa wektoryzowanego scalania rejestrów.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serializuje i waliduje oraz odczytuje przez zerokopiowy widok zapożyczony.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Opis interfejsu

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: stałe granic precyzji i długości nagłówka serializacji
- `UltraLogLog`: modyfikowalny szkic estymacji kardynalności, udostępniający `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: zerokopiowy widok tylko do odczytu oparty na zserializowanych bajtach, udostępniający `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: funkcja scalania bajtów rejestrów w miejscu oparta na instrukcjach wektorowych
- `merge_bytes_scalar`, `merge_reg_scalar`: skalarne funkcje referencyjnego scalania, służące do weryfikacji równoważności i porównawczej oceny wydajności
- `Error`: wyliczenie błędów zwracane przy niepowodzeniu walidacji parametrów, scalania i deserializacji, implementujące `Display` i `core::error::Error`
