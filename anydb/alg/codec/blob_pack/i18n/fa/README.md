# blob_pack

کتابخانه‌ای از حجم‌های بسته‌بندی‌شدهٔ تغییرناپذیر برای ذخیره‌سازی اشیای کوچکِ انبوه و لاگ‌های کلید-مقدار، پیاده‌سازی‌شده با Rust کاملاً امن و سازگار با `no_std`. با ترکیب [ptr_mph](https://crates.io/crates/ptr_mph) و [eliasfano](https://crates.io/crates/eliasfano)، نمایه‌ای انتهاییِ فشرده ایجاد می‌کند و با اعتبارسنجی CRC32C دوگانه، یکپارچگی و عدم گزارش خطای کاذب در خواندن دامنه‌ایِ یک‌بارگذر را تضمین می‌کند.

هزاران فایل کوچک را بر اساس مرزهای ترازشده در هم ادغام کرده و به حجم‌های بسته‌بندی‌شدهٔ فقط‌خواندنی تبدیل می‌کند؛ بدین‌ترتیب هزینهٔ انبوه inode در سیستم‌فایلِ زیرین حذف می‌شود و برنامه‌ریز انتخاب حجم برای بازیابی فضا و کاهش انبوهی فضای ذخیره‌سازی، کاملاً بدون حالت ارائه می‌گردد.

## ویژگی‌ها

- نوشتن الحاقیِ ترازشده: `PackBuilder` ترازهای توانِ دو از ۶۴ بایت تا ۶۴ KiB را پشتیبانی می‌کند و هر رکورد را به‌ترتیب با شماره، طول و سرآیندِ اعتبارسنجی CRC32C بسته‌بندی می‌کند
- نمایهٔ انتهاییِ فشرده: از هشِ بی‌نقصِ حداقلی [ptr_mph](https://crates.io/crates/ptr_mph) و کدگذاریِ فاصلهٔ یکنواخت [eliasfano](https://crates.io/crates/eliasfano) استفاده می‌کند و همراه با `PackTrailer`ِ ۴۸ بایتی، اعتبارسنجی CRC32C دوگانه با slicing-by-8 انجام می‌دهد
- عدم گزارش خطای کاذب در خواندن دامنه‌ایِ یک‌بارگذر: `PackIndexRef::locate` و رابطِ دسته‌ایِ برداری `locate_batch` در زمان ثابت بازه‌های احتمالیِ خواندن دامنه‌ای را ارائه می‌دهند؛ `decode_needle_record` شماره، طول و CRC32C را به‌دقت اعتبارسنجی می‌کند و در صورت نبود کلید، نتیجهٔ مثبتِ کاذب برنمی‌گرداند
- نمایِ بدون‌کپیِ کل حجم: `PackView` امکان خواندن بر اساس شماره و تکرارکنندهٔ اعتبارسنجیِ ترتیبی را فراهم می‌کند
- برنامه‌ریزیِ بازیابیِ قطعی: `CompactionPicker` حجم‌ها را بر اساس ترتیب صعودیِ نرخ بقا، نزولیِ بایت‌های قابل بازیابی و صعودیِ شمارهٔ حجم، در محدودهٔ بودجهٔ IO انتخاب می‌کند
- پیاده‌سازیِ بدون هیچ `unsafe`، سازگار با `no_std` به‌همراه `alloc`

## نمونهٔ استفاده

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // بسته‌بندی اشیای کوچک با تراز ۶۴ بایت.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // پرس‌وجو از نمایِ بدون‌کپیِ کل حجم در حافظه.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // شبیه‌سازیِ خواندن دامنه‌ایِ یک‌بارگذر از راه دور بر اساس بلوک انتهایی و نمایه.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // انتخاب قطعیِ حجم‌های بسته‌بندی‌شده برای بازیابی و فشرده‌سازی.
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

## توضیحات رابط

- `PackBuilder`: اشیای کوچک را به‌صورت الحاقی اضافه کرده و دنباله‌ای بایتیِ تغییرناپذیر شامل متن اصلی، نمایهٔ انتهایی و بلوک انتهایی تولید می‌کند
- `PackTrailer`: رمزگذاری و رمزگشاییِ بلوک انتهاییِ ثابتِ ۴۸ بایتی؛ اعتبارسنجی عدد جادویی، نسخه، بیت‌های ذخیره‌شده، تراز و CRC32C
- `PackIndexRef`: نمایِ بدون‌کپی‌ای که فقط بلوک انتهایی و نمایهٔ انتهایی را قرض می‌گیرد و `locate` و `span_at_phys` را ارائه می‌دهد
- `PackView` و `PackIter`: نمایِ بدون‌کپیِ حجمِ بسته‌بندی‌شدهٔ کامل و تکرارکنندهٔ اعتبارسنجیِ ترتیبی
- `decode_needle_record`: اعتبارسنجیِ شماره، طول و CRC32Cِ هر رکوردِ برگشتی از خواندن دامنه‌ایِ راه دور
- `CompactionPicker`، `CompactionPolicy` و `PackStat`: برنامه‌ریز انتخاب حجم برای بازیابیِ بدون حالت
- `Error`: مجموعه‌ای از خطاهای ساخت، تجزیه و اعتبارسنجی؛ این نوع `Display` و `core::error::Error` را پیاده‌سازی می‌کند
