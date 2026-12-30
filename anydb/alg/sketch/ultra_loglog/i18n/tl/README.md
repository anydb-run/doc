# ultra_loglog

Isang UltraLogLog library para sa cardinality estimation na sumusuporta sa `no_std` at `alloc`, na nagpapatupad ng 8-bit register encoding at closed-form FGRA estimator na iminungkahi ni Otmar Ertl sa VLDB 2024.

Ginagamit ang [fearless_simd](https://crates.io/crates/fearless_simd) para i-vectorize at pabilisin ang register merging, ang [libm](https://crates.io/crates/libm) para magbigay ng standard-library-free na mathematical computation, at ang [ihash](https://crates.io/crates/ihash) para sa default na byte hash.

## Pagsusuri sa Performance

Narito ang mga aktwal na resulta mula sa pagpapatakbo ng mga benchmark sa isang released build para sa Apple Silicon.

Throughput ng merging (paghahambing ng vectorized at scalar reference implementations):

- `p=10` (1024-byte na register): vectorized `91.5 ns` (`11.19 GB/s`), scalar `941.9 ns`, speedup `10.30x`
- `p=12` (4096-byte na register): vectorized `370.9 ns` (`11.04 GB/s`), scalar `4150.9 ns`, speedup `11.19x`
- `p=14` (16384-byte na register): vectorized `1488.4 ns` (`11.01 GB/s`), scalar `26190.1 ns`, speedup `17.60x`

Throughput ng single at four-way-unrolled batch insertion (1 milyong random na 64-bit hash):

- `p=10`: single `1.75 ns/op` (`570.5 M/s`), batch `1.59 ns/op` (`630.5 M/s`)
- `p=12`: single `2.32 ns/op` (`431.2 M/s`), batch `2.16 ns/op` (`463.4 M/s`)
- `p=14`: single `3.79 ns/op` (`263.6 M/s`), batch `3.44 ns/op` (`290.7 M/s`)

Pagsusuri sa precision (cardinality `100000`, 256 na independiyenteng trial):

- `p=10` (1024 bytes na memorya): average deviation `-0.034%`, nasukat na relative standard error `2.304%`, teoretikal na halaga `2.444%`, teoretikal na halaga ng HyperLogLog sa parehong memorya `3.250%`
- `p=12` (4096 bytes na memorya): average deviation `-0.162%`, nasukat na relative standard error `1.200%`, teoretikal na halaga `1.222%`, teoretikal na halaga ng HyperLogLog sa parehong memorya `1.625%`

## Mga Katangian

- Ang saklaw ng precision parameter ay limitado sa `4..=20`; kapag lumampas ito sa saklaw o hindi tugma ang precision, tahasang nagbabalik ng error
- Ang mga single-byte register ay naka-encode bilang `(k << 2) | h`, kung saan ang `0` ay kumakatawan sa empty slot, ang itaas na 6 bit ay nagtatala ng primary rank, at ang ibabang 2 bit ay nagtatala ng secondary history bits
- Ang insertion at merging ay gumagamit ng iisang set ng mga panuntunan sa paglilipat ng register, na sumusunod sa commutative, associative, at idempotent laws
- Ang merge kernel ay ipinatupad gamit ang mga branchless vector instruction at katumbas ng scalar reference implementation sa bawat byte
- May built-in na serialized format na may magic number, version, reserved fields, at register validity check, na sumusuporta sa zero-copy borrowed view para sa direktang estimation
- Isang purong safe na Rust implementation, na walang `unsafe`

## Halimbawa ng Paggamit

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Isulat ang mga key set na may intersection sa dalawang independiyenteng sketch.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Gamitin ang vectorized register merging.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // I-serialize at i-validate at basahin sa pamamagitan ng zero-copy borrowed view.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Paliwanag sa Interface

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: mga constant para sa hangganan ng precision at haba ng serialized header
- `UltraLogLog`: isang mutable cardinality estimation sketch na nagbibigay ng `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, at `as_ref`
- `UltraLogLogRef`: isang zero-copy read-only view batay sa serialized bytes, na nagbibigay ng `from_bytes`, `precision`, `estimate`, `as_bytes`, at `is_empty`
- `merge_bytes`: isang in-place register-byte merge function na batay sa vector instructions
- `merge_bytes_scalar`, `merge_reg_scalar`: mga scalar reference merge function na ginagamit para sa equivalence validation at comparative benchmarking
- `Error`: isang error enum na ibinabalik kapag nabigo ang parameter validation, merging, o deserialization; nagpapatupad ng `Display` at `core::error::Error`
