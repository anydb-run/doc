# xor_filter

स्थिर Binary Fuse filter, LSM च्या SST partition filtering layer साठी.

Write करताना key ला `u64` मध्ये hash करून table तयार केली जाते; read करताना फक्त "definitely absent" किंवा "possibly present" हे उत्तर दिले जाते, false negative नाही. 8-bit fingerprint 10,00,000 keys साठी सुमारे 9 bits/key, false positive rate सुमारे 0.4%, प्रत्येक query मध्ये 3 memory accesses.

`std` वर अवलंबून नाही, फक्त `alloc` वापरतो. Filter स्वयं-वर्णन करत नाही: descriptor, key संख्या, fingerprint array ही संपूर्ण सामग्री आहे; magic number, header, byte order आणि checksum बाह्य SST page slot जबाबदार. Read करणारी बाजू cache block मधील fingerprint थेट borrow करू शकते, संपूर्ण filter decode करण्याची गरज नाही.

## Performance

10,00,000 keys, 1,00,000 queries, Apple M2 Max, release build. Speed table throughput ने दाखवतो, एकक operations per second दशलक्षाने, जास्त चांगले; memory table अजूनही कमी चांगले. Pre-hash path वरच्या layer ने आधीच compute केलेले `u64` accept करते, ihash key path मूळ key पासून hash करून सुरू करते.

<!-- BENCH:BEGIN -->

