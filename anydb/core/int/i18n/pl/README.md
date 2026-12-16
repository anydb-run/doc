# anydb_int

Rdzeń liczb całkowitych o stałej szerokości, współdzielony przez silnik anydb.

Obejmuje `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` i `u128`. Wszystkie operacje są sprawdzane: przepełnienie, dzielenie przez zero oraz nieprawidłowe przesunięcia zwracają odrębne błędy.

Nazwy typów opakowujących odzwierciedlają szerokość bitową; `Int16` to 16-bitowa liczba całkowita ze znakiem. W dialektach SQL `int2`, `int4` i `int8` są określane według liczby bajtów, co różni się od stosowanego w tym module nazewnictwa opartego na szerokości bitowej — należy pamiętać o tym rozróżnieniu podczas mapowania między warstwami.

Brak zewnętrznych zależności w czasie wykonania; zbudowano przy użyciu `#![no_std]`. Formatowanie dziesiętne wykorzystuje bufor stosowy, a miejsce docelowe wyjścia jest wybierane przez wywołującego.

## Użycie

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Przepełnienie zwraca None; try_* zachowuje konkretną przyczynę.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Kodowanie/odkodowywanie binarne wykorzystuje stałoszerokowy format big-endian.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Tekst dziesiętny jest generowany przez Display, przy ponownym wykorzystaniu bufora stosowego.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: sprawdzone operacje arytmetyczne, bitowe, przesunięcia oraz kodowanie/odkodowywanie tekstowe i binarne, wspólne dla wszystkich dziesięciu szerokości.
- `checked_*`: zwraca `None` w przypadku przepełnienia lub dzielenia przez zero, zgodnie ze standardową biblioteką.
- `try_*`: dodawanie, odejmowanie, mnożenie, dzielenie i reszta zwracają `ExtIntError`, rozróżniając `OutOfRange` od `DivisionByZero`.
- `parse_text`: parsowanie liczb dziesiętnych z opcjonalnym znakiem; typy bez znaku odrzucają znak minus, a wiodące i końcowe znaki białej przestrzeni ASCII są ignorowane.
- `ExtIntError`: `InvalidInput` (nieprawidłowy format tekstu), `OutOfRange` (poza zakresem), `DivisionByZero`, `InvalidShift` oraz `BufferTooSmall` (bufor docelowy jest zbyt mały).
- `encode_be` / `decode_be`: kodowanie/odkodowywanie bajtów w stałoszerokowym formacie big-endian; niezgodność długości zwraca błąd.
- `encode_memcmp` / `decode_memcmp`: kodowanie big-endian zachowujące kolejność, nadające się do ponownego wykorzystania dla kluczy indeksujących i podobnych zastosowań.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konwersje między różnymi szerokościami; wartość spoza zakresu zwraca `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretne typy.
