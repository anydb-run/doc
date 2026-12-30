# anydb_tuple

Warstwa kodowania/dekodowania między wartościami PostgreSQL a formatem przechowywania TiKV 9 (format wierszy v2, Comparable Datum, `VectorFloat32` oraz względne klucze logiczne).

Lokalny silnik wykonawczy, przechowywanie wierszy TiKV oraz Coprocessor DAG współdzielą tę warstwę, co zapewnia spójność na poziomie bajtów zarówno podczas zapisu, jak i odczytu. Klucze są zawsze względne klucze logiczne; prefiks `x{keyspace}` jest wstawiany lub usuwany wyłącznie przez `kv/tikv`.

## Użycie

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Wartości wierszy wykorzystują zwartą zawartość v2; kolumny NULL są reprezentowane wyłącznie przez identyfikator kolumny.
  let id = 7_i64.to_le_bytes();
  let text = b"hello";
  let row = encode_row(&[
    RowColumn::new(1, Some(&id)),
    RowColumn::new(2, Some(text)),
    RowColumn::new(3, None),
  ])?;
  let parsed = RowV2::parse(&row)?;
  assert_eq!(parsed.get(2)?, Some(text.as_slice()));
  assert_eq!(parsed.get(3)?, None);
  assert!(parsed.is_null(3));
  assert!(!parsed.is_null(4));

  // Jądro obliczania odległości sumuje za pomocą f32, zgodnie z TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: bit znaku jest odwracany; wartości NaN liczb zmiennoprzecinkowych są normalizowane tak, aby plasowały się powyżej dodatniej nieskończoności.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfejsy

### Format wierszy v2

- `RowColumn`: identyfikator kolumny oraz zwarta zawartość; `None` oznacza NULL.
- `encode_row`: małe wiersze wykorzystują `u8`/`u16_le`; gdy identyfikator kolumny przekracza 255 lub zawartość przekracza 65535 bajtów, format automatycznie przełącza się na format dużego wiersza `u32_le`.
- `encode_row_with_checksum_stream`: znormalizowane wartości kolumn są zapisywane w porządku rosnącym identyfikatorów kolumn do strumieniowego CRC32, a następnie dołączany jest 5- lub 9-bajtowy stoper; cały proces odbywa się bez alokacji bufora pośredniego.
- `RowV2`: po parsowaniu wykonuje wyszukiwanie binarne według identyfikatorów kolumn; `get` i `is_null` nie deserializują pozostałych kolumn. `verify_checksum_stream` ponownie oblicza sumę kontrolną w trybie strumieniowym i porównuje ją z sumą kontrolną w stoperze.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generują odpowiednio kodowanie porównywalnych kluczy i zwartego kodowania wartości; `encode_key_li` umożliwia sekwencyjne kodowanie wielu wartości.
- Kodowanie porównywalnych kluczy najpierw normalizuje `-0.0` do `+0.0`, następnie wszystkie wartości NaN (w tym ujemne NaN) do standardowego dodatniego NaN, a na koniec odwraca bit znaku; w rezultacie NaN jest większe od dodatniej nieskończoności i równe samemu sobie. Kodowanie wartości zachowuje znak `-0.0` oraz oryginalną zawartość NaN, zapewniając zgodność bajt po bajcie z TiKV.
- Długości w `COMPACT_BYTES` wykorzystują zmiennej długości liczby całkow

### Wektory

- Składa się z wymiaru `u32_le` następowanego przez ciąg wartości `f32_le`; pusty wektor to `[0, 0, 0, 0]`.
- Podczas konstruowania i dekodowania kategorycznie odrzuca wartości `NaN` oraz dodatnią/ujemną nieskończoność.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: zgodnie z TiKV do sumowania używane jest `f32`.
- `l2_norm`: zgodnie z pgvector do sumowania używane jest `f64`.
- `cosine_distance`: dla wektora zerowego zwraca `NaN`.

### Klucze logiczne

- `encode_i64` / `decode_i64`: liczby całkowite big-endian, w których najwyższy bit znaku jest odwrócony.
- Klucz wiersza: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Klucz indeksu: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodowane jako `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; gdy długość wynosi 9 bajtów lub mniej, TiKV może błędnie zinterpretować to jako kodowanie starszej wersji, dlatego zbyt krótkie handle są odrzucane.
- `encode_memcmp` / `decode_memcmp`: porównywalne w pamięci ciągi znaków TiKV, dzielone na bloki 8 bajtów; brakująca część jest wypełniana zerami, za którymi następuje znacznik `0xFF - pad_bytes`.
