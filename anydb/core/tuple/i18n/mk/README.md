# anydb_tuple

Слој за кодирање и декодирање меѓу вредностите на PostgreSQL и форматот за складирање на TiKV 9: Row Format v2, споредливи Datum, `VectorFloat32` и релативни логички клучеви.

Локалниот извршен механизам, складирањето на редици во TiKV и Coprocessor DAG го делат овој слој, што ја гарантира целосната по-бајтна согласност при запишување и читање. Сите клучеви се релативни логички клучеви, а префиксот `x{keyspace}` се вметнува или се отстранува само од `kv/tikv`.

## Употреба

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Вредностите на редиците користат компактен v2 товар; кај NULL колумни се запишува само ID-то на колумната.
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

  // Одредувањето на растојанија се собира со f32, според TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Споредлив Datum: превртување на знаковиот бит; нормализираните плаватни NaN вредности се сместуваат над позитивната бесконечност.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Интерфејс

### Формат на редица v2

- `RowColumn`: ID на колумна и нејзиниот компактен товар; `None` означува NULL.
- `encode_row`: за мали редици се користат `u8`/`u16_le`, а кога ID-то на колумната надминува 255 или товарот надминува 65535 бајти, автоматски се преминува на формат за големи редици `u32_le`.
- `encode_row_with_checksum_stream`: нормализираните вредности на колумните се запишуваат во CRC32 во тек според растечки редослед на ID-тата на колумните, по што се додаваат 5 или 9 бајти крај, без алоцирање на привремен бафер во текот на целиот процес.
- `RowV2`: по парсирање се врши бинарно пребарување според ID-то на колумната; ниту `get` ниту `is_null` не ги десеријализираат останатите колумни; `verify_checksum_stream` повторно го пресметува во тек и го споредува крајот.

### Споредлив Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value` генерираат соодветно споредливо кодирање на клучот и компактно кодирање на вредноста; `encode_key_li` континуирано ги кодира повеќе вредности.
- Споредливото кодирање на клучот прво го нормализува `-0.0` во `+0.0`, потоа ги нормализува сите `NaN` (вклучувајќи негативен NaN) во позитивниот стандарден `NaN`, а на крајот го превртува знаковиот бит; затоа `NaN` е поголемо од позитивната бесконечност и е еднакво на самото себе. Кодирањето на вредностите го зачувува знакот на `-0.0` и оригиналниот NaN товар, во согласност со TiKV на ниво на бајт.
- Должината на `COMPACT_BYTES` ја користи ознакованиот zig-zag varint на TiKV, а не необележаниот varint.

### Вектори

- `VectorFloat32` / `VectorFloat32Ref`: димензијата `u32_le` проследена со континуирани `f32_le`; празниот вектор е `[0, 0, 0, 0]`.
- Конструкцијата и декодирањето строго ги одбиваат `NaN` и позитивната и негативната бесконечност.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: се пресметуваат со собирање на `f32` според TiKV.
- `l2_norm`: се пресметува со собирање на `f64` според pgvector.
- `cosine_distance`: за нултиот вектор враќа `NaN`.

### Логички клучеви

- `encode_i64` / `decode_i64`: големи-крајни цели броеви кај кои највисокиот бит за знак е превртен.
- Клуч на ред: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Клуч на индекс: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || вредности на колоните || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(должина) | handle`; кога должината не надминува 9 бајти, TiKV погрешно би го прочитал како старо кодирање, па се одбиваат прескратките handle.
- `encode_scope_datum`: во Mode A, `_scope_id` се кодира како `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` го задаваат полунормираниот интервал за тој scope, а горната граница `u64::MAX` е `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: споредливи низи во меморијата според TiKV, по групи од по 8 бајти, дополнети со нули и со ознака `0xFF - број на бајти за дополнување`.
