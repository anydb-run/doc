# ordkey

اسٹوریج انجنز، انڈیکس لیئر اور آبجیکٹ میٹا ڈیٹا کے لیے ترتیب محفوظ رکھنے والی بائیجیکٹیو ٹیپل کل انکوڈنگ لائبریری، جو `no_std` اور خالص محفوظ Rust کو سپورٹ کرتی ہے، اور [fearless_simd](https://crates.io/crates/fearless_simd) کے ذریعے زیرو بایت اسکیننگ اور بِٹ وائز انورژن کو تیز کرتی ہے۔

یک جہتی، پریفکس فری پن اور سخت ترتیبی آئسومارفزم کو پورا کرتی ہے؛ کسی بھی ٹیپل کا جوڑ منفرد طریقے سے معکوس ڈیکوڈ ہو سکتا ہے، اور اس میں نہ ہی ہیوریسٹک ڈیلیمرز شامل ہیں اور نہ ہی تراشیدہ اندازے۔

## خصوصیات

- مستقل چوڑائی والی عددی مکمل ترتیبی نقشہ بندی: غیر علامتی صحیح اعداد، سائن الٹے ہوئے علامتی صحیح اعداد، IEEE-754 کی مکمل ترتیب والے فلٹنگ پوائنٹ اعداد اور بولینز کو کور کرتی ہے، نیز بِٹ وائز انورژن والی سخت نزولی متبادل صورت بھی سپورٹ کرتی ہے
- متغیر طول بایتی زیرو-ایسکیپ انکوڈنگ: صعودی سمت میں `0x00` کو `0x00 0xFF` میں ایسکیپ کیا جاتا ہے اور `0x00 0x00` سے اختتام پذیر کیا جاتا ہے؛ عام بغیر زیرو بایت والے ان پٹ پر صرف 2 بایت کا اضافی خرچ آتا ہے، جبکہ نزولی سمت میں اس کی عین بِٹ وائز کمپلیمنٹ ہے
- عین پیشگی بالائی حد: `prefix_end` اور `bytes_prefix_bounds` کم از کم باہم منفصل بالائی حد کا حساب لگاتے ہیں؛ تمام `0xFF` والے ان پٹ کے لیے صریح طور پر `None` واپس کرتے ہیں، تاکہ خاموشی سے رول اوور نہ ہو
- سخت معیاری ڈیکوڈنگ: `KeyCursor` اور بایتی ڈیکوڈر تراشیدہ ڈیٹا، غیر قانونی ایسکیپس، غیر قانونی بولینز اور آخری گندے بایتز کو مسترد کرتے ہیں
- صفر `unsafe` والا نفاذ، جو `no_std` کے ساتھ `alloc` والے ماحول میں چل سکتا ہے

## استعمال کا مظاہرہ

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // مرکب آبجیکٹ ورژن ٹیپل کی انکوڈنگ: (ڈومین لیبل، بکٹ نمبر، آبجیکٹ کل، نزولی ٹائم اسٹیمپ)۔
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

  // عین نیم کھلی پیشگی حد کا حساب لگائیں، جو ڈیلیمرز کو فولڈ کر کے اسکیپ اسکیننگ کی پشت پناہی کرتا ہے۔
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

## انٹرفیس کی وضاحت

- `KeyEncoder`: زنجیر نما ٹیپل انکوڈر، جو بنیادی اقسام کی صعودی اور نزولی متبادل صورتوں، اختتامی بایت سٹرنگز اور غیر اختتامی پیشگیوں کی رایتنگ کو سپورٹ کرتا ہے
- `KeySink`: انکوڈر آؤٹ پٹ کا تجریدی ماڈل، جس کا ڈیفالٹ نفاذ `Vec<u8>` ہے
- `KeyCursor`: زیرو کاپی ترتیب وار ڈیکوڈر، جس کا `finish` آخری بقیہ بایتز نہ ہونے کی سخت تصدیق کرتا ہے
- `encode_bytes`، `encode_bytes_prefix`، `encode_bytes_desc`، `encode_bytes_desc_prefix`، `decode_bytes`، `decode_bytes_desc`: الگ بایتی فیلڈز کے لیے انکوڈنگ اور ڈیکوڈنگ فنکشنز
- `prefix_end`، `prefix_end_into`، `prefix_end_in_place`، `next_key`، `bytes_prefix_bounds`: عین نیم کھلی پیشگی بالائی حد، مقامی انکریمینٹ، براہِ راست اگلا عنصر اور حدوں کے حساب کے فنکشنز
- `encode_*_arr`، `encode_*_desc_arr`، `decode_*_arr`، `decode_*_desc_arr`: مستقل طول والے اسٹیک ایریز کے لیے زیرو الوکیشن انکوڈنگ اور ڈیکوڈنگ فنکشنز
- `first_byte`، `first_zero`، `last_non_byte`، `invert_copy`: ویکٹرائزڈ بایت اسکیننگ اور بِٹ وائز انورژن کے معاون فنکشنز
- `Error`: انکوڈنگ اور ڈیکوڈنگ کی خطا کا ایرر ایونم، جو `Display` اور `core::error::Error` نافذ کرتا ہے
