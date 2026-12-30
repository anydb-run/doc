# anydb_int

Rdzeń liczb całkowitych o stałej szerokości, współdzielony przez silnik anydb.

Obsługuje `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` i `u128`. Wszystkie operacje są sprawdzane: przepełnienie, dzielenie przez zero oraz nieprawidłowe przesunięcie zwracają różne błędy.

Nazwy typów opakowujących określają szerokość w bitach; `Int16` oznacza 16-bitową liczbę całkowitą ze znakiem. W dialektach SQL `int2`, `int4` i `int8` są nazwane według liczby bajtów, co różni się od nazewnictwa opartego na szerokości w bitach w tym module — należy zwrócić na to uwagę podczas mapowania między warstwami.

Brak zewnętrznych zależności w czasie wykonania; kompilowany przy użyciu `#![no_std]`. Formatowanie dziesiętne wykorzystuje bufor na stosie, a docelowe miejsce zapisu jest określane przez wywołującego.

## Użycie

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // W przypadku przepełnienia zwraca None; try_* zachowuje konkretną przyczynę błędu.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Kodowanie/decodowanie binarne wykorzystuje format big-endian o stałej szerokości.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Tekst dziesiętny jest wypisywany przez Display, a na niższym poziomie ponownie wykorzystywany jest bufor na stosie.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: wspólne dla wszystkich dziesięciu szerokości operacje arytmetyczne ze sprawdzaniem, operacje bitowe, przesunięcia oraz kodowanie i decodowanie tekstowe/binarne.
- `checked_*`: w przypadku przepełnienia lub dzielenia przez zero zwraca `None`, zgodnie z zachowaniem biblioteki standardowej.
- `try_*`: dodawanie, odejmowanie, mnożenie, dzielenie i reszta z dzielenia zwracają `ExtIntError`, rozróżniając `OutOfRange` i `DivisionByZero`.
- `parse_text`: parsowanie dziesiętne, obsługujące opcjonalny znak; typy bez znaku odrzucają znak minus, a białe znaki ASCII na początku i końcu są ignorowane.
- `ExtIntError`: `InvalidInput` (nieprawidłowy format tekstu), `OutOfRange` (poza zakresem), `DivisionByZero` (dzielenie przez zero), `InvalidShift` (nieprawidłowe przesunięcie) oraz `BufferTooSmall` (bufor docelowy jest zbyt mały).
- `encode_be` / `decode_be`: kodowanie/decodowanie bajtów w formacie big-endian o stałej szerokości; w przypadku niedopasowania długości zwraca błąd.
- `encode_memcmp` / `decode_memcmp`: kodowanie big-endian zachowujące kolejność, nadające się do ponownego wykorzystania w kluczach indeksujących i podobnych zastosowaniach.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konwersje między różnymi szerokościami; w przypadku wyjścia poza zakres zwraca `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretne typy.
