# fsst_str

مكتبة ضغط سلاسل قصيرة تعتمد على خوارزمية جدول الرموز الثابت FSST، وتدعم فك الضغط لكل سلسلة على حدة والبيئة الخالية من المكتبة القياسية.

مناسبة للنصوص القصيرة عالية التكرار مثل عناوين URL ومسارات الملفات ومفاتيح المستأجرين وحقول السجلات.

تستعين بـ [fearless_simd](https://crates.io/crates/fearless_simd) لمسح بايتات الهروب، وتتبع مسار نسخ الرموز الخالي من التفرعات على كتل البيانات غير المشتملة على هروب.

${ ./bench.md }

## الميزات

- فك ضغط عشوائي لسلسلة قصيرة واحدة دون الحاجة إلى فك ضغط الكتلة كاملةً
- تدريب متكرر متعدد الجولات لجدول الرموز الثابت، مع فرز السلاسل القصيرة عالية التردد وفقًا للعائد
- تسلسل حتمي مضغوط لجدول الرموز مع تحقق صارم من التنسيق؛ تُرجع المدخلات التالفة خطأً دون التسبب في انهيار
- يعتمد مسح الهروب على SIMD آمن وقابل للنقل، مع تمكين اكتشاف مجموعة التعليمات في وقت التشغيل افتراضيًا؛ يمكن استخدامه في بيئة خالية من المكتبة القياسية بعد تعطيل الميزات الافتراضية
- صفر أكواد غير آمنة، وصفر تبعيات إضافية في وقت التشغيل

## عرض الاستخدام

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

  // تدريب جدول الرموز الثابت من العينات
  let compressor = Compressor::train(&sample_li);
  // تسلسل جدول الرموز والتحقق الصارم من إلغاء التسلسل
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // إعادة استخدام مخزن الإخراج المؤقت للضغط وفك الضغط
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

## وصف الواجهات

### Compressor

- `train`: تقبل شريحة من العينات وتنفذ جولات تدريب متعددة لبناء أداة الضغط
- `compress`: تفرغ مخزن الإخراج المؤقت ثم تكتب تدفق البايتات المضغوطة ما يتيح إعادة استخدامه بشكل متكرر
- `compress_vec`: تضغط البيانات وتُرجع مصفوفة بايتات مخصصة حديثًا
- `decompressor`: تنشئ أداة فك ضغط مستقلة تشترك في نفس جدول الرموز
- `symbol_count`: تُرجع عدد الرموز الموجودة حاليًا في جدول الرموز

### Decompressor

- `to_bytes`: تُصدّر جدول الرموز إلى تسلسل بايتات حتمي
- `from_bytes`: تُحمّل جدول الرموز بعد التحقق من الرقم السحري والإصدار والطول وحدود الحمولة
- `decompress`: تفرغ مخزن الإخراج المؤقت ثم تنفذ فك ضغط مستقل لسلسلة واحدة
- `decompress_vec`: تفك الضغط وتُرجع مصفوفة بايتات مخصصة حديثًا
- `symbol_count`: تُرجع عدد الرموز الموجودة حاليًا في جدول الرموز

### Error

- `InvalidFormat`: الرقم السحري أو الإصدار أو تخطيط بايتات النهاية غير صالح
- `Truncated`: قُطِعت البيانات الوصفية للجدول أو حمولته أو تدفق بايتات الهروب
- `InvalidSymbolCode`: يشير تدفق الضغط إلى رمز خارج نطاق جدول الرموز الحالي
- `InvalidTable`: يعلن جدول الرموز المتسلسل عن طول رمز غير صالح
