# xor_filter

ጠጣር Binary Fuse ማጣሪያ፣ ለ-LSM የ-SST ክፍል ማጣሪያ ሥርዓት ለመጠቀም።

ግላብ ጊዜ ቁልፎችን ወደ `u64` በሓሺ ሲቀይር ሰንደቅ ይፈጥራል፤ ማንበብ "አይኖት" ወይም "ሊኖት ይችላል" ብቻ ይመልሳል፣ ስህተት-አይደለም የለም። 8-ቢት ፊንግርፕሪንት በ1 ሚሊዮን ቁልፎች ለሚያነሳባ ወደ 9 bits/key ይጠጋሃል፣ የስህተት መጠን በግምት 0.4% ሲሆን፣ በእያንዳንዱ ፍላጎት 3 ጊዜ የዋጋ መቆጣጠር ያስፈልጋል።

ለ-`std` አይመሰረትም፣ `alloc` ብቻ ይጠቀማል። ማጣሪያው ራሱን አይገልጽም፦ መግለጫ፣ ቁልፍ ቁጥር፣ የፊንግርፕሪንት ዝርዝር ብቻ ሙሉው ይሆናል፤ ሞግኖ፣ ዋና ርዕስ፣ የባይት ቅደም ተከተል እና የመረጋገጫ ድምር ውጫዊው የ-SST ገጽ ቦታ ይሸከማል። የማንበብ ጎን ከካቫፕ ብሎክ ውስጥ ያለውን ፊንግርፕሪንት በቀጥታ ማገዛ ይችላል፣ ሙሉውን ማጣሪያ መተርፍ አያስፈልግም።

## ፍጥነት

1 ሚሊዮን ቁልፎች፣ 100 ሺህ ፍላጎቶች፣ Apple M2 Max፣ የ-release ግንባታ። የፍጥነት ሰሌዳው በፍሪዝ ይገለጻል፣ ክፍያው በቅጂ ሚሊዮን ተግባራት በቅጂ ነው፣ ለዞም የተሻለ፤ የዋጋ ሰሌዳ ደግሞ አነስተኛ የተሻለ። የማዳመጥ ሂደት ከላይ ደረጃ ግብረ-አርፊቲክ ገና የተገኘ `u64` ይቀበላል፣ የ-ihash key ሂደት ከመጀመሪያው ቁልፍ ጀምሮ ይሽበሰባል።

<!-- BENCH:BEGIN -->

