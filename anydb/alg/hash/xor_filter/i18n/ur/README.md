# xor_filter

اسٹیٹک Binary Fuse فلٹر، جو LSM کے SST پیرٹیشن فلٹرنگ تہہ کے لیے استعمال ہوتا ہے۔

لکھتے وقت کی `u64` میں hash کر کے table بنائی جاتی ہے؛ پڑھتے وقت صرف "یقینی طور پر موجود نہیں" یا "موجود ہو سکتا ہے" کا جواب دیا جاتا ہے، کوئی false negative نہیں۔ 8-بٹ fingerprint، 10 لاکھ کیوں کے لیے تقریباً 9 bits/key دیتا ہے، false positive rate تقریباً 0.4% ہے، ہر query میں 3 بار memory access۔

`std` پر انحصار نہیں، صرف `alloc` استعمال ہوتا ہے۔ فلٹر self-describing نہیں ہے: descriptor، key کی تعداد، اور fingerprint array ساری content ہے؛ magic number، header، byte order اور checksum بیرونی SST page slot کے ذمے ہیں۔ پڑھنے والی side cache block میں موجود fingerprints کو براہِ راست borrow کر سکتی ہے، پورے فلٹر کو decode کرنے کی ضرورت نہیں۔

## کارکردگی

10 لاکھ کی، 1 لاکھ queries، Apple M2 Max، release build۔ رفتار کی table throughput میں ظاہر کی گئی ہے، اکائی per-second لاکھ operations ہیں، جتنی زیادہ اتنی بہتر؛ memory table اب بھی کم سے کم بہتر ہے۔ pre-hash راستہ اوپر والے تہہ کے ذریعے پہلے سے حساب کی گئی `u64` وصول کرتا ہے، ihash key راستہ original key سے hashing شروع کرتا ہے۔

<!-- BENCH:BEGIN -->

![کارکردگی کا موازنہ](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| اعدادی طریقہ | build M keys/s | hit M queries/s | miss M queries/s |
| --- | ---: | ---: | ---: |
| xor_filter (پری ہیش) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash کلید) | 27.12 | 474.63 | 474.41 |
| xor_filter (کیش ویو) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| اعدادی طریقہ | bits/key | false positive rate | memory |
| --- | ---: | ---: | ---: |
| xor_filter (پری ہیش) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### کراس پلیٹ فارم ویکٹر ایکسلیشن کا موازنہ

Apple M2 Max پر `cargo +nightly bench -p xor_filter --bench simd` کے ذریعے عملی بنچ مارک کیا گیا (262144 کلیدیں، 100,000 تلاش، تمام ویکٹر اور اسکیلر راستوں کے نتائج مکمل طور پر مطابقت رکھتے ہیں):

- `FastLocalBloom` میچ: اسکیلر 197.35 M query/s، ویکٹر 368.69 M query/s، بچ 405.07 M query/s
- `FastLocalBloom` نو میچ: اسکیلر 72.76 M query/s، ویکٹر 379.43 M query/s، بچ 429.46 M query/s
- `Ribbon` 7 بٹ میچ: اسکیلر 22.09 M query/s، ویکٹر 93.79 M query/s، بچ 110.89 M query/s
- `Ribbon` 7 بٹ نو میچ: اسکیلر 22.57 M query/s، ویکٹر 93.92 M query/s، بچ 112.53 M query/s
- `Ribbon` 8 بٹ میچ: اسکیلر 26.56 M query/s، ویکٹر 175.78 M query/s، بچ 247.82 M query/s
- `Ribbon` 8 بٹ نو میچ: اسکیلر 26.70 M query/s، ویکٹر 175.50 M query/s، بچ 253.93 M query/s
- `Bf8` بچ پروف: میچ 1046.87 M query/s، نو میچ 982.24 M query/s

"pre-hash" سے مراد یہ ہے کہ input پہلے سے `ihash::hash64` کی `u64` ہے، فلٹر صرف seed کے مطابق ایک بار bit rotation کرتا ہے، دوبارہ مکمل hash نہیں لگاتا۔ `xorf`، `xorfilter-rs` کے ساتھ موازنے کے لیے یہ سطر دیکھیں، تینوں میں صرف فلٹر کو measure کیا گیا ہے۔ "ihash key" میں ہر کی کی hashing cost شامل ہے، جو original key bytes سے فلٹر تک end-to-end وقت ظاہر کرتا ہے۔

query راستہ ہر کی کے لیے مقررہ طور پر 3 بار fingerprint read، 3 بار XOR، ایک comparison، کوئی branch نہیں۔ 4-way batch query 12 بار کی reads کو interleaved رکھتا ہے، چھوٹے partitions L1 میں ہونے پر sequential query سے تقریباً 10% تیز ہوتا ہے۔

build وقت fingerprint array zero-initialize ہوتی ہے، assign نہ کیے گئے slots 0 رہتے ہیں، ایک بار پوری array fill کرنے سے بچاؤ ہوتا ہے۔ build fail پر retry زیادہ سے زیادہ 1000 بار، ہر بار صرف count array، slot occupancy flag اور fingerprint array reset ہوتی ہے، دوبارہ allocate نہیں۔

