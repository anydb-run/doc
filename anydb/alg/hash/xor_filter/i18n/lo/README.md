# xor_filter

ກັດຕາ Binary Fuse ສະຖິດ ເພື່ອໃຊ້ກັບຊັ້ນກັດຕາຂອງ SST ໃນ LSM.

ເວລາຂຽນ ທຳການ hash key ເປັນ `u64` ເພື່ອສ້າງ table; ເວລາອ່ານ ຄຳຕອບພຽງ "ບໍ່ມີແນ່ນອນ" ຫຼື "ອາດຈະມີ", ບໍ່ມີ false negative. Fingerprint 8-bit ທີ່ 1 ລ້ານ key ໃຊ້ປະມານ 9 bits/key, ອັດຕາ false positive ປະມານ 0.4%, ແຕ່ລະຄັ້ງ query ມີ 3 ຄັ້ງ memory access.

ບໍ່ເຊື່ອມຕໍ່ `std`, ໃຊ້ພຽງ `alloc` ເທົ່ານັ້ນ. ກັດຕາບໍ່ self-describe: descriptor, ຈຳນວນ key, fingerprint array ແມ່ນທັງໝົດ; magic number, header, byte order ແລະ checksum ເປັນໜ້າທີ່ຂອງ SST page slot ຕາງໜ້າ. ເວລາອ່ານ ສາມາດ borrow fingerprint ໃນ cache block ໂດຍໂກດ, ບໍ່ຈຳເປັນ decode ກັດຕາທັງໝົດ.

## ປະສິດທິພາບ

1 ລ້ານ key, 100,000 ຄັ້ງ query, Apple M2 Max, release build. ຕາຕະລາງຄວາມໄວ ສະແດງແບບ throughput ຄາດວ່າ ລ້ານ ops/ນາທີ, ສູງຍິ່ງດີ; ຕາຕະລາງ memory ຍັງຄົງຕ້ອງຕ່ຳເທົ່າທີ່ເປັນໄດ້. ເສັດ pre-hash ຮັບ `u64` ທີ່ layers ດ້ານເທິງຖືກຄິດໄລ່ແລ້ວ, ເສັດ ihash key ຕ້ອງໄດ້ hash ຈາກ key ບໍລິມາດເລີ່ມຕົ້ນ.

<!-- BENCH:BEGIN -->

