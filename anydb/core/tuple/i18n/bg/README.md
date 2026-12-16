# anydb_tuple

Слойът за кодиране/декодиране между стойностите на PostgreSQL и формата за съхранение в TiKV 9: Row Format v2, сравним Datum, `VectorFloat32` и относителни логически ключове.

Локалният механизъм за изпълнение, съхранението на редове в TiKV и Coprocessor DAG споделят този слой, което гарантира съвпадение байт по байт между записите и четенията. Ключовете винаги са относителни логически ключове; префиксът `x{keyspace}` се добавя или отстранява единствено от `kv/tikv`.

## Начин на употреба

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Стойностите на редовете използват компактни натоварвания v2; при NULL колони се за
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

  // Ядрата за разстояние се натрупват като f32, както в TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: знакът се обръща; NaN при плаващата запетая се нормализира така, че да се подрежда след положителната безкрайност.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Интерфейси

### Row Format v2

- `RowColumn`: идентификатор на колоната и компактно натоварване; `None` означава NULL.
- `encode_row`: малките редове използват `u8`/`u16_le`; когато идентификаторът на колоната надвишава 255 или натоварването надвишава 65535 байта, автоматично преминава към `u32_le` за големи редове.
- `encode_row_with_checksum_stream`: записва нормализираните стойности на колоните във възходящ ред по идентификатори в поточен CRC32, добавя 5-байтов или 9-байтов трейлър и не използва междинен буфер по време на целия процес.
- `RowV2`: след разпознаване извършва двоично търсене по идентификатор на колоната; `get` и `is_null` не десериализират други колони. `verify_checksum_stream` пресмята контролната сума отново по поточен начин и я сравнява с трейлъра.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: генерират съответно кодиране на сравними ключове и компактно кодиране на стойности; `encode_key_li` кодира последователно множество стойности.
- Кодирането на сравними ключове първо нормализира `-0.0` до `+0.0`, след това нормализира всички `NaN` (включително отрицателен NaN) до каноничния положителен `NaN` и накрая обръща битa на знака; следователно `NaN` се сравнява като по-голям от положителната безкрайност и равен на самия себе си. Кодирането на стойности запазва знака на `-0.0` и първоначалния полезен товар на NaN, като гарантира съвпадение байт по байт с TiKV.
- Дължината в `COMPACT_BYTES` използва знаково зигзагообразно varint на TiKV, а не беззнаково varint.

### Вектори

- `VectorFloat32` / `VectorFloat32Ref`: измерение `u32_le`, последвано от последователни стойности `f32_le`; празният вектор е `[0, 0, 0, 0]`.
- Конструирането и декодирането категорично отхвърлят `NaN` и положителната/отрицателната безкрайност.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: натрупване в `f32`, както в TiKV.
- `l2_norm`: натрупване в `f64`, както в pgvector.
- `cosine_distance`: връща `NaN` за нулеви вектори.

### Логически ключове

- `encode_i64` / `decode_i64`: big-endian цели числа с обръщане на най-значимия бит на знака.
- Редов ключ: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Индексен ключ: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, кодирано като `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; когато дължината е 9 байта или по-малко, TiKV може да го прочете погрешно като старо кодиране, затова прекалено късите handle се отхвърлят.
- `encode_scope_datum`: в режим A `_scope_id` се кодира като `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` дава полуотворения интервал за съответния scope, като горната граница `u64::MAX` се кодира като `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: сравними низове в паметта на TiKV, групирани в блокове от 8 байта, допълнени с нули и последвани от маркер `0xFF - pad_bytes`.
