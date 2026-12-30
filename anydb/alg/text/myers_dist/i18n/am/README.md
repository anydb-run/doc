# myers_dist

`no_std`ን የሚደግፍ Myers ቢት-ፓራለል ኤዲቲንግ ዲስታንስ እና Ukkonen ባንድ ዋጋ-ቅባት Levenshtein ዲስታንስ ባቢሎቴክ። ከ [fearless_simd](https://crates.io/crates/fearless_simd) የተገነባ ጋራ ግንባለ-ጨረራ ቅጥያ ጠብላ አለው።

አንድ-ዋጋ ሁኔታዎች Myers ቢት-ፓራለል መንገድ ይሸኑ፣ ካላይ-ያልሆኑ ተጠቃቀሚ ዋጋዎች እና የገደብ ቅጥያ ሁኔታዎች Ukkonen ተመሳሳይ-ያልሆነ ባንድ ድያናሚክ ፕሮግራሚንግ ይሸኑ፣ ሴማንቲክስ ከ PostgreSQL `levenshtein` እና `levenshtein_less_equal` ጋር ስስር ይጠብቃል።

## የፍጥነት ማጭን

የማጭን አካባቢ Apple M2 Max ነው፣ `bench` ቅጅት-ገንባ (ሙሉ ስኬት ግንባታ ሲገኝ ማሻሻል) በኩራት ተዘጋጅቷል፣ ሁሉም መንገዶች ምስክር ፊንገር አንፃዊ ናቸው።

- ASCII ርዝመት 16፡ Myers 63.12 ns፣ ስካላር ድያናሚክ ፕሮግራሚንግ 250.68 ns (በ3.97 ጊዜ ፈጠንታ)
- ASCII ርዝመት 64፡ Myers 277.41 ns፣ ስካላር ድያናሚክ ፕሮግራሚንግ 3581.13 ns (በ12.91 ጊዜ ፈጠንታ)
- ASCII ርዝመት 128፡ Myers 857.79 ns፣ ስካላር ድያናሚክ ፕሮግራሚንግ 18604.90 ns (በ21.69 ጊዜ ፈጠንታ)
- ASCII ርዝመት 255፡ Myers 2176.60 ns፣ ስካላር ድያናሚክ ፕሮግራሚንግ 69448.55 ns (በ31.91 ጊዜ ፈጠንታ)
- Unicode ርዝመት 16፡ ቻረክተር ስንጥ 80.02 ns፣ ስትሪንግ 122.71 ns፣ ስካላር ድያናሚክ ፕሮግራሚንግ 337.07 ns (በ4.21 ጊዜ ፈጠንታ)
- Unicode ርዝመት 64፡ ቻረክተር ስንጥ 369.12 ns፣ ስትሪንግ 650.58 ns፣ ስካላር ድያናሚክ ፕሮግራሚንግ 4393.22 ns (በ11.90 ጊዜ ፈጠንታ)
- Unicode ርዝመት 128፡ ቻረክተር ስንጥ 1620.96 ns፣ ስትሪንግ 1163.87 ns፣ ስካላር ድያናሚክ ፕሮግራሚንግ 18795.30 ns (በ11.60 ጊዜ ፈጠንታ)
- Unicode ርዝመት 255፡ ቻረክተር ስንጥ 3309.11 ns፣ ስትሪንግ 4949.59 ns፣ ስካላር ድያናሚክ ፕሮግራሚንግ 72872.69 ns (በ22.02 ጊዜ ፈጠንታ)
- ጋራ ግንባለ 256 ባይት (በ240 ስፍት አግላገላ)፡ ቬክተር መንገድ 6.69 ns፣ ስካላር መንገድ 95.93 ns (በ14.33 ጊዜ ፈጠንታ)

## ባህሪያት

- ጋራ ግንባለ እና ጋራ ጨረራ መጀመሪያ ከ SIMD ይቀረጳሉ፣ UTF-8 ስትሪንጎች በቻረክተር ድንበር ይጠበቃሉ፣ ዋና ስሌት ርዝመትን ይቀንሳሉ
- አንድ-ዋጋ Myers ቢት-ፓራለል አልጎሪዝምን ይጠቀማሉ፡ አጭር ግቤቶች ወርድ-አንድ መንገድ፣ መካከለኛ ግቤቶች ስታክ ላይ ብዙ-ወርድ ብሎኮች፣ በጣም ረጅም ግቤቶች `alloc` ሲነቃ ወደ ዲ ልቀት ይመለሳሉ
- ማንኛውንም ካላይ-ያልሆነ መትከል/ማግፋት/ለውጥ ዋጋ እና የገደብ ቅጥያ ይደግፋል፣ በእውነተኛ ዲያግናል ግጭት ላርጅነትን ይገድባል፣ ነጠላ ዋጋ እና ተመሳሳይ-ያልሆነ ዋጋዎችን በትክክል ይደርሳል
- ሙሉ በሙሉ ተጠበቀ Rust ተመራመር፣ ዜሮ `unsafe`፣ `alloc` ሲገደብ እንኳን በስታክ አቅም ውስጥ ያለ-ልቀት ማርከስ

## የመጠቀም ማሳያ

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // አንድ-ዋጋ ባይት ኤዲቲንግ ዲስታንስ (Myers ቢት-ፓራለል)።
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD ጋራ ግንባለ እና ጨረራ ርዝመት።
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 ስትሪንግ Unicode ኤዲቲንግ ዲስታንስ።
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // ከ PostgreSQL ሴማንቲክስ ጋር አንፃዊ ዋጋ-ቅባት Levenshtein ዲስታንስ።
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // ኔጋቲቭ ዋጋዎችን ይወዳላል።
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## የመገባት ስርጭት

- `Cost`፡ ካላይ-ያልሆነ ኦፕሬሽን ዋጋ ስትረክት፣ `ins`፣ `del`፣ `sub` መስኮች እና `UNIT`፣ `new`፣ `try_new`፣ `is_unit` ያቅጣል
- `Error`፡ የስህተት ኤኑመሬሽን፣ `NegativeCost`፣ `InputTooLong`፣ `Overflow`ን ያጠቃል፣ `Display` እና `core::error::Error`ን ያተግባራል
- `edit_bytes`፡ አንድ-ዋጋ ባይት ስንጥ ኤዲቲንግ ዲስታንስ (`alloc` ባህሪ ማንቃት ያስፈልጋል)
- `try_edit_bytes`፣ `try_edit_chars`፣ `try_edit_str`፡ ስህተት ማስመልስ የሚችሉ አንድ-ዋጋ ኤዲቲንግ ዲስታንስ፣ ያለ-ልቀት `no_std` ጥላታ ይደግፋሉ
- `try_distance_bytes`፣ `try_distance_chars`፣ `try_distance_str`፡ ማንኛውንም ካላይ-ያልሆነ ዋጋ ውስጥ ጥብቅ ዋጋ-ቅባት ኤዲቲንግ ዲስታንስ
- `try_distance_bytes_less_equal`፣ `try_distance_chars_less_equal`፣ `try_distance_str_less_equal`፡ ገደብ-ቅጥያ ያለው ዋጋ-ቅባት ኤዲቲንግ ዲስታንስ፣ `min(distance, max_d + 1)` ያስመልሳል
- `common_prefix_len`፣ `common_suffix_len`፡ በቬክተር ትዕዛዞች ላይ የተመሰረቱ ረጅም ጋራ ባይት ግንባለ እና ጨረራ ርዝመቶችን ለማስላት
