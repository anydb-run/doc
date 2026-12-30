# ihash

AES round function အခြေခံ cross-platform non-cryptographic hash library ဖြစ်ပြီး extended output နှင့် addressable stream cipher ကို support လုပ်ထားသည်။

`x86_64` နှင့် `aarch64` host 6 လုံးတွင် လက်တွေ့စမ်းသပ်မှု၌ အရှည်အားလုံးအတွက် slice throughput သည် ပါဝင်စမ်းသပ်သည့် algorithm 16 ခုအနက် ပထမနေရာရပြီး `HashMap` သည် အရည်အသွေးစစ်ဆေးမှု အောင်မြင်သည့် algorithm များအနက် ပထမနေရာရကာ 32 / 64 / 128 / 256 bit သည် အားလုံး ကျရှုံးမှုမရှိဘဲ [smhasher3](https://crates.io/crates/smhasher3) ၏ စာရင်းအင်းဆိုင်ရာ အရည်အသွေးစမ်းသပ်မှု 20 စုံကို အောင်မြင်ခဲ့သည်（cryptographic မဟုတ်သော အသုံးအတွက်ဖြစ်ပြီး cryptographic collision resistance အာမခံချက် မပေးပါ）။

အထွေထွေ ကုဒ်ဝှက်မထားသော (non-cryptographic) hash များတွင် အင်ဂျင်နီယာဆိုင်ရာ ရွေးချယ်မှုများ အမျိုးအစားနှစ်မျိုး ရင်ဆိုင်ရလေ့ရှိသည် -

- ဟက်ရှ်ဇယားအမြန်နှုန်းကိုသာ လိုက်စားသော အကောင်အထည်ဖော်မှုသည် ဗိသုကာဖြတ်ကျော် ရလဒ်တူညီမှုကို အာမမခံပါ။
- ဟာ့ဒ်ဝဲညွှန်ကြားချက်အစုအတွက်သာ ရည်ရွယ်သော အကောင်အထည်ဖော်မှုသည် WebAssembly သို့မဟုတ် AES extension မရှိသော ပတ်ဝန်းကျင်တွင် compile မလုပ်နိုင်ပါ။

`ihash` သည် 32 / 64 / 128 / 256 ဘစ် prefix ကိုက်ညီမှုရှိသော digest များ၊ အလျားမဟုတ်မည်သည့် stream cipher keystream နှင့် 8 ဘိုက် hash table state တို့ကို ပံ့ပိုးပေးသည်။

`x86_64`၊ `x86`၊ `aarch64`၊ embedded scalar T-table fallback ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) နှင့် pure CPU software vector ([fearless_simd](https://docs.rs/fearless_simd)) တို့ကြားတွင် bit-wise အတူတကွဖြစ်ပြီး၊ `#![no_std]` နှင့် C ABI export ကို support လုပ်သည်။

${ ./bench/overview.md }

## အသုံးပြုခြင်း

ပြည့်စုံသော sample code ကို [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs) တွင်ကြည့်ရှုနိုင်ပြီး၊ run လုပ်မည့် command မှာ -

```bash
cargo run -p ihash --example basic --all-features
```

```rust
use std::hash::Hasher;

#[cfg(feature = "cpu")]
use ihash::cpu;
use ihash::{
  HashMap, HashMapExt, HashSet, HashSetExt, IHasher, Stream, hash_xof, hash32, hash64, hash128,
  hash256, seed,
};

fn main() {
  let msg = b"Hello World";

  // Seedless default API (deterministic & bit-exact across x86_64, aarch64, and pure CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // တိကျသော မျိုးစေ့ API သည် `ihash::seed` အောက်တွင်ရှိသည်။
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Seekable stream cipher (default unseeded key or seeded keystream).
  let mut buf_li = *b"fast non-cryptographic stream cipher";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("stream  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // အခြေအနေရှိသော Hasher နှင့် စံပုံစံ HashMap / HashSet။
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("hasher  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "map/set = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // ရွေးချယ်နိုင်သော pure-CPU SIMD အစားရွှေ့ (feature = "cpu")။
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### ကွန်ပိုင်းလ် ဖွဲ့စည်းမှု

ပရောဂျက် သို့မဟုတ် အလုပ်ခွင် အမြစ်လမ်းညွှန်ရှိ `.cargo/config.toml` တွင် ဟာ့ဒ်ဝဲ AES နှင့် အခြေခံ SIMD အင်္ဂါရပ်များကို ဖွင့်ရန် အကြံပြုပါသည်：

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

ဘာကြောင့် enable လုပ်ရတာလဲ။

- Rust သည် default အနေဖြင့် minimum common instruction baseline အတိုင်း compile လုပ်ပြီး၊ `+aes` enable မလုပ်ပါက hardware AES ကို runtime function pointer table ဖြင့် dispatch လုပ်ရပြီး၊ compiler မှ `HashMap` probe loop နှင့် `<= 128 B` short-key call site များထဲ inline လုပ်၍ မရပါ။
- Enable လုပ်ရသည့်နောက် `0..=128 B` သည် cross-crate native AES instructions အဖြစ် direct inline လုပ်နိုင်ပြီး၊ `std` enable လုပ်ထားပါက `x86_64` ၏ `> 128 B` သည် runtime detection ဖြင့် auto-upgrade to `AVX + AES`၊ `AVX2 + VAES` သို့မဟုတ် `AVX-512F + VAES` ဖြစ်သည်။
- ဟာ့ဒ်ဝဲ ပြန့်ပွားမှု။ Intel Westmere (2010)၊ AMD Bulldozer (2011) နှင့် နောက်ပိုင်း `x86_64`၊ ထို့ပြင် ပင်မဆာဗာနှင့် ဒက်စ်တော့/မိုဘိုင်း `aarch64` ပရိုဆက်ဆာများတွင် ဟာ့ဒ်ဝဲ AES ကို မူရင်းအတိုင်း ပါရှိသည်။
- Hardware AES မရှိသော environment: `rustflags` ကို skip လုပ်ထားပါက built-in scalar T-table fallback ကို auto-use လုပ်ပြီး၊ `RISC-V` နှင့် `WebAssembly` သည် extra configuration မလိုပါ။ Pure CPU software vector acceleration လိုပါက feature `cpu` ကို enable လုပ်ပြီး `ihash::cpu` ကို call လုပ်နိုင်သည်။

## interface

### Seed-မလိုသော Default Interface

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)` — `std` ကို enable လုပ်ထားပါက `std::io::Read` ကို implement လုပ်သည်
- `IHasher`：`new()`၊ `finish_u128()`၊ `core::hash::Hasher` ကို အကောင်အထည်ဖော်သည်
- `IBuildHasher`: `new()`၊ `default()` (`std` အောက်တွင် thread-specific random independent seed၊ `no_std` အောက်တွင် seed `0` fallback)
- `HashMap<K, V>`၊ `HashSet<T>`၊ `Entry`၊ `OccupiedEntry`၊ `VacantEntry`၊ `HashMapExt`၊ `HashSetExt` (`std` ကို enable လုပ်ထားချိန်တွင် `hashbrown` အပေါ်အခြေခံ၍ provide လုပ်ပြီး၊ `new()` နှင့် `with_capacity(cap)` ကို support လုပ်သည်)

### သေသပ်သပ်ပြု seed module

Fixed `u64` seed ပေးလိုပါက `ihash::seed` အောက်ရှိ corresponding functions ကို call လုပ်ပါ။

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` — `hash256(&[], seed)` မှ derive လုပ်သည်
- `seed::hasher(seed)`၊ `seed::build_hasher(seed)`၊ `seed::hash_map(seed)`၊ `seed::hash_set(seed)` (နောက်နှစ်ခုသည် `std` လိုအပ်သည်)

### pure software fallback နှင့် C interface

- `ihash::cpu` (feature `cpu` လိုအပ်သည်): root module မှ functions အားလုံး၊ `Stream`၊ `IHasher`၊ `IBuildHasher`၊ `HashMap` / `HashSet` (feature `std` လိုအပ်သည်၊ root module ၏ `HashMapExt` / `HashSetExt` ကို shared use လုပ်သည်) နှင့် `cpu::seed` submodule များကို mirror လုပ်ပြီး၊ free functions၊ `Stream`၊ `IHasher`၊ `IBuildHasher` နှင့် seeded collection constructors အတွက် `fearless_simd::Level` ကို specify လုပ်သော `*_with_level`၊ `with_level` နှင့် `from_root_with_level` entry points များကို provide လုပ်သည်။
- `ihash::c` (`c` feature လိုအပ်သည်)：header file [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) နှင့်အညီဖြစ်သော C ABI symbols (`ihash_hash32`၊ `ihash_hash64`၊ `ihash_hash128`၊ `ihash_hash128_out`၊ `ihash_hash256`၊ `ihash_hash_xof`၊ `ihash_xor_stream` နှင့်သက်ဆိုင်သော `*_seed` entries) ကို export လုပ်ပြီး၊ `cargo rustc -p ihash --release --features c --crate-type staticlib` ကို run လုပ်ခြင်းဖြင့် static library ကို build လုပ်နိုင်သည်။

## feature switch

- `std` (default enable ဖြစ်သည်): `HashMap` / `HashSet`၊ runtime instruction set dispatch၊ `std::io::Read` နှင့် thread-specific random hash table seed များကို enable လုပ်သည်။ Disable လုပ်ထားပါက `#![no_std]` environment တွင် ဖြစ်သည်။
- `cpu`：`ihash::cpu` သန့်ရှင်းသော software AES + SIMD အရန်အကောင်အထည်ဖော်မှုကို ဖွင့်ပေးသည်။
- `c`：တည်ငြိမ်သော C ABI သင်္ကေတ `ihash::c` ကို export လုပ်သည်။

## တိုးချဲ့ထွက်ရှိမှုနှင့် လိပ်စာပေးနိုင်သော stream

### Prefix Consistency နှင့် Random Access

Traditional hash များသည် fixed-length integer ပဲ return လုပ်ပြီး၊ extra pseudo-random bytes လိုအပ်ပါက salt add လုပ်၍ recalculate လုပ်ရလေ့ရှိသည်။ `ihash` သည် output ကို arbitrary-length byte stream အဖြစ် extend လုပ်ထားသည်။

- Prefix bit-level equality: `hash32`၊ `hash64`၊ `hash128`၊ `hash256` များသည် `hash_xof` နှင့် `Stream` output ၏ first 4၊ 8၊ 16၊ 32 bytes နှင့် bit-level equal ဖြစ်ပြီး၊ same input ၏ multi-width digest များကို one-shot extract လုပ်နိုင်ကာ recalculate မလိုပါ။
- Constant-time seeking: `Stream::seek(pos)` သည် arbitrary byte offset ၏ keystream ကို block number ဖြင့် direct compute လုပ်သို့မဟုတ် in-place XOR decrypt လုပ်နိုင်ပြီး၊ sequential generation of preceding bytes မလိုပါ။

### Application Scenarios

- Single digest မှ multi-group parameters ချိတ်ဆက်: `hash256` ကို one-shot compute သို့မဟုတ် `hash_xof` ကို read လုပ်ပြီး၊ Bloom filter multi-group indices၊ weight tables သို့မဟုတ် initialization vectors များကို slice out လုပ်နိုင်သည်။
- Sharded streaming obfuscation နှင့် concurrent reading: multi-thread တွင် same 256-bit root node ကို individual offset များသို့ `seek` လုပ်ပြီး parallel `xor_keystream` execute လုပ်နိုင်သည်။
- Deterministic stress testing နှင့် corpus generation: `Stream` ကို use လျှင် GB-scale reproducible pseudo-random payload ကို streaming generate လုပ်နိုင်ပြီး၊ full block memory pre-allocation မလိုပါ။

`Stream` သည် high-speed non-cryptographic stream obfuscation scenarios အတွက် designed ဖြစ်ပြီး၊ cryptographic confidentiality နှင့် attack resistance guarantee လိုအပ်ပါက standard cryptographic suite ကို select လုပ်သင့်သည်။

## Algorithm Comparison

ရွေးချယ်ရာတွင် throughput အပြင် ထုတ်လုပ်မှု bit အကျယ်၊ platform ပေါင်းစပ် တည်တင့်မှုနှင့် struct အရွယ်အစားတို့ကိုပါ အကဲဖြတ်ရန် လိုအပ်သည်။

### ထွက်ရှိမှု bit width နှင့် streaming extension

| မော်ဂျူး | အထွက် ဗစ်အချိုး     | ချဲ့ထွင်အထွက်   | အထွက်စီးဆင်း လုံမာအနေအထား |
| -------- | ------------------- | -------- | -------------- |
| ihash    | 32 / 64 / 128 / 256 | ပံ့ပိုးသည်      | ပံ့ပိုးသည်                |
| gxhash   | 32 / 64 / 128       | ပံ့ပိုးမည်မဟုတ် | ပံ့ပိုးမည်မဟုတ်           |
| lanehash | 64 / 128            | ပံ့ပိုးမည်မဟုတ် | ပံ့ပိုးမည်မဟုတ်           |
| xxh3     | 64 / 128            | ပံ့ပိုးမည်မဟုတ် | ပံ့ပိုးမည်မဟုတ်           |
| foldhash | 64                  | ပံ့ပိုးမည်မဟုတ် | ပံ့ပိုးမည်မဟုတ်           |
| ahash    | 64                  | ပံ့ပိုးမည်မဟုတ် | ပံ့ပိုးမည်မဟုတ်           |
| fxhash   | 32 / 64             | ပံ့ပိုးမည်မဟုတ် | ပံ့ပိုးမည်မဟုတ်           |

32 / 64 bit သည် in-memory hash tables နှင့် sharded modular operations အတွက် suitable ဖြစ်ပြီး၊ persistent content addressing၊ content chunking deduplication သို့မဟုတ် billion-scale object caching အတွက် 128 / 256 bit ကို use လုပ်ရန် recommend လုပ်သည်။

`ihash` သည် compile-time const generics ဖြင့် upper-half rounds ကို trim လုပ်ပြီး၊ short digest call များတွင် extra round overhead သက်မဲ့ ဖြစ်သည်။

### ပလက်ဖောင်းဖြတ်ကျော် တူညီမှုနှင့် လည်ပတ်ရေး ပတ်ဝန်းကျင်

| မော်ဂျူး | ပလက်ဖွတ်ကြား တူညီမှု                   | နာရီကိရိယာ AES မရှိပါက ပြန်လည်ရောက်ရှိမှု | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash    | နာရီကိရိယာ / ဆော့ဖ်ဝဲအစီအစဉ် / စကေလာ   | ပံ့ပိုးသည်                                | ပံ့ပိုးသည်   |
| gxhash   | အဓိ version နာရီကိရိယာအချင်းချင်း တူညီ | ကွန်ပိုင်းလ် မအောင်မြင်                   | ပံ့ပိုးသည်   |
| lanehash | ပလက်ဖွတ်ကြား တူညီသည်                   | ပံ့ပိုးသည်                                | ပံ့ပိုးသည်   |
| xxh3     | ပလက်ဖွတ်ကြား တူညီသည်                   | ပံ့ပိုးသည်                                | ပံ့ပိုးသည်   |
| foldhash | အာမခံမည်မဟုတ်                          | ပံ့ပိုးသည်                                | ပံ့ပိုးသည်   |
| ahash    | အာမခံမည်မဟုတ်                          | ပံ့ပိုးသည်                                | ပံ့ပိုးသည်   |
| fxhash   | အာမခံမည်မဟုတ်                          | ပံ့ပိုးသည်                                | ပံ့ပိုးသည်   |

`foldhash`၊ `ahash` နှင့် `fxhash` သည် single-process in-memory hash tables အတွက် designed ဖြစ်ပြီး၊ cross-architecture digest equivalence ကို guarantee မလုပ်ပါ။ Persistent index verification နှင့် cross-platform cache sharding အတွက် cross-platform bit-level consistency လိုအပ်သည်။

### အနေအထား အရွယ်အစားနှင့် hash table ကုန်ကျစရိတ်

အောက်ပါသည် 64-bit target အောက်ရှိ library တစ်ခုစီ၏ streaming hasher နှင့် table seed state struct အရွယ်အစားများ ဖြစ်သည် (ယူနစ်။ byte။ `ahash` ဆော့ဖ်ဝဲ အရန်လမ်းကြောင်းတွင် streaming state သည် 32 byte၊ `x86_64` ဟာ့ဒ်ဝဲ AES ဖွင့်ထားချိန်တွင် 48 byte။ `xxh3` စိတ်ကြိုက် seed/key အသုံးပြုချိန်တွင် constructor နှင့် streaming state သည် 216 နှင့် 576 byte အသီးသီး မြင့်တက်သည်)။

| မော်ဂျူး | စီးဆင်းအခြေအနေ | ဇယာဘီယပ်အခြေအနေ |
| -------- | -------: | ---------: |
| ihash    |              8 |               8 |
| gxhash   |             16 |              16 |
| lanehash |             48 |              24 |
| xxh3     |            384 |               0 |
| foldhash |             48 |               8 |
| ahash    |             32 |              32 |
| fxhash   |              8 |               0 |
| std      |             72 |              16 |

`IBuildHasher` နှင့် `IHasher` သည် 8 byte သာ occupy လုပ်ပြီး၊ massive small tables များကို maintain လုပ်ရာတွင် metadata memory footprint ပိုနည်းကာ၊ hot path သည် single 64-bit general-purpose register ထဲတွင် directly hold လုပ်နိုင်သည်။

${ ./bench/quality.md }

## ဒီဇိုင်း နိယာမ

`ihash` သည် [gxhash](https://docs.rs/gxhash) ၏ single-instruction AES round function diffusion၊ [lanehash](https://crates.io/crates/lanehash) ၏ multi-lane parallel striping နှင့် [foldhash](https://docs.rs/foldhash) ၏ single-register state folding တို့ကို combine လုပ်ထားပြီး၊ input 16 bytes တိုင်းအတွက် AES state transformation အနည်းဆုံး ၁ round pass လုပ်ရမည့် guarantee ဖြစ်သည်။

Compile-time တွင် fixed master seed ကို `SplitMix64` ဖြင့် process လုပ်ပြီး၊ all round constants နှင့် 16-lane initial keys များကို 64-byte aligned read-only constant table `TBL` တွင် package လုပ်ထားသည်။ Seedless fast path အတွက်၊ `TBL` တွင် `sv0 = F(fin_li[6])` နှင့် pre-XORed keys `lane_sv0_li[i] = lane_li[i] ^ sv0` များကို pre-expand လုပ်ထားပြီး၊ call တိုင်းအတွက် seed expansion ကို eliminate လုပ်ထားသည်။

အောက်ပါတွင် `F(x) = MixColumns(ShiftRows(SubBytes(x)))` ကို full keyless AES round ဖြင့် သတ်မှတ်ပြီး၊ `FL(x) = ShiftRows(SubBytes(x)))` ကို column mixing မပါသော final round AES ဖြင့် သတ်မှတ်ကာ၊ `+` ကို two 64-bit channels ၏ wrapping vector addition `u64x2::wrapping_add` အဖြစ် သတ်မှတ်ပြီး၊ four-lane broadcast length key ကို `lk = [len32; 4]` ဟု သတ်မှတ်သည် (`> 2048 B` ဖြစ်ပါက upper 32 bits ကို `(len as u32) ^ ((len >> 32) as u32)` အဖြစ် fold လုပ်သည်)။

### Tiered Absorption

| အလျားအဆင့်     | တစ်ပြိုင်နက်လမ်းကြောင်းအရေအတွက် | စုပ်ယူခြင်းနှင့် ရောနှောသည့် ဖွဲ့စည်းပုံ                                                                                                                                                                                                                                                                                                                                                                                                          |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |                               1 | `16 B` တစ်ခလုတ်အစီအစဉ်ဖြင့် ချီတင်ခြင်း၊ `8..=15 B` ခေါင်းနှင့်နောက်ပိုင်း 8B နှစ်ခု၊ `4..=7 B` ခေါင်းနှင့်နောက်ပိုင်း 4B နှစ်ခု၊ `1..=3 B` နမူနာသိမ်းခြင်း `[0, len >> 1, len - 1]`၊ `0 B` သုညဝက်တာယာရယူခြင်း။ ဘီယပ်ရှိပါက ဦးစွာ `sv = F([seed, seed] ^ c)` ဖြန့်ဖြူးပြီး၊ `u = F(F(b ^ sv) ^ lk)` တွက်ချက်၊ ထို့နောက် ပြန်လည်စီးဆင်းအထွက် `lo = F(u) + u`                                                                                       |
| `17..=32 B`    |                               2 | လမ်းကြောင်းနှစ်ခု တစ်ပြိုင်နက်ဖြင့် ခေါင်းနှင့်နောက်ပိုင်း 16B ကို စုပ်ယူပြီး `a = F(b0 ^ k0)` နှင့် `c = F(b1 ^ k1)` ရရှိ၊ လမ်းကြောင်း 0 သည် ဦးစွာ `lk` ကို ရောနှောပြီး `F` တစ်ခလုံးအသက်သာက လမ်းကြောင်း 1 နှင့် ပေါင်းစည်းခြင်း - `u = F(F(a ^ lk) ^ c)`၊ ပြန်လည်စီးဆင်းအထွက် `lo = F(u) + u`                                                                                                                                                    |
| `33..=64 B`    |                               4 | လမ်းကြောင်းလေးခု တစ်ပြိုင်နက်ဖြင့် ခေါင်းနှင့်နောက်ပိုင်း 32B အသီးသီး (`[ptr, ptr+16, end-32, end-16]`) ကို စုပ်ယူပြီး `l_i = F(b_i ^ key_i)` ရရှိ၊ 4 လမ်းကြောင်း မတူညီသော အဆုံးသတ်သူသို့ ကူးပြောင်းခြင်း                                                                                                                                                                                                                                         |
| `65..=128 B`   |                               4 | ပထမခလုံးတွင် လမ်းကြောင်းလေးခုဖြင့် ရှိ 64B `head[0..4]` ကို စုပ်ယူ၊ ဒုတိယခလုံးတွင် လမ်းကြောင်း `i` သည် တူညီသော နေရာ `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) ကို ဝင်ရောက်မှုအဖြစ်သုံးပြီး `F` တစ်ခလုံး စုပ်ယူခြင်း၊ အပေါ်ပေါက် AES ခလုံးမလိုဘဲ ရှေးရိုးလမ်းကြောင်းနှင့် တစ်နေရာတည်းနေသော ခြယ်ကွဲမှုကို ဖျက်ရှင်းခြင်း                                                                                                                      |
| `129..=512 B`  |                               4 | `129..=192 B` သည် လမ်းကြောင်း 3 ချက်ဖြင့် လျင်မြန်သောလမ်းကြောင်းကို ချဉ်းကပ်။ ကျန်သည်များကို 64B လမ်းကြောင်းဖြင့် ရောင်းအသက်နှင့် တစ်ဝက်အကျယ်နေရာပြောင်း `i ^ 2` ကို စုပ်ယူခြင်း၊ နောက်ပိုင်းကို `end - 128` နှင့် `end - 64` ကို ပြုလုပ်ပြီး ပေါင်းစည်းခြင်း                                                                                                                                                                                     |
| `513..=2048 B` |                               8 | 128B ကို အဆင့်အဖြစ်၊ 64B ကို တစ်ဝက်အုပ်စုအဖြစ် ရောင်းအသက်ဖြင့် စုပ်ယူခြင်း၊ နောက်ပိုင်းကို `end - 128` တွင် 32B နေရာပြောင်း `i ^ 2` ကို လုပ်ဆောင်ခြင်း၊ `p_i = F(A_i) ^ A_{i+4}` (`A_i` သည် လမ်းကြောင်းတစ်ခုစီ၏ စုပ်ယူပြီးအခြေအနေ) ဖြင့် 4 လမ်းကြောင်းသို့ ပေါင်းစည်းခြင်း                                                                                                                                                                        |
| `> 2048 B`     |                              16 | 256B လမ်းကြောင်းဖြင့် တစ်ဝက်အုပ်စုပြောင်း (`lo`/`hi` နေရာပြောင်းခြင်း) နှင့် ရောင်းအသက် စုပ်ယူမှုကို တစ်စိမ်းခြင်းဖြင့် လုပ်ဆောင်ပြီး အမြဲတမ်း လိပ်စာတိုးများသောအရည်အသွေးဖြင့် ပါဏာဝတ်ခြင်း။ `x86` / `x86_64` သည် `> 32 KiB` တွင် 768..1152 B ကို ဦးစွာ L1 cache ပြန်လည်ရရှိမှု။ နောက်ပိုင်း `end - 256` တွင် အုပ်စုပြောင်း စုပ်ယူပြီး နှစ်အဆင့် ပေါင်းစည်းခြင်း (`m_i = F(A_i) ^ A_{i+8}`၊ ထို့နောက် `p_i = F(m_i) ^ m_{i+4}`) 4 လမ်းကြောင်းသို့ |

### Asymmetric finalization နှင့် high-bit derivation

လမ်းကြောင်း 4 state `[l0, l1, l2, l3]` သည် asymmetric finalizer သို့ ဝင်ရောက်ပြီး isomorphic column linear elimination နှင့် truncation discriminator များကို ဖြေရှင်းအောင်ပြုလုပ်သည်။

1. channel 0 သည် column mixing မပါသော final round ကို လုပ်ဆောင်ပြီး channel 2 နှင့် XOR ပြုလုပ်သည်။ `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` တွင် `aese` တစ်ခုတည်းဖြင့် `aesmc` ကို ကျော်ဖြတ်ပြီး၊ `x86` တွင် `aesenclast` တစ်ခုတည်း)။
2. Lane 1 goes through one `F` round then does 64-bit vector addition with lane 3၊ followed by byte-interleaving upper/lower halves: `q1 = zip_u8(F(l1) + l3)`၊ column alignment and XOR cancellation ကို break လုပ်သည်။
3. dual branch နှစ်ခုကို ပေါင်းစပ်ပြီး arithmetic Davies-Meyer feedforward မှတစ်ဆင့် low 128 bits ကို ထွက်လွှတ်သည်။ `s = F(q0) ^ q1`၊ `u = F(s)`၊ `lo = F(u) + u`။

256-bit upper half `hi` is conditionally enabled via compile-time const generic `const HI: bool` (`hash32` / `hash64` / `hash128` have zero compile-time overhead pruning)၊ `lo`၊ mixing state `mix` (4-lane finalization takes `q1`၊ `0..=16 B` takes `sv`၊ `17..=32 B` takes lane 1 output `c`)၊ length key `lk` နှင့် finalization constants မှ 3 cascaded AES rounds ဖြင့် derive လုပ်သည်: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`။

### Extended output နှင့် stream cipher

`hash_xof` နှင့် `Stream` သည် `hash256` output ၏ 32 bytes ကို root node `root` အဖြစ် use လုပ်သည်။

- Offset `0..32` တွင် `root` ၏ corresponding slice ကို direct copy သို့မဟုတ် XOR လုပ်သဖြင့် `hash32` / `hash64` / `hash128` / `hash256` နှင့် bit-level prefix consistency ကို guarantee လုပ်သည်။
- byte 32 မှစ၍ 16-byte block အလိုက် ရိုးရှင်းသော AES-CTR 3 round ကို လည်ပတ်သည်။ block နံပါတ် `blk = (pos - 32) / 16` ဖြင့် counter `(blk, blk.wrapping_mul(M_CTR))` ကို တည်ဆောက်ပြီး `root` နှင့် stream constant မှ round key 3 စုံ `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`、`rk1 = root[16..32] ^ STREAM_FIN`、`rk2 = root[0..16] ^ STREAM_KEY` ကို ဆင်းသက်စေကာ `F` 2 ပတ်နှင့် `FL` 1 ပတ် ပြီးနောက် နောက်ဆုံး `rk0` ဖြင့် XOR လုပ်ပြီး output ထုတ်သည်။
- ဟာ့ဒ်ဝဲးလမ်းကြောင်းသည် 8-way 128-bit (`aarch64` NEON / `x86_64` AES-NI)၊ 4-way 128-bit (32-bit `x86`) သို့မဟုတ် 4-way wide vector (`VAES256` တစ်ကြိမ်လျှင် block 8 ခု၊ `VAES512` တစ်ကြိမ်လျှင် block 16 ခု) ဖြင့် parallel တွက်ချက်ပြီး မည်သည့် offset jump ကိုမဆို တိုက်ရိုက်ပံ့ပိုးသည်။

### Hardware adaptation နှင့် software fallback

- Dual-semantics AES fusion: compile-time `AesMode` ဖြင့် `PreXor` (`aarch64` native `aese + aesmc` macro fusion and scalar T-table) နှင့် `PostXor` (`x86` / `x86_64` native `aesenc` / `aesenclast`) XOR fusion ordering ကို distinguish လုပ်ထားပြီး၊ hot loop တွင် extra XOR instructions မပါဝင်ပါ။
- Static inlining & runtime dispatch: `std` အောက်တွင် `AVX-512F + VAES`၊ `AVX2 + VAES`၊ `AVX + AES`၊ `SSE2 + AES`၊ `ARMv8 AES + NEON` သို့မဟုတ် scalar T-table သို့ as needed dispatch လုပ်သည်; `x86` / `x86_64` compile-time `+aes,+sse2` enable လုပ်ထားပါက `0..=128 B` သည် directly inline ဖြစ်ပြီး၊ `> 128 B` သည် runtime detection ဖြင့် wider backends သို့ auto-upgrade ဖြစ်သည်။
- Pure software vector ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu))：`<= 128 B` မှာ 64-byte aligned 4×1 KiB scalar T-table ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) ကိုသုံးပြီး၊ `129..=2048 B` မှာ 4 / 8-way striped chunking ကိုသုံးပြီး၊ `> 2048 B` မှာ batch ละ 32 groups double stripe လုပ်ကာ 4 sets of 64B state slices ကို in-place rotate လုပ်ပြီး 16-way state ကို advance လုပ်သည် (register overflow ကို prevent လုပ်ရန်)၊ `>= 64 B` streaming output မှာ 4 blocks parallel 3-round SIMD CTR ကိုသုံးသည်။ [fearless_simd](https://docs.rs/fearless_simd) အပေါ်အခြေခံ၍ zero platform conditional compilation dispatch ဖြစ်ပြီး၊ wide-byte lookup backend (NEON `TBL4`၊ AVX-512၊ WASM) မှာ full-table S-box ကိုသုံးပြီး၊ AVX2 / SSE4.2 မှာ `GF((2^4)^2)` composite domain tower lookup ကိုသုံးသည်၊ hardware byte shuffle မရှိချိန်တွင် scalar T-table သို့ auto-fallback လုပ်ပြီး၊ outcome တွင်း bit-wise အတူတကွဖြစ်သည်။

### Hash table state နှင့် seed isolation

`IHasher` သည် streaming state ကို single 8-byte `u64` အဖြစ် compress လုပ်သည်: fixed-size integers နှင့် `0..=64 B` slice writes သည် 64×64→128-bit folding multiplication fast path ကို use လုပ်ပြီး၊ `> 64 B` slice writes သည် main AES 64-bit path သို့ fallback လုပ်သည် (128-bit output `finish_u128` သည် state အပေါ် extra folding multiplication တစ်ကြိမ် ပြုလုပ်၍ upper 64 bits ကို generate လုပ်သည်)။

`std` ကို enable လုပ်ထားချိန်တွင်၊ `IBuildHasher::default()` သည် thread-local `RandomState` မှ initialize လုပ်ထားသော seed slot မှနေ lock-free golden ratio stepping ကို run လုပ်ပြီး fold လုပ်ကာ table ละ independent seed ကို derive လုပ်သည်၊ 8-byte state size ကို preserve လုပ်ထားရင်း cross-key/cross-table hash flooding ကို resist လုပ်သည် (control test ကို [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs) တွင်ကြည့်ရှုနိုင်သည်)။

${ ./bench/detail.md }
