# myers_dist

ໂຮງຄິດໄລ່ Myers ຂະບວນການ bit-parallel ແກ້ໄລ່ໄລຍະຫ່າງການແກ້ໄຂ ແລະ Levenshtein ຂະບວນການແບ່ງຊຸດ Ukkonen ທີ່ມີປະສົບການ, ຮອງຮັບ `no_std`, ມີການຕັດ prefix ແລະ suffix ທີ່ໃຊ້ຄົບກັນ ເຊິ່ງແນໃສ່ [fearless_simd](https://crates.io/crates/fearless_simd) ພ້ອມໃສ່.

ສະຖານະການປະສົບການຫົວໜ່ວຍ ເດີນທາງ Myers ຂະບວນການ bit-parallel, ສະຖານະການປະສົບການຖືກສະກຸນບໍ່ແມ່ນລົບ ແລະ ການຕັດເຂດປະຕິບັດ ເດີນທາງ Ukkonen ຂະບວນການແປກແກ່ງຕົກແຕ່ງແບ່ງຊຸດບໍ່ສະຫມາທິກ, ຄວາມໝາຍກົງກັນຂ້າມກັບ `levenshtein` ແລະ `levenshtein_less_equal` ຂອງ PostgreSQL.

## ການທົດສອບປະສັບທາງ

ສະພາບການທົດສອບແມ່ນ Apple M2 Max, ໃຊ້ໂຄງການ `bench` (ເປີດການເຊັນບໍລິສັດທັງໝົດເພື່ອການປັບປຸງ) ທົດສອບຕົວຈິງ, ຖ້ວຍທາງກວດກາລາງມືຄືກັນ.

- ASCII ຕົວໜ່ວຍ 16: Myers 63.12 ns, ຂະບວນການແປກແກ່ງຕົກແຕ່ງ scalar 250.68 ns (ເລັ່ງ 3.97 ເທື່ອ)
- ASCII ຕົວໜ່ວຍ 64: Myers 277.41 ns, ຂະບວນການແປກແກ່ງຕົກແຕ່ງ scalar 3581.13 ns (ເລັ່ງ 12.91 ເທື່ອ)
- ASCII ຕົວໜ່ວຍ 128: Myers 857.79 ns, ຂະບວນການແປກແກ່ງຕົກແຕ່ງ scalar 18604.90 ns (ເລັ່ງ 21.69 ເທື່ອ)
- ASCII ຕົວໜ່ວຍ 255: Myers 2176.60 ns, ຂະບວນການແປກແກ່ງຕົກແຕ່ງ scalar 69448.55 ns (ເລັ່ງ 31.91 ເທື່ອ)
- Unicode ຕົວໜ່ວຍ 16: ການຕັດຕົວອັກສອນ 80.02 ns, ຮູບປະສົບ 122.71 ns, ຂະບວນການແປກແກ່ງຕົກແຕ່ງ scalar 337.07 ns (ເລັ່ງ 4.21 ເທື່ອ)
- Unicode ຕົວໜ່ວຍ 64: ການຕັດຕົວອັກສອນ 369.12 ns, ຮູບປະສົບ 650.58 ns, ຂະບວນການແປກແກ່ງຕົກແຕ່ງ scalar 4393.22 ns (ເລັ່ງ 11.90 ເທື່ອ)
- Unicode ຕົວໜ່ວຍ 128: ການຕັດຕົວອັກສອນ 1620.96 ns, ຮູບປະສົບ 1163.87 ns, ຂະບວນການແປກແກ່ງຕົກແຕ່ງ scalar 18795.30 ns (ເລັ່ງ 11.60 ເທື່ອ)
- Unicode ຕົວໜ່ວຍ 255: ການຕັດຕົວອັກສອນ 3309.11 ns, ຮູບປະສົບ 4949.59 ns, ຂະບວນການແປກແກ່ງຕົກແຕ່ງ scalar 72872.69 ns (ເລັ່ງ 22.02 ເທື່ອ)
- prefix ທີ່ໃຊ້ຄົບກັນ 256 ໄບ (ຕີກແຕ່ໂພຊິຊັນ 240): ທາງ vector 6.69 ns, ທາງ scalar 95.93 ns (ເລັ່ງ 14.33 ເທື່ອ)

## ຄຸນສົມບັດ

- prefix ແລະ suffix ທີ່ໃຊ້ຄົບກັນ ຖືກຕັດດ້ວຍ SIMD ກ່ອນ, ຮູບປະສົບ UTF-8 ຕັດຕາມຂອບຕົວອັກສອນ, ຫຼຸດຄວາມຍາວການຄິດໄລ່ຫຼັກ
- ປະສົບການຫົວໜ່ວຍ ໃຊ້ຂະບວນການ Myers bit-parallel: ພິດັບສັ້ນເດີນທາງໜ່ວຍດຽວ, ພິດັບກາງເດີນທາງບໍລິສັດສັດ stack ຫຼາຍໜ່ວຍ, ພິດັບຍາວຫຼາຍເກີນ ກັບໄປໃຊ້ການບໍລິສັດເສດເມມໍລີ heap ເມື່ອເປີດ `alloc`
- ຮອງຮັບປະສົບການໃສ່/ຕັດ/ແກ້ໄຂ ທີ່ບໍ່ແມ່ນລົບ ແລະ ການຕັດເຂດປະຕິບັດ, ການຕັດຂວາງຕາມ offset ເທື່ອຈິງຂອງ diagonal, ການຄຳນວນປະສົບການສູນເສຍຖືກຕ້ອງ ແລະ ປະສົບການບໍ່ສະຫມາທິກ
- ໂຮງໂຈດ Rust ທີ່ປອດໄພຖ້ວຍ, ແຜ່ນ `unsafe` ຖືກ, ເມື່ອຖືກ `alloc` ຍັງສາມາດເຮັດວຽກໂດຍບໍ່ມີການບໍລິສັດເສດເມມໍລີ ໃນບໍລິສັດສັດ stack

## ຕົວຢ່າງການໃຊ້

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // ຄິດໄລ່ໄລຍະຫ່າງການແກ້ໄຂ byte ດ້ວຍປະສົບການຫົວໜ່ວຍ (Myers bit-parallel).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // ຄວາມຍາວ prefix ແລະ suffix ທີ່ໃຊ້ຄົບກັນ ດ້ວຍ SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Unicode ໄລຍະຫ່າງການແກ້ໄຂ ສຳລັບຮູບປະສົບ UTF-8.
  let d_uni = try_edit_str("ການທົດສອບຈີເນີ_甲乙丙_suffix", "ການທົດສອບຈີເນີ_甲丁丙戊_suffix").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // ຄິດໄລ່ໄລຍະຫ່າງ Levenshtein ທີ່ມີປະສົບການ ຄ່ວາມໝາຍກົງກັນຂ້າມກັບ PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // ຍືດປະສົບການລົບ.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## ຄຳອະທິບາຍ interface

- `Cost`: ໂຄງສ້າງປະສົບການບໍ່ແມ່ນລົບ, ປະກອບ `ins`, `del`, `sub` ແລະ `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: ແບ່ງປັນ blunder, ລວມ `NegativeCost`, `InputTooLong`, `Overflow`, ຮັບໃຊ້ `Display` ແລະ `core::error::Error`
- `edit_bytes`: ຄິດໄລ່ໄລຍະຫ່າງການແກ້ໄຂ byte ດ້ວຍປະສົບການຫົວໜ່ວຍ (ຕ້ອງເປີດໂຄງການ `alloc`)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: ຄິດໄລ່ໄລຍະຫ່າງການແກ້ໄຂປະສົບການຫົວໜ່ວຍ ທີ່ສາມາດກັບຄ່າ blunder, ຮອງຮັບ `no_std` ທີ່ບໍ່ມີການບໍລິສັດເສດເມມໍລີ
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: ຄິດໄລ່ໄລຍະຫ່າງການແກ້ໄຂປະສົບການທີ່ຖືກຕ້ອງ ດ້ວຍປະສົບການໃສ່/ຕັດ/ແກ້ໄຂ ທີ່ບໍ່ແມ່ນລົບ
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: ຄິດໄລ່ໄລຍະຫ່າງການແກ້ໄຂ ທີ່ມີການຕັດເຂດປະຕິບັດ, ກັບຄ່າ `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: ຄິດໄລ່ຄວາມຍາວ prefix ແລະ suffix ທີ່ໃຊ້ຄົບກັນ ແບບຫຼາຍທີ່ສຸດ ໂດຍໃຊ້ vector instruction
