# ordkey

ለስቶሬጅ ኢንጂኖች፣ ለኢንዴክስ ንብርብር እና ለኦብጀክት ሜታዳታ የተነደፈ፣ ቅደም ተከተልን የሚጠብቅ የዶቤል-ቢጀክሽን ቱፕል ቁልፍ ኢንኮደር ላይብራሪ፤ `no_std`ን እና ፍጹም ደህንነት ያለውን Rustን ይደግፋል፣ እንዲሁም [fearless_simd](https://crates.io/crates/fearless_simd)ን በመጠቀም የዜሮ ባይት ስካንንና የቢት ኢንቨርሽንን ያፋጥናል።

የአንድ-ወደ-አንድነትን፣ የፕሪፊክስ-አልባነትን እና ጥብቅ የቅደም ተከተል አይሶሞርፊዝምን ያሟላል፤ ማንኛውም የቱፕል ማጣመር በተዋሃደ ሁኔታ እና በአንድ መንገድ ብቻ ሊያንቀሳቀስ ይችላል፣ ምንም የሄውሪስቲክ ማካከያዎች ወይም የመቁረጥ ግምቶች የሉም።

## ባህሪያት

- የቋሚ ስፋት ቁጥሮች ሙሉ ቅደም ተከተል ማሰራጨት፦ ምልክት-አልባ ኢንቲጀሮችን፣ የምልክት ቢት የተገለበጡ ምልክት ያላቸው ኢንቲጀሮችን፣ IEEE-754 ሙሉ ቅደም ተከተል ያላቸውን ፍሎቶች እና ቡሊያንዎች ይሸፍናል፤ በተጨማሪም የቢት ኢንቨርሽን የተጠቀሙ ጥብቅ የሚቀንሱ ቅርጾችን ይደግፋል።
- ለለውጥ ስፋት ያላቸው ባይቶች ዜሮ-ኢስኬፕ ኢንኮዲንግ፦ በጭማሪ ቅደም ተከተል `0x00`ን ወደ `0x00 0xFF` ይስፈራል እና በ`0x00 0x00` ያጠናቅቃል፤ ዜሮ ባይት የሌለው መደበኛ እቀዳ 2 ባይቶች ብቻ ይጨምራል፣ በመቀነስ ቅደም ተከተል ደግሞ ልክ የቢት ኮምፕሊመንቱን ይሰጣል።
- ልክ የፕሪፊክስ የላይኛው ወሰን፦ `prefix_end` እና `bytes_prefix_bounds` ዝቅተኛውን የሚቃረኑ የላይኛው ወሰኖችን ያሰላሉ፤ ሙሉ `0xFF` ያለው እቀዳ በግልጽ `None`ን ይመልሳል፣ ይህም ዝም ብሎ የሚከሰትን የወሰን ዙር ይከላከላል።
- ጥብቅ ስታንዳርድ የአንቀሳቃሽ ሂደት፦ `KeyCursor` እና የባይት አንቀሳቃሹ የመቁረጥን፣ የማይገባ ኢስኬፕን፣ የማይገባ ቡሊያንን እና የመጨረሻ ቆሻሻ ባይቶችን ይጠላሉ።
- `unsafe` ምንም ሳይጠቀም የተገነባ ሲሆን፣ በ`no_std` እና `alloc` አካባቢ ውስጥ ሊሠራ ይችላል።

## የአጠቃቀም ምሳሌ

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // የተዋሃደ ኦብጀክት ስሪት ቱፕልን ኢንኮድ ያድርጉ፦ (የዶሜይን መለያ፣ የባኬት ቁጥር፣ የኦብጀክት ቁልፍ፣ የሚቀንስ የጊዜ ምልክት)።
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

  // ልክ የሆነ ከፊት-ከፍተኛ የፕሪፊክስ ክልልን ያሰሉ፤ ይህም ማካከያዎችን በማጥለል የሚከናወንን ስካን ይደግፋል።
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

## የመገናኛ መግለጫ

- `KeyEncoder`፦ ቱፕሎችን በተከታታይ የሚኢንኮድ ሲሆን፣ የመሠረታዊ ዓይነቶችን በጭማሪ እና በመቀነስ ቅደም ተከተል፣ የመጨረሻ ባይት ሕብረቁምፊዎችን እና ያልተጠናቀቁ ፕሪፊክሶችን ለመጻፍ ይደግፋል።
- `KeySink`፦ የኢንኮደር ውጤት አብስትራክሽን፤ መደበኛው እውነተኛነት `Vec<u8>`ን ይጠቀማል።
- `KeyCursor`፦ ያለመቅዳት ቅደም ተከተላዊ አንቀሳቃሽ፤ `finish` የመጨረሻ ቆሻሻ ባይቶች እንደሌሉ በጥብቅ ይፈትሻል።
- `encode_bytes`፣ `encode_bytes_prefix`፣ `encode_bytes_desc`፣ `encode_bytes_desc_prefix`፣ `decode_bytes`፣ `decode_bytes_desc`፦ ለባይት ሜዳዎች የተነጠሉ የኢንኮዲንግ እና የዲኮዲንግ ፈንክሽኖች።
- `prefix_end`፣ `prefix_end_into`፣ `prefix_end_in_place`፣ `next_key`፣ `bytes_prefix_bounds`፦ ልክ የሆኑ ከፊት-ከፍተኛ የፕሪፊክስ ወሰኖችን፣ በቦታውን ማግለልን፣ ቀጣዩን እሴት እና የክልል ስሌት የሚያከናውኑ ፈንክሽኖች።
- `encode_*_arr`፣ `encode_*_desc_arr`፣ `decode_*_arr`፣ `decode_*_desc_arr`፦ ለቋሚ ስፋት ያላቸው የስታክ አሬይዎች ያለማስጠቀም የኢንኮዲንግ እና የዲኮዲንግ ፈንክሽኖች።
- `first_byte`፣ `first_zero`፣ `last_non_byte`፣ `invert_copy`፦ ለባይት ስካን እና ለቢት ኢንቨርሽን የሚረዱ የቪክቶራይዜሽን ፈንክሽኖች።
- `Error`፦ የኢንኮዲንግ እና የዲኮዲንግ ስህተቶች ኢንሱመረንት፤ `Display`ን እና `core::error::Error`ን ያግኝ።
