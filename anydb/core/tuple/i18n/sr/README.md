# anydb_tuple

Слој за кодирање/декодирање између вредности PostgreSQL-а и формата складиштења TiKV 9: Row Format v2, упоредиви Datum, `VectorFloat32` и релативни логички кључеви.

Локални извршни механизам, складиштење редова у TiKV-у и Coprocessor DAG деле овај слој, што обезбеђује потпуно бајт-по-бајт поклапање при писању и читању. Кључеви су увек релативни логички кључеви, а префикс `x{keyspace}` убацује или уклања искључиво `kv/tikv`.

## Употреба

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Вредности редова користе компактно v2 оптерећење, а за NULL колоне бележи се само ID колоне.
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

  // Језгра удаљености сумира се помоћу f32, у складу са TiKV-ом.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Упоредиви Datum: обртање бита знака; након нормализације NaN плавајућег зареза поређа се изнад позитивне бесконачности.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Интерфејс

### Формат редова v2

- `RowColumn`: ID колоне и компактно оптерећење за једну колону; `None` означава NULL.
- `encode_row`: за мале редове користи `u8`/`u16_le`, а када ID колоне пређе 255 или оптерећење пређе 65535 бајтова, аутоматски прелази на велике редове помоћу `u32_le`.
- `encode_row_with_checksum_stream`: по растућем редоследу ID-ова колона уписује нормализоване вредности колона у CRC32 у току, затим додаје завршних 5 или 9 бајтова, без икаквог посредног бафера током целог поступка.
- `RowV2`: након парсирања врши бинарну претрагу по ID-у колоне; `get` и `is_null` не десеријализују друге колоне; `verify_checksum_stream` поново израчунава проверну суму у току и упоређује је са завршним делом.

### Упоредиви Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: редом генеришу кодирање упоредивог кључа и компактно кодирање вредности; `encode_key_li` континуирано кодира више вредности.
- Кодирање упоредивог кључа најпре нормализује `-0.0` на `+0.0`, затим све `NaN` (укључујући негативни NaN) нормализује на позитивни стандардни `NaN`, а на крају обрће бит знака; стога је `NaN` већи од позитивне бесконачности и једнак је самом себи. Кодирање вредности задржава знак `-0.0` и оригинални податак за NaN, бајт за бајт у складу са TiKV-ом.
- Дужина `COMPACT_BYTES` користи TiKV-ов знакован zig-zag varint, а не беззнакован varint.

### Вектори

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` димензија уз континуиране `f32_le` елементе; празан вектор је `[0, 0, 0, 0]`.
- Конструкција и декодирање строго одбацују `NaN` и позитивну и негативну бесконачност.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: акумулирање на `f32`, у складу са TiKV-ом.
- `l2_norm`: акумулирање на `f64`, у складу са pgvector-ом.
- `cosine_distance`: за нулти вектор враћа `NaN`.

### Логички кључеви

- `encode_i64` / `decode_i64`: big-endian цео број код кога је највиши бит знака обрнут.
- Кључ реда: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Кључ индекса: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || вредности колона || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(дужина) | handle`; када дужина не прелази 9 бајтова, TiKV би то погрешно прочитао као старо кодирање, па се прекратки handle одбацује.
- `encode_scope_datum`: у режиму A, `_scope_id` се кодира као `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` задају полуотворени интервал за тај scope, а горња граница `u64::MAX` је `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV упоредиви низови у меморији, у групама по 8 бајтова, уз допуњавање нулама и ознаку `0xFF - број допунских бајтова`.