partition build وقت، 4K کی تقریباً 11 bits/key، 32K کی تقریباً 9.75 bits/key، 64K کی تقریباً 9.5 bits/key، 1M کی تقریباً 9.0 bits/key؛ 4K سے 64K تک query throughput تقریباً یکساں رہتا ہے۔ contiguous رکھنے کے لیے 64K کی کا انتخاب کریں؛ 4 KiB slots میں رکھنے کے لیے 32K کی کا انتخاب کریں، 3 KiB probe window زیادہ سے زیادہ 2 slots پر پھیلتا ہے، 64K ہمیشہ 2 slots پر پھیلتا ہے۔

موازنے کا موضوع [xorf 0.13](https://crates.io/crates/xorf) اور [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs) ہے۔ `Xorfilter` 0.2.2 اور `xorfilter-rs` ایک ہی library name استعمال کرتے ہیں، `fusefilter` 0.1.0 موجودہ nightly پر compile نہیں ہوتا، دونوں کو automated benchmark میں شامل نہیں کیا گیا۔

`./bench.sh` Criterion چلاتا ہے، `target/criterion` پڑھتا ہے، SVG بناتا ہے اور اوپر والی table اور image کو replace کرتا ہے۔ upload fail ہونے پر `i18n/zh/bench.svg` local file برقرار رہتی ہے۔

## استعمال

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

ایک ہی کی لکھتے اور پڑھتے وقت ایک ہی hashing function استعمال کرنا ضروری ہے۔ key interface `ihash::hash64` پر fixed ہے۔ اگر اوپر والے تہہ نے پہلے ہی یہ hash حساب کیا ہے تو pre-hash interface استعمال کر کے reuse کریں، دوسری بار hashing سے بچیں۔

## interface

### build

- `Bf8::from_keys(&keys)`: original keys قبول کرتا ہے، اندر سے `ihash::hash64` hash، sort، dedup کرتا ہے۔
- `Bf8::try_from_hashes(&hash_li)`: کسی بھی ترتیب کے hashes قبول کرتا ہے، اندر سے sort dedup کرتا ہے، اوپر والے تہہ نے پہلے سے hash حساب کر لی ہو تو مناسب ہے۔
- `Bf8::from_sorted_hashes(&hashes)`: strict ascending order کی درخواست ہے، sort اور copy سے بچاؤ، SST build مرحلے میں پہلے سے sorted hashes کے لیے مناسب ہے۔
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: caller کے پاس موجود descriptors اور fingerprints سے owned فلٹر دوبارہ بنتا ہے۔ caller کو پہلے بیرونی crc32 اور length verify کرنا ہوتا ہے۔
- `Scratch::with_capacity(key_n)` reusable scratch space reserve کرتا ہے۔ `from_keys_with`، `try_from_hashes_with`، `from_sorted_hashes_with` ایک ہی scratch کو reuse کرتے ہیں، تاکہ ہر partition پر peeling array دوبارہ allocate نہ ہو۔ scratch serialize نہیں ہوتی، خالص build array تقریباً 26 B/key، hash buffer سمیت تقریباً 34 B/key۔
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (یا `with_key_count_and_bits`): اسٹریمنگ سنگل پاس تعمیر کے لیے 64 بائٹ الائنڈ بلاکس پر مبنی بلوم فِلٹر بلڈر؛ `push_hash` کال کرنے سے براہِ راست بِٹس سیٹ کیے جاتے ہیں اور مکمل ہیش ایری کیش نہیں کی جاتی، `finish()` خالی ان پٹ پر `None` واپس کرتا ہے، اور `byte_len_for_keys` سے مختص کیے جانے والے بائٹس کی تعداد سے پہلے اندازہ لگایا جا سکتا ہے۔

### query

- `contains(hash)`: پہلے سے hash کی گئی `u64` کو query کرتا ہے، دوبارہ hash نہیں لگاتا۔
- `contains_key(key)`: original key کو query کرتا ہے، اندر سے `ihash::hash64` hash لگاتا ہے۔
- `contains_keys(keys, out)`: original keys کی batch query، ہر کی صرف ایک بار hash، 4-way interleaving۔
- `contains_batch(hashes, out)`: pre-hashed values کی batch query، result `out` میں لکھا جاتا ہے۔
- `contains_batch_vec(hashes)`: pre-hashed values کی batch query، نئی `Vec<bool>` return ہوتی ہے۔

batch interfaces صرف `keys` اور `out` کا common prefix process کرتے ہیں، بقیہ entries اپنی اصل ویلیو برقرار رکھتی ہیں۔

### borrow اور reconstruct

- `as_ref()`: zero-copy borrow فلٹر۔
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: cache block میں موجود descriptor اور fingerprint slices سے view دوبارہ بنتا ہے، صرف layout اور length verify ہوتی ہے۔
- `Filter::from_parts` `Vec` وصول کرتا ہے، `Ref::from_parts` slice وصول کرتا ہے؛ پہلا fingerprints کو own کرتا ہے، دوسرا borrow کرتا ہے۔
- `desc()` `Desc` return کرتا ہے، `fingerprint_li()` original fingerprint array return کرتا ہے۔

`Bf8`، `Bf16`، `Bf32`، `Bf64` چاروں fingerprint width کے aliases ہیں۔ default میں `Bf8` استعمال ہو؛ کم false positive rate کی ضرورت پر `Bf16` استعمال کریں، تقریباً 18 bits/key، false positive rate تقریباً 0.0015%۔

### slot-based probing

SST کی fingerprint array discontinuous 4 KiB raw slots میں محفوظ کی جا سکتی ہے۔ ایسے میں `Ref` بنایا نہیں جاتا، براہِ راست `Desc` سے probing:

- `Desc::probe::<T>(hash)` `Probe { fingerprint, index_li }` return کرتا ہے، تین indexes تین consecutive segments میں گرتے ہیں، window `3 * seg_len`۔
- storage تہہ `index * size_of::<T>()` سے byte offset حساب کرتی ہے، پھر `slot_bytes` سے تقسیم کر کے slot number اور in-slot offset حاصل کرتی ہے، صرف window کو cover کرنے والے slots لوڈ کرتی ہے (32K عموماً 1 سے 2، 64K زیادہ سے زیادہ 3)، slot crc verify کرنے کے بعد تین fingerprints پڑھتی ہے اور XOR کرتی ہے۔
- `Desc::fingerprint_len()` کل fingerprints کی تعداد return کرتا ہے، slot coverage range verify کرنے کے لیے استعمال ہوتا ہے۔

Bf8 کی بنیاد پر، 32K کی partition کا `seg_len` 1024 ہے، window 3 KiB، زیادہ سے زیادہ 2 4-KiB slots پر پھیلتا ہے؛ 64K کی partition کا window 6 KiB، ہمیشہ 2 slots پر پھیلتا ہے (Bf16 window 12 KiB، 3 slots پر پھیلتا ہے)۔

### meta information

- `len()`: insert کیے گئے hashes کی تعداد۔
- `is_empty()`: کیا فلٹر خالی ہے۔
- `bits_per_key()`: ہر کی پر fingerprint bits۔
- `bytes()`: fingerprint array کی bytes، بیرونی header اور checksum کے بغیر۔

## exposed format

فلٹر header نہیں لکھتا، magic number نہیں لکھتا۔ بیرونی SST page slot kind، partition number، length اور crc32 کا ذمہ دار ہے، اس لیے ایک ہی fingerprints کو SST page، cache یا mmap میں رکھا جا سکتا ہے، دوبارہ decode کرنے کی ضرورت نہیں۔

- `Desc`: `seed`، `seg_len`، `seg_count_len`
- `n`: insert کیے گئے hashes کی تعداد
- fingerprint array: `seg_count_len + 2 * seg_len` elements، width 8، 16، 32 یا 64 bits
- byte order اور integrity: بیرونی تہہ کا فیصلہ، لکھتے اور پڑھتے وقت دونوں یکساں ہونے چاہئیں

fingerprint array کی length descriptor سے واحد طور پر مقرر ہوتی ہے۔ `seg_len` 4 سے کم نہ ہونے والا 2 کا power ہے، زیادہ سے زیادہ 1048576؛ `seg_count_len` `seg_len` کا integer multiple ہے۔

خالی فلٹر میں `n` 0 ہوتا ہے، fingerprint array خالی ہوتی ہے، پھر بھی query ہو سکتا ہے۔

## build fail اور corruption

Binary Fuse build extreme inputs پر fail ہو سکتا ہے، `Error::BuildFailed` return ہوتا ہے، panic نہیں ہوتا۔ partition build fail پر، partition کو آدھا کر کے دوبارہ بنائیں؛ پھر بھی fail ہو تو اس partition پر فلٹر بنایا نہیں جاتا، read راستہ براہِ راست data page میں تلاش کرتا ہے۔ Bloom پر fallback نہیں۔

fingerprint content corruption layout verification سے نہیں معلوم ہو سکتا۔ پڑھنے والی تہہ کو پہلے بیرونی crc32 verify کرنا ہوگا، پھر `Ref::from_parts` call کرنا ہوگا؛ verification skip کرنے سے موجودہ کی کو absent قرار دے دیا جا سکتا ہے۔ layout mismatch پر `Error::InvalidLayout` یا `Error::LengthMismatch` return ہوتا ہے۔

نفاذ [fearless_simd](https://crates.io/crates/fearless_simd)، [libm](https://crates.io/crates/libm)، [thiserror](https://crates.io/crates/thiserror) اور [ihash](https://crates.io/crates/ihash) پر منحصر ہے؛ یہ سب `no_std` میں استعمال ہو سکتے ہیں۔ `std` فیچر فعال ہونے پر، `FastLocalBloom`، `FastBloom` اور `Ribbon`، `fearless_simd` کے ذریعے خودکار طور پر کراس پلیٹ فارم ویکٹر ایکسلیشن فعال کر دیتے ہیں؛ غیر فعال ہونے پر وہ اسکیلر نفاذ پر واپس آ جاتے ہیں۔
