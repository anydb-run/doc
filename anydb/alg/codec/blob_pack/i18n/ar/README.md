# blob_pack

مكتبة أحجام تعبئة غير قابلة للتغيير موجهة لتخزين الكائنات من الملفات الصغيرة الضخمة وسجلات المفاتيح والقيم، بتنفيذ Rust آمن بالكامل يدعم `no_std`. تجمع بين [ptr_mph](https://crates.io/crates/ptr_mph) و[eliasfano](https://crates.io/crates/eliasfano) لبناء فهرس ذيلي مدمج، مع ضمان سلامة قراءات النطاق الواحد وصفر إيجابية خاطئة عبر CRC32C المزدوج.

دمج آلاف الملفات الصغيرة في أحجام تعبئة للقراءة فقط على حدود المحاذاة، للقضاء على عبء inode الضخم في نظام الملفات الأساسي، مع تقديم مخطط اختيار أحجام استرجاع تضخيم الفضاء خالٍ من الحالة بالكامل.

## الميزات

- كتابة مضافة بمحاذاة: يدعم `PackBuilder` محاذاة القوى من 64 بايت إلى 64 KiB، مع تغليف رقم التسلسل والطول وترويسة CRC32C لكل عنصر
- فهرس ذيلي مدمج: يعيد استخدام التباعد المثالي الأدنى في [ptr_mph](https://crates.io/crates/ptr_mph) وترميز الإزاحة أحادية الاتجاه في [eliasfano](https://crates.io/crates/eliasfano)، مع تحقق CRC32C مزدوج slicing-by-8 في `PackTrailer` بمساحة 48 بايت
- صفر إيجابية خاطئة لقراءة نطاق واحدة: يقدّم `PackIndexRef::locate` والواجهة الدفعية المتجهة `locate_batch` فترات قراءة نطاق مرشحة في زمن ثابت، بينما يُحكَم `decode_needle_record` تحقق رقم التسلسل والطول و CRC32C، ولا تُرجع المفاتيح غير الموجودة إيجابية خاطئة
- عرض كامل دون انسخ: يقدّم `PackView` قراءة برقم التسلسل وممرّ تحقق متسلسل
- تخطيط استرجاع حتمي: يختار `CompactionPicker` الأحجام ضمن ميزانية الإدخال/الإخراج حسب معدل البقاء الصاعد، والبايت القابلة للاسترجاع النازل، ورقم الحجم الصاعد
- تنفيذ خالٍ من `unsafe`، يدعم `no_std` مع `alloc`

## عرض الاستخدام

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // تعبئة كائنات صغيرة بمحاذاة 64 بايت.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // استعلام عرض كامل في الذاكرة دون انسخ.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // محاكاة قراءة نطاق واحدة عن بُعد بناءً على الكتلة الذيلية والفهرس.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // اختيار حتمي للأحجام المعبأة المراد استرجاعها وضغطها.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## وصف الواجهات

- `PackBuilder`: إضافة كائنات صغيرة وتوليد تسلسل بايتات غير قابل للتغيير يتضمن النص والفهرس الذيلي والكتلة الذيلية
- `PackTrailer`: ترميز وفك ترميز كتلة ذيلية ثابتة بمساحة 48 بايت، مع التحقق من الرقم السحري والإصدار والبايتات المحجوزة والمحاذاة و CRC32C
- `PackIndexRef`: عرض دون انسخ يستعير فقط الكتلة الذيلية والفهرس الذيلي، ويقدّم `locate` و`span_at_phys`
- `PackView` و`PackIter`: عرض دون انسخ لحجم تعبئة كامل وممرّ تحقق متسلسل
- `decode_needle_record`: التحقق من رقم التسلسل والطول و CRC32C المُعاد من قراءة نطاق واحدة عن بُعد
- `CompactionPicker` و`CompactionPolicy` و`PackStat`: مخطط اختيار أحجام استرجاع خالٍ من الحالة
- `Error`: تعداد أخطاء البناء والتفسير والتحقق، بتنفيذ `Display` و`core::error::Error`
