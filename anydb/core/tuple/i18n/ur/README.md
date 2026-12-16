# anydb_tuple

پوسٹ گری ایس کیول کی قدریں اور TiKV 9 اسٹوریج فارمیٹ کے درمیان انکوڈنگ/ڈیکوڈنگ تہہ: رو فارمیٹ v2، قابلِ موازنہ Datum، `VectorFloat32`، اور نسبتی منطقی کلیدیں۔

مقامی ایگزیکوشن انجن، TiKV رو اسٹوریج، اور Coprocessor DAG سبھی اس تہہ کو شیئر کرتے ہیں، جس سے لکھنے اور پڑھنے کے درمیان بائٹ بہ بائٹ مطابقت یقینی بنتی ہے۔ کلیدیں ہمیشہ نسبتی منطقی کلیدیں ہوتی ہیں؛ `x{keyspace}` پریفکس صرف `kv/tikv` ہی داخل کرتا یا ہٹاتا ہے۔

## استعمال

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // رو کی قدریں کمپیکٹ v2 پیلوڈ استعمال کرتی ہیں؛ NULL کالمز میں صرف کالم ID ریکارڈ ہوتا ہے۔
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

  // فاصلے کے کرنل f32 میں جمع ہوتے ہیں، جیسے TiKV میں۔
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // قابلِ موازنہ Datum: سائن بیٹ الٹ دیا جاتا ہے؛ فلوٹنگ پوائنٹ NaN کو مثبت لامتناہی سے اوپر سورت کرنے کے لیے نارملائز کیا جاتا ہے۔
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## انٹرفیسز

### رو فارمیٹ v2

- `RowColumn`: کسی کالم کی ID اور کمپیکٹ پیلوڈ؛ `None` کا مطلب NULL ہے۔
- `encode_row`: چھوٹی روں میں `u8`/`u16_le` استعمال ہوتے ہیں؛ جب کسی کالم کی ID 255 سے تجاوز کرے یا پیلوڈ 65535 بائٹس سے بڑا ہو، تو یہ خودکار طور پر بڑی رو کے `u32_le` پر منتقل ہو جاتا ہے۔
- `encode_row_with_checksum_stream`: نارملائزڈ کالم قدریں بڑھتی ہوئی کالم-ID ترتیب میں اسٹریمنگ CRC32 میں لکھتا ہے، 5 بائٹ یا 9 بائٹ کا ٹرلر ضمیمہ کرتا ہے، اور پورے عمل کے دوران کوئی درمیانی بفر مختص نہیں کرتا۔
- `RowV2`: پارسنگ کے بعد کالم ID کے لحاظ سے بائنری سرچ کرتا ہے؛ `get` اور `is_null` دوسرے کالمز کو ڈی سیرلائز نہیں کرتے۔ `verify_checksum_stream` اسٹریمنگ انداز میں چیکسم دوبارہ شمار کرتا ہے اور ٹرلر سے اس کا موازنہ کرتا ہے۔

### قابلِ موازنہ Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`۔
- `encode_key` / `encode_value`: بالترتیب قابلِ موازنہ کلید انکوڈنگ اور کمپیکٹ قدر انکوڈنگ تیار کرتے ہیں؛ `encode_key_li` متعدد قدریں مسلسل انکوڈ کرتا ہے۔
- قابلِ موازنہ کلید انکوڈنگ پہلے `-0.0` کو `+0.0` میں نارملائز کرتی ہے، پھر تمام `NaN` (منفی NaN سمیت) کو معیاری مثبت `NaN` میں نارملائز کرتی ہے، اور آخر میں سائن بٹ کو الٹ دیتی ہے؛ اس طرح `NaN` مثبت لامحدود سے بڑا اور خود کے برابر شمار ہوتا ہے۔ ویلیو انکوڈنگ `-0.0` کے سائن اور اصل NaN پیلوڈ کو برقرار رکھتی ہے، تاکہ TiKV کے ساتھ بائٹ در بائٹ مطابقت یقینی بنے۔
- `COMPACT_BYTES` میں لمبائی TiKV کے سائن شدہ زیگ-زیگ ویئرینٹ کو استعمال کرتی ہے، نہ کہ اَن سائن ویئرینٹ کو۔

### ویکٹرز

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ڈائمنشن کے بعد مسلسل `f32_le` قدریں؛ خالی ویکٹر `[0, 0, 0, 0]` ہوتا ہے۔
- تعمیر اور ڈیکوڈنگ `NaN` اور مثبت/منفی لامحدود کو سختی سے مسترد کرتی ہیں۔
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV کی طرح `f32` میں جمع کیے جاتے ہیں۔
- `l2_norm`: pgvector کی طرح `f64` میں جمع کیا جاتا ہے۔
- `cosine_distance`: صفر ویکٹرز کے لیے `NaN` واپس کرتا ہے۔

### منطقی کلیدیں

- `encode_i64` / `decode_i64`: بِگ-اینڈین صحیح اعداد، جن کا سب سے زیادہ اہم سائن بٹ الٹا ہوا ہو۔
- رو کلید: `b't' || encode_i64(table_id) || b"_r" || handle`۔
- انڈیکس کلید: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`۔
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`، جسے `tail_len | 125 | 1 | 127 | u16_be(length) | handle` کے طور پر انکوڈ کیا جاتا ہے؛ جب لمبائی 9 بائٹس یا اس سے کم ہو تو TiKV اسے غلطی سے پرانے انکوڈنگ کے طور پر پڑھ سکتا ہے، اس لیے حد سے زیادہ مختصر ہینڈلز مسترد کر دیے جاتے ہیں۔
- `encode_scope_datum`: موڈ A میں، `_scope_id` کو `[0x04, u64_be(scope_id)]` کے طور پر انکوڈ کیا جاتا ہے؛ `scope_range` / `scope_index_range` اس اسکوپ کے لیے نیم کھلا وقفہ فراہم کرتا ہے، جس کی بالائی حد `u64::MAX` کو `[0x05]` کے طور پر انکوڈ کیا جاتا ہے۔
- `encode_memcmp` / `decode_memcmp`: TiKV کے میموری میں قابلِ موازنہ اسٹرنگز، 8 بائٹس کے بلاکس میں گروپ کیے گئے، صفر سے پَیڈ کیے گئے، اور ان کے بعد `0xFF - pad_bytes` مارکر موجود ہوتا ہے۔
