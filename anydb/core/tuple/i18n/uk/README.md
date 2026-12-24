# anydb_tuple

Шар кодування/декодування між значеннями PostgreSQL і форматом зберігання TiKV 9 (формат рядка v2, Comparable Datum, `VectorFloat32` та відносні логічні ключі).

Механізм локального виконання, рядкове сховище TiKV і Coprocessor DAG спільно використовують цю шару, забезпечуючи байтову узгодженість запису й читання. Ключі завжди є відносними логічними ключами; префікс `x{keyspace}` додається або видаляється лише модулем `kv/tikv`.

## Використання

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Значення рядка використовують компактний вантаж v2; для NULL-стовпців записується лише ідентифікатор стовпця.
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

  // Ядро відстані накопичується за допомогою f32, узгоджено з TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: знак інвертується; NaN з плаваючою комою нормалізується так, щоб розташовуватися після додатної нескінченності.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Інтерфейси

### Формат рядка v2

- `RowColumn`: ідентифікатор стовпця та його компактний вантаж; `None` позначає NULL.
- `encode_row`: для малих рядків використовуються `u8`/`u16_le`; коли ідентифікатор стовпця перевищує 255 або вантаж — 65535 байтів, автоматично перемикається на формат великого рядка `u32_le`.
- `encode_row_with_checksum_stream`: нормалізовані значення стовпців у порядку зростання їхніх ідентифікаторів записуються до потокового CRC32, після чого додається хвіст завдовжки 5 або 9 байтів; проміжні буфери не виділяються.
- `RowV2`: після розбору виконується бінарний пошук за ідентифікаторами стовпців; `get` і `is_null` не десеріалізують інші стовпці. `verify_checksum_stream` потоково перераховує контрольну суму та порівнює її з контрольною сумою в кінці.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: генерують відповідно кодування порівняного ключа та компактне кодування значення; `encode_key_li` може послідовно кодувати кілька значень.
- Кодування порівняного ключа спочатку нормал
- Довжина в `COMPACT_BYTES` використовує знакове зміннорозмірне ціле число TiKV з кодуванням zig-zag, а не беззнакове зміннорозмірне ціле число.

### Вектори

- `VectorFloat32` / `VectorFloat32Ref`: складається з розмірності `u32_le`, за якою слідують послідовні значення `f32_le`; порожній вектор дорівнює `[0, 0, 0, 0]`.
- Під час побудови та декодування суворо відхиляються `NaN` та додатна/від'ємна нескінченність.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: відповідно до TiKV, використовують накопичення з `f32`.
- `l2_norm`: відповідно до pgvector, використовує накопичення з `f64`.
- `cosine_distance`: для нульового вектора повертає `NaN`.

### Логічні ключі

- `encode_i64` / `decode_i64`: великобайтове ціле число, причому найстарший біт знаку інвертовано.
- Ключ рядка: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Ключ індексу: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, кодується як `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; якщо довжина становить 9 байтів або менше, TiKV може помилково інтерпретувати це як кодування старої версії, тому надто короткі дескриптори відхиляються.
- `encode_memcmp` / `decode_memcmp`: рядки TiKV, придатні для порівняння в пам'яті, розбиваються на блоки по 8 байтів; неповний блок доповнюється нулями, після чого додається маркер `0xFF - pad_bytes`.