![የፍጥነት ንጽጽር](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| አቀማመጥ | ግንባታ M keys/s | ገባ M query/s | አልገባም M query/s |
| --- | ---: | ---: | ---: |
xor_filter（ቅድመ ሃሽ） | 40.73 | 1027.24 | 974.19 |
xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
xor_filter（የመሸጎጫ እይታ） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| አቀማመጥ | bits/key | የስህተት መጠን | ዋጋ |
| --- | ---: | ---: | ---: |
xor_filter（ቅድመ ሃሽ） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### የባለብዙ መድረክ ቬክተር ማፋጠን ንጽጽር

በ`cargo +nightly bench -p xor_filter --bench simd` መጠቀም በApple M2 Max ላይ በተግባር ተፈትኗል (262144 ቁልፎች፣ 100,000 ጊዜ ማግኘት፣ የሁሉም ቬክተርና ስካላር መንገዶች ውጤቶች ሙሉ በሙሉ ተመሳሳይ ናቸው)፡

- `FastLocalBloom` ተገኝቷ፡ ስካላር 197.35 M query/s፣ ቬክተር 368.69 M query/s፣ በቡድን 405.07 M query/s
- `FastLocalBloom` አልተገኘም፡ ስካላር 72.76 M query/s፣ ቬክተር 379.43 M query/s፣ በቡድን 429.46 M query/s
- `Ribbon` 7 ቢት ተገኝቷ፡ ስካላር 22.09 M query/s፣ ቬክተር 93.79 M query/s፣ በቡድን 110.89 M query/s
- `Ribbon` 7 ቢት አልተገኘም፡ ስካላር 22.57 M query/s፣ ቬክተር 93.92 M query/s፣ በቡድን 112.53 M query/s
- `Ribbon` 8 ቢት ተገኝቷ፡ ስካላር 26.56 M query/s፣ ቬክተር 175.78 M query/s፣ በቡድን 247.82 M query/s
- `Ribbon` 8 ቢት አልተገኘም፡ ስካላር 26.70 M query/s፣ ቬክተር 175.50 M query/s፣ በቡድን 253.93 M query/s
- `Bf8` በቡድን ምርመራ፡ ተገኝቷ 1046.87 M query/s፣ አልተገኘም 982.24 M query/s

"ማዳመጥ" ማለት ግቤቱ በዋናነት `ihash::hash64` `u64` ቢሆን፣ ማጣሪያው በ-seed ላይ የሚመሰረተ ቢት ሽግግር አንድ ጊዜ ብቻ ያደርጋል፣ ሙሉ ሓሺ አይሰላም። ከ-`xorf`፣ `xorfilter-rs` ጋር ሲነጻጸር ይህንን መስፈርት ይመልከት፣ ሶስቱም ማጣሪያውን ብቻ ይፈትናሉ። "ihash key" የእያንዳንዱ ቁልፍ የሓሺ ዋጋን ይቀዳም፣ ከመጀመሪያው የቁልፍ ባይቶች ወደ ማጣሪያ ግባና ለመውጫ ጊዜን ይወክላል።

የፍላጎት መንገድ በእያንዳንዱ ቁልፍ ቋሚ 3 ጊዜ ፊንግርፕሪንት ማንበብ፣ 3 ጊዜ XOR፣ አንድ ጊዜ ማወዳደር፣ ዘርፍ የለም። 4-ወገን የወረፋ ፍላጎት 12 ጊዜ ማንበብ ጭብጭብት ያቀምጣል፣ ትንሽ ክፍል በ-L1 ውስጥ ሲሆን ከእያንዳንዱ ፍላጎት በግምት 10% ፈጣን ነው።

በግንባታ ጊዜ የፊንግርፕሪንት ዝርዝር ወደ 0 ይጀምራል፣ ያልተመደቡ ቦታዎች 0ን ይጠበቁ፣ ሙሉ ዝርዝር መሙላትን ይቆጠባል። ግንባታ ሲገዛ እስከ 1000 ጊዜ ይሞኛል፣ ለእያንዳንዱ ተግባር የቁጥር ዝርዝር፣ ቦታ መጠቀሚያ መጠቆያ እና የፊንግርፕሪንት ዝርዝር ብቻ ይጀምራል፣ ሌላ ጊዜ አይገጣጥም።

ክፍል ግንባታ ጊዜ፣ 4K ቁልፎች ወደ 11 bits/key፣ 32K ቁልፎች ወደ 9.75 bits/key፣ 64K ቁልፎች ወደ 9.5 bits/key፣ 1M ቁልፎች ወደ 9.0 bits/key፤ ከ-4K እስከ-64K የፍላጎት ፍሪዝ በዋናነት አይቀየርም። ቀጥታ ማከማቸ 64K ቁልፎችን ይቀበላል፤ በ-4 KiB ቦታ ሲከማች 32K ቁልፎችን ይቀበላል፣ 3 KiB ፍለጋ ግዝፈት ከ2 ቦታዎች በፍጹም አይጎተትም፣ 64K ሁልጊዜ 2 ቦታዎችን ይጎታል።

ንጽጽሩ ለ [xorf 0.13](https://crates.io/crates/xorf) እና [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs) ነው። `Xorfilter` 0.2.2 እና `xorfilter-rs` ተመሳሳይ የላይብረሪ ስም ይጠቀማሉ፣ `fusefilter` 0.1.0 በየጊዜው nightly ላይ አይገጣጥምም፣ ሁለቱም በራስ-ሰር የተለያየ መለኪያ ውስጥ አልተካተቱም።

`./bench.sh` Criterionን ይሥራል፣ `target/criterion`ን ያነብባል፣ SVG ይፈጥራል እና ከላይ ያሉትን ሰሌዳዎችና ምስሎችን ይቀይራል። ማቅራት ሲገዛ `i18n/zh/bench.svg` የአካባቢ ፋይል ይቆጠባል።

## መጠቀም

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

ተመሳሳይ ቁልፍ በግላብ እና በፍላጎት ጊዜ ተመሳሳይ የሓሺ ፈንክሽን መጠቀም አለብህ። የቁልፍ መገብያ በቋሚነት `ihash::hash64` ይጠቀማል። ላይ ደረጃ ይህንን ሓሺ ካሰላ፣ የማዳመጥ መገብያን ዳግም-ጠቀም አድርጎ ሁለተኛ ሓሺን ያስወግዳል።

## መገብያ

### ግንባታ

- `Bf8::from_keys(&keys)`፡ መጀመሪያውን ቁልፎች ይቀበላል፣ ውስጥ `ihash::hash64` በመጠቀም ይሽበሰባል፣ ያደራጅናል፣ ያለቀል።
- `Bf8::try_from_hashes(&hash_li)`፡ በማንኛውም ቅደም ተከተል ያሉ hash ይቀበላል፣ ውስጥ ያደራጅናል ያለቀል፣ ላይ ደረጃ ግብረ-አርፊቲክ hash ያለበትን ሁኔታ ይስማማል።
- `Bf8::from_sorted_hashes(&hashes)`፡ ትክክለኛ መጨረሻ ያስፈልጋል፣ ደረጃ ማስቀመጥና ምቀረጫ ያስወግዳል፣ የ-SST ግንባታ ደረጃ ግብረ-አርፊቲክ ደረጃ ያሉበትን hash ለሚስማሙ ነው።
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`፡ ከተጠሪው ያለው መግለጫ እና ፊንግርፕሪንት ይጀምራል። ተጠሪው መጀመሪያ ውጫዊ crc32 እና ርዝመት መረጋገጥ አለባቸው።
- `Scratch::with_capacity(key_n)` ዳግም ጠቀም የሚችሉ መካከላኛ ምርጥ ይያዛል። `from_keys_with`፣ `try_from_hashes_with`፣ `from_sorted_hashes_with` ተመሳሳይ መካከላኛ ምርጥ ያገናኛሉ፣ በእያንዳንዱ ክፍል peeling ዝርዝርን ዳግም ማከፋፈል ያስወግዳሉ። መካከላኛ ምርጥ አይተሣሰርም፣ ንጹር ግንባታ ዝርዝር ወደ 26 B/key፣ hash ቦቫ ሲያካትት ወደ 34 B/key።
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (ወይም `with_key_count_and_bits`)፡ ለፍሰታዊ አንድ ጊዜ ግንባታ የተዘጋጀ 64 ባይት የተስተካከለ በብሎክ የሚሠራ የብሉም ፊልተር ገንቢ፤ `push_hash`ን በመጠቀም ሙሉ የሃሽ ሰንጠረዥን ሳይቀምስ ቀጥታ ቢትዎችን ያስቀምሳል፣ `finish()`ም ባዶ ግብዓት ሲኖር `None` ይመልሳል፣ የሚያስፈልገውን የባይት መጠን በቅድሚያ ለመገመት `byte_len_for_keys`ን መጠቀም ይቻላል።

### ፍላጎት

- `contains(hash)`፡ ግብረ-አርፊቲክ የተሽበሰበ `u64` ይፈልጋል፣ ሌላ ጊዜ አይሽበሰብም።
- `contains_key(key)`፡ መጀመሪያውን ቁልፍ ይፈልጋል፣ ውስጥ `ihash::hash64` በመጠቀም ይሽበሰባል።
- `contains_keys(keys, out)`፡ የወረፋ የመጀመሪያ ቁልፎች ፍላጎት፣ እያንዳንዱ ቁልፍ አንድ ጊዜ ብቻ ይሽበሰባል፣ 4-ወገን ጭብጭብት።
- `contains_batch(hashes, out)`፡ የወረፋ የማዳመጥ ግቤቶች ፍላጎት፣ ውጤቱ ወደ `out` ይጻፋል።
- `contains_batch_vec(hashes)`፡ የወረፋ የማዳመጥ ግቤቶች ፍላጎት፣ አዲስ የተመደበ `Vec<bool>` ይመልሳል።

የወረፋ መገብያዎች `keys` እና `out` የጋራ ጀርፈን ብቻ ይያዛሉ፣ ከዚያ በላይ ያሉ ገቢዎች ግብረ-አርፊቲክ ዋጋ ይቆጠባሉ።

### ማገዛና መጀመሪያ

- `as_ref()`፡ ዜሮ-ምቀረጫ ማገዛ ማጣሪያ።
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`፡ ከካቫፕ ብሎክ ውስጥ ያለ መግለጫ እና የፊንግርፕሪንት ቁራጭ ከጀመሮ እይታ ይጀምራል፣ ህንፀት እና ርዝመት ብቻ ይረጋግጣል።
- `Filter::from_parts` `Vec` ይቀበላል፣ `Ref::from_parts` ቁራጭ ይቀበላል፤ የመጀመሪያው ፊንግርፕሪንት ይቆጣጠራል፣ ሁለተኛው ይገዛል።
- `desc()` `Desc` ይመልሳል፣ `fingerprint_li()` መጀመሪያውን የፊንግርፕሪንት ዝርዝር ይመልሳል።

`Bf8`፣ `Bf16`፣ `Bf32`፣ `Bf64` የሶስት ቀለም ፊንግርፕሪንት ስፋት ስም-ሳክ ናቸው። በቋሚነት `Bf8` ይጠቀማል፤ ዝቅተኛ የስህተት መጠን ሲፈልግ `Bf16` ይጠቀማል፣ ወደ 18 bits/key፣ የስህተት መጠን ወደ 0.0015%።

### ቦታ-መሰረት ፍለጋ

የ-SST የፊንግርፕሪንት ዝርዝር በያለቀ 4 KiB ቅጽል ቦታዎች ውስጥ ሊከማች ይችላል። በዚህ ጊዜ `Ref` አይገነባም፣ `Desc` በቀጥታ ይፈልጋል፦

- `Desc::probe::<T>(hash)` `Probe { fingerprint, index_li }` ይመልሳል፣ ሦስቱ መለያዎች በሦስት ተኩላት ክፍሎች ውስጥ ይገኛሉ፣ ግዝፈቱ `3 * seg_len` ነው።
- የማከማቻ ሥርዓት `index * size_of::<T>()` በመጠቀም ባይት መፈጠር ይቀይራል፣ ከዚያ በ `slot_bytes` ሲካፈል የቦታ ቁጥር እና በቦታው ውስጥ ያለ መፈጠር ይሰጣል፣ የግዝፈቱን ሚዛን ብቻ ይጫንታል (32K በዋናነት 1 ወይም 2፣ 64K ከ3 በላይ አይደለም)፣ የቦታ crc ሲረጋገጥ ሦስቱን ፊንግርፕሪንቶች ያነብባል እና XOR ያደርጋል።
- `Desc::fingerprint_len()` የፊንግርፕሪንት ጠቅላላ ቁጥር ይመልሳል፣ የቦታ ሚዛን ማረጋገጫ ለመጠቀም።

በ-Bf8 ሲቆጠር፣ 32K ቁልፎች ክፍል `seg_len` 1024 ነው፣ ግዝፈት 3 KiB፣ ከ2 የ4 KiB ቦታዎች በፍጹም አይጎታም፤ 64K ቁልፎች ክፍል ግዝፈት 6 KiB፣ ሁልጊዜ 2 ቦታዎችን ይጎታል (Bf16 ግዝፈት 12 KiB፣ 3 ቦታዎችን ይጎታል)።

### መጀመሪያ ማሳሰቢያ

- `len()`፡ የተገቡ hash ቁጥር።
- `is_empty()`፡ መብላ ማጣሪያ መሆኑን ይጠይቃል።
- `bits_per_key()`፡ በእያንዳንዱ ቁልፍ የሚወሰድ የፊንግርፕሪንት ቢቶች።
- `bytes()`፡ የፊንግርፕሪንት ዝርዝር ባይቶች፣ ውጫዊ ዋና ርዕስ እና የመረጋገጫ ድምር ሳይቀዳ።

## የተገለጸ ቅጥፍ

ማጣሪያው ዋና ርዕስ አይጻፍም፣ ሞግኖም አይጻፍም። ውጫዊው የ-SST ገጽ ቦታ የkind፣ የክፍል ቁጥር፣ ርዝመት እና crc32ን ይሸከማል፣ ስለዚህ ተመሳሳይ ፊንግርፕሪንት በ-SST ገጽ፣ ካቫፕ ወይም በ-mmap ውስጥ ሊቀመጥ ይችላል፣ ሌላ ጊዜ መተርፍ አያስፈልግም።

- `Desc`፡ `seed`፣ `seg_len`፣ `seg_count_len`
- `n`፡ የተገቡ hash ቁጥር
- የፊንግርፕሪንት ዝርዝር፡ `seg_count_len + 2 * seg_len` ኤለመንቶች፣ ስፋት 8፣ 16፣ 32 ወይም 64 ቢት
- የባይት ቅደም ተከተል እና ሙሉነት፡ በውጫዊው ይወሰዳል፣ ግላብ እና ማንበብ ተመሳሳይ መሆን አለባቸው

የፊንግርፕሪንት ዝርዝር ርዝመት በመግለጫው ብቻ ይወሰዳል። `seg_len` ከ4 ትንሽ ወይም እኩል የ2 ግብረ-አርፊቲክ ነው፣ ከፍተኛው 1048576፤ `seg_count_len` የ `seg_len` ሙሉ ቁጥር ብዜት ነው።

መብላ ማጣሪያ `n` 0 ነው፣ የፊንግርፕሪንት ዝርዝር ባዶ ነው፣ ዋንጭ ፍላጎት ግን ሊታደርግ ይችላል።

## ግንባታ አግዋህና መጭላት

የBinary Fuse ግንባታ በከፍተኛ ግቤት ሊገዛ ይችላል፣ `Error::BuildFailed` ይመልሳል፣ panic አይሆንም። የክፍል ግንባታ ሲገዛ፣ ክፍሉን በሁለት ያካፍላ ዳግም ይገነባል፤ አሁንም ሲገዛ ነገርኛ ክፍል ማጣሪያ አይገነባም፣ የማንበብ መንገዱ በቀጥታ ውሂብ ገጽ ይፈልጋል። ወደ Bloom አይመለስም።

የፊንግርፕሪንት ቅጣት ስንት በህንፀት ማረጋገጫ መገኘት አይችልም። የማንበብ ጎን በመጀመሪያ ውጫዊ crc32 ማረጋገጥ አለበት፣ ከዚያ `Ref::from_parts` ማስቻል፤ ማረጋገጥን ሲተቀስ ያለ ቁልፍ "አይኖት" ተብሎ ሊረበሽ ይችላል። የህንፀት ልዩነት `Error::InvalidLayout` ወይም `Error::LengthMismatch` ይመልሳል።

የተግባር አፈጻጸሙ [fearless_simd](https://crates.io/crates/fearless_simd)፣ [libm](https://crates.io/crates/libm)፣ [thiserror](https://crates.io/crates/thiserror) እና [ihash](https://crates.io/crates/ihash) ላይ የተመረኮዘ ሲሆን፣ ሁሉም `no_std` ውስጥ ሊጠቀሙ ይችላሉ። `std` ባህሪ ሲከፈት፣ `FastLocalBloom`፣ `FastBloom` እና `Ribbon` በ`fearless_simd` አማካይነት በራሳቸው የባለብዙ መድረክ ቬክተር ማፋጠንን ያስነሳሉ፤ ሳይከፈት ግን ወደ ስካላር አፈጻጸም ይመለሳሉ።
