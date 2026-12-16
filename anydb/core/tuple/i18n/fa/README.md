# anydb_tuple

لایهٔ رمزگذاری/رمزگشایی میان مقادیر PostgreSQL و فرمت ذخیره‌سازی TiKV 9: فرمت سطر v2، Datum قابل مقایسه، `VectorFloat32` و کلیدهای منطقی نسبی.

موتور اجرای محلی، ذخیره‌سازی سطرها در TiKV و Coprocessor DAG همگی از این لایه استفاده می‌کنند و سازگاری بایت‌به‌بایت میان عملیات نوشتن و خواندن را تضمین می‌کنند. کلیدها همیشه کلیدهای منطقی نسبی هستند؛ پیشوند `x{keyspace}` تنها توسط `kv/tikv` تزریق یا حذف می‌شود.

## کاربرد

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // مقادیر سطر از بارهای مفید فشردهٔ v2 استفاده می‌کنند؛ ستون‌های NULL تنها شناسهٔ ستون را ثبت می‌کنند.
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

  // هسته‌های فاصله در f32 تجمیع می‌شوند، همانند TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum قابل مقایسه: بیت علامت معکوس می‌شود؛ NaN اعداد شناور به‌گونه‌ای نرمال‌سازی می‌شوند که از بی‌نهایت مثبت بزرگ‌تر مرتب شوند.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## رابط‌ها

### فرمت سطر v2

- `RowColumn`: شناسهٔ ستون و بار مفید فشردهٔ آن؛ `None` نشان‌دهندهٔ NULL است.
- `encode_row`: سطرهای کوچک از `u8`/`u16_le` استفاده می‌کنند؛ هنگامی که شناسهٔ ستون از 255 یا بار مفید از 65535 بایت بیشتر شود، به‌طور خودکار به `u32_le` مخصوص سطرهای بزرگ تغییر می‌کند.
- `encode_row_with_checksum_stream`: مقادیر نرمال‌سازی‌شدهٔ ستون‌ها را به ترتیب صعودی شناسهٔ ستون در یک جریان CRC32 می‌نویسد، یک پیوست 5 بایتی یا 9 بایتی اضافه می‌کند و در تمام طول فرآیند هیچ بافر میان‌دستی تخصیص نمی‌دهد.
- `RowV2`: پس از تجزیه، جست‌وجوی دودویی بر اساس شناسهٔ ستون انجام می‌دهد؛ `get` و `is_null` ستون‌های دیگر را تجزیه نمی‌کنند. `verify_checksum_stream` چک‌سام را به‌صورت جریانی دوباره محاسبه کرده و با پیوست مقایسه می‌کند.

### Datum قابل مقایسه

- `KeyDatum`: `Null`، `Bytea`، `Int`، `Uint`، `Float`، `Decimal`، `Duration`، `Json`، `Vector`، `Min`، `Max`.
- `encode_key` / `encode_value`: به‌ترتیب رمزگذاری کلید قابل مقایسه و رمزگذاری مقدار فشرده تولید می‌کنند؛ `encode_key_li` چندین مقدار را پشت سر هم رمزگذاری می‌کند.
- کدگذاری کلیدهای قابل مقایسه ابتدا `-0.0` را به `+0.0` نرمال‌سازی می‌کند، سپس تمام مقادیر `NaN` (از جمله NaN منفی) را به `NaN` مثبت استاندارد تبدیل می‌کند و در نهایت بیت علامت را معکوس می‌کند؛ بنابراین `NaN` از مثبت بی‌نهایت بزرگ‌تر و با خودش برابر در نظر گرفته می‌شود. کدگذاری مقدار، علامت `-0.0` و محتوای اصلی NaN را حفظ می‌کند تا سازگاری بایت‌به‌بایت با TiKV تضمین شود.
- طول در `COMPACT_BYTES` از متغیر-عدد صحیح زیگ‌زاگِ امضادار TiKV استفاده می‌کند، نه از متغیر-عدد صحیح بدون امضا.

### بردارها

- `VectorFloat32` / `VectorFloat32Ref`: بعد `u32_le` به‌دنبال مقادیر پیوسته `f32_le`؛ یک بردار خالی به‌صورت `[0, 0, 0, 0]` است.
- ساخت و رمزگشایی، `NaN` و مثبت/منفی بی‌نهایت را به‌طور دقیق رد می‌کنند.
- `l1_distance`، `l2_distance`، `inner_product` و `negative_inner_product`: همانند TiKV، جمع‌ها را در `f32` انجام می‌دهند.
- `l2_norm`: همانند pgvector، جمع‌ها را در `f64` انجام می‌دهد.
- `cosine_distance`: برای بردارهای صفر، `NaN` را برمی‌گرداند.

### کلیدهای منطقی

- `encode_i64` / `decode_i64`: اعداد صحیح بزرگ‌اندازه‌دار (big-endian) با معکوس‌شدن بیت علامتِ پرارزش‌ترین.
- کلید ردیف: `b't' || encode_i64(table_id) || b"_r" || handle`.
- کلید نمایه: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`، به‌صورت `tail_len | 125 | 1 | 127 | u16_be(length) | handle` کدگذاری می‌شود؛ وقتی طول ۹ بایت یا کمتر باشد، TiKV ممکن است آن را به‌اشتباه به‌عنوان کدگذاری قدیمی بخواند، بنابراین دستگیره‌های بیش‌ازحد کوتاه رد می‌شوند.
- `encode_scope_datum`: در حالت A، `_scope_id` به‌صورت `[0x04, u64_be(scope_id)]` کدگذاری می‌شود؛ `scope_range` / `scope_index_range` بازه نیمه‌باز مربوط به آن محدوده را تولید می‌کند و حد بالای `u64::MAX` به‌صورت `[0x05]` کدگذاری می‌شود.
- `encode_memcmp` / `decode_memcmp`: رشته‌های قابل مقایسه درون‌حافظه‌ای TiKV که در بلوک‌های ۸ بایتی گروه‌بندی شده، با صفر پر شده و پس از آن نشانگر `0xFF - pad_bytes` قرار می‌گیرد.
