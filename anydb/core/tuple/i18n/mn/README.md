# anydb_tuple

PostgreSQL-ийн утга болон TiKV 9-ийн хадгалах форматайн хоорондох кодлол/декодлолын давхарга: Row Format v2, харьцуулж болох Datum, `VectorFloat32` болон харьцангуй логик түлхүүр.

Локал гүйцэтгэх движок, TiKV мөрний хадгалах систем болон Coprocessor DAG энэ давхаргыг хамтран ашиглаж, бичлэг болон уншилтыг байт байтаар ижил байлгана. Бүх түлхүүр нь харьцангуй логик түлхүүр бөгөөд `x{keyspace}` урд нэрийг зөвхөн `kv/tikv` оруулж эсвэл хасна.

## Ашиглах

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Мөрний утга шаардлагатай хэмжээтэй v2 ачаалал ашиглаж, NULL багц нь зөвхөн багцын ID-г бүртгэнэ.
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

  // Зайг TiKV-ийн адилаар f32-аар нийлбэрлэнэ.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Харьцуулж болох Datum: тэмдгийн битийг эргүүлж, хөвөгч тооны NaN-ыг нэгэн төрөлд оруулсны дараа эерэг хязгааргүйгээс дээш байрлуулна.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Интерфейс

### Мөрний формат v2

- `RowColumn`: нэг багцын ID болон шаардлагатай хэмжээтэй ачаалал; `None` нь NULL-ийг илэрхийлнэ.
- `encode_row`: жижиг мөрний хувьд `u8`/`u16_le` ашиглаж, багцын ID 255-аас хэтрэх эсвэл ачаалал 65535 байтаас хэтрэх үед автоматаар том мөрний `u32_le` руу шилжинэ.
- `encode_row_with_checksum_stream`: багцын ID-аар өсөх дарааллаар нэгэн төрөлд оруулсан багцын утгуудыг урсгал CRC32-д бичиж, 5 эсвэл 9 байтын төгсгөл нэмнэ; явцын турш зуурын буфер зарцуулахгүй.
- `RowV2`: тайлбарласны дараа багцын ID-аар хоёртын хайлт хийнэ; `get` болон `is_null` нь бусад багцыг десерериализ хийхгүй; `verify_checksum_stream` урсгал байдлаар дахин тооцоолж, сүүл хэсэгтэй харьцуулна.

### Харьцуулж болох Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: харгалзан харьцуулж болох түлхүүрийн код болон шахмал утгын код үүсгэнэ; `encode_key_li` нь олон утгыг дараалан кодолно.
- Харьцуулж болох түлхүүрийн код эхлээд `-0.0`-ыг `+0.0`-д нэгтгэж, дараа нь бүх `NaN`-ыг (сөрөг NaN-ыг багтаан) эерэг стандарт `NaN`-д нэгтгэж, эцэст нь тэмдгийн битийг эргүүлнэ; иймээс `NaN` нь эерэг хязгааргүйгээс их бөгөөд өөртэйгөө тэнцүү байна. Утгын код нь `-0.0`-ын тэмдэг болон эх `NaN`-ын ачааллыг хадгалж, TiKV-тэй битээр ижил байна.
- `COMPACT_BYTES`-ийн урт нь TiKV-ийн тэмдэгтэй zig-zag varint-ыг ашигладаг бөгөөд тэмдэггүй varint-ыг ашигладаггүй.

### Вектор

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` хэмжээс дээр дараалан `f32_le` нэмнэ; хоосон вектор нь `[0, 0, 0, 0]` байна.
- Бүтээх болон тайлбарлах үед `NaN` болон эерэг, сөрөг хязгааргүй утгыг хатуу хориглоно.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV-ийн дагуу `f32`-аар нийлбэрлэнэ.
- `l2_norm`: pgvector-ийн дагуу `f64`-аар нийлбэрлэнэ.
- `cosine_distance`: тэг векторийн хувьд `NaN` буцаана.

### Логик түлхүүр

- `encode_i64` / `decode_i64`: хамгийн дээд тэмдгийн битийг эргүүлсэн их эцэстэй бүхэл тоо.
- Мөрний түлхүүр: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Индексийн түлхүүр: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || багцын утга || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(урт) | handle`; урт нь 9 байтеас хэтрэхгүй бол TiKV-д хуучин кодоор буруу уншигдах тул хэт богино handle-ыг хориглоно.
- `encode_scope_datum`: Mode A-ийн `_scope_id`-ыг `[0x04, u64_be(scope_id)]` гэж кодолно; `scope_range` / `scope_index_range` нь тухайн scope-ийн хаалттай-нээлттэй интервалыг өгнө, `u64::MAX`-ийн дээд хязгаар нь `[0x05]` байна.
- `encode_memcmp` / `decode_memcmp`: TiKV-ийн санах ойд харьцуулж болох тэмдэгт мөр; 8 байте тутамд хэсэглэж, тэгээр нөхөж, `0xFF - нөхөх байтын тоо` тэмдэглэгээ бичнэ.
