# xor_filter

A static Binary Fuse filter for the SST partition filtering layer in LSM.

On write, keys are hashed to `u64` to build the table; on read, the filter only answers "definitely absent" or "possibly present" — no false negatives. The 8-bit fingerprint uses ~9 bits/key at 1 million keys, with a ~0.4% false-positive rate and 3 memory accesses per query.

No dependency on `std`; only `alloc` is used. The filter is not self-describing: the descriptor, key count, and fingerprint array constitute its entire content; magic numbers, headers, byte order, and checksums are the responsibility of the enclosing SST page slot. The read side can borrow fingerprints directly from cached blocks without decoding the entire filter.

## Performance

1 million keys, 100,000 queries, Apple M2 Max, release build. The speed table reports throughput in millions of operations per second — higher is better; the memory table remains lower-is-better. The pre-hashed path accepts a `u64` already computed by the caller; the ihash key path starts hashing from the raw key.

<!-- BENCH:BEGIN -->

![Performance comparison](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementation | Build M keys/s | Hit M query/s | Miss M query/s |
| --- | ---: | ---: | ---: |
| xor_filter (pre-hash) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (cached view) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementation | bits/key | FPR | Memory |
| --- | ---: | ---: | ---: |
| xor_filter (pre-hash) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Cross-Platform Vector Acceleration Comparison

Measured with `cargo +nightly bench -p xor_filter --bench simd` on Apple M2 Max (262144 keys, 100k queries; results from all vector and scalar paths are identical):

- `FastLocalBloom` hit: scalar 197.35 M query/s, vector 368.69 M query/s, batched 405.07 M query/s
- `FastLocalBloom` miss: scalar 72.76 M query/s, vector 379.43 M query/s, batched 429.46 M query/s
- `Ribbon` 7-bit hit: scalar 22.09 M query/s, vector 93.79 M query/s, batched 110.89 M query/s
- `Ribbon` 7-bit miss: scalar 22.57 M query/s, vector 93.92 M query/s, batched 112.53 M query/s
- `Ribbon` 8-bit hit: scalar 26.56 M query/s, vector 175.78 M query/s, batched 247.82 M query/s
- `Ribbon` 8-bit miss: scalar 26.70 M query/s, vector 175.50 M query/s, batched 253.93 M query/s
- `Bf8` batched probe: hit 1046.87 M query/s, miss 982.24 M query/s

"Pre-hashed" means the input is already a `u64` from `ihash::hash64`; the filter performs only a single seed-based bit rotation and does not compute a full hash. When comparing against `xorf` and `xorfilter-rs`, look at this row — all three measure the filter alone. "ihash key" includes the per-key hashing cost, representing the end-to-end latency from raw key bytes into the filter.

The query path performs exactly 3 fingerprint reads, 3 XORs, and 1 comparison per key — branchless. 4-way batch queries interleave the 12 reads and are ~10% faster than sequential queries when small partitions reside in L1.

During construction the fingerprint array is zero-initialized and unallocated slots stay 0, eliminating a full-array fill. A failed build retries at most 1000 times, resetting only the count array, slot-occupancy flags, and fingerprint array each time — no re-allocation.

For partition builds: 4K keys ≈ 11 bits/key, 32K keys ≈ 9.75 bits/key, 64K keys ≈ 9.5 bits/key, 1M keys ≈ 9.0 bits/key; query throughput from 4K to 64K is essentially flat. Contiguous storage can use 64K keys; with 4 KiB slot storage, use 32K keys — the 3 KiB probe window spans at most 2 slots, and 64K always spans 2 slots.

The comparison targets are [xorf 0.13](https://crates.io/crates/xorf) and [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 shares the same crate name as `xorfilter-rs`, and `fusefilter` 0.1.0 does not compile on the current nightly — neither is included in the automated benchmark.

`./bench.sh` runs Criterion, reads `target/criterion`, generates an SVG, and replaces the table and image above. If the upload fails, the local file `i18n/zh/bench.svg` is retained.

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

The same key must use the same hash function for both write and query. The key interface is fixed to `ihash::hash64`. If the caller has already computed this hash, use the pre-hashed interface to reuse it and avoid a second hashing pass.

## API

### Construction

- `Bf8::from_keys(&keys)`: accepts raw keys; internally hashes with `ihash::hash64`, sorts, and deduplicates.
- `Bf8::try_from_hashes(&hash_li)`: accepts hashes in any order; sorts and deduplicates internally. Suitable when the caller has already computed the hashes.
- `Bf8::from_sorted_hashes(&hashes)`: requires strictly increasing order, saving the sort and copy. Ideal when SST construction already produces sorted hashes.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: reconstructs an owned filter from caller-supplied descriptor and fingerprints. The caller must verify the outer crc32 and length first.
- `Scratch::with_capacity(key_n)` reserves reusable scratch space. `from_keys_with`, `try_from_hashes_with`, and `from_sorted_hashes_with` reuse the same scratch buffer, avoiding per-partition re-allocation of peeling arrays. Scratch is not serialized; the pure construction array is ~26 B/key, ~34 B/key including the hash buffer.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (or `with_key_count_and_bits`): a 64-byte-aligned block-based Bloom filter builder for streaming single-pass construction; calling `push_hash` sets bits directly without caching the full hash array, `finish()` returns `None` on empty input, and `byte_len_for_keys` can be used to pre-estimate the allocated byte count.

### Query

- `contains(hash)`: queries a pre-hashed `u64`; does not hash again.
- `contains_key(key)`: queries a raw key; hashes internally with `ihash::hash64`.
- `contains_keys(keys, out)`: batch-queries raw keys; each key is hashed once, processed in 4-way interleaving.
- `contains_batch(hashes, out)`: batch-queries pre-hashed values; results are written to `out`.
- `contains_batch_vec(hashes)`: batch-queries pre-hashed values; returns a newly allocated `Vec<bool>`.

Batch interfaces process only the common prefix of `keys` and `out`; entries beyond that length are left unchanged.

### Borrowing & Rebuilding

- `as_ref()`: borrows the filter with zero-copy.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: reconstructs a view from the descriptor and fingerprint slice in a cached block; validates layout and length only.
- `Filter::from_parts` takes a `Vec`; `Ref::from_parts` takes a slice. The former owns the fingerprints; the latter borrows them.
- `desc()` returns a `Desc`; `fingerprint_li()` returns the raw fingerprint array.

`Bf8`, `Bf16`, `Bf32`, `Bf64` are aliases for four fingerprint widths. Use `Bf8` by default; for a lower false-positive rate, use `Bf16` (~18 bits/key, FPR ≈ 0.0015%).

### Slot-Based Probing

The SST fingerprint array may reside in non-contiguous 4 KiB raw slots. In that case, do not construct a `Ref`; probe directly with `Desc`:

- `Desc::probe::<T>(hash)` returns `Probe { fingerprint, index_li }`; the three indices fall within three contiguous segments, with a window of `3 * seg_len`.
- The storage layer converts to a byte offset via `index * size_of::<T>()`, then divides by `slot_bytes` to obtain the slot number and intra-slot offset. It loads only the slots covering the window (32K typically 1–2, 64K at most 3), verifies slot CRCs, then reads the three fingerprints and XORs them.
- `Desc::fingerprint_len()` returns the total fingerprint count, used to verify slot coverage.

For Bf8, a 32K-key partition has `seg_len` = 1024, a 3 KiB window spanning at most 2 × 4 KiB slots; a 64K-key partition has a 6 KiB window always spanning 2 slots (Bf16: 12 KiB window, spanning 3 slots).

### Metadata

- `len()`: number of inserted hashes.
- `is_empty()`: whether the filter is empty.
- `bits_per_key()`: bits of fingerprint storage per key.
- `bytes()`: byte size of the fingerprint array, excluding the outer header and checksum.

## Exposed Format

The filter writes no header and no magic number. The enclosing SST page slot is responsible for kind, partition number, length, and crc32, so the same fingerprint blob can be placed in an SST page, cache, or mmap without re-decoding.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: number of inserted hashes
- Fingerprint array: `seg_count_len + 2 * seg_len` elements, 8/16/32/64-bit width
- Byte order and integrity: determined by the outer layer; write and read must agree.

The fingerprint array length is uniquely determined by the descriptor. `seg_len` is a power of two ≥ 4, at most 1048576; `seg_count_len` is an integer multiple of `seg_len`.

An empty filter has `n` = 0 and an empty fingerprint array, yet is still queryable.

## Build Failure & Corruption

Binary Fuse construction may fail on extreme inputs, returning `Error::BuildFailed` without panicking. When a partition build fails, split it in half and rebuild; if it still fails, that partition gets no filter and the read path falls through to the data page directly. No fallback to Bloom.

Corrupt fingerprint content cannot be detected by layout validation alone. The read side must verify the outer crc32 before calling `Ref::from_parts`; skipping validation may cause a present key to be misreported as absent. Layout inconsistencies return `Error::InvalidLayout` or `Error::LengthMismatch`.

The implementation depends on [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror), and [ihash](https://crates.io/crates/ihash), all of which can be used with `no_std`. When the `std` feature is enabled, `FastLocalBloom`, `FastBloom`, and `Ribbon` automatically enable cross-platform vector acceleration via `fearless_simd`; when disabled, they fall back to scalar implementations.
