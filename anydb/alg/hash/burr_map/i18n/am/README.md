# burr_map

የ Bumped Ribbon Retrieval (BuRR) ጥገት ገንባብ፣ ለስታቲክ ጥብቅ-ማንበብ ቁልፍ-እሴት መገኛ የተዘጋጀ ነው። ማንኛውንም ብቅ-ለስ (1 ክራ 64 ብቶች) እሴት ጥብቅ መድረክ፣ ከመረጃ ብልጽግና ዝቅተኛ ገደብ ጠቅላይ የቦታ ወጪ፣ ሳይሆን ቀመር ጥገኝነት ዜሮ-ማጣመር ማመሳሰሻ፣ እና በ `fearless_simd` ላይ የተመሰረተ ገጽ GF(2) የቬክተር ሶስት ትክክል ፍለጋ ይደግፋል።

${ ./bench.md }

## ገባዎች

- ንጹህ `no_std` + `alloc` ጥገት፣ ሳይሆን `unsafe` ኮድ
- ብዙ-ክፍል ገጽ መስመራዊ ሥርዓት እና ቤሉ-ማሽበር ገደብ (bump threshold) በመጠቀም፣ የመጨረሻ አካላት ወደ ተደራጀ ትክክለኛ መልስ ሙላት ይሸሇዋሉ፣ ለብቃታዊ ቁልፍ ስብስብ ጥገትን ያረጋግጣል
- የተጻፋ እሴቶች በብቅ-ለስ ማስኬ ገደብ በራስ-ራስ ይቆራሉ፣ አልተመዘገቡ ቁልፎች ሲፈለጉ ማንኛውንም ተመሳሳይ ብቅ-ለስ እሴት ይመልሳል
- ጥብቅ በቀመር ቁጥር ያላት ማሰራጭ ቅርጽ፣ ሲመረቅ ማገጃ ቁጥር፣ ቀመር፣ ብቅ-ለስ፣ አቀማመጥ፣ ማሟላት ብቶች እና የመጨረሻ ተጨማሪ መረጃ በሙሉ ይገመግማል፣ ማንኛውንም ቀመር ባት መቆሻ-በቆሻ ዜሮ-ማጣመር ተጠቃሚ ማመሳሰሻ ይደግፋል
- ለተወለጠ የባት ቀመር ብቅ-ለስ (8፣ 16፣ 32፣ 64 ብቶች) ያለ ቅጣት SIMD ሶስት ትክክል እና አራት-ተፈጸመ አብነት ባቹ ፍለጋ ይሰጣል፣ እና በ `no_std` አካባቢ ወደ ጥገት-ቅጅ መደበኛ ቬክተር ደረጃ ይመለሳል

## የተጠቃሚ ማሳያ

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // በ 8 ብቶች እሴት ስፋት ስታቲክ ጥብቅ-ማንበብ መገኛ ገንባብ
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // ከማሰራጭ በኋላ በቀጥታ ዜሮ-ማጣመር ተጠቃሚ ማመሳሰሻ በመጠቀም ፍለጋ
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## የተላላፊ ግልጽነት

### BurrMap

- `from_pairs`፡ ከቅድመ-ፓራሲያ `(hash, val)` ጥንካሬዎች መገኛ ገንባብ፣ ተደጋጋሚ ፓራሲያ እና ከደረጃ ውጪ ብቅ-ለስ ይቆጣል
- `from_key_vals`፡ በ `ihash::hash64` ባት ቁልፎችን በማፓራሲይ መገኛ ገንባብ
- `get_hash` / `get_key`፡ ማንኛውንም አንድ ቁልፍ ፍለጋ
- `get_batch`፡ ባቹ ፓራሲያ ፍለጋ፣ የእቅጣት እና የውጤት ቅርጭ ተጋራ ቅድመ-አካል ያጽፋል
- `len` / `is_empty` / `bits`፡ የቁልፎች ብዛት፣ ማንኛውንም መብረቅ እና የእሴት ብቅ-ለስ ይመልሳል
- `bytes` / `overhead_ratio`፡ ሙሉ ማሰራጭ ባት ብዛት እና ከመኖራዊ ዝቅተኛ ገደብ ጋር በተወያየ ተጨማሪ ቦታ ቅጽ ይመልሳል
- `to_bytes` / `from_bytes`፡ ማስረዝ ለሚያስፈልጋት ትክክለኛ ፍተኛ ቅርጽ ማቀናጅት እና ማንብስ
- `as_ref`፡ ዜሮ-ማጣመር ማመሳሰሻ `BurrMapRef` ለመጠቀም ተጠቃሚ ማመሳሰሻ

### BurrMapRef

- `from_bytes`፡ ዜሮ ሕብስብ ማዋጣት ገንባብ ማረጋገጫ እና ባት ቅርጭ ተጠቃሚ ማመሳሰሻ፣ ሳይሆን ቀመር ጥገኝነት
- `get_hash` / `get_key` / `get_batch`፡ ከ `BurrMap` ጋር የተጣጣመ ፍለጋ ተላላፊ
- `len` / `is_empty` / `bits`፡ የቁልፎች ብዛት፣ ማንኛውንም መብረቅ እና የእሴት ብቅ-ለስ ይመልሳል

### Error

- `DuplicateKey`፡ ወደ ላይ ተደጋጋሚ ቁልፍ ፓራሲያ ጭነት
- `InvalidBits`፡ የእሴት ብቅ-ለስ በ `1..=64` ውስጥ አይደለም
- `InvalidFormat`፡ ማገጃ ቁጥር፣ ቀመር፣ ተጠቃሚ ምልክት፣ ማሟላት ብቶች ወይም የመጨረሻ ባቶች ይዘራል
- `Truncated`፡ የእቅጣት ቦታ በፊት ገድሎ ይቀዳል
- `InvalidLayout`፡ ራስ፣ ፋሻ ፓራሜተሮች ወይም መልስ ሙላት ገደቦች ተረግፉ

## ተዛግብ አማካዮች

- [ihash](https://crates.io/crates/ihash)፡ ምላሽ-ተረጋጊ ፈጣን 64 ብቶች ነፋስ ፓራሲያ
- [fearless_simd](https://crates.io/crates/fearless_simd)፡ ዜሮ `unsafe` በመደብቅ ያልተወሰነ SIMD ምላሽ
