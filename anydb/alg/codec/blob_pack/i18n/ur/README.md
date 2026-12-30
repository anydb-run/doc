# blob_pack

بھرپور چھوٹی فائلوں کے آبجیکٹ اسٹوریج اور کیوے لوگ کے لیے غیر متغیر پیکنگ والی بالک لائبریری، خالص محفوظ Rust میں تعمیر شدہ، `no_std` کی حمایت کرتی ہے۔ [ptr_mph](https://crates.io/crates/ptr_mph) اور [eliasfano](https://crates.io/crates/eliasfano) کو ملا کر فکٹ ٹریلنگ انڈیکس بناتا ہے، اور دوہری CRC32C کے ذریعے ایک بار رینج ریڈ کی مستحکمیت اور صفر غلط مثبت کو یقینی بناتا ہے۔

ہزاروں چھوٹی فائلوں کو متوازن حدود پر صرف پڑھنے والی پیکنگ والی بالک میں ملا دیتا ہے، بنیادی فائل سسٹم کے بھرپور inode خرچ کو ختم کرتا ہے، اور خالص بغیر حالت کی جگہ کی توسیعی برآمد کے لیے بالک منصوبہ ساز فراہم کرتا ہے۔

## خصوصیات

- متوازن اضافی لکھائی: `PackBuilder` 64 بائٹ سے 64 KiB تک دو کی طاقت کی متوازن کی حمایت کرتا ہے، ہر اندازے کو نمبر، لمبائی اور CRC32C تصدیقی سر کے ساتھ پیچتا ہے
- فکٹ ٹریلنگ انڈیکس: [ptr_mph](https://crates.io/crates/ptr_mph) کی کم از کم کامل ہیش اور [eliasfano](https://crates.io/crates/eliasfano) کی متوازی آفسیٹ کوڈنگ کی واپری، 48 بائٹ `PackTrailer` دوہری slicing-by-8 CRC32C تصدیق کے ساتھ
- ایک بار رینج ریڈ میں صفر غلط مثبت: `PackIndexRef::locate` اور ویکٹرلائز بیچ انٹرفیس `locate_batch` مستقل وقت میں امیدوار رینج ریڈ انتہائی فراہم کرتے ہیں، `decode_needle_record` نمبر، لمبائی اور CRC32C کی سخت تصدیق کرتا ہے، موجود نہ ہونے والی کیوایا کو غلط مثبت برقرار نہیں کرتا
- صفر کوپے مکمل بالک ویو: `PackView` نمبر کے ذریعے پڑھنے اور ترتیبی تصدیقی آئٹریٹر فراہم کرتا ہے
- قطعیت کے ساتھ برآمد منصوبہ سازی: `CompactionPicker` بقا کی شرح کی نشیبی ترتیب، برآمد ممکنہ بائٹ کی اتری ترتیب اور بالک نمبر کی نشیبی ترتیب میں آئی او بجٹ میں بالک منتخب کرتا ہے
- صفر `unsafe` تنفیذ، `no_std` اور `alloc` کی حمایت

## استعمال کا نمونہ

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 بائٹ متوازن پر چھوٹے آبجیکٹس کی پیکنگ۔
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // میموری میں صفر کوپے مکمل بالک ویو کے استفسار۔
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // ٹریلنگ بلاک اور انڈیکس کی بنیاد پر دوری ایک بار رینج ریڈ کا سمولیشن۔
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // قطعیت کے ساتھ برآمد کے لیے پیکنگ والی بالک کا انتخاب۔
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

## انٹرفیس کی وضاحت

- `PackBuilder`: چھوٹے آبجیکٹس کو اضافی کرنا اور متن، ٹریلنگ انڈیکس اور ٹریلنگ بلاک سمیت غیر متغیر بائٹ سیکوئنس بنانا
- `PackTrailer`: 48 بائٹ کی مقررہ ٹریلنگ بلاک کی انکوڈنگ/ڈیکوڈنگ، مگنک نمبر، ورژن، محفوظ مقامات، متوازن اور CRC32C کی تصدیق
- `PackIndexRef`: صرف ٹریلنگ بلاک اور ٹریلنگ انڈیکس کو قرض میں لینے والا صفر کوپے ویو، `locate` اور `span_at_phys` فراہم کرتا ہے
- `PackView` اور `PackIter`: مکمل پیکنگ والی بالک کا صفر کوپے ویو اور ترتیبی تصدیقی آئٹریٹر
- `decode_needle_record`: ایک دوری رینج ریڈ کے برقرار نمبر، لمبائی اور CRC32C کی تصدیق
- `CompactionPicker`، `CompactionPolicy` اور `PackStat`: بغیر حالت کی برآمد بالک منصوبہ ساز
- `Error`: تعمیر، تجزیہ اور تصدیقی غلطیوں کا عدد، `Display` اور `core::error::Error` کی تنفیذ
