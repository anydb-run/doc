# vacuum_filter

ዳይናሚክ Vacuum Filter፣ ከፍተኛ ጫና መጻፍ፣ መፈለግ እና መሰረዝን ይደግፋል፤ ለ `no_std` እና ለተንቀሳቃሽ ቬክተራይዜሽን ሁኔታዎች የተነደፈ ነው።

በWang & Zhou（VLDB） የAlternate Range አድራሻ ማወያያ እና ሲሜትሪያዊ ጥምር ማሰራጨት ላይ የተመሠረተ ሲሆን፣ ክፍል ውስጣዊነትን ገና ጠብቆ የተሻለ ቦታ አጠቃቀምን ይደግፋል። የማስወገጃ ሰንሰለት ገደቡ ሲታሰር፣ ሁሉንም ተለዋጭ በተገላቢጦም ቅደም ተከተል ወደ ቀድሞው ይመልሳል እና `Error::Full` ይመልሳል፣ በዚህም ቀድሞ የተጻፉ ቁልፎች እንዳይጠፉ ያረጋግጣል።

የተለያዩ የፊንገር ስፋቶችን ለ `Vf8` እና `Vf16` ያቀርባል፤ ሁለቱም ውስጥ ዜሮ `unsafe` ያለው የቬክተር ባኬት ማዛመዻ ከርነል አላቸው፤ በ `no_std` አካባቢ ውስጥ በራሱ የዒላማውን መረጃ መሠረት የኋላ ማዕዘን ይጠቀማል።

${ ./bench.md }

## አጠቃቀም

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // አንድ ቁልፍ ይሰርዙ፤ ሌሎቹ ቀድሞ የተጻፉ ቁልፎች ገና ሊደረሱባቸው ይችላሉ።
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // በቡድን መፈለጊያ ውስጥ ቀድሞ የተሰሉ ሃሽ እሴቶችን እንደገና ይጠቀማል፣ እንዲሁም የተለዋወጡ ቬክተር ማዛመድን ይጠቀማል።
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 የተሳሳተ አዎንታዊ ውጤት መጠንን ይቀንሳል፣ የመሳሪያውም ከ Vf8 ጋር ሲሜትሪያዊ ነው።
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## መሳሪያዎች

`Vf8` እና `Vf16` ሲሜትሪያዊ የሆነ የሜቶዶች ስብስብ ያቀርባሉ፦

- `with_capacity(item_n)`፦ በዒላማው አቅም መሠረት የባኬት ሰንጠረዡን ይመድባል፣ ባዶ አቅምን እና እጅግ አነስተኛ አቅምን በራሱ ይቆጣጠራል።
- `insert_hash(hash)` / `insert_key(key)`፦ ቀድሞ የተሰላ ሃሽ እሴትን ወይም የመጀመሪያውን ቁልፍ ይጻፋል፤ የማስወገጃ ገደቡ ሲታሰር በሙሉ ወደ ቀድሞው መመለስ ጋር `Error::Full` ይመልሳል።
- `contains_hash(hash)` / `contains_key(key)`፦ በዋናው ባኬት እና በማስቀመጫ ባኬት ውስጥ ያሉትን የፊንገር ቦታዎች በአንድ ጊዜ ያዛምዳል።
- `contains_batch(hash_li, out)`፦ በመግቢያ እና በውጤት ስሌቶች የጋራ የመጀመሪያ ክፍል መሠረት በቡድን ይፈልጋል።
- `delete_hash(hash)` / `delete_key(key)`፦ አንድን የሚስማማ የፊንገር ቅጂ ይሰርዛል፣ መሰረዙ ሳይሳክ በቂ መግባት ወይም አለመፈጸም ይመልሳል።
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`፦ የአሁኑን ሁኔታ እና የፊንገር ማከማቻ ወጪ ይነባል።
- `clear()`፦ ሁሉንም ቦታዎች ይሰርዛል፣ ግን የተመደበውን ማህደረ ትውስታ ይጠብቃል።

## የስህተት ዓይነቶች

- `Error::Full`፦ የማስወገጃ ገደቡን ደርሶ ተጨማሪ መጻፍ ስለማይቻል፣ ሁሉንም ለውጥ ወደ ቀድሞው አድርጎ መመለስ ተጠናቋል።
- `Error::CapacityOverflow`፦ የአቅም ስሌቱ ከሊደረስበት የሚችለው የማህደረ ትውስታ ወሰን በላይ ይደርሳል።

## ባህሪያት እና ጥገኝነቶች

በራስ-ሰር የተቀመጠው `std` ባህሪ በሥራ ጊዜ የቬክተር ትእዛዝ ልኬትን ለማብራት ይከፍታል፤ የራስ-ሰር ባህሪውን ከዘጋ በኋላ `alloc` ብቻ ይጠጋል።

- [ihash](https://crates.io/crates/ihash)፦ የመጀመሪያውን ቁልፍ ሃሽ ለማስላት።
- [fearless_simd](https://crates.io/crates/fearless_simd)፦ ደህና እና ተንቀሳቃሽ የቬክተር ማዛመድ።
