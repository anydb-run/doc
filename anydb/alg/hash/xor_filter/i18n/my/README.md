# xor_filter

LSM ၏ SST ပိုင်းခြား filter layer အတွက် သုံးသော static Binary Fuse filter။

write လုပ်ချိန်တွင် key များကို `u64` သို့ hash ဖွဲ့ပြီး table တည်ဆောက်သည်။ read သည် "သေချာမရှိ" သို့မဟုတ် "ရှိနိုင်သည်" ဟူ၍သာ ဖြေကြားပြီး၊false negative မရှိပါ။key ၁သန်းတွင် 8-bit fingerprint သည် ၉ bits/key ခန့် ဖြစ်ကာ，false positive rate သည် ၀.၄% ခန့်，query တစ်ခါလျှင် memory access ၃ကြိမ်။

`std` ပေါ်မကိုင်းစုံ၊`alloc` သာသုံးသည်။Filter သည် self-describing မဟုတ်ပါ။descriptor, key count, fingerprint array သည် အားလုံးပါဝင်သော အကြောင်းအရာဖြစ်ပြီး，magic number, header, byte order, checksum တို့သည် outer SST page slot က တာဝန်ယူသည်။read ကား cache block ထဲမှ fingerprint များကို တိုက်ရိုက် borrow လုပ်နိုင်ပြီး，filter အားလုံးကို decode လုပ်စရာမလိုပါ။

## လုပ်ဆောင်ချက်

key ၁သန်း，query ၁၀ဝ ကြိမ်，Apple M2 Max，release build။speed table သည် throughput ဖြင့် ဖော်ပြပြီး，ယူနစ်မှာ M ops/s (တစ်စက္ကန့်လျှင် operation မလေး) ဖြစ်ကာ，မြင့်မားလေ အကောင်းလေ။memory table သည် ဆက်လက်ပြီးနိမ့်လေ အကောင်းလေ။pre-hash path သည် upper layer မှ ရှင်တင်ပြီ `u64` ကို လက်ခံပြီး，ihash key path သည် original key မှ hash စတင်သည်။

<!-- BENCH:BEGIN -->

