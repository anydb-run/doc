# myers_dist

کتابخانه‌ای برای فاصله ویرایشی موازی بیتی Myers و فاصله لِوِنشتاینِ وزنی نواری Ukkonen با پشتیبانی از `no_std`، مجهز به جداسازی پیشوندها و پسوندهای مشترک مبتنی بر [fearless_simd](https://crates.io/crates/fearless_simd).

در سناریوهای هزینه واحد، مسیر موازی بیتی Myers اجرا می‌شود؛ در سناریوهای وزن دلخواه غیرمنفی و قطع‌شدگی با آستانه، برنامه‌ریزی پویای نواری نامتقارن Ukkonen اجرا می‌شود و معناشناسی آن با `levenshtein` و `levenshtein_less_equal` در PostgreSQL یکسان است.

## ارزیابی عملکرد

محیط ارزیابی Apple M2 Max بود و نتایج با پیکربندی `bench` (بهینه‌سازی هنگام لینک‌کردن کامل) به‌صورت واقعی اندازه‌گیری شد؛ اثرانگشت تأییدیه در تمام مسیرها یکسان بود.

- طول ASCII برابر 16: Myers به‌مدت 63.12 ns، برنامه‌ریزی پویای اسکالر به‌مدت 250.68 ns (شتاب 3.97 برابری)
- طول ASCII برابر ۶۴: Myers به‌مدت 277.41 ns، برنامه‌ریزی پویای اسکالر به‌مدت 3581.13 ns (شتاب 12.91 برابری)
- طول ASCII برابر ۱۲۸: Myers به‌مدت 857.79 ns، برنامه‌ریزی پویای اسکالر به‌مدت 18604.90 ns (شتاب 21.69 برابری)
- طول ASCII برابر ۲۵۵: Myers به‌مدت 2176.60 ns، برنامه‌ریزی پویای اسکالر به‌مدت 69448.55 ns (شتاب 31.91 برابری)
- طول Unicode برابر ۱۶: برش کاراکترها به‌مدت 80.02 ns، رشته‌ها به‌مدت 122.71 ns، برنامه‌ریزی پویای اسکالر به‌مدت 337.07 ns (شتاب 4.21 برابری)
- طول Unicode برابر ۶۴: برش کاراکترها به‌مدت 369.12 ns، رشته‌ها به‌مدت 650.58 ns، برنامه‌ریزی پویای اسکالر به‌مدت 4393.22 ns (شتاب 11.90 برابری)
- طول Unicode برابر ۱۲۸: برش کاراکترها به‌مدت 1620.96 ns، رشته‌ها به‌مدت 1163.87 ns، برنامه‌ریزی پویای اسکالر به‌مدت 18795.30 ns (شتاب 11.60 برابری)
- طول Unicode برابر ۲۵۵: برش کاراکترها به‌مدت 3309.11 ns، رشته‌ها به‌مدت 4949.59 ns، برنامه‌ریزی پویای اسکالر به‌مدت 72872.69 ns (شتاب 22.02 برابری)
- پیشوند مشترک ۲۵۶ بایت (ناهماهنگی در موقعیت ۲۴۰): مسیر برداری به‌مدت 6.69 ns، مسیر اسکالر به‌مدت 95.93 ns (شتاب 14.33 برابری)

## قابلیت‌ها

- پیشوندها و پسوندهای مشترک ابتدا با SIMD جداسازی می‌شوند و رشته‌های UTF-8 بر اساس مرزهای کاراکتر همگرا می‌شوند تا طول محاسبات اصلی کاهش یابد.
- برای هزینه واحد از الگوریتم موازی بیتی Myers استفاده می‌شود: ورودی‌های کوتاه از مسیر تک‌کلمه‌ای، ورودی‌های متوسط از بلوک‌های چندکلمه‌ای روی پشته و ورودی‌های بسیار طولانی در صورت فعال‌بودن `alloc` به تخصیص روی heap بازمی‌گردند.
- از وزن‌های دلخواه غیرمنفی برای درج، حذف و جایگزینی و نیز قطع‌شدگی با آستانه پشتیبانی می‌کند؛ پهنای باند را بر اساس جابه‌جایی واقعی قطری محدود می‌کند و هزینه‌های صفر و وزن‌های نامتقارن را به‌درستی پردازش می‌کند.
- پیاده‌سازی کاملاً امن Rust با صفر `unsafe`؛ حتی با غیرفعال‌کردن `alloc` نیز در محدوده ظرفیت پشته و بدون تخصیص اجرا می‌شود.

## نمونه استفاده

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // فاصله ویرایشی بایتی با هزینه واحد (موازی بیتی Myers).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // طول پیشوند و پسوند مشترک با SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // فاصله ویرایشی Unicode برای رشته‌های UTF-8.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // فاصله لِوِنشتاینِ وزنی منطبق با معناشناسی PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // رد کردن وزن‌های منفی.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## توضیحات رابط

- `Cost`: ساختار وزن‌های عملیات غیرمنفی شامل فیلدهای `ins`، `del`، `sub` و همچنین `UNIT`، `new`، `try_new` و `is_unit`.
- `Error`: تعدادی خطا شامل `NegativeCost`، `InputTooLong` و `Overflow` که `Display` و `core::error::Error` را پیاده‌سازی می‌کند.
- `edit_bytes`: فاصله ویرایشی برش بایتی با هزینه واحد (نیازمند فعال‌کردن قابلیت `alloc`).
- `try_edit_bytes`، `try_edit_chars` و `try_edit_str`: فاصله‌های ویرایشی با هزینه واحد که خطا برمی‌گردانند و از فراخوانی بدون تخصیص در `no_std` پشتیبانی می‌کنند.
- `try_distance_bytes`، `try_distance_chars` و `try_distance_str`: فاصله ویرایشی دقیق و وزنی با هر وزن غیرمنفی.
- `try_distance_bytes_less_equal`، `try_distance_chars_less_equal` و `try_distance_str_less_equal`: فاصله ویرایشی وزنی با قطع‌شدگی بر اساس آستانه که `min(distance, max_d + 1)` را برمی‌گرداند.
- `common_prefix_len` و `common_suffix_len`: محاسبه طول بیشینه پیشوند و پسوند مشترک بایتی با استفاده از دستورات برداری.
