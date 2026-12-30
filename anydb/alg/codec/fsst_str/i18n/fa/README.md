# fsst_str

کتابخانهٔ فشرده‌سازی رشته‌های کوتاه مبتنی بر الگوریتم جدول نمادهای ایستا FSST، که از بازفشرده‌سازی مستقل تک‌رشته‌ای و محیط‌های فاقد کتابخانهٔ استاندارد پشتیبانی می‌کند.

مناسب برای متن‌های کوتاه با تکرارپذیری بالا، مانند URLها، مسیرهای فایل، کلیدهای مستأجر و فیلدهای لاگ.

با استفاده از [fearless_simd](https://crates.io/crates/fearless_simd) بایت‌های اِسکیپ‌شده را اسکن می‌کند و در بلوک‌های فاقد اِسکیپ، مسیر کپی نماد بدون شاخه را اجرا می‌کند.

${ ./bench.md }

## ویژگی‌ها

- بازفشرده‌سازی تصادفی تک‌رشته‌های کوتاه، بدون نیاز به بازفشرده‌سازی کل بلوک داده
- آموزش تکرارشونده چندمرحله‌ای جدول نمادهای ایستا و انتخاب رشته‌های کوتاه پرتکرار بر اساس میزان بازده
- سریال‌سازی تعیین‌کننده و فشردهٔ جدول نمادها و اعتبارسنجی دقیق قالب؛ ورودی آسیب‌دیده با بازگرداندن خطا مواجه می‌شود و باعث خرابی برنامه نمی‌شود
- اسکن اِسکیپ از SIMD امن و قابل‌حمل استفاده می‌کند؛ کشف مجموعه‌دستور در زمان اجرا به‌طور پیش‌فرض فعال است و با غیرفعال‌کردن ویژگی‌های پیش‌فرض، می‌توان از آن در محیط‌های فاقد کتابخانهٔ استاندارد استفاده کرد
- بدون هیچ کد ناایمن و هیچ وابستگی اضافی در زمان اجرا

## نمونه استفاده

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // آموزش جدول نمادهای ایستا با استفاده از نمونه‌ها
  let compressor = Compressor::train(&sample_li);
  // سریال‌سازی جدول نمادها و اعتبارسنجی دقیق بازسریال‌سازی آن
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // استفاده مجدد از بافر خروجی برای فشرده‌سازی و بازفشرده‌سازی
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## توضیحات رابط

### Compressor

- `train`: برشی از نمونه‌ها را دریافت می‌کند، چندین مرحله آموزش تکرارشونده اجرا می‌کند و فشرده‌ساز را می‌سازد
- `compress`: بافر خروجی را خالی می‌کند و سپس جریان بایت‌های فشرده‌شده را در آن می‌نویسد تا امکان استفادهٔ تکراری فراهم شود
- `compress_vec`: فشرده‌سازی می‌کند و آرایهٔ بایتی تازه‌تخصیص‌شده را برمی‌گرداند
- `decompressor`: بازفشرده‌ساز مستقلی ایجاد می‌کند که از همان جدول نمادها استفاده می‌کند
- `symbol_count`: تعداد نمادهای موجود در جدول نماد فعلی را برمی‌گرداند

### Decompressor

- `to_bytes`: جدول نمادها را به ترتیب بایتی تعیین‌کننده صادر می‌کند
- `from_bytes`: پس از اعتبارسنجی عدد جادویی، نسخه، طول و مرزهای بار مفید، جدول نمادها را بارگذاری می‌کند
- `decompress`: بافر خروجی را خالی می‌کند و سپس بازفشرده‌سازی مستقل تک‌رشته‌ای را اجرا می‌کند
- `decompress_vec`: بازفشرده‌سازی می‌کند و آرایهٔ بایتی تازه‌تخصیص‌شده را برمی‌گرداند
- `symbol_count`: تعداد نمادهای موجود در جدول نماد فعلی را برمی‌گرداند

### Error

- `InvalidFormat`: عدد جادویی، نسخه یا چیدمان بایت‌های انتهایی نامعتبر است
- `Truncated`: داده‌های متای جدول، بار مفید جدول یا جریان بایت‌های اِسکیپ‌شده ناقص است
- `InvalidSymbolCode`: جریان فشرده‌شده به کدی اشاره می‌کند که خارج از محدودهٔ جدول نماد فعلی است
- `InvalidTable`: جدول نمادهای سریال‌شده طول نماد غیرمجازی را اعلام کرده است