![Performance comparison](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| अंमलबजावणी | M keys/s बांधणी | M query/s हिट | M query/s मिस |
| --- | ---: | ---: | ---: |
| xor_filter（पूर्व-हॅश） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（कॅशे दृश्य） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| अंमलबजावणी | bits/key | चुकीचा पॉझिटिव्ह दर | मेमरी |
| --- | ---: | ---: | ---: |
| xor_filter（पूर्व-हॅश） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### क्रॉस-प्लॅटफॉर्म वेक्टर त्वरणाची तुलना

`cargo +nightly bench -p xor_filter --bench simd` वापरून Apple M2 Max वर प्रत्यक्ष मापन केले (262144 कीज, 100,000 क्वेरी; सर्व वेक्टर आणि स्केलर पथांचे परिणाम पूर्णपणे समान आहेत):

- `FastLocalBloom` हिट: स्केलर 197.35 M query/s, वेक्टर 368.69 M query/s, बॅच 405.07 M query/s
- `FastLocalBloom` मिस: स्केलर 72.76 M query/s, वेक्टर 379.43 M query/s, बॅच 429.46 M query/s
- `Ribbon` 7-बिट हिट: स्केलर 22.09 M query/s, वेक्टर 93.79 M query/s, बॅच 110.89 M query/s
- `Ribbon` 7-बिट मिस: स्केलर 22.57 M query/s, वेक्टर 93.92 M query/s, बॅच 112.53 M query/s
- `Ribbon` 8-बिट हिट: स्केलर 26.56 M query/s, वेक्टर 175.78 M query/s, बॅच 247.82 M query/s
- `Ribbon` 8-बिट मिस: स्केलर 26.70 M query/s, वेक्टर 175.50 M query/s, बॅच 253.93 M query/s
- `Bf8` बॅच प्रोबिंग: हिट 1046.87 M query/s, मिस 982.24 M query/s

"Pre-hash" म्हणजे input आधीच `ihash::hash64` चे `u64` आहे, filter फक्त seed नुसार एक bit rotation करतो, पूर्ण hash पुन्हा compute करत नाही. `xorf`, `xorfilter-rs` शी तुलना करताना ही row पहा, तिघेही फक्त filter itself measure करतात. "ihash key" प्रत्येक key च्या hash च्या खर्चाचा समावेश करते, मूळ key bytes पासून filter मध्ये प्रवेश करून end-to-end latency दर्शवतो.

Query path प्रत्येक key साठी fixed 3 fingerprint reads, 3 XOR, एक comparison, branch नाही. 4-way batch query 12 reads interleaved मांडणी करते, लहान partition L1 मध्ये असताना sequential query पेक्षा सुमारे 10% जलद.

Build करताना fingerprint array zero-initialize केली जाते, unassigned slots 0 राहतात, संपूर्ण array fill टाळते. Build fail झाल्यास max 1000 retries, प्रत्येक वेळी फक्त count array, slot occupancy marks आणि fingerprint array reset, पुन्हा allocate करत नाही.

Partition build करताना, 4K keys साठी सुमारे 11 bits/key, 32K keys साठी सुमारे 9.75 bits/key, 64K keys साठी सुमारे 9.5 bits/key, 1M keys साठी सुमारे 9.0 bits/key; 4K ते 64K ची query throughput मूल्यवादी स्थिर. Contiguous storage साठी 64K keys घ्या; 4 KiB slots नुसार store करताना 32K keys घ्या, 3 KiB probe window जास्त जास्त 2 slots cross करते, 64K नेहमी 2 slots cross करते.

तुलनेची उद्दीष्टे [xorf 0.13](https://crates.io/crates/xorf) व [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs) आहेत. `Xorfilter` 0.2.2 व `xorfilter-rs` हे एकाच लायब्ररीचे नाव वापरतात, `fusefilter` 0.1.0 सध्याच्या nightly वर कंपाइल होत नाही, म्हणून या दोन्ही स्वयंचलित बेंचमार्कमध्ये समाविष्ट केलेले नाही.

`./bench.sh` Criterion चालवतो, `target/criterion` read करते, SVG generate करून वरील table आणि image replace करते. Upload fail झाल्यास `i18n/zh/bench.svg` local file ठेवते.

## Usage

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

तेच key write आणि query दोघांतही तेच hash function वापरावे लागते. Key interface fixed `ihash::hash64` वापरते. वरचा layer ने आधीच हा hash compute केला असल्यास, pre-hash interface वापरून reuse करा, दुसऱ्या hash टाळा.

## Interface

### Build

- `Bf8::from_keys(&keys)`: मूळ keys accept करते, आतल्या `ihash::hash64` ने hash, sort, deduplicate करते.
- `Bf8::try_from_hashes(&hash_li)`: कोणत्याही order मधील hashes accept करते, आत sort आणि deduplicate करते, वरच्या layer ने आधीच hash compute केलेल्या scenario साठी योग्य.
- `Bf8::from_sorted_hashes(&hashes)`: strict increasing क्रमाची अपेक्षा, sort आणि copy टाळते, SST build टप्प्यात आधीच sorted असलेल्या hashes साठी योग्य.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: caller च्या स्वतःच्या descriptor आणि fingerprint मधून owned filter reconstruct करते. Caller ने आधी बाह्य crc32 आणि length validate करावी लागते.
- `Scratch::with_capacity(key_n)` reusable scratch space reserve करते. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` त्याच scratch चा reuse करतात, प्रत्येक partition साठी peeling array पुन्हा allocate टाळतात. Scratch serialize होत नाही, शुद्ध build array सुमारे 26 B/key, hash buffer सह सुमारे 34 B/key।
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (किंवा `with_key_count_and_bits`): स्ट्रीमिंग सिंगल-पास बिल्डिंगसाठी 64-बाइट अलाइन्ड ब्लॉक-आधारित ब्लूम फिल्टर बिल्डर; `push_hash` कॉल करून थेट बिट सेट केले जातात आणि संपूर्ण हॅश अॅरे कॅश केले जात नाही. रिकाम्या इनपुटसाठी `finish()` हे `None` परत करते; आवंटनासाठी आवश्यक बाइट्सचा आधीच अंदाज घेण्यासाठी `byte_len_for_keys` वापरता येते.

### Query

- `contains(hash)`: आधीच hash केलेले `u64` query करते, पुन्हा hash करत नाही.
- `contains_key(key)`: मूळ key query करते, आतल्या `ihash::hash64` ने hash करतो.
- `contains_keys(keys, out)`: मूळ keys ची batch query, प्रत्येक key एकदाच hash, 4-way interleaved.
- `contains_batch(hashes, out)`: pre-hashed values ची batch query, results `out` मध्ये लिहते.
- `contains_batch_vec(hashes)`: pre-hashed values ची batch query, नवीन allocated `Vec<bool>` return करते.

Batch interfaces फक्त `keys` आणि `out` चा common prefix process करते, ज्यापुढील entries मूळ values राहतात.

### उधार घेणे व पुनर्बांधणी

- `as_ref()`: zero-copy ने filter borrow करते.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: cache block मधील descriptor आणि fingerprint slice मधून view reconstruct करते, फक्त layout आणि length validate करते.
- `Filter::from_parts` `Vec` accept करते, `Ref::from_parts` slice accept करते; former fingerprint own करते, latter borrow करते.
- `desc()` `Desc` return करते, `fingerprint_li()` मूळ fingerprint array return करते.

`Bf8`, `Bf16`, `Bf32`, `Bf64` हे चार fingerprint width ची type alias आहेत. Default `Bf8` वापरा; कमी false positive rate हवा असल्यास `Bf16` वापरा, सुमारे 18 bits/key, false positive rate सुमारे 0.0015%.

### Slot-based Probing

SST ची fingerprint array असंलग्न 4 KiB raw slots मध्ये असू शकते. या वेळी `Ref` construct करत नाही, थेट `Desc` ने probe करतात:

- `Desc::probe::<T>(hash)` `Probe { fingerprint, index_li }` return करते, तीन index तीन सलग segments मध्ये पडतात, window `3 * seg_len`.
- Storage layer `index * size_of::<T>()` ने byte offset काढते, मग `slot_bytes` ने भागून slot number आणि in-slot offset मिळवते, फक्त window cover करणाऱ्या slots load करते (32K साधारण 1 ते 2, 64K जास्त जास्त 3), slot crc validate करून तीन fingerprints read करून XOR करते.
- `Desc::fingerprint_len()` fingerprint एकूण संख्या return करते, slot coverage range validate करण्यासाठी.

Bf8 नुसार, 32K keys च्या partition चा `seg_len` 1024, window 3 KiB, जास्त जास्त 2 4 KiB slots cross करते; 64K keys च्या partition चा window 6 KiB, नेहमी 2 slots cross करते (Bf16 window 12 KiB, 3 slots cross करते).

### Metadata

- `len()`: insert केलेल्या hashes ची संख्या.
- `is_empty()`: filter रिकामा आहे का.
- `bits_per_key()`: प्रत्येक key ला लागणाऱ्या fingerprint bits.
- `bytes()`: fingerprint array च्या bytes ची संख्या, बाह्य header आणि checksum वगळून.

## Exposed Format

Filter header write करत नाही, magic number write करत नाही. बाह्य SST page slot kind, partition number, length आणि crc32 जबाबदार, म्हणून तेच fingerprints SST page, cache किंवा mmap मध्ये ठेवता येतात, पुन्हा decode करण्याची गरज नाही.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: insert केलेल्या hashes ची संख्या
- Fingerprint array: `seg_count_len + 2 * seg_len` elements, width 8, 16, 32 किंवा 64 bits
- Byte order आणि integrity: बाह्य layer ठरवते, write आणि read एकसारखे असणे आवश्यक

Fingerprint array ची length descriptor ने unique طورाने decide होते. `seg_len` ही 4 पेक्षा कमी नसलेली 2 ची power, max 1048576; `seg_count_len` ही `seg_len` ची integer multiple.

रिकामा filter `n` 0 असतो, fingerprint array रिकामा, तरीही query करता येते.

## बांधणी अपयश व खराबी

Binary Fuse build extreme inputs मध्ये fail होऊ शकते, `Error::BuildFailed` return करते, panic होत नाही. Partition build fail झाल्यास, partition दोन भागांत split करून पुन्हा build; पुन्हा fail झाल्यास त्या partition साठी filter build करत नाहीत, read path थेट data page query करते. Bloom वर fallback करत नाही.

Fingerprint content corruption layout validation ने detect होऊ शकत नाही. Read करणारी बाजू आधी बाह्य crc32 validate करावी, मग `Ref::from_parts` call करावी; validation skip केल्यास present असलेले key "absent" असे misjudge होण्याचा धोका. Layout mismatch असल्यास `Error::InvalidLayout` किंवा `Error::LengthMismatch` return करते.

अंमलबजावणीसाठी [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) आणि [ihash](https://crates.io/crates/ihash) यांची आवश्यकता आहे; ही सर्व `no_std` मध्ये वापरता येतात. `std` फीचर सक्रिय असताना `FastLocalBloom`, `FastBloom` आणि `Ribbon` हे `fearless_simd` वापरून स्वयंचलितपणे क्रॉस-प्लॅटफॉर्म वेक्टर त्वरण सक्रिय करतात; ते नसताना ते स्केलर अंमलबजावणीवर परततात.