![လုပ်ဆောင်ချက် နှိုင်းယှဉ်ခြင်း](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

အကောင်အထည်ဖော်ခြင်း | keys/s M ခု တည်ဆောက်ခြင်း | query/s M ခု တွေ့ရှိခြင်း | query/s M ခု မတွေ့ရှိခြင်း |
| --- | ---: | ---: | ---: |
| xor_filter（ကြိုတင်ဟက်ရှ်） | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter（ကက်ရှ်မြင်ကွင်း） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

အကောင်အထည်ဖော်ခြင်း | key တစ်ခုလျှင် bits | မှားယွင်းအပြောင်းအလဲနှုန်း | မှတ်ဉာဏ် |
| --- | ---: | ---: | ---: |
| xor_filter（ကြိုတင်ဟက်ရှ်） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### ပလက်ဖောင်းစုံ ဗက်တာအရှိန်မြှင့်မှု နှိုင်းယှဉ်ချက်

`cargo +nightly bench -p xor_filter --bench simd` ဖြင့် Apple M2 Max တွင် တိုက်ရိုက်စမ်းသပ်ထားသည် (ခလုတ် 262144 ခု၊ 100,000 ကြိမ် ရှာဖွေမှု၊ ဗက်တာနှင့် စကေလာ လမ်းကြောင်းအားလုံး၏ ရလဒ်များ လုံးဝတူညီသည်) —

- `FastLocalBloom` တွေ့ရှိမှု: စကေလာ 197.35 M query/s၊ ဗက်တာ 368.69 M query/s၊ အစုလိုက် 405.07 M query/s
- `FastLocalBloom` မတွေ့ရှိမှု: စကေလာ 72.76 M query/s၊ ဗက်တာ 379.43 M query/s၊ အစုလိုက် 429.46 M query/s
- `Ribbon` 7 ဘစ် တွေ့ရှိမှု: စကေလာ 22.09 M query/s၊ ဗက်တာ 93.79 M query/s၊ အစုလိုက် 110.89 M query/s
- `Ribbon` 7 ဘစ် မတွေ့ရှိမှု: စကေလာ 22.57 M query/s၊ ဗက်တာ 93.92 M query/s၊ အစုလိုက် 112.53 M query/s
- `Ribbon` 8 ဘစ် တွေ့ရှိမှု: စကေလာ 26.56 M query/s၊ ဗက်တာ 175.78 M query/s၊ အစုလိုက် 247.82 M query/s
- `Ribbon` 8 ဘစ် မတွေ့ရှိမှု: စကေလာ 26.70 M query/s၊ ဗက်တာ 175.50 M query/s၊ အစုလိုက် 253.93 M query/s
- `Bf8` အစုလိုက်ရှာဖွေမှု: တွေ့ရှိမှု 1046.87 M query/s၊ မတွေ့ရှိမှု 982.24 M query/s

"pre-hash" ဆိုသည်မှာ input သည် အခြားနေရာတွင် `ihash::hash64` ဖြင့် hash ပြီးသော `u64` ဖြစ်ပြီး，filter သည် seed ဖြင့် bit rotation တစ်ကြိမ်သာ လုပ်ကာ，full hash မတွက်တော့။`xorf` နှင့် `xorfilter-rs` နှိုင်းယှဉ်သည့်အခါ ဒီရက်ကို ကြည့်ပါ。သုံးခုလုံးသည် filter တစ်ခုတည်းကိုသာ test လုပ်သည်။"ihash key" သည် key တစ်ခုလျှင် hash cost ပါဝင်ပြီး，original key byte များမှ filter အတွင်းသို့ ဝင်ရောက်သော end-to-end ကြာချိန်ကို ကိုယ်စားပြုသည်။

query path တွင် key တစ်ခုလျှင် fingerprint read ၃ကြိမ်，XOR ၃ကြိမ်，compare တစ်ကြိမ် အတိအကျ ရှိပြီး，branch မရှိပါ။4-way batch query သည် read ၁၂ကြိမ်ကို interleave ပြုလုပ်ပြီး，L1 cache ထဲတွင် ရှိသော partition အရွယ်စားများအတွက် sequential query ထက် ၁၀% ခန့် ပိုမြန်သည်။

build လုပ်ချိန်တွင် fingerprint array သည် zero initialize လုပ်ပြီး，မသုံးသော slot များသည် 0 တင် ထားရှိကာ，array အားလုံးကို fill လုပ်ခြင်း မှ လွတ်မြောက်သည်။build မအောင်မြင်ပါက ပြန်ကြိုးစားမှု အများဆုံး ၁၀၀၀ ကြိမ်။တစ်ကြိမ်လျှင် count array, slot occupation flag, fingerprint array တို့ကိုသာ reset လုပ်ပြီး，ပထမ allocate မလုပ်ပါ။

partition build လုပ်ချိန်တွင်，4K keys သည် ၁၁ bits/key ခန့်，32K keys သည် 9.75 bits/key ခန့်，64K keys သည် 9.5 bits/key ခန့်，1M keys သည် 9.0 bits/key ခန့်။4K မှ 64K အထိ query throughput သည် အခြေအခံ မပြောင်းလဲ။contiguous storage ဖြင့် 64K keys သုံးနိုင်သည်။4 KiB slots မှတစ်ဆင့် မှတ်သားပါက 32K keys သုံးပြီး，3 KiB probe window သည် slots ၂ခုထက် မပိုနိုင်，64K သည် slots ၂ခုတွင် အမြဲတမ်း ပြန့်ဝယ်သည်။

နှိုင်းယှဉ်ရန် target များမှာ [xorf 0.13](https://crates.io/crates/xorf) နှင့် [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs) ဖြစ်သည်။`Xorfilter` 0.2.2 နှင့် `xorfilter-rs` သည် library name တစ်ခုတည်းသုံးထားပြီး，`fusefilter` 0.1.0 သည် လက်ရှိ nightly တွင် compile မလုပ်နိုင်ပါ။နှစ်ခုလုံးသည် auto benchmark ထဲ ပါဝင်ထားမဟုတ်ပါ။

`./bench.sh` သည် Criterion ကို run လုပ်ပြီး，`target/criterion` ကို ဖတ်ကာ，SVG generate လုပ်ပြီး၊အထက်တွင် ရှိသော table နှင့် image များကို replace လုပ်သည်။upload မအောင်မြင်ပါက `i18n/zh/bench.svg` local file ကို ထားရှိသည်။

## အသုံးပြုနည်း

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

write နှင့် query လုပ်ချိန်တွင် key တစ်ခုတည်းအတွက် hash function တစ်ခုတည်းကိုပဲ သုံးရမည်။key interface သည် `ihash::hash64` ကို မတပ်သုံးသည်။upper layer တွင် ထို hash ကို အတင်ပြီဆိုပါက，pre-hash interface ဖြင့် reuse လုပ်ပြီး，hash ပြန်လည်တွက်ခြင်း မှ လွတ်မြောက်သည်။

## Interface

### Build

- `Bf8::from_keys(&keys)`：original keys များကို လက်ခံပြီး，inside တွင် `ihash::hash64` ဖြင့် hash လုပ်ကာ，sort လုပ်ပြီး，duplicate များကို ဖယ်ရှားသည်။
- `Bf8::try_from_hashes(&hash_li)`：order မရွေး hash များကို လက်ခံပြီး，inside တွင် sort လုပ်ကာ duplicate များကို ဖယ်ရှားသည်။hash များကို အတင်ပြီသော upper layer အခြေအနေများအတွက် သုံးသည်။
- `Bf8::from_sorted_hashes(&hashes)`：strictly increasing ဖြစ်ရမည်။sort နှင့် copy ကို မြှောက်လွှတ်နိုင်ပြီး၊SST build phase တွင် hash များသည် အကြမ်းဖွဲ့ပြီးရှိသော အခြေအနေအတွက် သုံးသည်။
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`：caller ရှိသော descriptor နှင့် fingerprint များ မှ owned filter ကို ပြန်လည်တည်ဆောက်သည်။caller သည် outer crc32 နှင့် length ကို ပထမဆုံး verify လုပ်ရမည်။
- `Scratch::with_capacity(key_n)` သည် reuse လုပ်နိုင်သော scratch space ကို reserve လုပ်သည်။`from_keys_with`，`try_from_hashes_with`،`from_sorted_hashes_with` တို့သည် scratch space တစ်ခုတည်းကို reuse လုပ်ပြီး，partition တစ်ခုချင်းစီအတွက် peeling array ကို ပြန်လည် allocate လုပ်ခြင်း မှ လွတ်မြောက်သည်။scratch သည် serialize မလုပ်ပါ။build array သာပါက key တစ်ခုလျှင် ၂၆ B ခန့်،hash buffer ပါဝင်ပါက ၃၄ B ခန့်။
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (သို့မဟုတ် `with_key_count_and_bits`): စီးဆင်းမှုပုံစံ တစ်ကြိမ်တည်းဖြင့် တည်ဆောက်ရန်အတွက် 64 ဘိုက်နှင့် တန်းညီထားသော block ပုံစံ Bloom filter တည်ဆောက်သူဖြစ်သည်။ `push_hash` ကို ခေါ်ဆိုသောအခါ ဟက်ရှ်အားလုံးကို cache မလုပ်ဘဲ တိုက်ရိုက် bit သတ်မှတ်သည်။ `finish()` သည် input ပြားသောအခါ `None` ကို ပြန်ပေးပြီး၊ `byte_len_for_keys` ဖြင့် သတ်မှတ်ရန်လိုအပ်သော ဘိုက်အရေအတွက်ကို ကြိုတင်ခန့်မှန်းနိုင်သည်။

### Query

- `contains(hash)`：hash ပြီးသော `u64` ကို query လုပ်သည်။hash ပြန်လည်တွက်မည်မဟုတ်။
- `contains_key(key)`：original key ကို query လုပ်သည်။inside တွင် `ihash::hash64` ဖြင့် hash လုပ်သည်။
- `contains_keys(keys, out)`：original keys များကို batch query လုပ်သည်။key တစ်ခုလျှင် hash တစ်ကြိမ်သာ،4-way interleave။
- `contains_batch(hashes, out)`：pre-hash ဖြစ်ပြီးသော value များကို batch query လုပ်ပြီး،result များကို `out` တွင် ရေးသားသည်။
- `contains_batch_vec(hashes)`：pre-hash ဖြစ်ပြီးသော value များကို batch query လုပ်ပြီး，freshly allocated `Vec<bool>` ကို ပြန်လည်ပေးသည်။

batch interface များသည် `keys` နှင့် `out` ၏ common prefix ကိုသာ handle လုပ်ပြီး，ကျန်သော entries များသည် မူလ value များကို ထိန်းသိမ်းသည်။

### Borrow နှင့် ပြန်လည်တည်ဆောက်

- `as_ref()`：filter ကို zero-copy ဖြင့် borrow လုပ်သည်။
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`：cache block ထဲရှိ descriptor နှင့် fingerprint slice မှ view ကို ပြန်လည်တည်ဆောက်သည်။layout နှင့် length သာ verify လုပ်သည်။
- `Filter::from_parts` သည် `Vec` ကို လက်ခံပြီး，`Ref::from_parts` သည် slice ကို လက်ခံသည်။ပထမအတွက် fingerprint များကို own လုပ်ပြီး，ဒုတိယအတွက် borrow လုပ်သည်။
- `desc()` သည် `Desc` ကို ပြန်လည်ပေးပြီး，`fingerprint_li()` သည် raw fingerprint array ကို ပြန်လည်ပေးသည်။

`Bf8`،`Bf16`،`Bf32`،`Bf64` သည် fingerprint width ၄မျိုးအတွက် alias များဖြစ်သည်။default မှာ `Bf8` ဖြစ်ပြီး，false positive rate ပိုနိမ့်ချင်ပါက `Bf16` သုံးပါ。bits/key ၁၈ ခန့်،false positive rate ၀.၀၀၁၅% ခန့်။

### Slot-based Probing

SST ၏ fingerprint array သည် non-contiguous 4 KiB raw slots တွင် မှတ်သားထားနိုင်သည်။ဤအခြေအနေတွင် `Ref` ကို မတည်ဆောက်ဘဲ،`Desc` ဖြင့် တိုက်ရိုက် probe လုပ်သည်။

- `Desc::probe::<T>(hash)` သည် `Probe { fingerprint, index_li }` ကို ပြန်လည်ပေးပြီး，index ၃ခုသည် consecutive segments ၃ခုတွင် ပါဝင်ကာ،window သည် `3 * seg_len` ဖြစ်သည်။
- storage layer သည် `index * size_of::<T>()` ကို byte offset သို့ convert လုပ်ပြီး،`slot_bytes` ဖြင့် စားကာ slot number နှင့် slot အတွင်း offset ကို ရယူသည်။window ကို ကာဗယ်သော slots များသာ load လုပ်သည် (32K အတွက် ၁-၂ ခု，64K အတွက် အများဆုံး ၃ခု)，slot crc ကို verify လုပ်ပြီး，fingerprint ၃ခုကို ဖတ်ကာ XOR လုပ်သည်။
- `Desc::fingerprint_len()` သည် fingerprint စုစုပေါင်း ကميةကို ပြန်လည်ပေးပြီး，slot coverage ကို verify လုပ်ရန် သုံးသည်။

Bf8 ဖြင့်တွက်ပါက،32K key partition ၏ `seg_len` သည် ၁၀၂၄ ဖြစ်ပြီး，window သည် 3 KiB،4 KiB slots ၂ခုထက် မပိုနိုင်،64K key partition ၏ window သည် 6 KiB،slots ၂ခုတွင် အမြဲတမ်း ပြန့်ဝယ်သည် (Bf16 အတွက် window သည် 12 KiB،slots ၃ခုတွင် ပြန့်ဝယ်သည်)။

### Metadata

- `len()`：insert လုပ်ထားသော hash စုစုပေါင်း။
- `is_empty()`：filter သည် ဗလာဖြစ်မဖြစ် ဖော်ပြသည်။
- `bits_per_key()`：key တစ်ခုလျှင် fingerprint bits။
- `bytes()`：fingerprint array ၏ byte count။outer header နှင့် checksum မပါဝင်။

## Exposed Format

Filter သည် header မရေး，magic number မရေး။outer SST page slot များက kind, partition number, length နှင့် crc32 ကို တာဝန်ယူသောကြောင့်，fingerprint တစ်ခုတည်းကို SST page, cache သို့မဟုတ် mmap တွင် ထည့်သွင်းနိုင်ပြီး，decode ပြန်လုပ်စရာမလို။

- `Desc`：`seed`،`seg_len`،`seg_count_len`
- `n`：insert လုပ်ထားသော hash စုစုပေါင်း
- Fingerprint array：`seg_count_len + 2 * seg_len` elements။width သည် 8, 16, 32 သို့မဟုတ် 64 bits。
- Byte order နှင့် integrity：outer layer က တွေ့ဆုံထားသည်。write နှင့် read သည် တူညီရမည်။

Fingerprint array length သည် descriptor ဖြင့် တစ်မူတည်းစီ သတ်မှတ်ထားသည်။`seg_len` သည် ၂ ၏ power ဖြစ်ပြီး ၄ ထက်မနိမ့်သင့်،max 1048576။`seg_count_len` သည် `seg_len` ၏ integer multiple ဖြစ်သည်။

Filter ဗလာတွင် `n` သည် 0 ဖြစ်ပြီး，fingerprint array သည် ဗလာဖြစ်ကာ，ဆက်လက် query လုပ်နိုင်သည်။

## Build မအောင်မြင်ခြင်းနှင့် ပျက်စီးခြင်း

Binary Fuse build သည် extreme input များတွင် မအောင်မြင်နိုင်ပြီး，`Error::BuildFailed` ကို ပြန်လည်ပေးကာ，panic မဖြစ်မည်။partition build မအောင်မြင်ပါက，partition ကို ထက်ဝက်ခွဲပြီး ပြန်လည် build လုပ်သည်။နောက်တစ်ကြိမ်မအောင်မြင်ပါက،ထို partition အတွက် filter မတည်ဆောက်ဘဲ，read path သည် data page တွင် တိုက်ရိုက် query လုပ်သည်။Bloom သို့ ပြန်မသွားပါ။

Fingerprint content ပျက်စီးမှုသည် layout verification ဖြင့် မတွေ့ရှိနိုင်ပါ။read ကား သည် outer crc32 ကို ပထမဆုံး verify လုပ်ပြီး،`Ref::from_parts` ကို ခေါ်ဝေါ်ရမည်။verification ကို skip လုပ်ပါက،ရှိနေသော keys များကို မရှိဟု misjudge ဖြစ်နိုင်သည်။layout မတူညီပါက `Error::InvalidLayout` သို့မဟုတ် `Error::LengthMismatch` ကို ပြန်လည်ပေးသည်။

အကောင်အထည်ဖော်မှုသည် [fearless_simd](https://crates.io/crates/fearless_simd)၊ [libm](https://crates.io/crates/libm)၊ [thiserror](https://crates.io/crates/thiserror) နှင့် [ihash](https://crates.io/crates/ihash) တို့အပေါ် မှီခိုသည်။ ၎င်းတို့အားလုံးကို `no_std` တွင် အသုံးပြုနိုင်သည်။ `std` ဂုဏ်သတ္တိကို ဖွင့်ထားသောအခါ `FastLocalBloom`၊ `FastBloom` နှင့် `Ribbon` တို့သည် `fearless_simd` မှတစ်ဆင့် ပလက်ဖောင်းစုံ ဗက်တာအရှိန်မြှင့်မှုကို အလိုအလျောက် ဖွင့်တင်ပြီး၊ မဖွင့်ထားသောအခါ စကေလာအကောင်အထည်ဖော်မှုသို့ ပြန်လည်ဆုတ်ယူသည်။
