# vacuum_filter

Dinamiko na Vacuum Filter, sumusuporta sa mataas na pagkakarga sa pagsulat, pagkuha, at pagtatanggal, na nakatuon sa `no_std` at mga portable vectorization na eksena.

Batay sa Alternate Range addressing at symmetric involution mapping ni Wang & Zhou (VLDB), sumusuporta sa mataas na slot utilization habang pinapanatili ang locality. Kapag lumagpas ang eviction chain sa limit, naa-rollback ang lahat ng replacement sa reverse order, at naibabalik ang `Error::Full`, upang siguraduhing hindi mawawala ang mga naipatad na key.

Nag-aalok ng `Vf8` at `Vf16` na may iba't ibang fingerprint width; parehong may built-in na zero-`unsafe` vector bucket matching kernel; sa `no_std` environment, awtomatikong ginagamit ang target platform baseline backend.

${ ./bench.md }

## Paggamit

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Tatanggalin ang isang key; ang mga ibang naipatad na key ay mananatayang accessible.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Ang batch query ay muling ginagamit ang pre-hash value, at gumagamit ng interleaved vector matching.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Bawas ang false positive rate ng Vf16; ang interface ay simetrikong katumbas ng Vf8.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## Interface

Nakapalagay ang `Vf8` at `Vf16` ng simetrikong set ng methods:

- `with_capacity(item_n)`: Allocated ang bucket array base sa target capacity; awtomatikong tinatanaw ang empty at extremely small capacity na edge cases.
- `insert_hash(hash)` / `insert_key(key)`: Ipaatad ang pre-hash value o original key; kapag lumagpas ang eviction, ganap na naa-rollback at naibabalik ang `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: Piniparalehong tumutugma sa fingerprint slots ng primary at backup bucket.
- `contains_batch(hash_li, out)`: Batch query base sa common prefix ng input at output slice.
- `delete_hash(hash)` / `delete_key(key)`: Tatanggalin ang isang matching fingerprint copy; naibabalik kung tagumpay ang pagtatanggal.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: Bumasa ng kasalukuyang state at fingerprint storage overhead.
- `clear()`: Ialisan ang lahat ng slots at mananatili ang na-allocated memory.

## Mga uri ng Error

- `Error::Full`: Naabot na ang eviction limit, hindi na magpapatuloy sa insertion; kumpletong naa-rollback na ang lahat.
- `Error::CapacityOverflow`: Lumagpas ang capacity calculation sa range ng addressable memory.

## Mga feature at dependencies

Pinao-default ang `std` feature upang buksan ang runtime vector instruction dispatch; pagkatapos ma-disable ang default features, nagde-depend lamang sa `alloc`.

- [ihash](https://crates.io/crates/ihash): Hash computation ng original key.
- [fearless_simd](https://crates.io/crates/fearless_simd): Ligtas at portable na vector matching.
