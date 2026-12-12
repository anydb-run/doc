# anydb_tuple

Слой за кодиране и декодиране между стойностите на PostgreSQL и формата за съхранение на TiKV 9: Row Format v2, сравними Datum, `VectorFloat32` и относителни логически ключове.

Локалният изпълнителен механизъм, съхранението на редове в TiKV и Coprocessor DAG споделят този слой, за да гарантират байт-по-байт съвпадение при запис и четене. Всички ключове са относителни логически ключове, а префиксът `x{keyspace}` се добавя или отстранява единствено от `kv/tikv`.

## Използване

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Стойностите на редовете използват компактен товар от версия v2, а при NULL колони се записва само ID-то на колоната.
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

  // Ядрото за разстояние сумира с f32, както в TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Сравними Datum: битът за знак се обръща, а след нормализиране NaN стойностите на плаваща запетая се нареждат над положителната безкрайност.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Интерфейси

### Формат на ред v2

- `RowColumn`: ID на колоната и компактният товар за една колона; `None` означава NULL.
- `encode_row`: за малки редове се използват `u8`/`u16_le`, а когато ID-то на колоната надхвърля 255 или товарът надхвърля 65535 байта, автоматично се преминава към `u32_le` за големи редове.
- `encode_row_with_checksum_stream`: нормализираните стойности на колоните се записват в потока CRC32 по нарастващ ред на ID-тата, след което се добавят 5 или 9 байта крайна част, без да се използва междинен буфер.
- `RowV2`: след разглеждането се използва бинарен търсене по ID на колоната; `get` и `is_null` не десериализират други колони; `verify_checksum_stream` пресмята контролната сума по поток и я сравнява с крайната част.

### Сравними Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: генерират съответно кодиране на сравним ключ и компактно кодиране на стойност; `encode_key_li` кодира последователно множество стойности.
- При кодирането на сравним ключ първо `-0.0` се нормализира до `+0.0`, след това всички `NaN` стойности (включително отрицателните NaN) се нормализират до стандартната положителна `NaN` и накрая знакът се обръща; затова `NaN` е по-голямо от положителната безкрайност и е равно на себе си. Кодирането на стойностите запазва знака на `-0.0` и оригиналния товар на NaN, като е съвместимо байт-по-байт с TiKV.
- Дължината на `COMPACT_BYTES` използва знакови zig-zag varint на TiKV, а не беззнакови varint.

### Вектори

- `VectorFloat32` / `VectorFloat32Ref`: размерност `u32_le`, последвана от непрекъснати `f32_le`; празният вектор е `[0, 0, 0, 0]`.
- Конструирането и декодирането категорично отхвърлят `NaN` и положителната или отрицателната безкрайност.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: сумират се с `f32`, както в TiKV.
- `l2_norm`: сумира се с `f64`, както в pgvector.
- `cosine_distance`: при нулев вектор връща `NaN`.

### Логически ключове

- `encode_i64` / `decode_i64`: big-endian цяло число с обръщане на най-значимия бит за знак.
- Ключ на ред: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Ключ на индекс: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || стойности на колоните || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(дължина) | handle`; когато дължината е под 9 байта, TiKV би я прочел погрешно като старо кодиране, затова твърде кратките handle се отхвърлят.
- `encode_scope_datum`: при режим A `_scope_id` се кодира като `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` задават полуотворения интервал за този scope, а горната граница `u64::MAX` е `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: сравними в паметта низове на TiKV, групирани по 8 байта; добавят се нули и се записва маркерът `0xFF - брой_на_попълващите_нула_байта`.
