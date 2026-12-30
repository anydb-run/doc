# anydb_tuple

PostgreSQL اقدار اور TiKV 9 اسٹوریج فارمیٹ (سطحی فارمیٹ v2، Comparable Datum، `VectorFloat32` اور نسبتی منطقی کلیدیں) کے درمیان انکوڈنگ/ڈیکوڈنگ تہہ۔

مقامی ایگزیکوشن انجن، TiKV کا سطحی اسٹوریج اور Coprocessor DAG سبھی اس تہہ کو شیئر کرتے ہیں، جس سے تحریر اور پڑھائی میں بَیٹ-در-بَیٹ مطابقت یقینی بنتی ہے۔ کلیدیں ہمیشہ نسبتی منطقی کلیدیں ہوتی ہیں؛ `x{keyspace}` پریفکس صرف `kv/tikv` شامل یا ہٹاتا ہے۔

## استعمال

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // سطحی اقدار کمپیکٹ v2 پلوڈ استعمال کرتی ہیں؛ NULL کالم صرف کالم ID ریکارڈ کرتے ہیں۔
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

  // فاصلے f32 کے ذریعے جمع کیے جاتے ہیں، TiKV کے مطابق۔
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: سائن بِٹ الٹ دیا جاتا ہے؛ فلٹ NaN کو نارمل کرکے مثبت لامتناہی سے اوپر ترتیب دیا جاتا ہے۔
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## انٹرفیسز

### رو فارمیٹ v2

- `RowColumn`: کالم کی ID اور کمپیکٹ پلوڈ؛ `None` کا مطلب NULL ہے۔
- `encode_row`: چھوٹی سطحوں کے لیے `u8`/`u16_le` استعمال ہوتے ہیں؛ جب کالم ID 255 سے تجاوز کرے یا پلوڈ 65535 بَیٹس سے زیادہ ہو، تو خودکار طور پر بڑی سطحی فارمیٹ `u32_le` پر سوئچ ہو جاتا ہے۔
- `encode_row_with_checksum_stream`: نارمل شدہ کالم اقدار کو کالم ID کے بڑھتے ہوئے ترتیب میں اسٹریمنگ CRC32 میں لکھتا ہے، 5 یا 9 بَیٹس کا ٹیلر الحاق کرتا ہے، اور پورے عمل میں کوئی درمیانی بفر مختص نہیں کرتا۔
- `RowV2`: پارس ہونے کے بعد کالم ID کے لحاظ سے بائنری سرچ کرتا ہے؛ `get` اور `is_null` دوسرے کالموں کو ڈی سیرلائز نہیں کرتے۔ `verify_checksum_stream` اسٹریمنگ انداز میں چیکسم دوبارہ شمار کرتا ہے اور اس کا ٹیلر چیکسم سے موازنہ کرتا ہے۔

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`۔
- `encode_key` / `encode_value`: بالترتیب قابلِ موازنہ کلید انکوڈنگ اور کمپیکٹ قدر انکوڈنگ تیار کرتے ہیں؛ `encode_key_li` مسلسل متعدد اقدار کو انکوڈ کر سکتا ہے۔
- قابلِ موازنہ کلید انکوڈنگ پہلے `-0.0` کو `+0.0` میں نارمل کرتی ہے، پھر تمام `NaN` (منفی NaN سمیت) کو معیاری مثبت `NaN` میں نارمل کرتی ہے، اور آخر میں سائن بِٹ الٹ دیتی ہے؛ اس لیے `NaN` مثبت لامتناہی سے بڑا اور خود کے برابر ہوتا ہے۔ قدر انکوڈنگ `-0.0` کے سائن اور اصل NaN پلوڈ کو برقرار رکھتی ہے، تاکہ TiKV کے ساتھ بَیٹ-در-بَیٹ مطابقت یقینی ہو۔
- `COMPACT_BYTES` میں لمبائی کے لیے TiKV کا سائن شدہ زیگ زیگ متغیر طول صحیح عدد استعمال ہوتا ہے، نہ کہ غیر سائن شدہ متغیر طول صحیح عدد۔

### ویکٹرز

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ڈائمنشن کے بعد مسلسل `f32_le` اقدار پر مشتمل؛ خالی ویکٹر `[0, 0, 0, 0]` ہوتا ہے۔
- تعمیر اور ڈیکوڈنگ کے دوران `NaN` اور مثبت/منفی لامتناہی کو سختی سے مسترد کیا جاتا ہے۔
- `l1_distance`، `l2_distance`، `inner_product`، `negative_inner_product`: TiKV کے مطابق، `f32` کے ذریعے جمع کیے جاتے ہیں۔
- `l2_norm`: pgvector کے مطابق، `f64` کے ذریعے جمع کیا جاتا ہے۔
- `cosine_distance`: صفر ویکٹر کے لیے `NaN` واپس کرتا ہے۔

### منطقی کلیدیں

- `encode_i64` / `decode_i64`: بِگ اینڈین صحیح عدد، جس کا سب سے زیادہ اہم سائن بِٹ الٹا ہوا ہو۔
- رو کلید: `b't' || encode_i64(table_id) || b"_r" || handle`۔
- انڈیکس کلید: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`۔
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`، جسے `tail_len | 125 | 1 | 127 | u16_be(length) | handle` کے طور پر انکوڈ کیا جاتا ہے؛ جب لمبائی 9 بَیٹس یا اس سے کم ہو، تو TiKV اسے غلطی سے پرانے فارمیٹ کی انکوڈنگ سمجھ سکتا ہے، اس لیے بہت مختصر ہینڈلز مسترد کر دیے جاتے ہیں۔
- `encode_memcmp` / `decode_memcmp`: TiKV کی میموری قابلِ موازنہ اسٹرنگز کو 8 بَیٹس کے بلاکس میں تقسیم کرتے ہیں؛ ناقص حصے کو صفر سے بھرتے ہیں، اور پھر `0xFF - pad_bytes` ٹیگ الحاق کرتے ہیں۔
