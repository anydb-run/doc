# أيديب_فريم

إطارات ضغط تكيفية، توفر ترميز LZ4 مع فحوصات سلامة CRC32 للسجلات والصفحات وملفات التسريب.

تُخزَّن الحمولات القصيرة والحمولات غير القابلة للضغط كما هي؛ يُضاف إطار فقط عندما يحقق الضغط فائدة فعلية. يسجل رأس الإطار الطول الأصلي وIEEE CRC-32. عند فك التغليف، يتم التحقق من الرقم السحري والإصدار والطول والتحقق من المجموع، مما يكتشف الاقتطاع والتلف. الحد الأقصى الافتراضي للمخرجات المفككة الضغط هو 64 ميغابايت.

## الاستخدام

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

للاستدعاءات عالية التردد، أعد استخدام نفس المخزن المؤقت:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## الواجهة

- `Frame::pack_adaptive`: تُرجع الحمولات القصيرة والحمولات غير القابلة للضغط كما هي؛ تُؤطر الحمولات الخام التي تبدأ بالرقم السحري للإطار دائمًا، مما يضمن إمكانية التمييز بين الشكلين.
- `Frame::pack_adaptive_into`: تكتب في مخزن المستدعي المؤقت وتعيد استخدام مخزن الضغط عبر `scratch` منفصل؛ عند ضغط نفس الحجم بشكل متكرر، لا تعود إلى تصفير المخزن.
- `Frame::unpack`: يتم استعارة المدخلات غير المؤطرة مباشرة؛ يتم فك ضغط المدخلات المؤطرة وإعادتها كبايتات مملوكة.
