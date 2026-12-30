# anydb_tuple

PostgreSQL-ийн утга болон TiKV 9 хадгалах формат (мөрний формат v2, Comparable Datum, `VectorFloat32` болон харьцангуй логик түлхүүр)-ын хоорондох кодчлол/шифр тайлалтын давхарга.

Локал гүйцэтгэх движок, TiKV мөрний хадгалах систем болон Coprocessor DAG бүгд энэ давхаргыг хамтран ашигладаг тул бичлэг болон уншилгийн байтын түвшний нийцлийг хангана. Түлхүүр үргэлж харьцангуй логик түлхүүр байдаг; `x{keyspace}` урд угсрыг зөвхөн `kv/tikv` оруулж эсвэл хасдаг.

## Хэрэглээ

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Мөрний утгад тунгалаг v2 ачаалал ашиглана; NULL баганад зөвхөн баганын ID-г тэмдэглэнэ.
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

  // Зайг f32-аар нэмж тооцоолно, TiKV-тэй нийцэнэ.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: тэмдгийн битийг эргүүлнэ; хөвөгч тооны NaN-ыг эерэг хязгааргүйгээс дээгүүр эрэмбэлэгдэх болгон тэгшлэнэ.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Интерфейсүүд

### Мөрний формат v2

- `RowColumn`: баганын ID болон тунгалаг ачаалал; `None` нь NULL-ийг илэрхийлнэ.
- `encode_row`: жижиг мөрөнд `u8`/`u16_le` ашиглана; баганын ID 255-аас хэтрэх эсвэл ачаалал 65535 байтаас хэтрэх үед автоматаар том мөрний формат `u32_le`-д шилжинэ.
- `encode_row_with_checksum_stream`: баганын ID-ийн өсөх дарааллаар тэгшлэгдсэн баганын утгуудыг урсгал CRC32-д бичиж, 5 эсвэл 9 байтын төгсгөл нэмнэ; явцад зууч буфер зарцуулахгүй.
- `RowV2`: тайлбарласны дараа баганын ID-ээр хоёрлосон хайлт хийнэ; `get` болон `is_null` нь бусад баганыг десериализац хийхгүй. `verify_checksum_stream` нь урсгал байдлаар шалгах нийлбэрийг дахин тооцоолж, төгсгөлийн шалгах нийлбэртэй харьцуулна.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: харгалзан харьцууллагаар дамжуулах боломжтой түлхүүрийн код болон тунгалаг утгын кодыг үүсгэнэ; `encode_key_li` нь олон утгыг дараалан кодчилж чадна.
- Харьцууллагаар дамжуулах боломжтой түлхүүрийн код эхлээд `-0.0`-ыг `+0.0` болгон тэгшэлж, дараа нь бүх `NaN`-ыг (сөрөг NaN-ыг багтаан) стандарт эерэг `NaN` болгон тэгшэлж, эцэст нь тэмдгийн битийг эргүүлнэ; иймээс `NaN` нь эерэг хязгааргүйгээс их бөгөөд өөртөө тэнцүү байна. Утгын код нь `-0.0`-ийн тэмдэг болон анхны NaN ачааллыг хадгалж, TiKV-тэй байт бүрт нийцэхийг баталгаажуулна.
- `COMPACT_BYTES`-ийн урт нь TiKV-ийн тэмдэгтэй zig-zag хувьсах урт бүхэл тоог ашигладаг, тэмдэггүй хувьсах урт бүхэл тоог биш.

### Векторууд

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` хэмжээс дараа нь дараалсан `f32_le` утгуудаас бүрдэнэ; хоосон вектор нь `[0, 0, 0, 0]` байна.
- Бүтээх болон тайлбарлах үед `NaN` болон эерэг/сөрөг хязгааргүйг хатуу цуцална.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV-тэй нийцэн `f32`-аар нэмж тооцоолно.
- `l2_norm`: pgvector-тэй нийцэн `f64`-аар нэмж тооцоолно.
- `cosine_distance`: тэг векторд `NaN` буцаана.

### Логик түлхүүрүүд

- `encode_i64` / `decode_i64`: их эцэстэй бүхэл тоо бөгөөд хамгийн ач холбогдолтой тэмдгийн битийг эргүүлсэн байна.
- Мөрний түлхүүр: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Индексийн түлхүүр: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(length) | handle` хэлбэрээр кодлогдоно; урт нь 9 байт эсвэл түүнээс богино үед TiKV хуучин хувилбарын код гэж буруу унших боломжтой тул хэт богино handle-ыг цуцална.
- `encode_memcmp` / `decode_memcmp`: TiKV-ийн санах ойд харьцуулах боломжтой тэмдэгт мөрүүдийг 8 байтын блокоор хувааж, дутуу хэсгийг тэгээр дүүргэж, дараа нь `0xFF - pad_bytes` тэмдэг нэмнэ.
