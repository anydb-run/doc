# ultra_loglog

የ `no_std` እና `alloc` ደገፍ ያደረገ UltraLogLog የመጠን ግምት ማጣሪያ፣ በ VLDB 2024 የ Otmar Ertl የቀረበውን 8 ቢት መዝገብ ኮዲንግ እና ጥገኝ FGRA ገምጋማ ያስፈጻፍታል።

በ [fearless_simd](https://crates.io/crates/fearless_simd) የመዝገብ ማሟያን ውዷዊ በሆነ ሁኔታ ለማፋጠን፣ በ [libm](https://crates.io/crates/libm) ያለ መደቀድ ማስያ ሂሳብ ለማቅረብ፣ በ [ihash](https://crates.io/crates/ihash) በሥርዓት ባይት መተኛ ለማቅረብ ያገለግላል።

## የአፈጻጸም ግምገማ

በ Apple Silicon አታች ግንባታ ሥር የተገኙ የመሠረታዊ ግምገማ ትክክለኛ ውጤቶች ከዚህ በታች ቀርበዋል።

የማሟያ ውጤት (ውዷዊ ከስካላር ማጣኝ አፈጻጸም ጋር)፦

- `p=10` (1024 ባይት መዝገብ)፦ ውዷዊ `91.5 ns` (`11.19 GB/s`)፣ ስካላር `941.9 ns`፣ ፈጠንኛነት `10.30x`
- `p=12` (4096 ባይት መዝገብ)፦ ውዷዊ `370.9 ns` (`11.04 GB/s`)፣ ስካላር `4150.9 ns`፣ ፈጠንኛነት `11.19x`
- `p=14` (16384 ባይት መዝገብ)፦ ውዷዊ `1488.4 ns` (`11.01 GB/s`)፣ ስካላር `26190.1 ns`፣ ፈጠንኛነት `17.60x`

አንድ እና አርባ-ማስፋጊ ውቅር የመግባት ውጤት (1,000,000 ዕድገት 64 ቢት መተኛ)፦

- `p=10`፦ አንድ `1.75 ns/op` (`570.5 M/s`)፣ ውቅር `1.59 ns/op` (`630.5 M/s`)
- `p=12`፦ አንድ `2.32 ns/op` (`431.2 M/s`)፣ ውቅር `2.16 ns/op` (`463.4 M/s`)
- `p=14`፦ አንድ `3.79 ns/op` (`263.6 M/s`)፣ ውቅር `3.44 ns/op` (`290.7 M/s`)

ትክክለኛነት ግምገማ (መጠን `100000`፣ 256 ነጻ ፈተኔዎች)፦

- `p=10` (ማህበብ 1024 ባይት)፦ አማካይ ልዩነት `-0.034%`፣ በፈተና ዝግጁ ዛፎ ዝርዝር `2.304%`፣ ንድፍ ዋጋ `2.444%`፣ ተመሳሳይ ማህበብ HyperLogLog ንድፍ ዋጋ `3.250%`
- `p=12` (ማህበብ 4096 ባይት)፦ አማካይ ልዩነት `-0.162%`፣ በፈተና ዝግጁ ዛፎ ዝርዝር `1.200%`፣ ንድፍ ዋጋ `1.222%`፣ ተመሳሳይ ማህበብ HyperLogLog ንድፍ ዋጋ `1.625%`

## ባህሪያት

- የትክክለኛነት መለኪያ ክልል `4..=20` ተገደብቋል፣ ከክልል ውጪ ወይም ትክክለኛነት ፍጭት ሲከሰት ግልጽ ስህተት ይመልሳል
- አንድ ባይት መዝገብ በ `(k << 2) | h` ይኮድ፣ `0` ባዶ ቦታ ይገልጻል፣ የላይ 6 ቢቶች ዋና ሥዮም ይመዝግባሉ፣ የታች 2 ቢቶች ካልካዊ ታሪክ ቦታ ይመዝግባሉ
- መግባት እና ማሟያ ተመሳሳይ የመዝገብ ሽግግር ሕጎችን ይከተላሉ፣ መቀየሪያ፣ ጥምረት እና ነጻ ሕጎችን ያሟላሉ
- የማሟያ አስተዋጽኦ ያለ ግንኙነት ውዷዊ ትዕዛዞችን ይጠቀማል፣ ከስካላር ማጣኝ አፈጻጸም በባይት ደረጃ ተመሳሳይ ነው
- በስርጭት ቅጽ ውስጥ ማጅኝ ቁጥር፣ ብራንድ፣ ተጠቃቀመ ዳታ እና የመዝገብ ብቃት ማረጋገጫ ተካትቷል፣ ዜሮ-ቅጣት ማግባት ቅጽ በቀጥታ ግምት ለማድረግ ይደግፋል
- ጥራት ያለው Rust አስተዋጽኦ፣ ዜሮ `unsafe`

## የመጠቀም አሳራሽ

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // ሁለት ነጻ ሥዕሎች ውስጥ መገናኛ ያላቸው ቁልፍ ስብስቦችን መጻጠር።
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // ውዷዊ መዝገብ ማሟያ መጠቀም።
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // ስርጭት ሥርጭት በመጠቀም እና ዜሮ-ቅጣት ማግባት ቅጽ በማረጋገጥ መነበብ።
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## መተባበር ማብራሪያ

- `MIN_PRECISION`፣ `MAX_PRECISION`፣ `HEADER_LEN`፦ የትክክለኛነት ዶብ እና የስርጭት አንግል ርዝማታ ቋሚዎች
- `UltraLogLog`፦ ተለዋዋጭ የመጠን ግምት ሥዕል፣ `new`፣ `add_hash`፣ `add_key`፣ `add_hash_batch`፣ `merge`፣ `estimate`፣ `precision`፣ `len`፣ `is_empty`፣ `clear`፣ `as_bytes`፣ `to_bytes`፣ `from_bytes`፣ `as_ref` ያቀርባል
- `UltraLogLogRef`፦ በስርጭት ባይቶች ላይ የተመሠረተ ዜሮ-ቅጣት አንባብ-ሁሉ ቅጽ፣ `from_bytes`፣ `precision`፣ `estimate`፣ `as_bytes`፣ `is_empty` ያቀርባል
- `merge_bytes`፦ በውዷዊ ትዕዛዞች ላይ የተመሠረተ በኩር ላይ የመዝገብ ባይቶች ማሟያ ተግባር
- `merge_bytes_scalar`፣ `merge_reg_scalar`፦ ስካላር ማጣኝ ማሟያ ተግባራት፣ ለተመሳሳይነት ማረጋገጫ እና ለትኩስ ግምገማ
- `Error`፦ የለዳ ማረጋገጫ፣ ማሟያ እና የስርጭት መተላለጭ ሲያልፈ የሚመለሰው ስህተት ስብስብ፣ `Display` እና `core::error::Error` ያሟላል
