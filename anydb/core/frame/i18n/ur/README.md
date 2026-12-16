# anydb_frame

موافقت پسند کمپریشن فریمز، جو ریکارڈز، پیجز اور اسپِل فائلز کے لیے CRC32 انٹیگریٹی چیکز کے ساتھ LZ4 انکوڈنگ فراہم کرتے ہیں۔

چھوٹے پلوڈز اور غیر کمپریسبل پلوڈز کو جیسے کے ویسے محفوظ کیا جاتا ہے؛ فریم صرف اس صورت میں شامل کیا جاتا ہے جب کمپریشن سے واقعی فائدہ حاصل ہو۔ فریم ہیڈر اصل لمبائی اور IEEE CRC-32 ریکارڈ کرتا ہے۔ اَن پیک کرنے پر میجک نمبر، ورژن، لمبائی اور چیک سم سبھی کی تصدیق کی جاتی ہے، جس سے ٹرنکیشن اور خرابی کا پتا چلتا ہے۔ ڈیکمپریسڈ آؤٹ پٹ کی طے شدہ زیادہ سے زیادہ حد 64 MiB ہے۔

## استعمال

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

زیادہ بار ہونے والے کالز کے لیے اسی بفر کو دوبارہ استعمال کریں:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## انٹرفیس

- `Frame::pack_adaptive`: چھوٹے پلوڈز اور غیر کمپریسبل پلوڈز کو جیسے کے ویسے واپس کیا جاتا ہے؛ فریم میجک نمبر سے شروع ہونے والے خام پلوڈز کو ہمیشہ فریم کیا جاتا ہے، تاکہ دونوں شکلوں میں فرق کیا جا سکے۔
- `Frame::pack_adaptive_into`: کالر کے بفر میں لکھتا ہے اور الگ `scratch` بفر کے ذریعے کمپریشن بفر کو دوبارہ استعمال کرتا ہے؛ جب ایک ہی سائز کو بار بار کمپریس کیا جاتا ہے تو یہ بفر کو دوبارہ زیرو نہیں کرتا۔
- `Frame::unpack`: غیر فریم شدہ ان پٹ کو براہِ راست بورو کیا جاتا ہے؛ فریم شدہ ان پٹ کو ڈیکمپریس کرکے مالکیت والے بائٹس کے طور پر واپس کیا جاتا ہے۔
