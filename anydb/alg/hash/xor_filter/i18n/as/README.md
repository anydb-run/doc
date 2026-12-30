# xor_filter

LSM ৰ SST পাৰ্টিশ্যন ফিল্টাৰ স্তৰৰ বাবে ব্যৱহৃত স্থিৰ Binary Fuse ফিল্টাৰ।

লিখাৰ সময়ত কীসমূহ `u64` লৈ হেশ কৰি টেবুল নিৰ্মাণ কৰা হয়; পঢ়াৰ সময়ত কেৱল “নিশ্চিতভাৱে নাই” বা “হ’ব পাৰে” বুলি উত্তৰ দিয়ে, কোনো false negative নাথাকে। 8-বিট ফিংগাৰপ্ৰিণ্টে 1 মিলিয়ন কীৰ ক্ষেত্ৰত প্ৰায় 9 bits/key, false positive ৰ হাৰ প্ৰায় 0.4%, প্ৰতিটো query ত 3 টা memory access।

`std` ৰ ওপৰত নিৰ্ভৰ নকৰে, কেৱল `alloc` ব্যৱহাৰ কৰে। ফিল্টাৰটো স্ব-বিৱৰণী নহয়: ডেস্ক্ৰিপ্টৰ, কীৰ সংখ্যা, ফিংগাৰপ্ৰিণ্ট এৰে — এইবোৰেই সম্পূৰ্ণ সমল; মেজিক নম্বৰ, হেডাৰ, byte order আৰু checksum ৰ দায়িত্ব বাহিৰৰ SST পেজ স্লটৰ। পঢ়া ফালে cache block ৰ পৰা ফিংগাৰপ্ৰিণ্ট পোনপটীয়াকৈ borrow কৰিব পাৰে, গোটেই ফিল্টাৰটো decode কৰাৰ প্ৰয়োজন নাই।

## পাৰফৰমেন্স

10 লাখ কী, 1 লাখ query, Apple M2 Max, release বিল্ড। গতি টেবুলত throughput দেখুওৱা হৈছে, একক প্ৰতি ছেকেণ্ডত মিলিয়ন অপাৰেশ্যন, বেছি হ’লে ভাল; মেম’ৰি টেবুলত কিন্তু কম হ’লে ভাল। pre-hash পথে ওপৰৰ স্তৰে ইতিমধ্যে গণনা কৰা `u64` গ্ৰহণ কৰে, ihash key পথে মূল কীৰ পৰাই hash আৰম্ভ কৰে।

<!-- BENCH:BEGIN -->

