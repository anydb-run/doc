# anydb_tuple

لایهٔ رمزگذاری و رمزگشایی میان مقادیر PostgreSQL و فرمت ذخیره‌سازی TiKV 9: Row Format v2، Datum قابل‌مقایسه، `VectorFloat32` و کلیدهای منطقی نسبی.

موتور اجرای محلی، ذخیره‌سازی سطرهای TiKV و DAG پردازش‌کنندهٔ جانبی (Coprocessor) همگی از این لایه استفاده می‌کنند و تطابق بایت‌به‌بایت نوشتن و خواندن را تضمین می‌کنند. کلیدها همواره کلیدهای منطقی نسبی هستند و پیشوند `x{keyspace}` را فقط `kv/tikv` وارد یا حذف می‌کند.

## استفاده

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // مقادیر سطر از بار مفید فشردهٔ v2 استفاده می‌کنند و ستون‌های NULL فقط شناسهٔ ستون را ثبت می‌کنند.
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

  // هسته‌های فاصله مطابق TiKV با `f32` جمع می‌شوند.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum قابل‌مقایسه: بیت علامت معکوس می‌شود؛ NaN ممیز شناور پس از نرمال‌سازی، بالاتر از مثبت‌بی‌نهایت مرتب می‌شود.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## رابط‌ها

### فرمت سطر v2

- `RowColumn`: شناسهٔ ستون و بار مفید فشردهٔ یک ستون؛ `None` به‌معنای NULL است.
- `encode_row`: سطرهای کوچک با `u8`/`u16_le` کدگذاری می‌شوند؛ اگر شناسهٔ ستون از 255 یا بار مفید از 65535 بایت فراتر رود، به‌طور خودکار به فرمت سطر بزرگ با `u32_le` تغییر می‌یابد.
- `encode_row_with_checksum_stream`: مقادیر ستون‌های نرمال‌شده را در ترتیب صعودی شناسهٔ ستون در CRC32 جریان‌ای می‌نویسد و 5 یا 9 بایت پایانی را الحاق می‌کند؛ در سراسر فرایند بافر میانی تخصیص داده نمی‌شود.
- `RowV2`: پس از تجزیه، جست‌وجوی دودویی بر اساس شناسهٔ ستون انجام می‌شود؛ `get` و `is_null` هیچ‌یک ستون‌های دیگر را بازتجزیه نمی‌کنند. `verify_checksum_stream` مجموع کنترل را به‌صورت جریان‌ای دوباره محاسبه و با بخش پایانی مقایسه می‌کند.

### Datum قابل‌مقایسه

- `KeyDatum`: `Null`، `Bytea`، `Int`، `Uint`، `Float`، `Decimal`، `Duration`، `Json`، `Vector`، `Min`، `Max`.
- `encode_key` / `encode_value`: به‌ترتیب کد کلید قابل‌مقایسه و کد مقدار فشرده تولید می‌کنند؛ `encode_key_li` چندین مقدار را پشت‌سرهم کدگذاری می‌کند.
- کدگذاری کلید قابل‌مقایسه ابتدا `-0.0` را به `+0.0` نرمال می‌کند، سپس همهٔ `NaN` (از جمله NaN منفی) را به NaN استاندارد مثبت تبدیل و در نهایت بیت علامت را معکوس می‌کند؛ بنابراین `NaN` از مثبت‌بی‌نهایت بزرگ‌تر و با خودش برابر است. کدگذاری مقدار علامت `-0.0` و بار مفید اصلی NaN را حفظ می‌کند و با TiKV بایت‌به‌بایت مطابقت دارد.
- طول `COMPACT_BYTES` از zig-zag varint امضادار TiKV استفاده می‌کند، نه از varint بدون‌امضا.

### بردارها

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` برای بعد به‌علاوهٔ دنبالهٔ پیوستهٔ `f32_le`؛ بردار خالی به‌صورت `[0, 0, 0, 0]` است.
- ساخت و رمزگشایی به‌سختی `NaN` و مثبت/منفی‌بی‌نهایت را رد می‌کنند.
- `l1_distance`، `l2_distance`، `inner_product`، `negative_inner_product`: مطابق TiKV با `f32` جمع می‌شوند.
- `l2_norm`: مطابق pgvector با `f64` جمع می‌شود.
- `cosine_distance`: برای بردار صفر `NaN` برمی‌گرداند.

### کلیدهای منطقی

- `encode_i64` / `decode_i64`: عدد صحیح big-endian که بالاترین بیت علامتش معکوس شده است.
- کلید سطر: `b't' || encode_i64(table_id) || b"_r" || handle`.
- کلید شاخص: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || مقدار ستون || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`، `tail_len | 125 | 1 | 127 | u16_be(طول) | handle`؛ اگر طول از 9 بایت فراتر نرود، TiKV آن را به‌اشتباه کدگذاری قدیمی می‌خواند، بنابراین handleهای خیلی کوتاه رد می‌شوند.
- `encode_scope_datum`: در حالت A، `_scope_id` به‌صورت `[0x04, u64_be(scope_id)]` کدگذاری می‌شود؛ `scope_range` / `scope_index_range` بازهٔ نیمه‌باز مربوط به آن scope را مشخص می‌کنند و حد بالای `u64::MAX` به‌صورت `[0x05]` است.
- `encode_memcmp` / `decode_memcmp`: رشته‌های قابل‌مقایسه در حافظهٔ TiKV، گروه‌های 8 بایتی، تکمیل‌شده با صفر و با نشانگر `0xFF - تعداد بایت‌های پرکننده`.
