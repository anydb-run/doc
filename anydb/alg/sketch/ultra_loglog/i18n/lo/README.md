# ultra_loglog

ໂຊມ UltraLogLog ສຳລັບການຄາດຄະເນ cardinality ທີ່ຮອງຮັບ `no_std` ແລະ `alloc`, ນຳໃຊ້ການເຄືອບ register 8 ບິດ ແລະ ການຄາດຄະເນ FGRA ສູດປິດ ທີ່ Otmar Ertl ໄດ້ນຳສະເໜີໃນ VLDB 2024.

ໃຊ້ [fearless_simd](https://crates.io/crates/fearless_simd) ເພື່ອເລັ່ງການລວມ register ດ້ານ vector, ໃຊ້ [libm](https://crates.io/crates/libm) ເພື່ອໃຫ້ການຄິດໄລ່ສຳນັກຄະນິດໄລຍະທີ່ບໍ່ຕ້ອງການ standard library, ແລະ ໃຊ້ [ihash](https://crates.io/crates/ihash) ເພື່ອໃຫ້ byte hash ເປັນຄ່າ default.

## ການປະເມີນสมรรถภาพ

ຜົນວັດແທກແທ້ຈິງຂອງການ run benchmark ເທື່ອນ release build ເທື່ອນ Apple Silicon ແມ່ນດັ່ງນີ້.

Throughput ການລວມ (ປຽບທຽບລະຫວ່າງ vector ແລະ scalar reference):

- `p=10` (register 1024 ໄບ): vector `91.5 ns` (`11.19 GB/s`), scalar `941.9 ns`, speedup `10.30x`
- `p=12` (register 4096 ໄບ): vector `370.9 ns` (`11.04 GB/s`), scalar `4150.9 ns`, speedup `11.19x`
- `p=14` (register 16384 ໄບ): vector `1488.4 ns` (`11.01 GB/s`), scalar `26190.1 ns`, speedup `17.60x`

Throughput ການ insert ເທື່ອດຽວ ແລະ ການ insert batch 4-way unrolled (random 64-bit hash 1 ລ້ານເທື່ອ):

- `p=10`: single `1.75 ns/op` (`570.5 M/s`), batch `1.59 ns/op` (`630.5 M/s`)
- `p=12`: single `2.32 ns/op` (`431.2 M/s`), batch `2.16 ns/op` (`463.4 M/s`)
- `p=14`: single `3.79 ns/op` (`263.6 M/s`), batch `3.44 ns/op` (`290.7 M/s`)

ການປະເມີນຄວາມຖືກຕ້ອງ (cardinality `100000`, 256 ກຸ່ມທົດລອງເປັນເອກະລາກ):

- `p=10` (memory 1024 ໄບ): average deviation `-0.034%`, ວັດແທກ RSE `2.304%`, ຄ່າທິດສະດີ `2.444%`, HyperLogLog ທີ່ໃຊ້ memory ດຽວກັນຄ່າທິດສະດີ `3.250%`
- `p=12` (memory 4096 ໄບ): average deviation `-0.162%`, ວັດແທກ RSE `1.200%`, ຄ່າທິດສະດີ `1.222%`, HyperLogLog ທີ່ໃຊ້ memory ດຽວກັນຄ່າທິດສະດີ `1.625%`

## ຕົ້ນຕໍ

- ຊ່ວງຄ່າ precision ແມ່ນຈຳກັດຢູ່ `4..=20`, ຖ້າເກີນຊ່ວງ ຫຼື precision ບໍ່ກົງກັນ ຈະກັຄ່າ error ຄົບຖ້ວນ
- Register 1 ໄບ ເຄືອບດ້ວຍ `(k << 2) | h`, `0` ໝາຍເຖິງ slot ທີ່ຫວ່າງ, 6 ບິດເທິງຈຳລຸດ main rank, 2 ບິດລຸ່ມຈຳລຸດ secondary history bits
- Insert ແລະ merge ໃຊ້ກົດການ move register ງຸ່ມດຽວກັນ, ປະຕິບັດກົດ commutative, associative, ແລະ idempotent
- Merge kernel ເຮັດດ້ວຍ vector instruction ທີ່ບໍ່ມີ branch, ສະຫຼະຢ່າງ byte-to-byte ກັບ scalar reference
- ມີ serialization format ທີ່ມີ magic number, version, reserved field, ແລະ ກວດ register validity, ຮອງຮັບ zero-copy borrow view ສຳລັບການຄາດຄະເນໂດຍກົງ
- ໃນ Rust ທີ່ secure ທັງໝົດ, ຮັບໃຊ້ `unsafe` ເປັນສູນ

## ຕົວຢ່າງການໃຊ້

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // ຂຽນ key ທີ່ມີການຕ້ານທັນກັນເຂົ້າໄປໃນ 2 sketch ເອກະລາກ.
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

  // ໃຊ້ vector register merge.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // serialize ແລະ ກວດກາ/ອ່ານດ້ວຍ zero-copy borrow view.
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

## ແປງການໃຊ້ API

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: ຄ່າຄົງທີ່ຂອງຂອບເຂດ precision ແລະ ດັ່ງຂອງ header ສຳລັບ serialization
- `UltraLogLog`: sketch ສຳລັບການຄາດຄະເນ cardinality ທີ່ມີປ່ຽນ, ໃຫ້ `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: zero-copy read-only view ທີ່ໄດ້ຈາກ serialized bytes, ໃຫ້ `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: ຟັງຊັນ merge register bytes ເທື່ອນ in-place ທີ່ໃຊ້ vector instruction
- `merge_bytes_scalar`, `merge_reg_scalar`: scalar reference merge function, ເພື່ອໃຊ້ກວດກາ ແລະ ປຽບທຽບ
- `Error`: error enum ທີ່ກັບໃນກໍລະນີ parameter ບໍ່ຖືກ, merge ແລະ deserialization ຜິດປົກກະຕິ, ມີ `Display` ແລະ `core::error::Error`
