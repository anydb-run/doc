# anydb_tuple

PostgreSQL-ийн утгууд болон TiKV 9 хадгалах форматын хоорондох кодчлол/декодчлолын давхарга: Row Format v2, харьцуулах боломжтой Datum, `VectorFloat32` болон харьцангуй логик түлхүүрүүд.

Локал гүйцэтгэх движок, TiKV-ийн мөр хадгалах систем болон Coprocessor DAG бүгд энэ давхаргыг хамтран ашигладаг тул бичлэг болон уншилтын хооронд байт бүрээрээ нийцтэй байдлыг баталгаажуулна. Түлхүүрүүд үргэлж харьцангуй логик түлхүүр байдаг; `x{keyspace}` урд нэрийг зөвхөн `kv/tikv` оруулж эсвэл хасдаг.

## Ашиглалт

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Мөрний утгууд нь компакт v2 ачаалал аши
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

  // Алсын зайн ядродууд TiKV-ийнх шиг f32-аар нийлэгдэнэ.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Харьцуулах боломжтой Datum: тэмдгийн битийг эргүүлнэ; хөвөгч цэгийн NaN-ыг эерэг хязгааргүйгээс дээгүүр эрэмбэлэгдэхээр нэгтгэнэ.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Интерфейсүүд

### Мөрний формат v2

- `RowColumn`: баганын ID болон шахмал агуулга; `None` нь NULL-ийг илэрхийлнэ.
- `encode_row`: жижиг мөрнүүд `u8`/`u16_le` ашиглана; баганын ID 255-аас эсвэл агуулга 65535 байтаас хэтрэхэд автоматаар том мөрний `u32_le`-д шилжинэ.
- `encode_row_with_checksum_stream`: нэгтгэсэн баганын утгуудыг баганын ID-аар өсөх дарааллаар урсгал CRC32-д бичнэ, 5 эсвэл 9 байтын төгсгөлийн тэмдэглэгээ нэмж, явцын турш зуучлагч буфер зарцуулахгүй.
- `RowV2`: задлан хийсний дараа баганын ID-аар хоёртын хайлт хийнэ; `get` болон `is_null` нь бусад баганыг задлан уншихгүй. `verify_checksum_stream` нь CRC-г урсгал горимоор дахин тооцоолж, төгсгөлийн тэмдэглэгээтэй харьцуулна.

### Харьцуулах боломжтой Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: харьцуулах боломжтой түлхүүрийн кодчилгоо болон шахмал утгын кодчилгоо тус тус үүсгэнэ; `encode_key_li` нь олон утгыг дараалан кодчилно.
- Харьцуулах боломжтой түлхүүрийн кодчлол нь эхлээд `-0.0`-ыг `+0.0` болгон хэвийн болгож, дараа нь бүх `NaN`-ыг (сөрөг NaN-ыг оролцуулан) каноник эерэг `NaN` болгон хэвийн болгож, эцэст нь тэмдэглэгээний битийг эргүүлнэ; ингэснээр `NaN` нь эерэг хязгааргүйгээс их бөгөөд өөртэйгөө тэнцүү гэж харьцуулагдана. Утгын кодчлол нь `-0.0`-ын тэмдэглэгээ болон анхны NaN ачааллыг хадгалах тул TiKV-тэй байт бүрээр нэгдмэл байдлыг хангана.
- `COMPACT_BYTES` дахь урт нь unsigned varint бус, TiKV-ийн signed zig-zag varint-ыг ашиглана.

### Векторууд

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` хэмжээс, дараа нь тасралтгүй `f32_le` утгууд; хоосон вектор нь `[0, 0, 0, 0]` байна.
- Бүтээх болон декодлох үед `NaN` болон эерэг/сөрөг хязгааргүй утгыг хатуу татгалзана.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV-ийнх шиг `f32`-аар нийлбэрлэнэ.
- `l2_norm`: pgvector-ийнх шиг `f64`-аар нийлбэрлэнэ.
- `cosine_distance`: тэг векторуудын хувьд `NaN` буцаана.

### Логик түлхүүрүүд

- `encode_i64` / `decode_i64`: хамгийн ач холбогдолтой тэмдэглэгээний битийг эргүүлсэн big-endian бүхэл тоонууд.
- Мөрний түлхүүр: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Индексын түлхүүр: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`-ийг `tail_len | 125 | 1 | 127 | u16_be(length) | handle` хэлбэрээр кодчилно; урт нь 9 байт эсвэл түүнээс бага бол TiKV хуучин кодчлол гэж буруу уншиж болох тул хэт богино handle-уудыг татгалзана.
- `encode_scope_datum`: Mode A-д `_scope_id`-ийг `[0x04, u64_be(scope_id)]` хэлбэрээр кодчилно; `scope_range` / `scope_index_range` нь тухайн scope-ийн хаалтгүй интервалыг өгөх бөгөөд дээд хязгаар болох `u64::MAX`-ыг `[0x05]` гэж кодчилно.
- `encode_memcmp` / `decode_memcmp`: TiKV-ийн санах ойд ашигладаг харьцуулах боломжтой тэмдэгтүүдийг 8-байтын блокуудад хувааж, тэгээр дүүргэж, дараа нь `0xFF - pad_bytes` тэмдэглэгээг тавина.
