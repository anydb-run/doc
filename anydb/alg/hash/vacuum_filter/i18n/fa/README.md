# vacuum_filter

فیلتر Vacuum پویا، با پشتیبانی از نوشتن، کوئری و حذف در بار بالا، هدف‌گذاری‌شده برای سناریوهای `no_std` و برداری‌سازی قابل انتقال.

بر مبنای آدرس‌دهی Alternate Range و نگاشت تقابلی تقارنی Wang & Zhou (VLDB)، هم‌زمان با حفظ محلی‌بودگی، بهره‌وری بالای اسلات‌ها را ممکن می‌سازد. در صورت فراتر رفتن زنجیرهٔ جابجایی از حد مجاز، همهٔ جایگزینی‌ها به ترتیب معکوس بازگردانده شده و `Error::Full` برمی‌گردد، به‌گونه‌ای که کلیدهای ثبت‌شده از دست نروند.

عرض‌های مختلف اثر انگشت `Vf8` و `Vf16` ارائه می‌شود؛ هر دو دارای هستهٔ تطبیق برداری سطل بدون `unsafe` هستند. در محیط `no_std` به‌صورت خودکار از پس‌انداز خط پایهٔ پلتفرم مقصد استفاده می‌شود.

${ ./bench.md }

## استفاده

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // حذف یک کلید؛ سایر کلیدهای ثبت‌شده همچنان قابل دسترس می‌مانند.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // کوئری گروهی از مقادیر هش از پیش محاسبه‌شده استفاده می‌کند و تطبیق برداری به شیوهٔ interleaved را به کار می‌بَرَد.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 نرخ گزارش اشتباه را کاهش می‌دهد و رابط آن با Vf8 تقارن حفظ می‌کند.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## رابط

`Vf8` و `Vf16` مجموعه‌ای تقارنی از متدها را ارائه می‌دهند:

- `with_capacity(item_n)`: بر اساس ظرفیت هدف، آرایهٔ سطل‌ها را تخصیص می‌دهد و مرزهای ظرفیت صفر و بسیار کوچک را به‌طور خودکار مدیریت می‌کند.
- `insert_hash(hash)` / `insert_key(key)`: ثبت مقدار هش از پیش محاسبه‌شده یا کلید اصلی؛ در فراتر رفتن از حد جابجایی، بازگشت کامل انجام شده و `Error::Full` برمی‌گردد.
- `contains_hash(hash)` / `contains_key(key)`: تطبیق موازی اسلات‌های اثر انگشت در سطل اصلی و سطل پشتیبان.
- `contains_batch(hash_li, out)`: کوئری گروهی بر اساس پیشوند مشترک تراشه‌های ورودی و خروجی.
- `delete_hash(hash)` / `delete_key(key)`: حذف یک کپی تطبیق‌شدهٔ اثر انگشت؛ مقدار بازگشتی موفقیت حذف را نشان می‌دهد.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: خواندن وضعیت فعلی و هزینهٔ حافظهٔ اثر انگشت.
- `clear()`: خالی‌کردن همهٔ اسلات‌ها با حفظ حافظهٔ تخصیص‌داده‌شده.

## انواع خطا

- `Error::Full`: سقف جابجایی رسیده و ادامهٔ درج ممکن نیست؛ بازگشت کامل انجام شده است.
- `Error::CapacityOverflow`: محاسبهٔ ظرفیت از بازهٔ حافظهٔ قابل آدرس‌دهی فراتر رفته است.

## ویژگی‌ها و وابستگی‌ها

به‌صورت پیش‌فرض ویژگی `std` فعال است تا تخصیص دستورهای برداری در زمان اجرا ممکن شود؛ با غیرفعال‌کردن ویژگی‌های پیش‌فرض، تنها وابستگی به `alloc` باقی می‌ماند.

- [ihash](https://crates.io/crates/ihash): محاسبهٔ هش کلید اصلی.
- [fearless_simd](https://crates.io/crates/fearless_simd): تطبیق برداری ایمن و قابل انتقال.
