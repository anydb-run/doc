# anydb_tuple

Шар кодування та декодування між значеннями PostgreSQL і форматом зберігання TiKV 9: Row Format v2, порівнянні Datum, `VectorFloat32` і відносні логічні ключі.

Локальний рушій виконання, сховище рядків TiKV і Coprocessor DAG спільно використовують цей шар, забезпечуючи побайтову узгодженість запису й читання. Усі ключі є відносними логічними ключами, а префікс `x{keyspace}` додається або видаляється лише модулем `kv/tikv`.

## Використання

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Значення рядка використовують компактний вантаж v2; для NULL-стовпців записується лише ID стовпця.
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

  // Відстань обчислюється накопиченням за допомогою `f32`, як у TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Порівнянні Datum: знак інвертується; нормалізовані NaN упорядковуються після додатної нескінченності.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Інтерфейси

### Формат рядка v2

- `RowColumn`: ID стовпця та його компактний вантаж; `None` позначає NULL.
- `encode_row`: для малих рядків використовуються `u8`/`u16_le`; якщо ID стовпця перевищує 255 або вантаж — 65535 байт, автоматично перемикається на великі рядки з `u32_le`.
- `encode_row_with_checksum_stream`: нормалізовані значення стовпців у порядку зростання ID записуються до потокового CRC32; наприкінці додається хвіст із 5 або 9 байт, причому жодних проміжних буферів не виділяється.
- `RowV2`: після розбору пошук за ID стовпця виконується бінарним пошуком; `get` і `is_null` не десеріалізують інші стовпці; `verify_checksum_stream` потоково перераховує контрольну суму і порівнює її з хвостом.

### Порівнянні Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: генерують відповідно порівнянне кодування ключа та компактне кодування значення; `encode_key_li` послідовно кодує кілька значень.
- Під час кодування порівнянного ключа спочатку `-0.0` нормалізується до `+0.0`, потім усі `NaN` (включно з від'ємними) нормалізуються до стандартного додатного `NaN`, а наприкінці інвертується знак; тому `NaN` більший за додатну нескінченність і дорівнює самому собі. Кодування значень зберігає знак `-0.0` і початковий вантаж NaN, забезпечуючи побайтову узгодженість із TiKV.
- Довжина `COMPACT_BYTES` використовує знакове варіантне ціле число TiKV із кодуванням zig-zag, а не незнакове варіантне ціле число.

### Вектори

- `VectorFloat32` / `VectorFloat32Ref`: розмірність у форматі `u32_le` і безперервні `f32_le`; порожній вектор має вигляд `[0, 0, 0, 0]`.
- Під час побудови та декодування `NaN` і додатна чи від'ємна нескінченність суворо відхиляються.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: обчислюються накопиченням за допомогою `f32`, як у TiKV.
- `l2_norm`: обчислюється накопиченням за допомогою `f64`, як у pgvector.
- `cosine_distance`: для нульового вектора повертає `NaN`.

### Логічні ключі

- `encode_i64` / `decode_i64`: великобайтове ціле число з інвертованим старшим знаком.
- Ключ рядка: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Ключ індексу: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || значення_стовпців || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(довжина) | handle`; якщо довжина не перевищує 9 байт, TiKV може помилково прочитати її як старе кодування, тому надто короткі handle відхиляються.
- `encode_scope_datum`: у Mode A `_scope_id` кодується як `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` задають напіввідкритий інтервал для цього scope, а верхня межа `u64::MAX` кодується як `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: порівнянний у пам'яті рядок TiKV, розбитий на блоки по 8 байт; рядок доповнюється нулями, після чого записується маркер `0xFF - кількість_доповнених_байтів`.
