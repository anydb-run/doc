# blob_pack

زور مىقداردىكى كىچىك ھۆججەتلەر ئۈچۈن ئوبيېكت ساغلىش ۋە ئاچقۇر-قىممەت خاتىرىلىرىنى نىشانلايدىغان ئۆزگەرگۈچى ئەمەس باك ھەجىم ئامبىرى، زاپاسسىز Rust ئىمپىللىنىشى بىلەن `no_std` قوللايدۇ. [ptr_mph](https://crates.io/crates/ptr_mph) ۋە [eliasfano](https://crates.io/crates/eliasfano) نى بىرلەشتۈرۈپ مۇنەببەجىدەك ئاخىرقى ئىندىكس ياسايدۇ، ئىككى قاتلىق CRC32C ئارقىلىق بىر قېتىملىق دائىرە ئوقۇشتىكى سىلىملىقلىق ۋە خاتا خەۋەردىن بىراقىلىقىنى كاپالەتلەندۈرىدۇ.

مىڭلىغان كىچىك ھۆججەتلەرنى تەڭپۇڭ چەكتەر بويىچە پۈتۈنلەك ئوقۇلۇش باك ھەجىمىگە بىرلەشتۈرىدۇ، ئاستىنقى قاتلامدىكى ھۆججەت سىستىمىسىدىكى زور inode خىراجىتىنى بىكار قىلىدۇ، شۇنداقلا پۈتۈنلەك ھالىتسىز بوشلۇق كېڭىيىشى قايتا ئالىش ھەجىم تاللاش پىلانىرىسىنى بېرىدۇ.

## خۇسۇسىيەتلەر

- تەڭپۇڭ قوشۇلۇپ يېزىش: `PackBuilder` 64 بېيتتىن 64 KiB غىچە بولغان 2 نىڭ دەرىجىلىك تەڭپۇڭلىقنى قوللايدۇ، ھەر بىر يېزىقنى نومۇر، ئۇزۇنلۇق ۋە CRC32C دەلىللەش سىرلىقى بىلەن توللايدۇ
- مۇنەببەجىدەك ئاخىرقى ئىندىكس: [ptr_mph](https://crates.io/crates/ptr_mph) نىڭ ئەڭ كىچىك مۇكەممەل ھېش ۋە [eliasfano](https://crates.io/crates/eliasfano) نىڭ بىر تەرەپلىم ئۆزگىرىش كودىلىنىشنى قوللىنىدۇ، 48 بېيتلىق `PackTrailer` بىلەن ئىككى قاتلىق slicing-by-8 CRC32C دەلىللەش
- بىر قېتىملىق دائىرە ئوقۇشتا خاتا خەۋەر بولماسلىق: `PackIndexRef::locate` ۋە ۋېكتىرلاشتۇرۇلغان بىرلەشمە ئۇچۇر `locate_batch` تۇراقلىق ۋاقىت ئىچىدە نامزات دائىرە ئوقۇش ئارىلىقىنى بېرىدۇ، `decode_needle_record` نومۇر، ئۇزۇنلۇق ۋە CRC32C نى قاتتىق دەلىللەيدۇ، مەۋجۇت بولمىغان ئاچقۇر خاتا خەۋەر قايتۇرمايدۇ
- كۆچۈرۈمسىز پۈتۈن ھەجىم كۆرۈنمىسى: `PackView` نومۇر بويىچە ئوقۇش ۋە بوشلۇقلۇق دەلىللەش ئىتېراتورىنى بېرىدۇ
- بېكىتىلگەن قايتا تۈزىتىش پىلانى: `CompactionPicker` ياشاش نىسبىتى ئاستىن-ئۈستۈن، قايتا ئېلىشقا بولىدىغان بېيت ئۈستۈن-ئاستىن ۋە ھەجىم نومۇرى ئاستىن-ئۈستۈن بويىچە IO بۈدجىتى ئىچىدە ھەجىم تاللايدۇ
- `unsafe` ھېچ يوق ئىمپىللىنىش، `no_std` بىلەن `alloc` قوللايدۇ

## ئىشلىتىش كۆرسىتىش

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 بېيت تەڭپۇڭلىق بويىچە كىچىك ئوبيېتلارنى باك قىلىش.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // ھەمياستى كۆچۈرۈمسىز پۈتۈن ھەجىم كۆرۈنمىسى ئارقىلىق سوراۋ.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // ئاخىرقى بۈلۈك ۋە ئىندىكس ئاساسىدا يىراقتىن بىر قېتىملىق دائىرە ئوقۇشنى ھېسابلاش.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // بېكىتىلگەن شەكىلدە قايتا تۈزىتىشكە ۋە باشلىقىشقا كۈتۈلۈۋاتقان باك ھەجىملىرىنى تاللاش.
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

## ئۇچۇر باشلىرى چۈشەندۈرۈش

- `PackBuilder`: كىچىك ئوبيېتلارنى قوشۇپ، مەزمۇن بەش، ئاخىرقى ئىندىكس ۋە ئاخىرقى بۈلۈكتىن تەركىب تاپقان ئۆزگەرگۈچى ئەمەس بېيت زەنجىرىنى ھاسىل قىلىدۇ
- `PackTrailer`: 48 بېيتلىق بېكىتىلگەن ئاخىرقى بۈلۈكنى كودلاش ۋە كودسىزلىتىش، مۇكەممەل رەقەم، نەسخە، ساقلىپ قويۇلغان بىتلەر، تەڭپۇڭلىق ۋە CRC32C نى دەلىللەيدۇ
- `PackIndexRef`: پەقەت ئاخىرقى بۈلۈك ۋە ئاخىرقى ئىندىكسنى ئاسراپ ئالىدىغان كۆچۈرۈمسىز كۆرۈنمە، `locate` ۋە `span_at_phys` نى تەمىنلەيدۇ
- `PackView` ۋە `PackIter`: پۈتۈن باك ھەجىمىنىڭ كۆچۈرۈمسىز كۆرۈنمىسى ۋە بوشلۇقلۇق دەلىللەش ئىتېراتورى
- `decode_needle_record`: بىر دانە يىراقتىن دائىرە ئوقۇش قايتۇرغان نومۇر، ئۇزۇنلۇق ۋە CRC32C نى دەلىللەيدۇ
- `CompactionPicker`، `CompactionPolicy` ۋە `PackStat`: ھالىتسىز قايتا تۈزىتىش ھەجىم تاللاش پىلانىرىسى
- `Error`: قۇرۇلۇش، تەھلىل ۋە دەلىللەش خاتالىق ئەۋزەللىرى، `Display` ۋە `core::error::Error` نى ئىجرا قىلىدۇ
