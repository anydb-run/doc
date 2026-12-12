# anydb_tuple

Паслоя кодавання-дэкадавання паміж значэннямі PostgreSQL і фарматам захоўвання TiKV 9: Row Format v2, параўнальныя Datum, `VectorFloat32` і адносныя лагічныя ключы.

Лакальны рухавік выканання, сховішча радкоў TiKV і Coprocessor DAG агульна выкарыстоўваюць гэты слой, забяспечваючы пабайтавую аднолькавасць запісу і чытання. Ключы заўсёды з'яўляюцца адноснымі лагічнымі ключамі, прыстаўка `x{keyspace}` ўводзіцца або выдаляецца толькі `kv/tikv`.

## Выкарыстанне

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Значэнні радкоў выкарыстоўваюць кампактную нагрузку v2; для NULL-калон запісваецца толькі ID калонкі.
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

  // Адлегласць да ядра налічваецца з дапамогай f32, як у TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Параўнальныя Datum: знак інвертуецца, а нормалізаваныя NaN плаваючай коскі ставяцца вышэй за дадатную бясконцасць.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Інтерфейсы

### Фармат радкоў v2

- `RowColumn`: ID калонкі і яе кампактная нагрузка; `None` азначае NULL.
- `encode_row`: для малых радкоў выкарыстоўваюцца `u8`/`u16_le`, а калі ID калонкі перавышае 255 або нагрузка — 65535 байт, аўтаматычна пераключаецца на вялікія радкі з `u32_le`.
- `encode_row_with_checksum_stream`: нормалізаваныя значэнні калонак запісваюцца ў патокавы CRC32 паводле ўзрастання ID калонак; затым дадаюцца 5 або 9 байт хваставой часткі, прычым прамежкавыя буферы не выдзяляюцца.
- `RowV2`: пасля разборкі выконваецца бінарны пошук па ID калонак; `get` і `is_null` не дэсэрыялізуюць іншыя калонкі; `verify_checksum_stream` паўторна вылічвае і правярае хваставую частку ў патокавым рэжыме.

### Параўнальныя Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: генеруюць адпаведна параўнальны код ключа і кампактны код значэння; `encode_key_li` выконвае паслядоўнае кодаванне некалькіх значэнняў.
- Параўнальны код ключа спачатку нормалізуе `-0.0` да `+0.0`, затым усе `NaN` (уключаючы адмоўныя `NaN`) — да стандартнага дадатнага `NaN`, а нарэшце ін
- Даўжыня `COMPACT_BYTES` ужывае знакавы zig-zag varint TiKV, а не беззнаковы varint.

### Вектары

- `VectorFloat32` / `VectorFloat32Ref`: вымярэнне `u32_le` з паслядоўнымі `f32_le`, пусты вектар — `[0, 0, 0, 0]`.
- Пры канструкцыі і дэкадаванні строга адкідваюцца `NaN` і дадатная/адмоўная бясконцасць.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: накопленне выконваецца ў `f32`, як у TiKV.
- `l2_norm`: накопленне выконваецца ў `f64`, як у pgvector.
- `cosine_distance`: для нулявога вектара вяртае `NaN`.

### Лагічныя ключы

- `encode_i64` / `decode_i64`: цэлы лік вялікага парадку з перавернутым старэйшым знаковым бітам.
- Ключ радка: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Ключ індексу: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || значэнне слупка || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(даўжыня) | handle`; калі даўжыня не перавышае 9 байтоў, TiKV можа памылкова прачытаць гэта як старое кадоўванне, таму залішнія кароткія handle адкідваюцца.
- `encode_scope_datum`: `_scope_id` у Mode A кадуецца як `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` задаюць паўадкрыты інтэрвал для дадзенага scope, верхняя мяжа `u64::MAX` — `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: памятная параўноўная радкі TiKV, групы па 8 байтоў, дапаўненне нулямі і маркер `0xFF - колькасць дапаўняльных байтоў`.
