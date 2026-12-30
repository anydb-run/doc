# anydb_tuple

لایهٔ کدگذاری/کدگشایی میان مقادیر PostgreSQL و فرمت ذخیره‌سازی TiKV 9 (فرمت سطر v2، Comparable Datum، `VectorFloat32` و کلیدهای منطقی نسبی).

موتور اجرای محلی، ذخیره‌سازی سطرها در TiKV و DAG پردازش‌کنندهٔ همکار همگی از این لایه استفاده می‌کنند تا یکسانی بایتی میان نوشتن و خواندن تضمین شود. کلیدها همواره کلیدهای منطقی نسبی هستند؛ پیشوند `x{keyspace}` را فقط `kv/tikv` وارد یا حذف می‌کند.

## کاربرد

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // مقادیر سطر از بار مفید فشردهٔ v2 استفاده می‌کنند؛ ستون‌های NULL فقط شناسهٔ ستون را ثبت می‌کنند.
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

  // هسته‌های فاصله با f32 و مطابق TiKV جمع می‌شوند.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: بیت علامت معکوس می‌شود؛ NaNهای ممیز شناور نرمال‌سازی می‌شوند تا بالاتر از مثبت‌بی‌نهایت مرتب شوند.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## رابط‌ها

### فرمت سطر v2

- `RowColumn`: شناسهٔ ستون و بار مفید فشرده آن؛ `None` نشان‌دهندهٔ NULL است.
- `encode_row`: سطرهای کوچک از `u8`/`u16_le` استفاده می‌کنند؛ وقتی شناسهٔ ستون از 255 یا بار مفید از 65535 بایت بیشتر شود، به‌طور خودکار به فرمت سطر بزرگ `u32_le` تغییر می‌کند.
- `encode_row_with_checksum_stream`: مقادیر نرمال‌شدهٔ ستون را به ترتیب صعودی شناسهٔ ستون در CRC32 جریان‌ای می‌نویسد و انتهای 5 یا 9 بایتی را اضافه می‌کند؛ در سراسر این فرایند بافر میانی تخصیص داده نمی‌شود.
- `RowV2`: پس از تجزیه، جست‌وجوی دودویی بر اساس شناسهٔ ستون انجام می‌شود؛ `get` و `is_null` ستون‌های دیگر را بازتجزیه نمی‌کنند. `verify_checksum_stream` مجموع کنترل را به‌صورت جریان‌ای دوباره محاسبه کرده و با مجموع کنترل انتهای داده مقایسه می‌کند.

### Comparable Datum

- `KeyDatum`: `Null`، `Bytea`، `Int`، `Uint`، `Float`، `Decimal`، `Duration`، `Json`، `Vector`، `Min`، `Max`.
- `encode_key` / `encode_value`: به‌ترتیب کد کلید قابل‌مقایسه و کد فشردهٔ مقدار را تولید می‌کنند؛ `encode_key_li` می‌تواند چندین مقدار را پی‌درپی کدگذاری کند.
- کدگذاری کلید قابل‌مقایسه ابتدا `-0.0` را به `+0.0` نرمال می‌کند، سپس همهٔ `NaN`ها (از جمله NaN منفی) را به `NaN` مثبت استاندارد نرمال می‌کند و در نهایت بیت علامت را معکوس می‌سازد؛ بنابراین `NaN` از مثبت‌بی‌نهایت بزرگ‌تر است و با خود برابر است. کدگذاری مقدار اما علامت `-0.0` و بار مفید اصلی NaN را حفظ می‌کند تا یکسانی بایت‌به‌بایت با TiKV برقرار بماند.
- طول در `COMPACT_BYTES` از عدد صحیح متغیردار علامت‌دار zig-zag مخصوص TiKV استفاده می‌کند، نه از عدد صحیح متغیردار بدون علامت.

### بردارها

- `VectorFloat32` / `VectorFloat32Ref`: از یک بُعد `u32_le` به‌دنبال مقادیر پی‌درپی `f32_le` تشکیل شده‌اند؛ بردار خالی برابر `[0, 0, 0, 0]` است.
- در زمان ساخت و کدگشایی، `NaN` و مثبت/منفی‌بی‌نهایت به‌شدت رد می‌شوند.
- `l1_distance`، `l2_distance`، `inner_product`، `negative_inner_product`: مطابق TiKV و با جمع‌کردن به `f32` محاسبه می‌شوند.
- `l2_norm`: مطابق pgvector و با جمع‌کردن به `f64` محاسبه می‌شود.
- `cosine_distance`: برای بردار صفر `NaN` برمی‌گرداند.

### کلیدهای منطقی

- `encode_i64` / `decode_i64`: اعداد صحیح بزرگ‌اندازهٔ بایتهای اول هستند و بیت علامت بااهمیت‌ترین‌شان معکوس می‌شود.
- کلید ردیف: `b't' || encode_i64(table_id) || b"_r" || handle`.
- کلیدهای نمایه: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: همان `IndexValueForClusteredIndexVersion1` است و به‌صورت `tail_len | 125 | 1 | 127 | u16_be(length) | handle` کدگذاری می‌شود؛ وقتی طول 9 بایت یا کمتر باشد، TiKV ممکن است آن را به‌اشتباه به‌عنوان کدگذاری نسخهٔ قدیمی بخواند؛ بنابراین دستگیره‌های بیش‌ازحد کوتاه رد می‌شوند.
- `encode_memcmp` / `decode_memcmp`: رشته‌های قابل‌مقایسهٔ حافظه در TiKV را به بلوک‌های 8 بایتی تقسیم می‌کنند؛ بلوک‌های ناکافی با صفر پر می‌شوند و سپس نشانگر `0xFF - pad_bytes` افزوده می‌شود.
