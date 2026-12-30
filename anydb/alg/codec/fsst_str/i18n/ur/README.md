# fsst_str

FSST اسٹیٹک سیمبول ٹیبل الگورتھم پر مبنی مختصر سٹرنگ کمپریشن لائبریری، ذاتی ان کمپریشن اور وے اسٹینڈرڈ لائبریری ماحول کی حمایت کے ساتھ۔

URL، فائل پاتھ، ٹیننٹ کیز اور

[fearless_simd](https://crates.io/crates/fearless_simd) کے ذریعے escape bytes کا اسکین کیا جاتا ہے، اور غیر-escape شدہ ڈیٹا بلاکس پر branchless symbol copy کا راستہ اپنایا جاتا ہے۔

${ ./bench.md }

## خصوصیات

- کسی مختصر سٹرک کی اکیلی random decompress، پوری ڈیٹا بلاک decompress کیے بغیر
- متعدد راؤنڈ iterative training سے static symbol table کی تربیت، فوائد کے حساب سے اعلیٰ فریکوئنسی مختصر سٹرکس کی چنتا
- قطعی مدمک symbol table serialization اور سخت format validation؛ خراب input پر error واپس آتا ہے بغیر crash کے
- escape scanning کے لیے portable safe SIMD استعمال ہوتی ہے، default طور پر runtime instruction set detection فعال ہے، default features بند کرنے پر no_std ماحول میں استعمال ممکن ہے
- صفر unsafe code، صفر اضافی runtime dependencies

## استعمال کا نمونہ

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

  // نمونوں سے static symbol table کی تربیت
  let compressor = Compressor::train(&sample_li);
  // symbol table کی serialization اور سخت validation کے ساتھ deserialization
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // output buffer کی دوبارہ استعمال سے compression اور decompression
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

## انٹرفیس کی وضاحت

### Compressor

- `train`: نمونے کی سلیش موصول کرتا ہے، متعدد راؤنڈ iterative training چلاتا ہے اور compressor تعمیر کرتا ہے
- `compress`: output buffer خالی کرنے کے بعد compressed byte stream لکھتا ہے، cyclical reuse کے لیے آسان
- `compress_vec`: compression کرکے نئی allocated byte array واپس کرتا ہے
- `decompressor`：ایک آزاد ڈیکمپریسر تیار کرے جو ایک ہی سِمبل ٹیبل شیئر کرتا ہو
- `symbol_count`：موجودہ سِمبل ٹیبل میں شامل سِمبلز کی تعداد واپس کرے

### Decompressor

- `to_bytes`：سِمبل ٹیبل کو تعیناتی بایت اسلسلے کے طور پر برآمد کرے
- `from_bytes`：میک نمبر، ورژن، لمبائی اور پے لوڈ کی حدود کی تصدیق کے بعد سِمبل ٹیبل لوڈ کرے
- `decompress`：آؤٹ پٹ بفر خالی کرنے کے بعد ایک آزاد ڈیکمپریشن عمل کروائے
- `decompress_vec`：ڈیکمپریس کرے اور نئی مختص کردہ بایت آری واپس کرے
- `symbol_count`：موجودہ سِمبل ٹیبل میں شامل سِمبلز کی تعداد واپس کرے

### Error

- `InvalidFormat`：میک نمبر، ورژن یا آخری بایتز کا انتظام غیر قانونی ہے
- `Truncated`：ٹیبل میٹا ڈیٹا، ٹیبل پے لوڈ یا ایسکیپ بایت اسٹریم کاٹ دیا گیا ہے
- `InvalidSymbolCode`：کمپریسڈ اسٹریم موجودہ سِمبل ٹیبل کی حد سے باہر کوڈ کا حوالہ دیتا ہے
- `InvalidTable`：سیریلائزڈ سِمبل ٹیبل غیر قانونی سِمبل لمبائی کا اعلان کرتا ہے