![ປຽບທຽບປະສິດທິພາບ](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| ການນຳໃຊ້ | ສ້າງ M keys/s | ການຄົ້ນຫາສຳເລັດ M query/s | ການຄົ້ນຫາບໍ່ສຳເລັດ M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（ແຮຊກ່ອນ） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（ມຸມມອງແຄຊ） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| ການນຳໃຊ້ | bits/key | ອັດຕາຜິດພາດ | ໜ່ວຍຄວາມຈຳ |
| --- | ---: | ---: | ---: |
| xor_filter（ແຮຊກ່ອນ） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### ການປຽບທຽບການເລັ່ງຄວາມໄວແບບເວັກເຕີຂ້າມແພລດຟອມ

ໃຊ້ `cargo +nightly bench -p xor_filter --bench simd` ທົດສອບຈິງເທິງ Apple M2 Max (262144 ກີ, ການສອບຖາມ 100,000 ຄັ້ງ, ຜົນຂອງທຸກເສັ້ນທາງເວັກເຕີແລະສະເກລາຄືກັນທັງໝົດ):

- `FastLocalBloom` ເຈິ: ສະເກລາ 197.35 M query/s, ເວັກເຕີ 368.69 M query/s, ແບບກຸ່ມ 405.07 M query/s
- `FastLocalBloom` ບໍ່ເຈິ: ສະເກລາ 72.76 M query/s, ເວັກເຕີ 379.43 M query/s, ແບບກຸ່ມ 429.46 M query/s
- `Ribbon` 7 ບິດເຈິ: ສະເກລາ 22.09 M query/s, ເວັກເຕີ 93.79 M query/s, ແບບກຸ່ມ 110.89 M query/s
- `Ribbon` 7 ບິດບໍ່ເຈິ: ສະເກລາ 22.57 M query/s, ເວັກເຕີ 93.92 M query/s, ແບບກຸ່ມ 112.53 M query/s
- `Ribbon` 8 ບິດເຈິ: ສະເກລາ 26.56 M query/s, ເວັກເຕີ 175.78 M query/s, ແບບກຸ່ມ 247.82 M query/s
- `Ribbon` 8 ບິດບໍ່ເຈິ: ສະເກລາ 26.70 M query/s, ເວັກເຕີ 175.50 M query/s, ແບບກຸ່ມ 253.93 M query/s
- `Bf8` ການກວດຫາແບບກຸ່ມ: ເຈິ 1046.87 M query/s, ບໍ່ເຈິ 982.24 M query/s

"Pre-hash" ໝາຍເຖິງ input ເປັນ `u64` ຈາກ `ihash::hash64` ແລ້ວ, ກັດຕາເຮັດພຽງ rotation ຕາມ seed ຄັ້ງດຽວ, ບໍ່ຄິດໄລ່ hash ທັງໝົດ. ເມື່ອປຽບທຽບກັບ `xorf`, `xorfilter-rs` ອ່ານແຄມນີ້, ທັງສາມຢ່າງວັດພຽງກັດຕາເທົ່ານັ້ນ. "ihash key" ລວມເອົາຄ່າ hash ຂອງແຕ່ລະ key, ເປັນເວລາ end-to-end ຈາກ key ບໍລິມາດເຂົ້າກັດຕາ.

ເສັດ query ແຕ່ລະ key ມີ 3 ຄັ້ງ fingerprint read, 3 ຄັ້ງ XOR, 1 ຄັ້ງ compare, ບໍ່ມີ branch. 4-way batch query ເຊື່ອມຕໍ່ 12 ຄັ້ງ read ໃຫ້ຖ້ຽວໜີນກັນ, ສຳລັບ partition ນ້ອຍ ໃນ L1 ໄວກວ່າ query ແຕ່ລະຄັ້ງ ປະມານ 10%.

ເວລາ build, fingerprint array ຖືກ zero-initialize, slot ທີ່ຍັງບໍ່ໄດ້ allocate ຮັກສາຄ່າ 0, ບໍ່ຕ້ອງ fill ທັງ array ແຕ່ຄັ້ງ. ເວລາ build ແຕ້ມຄວາມຜິດພາດ retry ໄດ້ຫຼາຍສຸດ 1000 ຄັ້ງ, ແຕ່ລະຄັ້ງ reset ພຽງ count array, slot occupancy mark ແລະ fingerprint array, ບໍ່ allocate ໃໝ່.

ເວລາ build partition, 4K key ມີປະມານ 11 bits/key, 32K key ມີປະມານ 9.75 bits/key, 64K key ມີປະມານ 9.5 bits/key, 1M key ມີປະມານ 9.0 bits/key; query throughput ຈາກ 4K ເຖິງ 64K ບໍ່ປ່ຽນແປງເທື່ອ. ເມື່ອ conserve ຕໍ່ເນື່ອງ ສາມາດເອົາ 64K key; ເມື່ອ conserve ເປັນ 4 KiB slot ໃຊ້ 32K key, 3 KiB probe window ຫຼາຍສຸດຂ້າມ 2 slot, 64K ສະເໝີຂ້າມ 2 slot.

ລາຍການປຽບທຽບແມ່ນ [xorf 0.13](https://crates.io/crates/xorf) ແລະ [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 ແລະ `xorfilter-rs` ໃຊ້ນາມ library ດຽວກັນ, `fusefilter` 0.1.0 ບໍ່ສາມາດ compile ໄດ້ໃນ current nightly, ທັງສອງບໍ່ຖືກລວມເຂົ້າ automatic benchmark.

`./bench.sh` ຈະ ຮູ້ນ Criterion, ອ່ານ `target/criterion`, ສ້າງ SVG ແລະ ປ່ຽນແທນຕາຕະລາງ ແລະ ລາຍການຄວາມໄວ ທີ່ເວົ້າມາທ້າຍນີ້. ເວລາ upload ແຕ້ມຄວາມຜິດພາດ ຈະຮັກສາ file ໃນ machine `i18n/zh/bench.svg`.

## ການໃຊ້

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

Key ດຽວກັນ ເວລາຂຽນ ແລະ query ຕ້ອງໃຊ້ hash function ດຽວກັນ. Key interface ໃຊ້ `ihash::hash64` ໂດຍສະເພາະ. ຖ້າ layers ດ້ານເທິງເຄີຍຄິດໄລ່ hash ນີ້ແລ້ວ, ໃຊ້ pre-hash interface ເພື່ອ reuse, ຕາບໍ່ hash ຄັ້ງທີ 2.

## Interface

### Build

- `Bf8::from_keys(&keys)`: ຮັບ key ບໍລິມາດ, ໃນໂຕ ໃຊ້ `ihash::hash64` ທຳການ hash, ລຽງລຳດັບ, ຕັດເສັດສັນ.
- `Bf8::try_from_hashes(&hash_li)`: ຮັບ hash ທີ່ມີລຳດັບໃດກໍໄດ້, ໃນໂຕ ລຽງລຳດັບ ແລະ ຕັດເສັດສັນ, ເໝາະສຳລັບ ກໍລະນີ layers ດ້ານເທິງເຄີຍຄິດໄລ່ hash ແລ້ວ.
- `Bf8::from_sorted_hashes(&hashes)`: ຕ້ອງການ ascending ສະເໝີ, ຊ່ວງ sorting ແລະ ການ copy, ເໝາະສຳລັບ ກໍລະນີ hash ທີ່ແຕ່ເລີ່ມມີລຳດັບແລ້ວໃນ ຊ້ຂະນະ SST build.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: ສ້າງ ກັດຕາ owned ໃໝ່ ຈາກ descriptor ແລະ fingerprint ທີ່ ຜູ້ເອີ້ນ ມີ. ຜູ້ເອີ້ນ ຕ້ອງ ກວດສອບ outer crc32 ແລະ ຄວາມຍາວ ກ່ອນ.
- `Scratch::with_capacity(key_n)` ຮັກສາ ເວລາ ສຳລັບ scratch ທີ່ ສາມາດ reuse ໄດ້. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` ຮັບ ເຊື່ອມຕໍ່ ອ້າຍດຽວ ເພື່ອ ຕີກຳນົດ ສຳລັບ ການ allocate peeling array ຕ້ອງເທົ່າປານ. ເວລາ ບໍ່ serialize, ອ້າຍ build ພຽງປະມານ 26 B/key, ລວມ hash buffer ປະມານ 34 B/key.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (ຫຼື `with_key_count_and_bits`): ເຄື່ອງສ້າງ Bloom filter ແບບບລັອກທີ່ຈັດຂະໜາດ 64 ໄບ ເພື່ອການສ້າງແບບໄຫຼຜ່ານພາຍໃນຮອບດຽວ; ການເອີ້ນ `push_hash` ຈະຕັ້ງບິດໂດຍກົງ ແລະບໍ່ເກັບຄາຊ໌ແຖວຮາຊ໌ທັງໝົດ, `finish()` ຈະສົ່ງຄືນ `None` ເມື່ອບໍ່ມີຂໍ້ມູນເຂົ້າ, ແລະສາມາດໃຊ້ `byte_len_for_keys` ເພື່ອປະມານຈຳນວນໄບທີ່ຕ້ອງຈັດສັນລ່ວງໜ້າໄດ້.

### Query

- `contains(hash)`: query `u64` ທີ່ ຄິດໄລ່ hash ແລ້ວ, ບໍ່ hash ໃໝ່.
- `contains_key(key)`: query key ບໍລິມາດ, ໃນໂຕ ໃຊ້ `ihash::hash64` ທຳການ hash.
- `contains_keys(keys, out)`: batch query key ບໍລິມາດ, ແຕ່ລະ key hash ຄັ້ງດຽວ, 4-way ຖ້ຽວໜີນ.
- `contains_batch(hashes, out)`: batch query hash ທີ່ ຄິດໄລ່ ແລ້ວ, ຜູ້ຮັບ ຂຽນ ໃນ `out`.
- `contains_batch_vec(hashes)`: batch query hash ທີ່ ຄິດໄລ່ ແລ້ວ, ຜູ້ຮັບ ປະກອບ ໃຊ້ `Vec<bool>` ອ້າຍ.

Batch interface ເຮັດ ການຮັບ ພຽງ ຈຳນວນ key ແລະ `out` ທີ່ ສະເໝີກັນ, ເວລາ ຫຼາຍ ລາຍການ ສະເໝີ ຮັກສາ ຄ່າເດີມ.

### Borrow ແລະ ສ້າງ ໃໝ່

- `as_ref()`: borrow ກັດຕາ ສູນຊຸດ copy.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: ສ້າງ view ຈາກ ໂດຍ descriptor ແລະ fingerprint slice ໃນ cache block, ກວດສອບ ພຽງ layout ແລະ ຄວາມຍາວ.
- `Filter::from_parts` ຮັບ `Vec`, `Ref::from_parts` ຮັບ slice; ຜູ້ກ່ອນ ມີ fingerprint, ຜູ້ຫຼັງ borrow.
- `desc()` ຜູ້ຮັບ `Desc`, `fingerprint_li()` ຜູ້ຮັບ fingerprint array ບໍລິມາດ.

`Bf8`, `Bf16`, `Bf32`, `Bf64` ແມ່ນ alias ສຳລັບ 4 ຄວາມກວ້າງ fingerprint. ໂດຍ ຄວາມເຫມາະສົມ ໃຊ້ `Bf8`; ເວລາ ຕ້ອງການ ອັດຕາ false positive ຕ່ຳ ເຂັ້ມ ໃຊ້ `Bf16`, ປະມານ 18 bits/key, ອັດຕາ false positive ປະມານ 0.0015%.

### Slot ໂດຍ probe

SST ຂອງ fingerprint array ສາມາດ conserve ໃນ 4 KiB raw slot ທີ່ ບໍ່ຕໍ່ເນື່ອງ. ຈາກນັ້ນ ບໍ່ ສ້າງ `Ref`, ໃຊ້ `Desc` probe ໂດຍກົງ:

- `Desc::probe::<T>(hash)` ຜູ້ຮັບ `Probe { fingerprint, index_li }`, ພີ້ງ 3 ລາຍຖາມ ຢູ່ໃນ 3 consecutive ຈຳນວນ, window ແມ່ນ `3 * seg_len`.
- Storage layer ໃຊ້ `index * size_of::<T>()` ປ່ຽນ ເປັນ byte offset, ຫຼັງຈາກນັ້ນ ຫານ ດ້ວຍ `slot_bytes` ເພື່ອ ໄດ້ slot ແລະ offset ໃນ slot, ລອດ ພຽງ slot ທີ່ ປະກອບ probe window (32K ປະມານ 1 ຫາ 2, 64K ຫຼາຍສຸດ 3), ກວດສອບ slot crc ກ່ອນ ວ່ານ fingerprint 3 ແລະ XOR.
- `Desc::fingerprint_len()` ຜູ້ຮັບ fingerprint ທັງໝົດ, ສຳລັບ ກວດສອບ ຊ່ວງ slot.

ໂດຍ Bf8, 32K key ປານ `seg_len` ແມ່ນ 1024, window 3 KiB, ຫຼາຍສຸດ ຂ້າມ 2 ເວລາ 4 KiB slot; 64K key ປານ window 6 KiB, ສະເໝີ ຂ້າມ 2 slot (Bf16 window 12 KiB, ຂ້າມ 3 slot).

### ເມຕາທຣາດາ

- `len()`: ຈຳນວນ hash ທີ່ ເຊື່ອມຕໍ່.
- `is_empty()`: ເປັນ ກັດຕາ ວ່າງ ຫຼື ບໍ່.
- `bits_per_key()`: fingerprint bits ຕໍ່ key ຫນຶ່ງ.
- `bytes()`: fingerprint array ຂອງ byte ຈຳນວນ, ບໍ່ລວມ outer header ແລະ checksum.

## ສະແດງ ຮູບແບບ

ກັດຕາ ບໍ່ຂຽນ header, ບໍ່ຂຽນ magic number ອ້າຍ. SST page slot ຕາງໜ້າ ໃນ kind, ເລກປານ, ຄວາມຍາວ ແລະ crc32, ຈຶ່ງ ທຽນ fingerprint ຕັ້ງສາມາດ conserve ໃນ SST page, cache ຫຼື mmap, ບໍ່ຈຳເປັນ decode ອ້າຍ.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: ຈຳນວນ hash ທີ່ ເຊື່ອມຕໍ່
- Fingerprint array: `seg_count_len + 2 * seg_len` ລາຍການ, ຄວາມກວ້າງ 8, 16, 32 ຫຼື 64 bits
- Byte order ແລະ integrity: ໂດຍ outer ດັ່ງກ່າວ, ຂຽນ ແລະ ອ່ານ ຕ້ອງ ສະເໝີກັນ

Fingerprint array ຄວາມຍາວ ໂດຍ descriptor ຫຼິດຫວ່າງ. `seg_len` ແມ່ນ 2 ກຳລັງ ທີ່ ບໍ່ນ້ອຍກວ່າ 4, ຫຼາຍສຸດ 1048576; `seg_count_len` ແມ່ນ ຄູນ ຈຳນວນເຕັມ ຂອງ `seg_len`.

ກັດຕາ ວ່າງ `n` ແມ່ນ 0, fingerprint array ວ່າງ, ຍັງສາມາດ query ໄດ້.

## Build ແຕ້ມຄວາມຜິດພາດ ແລະ ຊະນິດ

Binary Fuse build ໃນ ສະຖານະ ລາຍການ ກົງເຂດ ອາດ ແຕ້ມຄວາມຜິດພາດ, ຜູ້ຮັບ `Error::BuildFailed`, ບໍ່ panic. ເວລາ ປານ build ແຕ້ມຄວາມຜິດພາດ, ຫັອກ ປານ ເຄິ້ມສ່ວນ ສ້າງ ໃໝ່; ຍັງ ແຕ້ມ ແລ້ວ ປານ ນັ້ນ ບໍ່ສ້າງ ກັດຕາ, ເສັດອ່ານ ຈະ ຊອກຫາ ໃນ data page ດຽວ. ບໍ່ ກັບຄືນ ໄປ Bloom.

Fingerprint ທີ່ ຊະນິດ ບໍ່ສາມາດ ກວດພົບ ດ້ວຍ layout ກວດສອບ. ເວລາອ່ານ ຕ້ອງ ກວດສອບ outer crc32 ກ່ອນ, ຈາກນັ້ນ ເອີ້ນ `Ref::from_parts`; ທະເລ ກວດສອບ ອາດ ວິນັຊໃຈຜິດ key ທີ່ ມີ ເປັນ ບໍ່ມີ. Layout ບໍ່ກົງກັນ ຜູ້ຮັບ `Error::InvalidLayout` ຫຼື `Error::LengthMismatch`.

ການຈັດການຂຶ້ນກັບ [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) ແລະ [ihash](https://crates.io/crates/ihash), ທັງໝົດສາມາດໃຊ້ໃນ `no_std` ໄດ້. ເມື່ອເປີດໃຊ້ໂຟລເດີ `std`, `FastLocalBloom`, `FastBloom` ແລະ `Ribbon` ຈະເປີດໃຊ້ການເລັ່ງຄວາມໄວແບບເວັກເຕີຂ້າມແພລດຟອມໂດຍອັດຕະໂນມັດຜ່ານ `fearless_simd`; ຖ້າບໍ່ເປີດໃຊ້ ຈະກັບໄປໃຊ້ການຈັດການແບບສະເກລາ.
