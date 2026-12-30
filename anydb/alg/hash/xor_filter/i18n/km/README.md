# xor_filter

ក្តីវស្រា Binary Fuse ដែលស្ថិតស្តិត ប្រើសម្រាប់ស្រទាប់រារកក្នុង SST ផ្នែក LSM។

នៅពេលសរសេរ ត្រូវបម្លែងគន្លឹះជា `u64` ដើម្បីបង្កើតតារាង; នៅពេលអាន ត្រូវឆ្លើយតែថា “ប្រាកដជាមិនមាន” ឬ “អាចមាន” ប៉ុណ្ណោះ ដោយគ្មានករណីអវិជ្ជមានក្លែង។ នៅពេលមានគន្លឹះ ១ លាន មេរៀង ៨ ប៊ីតមានប្រហែល ៩ bits/key ដែលមានអត្រាផ្តល់លទ្ធផលវិជ្ជមានក្លែងប្រហែល ០.៤% ហើយការស្វែងរកម្តងៗត្រូវការការចូលប្រើអង្គចងចាំ ៣ ដង។

មិនពឹងផ្អែកលើ `std` ទេ ប្រើតែ `alloc` ប៉ុណ្ណោះ។ តម្រង់មិនមានលក្ខណៈពិពណ៌នាខ្លួនឯង៖ ឯកសារពិពណ៌នា ចំនួនគន្លឹះ និងអារេ fingerprint គឺជាខ្លឹមសារទាំងមូល ចំណែក magic number ក្បាល លំដាប់បៃត និង checksum ត្រូវបានគ្របដណ្ដប់ដោយស្លុតទំព័រ SST នៅខាងក្រៅ។ ភាគីអានអាចយืม fingerprint ដោយផ្ទាល់ពីប្លុកកាស ដោយមិនចាំបាច់បកស្រាយតម្រង់ទាំងមូលឡើយ។

## រ៉ឿន

100 ម៉ឺនគន្លឹះ, 100,000 ដងនៃការស្វែងរក, Apple M2 Max, ការកសាង release។ តារាងល្បឿនបង្ហាញតាមទិន្នផល ដោយមានឯកតាជាប្រតិបត្តិការលានដងក្នុងមួយវិនាទី ហើយ càng ខ្ពស់ càng ល្អ; តារាងអង្គចងចាំនៅតែ càng ទាប càng ល្អ។ ផ្លូវ pre-hash ទទួល `u64` ដែលត្រូវបានគណនាស្រាប់ពីស្រទាប់ខាងលើ ខណៈផ្លូវ ihash key ចាប់ផ្តើមធ្វើ hashing ពីគន្លឹះដើម។

<!-- BENCH:BEGIN -->

