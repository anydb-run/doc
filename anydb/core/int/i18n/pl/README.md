# anydb_int

Wspólny rdzeń typów całkowitych o stałej szerokości dla silnika anydb.

Obsługuje `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, `u128`. Wszystkie operacje zawierają sprawdzanie: przepełnienie, dzielenie przez zero oraz nieprawidłowe przesunięcie zwracają jednoznaczne błędy.

Nazwy typów opakowujących opierają się na szerokości bitowej — `Int16` oznacza 16-bitową liczbę ze znakiem. W dialektach SQL typy `int2`, `int4`, `int8` są nazwane według liczby bajtów, co różni się od konwencji opartej na szerokości bitowej w tym module; podczas mapowania między warstwami należy zachować rozróżnienie.

Brak zewnętrznych zależności w czasie wykonania; używany jest `#![no_std]`. Formatowanie dziesiętne wykorzystuje bufor na stosie, a cel wyjściowy określa wywołujący.

## Użycie

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Przepełnienie zwraca None; try_* zachowuje konkretną przyczynę.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Kodowanie i dekodowanie binarne odbywa się w formacie big-endian o stałej szerokości.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Tekst dziesiętny jest wypisywany przez Display, a warstwa dolna ponownie wykorzystuje bufor na stosie.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Interfejs

- `ExtInt`: wspólne dla wszystkich dziesięciu szerokości operacje ze sprawdzaniem, operacje bitowe, przesunięcia oraz kodowanie i dekodowanie tekstowe i binarne.
- `checked_*`: w przypadku przepełnienia lub dzielenia przez zero zwraca `None`, zgodnie ze standardową biblioteką.
- `try_*`: dodawanie, odejmowanie, mnożenie, dzielenie i reszta z dzielenia zwracają `ExtIntError`, rozróżniając `OutOfRange` i `DivisionByZero`.
- `parse_text`: parsowanie liczb dziesiętnych z obsługą opcjonalnego znaku plus lub minus; typy bez znaku odrzucają znak minus, a białe znaki ASCII na początku i końcu są ignorowane.
- `ExtIntError`: `InvalidInput` (nieprawidłowy tekst), `OutOfRange` (poza zakresem), `DivisionByZero` (dzielenie przez zero), `InvalidShift` (nieprawidłowe przesunięcie) oraz `BufferTooSmall` (bufor docelowy jest za mały).
- `encode_be` / `decode_be`: kodowanie i dekodowanie bajtów w formacie big-endian o stałej szerokości; niezgodna długość zwraca błąd.
- `encode_memcmp` / `decode_memcmp`: kodowanie big-endian zachowujące kolejność leksykograficzną, przeznaczone do ponownego wykorzystania m.in. dla kluczy indeksów.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konwersje między różnymi szerokościami; wyjście poza zakres zwraca `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretne typy.
