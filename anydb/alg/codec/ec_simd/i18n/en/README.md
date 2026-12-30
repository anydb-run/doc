# ec_simd

Systematic Reed–Solomon erasure code for object storage. Original data shards are retained on write, with parity shards generated. Read requests that encounter offline disks can restore only the required byte ranges. Background repair can fill in all missing shards in one pass.

## Usage

Pass shards in the order of data shards first, then parity shards. In the example, data shard `b` and parity shard `q` are unavailable.

```rust
use ec_simd::{Codec, Result};

fn main() -> Result<()> {
  let codec = Codec::new(3, 2)?;
  let mut a = [0x11; 4096];
  let b = [0x22; 4096];
  let mut c = [0x44; 4096];
  let mut p = [0; 4096];
  let mut q = [0; 4096];
  codec.encode(&[&a, &b, &c], &mut [&mut p, &mut q])?;

  // Degraded read restores only the requested range, skipping the missing parity shard.
  let mut out = [0; 512];
  let present = [true, false, true, true, false];
  codec.reconstruct_data(
    &mut [
      &mut a[512..1024],
      &mut out,
      &mut c[512..1024],
      &mut p[512..1024],
      &mut [],
    ],
    &present,
  )?;
  assert_eq!(out, b[512..1024]);

  // Background repair fills in both missing shards.
  let mut data = [0; 4096];
  let mut parity = [0; 4096];
  codec.reconstruct(
    &mut [&mut a, &mut data, &mut c, &mut p, &mut parity],
    &present,
  )?;
  assert_eq!(data, b);
  assert_eq!(parity, q);
  Ok(())
}
```

## Writes and reads

- `Codec::new(k, p)` specifies the number of data shards and parity shards, both positive with a combined total not exceeding 255. An instance can be reused across stripes.
- `encode` requires all shards to be the same length. If the tail is shorter than one stripe, the caller pads it and records the original length.
- `reconstruct_data` is for degraded reads. All available shards and the target buffer must cover the same range within the shard. Mark shards that were not read or failed verification as `false`. Pass an empty slice for missing shards that do not need to be restored. Parity shards remain unchanged.
- `reconstruct` is for repair. Every missing shard requires a writable buffer of equal length. If the total number of missing shards exceeds `p`, both reconstruction interfaces return `TooManyMissing`.

Erasure coding cannot detect a corrupted shard that is mistakenly marked as available. Verify shard checksums before reconstruction. Range reads must cover the corresponding checksum units.

## Storage Format

Uses GF(2⁸) with primitive polynomial `0x11d`. The coordinate of data column `j` is `z = p + j`, and the coefficient of parity row `i` is `z / (i XOR z)`, where division is performed in the finite field. Rows and columns are zero-indexed.

The first parity shard is the XOR of all data shards. This format is incompatible with the old, unnormalized parity shards. Object metadata should record the encoding format, shard layout, and stripe size. Migration requires regenerating parity shards from the full data.

## Computational Overhead

Construction, encoding, and reconstruction are all allocation-free on the heap. The general reconstruction path uses fixed-size stack arrays to store coordinates and weights, computing recovery coefficients directly from missing-shard positions.

Each shard processes `L` bytes, with `d` missing data shards and `r` output shards.

- Encoding takes O(k + p + kpL).
- Reconstruction takes O(k + p + kd + krL). When only one data shard is missing and the first parity shard is available, recovering that shard requires only an XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) provides vectorized operations. The underlying interfaces `mul_slice`, `mul_add_slice`, and `xor_slice` process only the prefix within the overlap length of input and output.
