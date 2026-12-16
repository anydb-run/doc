# anydb_tuple

Warstwa kodowania/dekodowania między wartościami PostgreSQL a formatem przechowywania TiKV 9: format wierszy v2, porównywalne Datum, `VectorFloat32` oraz względne klucze logiczne.

Lokalny silnik wykonawczy, pamięć masowa wierszy TiKV oraz Coprocessor DAG współdzielą tę samą warstwę, co gwarantuje zgodność bajt po bajcie między zapisami a odczytami. Klucze zawsze są względne logicznie; prefiks `x{keyspace}` jest wstawiany lub usuwany wyłącznie przez `kv/tikv`.

## Użycie

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Wartości wierszy wykorzystują skompaktowane ładunki v2; kolumny NULL przechowują jedynie identyfikator kolumny.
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

  // Jądra odległości są sumowane w typie f32, tak jak w TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Porównywalne Datum: bit znaku jest odwracany; wartości zmiennoprzecinkowe NaN są normalizowane tak, aby sortowały się powyżej dodatniej nieskończoności.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfejsy

### Format wierszy v2

- `RowColumn`: identyfikator kolumny i skompaktowany ładunek; `None` oznacza NULL.
- `encode_row`: małe wiersze wykorzystują `u8`/`u16_le`; gdy identyfikator kolumny przekracza 255 lub ładunek przekracza 65535 bajtów, automatycznie przełączany jest tryb dużych wierszy `u32_le`.
- `encode_row_with_checksum_stream`: zapisuje znormalizowane wartości kolumn w kolejności rosnącej według identyfikatorów kolumn do strumieniowego CRC32, dołącza 5- lub 9-bajtowy zrzut końcowy i nie alokuje żadnego bufora pośredniego.
- `RowV2`: po parsowaniu wykonuje wyszukiwanie binarne według identyfikatora kolumny; metody `get` i `is_null` nie deserializują innych kolumn. `verify_checksum_stream` ponownie oblicza sumę kontrolną w trybie strumieniowym i porównuje ją ze zrzutem końcowym.

### Porównywalne Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generują odpowiednio porównywalne kodowanie kluczy i skompaktowane kodowanie wartości; `encode_key_li` koduje kolejno wiele wartości.
- Kodowanie kluczy porównywalnych najpierw normalizuje `-0.0` do `+0.0`, następnie normalizuje wszystkie wartości `NaN` (w tym ujemne `NaN`) do kanonicznego dodatniego `NaN`, a na koniec odwraca bit znaku; dzięki temu `NaN` jest porównywalnie większe od dodatniej nieskończoności i równe samemu sobie. Kodowanie wartości zachowuje znak `-0.0` oraz oryginalny payload NaN, zapewniając spójność bajt-po-bajcie z TiKV.
- Długość w `COMPACT_BYTES` wykorzystuje znakowany varint zig-zag TiKV, a nie bezznakowy varint.

### Wektory

- `VectorFloat32` / `VectorFloat32Ref`: wymiar w `u32_le`, po którym następują ciągłe wartości `f32_le`; pusty wektor to `[0, 0, 0, 0]`.
- Konstrukcja i dekodowanie kategorycznie odrzucają `NaN` oraz dodatnią/ujemną nieskończoność.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: akumulacja w `f32`, analogicznie jak w TiKV.
- `l2_norm`: akumulacja w `f64`, analogicznie jak w pgvector.
- `cosine_distance`: zwraca `NaN` dla wektorów zerowych.

### Klucze logiczne

- `encode_i64` / `decode_i64`: liczby całkowite big-endian z odwróconym bitem znaku najbardziej znaczącej pozycji.
- Klucz wiersza: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Klucz indeksu: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodowane jako `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; gdy długość wynosi 9 bajtów lub mniej, TiKV może niepoprawnie zinterpretować to jako kodowanie starszego typu, dlatego nadmiernie krótkie handle są odrzucane.
- `encode_scope_datum`: w trybie A `_scope_id` jest kodowane jako `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` zwraca przedział półotwarty dla danego zakresu, a górna granica `u64::MAX` jest kodowana jako `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: wewnętrzne porównywalne ciągi znaków TiKV, grupowane w bloki 8-bajtowe, dopełnione zerami, zakończone znacznikiem `0xFF - pad_bytes`.
