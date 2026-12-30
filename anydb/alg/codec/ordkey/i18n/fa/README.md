# ordkey

کتابخانهٔ کدگذاری کلیدهای تاپلی با نگاشت یک‌به‌یک و حفظ ترتیب، ویژهٔ موتورهای ذخیره‌سازی، لایهٔ نمایه و متادادهٔ اشیاء؛ از `no_std` و Rust کاملاً امن پشتیبانی می‌کند و با بهره‌گیری از [fearless_simd](https://crates.io/crates/fearless_simd)، اسکن بایت صفر و مکمل‌گیری بیتی را شتاب می‌دهد.

ویژگی‌های تک‌تک‌بودن، عدم وجود پیشوند و هم‌ریختیِ کاملاً مرتب‌نگهدار را برآورده می‌کند؛ هر تاپلِ الحاق‌شده به‌صورت منحصربه‌فرد و برگشت‌پذیر رمزگشایی می‌شود و هیچ جداکنندهٔ اکتشافی یا حدسِ کوتاه‌سازی در آن وجود ندارد.

## ویژگی‌ها

- نگاشت ترتیب کامل برای مقادیر عددی با عرض ثابت: اعداد صحیح بدون علامت، اعداد صحیح علامت‌دار با وارونگی بیت علامت، اعداد شناور IEEE-754 با ترتیب کامل و مقادیر بولی را پوشش می‌دهد؛ همچنین نسخهٔ نزولیِ کاملاً مرتبِ مبتنی بر مکمل‌گیری بیتی را پشتیبانی می‌کند.
- کدگذاری بایتی متغیرطول بدون تبدیل صفر: در ترتیب صعودی، `0x00` به `0x00 0xFF` تبدیل و با `0x00 0x00` پایان می‌یابد؛ ورودی‌های معمولیِ فاقد بایت صفر تنها ۲ بایت اضافه مصرف می‌کنند و در ترتیب نزولی، مکمل بیتیِ دقیقِ آن‌ها تولید می‌شود.
- کران بالای دقیقِ پیشوند: `prefix_end` و `bytes_prefix_bounds` حداقل کران بالای متضاد را محاسبه می‌کنند؛ ورودیِ تماماً `0xFF` نیز صراحتاً `None` برمی‌گرداند تا از بازگشتِ پنهان جلوگیری شود.
- رمزگشاییِ کاملاً استاندارد: `KeyCursor` و رمزگشای بایتی، کوتاه‌سازی، تبدیل‌های نامعتبر، مقادیر بولی نادرست و بایت‌های اضافیِ انتهایی را رد می‌کند.
- پیاده‌سازیِ فاقد `unsafe` که در محیط‌های `no_std` همراه با `alloc` قابل اجراست.

## نمونهٔ استفاده

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // کدگذاری تاپلِ نسخهٔ یک شیء مرکب: (برچسب دامنه، شمارهٔ سطل، کلید شیء، برچسب زمانیِ نزولی).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // محاسبهٔ بازهٔ پیشوندیِ دقیق و نیمه‌باز برای پشتیبانی از جست‌وجوی پرش‌دارِ با جمع‌کردن جداکننده‌ها.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## توضیحات رابط

- `KeyEncoder`: کدگذار تاپلِ زنجیره‌ای که انواع صعودی و نزولیِ پایه‌ها، رشته‌های بایتیِ پایانی و پیشوندهای غیرپایانی را پشتیبانی می‌کند.
- `KeySink`: انتزاعی برای خروجیِ کدگذار که به‌طور پیش‌فرض `Vec<u8>` را پیاده‌سازی می‌کند.
- `KeyCursor`: رمزگشای ترتیبیِ بدون کپی که تابع `finish` آن به‌دقت بررسی می‌کند هیچ بایتِ باقیمانده‌ای در انتها وجود ندارد.
- `encode_bytes`، `encode_bytes_prefix`، `encode_bytes_desc`، `encode_bytes_desc_prefix`، `decode_bytes` و `decode_bytes_desc`: توابع مستقل برای کدگذاری و رمزگشاییِ فیلدهای بایتی.
- `prefix_end`، `prefix_end_into`، `prefix_end_in_place`، `next_key` و `bytes_prefix_bounds`: توابع محاسبهٔ کران بالای نیمه‌بازِ دقیقِ پیشوند، افزایش درجا، دنبال‌هٔ مستقیم و بازه.
- `encode_*_arr`، `encode_*_desc_arr`، `decode_*_arr` و `decode_*_desc_arr`: توابع کدگذاری و رمزگشاییِ بدون تخصیص برای آرایه‌های پشته‌ایِ با طول ثابت.
- `first_byte`، `first_zero`، `last_non_byte` و `invert_copy`: توابع کمکی برای اسکن بایتیِ برداری و مکمل‌گیری بیتی.
- `Error`: تعدادی برای خطاهای کدگذاری و رمزگشایی که `Display` و `core::error::Error` را پیاده‌سازی می‌کند.
