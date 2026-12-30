# blob_pack

ለብዙ ትንሽ ፋይሎች ኦብጀክት ማከጣጠን እና ቁልፍ-ክፍል ቅደም-ቅዳሴዎች ዋንካ ያልቀየር የተስብሰቡ ወርቅ ጆባ፣ ጭራታ የተጠበቀ Rust ስርጭት ሲሆን `no_std`ን ይደግፋል። [ptr_mph](https://crates.io/crates/ptr_mph) እና [eliasfano](https://crates.io/crates/eliasfano) በማጣመር ጥብቅ የመጨረሻ መዝገብ ይገነባል፣ ሁለት እጥፊ CRC32C በመጠቀም ከአንድ ጊዜ ክልል ማስገጃ ሙሉነት እና ዜሮ ስህተት ያረጋግጣል።

ከትህት በሽፈት ቀጠን ክፍሎችን በማስተካከያ ገደብ ለጭራታ የማያነቡ የተስብሰቡ ወርቅ ጆባ ይስብሰባል፣ የትኩክል ስር የሚገኝ ብዙ inode ወጪን ይቅር ነው፣ ጭራታ ምንም አይነት ሁኔታ የሌለው የቦታ ማስጠገን ክፍለያ ተመራማሪ ይሰጣል።

## ባህሪያት

- በማስተካከያ መደበኛ መጨመር፦ `PackBuilder` ከ64 ባይት እስከ 64 KiB ድረስ የ2 ሀሳብ ማስተካከያ ይደግፋል፣ ከእያንዳንዱ መዝገብ ቁጥርን፣ ረዘምን እና CRC32C ማረጋገጫ ክፍትን ያቀድሳል
- ጥብቅ የመጨረሻ መዝገብ፦ [ptr_mph](https://crates.io/crates/ptr_mph) ዝቅተኛ ላለ ስህተት ሃሺ እና [eliasfano](https://crates.io/crates/eliasfano) ቀጥታ ውጥረት መለኪያ በመጠቀም፣ 48 ባይት `PackTrailer` ሁለት እጥፊ slicing-by-8 CRC32C ማረጋገጫ ይጣመራል
- ከአንድ ጊዜ ክልል ማስገጃ ዜሮ ስህተት፦ `PackIndexRef::locate` እና የባለ ልምድ ጥብቅ መገባደጃ `locate_batch` በቋሚ ጊዜ ውስጥ የተመረጠ የክልል ማስገጃ ክፍል ይሰጣሉ፤ `decode_needle_record` ቁጥርን፣ ረዘምን እና CRC32Cን በጥብቅ ይረጋግጣል፣ የሌሉ ቁልፎች ስህተት ትክክለኛ መልስ አያመንጫም
- ዜሮ ማጭበርበር ሙሉ ወርቅ ጆባ እይታ፦ `PackView` በቁጥር መነበብ እና በቅደም ቅዳሴ ማረጋገጫ መደጋገፊያ ይሰጣል
- የተወሰነ ማስተገበሪያ ውጤት፦ `CompactionPicker` በአዝነት መጠን ለረጋ፣ በተመለሰ ባይት ተዘንጋ፣ በወርቅ ቁጥር ለረጋ በ IO አጽቀጻ ውስጥ ወርቅ ጆባ ይምረጣል
- ዜሮ `unsafe` ስርጭት፣ `no_std` ለ `alloc` ተጨማሪ ይደግፋል

## የመጠቀም ምሳሌ

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // ትንሽ ኦብጀክቶችን በ64 ባይት ማስተካከያ የተስብሰቡ ወርቅ ጆባ ይስብሰባል።
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // በሜሞሪ ውስጥ ዜሮ ማጭበርበር ሙሉ ወርቅ ጆባ እይታ ጥያቄ።
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // በመጨረሻ ብሎክ እና መዝገብ ላይ ለሚመሰረት ርቀት ከአንድ ጊዜ ክልል ማስገጃ ማስመሰከር።
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // ለማስተገበሪያ ማስተካከያ ያለባቸው የተስብሰቡ ወርቅ ጆባዎችን በተወሰነ ሁኔታ ምረጥ።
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

## መገባደጃ ማብራሪያ

- `PackBuilder`፦ ትንሽ ኦብጀክቶችን በመጨመር ተከታታይን፣ የመጨረሻ መዝገብን እና ቶርያ ብሎክን ሚዛን የሚያደርግ ዋንካ ያልቀየር ባይት ተከታታይ ይፈጥራል
- `PackTrailer`፦ 48 ባይት ቋሚ ቶርያ ብሎክ ማስቀጥር/ማብቃ፣ ማጭን ቁጥርን፣ ስሪትን፣ ተጠቃሽ ቢትን፣ ማስተካከያ እና CRC32Cን ይረጋግጣል
- `PackIndexRef`፦ ቶርያ ብሎክን እና የመጨረሻ መዝገብን ብቻ የሚጠቀም ዜሮ ማጭበርበር እይታ፣ `locate` እና `span_at_phys` ይሰጣል
- `PackView` እና `PackIter`፦ ሙሉ የተስብሰቡ ወርቅ ጆባዎች ዜሮ ማጭበርበር እይታ እና በቅደም ቅዳሴ ማረጋገጫ መደጋገፊያ
- `decode_needle_record`፦ ርቀት ከአንድ ጊዜ ክልል ማስገጃ ከመመለሱ ቁጥርን፣ ረዘምን እና CRC32Cን ይረጋግጣል
- `CompactionPicker`፣ `CompactionPolicy` እና `PackStat`፦ ምንም አይነት ሁኔታ የሌለው ማስተገበሪያ ወርቅ ጆባ ምረጫ ተመራማሪ
- `Error`፦ ማጣመር፣ መብታት እና ማረጋገጫ ስህተት መደብ፣ `Display` እና `core::error::Error`ን ያሳካል
