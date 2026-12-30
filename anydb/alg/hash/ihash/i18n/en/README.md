# ihash

A cross-platform non-cryptographic hash library built on the AES round function, with extendable output and addressable stream-cipher support.

In real-world benchmarks across 6 `x86_64` and `aarch64` hosts, full-length slice throughput ranks first among the 16 algorithms tested, and `HashMap` ranks first among algorithms that passed quality verification. All 32 / 64 / 128 / 256-bit variants pass all 20 statistical quality tests in [smhasher3](https://crates.io/crates/smhasher3) with zero failures (non-cryptographic use; no cryptographic collision-resistance guarantees are provided).

General-purpose non-cryptographic hashes often face two kinds of engineering trade-offs:

- Implementations that only pursue hash-table speed do not guarantee cross-architecture result consistency.
- Implementations targeting hardware instruction sets only cannot compile under WebAssembly or in environments without AES extensions.

`ihash` provides 32 / 64 / 128 / 256-bit prefix-consistent digests, arbitrary-length streaming keystreams, and an 8-byte hash table state.

Output is bitwise-equivalent across `x86_64`, `x86`, `aarch64`, built-in scalar T-table fallback ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)), and pure-CPU software vectors ([fearless_simd](https://docs.rs/fearless_simd)); supports `#![no_std]` and C ABI export.

${ ./bench/overview.md }

## Usage

See [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs) for complete example code; the run command is:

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

  // Stateful Hasher and standard-style HashMap / HashSet.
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

  // Optional pure-CPU SIMD fallback (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Build Configuration

It is recommended to enable hardware AES and base SIMD features in `.cargo/config.toml` at the project or workspace root:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Why is it necessary to enable?

- Rust compiles to the lowest common instruction baseline by default; without `+aes`, hardware AES must be dispatched through a runtime function-pointer table, and the compiler cannot inline it into `HashMap` probe loops or `<= 128 B` short-key call sites.
- Once enabled, `0..=128 B` inputs can be directly inlined as native AES instructions across crate boundaries; with `std` enabled, `x86_64` automatically upgrades `> 128 B` inputs at runtime to `AVX + AES`, `AVX2 + VAES`, or `AVX-512F + VAES`.
- Hardware availability: `x86_64` from Intel Westmere (2010), AMD Bulldozer (2011) and later, as well as mainstream server and desktop/mobile `aarch64` processors, all ship with native hardware AES.
- Environments without hardware AES: omitting `rustflags` automatically falls back to the built-in scalar T-table; `RISC-V` and `WebAssembly` require no extra configuration. For pure CPU software-vector acceleration, enable the `cpu` feature and call `ihash::cpu`.

## Interface

### Seedless Default Interface

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; implements `std::io::Read` when `std` is enabled
- `IHasher`: `new()`, `finish_u128()`, implements `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (per-thread random independent seed under `std`; seed `0` fallback under `no_std`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (provided via `hashbrown` when `std` is enabled, supporting `new()` and `with_capacity(cap)`)

### Explicit Seed Module

When a fixed `u64` seed is supplied, call the corresponding functions under `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (derived from `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (the latter two require `std`)

### Pure Software Fallback and C Interface

- `ihash::cpu` (requires the `cpu` feature): mirrors all root-module functions, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (requires `std`; shares root-module `HashMapExt` / `HashSetExt`), and the `cpu::seed` submodule. Provides `*_with_level`, `with_level`, and `from_root_with_level` entry points that accept a specified `fearless_simd::Level` for free functions, `Stream`, `IHasher`, `IBuildHasher`, and seeded collection constructors.
- `ihash::c` (requires the `c` feature): exports C ABI symbols matching the header [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream`, and corresponding `*_seed` entry points). Run `cargo rustc -p ihash --release --features c --crate-type staticlib` to build a static library.

## Feature Flags

- `std` (enabled by default): enables `HashMap` / `HashSet`, runtime instruction-set dispatch, `std::io::Read`, and per-thread random hash-table seeds. When disabled, the crate operates in a `#![no_std]` environment.
- `cpu`: Enables the `ihash::cpu` pure-software AES + SIMD fallback implementation.
- `c`: Exports the stable C ABI symbols from `ihash::c`.

## Extendable Output and Addressable Stream

### Prefix Consistency and Random Access

Traditional hashes return fixed-length integers; obtaining more pseudorandom bytes typically requires re-hashing with a salt. `ihash` extends the output to an arbitrary-length byte stream:

- Bit-exact prefixes: the first 4, 8, 16, and 32 bytes of `hash32`, `hash64`, `hash128`, and `hash256` are bit-identical to the corresponding prefixes of `hash_xof` and `Stream` output. Multiple bit-width digests of the same input can be extracted in one pass without re-hashing.
- Constant-time seeking: `Stream::seek(pos)` computes the keystream at any byte offset or performs in-place XOR decryption directly by block number, without sequentially generating preceding bytes.

### Use Cases

- Deriving multiple parameter sets from a single digest: compute `hash256` once or read from `hash_xof`, then split out multiple index sets, weight tables, or initialization vectors for Bloom filters.
- Sharded stream obfuscation and concurrent reads: multiple threads share the same 256-bit root, `seek` to their respective offsets, and execute `xor_keystream` in parallel.
- Deterministic stress testing and corpus generation: stream GB-scale reproducible pseudorandom payloads via `Stream`, eliminating the need to pre-allocate entire memory blocks.

`Stream` targets high-speed non-cryptographic stream obfuscation; use a standard cryptographic suite when cryptographic confidentiality and attack resistance are required.

## Selection Comparison

Beyond throughput, selection also requires evaluating output bit width, cross-platform consistency, and struct size.

### Output Bit Width and Streaming Extension

| Algorithm | Output width (bits) | Extended output | Random access on output stream |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256 | Yes             | Yes                            |
| gxhash    | 32 / 64 / 128       | No              | No                             |
| lanehash  | 64 / 128            | No              | No                             |
| xxh3      | 64 / 128            | No              | No                             |
| foldhash  | 64                  | No              | No                             |
| ahash     | 64                  | No              | No                             |
| fxhash    | 32 / 64             | No              | No                             |

32 / 64-bit widths suit in-memory hash tables and shard modulo; use 128 / 256-bit for persistent content addressing, content chunk deduplication, or billion-scale object caches.

`ihash` prunes upper-half rounds via compile-time const generics, incurring zero extra round overhead for short-digest calls.

### Cross-Platform Consistency and Runtime Environment

| Algorithm | Cross-platform consistency                    | No hardware AES fallback | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Hardware / software / scalar                  | Yes                      | Yes          |
| gxhash    | Consistent within same major hardware version | Compilation fails        | Yes          |
| lanehash  | Cross-platform consistency                    | Yes                      | Yes          |
| xxh3      | Cross-platform consistency                    | Yes                      | Yes          |
| foldhash  | Not guaranteed                                | Yes                      | Yes          |
| ahash     | Not guaranteed                                | Yes                      | Yes          |
| fxhash    | Not guaranteed                                | Yes                      | Yes          |

`foldhash`, `ahash`, and `fxhash` target single-process in-memory hash tables and do not guarantee cross-architecture digest equality; persistent index verification and cross-end cache sharding require cross-platform bit-exact consistency.

### State Size and Hash Table Overhead

The following shows struct sizes for streaming hashers and table-seed state of each library on 64-bit targets (unit: bytes; `ahash` streaming state is 32 bytes under soft fallback, 48 bytes with `x86_64` hardware AES; `xxh3` with a custom seed/key raises the constructor and streaming state to 216 and 576 bytes respectively):

| Algorithm | Streaming state | Table seed state |
| -------- | -------: | ---------: |
| ihash     |               8 |                8 |
| gxhash    |              16 |               16 |
| lanehash  |              48 |               24 |
| xxh3      |             384 |                0 |
| foldhash  |              48 |                8 |
| ahash     |              32 |               32 |
| fxhash    |               8 |                0 |
| std       |              72 |               16 |

Both `IBuildHasher` and `IHasher` occupy only 8 bytes, reducing metadata memory footprint when maintaining large numbers of small tables, and the hot path can reside in a single 64-bit general-purpose register.

${ ./bench/quality.md }

## Design Principles

`ihash` combines [gxhash](https://docs.rs/gxhash)'s single-instruction AES round-function diffusion, [lanehash](https://crates.io/crates/lanehash)'s multi-lane parallel striding, and [foldhash](https://docs.rs/foldhash)'s single-register state folding, ensuring every 16 bytes of input undergo at least one full AES state transformation.

At compile time, all round constants and 16-lane initial keys are generated from a fixed master seed via `SplitMix64` and packed into a 64-byte-aligned read-only constant table `TBL`; for the seedless fast path, `TBL` pre-expands `sv0 = F(fin_li[6])` and pre-XORed keys `lane_sv0_li[i] = lane_li[i] ^ sv0`, eliminating per-call seed expansion.

In what follows, `F(x) = MixColumns(ShiftRows(SubBytes(x)))` denotes a full unkeyed AES round, `FL(x) = ShiftRows(SubBytes(x))` denotes the final AES round without MixColumns, `+` denotes wrapping vector addition across two 64-bit lanes (`u64x2::wrapping_add`), and the four-lane broadcast length key is denoted `lk = [len32; 4]` (for `> 2048 B`, the high 32 bits are folded into `(len as u32) ^ ((len >> 32) as u32)`).

### Tiered Absorption

| Length tier    | Parallel lanes | Absorb and mix structure                                                                                                                                                                                                                                                                                                                                                  |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |              1 | `16 B` whole-block load, `8..=15 B` dual 8B head-and-tail, `4..=7 B` dual 4B head-and-tail, `1..=3 B` sample `[0, len >> 1, len - 1]`, `0 B` use zero vector; with seed, first expand `sv = F([seed, seed] ^ c)`, compute `u = F(F(b ^ sv) ^ lk)`, then feed-forward output `lo = F(u) + u`                                                                               |
| `17..=32 B`    |              2 | Two lanes absorb head and tail 16B in parallel, yielding `a = F(b0 ^ k0)` and `c = F(b1 ^ k1)`; lane 0 mixes in `lk` first, after one `F` round merges with lane 1: `u = F(F(a ^ lk) ^ c)`, feed-forward output `lo = F(u) + u`                                                                                                                                           |
| `33..=64 B`    |              4 | Four lanes absorb 32B from head and tail in parallel (`[ptr, ptr+16, end-32, end-16]`), yielding `l_i = F(b_i ^ key_i)`, then enter 4-lane asymmetric finalizer                                                                                                                                                                                                           |
| `65..=128 B`   |              4 | First round: four lanes absorb the first 64B `head[0..4]`; second round: lane `i` absorbs one `F` round using symmetric slots `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) as input, zero additional AES rounds to eliminate sparse-key and overlapping-byte differential cancellation                                                                                 |
| `129..=512 B`  |              4 | `129..=192 B` takes the 3-stripe fast path; the rest absorbs in 64B stripes alternating forward order and half-width slot swap `i ^ 2`, with the tail processed at `end - 128` and `end - 64` before merging                                                                                                                                                              |
| `513..=2048 B` |              8 | Absorbs in 128B strides with 64B alternating half-groups; tail performs a 32B slot swap `i ^ 2` at `end - 128`, then merges down to 4 lanes via `p_i = F(A_i) ^ A_{i+4}` (`A_i` is the post-absorption state of each lane)                                                                                                                                                |
| `> 2048 B`     |             16 | Absorbs in 256B stripes alternating cross-group (`lo`/`hi` half-group swap) and forward order, always reading in ascending address order; `x86` / `x86_64` prefetches L1 cache 768..1152 B ahead for `> 32 KiB`; tail at `end - 256` performs cross-group absorption followed by two-level fold (`m_i = F(A_i) ^ A_{i+8}`, then `p_i = F(m_i) ^ m_{i+4}`) down to 4 lanes |

### Asymmetric Finalization and High-Half Derivation

The 4-lane state `[l0, l1, l2, l3]` enters the asymmetric finalizer to eliminate isomorphic-column linear cancellation and truncation distinguishers:

1. Lane 0 executes the no-MixColumns final round and XORs with lane 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` uses a single `aese` to skip `aesmc`; `x86` uses a single `aesenclast`).
2. Lane 1 passes through one round of `F`, performs 64-bit vector addition with lane 3, then byte-interleaves the high and low halves: `q1 = zip_u8(F(l1) + l3)`, breaking column alignment and XOR cancellation.
3. Merges the two branches through an arithmetic Davies-Meyer feedforward to output the low 128 bits: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

The 256-bit high half `hi` is enabled on demand via the compile-time const generic `const HI: bool` (zero compile-time overhead pruning for `hash32` / `hash64` / `hash128`). It is derived from `lo`, mixed state `mix` (`q1` for 4-lane finalization, `sv` for `0..=16 B`, lane-1 output `c` for `17..=32 B`), length key `lk`, and finalization constants through 3 chained AES rounds: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Extended Output and Stream Cipher

`hash_xof` and `Stream` use the 32 bytes of `hash256` output as the root node `root`:

- Offsets `0..32` directly copy or XOR the corresponding `root` slice, guaranteeing bit-exact prefix consistency with `hash32` / `hash64` / `hash128` / `hash256`.
- Starting from byte 32, 3 rounds of simplified AES-CTR run in 16-byte blocks: the block number `blk = (pos - 32) / 16` constructs the counter `(blk, blk.wrapping_mul(M_CTR))`; three round keys are derived from `root` and stream constants — `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY` — followed by 2 rounds of `F` and 1 round of `FL`, with the final output XORed with `rk0`.
- The hardware path computes in parallel using 8-way 128-bit (`aarch64` NEON / `x86_64` AES-NI), 4-way 128-bit (32-bit `x86`), or 4-way wide vectors (`VAES256` processes 8 blocks per iteration, `VAES512` processes 16 blocks per iteration), and directly supports arbitrary offset jumps.

### Hardware Adaptation and Software Fallback

- Dual-semantic AES fusion: at compile time, `AesMode` distinguishes `PreXor` (`aarch64` native `aese + aesmc` macro fusion and scalar T-table) from `PostXor` (`x86` / `x86_64` native `aesenc` / `aesenclast`) XOR fusion ordering; the hot loop introduces no extra XOR instructions.
- Static inlining and runtime dispatch: under `std`, dispatches as needed to `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON`, or scalar T-table; on `x86` / `x86_64` with `+aes,+sse2` enabled at compile time, `0..=128 B` is inlined directly while `> 128 B` still auto-upgrades to wider backends via runtime probing.
- Pure software vectors ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` uses 64-byte-aligned 4×1 KiB scalar T-tables ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` uses 4 / 8-way striped chunking; `> 2048 B` processes 32 groups per batch as dual stripes, rotating 16-way state in place across four 64B state slices to eliminate register spill; `>= 64 B` streaming output uses 4 parallel 3-round SIMD CTR blocks. Based on [fearless_simd](https://docs.rs/fearless_simd), zero platform-conditional-compilation dispatch: the wide-byte lookup backend (NEON `TBL4`, AVX-512, WASM) uses full S-box tables, AVX2 / SSE4.2 uses `GF((2^4)^2)` composite-field tower lookup, and without hardware byte-shuffle it automatically falls back to scalar T-tables, producing bitwise-identical results.

### Hash Table State and Seed Isolation

`IHasher` compresses streaming state into a single 8-byte `u64`: fixed-length integers and `0..=64 B` slice writes take a 64×64→128-bit folding-multiplication fast path; `> 64 B` slice writes fall back to the main AES 64-bit path (the 128-bit output `finish_u128` performs one more folding multiplication on state to produce the high 64 bits).

When `std` is enabled, `IBuildHasher::default()` performs lock-free golden-ratio stepping from a seed slot initialized with thread-local `RandomState`, then folds to derive independent seeds per table, resisting cross-key / cross-table hash flooding while maintaining an 8-byte state footprint (see [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs) for comparative tests).

${ ./bench/detail.md }
