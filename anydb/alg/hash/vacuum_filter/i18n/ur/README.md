# vacuum_filter

ڈائنامک Vacuum Filter، جو ہائی لوڈ لکھائی، کیری اور حذف کی معاونت کرتا ہے، `no_std` اور پورٹیبل ویکٹرائزیشن سینز کے لیے۔

Wang & Zhou (VLDB) کے متبادل رینج ایڈریسنگ اور سمیٹرک انولویشن امیجنگ پر مبنی، یہ مقامیت برقرار رکھتے ہوئے زیادہ سلوٹ یوزیلیٹی کی معاونت کرتا ہے۔ ایویکشن چین کی حد سے تجاوز پر سبھی تبدیلیاں الٹ ترتیب میں واپس کیں جاتی ہیں اور `Error::Full` لوٹایا جاتا ہے، تاکہ لکھے گئے کیز ضائع نہ ہوں۔

مختلف فنگر پرنٹ چوڑائیوں کے ساتھ `Vf8` اور `Vf16` فراہم کیے جاتے ہیں، دونوں میں اندرونی طور پر صفر `unsafe` ویکٹر بکیٹ میچنگ کرنل شامل ہے؛ `no_std` ماحول میں خودکار طور پر ٹارگٹ پلیٹ فارم کی بنیادی بیک اینڈ استعمال ہوتی ہے۔

${ ./bench.md }

## استعمال

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // ایک کی حذف کریں، باقی لکھے گئے کیز رسائی کے قابل رہتے ہیں۔
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // بچ کیری میں پہلے سے ہیش شدہ اقدار کا دوبارہ استعمال اور انٹرلیوڈ ویکٹر میچنگ اپنایا جاتا ہے۔
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 غلط مثبت کی شرح کم کرتا ہے، انٹرفیس Vf8 کے ساتھ متوازن رہتا ہے۔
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

## انٹرفیس

`Vf8` اور `Vf16` ایک متوازن طریقوں کے مجموعے کی فراہمی کرتے ہیں:

- `with_capacity(item_n)`: ٹارگٹ کیپیسٹی کے مطابق بکیٹ ایرے مختص کرتا ہے، خالی اور انتہائی چھوٹی کیپیسٹی کی حدوں کو خودکار طور پر ہینڈل کرتا ہے۔
- `insert_hash(hash)` / `insert_key(key)`: پہلے سے ہیش شدہ قدر یا خام کی لکھتا ہے؛ ایویکشن حد سے تجاوز پر مکمل واپسی ہو جاتی ہے اور `Error::Full` لوٹایا جاتا ہے۔
- `contains_hash(hash)` / `contains_key(key)`: پرائمری اور سیکنڈری بکیٹ فنگر پرنٹ سلاٹس کا متوازی میچنگ۔
- `contains_batch(hash_li, out)`: انپٹ اور آؤٹ پٹ سلیسز کے مشترکہ پیشوگی کے ذریعے بچ کیری۔
- `delete_hash(hash)` / `delete_key(key)`: ایک میل کی گئی فنگر پرنٹ کاپی کو ہٹاتا ہے، لوٹاتا ہے کہ حذف کامیاب ہوا یا نہیں۔
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: موجودہ حالت اور فنگر
- `clear()`：تمام سلاٹس خالی کریں اور مختص کردہ میموری برقرار رکھیں۔

## غلطی کی اقسام

- `Error::Full`：اخراج کی حد تک پہنچنے کے بعد مزید داخل نہیں کیا جا سکتا، تمام رول بیک مکمل ہو چکے ہیں۔
- `Error::CapacityOverflow`：گنجائش کا حساب قابلِ ایڈریس میموری کی حد سے تجاوز کر گیا۔

## فیچرز اور انحصارات

بطور ڈیفالٹ `std` فیچر فعال ہوتا ہے تاکہ رن ٹائم ویکٹر انسٹرکشن ڈسپیچنگ فعال ہو سکے؛ ڈیفالٹ فیچرز بند کرنے کے بعد صرف `alloc` پر انحصار ہوتا ہے۔

- [ihash](https://crates.io/crates/ihash)：خام کلید ہیش کا حساب۔
- [fearless_simd](https://crates.io/crates/fearless_simd)：محفوظ اور پورٹیبل ویکٹر میچنگ۔
