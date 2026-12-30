# ultra_loglog

کتابخانهٔ برآورد کاردینالیت UltraLogLog با پشتیبانی از `no_std` و `alloc`، پیاده‌سازی کدگذاری رجیستر ۸ بیتی و برآوردگر بسته‌شکل FGRA مطرح‌شده توسط Otmar Ertl در VLDB 2024.

استفاده از [fearless_simd](https://crates.io/crates/fearless_simd) برای شتاب‌دهی وکتوری ادغام رجیسترها، [libm](https://crates.io/crates/libm) برای محاسبات ریاضی بدون کتابخانهٔ استاندارد، و [ihash](https://crates.io/crates/ihash) برای هش بایتی پیش‌فرض.

## ارزیابی عملکرد

نتایج اندازه‌گیری واقعی اجرای آزمون‌های معیار در بیلد انتشار روی Apple Silicon به‌شرح زیر است.

نرخ عبور ادغام (مقایسهٔ پیاده‌سازی وکتوری‌شده و اسکالار مرجع):

- `p=10` (رجیستر 1024 بایتی): وکتوری `91.5 ns` (`11.19 GB/s`)، اسکالار `941.9 ns`، شتاب `10.30x`
- `p=12` (رجیستر 4096 بایتی): وکتوری `370.9 ns` (`11.04 GB/s`)، اسکالار `4150.9 ns`، شتاب `11.19x`
- `p=14` (رجیستر 16384 بایتی): وکتوری `1488.4 ns` (`11.01 GB/s`)، اسکالار `26190.1 ns`، شتاب `17.60x`

نرخ عبور درج تک‌تایی و درج دسته‌ای با گسترش چهارتایی (۱ میلیون هش تصادفی 64 بیتی):

- `p=10`: تک‌تایی `1.75 ns/op` (`570.5 M/s`)، دسته‌ای `1.59 ns/op` (`630.5 M/s`)
- `p=12`: تک‌تایی `2.32 ns/op` (`431.2 M/s`)، دسته‌ای `2.16 ns/op` (`463.4 M/s`)
- `p=14`: تک‌تایی `3.79 ns/op` (`263.6 M/s`)، دسته‌ای `3.44 ns/op` (`290.7 M/s`)

ارزیابی دقت (کاردینالیت `100000`، 256 آزمایش مستقل):

- `p=10` (حافظه 1024 بایت): انحراف میانگین `-0.034%`، خطای نسبی استاندارد اندازه‌گیری‌شده `2.304%`، مقدار تئوری `2.444%`، مقدار تئوری HyperLogLog با حافظهٔ هم‌اندازه `3.250%`
- `p=12` (حافظه 4096 بایت): انحراف میانگین `-0.162%`، خطای نسبی استاندارد اندازه‌گیری‌شده `1.200%`، مقدار تئوری `1.222%`، مقدار تئوری HyperLogLog با حافظهٔ هم‌اندازه `1.625%`

## ویژگی‌ها

- محدودهٔ پارامتر دقت به `4..=20` محدود است؛ در صورت خارج از محدوده یا عدم تطابق دقت، خطا به‌صراحت برمی‌گردد
- رجیستر تک‌بایتی با `(k << 2) | h` کدگذاری می‌شود؛ `0` نمایندهٔ اسلات خالی، ۶ بیت بالاتر رتبهٔ اصلی و ۲ بیت پایین‌تر بیت‌های تاریخی فرعی را ثبت می‌کنند
- درج و ادغام از قوانین مشترک انتقال رجیستر استفاده می‌کنند و قاعدهٔ جابه‌جایی، انجمن و ایدمپوتانس را برآورده می‌سازند
- هستهٔ ادغام با دستورات وکتوری بدون شاخه پیاده‌سازی شده و بایت‌به‌بایت معادل پیاده‌سازی مرجع اسکالار است
- فرمت سریالی با عدد جادویی، نسخه، فیلدهای رزرو و اعتبارسنجی صلاحیت رجیستر، پشتیبانی از برآورد مستقیم از طریق دیدگاه وام‌دادهٔ بدون کپی
- پیاده‌سازی Rust امن خالص، بدون `unsafe`

## نمایش استفاده

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // نوشتن مجموعهٔ کلیدهای متقاطع به دو اسکیچ مستقل.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // استفاده از ادغام وکتوری رجیسترها.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // سریالی‌سازی و اعتبارسنجی و خواندن از طریق دیدگاه وام‌دادهٔ بدون کپی.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## توضیح رابط

- `MIN_PRECISION`، `MAX_PRECISION`، `HEADER_LEN`: ثابت‌های مرز دقت و طول سربرگ سریالی
- `UltraLogLog`: اسکیچ قابل‌تغییر برآورد کاردینالیت، ارائه‌دهندهٔ `new`، `add_hash`، `add_key`، `add_hash_batch`، `merge`، `estimate`، `precision`، `len`، `is_empty`، `clear`، `as_bytes`، `to_bytes`، `from_bytes`، `as_ref`
- `UltraLogLogRef`: دیدگاه خواندنی بدون کپی بر پایهٔ بایت‌های سریالی، ارائه‌دهندهٔ `from_bytes`، `precision`، `estimate`، `as_bytes`، `is_empty`
- `merge_bytes`: تابع ادغام بایت‌های رجیستر درجا بر پایهٔ دستورات وکتوری
- `merge_bytes_scalar`، `merge_reg_scalar`: توابع ادغام اسکالار مرجع، برای اعتبارسنجی معادل بودن و ارزیابی مقایسه‌ای
- `Error`: حاشهٔ خطای بازگردانده‌شده در صورت شکست اعتبارسنجی پارامتر، ادغام و سریالیزه‌سازی معکوس، پیاده‌ساز `Display` و `core::error::Error`
