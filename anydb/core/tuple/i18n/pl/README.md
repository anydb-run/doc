# anydb_tuple

Warstwa kodowania i dekodowania między wartościami PostgreSQL a formatem przechowywania TiKV 9: format wierszy v2, porównywalne Datum, `VectorFloat32` i względne klucze logiczne.

Lokalne silniki wykonawcze, przechowywanie wierszy w TiKV oraz Coprocessor DAG współdzielą tę warstwę, zapewniając zgodność zapisu i odczytu bajt po bajcie. Klucze są zawsze względnymi kluczami logicznymi; prefiks `x{keyspace}` jest wstawiany lub usuwany wyłącznie przez `kv/tikv`.

## Użycie

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Wartości wierszy wykorzystują zwięzłą zawartość v2; dla kolumn NULL zapisywane jest jedynie ID kolumny.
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

  // Obliczanie odległości sumuje wartości w f32 zgodnie z TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Porównywalne Datum: odwrócony bit znaku, znormalizowane zmiennoprzecinkowe NaN sortowane powyżej dodatniej nieskończoności.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfejs

### Format wierszy v2

- `RowColumn`: ID kolumny i jej zwięzła zawartość; `None` oznacza NULL.
- `encode_row`: małe wiersze używają `u8`/`u16_le`, a gdy ID kolumny przekracza 255 lub zawartość przekracza 65535 bajtów, automatycznie przełącza się na format dużych wierszy `u32_le`.
- `encode_row_with_checksum_stream`: znormalizowane wartości kolumn, uporządkowane rosnąco według ID, są zapisywane do strumieniowego CRC32; na końcu dołączany jest 5- lub 9-bajtowy stoper, bez alokacji bufora pośredniego w całym procesie.
- `RowV2`: po parsowaniu wyszukiwanie dwudzielne według ID kolumny; `get` i `is_null` nie deserializują pozostałych kolumn; `verify_checksum_stream` ponownie oblicza sumę kontrolną strumieniowo i porównuje ją ze stoperem.

### Porównywalne Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generują odpowiednio porównywalne kodowanie klucza i zwięzłe kodowanie wartości; `encode_key_li` koduje sekwencyjnie wiele wartości.
- Porównywalne kodowanie klucza najpierw normalizuje `-0.0` do `+0.0`, następnie wszystkie `NaN` (w tym ujemne NaN) do standardowego dodatniego `NaN`, a na koniec odwraca bit znaku; w rezultacie `NaN` jest większe od dodatniej nieskończoności i równe samo sobie. Kodowanie wartości zachowuje znak `-0.0` oraz oryginalną zawartość NaN, zapewniając zgodność bajt po bajcie z TiKV.
- Długość `COMPACT_BYTES` wykorzystuje znakowany varint zig-zag TiKV, a nie varint bez znaku.

### Wektory

- `VectorFloat32` / `VectorFloat32Ref`: wymiar `u32_le` plus ciągłe `f32_le`; pusty wektor to `[0, 0, 0, 0]`.
- Konstrukcja i dekodowanie kategorycznie odrzucają `NaN` oraz dodatnią i ujemną nieskończoność.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: sumowane w `f32` zgodnie z TiKV.
- `l2_norm`: sumowane w `f64` zgodnie z pgvector.
- `cosine_distance`: dla wektora zerowego zwraca `NaN`.

### Klucze logiczne

- `encode_i64` / `decode_i64`: liczba całkowita w formacie big-endian z odwróconym najwyższym bitem znaku.
- Klucz wiersza: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Klucz indeksu: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || wartość kolumny || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(długość) | handle`; gdy długość nie przekracza 9 bajtów, TiKV może błędnie zinterpretować ją jako stare kodowanie, dlatego zbyt krótkie handle są odrzucane.
- `encode_scope_datum`: `_scope_id` w trybie A kodowany jako `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` określa przedział półotwarty dla danego scope, a górna granica `u64::MAX` to `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: porównywalne w pamięci ciągi znaków TiKV, grupowane co 8 bajtów; dopełnione zerami z zapisanym znacznikiem `0xFF - liczba bajtów dopełniających`.
