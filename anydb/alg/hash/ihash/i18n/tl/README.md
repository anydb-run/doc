# ihash

Cross-platform na non-cryptographic hash library na batay sa AES round function, na sumusuporta sa extended output at addressable stream cipher.

Sa pagsukat sa 6 na host na `x86_64` at `aarch64`, ang throughput ng full-length slice ay nasa unang lugar sa 16 algorithm na sinusukat, ang `HashMap` naman ay nasa unang lugar sa mga algorithm na pumasa sa pagsusukat ng kalidad, at ang 32 / 64 / 128 / 256-bit ay lahat ay walang iisang pagkakamali sa 20 statistical quality test ng [smhasher3](https://crates.io/crates/smhasher3) (hindi para sa cryptographic purpose, walang cryptographic collision-resistance guarantee).

Ang mga general-purpose non-cryptographic hash ay kadalasang nahaharap sa dalawang uri ng engineering trade-off:

- Mga implementasyon na nakatuon lamang sa bilis ng hash table, na hindi pinangakulangan ang consistency ng resulta sa iba't ibang architecture.
- Mga implementasyon na nakatuon lamang sa hardware instruction set, na hindi ma-compile sa WebAssembly o sa environment na walang AES extension.

Nagbibigay ang `ihash` ng 32 / 64 / 128 / 256-bit na prefix-consistent digest, streaming keystream na anumang haba, at 8-byte na estado ng hash table.

Ang output ay bit-exact sa pagitan ng `x86_64`, `x86`, `aarch64`, built-in scalar T-table fallback ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)), at purong CPU software vector ([fearless_simd](https://docs.rs/fearless_simd)). Sinusuportahan nito ang `#![no_std]` at C ABI export.

${ ./bench/overview.md }

## Paggamit

Ang kumpletong sample code ay nasa [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); ang command para patakbuhin ay:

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

  // Explicit seed API lives under `ihash::seed`.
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

  // Stateful Hasher at standard-style na HashMap / HashSet.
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

  // Opsyonal na pure-CPU SIMD fallback (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Mga Setting ng Kompilasyon

Inirerekomendar ang pagpapagana ng hardware AES at pangunahing SIMD na mga katangian sa `.cargo/config.toml` sa ugat na direktoryo ng proyekto o workspace:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Bakit kailangan i-enable?

- Ang Rust ay default na nagko-compile lamang sa lowest common instruction baseline; kapag hindi naka-enable ang `+aes`, ang hardware AES ay kailangan ng runtime function pointer table dispatch, at hindi ma-inline ng compiler sa `HashMap` probe loop at sa `<= 128 B` short key call site.
- Pagkatapos i-enable, ang `0..=128 B` ay direktang ma-inline nang cross-crates bilang native AES instructions; kapag naka-enable ang `std`, ang `x86_64` ay sa `> 128 B` ay patuloy na auto-upgrade via runtime detection papuntang `AVX + AES`, `AVX2 + VAES` o `AVX-512F + VAES`.
- Hardware adoption: Ang Intel Westmere (2010), AMD Bulldozer (2011) at ang mga `x86_64` pagkatapos nito, at ang mainstream na server at desktop/mobile `aarch64` processors ay lahat ay may native hardware AES。
- Hindi may hardware AES: kapag inilangot ang `rustflags`, awtomatikong papuntang built-in scalar T-table fallback; ang `RISC-V` at `WebAssembly` ay walang kailangang extra configuration; kung kailangan ng pure CPU software vector acceleration, i-enable ang feature `cpu` at tatawagin ang `ihash::cpu`.

## Interface

### Seedless Default Interface

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; kapag naka-enable ang `std`, ipinapatupad nito ang `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, na nag-iimplement ng `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (per-thread na random na independent na seed sa `std`, fallback seed na `0` sa `no_std`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (kapag naka-enable ang `std`, ibinibigay ito batay sa `hashbrown`; sinusuportahan ang `new()` at `with_capacity(cap)`)

### Explicit Seed Module

Kapag naipasa ang fixed na `u64` seed, tatawagin ang korresponding na function sa ilalim ng `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (nagmula sa `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (ang huling dalawa ay nangangailangan ng `std`)

### Pure Software Fallback at C Interface

- `ihash::cpu` (kailangan ng feature `cpu`): nagsasalamin ng lahat ng function ng root module, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (kailangan ng `std`, ginagamit ang shared `HashMapExt` / `HashSetExt` ng root module) at `cpu::seed` submodule, at nagbibigay ng `*_with_level`, `with_level` at `from_root_with_level` entry point na may specified na `fearless_simd::Level` para sa free functions, `Stream`, `IHasher`, `IBuildHasher` at seeded collection constructors.
- `ihash::c` (nangangailangan ng feature na `c`): nag-e-export ng mga C ABI symbol na tumutugma sa header file na [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream`, at ang kaukulang `*_seed` entry point). Maaaring mag-build ng static library gamit ang `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Feature Flags

- `std` (naka-enable nang default): nag-e-enable ng `HashMap` / `HashSet`, runtime instruction set dispatch, `std::io::Read` at per-thread random hash table seed. Kapag isara, nasa `#![no_std]` environment.
- `cpu`: pinagagamitan ang `ihash::cpu` na pure software AES + SIMD fallback implementation.
- `c`: inilalabas ang stable na C ABI symbols ng `ihash::c`.

## Extended Output at Addressable Stream

### Prefix Consistency at Random Access

Ang tradisyonal na hash ay nagbabalik lamang ng fixed-length integer; kapag kailangan ng mas maraming pseudo-random na bytes, madalas kailangan ng salt at recompute. Pinalalawak ng `ihash` ang output sa arbitrary-length na byte stream:

- Bit-identical ang prefix: ang `hash32`, `hash64`, `hash128`, `hash256` ay bawat isa ay bit-identical sa unang 4, 8, 16, 32 bytes ng `hash_xof` at `Stream` output; ang multi-width digest ng iisang input ay maaaring i-extract sa isang pass nang walang recompute.
- Constant-time na pag-seek: ang `Stream::seek(pos)` ay direkta sa block number na nagkukuha ng keystream sa anumang byte offset o in-place na XOR decrypt, nang hindi na.Sequential na ginagawa ang mga nagpapatuloy na byte bago.

### mga Use Case

- Isang digest para sa multiple parameter sets: isang `hash256` computation o pagbabasa ng `hash_xof`, pagsasagat ng multiple bloom filter index sets, weight tables o initialization vectors.
- Sharded stream confusion at concurrent reads: multiple threads na naghihigante ng iisang 256-bit root node, `seek` sa kanilang sariling offset, at parallel na `xor_keystream`.
- Deterministic stress testing at corpus generation: via `Stream`, stream-generate ng GB-scale na reproducible pseudo-random payload, nang walang pre-allocation ng buong block ng memory.

Ang `Stream` ay para sa high-speed non-cryptographic stream confusion; kapag kailangan ng cryptographic confidentiality at attack-resistance guarantee, dapat gamitin ang standard cryptographic suite.

## Comparison

Sa pagpili, bukod sa throughput, kailangan ding suriin ang output bit width, cross-platform consistency, at laki ng struct.

### Output Bit Width at Streaming Extension

| Algoritmo | Lahi ng output      | Palawak na output    | Random access sa output stream |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256 | Sinusuportahan       | Sinusuportahan                 |
| gxhash    | 32 / 64 / 128       | Hindi sinusuportahan | Hindi sinusuportahan           |
| lanehash  | 64 / 128            | Hindi sinusuportahan | Hindi sinusuportahan           |
| xxh3      | 64 / 128            | Hindi sinusuportahan | Hindi sinusuportahan           |
| foldhash  | 64                  | Hindi sinusuportahan | Hindi sinusuportahan           |
| ahash     | 64                  | Hindi sinusuportahan | Hindi sinusuportahan           |
| fxhash    | 32 / 64             | Hindi sinusuportahan | Hindi sinusuportahan           |

Ang 32 / 64 bit ay angkop para sa in-memory hash table at shard modulo; para sa persistent content addressing, content chunk deduplication o billion-scale object cache, inirerekomenda ang 128 / 256 bit.

Ang `ihash` ay gumagamit ng compile-time constant generic upang putulin ang upper-half rounds, zero extra round overhead sa short digest calls.

### Cross-platform Consistency at Runtime Environment

| Algoritmo | Konsistenteng cross-platform                      | Walang hardware AES fallback | `#![no_std]`   |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Hardware / Software / Scalar                      | Sinusuportahan               | Sinusuportahan |
| gxhash    | Konsistente sa parehong major version ng hardware | Nabigo ang compilation       | Sinusuportahan |
| lanehash  | Konsistenteng cross-platform                      | Sinusuportahan               | Sinusuportahan |
| xxh3      | Konsistenteng cross-platform                      | Sinusuportahan               | Sinusuportahan |
| foldhash  | Hindi tinatantia                                  | Sinusuportahan               | Sinusuportahan |
| ahash     | Hindi tinatantia                                  | Sinusuportahan               | Sinusuportahan |
| fxhash    | Hindi tinatantia                                  | Sinusuportahan               | Sinusuportahan |

Ang `foldhash`, `ahash` at `fxhash` ay para sa single-process in-memory hash table, hindi ginagawang guarantee ang cross-architecture digest equality; ang persistent index verification at cross-platform cache sharding ay kailangan ng cross-platform bit-identical.

### State Size at Hash Table Overhead

Nasa ibaba ang struct size ng streaming hasher at table seed state ng bawat library sa 64-bit target (unit: bytes; ang `ahash` sa soft fallback ay 32 bytes ang streaming state, 48 bytes kapag enabled ang `x86_64` hardware AES; ang `xxh3` sa custom seed/key ay 216 at 576 bytes ang constructor at streaming state):

| Algoritmo | Estado ng streaming | Estado ng table seed |
| -------- | -------: | ---------: |
| ihash     |                   8 |                    8 |
| gxhash    |                  16 |                   16 |
| lanehash  |                  48 |                   24 |
| xxh3      |                 384 |                    0 |
| foldhash  |                  48 |                    8 |
| ahash     |                  32 |                   32 |
| fxhash    |                   8 |                    0 |
| std       |                  72 |                   16 |

Ang `IBuildHasher` at `IHasher` ay bawat isa ay 8 bytes lamang, mas mababa ang metadata memory footprint kapag maraming maliit na table, at ang hot path ay direkta na puwedeng manatili sa iisang 64-bit general-purpose register.

${ ./bench/quality.md }

## Mga Prinsipyo ng Disenyo

Pinagsasama ng `ihash` ang single-instruction AES round function diffusion ng [gxhash](https://docs.rs/gxhash), ang multi-lane parallel strip ng [lanehash](https://crates.io/crates/lanehash) at single-register state folding ng [foldhash](https://docs.rs/foldhash), upang tiyakin na bawat 16 bytes na input ay kahit isang AES state transformation na rin.

Sa compile-time, gamit ang fixed master seed via `SplitMix64` na naggagawa ng lahat ng round constants at 16-lane initial keys na napaksa sa 64-byte aligned na read-only constant table `TBL`; para sa seedless fast path, ang `TBL` ay pre-expanded na ang `sv0 = F(fin_li[6])` at pre-XOR key na `lane_sv0_li[i] = lane_li[i] ^ sv0`, upang maiwasan ang seed expansion bawat tawag.

Sa sumunod, ang `F(x) = MixColumns(ShiftRows(SubBytes(x)))` ay kumakatawan sa buong keyless na AES round, ang `FL(x) = ShiftRows(SubBytes(x))` ay kumakatawan sa last round na walang column mixing, ang `+` ay kumakatawan sa wrapping vector addition ng dalawang 64-bit channel (`u64x2::wrapping_add`), at ang four-lane broadcast length key ay `lk = [len32; 4]` (sa `> 2048 B`, ang upper 32 bits ay folded sa `(len as u32) ^ ((len >> 32) as u32)`).

### Tiered Absorption

| Saklaw ng haba | Bilang ng parallel lane | Istruktura ng absorb at mix                                                                                                                                                                                                                                                                                                                                                                |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |                       1 | Buong block load ng `16 B`, double 8B sa simula at dulo para sa `8..=15 B`, double 4B sa simula at dulo para sa `4..=7 B`, sampling ng `[0, len >> 1, len - 1]` para sa `1..=3 B`, zero vector para sa `0 B`; kung may seed, unang i-expand `sv = F([seed, seed] ^ c)`, i-compute `u = F(F(b ^ sv) ^ lk)`, pagkatapos feed-forward output `lo = F(u) + u`                                  |
| `17..=32 B`    |                       2 | Dalawang parallel lane na nagsasabsorb ng unang at huling 16B upang makamahan `a = F(b0 ^ k0)` at `c = F(b1 ^ k1)`, ang lane 0 ay muna nang mag-mix ng `lk` at pagkatapos ng isang round ng `F` ay i-merge sa lane 1: `u = F(F(a ^ lk) ^ c)`, feed-forward output `lo = F(u) + u`                                                                                                          |
| `33..=64 B`    |                       4 | Apat na parallel lane na nagsasabsorb ng unang at huling 32B bawat isa (`[ptr, ptr+16, end-32, end-16]`) upang makamahan `l_i = F(b_i ^ key_i)`, pumasok sa 4-lane asymmetric finalizer                                                                                                                                                                                                    |
| `65..=128 B`   |                       4 | Unang round: apat na lane na nagsasabsorb ng unang 64B `head[0..4]`, pangalawang round: ang lane `i` ay gumagamit ng symmetric slot `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) bilang input upang i-absorb ng isang round ng `F`, zero additional AES rounds na nag-e-eliminate ng sparse keys at overlapping byte differential cancellation                                          |
| `129..=512 B`  |                       4 | `129..=192 B` ay gumagamit ng 3-stripe fast path; ang natitira ay nagsasabsorb sa 64B stripe na naka-alternate ng forward order at half-width slot swap `i ^ 2`, pagkatapos ng tail segment processing ng `end - 128` at `end - 64` ay i-merge                                                                                                                                             |
| `513..=2048 B` |                       8 | Gumagamit ng 128B stride, 64B alternating half-group absorb, tail segment sa `end - 128` na may 32B slot swap `i ^ 2`, i-merge pababa sa 4 lane ayon sa `p_i = F(A_i) ^ A_{i+4}` (`A_i` ang state pagkatapos ng absorption ng bawat lane)                                                                                                                                                  |
| `> 2048 B`     |                      16 | Naka-alternate ng cross-group (`lo`/`hi` swapped half-group) at forward order absorption sa 256B stripe, palaging nagre-read sa ascending address order; `x86` / `x86_64` ay nagp prefetch ng 768..1152 B sa L1 cache ahead sa `> 32 KiB`; tail segment `end - 256` group-swap absorb pagkatapos two-level fold (`m_i = F(A_i) ^ A_{i+8}`, then `p_i = F(m_i) ^ m_{i+4}`) pababa sa 4 lane |

### Asymmetric Finalization at Upper-Half Derivation

Ang 4-lane state na `[l0, l1, l2, l3]` ay pumasok sa asymmetric finalizer upang tanggalin ang isomorphic column linear cancellation at truncation distinguisher:

1. Channel 0 ay gumaganap ng column-mixing-less last round at XOR sa channel 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` single `aese` na walang `aesmc`, `x86` single `aesenclast`).
2. Channel 1 ay pagkatapos ng isang `F`, ginagawa ang 64-bit vector addition sa channel 3 tapos byte-interleave ang upper-lower half: `q1 = zip_u8(F(l1) + l3)`, upang i-scatter ang column alignment at XOR cancellation.
3. Pinagsama ang dalawang branch at arithmetic Davies-Meyer feed-forward output ng lower 128 bits: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Ang 256-bit upper half na `hi` ay via compile-time constant generic `const HI: bool` na i-on kung kailangan lang (`hash32` / `hash64` / `hash128` ay zero-overhead compile-time pruning), na inihahambing mula `lo`, mixed state `mix` (4-lane finalization ay `q1`, `0..=16 B` ay `sv`, `17..=32 B` ay lane 1 output na `c`), length key `lk` at finalization constants via 3 sequential AES rounds: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Extended Output at Stream Cipher

Ang `hash_xof` at `Stream` ay gumagamit ng 32 bytes ng `hash256` output bilang root node na `root`:

- Ang offset na `0..32` ay direkta na kopya o XOR sa korresponding slice ng `root`, upang tiyakin ang bit-identical prefix consistency sa `hash32` / `hash64` / `hash128` / `hash256`.
- Mula sa byte 32 pabago, 3 round na simplified AES-CTR ang tumatakbo bawat 16-byte block: ang block number `blk = (pos - 32) / 16` ay bumubuo ng counter `(blk, blk.wrapping_mul(M_CTR))`; galing sa `root` at stream constants, hinango ang 3 set ng round key na `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, at `rk2 = root[0..16] ^ STREAM_KEY`; pagkatapos ng 2 round ng `F` at 1 round ng `FL`, ang final XOR na `rk0` ang output.
- Ang hardware path ay nagpapa-parallel sa 8-lane na 128-bit (`aarch64` NEON / `x86_64` AES-NI), 4-lane na 128-bit (32-bit `x86`), o 4-lane na wide vector (`VAES256` na 8 block bawat pass, `VAES512` na 16 block bawat pass), at direktang sumusuporta sa arbitrary offset jumping.

### Hardware Adaptation at Software Fallback

- Bi-semantic na AES fusion: sa compile-time, sa pamamagitan ng `AesMode` ay pinapanaguti ang `PreXor` (`aarch64` native `aese + aesmc` macro fusion at scalar T-table) at `PostXor` (`x86` / `x86_64` native `aesenc` / `aesenclast`) XOR fusion order, walang extra XOR instruction sa hot loop.
- Static inlining at runtime dispatch: sa `std`, on-demand dispatch papuntang `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` o scalar T-table; `x86` / `x86_64` kapag naka-enable ng `+aes,+sse2` sa compile-time, ang `0..=128 B` ay direkta na inline, ang `> 128 B` ay runtime detection na auto-upgrade sa mas malawak na backend.
- Purong software vector ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): para sa `<= 128 B`, gumagamit ng 64-byte aligned na 4×1 KiB scalar T-table ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); para sa `129..=2048 B`, 4/8-way striped chunking; para sa `> 2048 B`, sa bawat batch ng 32 grupo, in-place rotation ng 4 na 64B state slice gamit ang dual-stripe upang ipatuloy ang 16-way state at maiwasan ang register overflow; para sa `>= 64 B` streaming output, 4-block parallel na 3-round SIMD CTR. Batay sa [fearless_simd](https://docs.rs/fearless_simd), zero platform conditional compilation dispatch: ang wide-byte lookup table backend (NEON `TBL4`, AVX-512, WASM) ay gumagamit ng full-table S-box; ang AVX2/SSE4.2 ay gumagamit ng tower-style lookup sa composite field na `GF((2^4)^2)`; kapag walang hardware byte shuffle, awtomatikong babalik sa scalar T-table, at bit-exact ang resulta.

### Hash Table State at Seed Isolation

Ang `IHasher` ay inihahambing ang stream state sa isang 8-byte na `u64`: ang fixed-length integer at `0..=64 B` slice write ay 64x64->128 bit folding multiplication fast path, ang `> 64 B` slice write ay fallback sa main AES 64-bit path (128-bit output na `finish_u128` ay isang pa-folding multiplication sa state para sa upper 64 bits).

Kapag naka-enable ang `std`, ang `IBuildHasher::default()` ay nagsasagawa ng lock-free golden-ratio stepping mula sa seed slot na in-initialize ng thread-local `RandomState`, at pagkatapos ay nagfa-fold upang magderiba ng hiwalay na seed para sa bawat table. Habang pinapanatili ang 8-byte state size, pinoprotektahan nito laban sa cross-key/cross-table hash flood (tingnan ang [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs) para sa comparison test).

${ ./bench/detail.md }
