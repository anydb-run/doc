# blob_pack

کتابخانەیەکی پێکەوەبەستراوی نەگۆڕ بۆ هەڵگرتنی بڕێکی زۆر لە فایلە بچووکەکان و تۆمارە کلید-بەهاکان، بە Rustی تەواو سەلامەت و پشتگیری `no_std`. بە تێکەڵکردنی [ptr_mph](https://crates.io/crates/ptr_mph) و [eliasfano](https://crates.io/crates/eliasfano) ئیندێکسی دواوەی چڕ دروست دەکات، بە CRC32Cی دووانە تەواوی خوێندنەوەی مەودایەکی تاک و نەبوونی ئەنجامی هەڵەی سەفر دەپارێزێت.

هەزاران فایلە بچووکەکە بەپێی سنووری هاوتەریبکردن پێکەوە دەبەستێت و دەیانگۆڕێت بە پێکەوەبەستراوی خوێندنەوە-تەنها، خەرجیی زۆری inode لە سیستەمی فایلە ژێرەوەکە دەلابێت، هەروەها پلاندانەری هەڵبژاردنی پێکەوەبەستراو بۆ فراوانکردنی شوێن و دووبارەبەکارهێنانی بێ‌دۆخ پێشکەش دەکات.

## تایبەتمەندییەکان

- نووسینی هاوتەریبکراوی زیادکردنی: `PackBuilder` پشتگیری لە هاوتەریبکردنی هێزی 2 لە 64 بایتەوە تا 64 KiB دەکات، بەپێی یەک بە یەک ژمارە، درێژی و سەری پشکنینی CRC32C پێکەوە دەبەستێت
- ئیندێکسی دواوەی چڕ: کەمترین هەشی تەواوی [ptr_mph](https://crates.io/crates/ptr_mph) و کۆدکردنی جیاوازیی یەک‌ئاراستەی [eliasfano](https://crates.io/crates/eliasfano) دووبارە بەکار دەهێنێت، لەگەڵ پشکنینی CRC32Cی دووانەی slicing-by-8 لە `PackTrailer`ی 48 بایتیدا
- نەبوونی ئەنجامی هەڵە لە خوێندنەوەی مەودایەکی تاکدا: `PackIndexRef::locate` و ڕووکاری کۆمەڵەیی ڤێکتەری `locate_batch` لە کاتی جێگیردا مەوداکانی خوێندنەوەی پێشنیارکراو دەدەن، `decode_needle_record` ژمارە، درێژی و CRC32C بە توندی دەپشکنێت، کلیدێکی نەبوو ئەنجامی هەڵەی ئەرێنی نەدات
- دیمەنی تەواوی پێکەوەبەستراو بەبێ کۆپیکردن: `PackView` خوێندنەوە بەپێی ژمارە و ئیمپلینتی پشکنینی ڕیزبەندی پێشکەش دەکات
- پلاندانانی دووبارەبەکارهێنانی دیاریکراو: `CompactionPicker` بەپێی ڕیزبەندی بەرزبوونەوەی ڕێژەی مانەوە، دابەزینی بایتە دووبارەبەکارهێنراوەکان و بەرزبوونەوەی ژمارەی پێکەوەبەستراو، لە چوارچێوەی بودجەی IOدا پێکەوەبەستراو هەڵدەبژێرێت
- بەبێ هیچ `unsafe` و پشتگیری `no_std` لەگەڵ `alloc`

## نموونەی بەکارهێنان

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // فایلە بچووکەکان بە هاوتەریبکردنی 64 بایت پێکەوە ببەستە.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // بەبێ کۆپیکردنی بیرگە، دیمەنی تەواوی پێکەوەبەستراو بپشکنە.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // بە پشتبەستن بە بلۆکی دواوە و ئیندێکس، خوێندنەوەی مەودایەکی تاک لە دوورەوە شبیه‌سازی بکە.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // بە شێوەیەکی دیاریکراو پێکەوەبەستراوەکانی پێویست بە پەستاندن و دووبارەبەکارهێنان هەڵبژێرە.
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

## ڕوونکردنەوەی ڕووکارەکان

- `PackBuilder`: فایلە بچووکەکان زیاد دەکات و زنجیرەیەکی نەگۆڕی بایت دروست دەکات کە ناوەڕۆک، ئیندێکسی دواوە و بلۆکی دواوە لەخۆ دەگرێت
- `PackTrailer`: بلۆکی دواوەی جێگیری 48 بایت کۆد و کۆدکردنەوە، پشکنینی مۆڕ، وەشان، بیتە پارێزراوەکان، هاوتەریبکردن و CRC32C
- `PackIndexRef`: دیمەنێکی بەبێ کۆپیکردن کە تەنها بلۆکی دواوە و ئیندێکسی دواوە وامەدەدات، `locate` و `span_at_phys` پێشکەش دەکات
- `PackView` و `PackIter`: دیمەنی بەبێ کۆپیکردنی پێکەوەبەستراوێکی تەواو و ئیمپلینتی پشکنینی ڕیزبەندی
- `decode_needle_record`: ژمارە، درێژی و CRC32Cی هەر تۆمارێکی گەڕاوە لە خوێندنەوەی مەودایەکی دوورەوە دەپشکنێت
- `CompactionPicker`، `CompactionPolicy` و `PackStat`: پلاندانەری هەڵبژاردنی پێکەوەبەستراو بۆ دووبارەبەکارهێنان و بێ‌دۆخ
- `Error`: هەڵەکانی دروستکردن، شیکردنەوە و پشکنین پێکەوە دەبەستێت و `Display` و `core::error::Error` جێبەجێ دەکات