![পাৰফৰমেন্স তুলনা](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| ইমপ্লিমেণ্টেশ্যন | নিৰ্মাণ M keys/s | হিট M query/s | মিছ M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（প্ৰি-হেছড） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（কেছড ভিউ） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| ইমপ্লিমেণ্টেশ্যন | bits/key | false positive ৰ হাৰ | মেম’ৰি |
| --- | ---: | ---: | ---: |
| xor_filter（প্ৰি-হেছড） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### ক্ৰছ-প্লেটফৰ্ম ভেক্টৰ ত্বৰণৰ তুলনা

`cargo +nightly bench -p xor_filter --bench simd` ব্যৱহাৰ কৰি Apple M2 Max-ত প্ৰত্যক্ষভাৱে পৰীক্ষা কৰা হৈছে (262144টা কী, 100,000টা কুৱেৰী, সকলো ভেক্টৰ আৰু স্কেলাৰ পাথৰ ফলাফল সম্পূৰ্ণ একে):

- `FastLocalBloom` মিছ: স্কেলাৰ 197.35 M query/s, ভেক্টৰ 368.69 M query/s, বেচ 405.07 M query/s
- `FastLocalBloom` নন-মিছ: স্কেলাৰ 72.76 M query/s, ভেক্টৰ 379.43 M query/s, বেচ 429.46 M query/s
- `Ribbon` 7-বিট মিছ: স্কেলাৰ 22.09 M query/s, ভেক্টৰ 93.79 M query/s, বেচ 110.89 M query/s
- `Ribbon` 7-বিট নন-মিছ: স্কেলাৰ 22.57 M query/s, ভেক্টৰ 93.92 M query/s, বেচ 112.53 M query/s
- `Ribbon` 8-বিট মিছ: স্কেলাৰ 26.56 M query/s, ভেক্টৰ 175.78 M query/s, বেচ 247.82 M query/s
- `Ribbon` 8-বিট নন-মিছ: স্কেলাৰ 26.70 M query/s, ভেক্টৰ 175.50 M query/s, বেচ 253.93 M query/s
- `Bf8` বেচ প্ৰ'বিং: মিছ 1046.87 M query/s, নন-মিছ 982.24 M query/s

“প্ৰি-হেশ”য়ে বুজায় ইনপুট ইতিমধ্যে `ihash::hash64` ৰ `u64`; ফিল্টাৰে কেৱল seed অনুসৰি এটা বিট ৰটেশন কৰে, সম্পূৰ্ণ hash আকৌ গণনা নকৰে। `xorf`, `xorfilter-rs` ৰ সৈতে তুলনা কৰোঁতে এই শাৰীটো চাব, তিনিওটাই কেৱল ফিল্টাৰটো নিজেই জোখে। “ihash key” এ প্ৰতিটো কীৰ hash খৰচ সামৰে, মূল কী বাইটৰ পৰা ফিল্টাৰত সোমোৱালৈকে end-to-end সময়ৰ সূচক।

query পথত প্ৰতিটো কীৰ বাবে নিৰ্দিষ্টভাৱে 3 টা ফিংগাৰপ্ৰিণ্ট পঢ়া, 3 টা XOR, এটা তুলনা — কোনো branch নাই। 4-পথীয় batch query এ 12 টা পঢ়া interleave কৰে; সৰু পাৰ্টিশ্যন L1 ত থাকিলে এটা এটাকৈ কৰা query তকৈ প্ৰায় 10% দ্ৰুত হয়।

নিৰ্মাণৰ সময়ত ফিংগাৰপ্ৰিণ্ট এৰে zero-initialize কৰা হয়, assign নোহোৱা slot বোৰ 0 হৈয়ে থাকে, ফলত সম্পূৰ্ণ এৰে এবাৰ fill কৰাৰ প্ৰয়োজন সৰে। নিৰ্মাণ বিফল হ’লে সৰ্বাধিক 1000 বাৰ পুনৰ চেষ্টা কৰে; প্ৰতিবাৰে কেৱল count array, slot occupancy flag আৰু fingerprint array reset কৰে, পুনৰ allocate নকৰে।

পাৰ্টিশ্যন নিৰ্মাণৰ সময়ত, 4K কীত প্ৰায় 11 bits/key, 32K কীত প্ৰায় 9.75 bits/key, 64K কীত প্ৰায় 9.5 bits/key, 1M কীত প্ৰায় 9.0 bits/key; 4K ৰ পৰা 64K লৈ query throughput প্ৰায় অপৰিৱৰ্তিত থাকে। একেৰাহে সংৰক্ষণত 64K কী ল’ব পাৰি; 4 KiB slot হিচাপে ৰখিলে 32K কী ল’ব, 3 KiB probe window এ সৰ্বাধিক 2 টা slot জুৰি থাকে, 64K এ সদায় 2 টা slot জুৰি থাকে।

তুলনা কৰা হৈছে [xorf 0.13](https://crates.io/crates/xorf) আৰু [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs) ৰ সৈতে। `Xorfilter` 0.2.2 আৰু `xorfilter-rs` একে library নাম ব্যৱহাৰ কৰে, `fusefilter` 0.1.0 বৰ্তমান nightly ত compile নহয়, সেই দুটাক স্বয়ংক্ৰিয় benchmark ত অন্তৰ্ভুক্ত কৰা নাই।

`./bench.sh` এ Criterion চলাব, `target/criterion` পঢ়িব, SVG সৃষ্টি কৰিব আৰু ওপৰৰ টেবুল আৰু ছবি সলনি কৰিব। আপলোড বিফল হ’লে `i18n/zh/bench.svg` স্থানীয় ফাইলটো ৰখি থ’ব।

## ব্যৱহাৰ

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

লিখা আৰু query কৰাৰ সময়ত একে কীৰ বাবে একে hash ফাংচন ব্যৱহাৰ কৰিব লাগিব। কী ইণ্টাৰফেচে স্থিৰভাৱে `ihash::hash64` ব্যৱহাৰ কৰে। যদি ওপৰৰ স্তৰে ইতিমধ্যে এই hash গণনা কৰিছে, তেন্তে প্ৰি-হেশ ইণ্টাৰফেচেৰে পুনৰ ব্যৱহাৰ কৰক, দ্বিতীয়বাৰ hash কৰাৰ পৰা বচাই থাকক।

## ইণ্টাৰফেচ

### নিৰ্মাণ

- `Bf8::from_keys(&keys)`: মূল কী গ্ৰহণ কৰে, ভিতৰত `ihash::hash64` ৰে hash কৰি, sort কৰি, duplicate আঁতৰায়।
- `Bf8::try_from_hashes(&hash_li)`: যিকোনো ক্ৰমৰ hash গ্ৰহণ কৰে, ভিতৰত sort কৰি duplicate আঁতৰায়, ওপৰৰ স্তৰে ইতিমধ্যে hash গণনা কৰা পৰিস্থিতিৰ বাবে উপযুক্ত।
- `Bf8::from_sorted_hashes(&hashes)`: কঠোৰভাৱে আৰোহণশীল (strictly increasing) হ’ব লাগে, sort আৰু copy বাদ দিয়ে, SST নিৰ্মাণ পৰ্যায়ত ইতিমধ্যে order কৰা hash ৰ বাবে উপযুক্ত।
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: কল কৰোঁতাৰ ওচৰত থকা descriptor আৰু fingerprint ৰ পৰা owned ফিল্টাৰ পুনৰ্নিৰ্মাণ কৰে। কল কৰোঁতাই প্ৰথমে বাহিৰৰ crc32 আৰু length valid কৰিব লাগিব।
- `Scratch::with_capacity(key_n)` এ পুনৰ ব্যৱহাৰযোগ্য scratch সংৰক্ষণ কৰে। `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` এ একে scratch পুনৰ ব্যৱহাৰ কৰে, প্ৰতিটো পাৰ্টিশ্যনত peeling array পুনৰ পুনৰ allocate কৰাৰ পৰা বঁচে। Scratch serialize নহয়; কেৱল নিৰ্মাণৰ এৰেসমূহ প্ৰায় 26 B/key, hash buffer ধৰিলে প্ৰায় 34 B/key।
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (বা `with_key_count_and_bits`): ষ্ট্ৰীমিং এক-পাছ নিৰ্মাণৰ বাবে ডিজাইন কৰা 64-বাইট এলাইন ব্লক-ভিত্তিক ব্লুম ফিল্টাৰ বিল্ডাৰ; `push_hash` কল কৰি প্ৰত্যক্ষেই বিট সেট কৰে আৰু সম্পূৰ্ণ হেছ এৰে কেছ নকৰে, খালী ইনপুট থাকিলে `finish()`-এ `None` ঘূৰাই দিয়ে, আৰু `byte_len_for_keys` ব্যৱহাৰ কৰি আগতীয়াকৈ বণ্টন কৰিবলগীয়া বাইটৰ সংখ্যা অনুমান কৰিব পাৰি।

### কোৱেৰী

- `contains(hash)`: ইতিমধ্যে hash কৰা `u64` ৰ বাবে query কৰে, পুনৰ hash নকৰে।
- `contains_key(key)`: মূল কী query কৰে, ভিতৰত `ihash::hash64` ৰে hash কৰে।
- `contains_keys(keys, out)`: মূল কীসমূহ batch query কৰে, প্ৰতিটো কী মাত্ৰ এবাৰ hash কৰে, 4-পথীয় interleave।
- `contains_batch(hashes, out)`: pre-hash কৰা মানসমূহ batch query কৰে, ফলাফল `out` ত লিখে।
- `contains_batch_vec(hashes)`: pre-hash কৰা মানসমূহ batch query কৰে, নতুনকৈ allocate কৰা `Vec<bool>` ঘূৰাই দিয়ে।

batch ইণ্টাৰফেচে কেৱল `keys` আৰু `out` ৰ common prefix প্ৰক্ৰিয়া কৰে, অতিৰিক্ত entry বোৰৰ মূল মান অক্ষুণ্ণ থাকে।

### borrow আৰু পুনৰ্নিৰ্মাণ

- `as_ref()`: zero-copy ভাৱে ফিল্টাৰটো borrow কৰে।
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: cache block ৰ descriptor আৰু fingerprint slice ৰ পৰা view পুনৰ্নিৰ্মাণ কৰে, কেৱল layout আৰু length valid কৰে।
- `Filter::from_parts` এ `Vec` গ্ৰহণ কৰে, `Ref::from_parts` এ slice গ্ৰহণ কৰে; প্ৰথমটাই fingerprint ৰ ownership লয়, দ্বিতীয়টাই borrow কৰে।
- `desc()` এ `Desc` ঘূৰাই দিয়ে, `fingerprint_li()` এ মূল fingerprint array ঘূৰাই দিয়ে।

`Bf8`, `Bf16`, `Bf32`, `Bf64` — এইবোৰ চাৰিটা fingerprint width ৰ alias। ডিফল্টভাৱে `Bf8` ব্যৱহাৰ কৰা হয়; আৰু কম false positive হাৰ বিচাৰিলে `Bf16` ব্যৱহাৰ কৰক, প্ৰায় 18 bits/key, false positive ৰ হাৰ প্ৰায় 0.0015%।

### slot-ভিত্তিক প্ৰবিং

SST ৰ fingerprint array অ-সংলগ্ন 4 KiB raw slot বোৰত থাকিব পাৰে। এনে অৱস্থাত `Ref` নসাজি, পোনপটীয়াকৈ `Desc` ৰে probe কৰা হয়:

- `Desc::probe::<T>(hash)` এ `Probe { fingerprint, index_li }` ঘূৰাই দিয়ে, তিনিটা index তিনিটা একেৰাহে segment ত পৰে, window `3 * seg_len`।
- storage layer ত `index * size_of::<T>()` ৰে byte offset গণনা কৰি, `slot_bytes` ৰে হৰণ কৰি slot number আৰু in-slot offset পায়, window ঢাকি থকা slot বোৰহে load কৰে (32K ত সাধাৰণতে 1 ৰ পৰা 2 টা, 64K ত সৰ্বাধিক 3 টা), slot crc valid কৰাৰ পিছত তিনিটা fingerprint পঢ়ি XOR কৰে।
- `Desc::fingerprint_len()` এ মুঠ fingerprint সংখ্যা ঘূৰাই দিয়ে, slot cover range valid কৰিবলৈ ব্যৱহাৰ হয়।

Bf8 অনুসৰি, 32K কীৰ পাৰ্টিশ্যনৰ `seg_len` 1024, window 3 KiB, সৰ্বাধিক 2 টা 4 KiB slot জুৰি থাকে; 64K কীৰ পাৰ্টিশ্যনৰ window 6 KiB, সদায় 2 টা slot জুৰি থাকে (Bf16 ৰ window 12 KiB, 3 টা slot জুৰি থাকে)।

### মেটাডেটা

- `len()`: insert কৰা hash ৰ সংখ্যা।
- `is_empty()`: ফিল্টাৰটো খালী হয় নে নহয়।
- `bits_per_key()`: প্ৰতিটো কীত লগা fingerprint bit ৰ সংখ্যা।
- `bytes()`: fingerprint array ৰ byte সংখ্যা, বাহিৰৰ header আৰু checksum নধৰাকৈ।

## উন্মোচিত ফৰ্মেট

ফিল্টাৰে header নিলিখে, magic number ও নিলিখে। বাহিৰৰ SST পেজ স্লটে kind, partition number, length আৰু crc32 ৰ দায়িত্ব লয়, সেয়ে একেই fingerprint SST পেজ, cache বা mmap ত ৰাখিব পাৰি, পুনৰ decode কৰাৰ প্ৰয়োজন নাই।

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: insert কৰা hash ৰ সংখ্যা
- fingerprint array: `seg_count_len + 2 * seg_len` টা element, width 8, 16, 32 বা 64 bit
- byte order আৰু integrity: বাহিৰৰ স্তৰে নিৰ্ধাৰণ কৰে, লিখা আৰু পঢ়াৰ সময়ত একে হ’ব লাগিব

fingerprint array ৰ length descriptor এ এককভাৱে নিৰ্ধাৰণ কৰে। `seg_len` 4 বা 4 তকৈ ডাঙৰ 2 ৰ ঘাত, সৰ্বাধিক 1048576; `seg_count_len` `seg_len` ৰ integer multiple।

খালী ফিল্টাৰত `n` 0 হয়, fingerprint array খালী থাকে, তথাপিও query কৰিব পাৰি।

## নিৰ্মাণ বিফল আৰু ক্ষতিগ্ৰস্ততা

Binary Fuse নিৰ্মাণ অতি চৰম input ত বিফল হ’ব পাৰে, `Error::BuildFailed` ঘূৰাই দিয়ে, panic নকৰে। পাৰ্টিশ্যন নিৰ্মাণ বিফল হ’লে পাৰ্টিশ্যনটো আধাত ভাঙি পুনৰ নিৰ্মাণ কৰা হয়; তথাপিও বিফল হ’লে সেই পাৰ্টিশ্যনত ফিল্টাৰ নোসজা হয়, পঢ়া পথে সোজা data page চায়। Bloom লৈ fallback নকৰে।

fingerprint ৰ বিষয়বস্তু ক্ষতিগ্ৰস্ত হ’লে কেৱল layout validation ৰে ধৰা নপৰে। পঢ়া ফালে প্ৰথমে বাহিৰৰ crc32 valid কৰিব লাগিব, তাৰ পিছত `Ref::from_parts` মাতিব। validation এৰাই গ’লে থকা কী এটাও নাই বুলি ভুলকৈ ধৰা পৰিব পাৰে। Layout অসঙ্গত হ’লে `Error::InvalidLayout` বা `Error::LengthMismatch` ঘূৰাই দিয়ে।

ইম্প্লিমেণ্টেচনে [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) আৰু [ihash](https://crates.io/crates/ihash)-ৰ ওপৰত নিৰ্ভৰ কৰে; সকলোবোৰেই `no_std`-ত ব্যৱহাৰ কৰিব পাৰি। `std` ফিচাৰ সক্ৰিয় কৰিলে `FastLocalBloom`, `FastBloom` আৰু `Ribbon`-এ `fearless_simd`-ৰ জৰিয়তে স্বয়ংক্ৰিয়ভাৱে ক্ৰছ-প্লেটফৰ্ম ভেক্টৰ ত্বৰণ সক্ৰিয় কৰে; সক্ৰিয় নকৰিলে স্কেলাৰ ইম্প্লিমেণ্টেচনলৈ ৰিডাউন কৰে।
