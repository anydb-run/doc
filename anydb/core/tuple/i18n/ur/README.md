# anydb_tuple

PostgreSQL اقدار اور TiKV 9 اسٹوریج فارمیٹ کے درمیان انکوڈ/ڈیکوڈ تہہ: Row Format v2، قابلِ موازنہ Datum، `VectorFloat32` اور نسبتی منطقی کلیدیں۔

مقامی ایگزیکوشن انجن، TiKV رو اسٹوریج اور Coprocessor DAG اس تہہ کو مشترکہ استعمال کرتے ہیں، تاکہ تحریر اور پڑھائی میں بائٹ بہ بائٹ مطابقت یقینی بنے۔ کلیدیں ہمیشہ نسبتی منطقی کلیدیں ہوتی ہیں؛ `x{keyspace}` پریفکس صرف `kv/tikv` شامل یا ہٹاتا ہے۔

## استعمال

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // رو اقدار کمپیکٹ v2 پیلوڈ استعمال کرتی ہیں؛ NULL کالموں میں صرف کالم ID ریکارڈ ہوتا ہے۔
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

  // فاصلے TiKV کی طرح f32 سے جمع کیے جاتے ہیں۔
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // قابلِ موازنہ Datum: سائن بِٹ الٹا جاتا ہے، فلٹ NaN کو نارملائز کرنے کے بعد مثبت لامتناہی سے اوپر رکھا جاتا ہے۔
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## انٹرفیس

### رو فارمیٹ v2

- `RowColumn`: کسی کالم کی کالم ID اور کمپیکٹ پیلوڈ؛ `None` کا مطلب NULL ہے۔
- `encode_row`: چھوٹی روں کے لیے `u8`/`u16_le` استعمال ہوتا ہے؛ کالم ID 255 سے زیادہ یا پیلوڈ 65535 بائٹس سے بڑا ہونے پر خودکار طور پر بڑی رو کے لیے `u32_le` پر منتقل ہو جاتا ہے۔
- `encode_row_with_checksum_stream`: کالم ID کے بڑھتے ہوئے ترتیب میں نارملائز شدہ کالم اقدار کو اسٹریمنگ CRC32 میں لکھتا ہے، پھر 5 یا 9 بائٹس کا خاتمہ شامل کرتا ہے؛ اس پورے عمل میں کوئی درمیانی بفر مختص نہیں کیا جاتا۔
- `RowV2`: پارس ہونے کے بعد کالم ID کے لحاظ سے بائنری سرچ کرتا ہے؛ `get` اور `is_null` دوسرے کالموں کو ڈی سیرلائز نہیں کرتے۔ `verify_checksum_stream` اسٹریمنگ طریقے سے چیکسم دوبارہ شمار کرکے خاتمے سے موازنہ کرتا ہے۔

### قابلِ موازنہ Datum

- `KeyDatum`: `Null`، `Bytea`، `Int`، `Uint`، `Float`، `Decimal`، `Duration`، `Json`، `Vector`، `Min`، `Max`۔
- `encode_key` / `encode_value`: بالترتیب قابلِ موازنہ کلید کوڈ اور کمپیکٹ قدر کوڈ تیار کرتے ہیں؛ `encode_key_li` مسلسل متعدد اقدار کو کوڈ کرتا ہے۔
- قابلِ موازنہ کلید کوڈنگ پہلے `-0.0` کو `+0.0` میں نارملائز کرتی ہے، پھر تمام `NaN` (منفی NaN سمیت) کو مثبت معیاری `NaN` میں تبدیل کرتی ہے، اور آخر میں سائن بِٹ الٹ
- `COMPACT_BYTES` کی لمبائی میں TiKV کا سائن شدہ زیگ زیگ varint استعمال ہوتا ہے، بغیر سائن کے varint کے بجائے۔

### ویکٹر

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ابعاد کے بعد مسلسل `f32_le` آتے ہیں؛ خالی ویکٹر `[0, 0, 0, 0]` ہوتا ہے۔
- تشکیل اور ڈیکوڈنگ میں `NaN` اور مثبت/منفِی لامتناہی کو سختی سے مسترد کیا جاتا ہے۔
- `l1_distance`، `l2_distance`، `inner_product`، `negative_inner_product`: TiKV کے مطابق `f32` سے جمع کیا جاتا ہے۔
- `l2_norm`: pgvector کے مطابق `f64` سے جمع کیا جاتا ہے۔
- `cosine_distance`: صفر ویکٹر پر `NaN` لوٹاتا ہے۔

### منطقی کلیدیں

- `encode_i64` / `decode_i64`: بلند ترین سائن بِٹ کو الٹا ہوا بِگ اینڈین انٹیگر۔
- قطار کی کلید: `b't' || encode_i64(table_id) || b"_r" || handle`۔
- انڈیکس کلید: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || کالم کی قدر || [handle]`۔
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`، `tail_len | 125 | 1 | 127 | u16_be(لمبائی) | handle`؛ اگر لمبائی 9 بائٹس سے تجاوز نہ کرے تو TiKV اسے پرانے انکوڈنگ کی غلطی سے نشانی محسوس کر سکتا ہے، اس لیے بہت مختصر handle کو مسترد کیا جاتا ہے۔
- `encode_scope_datum`: Mode A میں `_scope_id` کو `[0x04, u64_be(scope_id)]` کے طور پر انکوڈ کیا جاتا ہے؛ `scope_range` / `scope_index_range` اس scope کے نیم کھلے وقفے کی وضاحت کرتے ہیں، اور `u64::MAX` کی بالائی حد `[0x05]` ہے۔
- `encode_memcmp` / `decode_memcmp`: TiKV کی میموری میں قابلِ موازنہ اسٹرنگ؛ ہر گروپ 8 بائٹس کا، صفر سے بھرا جاتا ہے اور `0xFF - بھرنے والے بائٹس کی تعداد` کا نشان لکھا جاتا ہے۔