![ប្រៀបធៀបរ៉ឿន](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| ការអនុវត្ត | សាង M keys/s | ប្រឡាស់ M query/s | មិនប្រឡាស់ M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（ហាសជាមុន） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（ទិដ្ឋភាពឃ្លាំង） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| ការអនុវត្ត | bits/key | អត្រាខុស | Memory |
| --- | ---: | ---: | ---: |
| xor_filter（ហាសជាមុន） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### ការប្រៀបធៀបការពន្លឿនវ៉ិចទ័រឆ្លងវេទិកា

ប្រើ `cargo +nightly bench -p xor_filter --bench simd` ដើម្បីធ្វើតេស្តជាក់ស្តែងលើ Apple M2 Max (គន្លឹះ 262144 និងការស្វែងរក 100,000 ដង ដោយលទ្ធផលនៃផ្លូវវ៉ិចទ័រ និងផ្លូវស្កាលែរទាំងអស់ស្របគ្នាទាំងស្រុង)៖

- `FastLocalBloom` ត្រូវគ្នា៖ ស្កាលែរ 197.35 M query/s, វ៉ិចទ័រ 368.69 M query/s, ប្រមាណវិធីប្រមូលផ្តុំ 405.07 M query/s
- `FastLocalBloom` មិនត្រូវគ្នា៖ ស្កាលែរ 72.76 M query/s, វ៉ិចទ័រ 379.43 M query/s, ប្រមាណវិធីប្រមូលផ្តុំ 429.46 M query/s
- `Ribbon` 7 ប៊ីតត្រូវគ្នា៖ ស្កាលែរ 22.09 M query/s, វ៉ិចទ័រ 93.79 M query/s, ប្រមាណវិធីប្រមូលផ្តុំ 110.89 M query/s
- `Ribbon` 7 ប៊ីតមិនត្រូវគ្នា៖ ស្កាលែរ 22.57 M query/s, វ៉ិចទ័រ 93.92 M query/s, ប្រមាណវិធីប្រមូលផ្តុំ 112.53 M query/s
- `Ribbon` 8 ប៊ីតត្រូវគ្នា៖ ស្កាលែរ 26.56 M query/s, វ៉ិចទ័រ 175.78 M query/s, ប្រមាណវិធីប្រមូលផ្តុំ 247.82 M query/s
- `Ribbon` 8 ប៊ីតមិនត្រូវគ្នា៖ ស្កាលែរ 26.70 M query/s, វ៉ិចទ័រ 175.50 M query/s, ប្រមាណវិធីប្រមូលផ្តុំ 253.93 M query/s
- `Bf8` ការស្វែងរកប្រមូលផ្តុំ៖ ត្រូវគ្នា 1046.87 M query/s, មិនត្រូវគ្នា 982.24 M query/s

“ការធ្វើហាសជាមុខ”មានន័យថា ទិន្នន័យបញ្ចូលបានក្លាយជា `u64` របស់ `ihash::hash64` រួចហើយ ដូច្នេះត្រចៀកកាត់ធ្វើតែការបង្វិលប៊ីតម្តងតាម `seed` ប៉ុណ្ណោះ ដោយមិនចាំបាច់គណនាហាសពេញលេញទៀត។ នៅពេលប្រៀបធៀបជាមួយ `xorf` និង `xorfilter-rs` សូមមើលបន្ទាត់នេះ ព្រោះទាំងបីសាកល្បងតែត្រចៀកកាត់ផ្ទាល់ប៉ុណ្ណោះ។ “`ihash key`”រួមបញ្ចូលថ្លៃដើមហាសរបស់គន្លឹះនីមួយៗ ដែលតំណាងឱ្យរយៈពេលពេញលេញចាប់ពីបៃត្តគន្លឹះដើមរហូតដល់ចូលទៅក្នុងត្រចៀកកាត់។

ផ្លូវស្វែង key មួយៗមានតែ 3 ដង fingerprint read, 3 ដង XOR, 1 ដង compare, មិនមាន branch។ 4-way batch query ដាក់ 12 ដង read ជំនួសគ្នា, បើ partition តូចនៅ L1 លឿនជាង query មួយៗប្រហែល 10%។

ពេលសាង fingerprint array zero-initialize, slot មិនបានចែកចាយនៅ 0, លើកចេញពេល fill រាល់ array មួយដង។ បើសាងរាង ឯង retry តាម 1000 ដង, ម្តងៗ reset តែ count array, slot occupancy flag និង fingerprint array, មិន allocate ម្តងទៀត។

ពេលសាង partition, 4K key ប្រហែល 11 bits/key, 32K key ប្រហែល 9.75 bits/key, 64K key ប្រហែល 9.5 bits/key, 1M key ប្រហែល 9.0 bits/key; query throughput ពី 4K ដល់ 64K ស្ទើរមិនផ្លាស់ប្តូរ។ ដាក់ជាប់គ្នាអាចយក 64K key; ដាក់តាម slot 4 KiB យក 32K key, 3 KiB probe window បំផុតឆ្លង 2 slot, 64K ជានិច្ចឆ្លង 2 slot។

អត្ថបទប្រៀបធៀបគឺ [xorf 0.13](https://crates.io/crates/xorf) និង [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs)។ `Xorfilter` 0.2.2 និង `xorfilter-rs` ប្រើឈ្មោះ library ដូចគ្នា, `fusefilter` 0.1.0 មិនអាច compile នៅ nightly បច្ចុប្បន្ន, ទាំងពីរមិនរួមនៅ benchmark អនាម័យ។

`./bench.sh` នឹង run Criterion, អាន `target/criterion`, បង្កើត SVG និងជំនួសតារាង និងរូបខាងលើ។ បើ upload រាង រក្សាទុក `i18n/zh/bench.svg` ឯកសារ local។

## ការប្រើប្រាស់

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

សោតែមួយត្រូវតែប្រើអាល់ហ្គរីទម់ហាស់តែមួយនៅពេលសរសេរ និងស្វែងរក។ ចំណុចប្រទាក់សោប្រើ `ihash::hash64` ជាថេរ។ ប្រសិនបើស្រទាប់ខាងលើបានគណនាហាស់នេះរួចហើយ ត្រូវប្រើចំណុចប្រទាក់ហាស់ជាមុនដើម្បីយកមកប្រើឡើងវិញ ដើម្បីជៀសវាងការហាស់លើកទីពីរ។

## Interface

### ការសាង

- `Bf8::from_keys(&keys)`៖ ទទួលគន្លឹះដើម ហើយនៅខាងក្នុងប្រើ `ihash::hash64` ដើម្បីធ្វើហាស រៀបចំលំដាប់ និងលុបការធ្វើម្តងៗចេញ។
- `Bf8::try_from_hashes(&hash_li)`: ទទួល hash គ្មានលំដាប់កំណត់, ក្នុងតម្រៀប និងដក duplicate, សាកសមសម្រាប់កម្រិតខាងលើគណនា hash រួចហើយ។
- `Bf8::from_sorted_hashes(&hashes)`: តម្រូវឱ្យ strictly increasing, លើកចេញការតម្រៀប និង copy, សាកសមសម្រាប់ hash ដែលរួចមានលំដាប់នៅកាលសាង SST។
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`៖ ស្តារឡើងវិញនូវហ្វីលធ័រ owned ពី descriptor និង fingerprint ដែលម្ចាស់ការហៅប្រើកាន់។ ម្ចាស់ការហៅប្រើត្រូវផ្ទៀងផ្ទាត់ crc32 នៅស្រទាប់ខាងក្រៅ និងប្រវែងជាមុនសិន។
- `Scratch::with_capacity(key_n)` រក្សាទុក scratch ដែលអាចប្រើម្តងទៀត។ `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` ប្រើ scratch ដដែល, ជៀសវាង allocate peeling array ឡើងវិញសម្រាប់ partition នីមួយៗ។ មិន serialize scratch; build array ទាន់តែប្រហែល 26 B/key, រួម hash buffer ប្រហែល 34 B/key។
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (ឬ `with_key_count_and_bits`)៖ ជាឧបករណ៍បង្កើត Bloom filter បែបប្លុកដែលរៀបចំឱ្យស្របនឹង 64 បៃ សម្រាប់ការកសាងតាមលំហូរក្នុងមួយវគ្គ; ការហៅ `push_hash` ដាក់ប៊ីតដោយផ្ទាល់ ហើយមិនរក្សាទុកអារេហាសទាំងមូលក្នុងអង្គចងចាំទេ រីឯ `finish()` ប្រគល់ `None` នៅពេលគ្មានទិន្នន័យចូល។ អាចប្រើ `byte_len_for_keys` ដើម្បីប៉ាន់ស្មានចំនួនបៃដែលត្រូវកក់ទុកជាមុន។

### ការស្វែង

- `contains(hash)`៖ ស្វែងរក `u64` ដែលបានហាសរួចហើយ មិនធ្វើហាសម្រាប់លើកក្រោយទេ។
- `contains_key(key)`：ស្វែងរកគន្លឹះដើម ដោយប្រើ `ihash::hash64` ដើម្បីធ្វើហាសនៅខាងក្នុង។
- `contains_keys(keys, out)`៖ ស្វែងរកគន្លឹះដើមជាបង្គួរ គន្លឹះនីមួយៗហាសគត់តែម្តង រាយបែប 4 ខ្សែ។
- `contains_batch(hashes, out)`: batch ស្វែង pre-hash values, លទ្ធផលសរសេរទៅ `out`។
- `contains_batch_vec(hashes)`: batch ស្វែង pre-hash values, ត្រឡប់ `Vec<bool>` ដែល allocate ថ្មី។

កម្មវិធី batch ដំណើរការតែ common prefix នៃ `keys` និង `out`, ចំណុចលើសរក្សាតម្លៃដើម។

### Borrow និង Rebuild

- `as_ref()`៖ ខ្ចីកម្មវិធីតាមរើសដោយមិនចម្លងទិន្នន័យ។
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: បង្កើតឡើងវិញ view ពី descriptor និង fingerprint slice នៅ cache block, verify តែ layout និង length។
- `Filter::from_parts` ទទួល `Vec`, `Ref::from_parts` ទទួល slice; អ្នកមុន own fingerprints, អ្នកក្រោយ borrow។
- `desc()` ត្រឡប់ `Desc`, `fingerprint_li()` ត្រឡប់ fingerprint array ដើម។

`Bf8`, `Bf16`, `Bf32`, `Bf64` ជា alias នៃ fingerprint width 4 ប្រភេទ។ ពេលមិនបានកំណត់ប្រើ `Bf8`; បើត្រូវការអត្រាខុសទាបជាង ប្រើ `Bf16`, ប្រហែល 18 bits/key, អត្រាខុសប្រហែល 0.0015%។

### Slot-based Probe

Fingerprint array នៃ SST អាចរក្សាទុកនៅ slot 4 KiB raw មិនជាប់គ្នា។ ពេលនេះមិនបង្កើត `Ref`, ប្រើ `Desc` probe ផ្ទាល់:

- `Desc::probe::<T>(hash)` ត្រឡប់ `Probe { fingerprint, index_li }`, 3 indices នៅក្នុង 3 consecutive segments, window ជា `3 * seg_len`។
- Storage layer ប្រើ `index * size_of::<T>()` គិតជា byte offset, បន្ទាប់មកចែកដោយ `slot_bytes` ទទួល slot number និង in-slot offset, load តែ slot ដែល window លើង (32K ជាទូទៅ 1 ដល់ 2, 64K បំផុត 3), verify slot crc រួចអាន 3 fingerprints និង XOR។
- `Desc::fingerprint_len()` ត្រឡប់ចំនួន fingerprints ទាំងអស់, ប្រើសម្រាប់ verify slot coverage។

តាម Bf8, 32K key partition `seg_len` ជា 1024, window 3 KiB, បំផុតឆ្លង 2 slots 4 KiB; 64K key partition window 6 KiB, ជានិច្ចឆ្លង 2 slots (Bf16 window 12 KiB, ឆ្លង 3 slots)។

### Meta ព័ត៌មាន

- `len()`: ចំនួន hash ដែលបាន insert។
- `is_empty()`: តើជា empty filter ឬក្មា។
- `bits_per_key()`: bits ប្រើសម្រាប់ key នីមួយៗ។
- `bytes()`: ចំនួន bytes នៃ fingerprint array, មិនរាប់ header និង checksum ខាងក្រៅ។

## ទម្រង់ដែល expose

ក្តីវស្រាមិនសរសេរ header ក៏មិនសរសេរ magic number ផង។ SST page slot ខាងក្រៅដឹកនាំ kind, partition number, length និង crc32, ដូច្នេះ fingerprints ស្ទួនតែមួយអាចដាក់ក្នុង SST page, cache ឬ mmap, មិនចាំបាច់ decode ម្តងទៀត។

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: ចំនួន hash ដែលបាន insert
- Fingerprint array: អឺឡេម៉ង់ `seg_count_len + 2 * seg_len`, width 8, 16, 32 ឬ 64 bits
- Byte order និង integrity: កំណត់ដោយក្រៅ, សរសេរ និងអានត្រូវតែដូចគ្នា

Length នៃ fingerprint array កំណត់ដោយ descriptor តែមួយគត់។ `seg_len` ជា power of 2 មិនតូចជាង 4, ធំបំផុត 1048576; `seg_count_len` ជា multiple នៃ `seg_len`។

ក្តីវស្រាទទេ `n` ជា 0, fingerprint array ទទេ, ក៏នៅអាចស្វែង។

## សាងរាង និងខូច

Binary Fuse ពេលសាង input កម្រិតខ្លាំងអាចរាង, ត្រឡប់ `Error::BuildFailed`, មិន panic។ បើ partition សាងរាង, បំបែក partition ក្នុងពាក់កណ្តាល rebuild; បើនៅរាង partition នោះមិនបង្កើតក្តីវស្រា, read path ស្វែង data page ផ្ទាល់។ មិន fallback ទៅ Bloom។

Fingerprint ខូចមិនអាចរកឃើញតាម layout verification។ ខ្ីងអានត្រូវ verify crc32 ខាងក្រៅក្នុងមុន, រួចហៅ `Ref::from_parts`; បើ skip verification អាច misjudge key ដែលមានថាមិនមាន។ Layout មិនដូចគ្នាត្រឡប់ `Error::InvalidLayout` ឬ `Error::LengthMismatch`។

ការអនុវត្តពឹងផ្អែកលើ [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) និង [ihash](https://crates.io/crates/ihash) ដែលទាំងអស់អាចប្រើបានក្នុង `no_std`។ នៅពេលបើកលក្ខណៈ `std` ទាំង `FastLocalBloom`, `FastBloom` និង `Ribbon` នឹងបើកការពន្លឿនវ៉ិចទ័រឆ្លងវេទិកាដោយស្វ័យប្រវត្តិតាមរយៈ `fearless_simd`; បើមិនបើកទេ វានឹងត្រឡប់ទៅប្រើការអនុវត្តស្កាលែរវិញ។
