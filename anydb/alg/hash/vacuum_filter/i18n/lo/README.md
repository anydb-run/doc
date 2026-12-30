# vacuum_filter

Dynamic Vacuum Filter, ຮອງຮັບການຂຽນ, ການສອດແນມ ແລະ ການລຶບທີ່ມີໂຫຼດສູງ, ສຳລັບສະຖານະການ `no_std` ແລະ ເວັກເຕີໄອ໌ທີ່ພົກພາໄດ້.

ອີງໃສ່ການຈັດທີ່ Alternate Range ແລະ ການແມັບແບບສົມມາດຂອງ Wang & Zhou (VLDB), ຮອງຮັບອັດຕາການໃຊ້ຊ່ອງເກັບຂໍ້ມູນທີ່ສູງໂດຍຍັງຮັກສາຄວາມເປັນທາງກາງໄວ້. ເມື່ອລຳດັບການໄລ່ອອກເກີນຂອບເຂດ, ຈະຍ້ອນກັບການແທນທີ່ທັງໝົດຕາມລຳດັບກົງກັນຂ້າມ ແລະ ສົ່ງຄືນ `Error::Full`, ເພື່ອຮັບປະກັນວ່າກີ່ທີ່ໄດ້ຂຽນໄປແລ້ວຈະບໍ່ຫາຍໄປ.

ມີ `Vf8` ແລະ `Vf16` ທີ່ມີຄວາມກວ້າງຂອງຮອຍນິລະໄສແຕກຕ່າງກັນ, ທັງສອງມີໂຕເຄື່ອງຈັກຈັບຄູ່ຖານເວັກເຕີທີ່ບໍ່ໃຊ້ `unsafe` ນີ້ຍປະກອບໃນ; ໃນສະພາບແວດລ້ອມ `no_std` ຈະໃຊ້ເບື້ອງຫຼັງພື້ນຖານຂອງແພລດຟອມເປົ້າໝາຍໂດຍອັດຕະໂນມັດ.

${ ./bench.md }

## ການໃຊ້ງານ

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // ລຶບກີ່ໜຶ່ງ, ສ່ວນກີ່ອື່ນໆທີ່ໄດ້ຂຽນໄປແລ້ວຍັງຄົງສາມາດເຂົ້າເຖິງໄດ້.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // ການສອດແນມເປັນກຸ່ມໃຊ້ຄ່າ pre-hash ຄືນໃໝ່ ແລະ ໃຊ້ການຈັບຄູ່ເວັກເຕີແບບສະຫຼັບກັນ.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 ຫຼຸດອັດຕາຜິດພາດແບບບວກ, ໂຕເຊື່ອມຕໍ່ຍັງຄົງສົມມາດກັບ Vf8.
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

## ໂຕເຊື່ອມຕໍ່

`Vf8` ແລະ `Vf16` ສະເໜີຊຸດວິທີການທີ່ສົມມາດກັນ:

- `with_capacity(item_n)`: ຈັດສັນຕາຕະລາງຂອງຖັງຕາມຂະໜາດເປົ້າໝາຍ, ຈັດການໂດຍອັດຕະໂນມັດສຳລັບຂະໜາດເປົ້າໝາຍເປັນສູນ ແລະ ຂອບເຂດຂະໜາດນ້ອຍຫຼາຍ.
- `insert_hash(hash)` / `insert_key(key)`: ຂຽນຄ່າທີ່ເຮັດ hash ໄວ້ລ່ວງໜ້າ ຫຼື ຄີ່ຕົ້ນຕໍ; ເມື່ອເກີນຂອບເຂດການໄລ່ອອກ ຈະຍ້ອນກັບທັງໝົດ ແລະ ສົ່ງຄືນ `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: ສຳເລດຊູ fingerprint ຂອງຖັງຫຼັກ ແລະ ຖັງສຳຮອງແບບພຶດຕິກຳ.
- `contains_batch(hash_li, out)`: ຄົ້ນຫາເປັນຊຸດຕາມພາກກຳນົດທີ່ສາມາດໃຊ້ຮ່ວມກັນຂອງ slice input ແລະ output.
- `delete_hash(hash)` / `delete_key(key)`: ລຶບຮອຍສຳເດັດ fingerprint ທີ່ກົງກັນໜຶ່ງອັນ, ສົ່ງຄືນວ່າລຶບສຳເລັດຫຼືບໍ່.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: ອ່ານສະຖານະປັດຈຸບັນ ແລະ ຄ່າໃຊ້ຈ່າຍການເກັບຮັກສາ fingerprint.
- `clear()`: ລຶບຊ່ອງທັງໝົດ ແລະ ຮັກສາຄວາມຈຳທີ່ໄດ້ຈັດສັນໄວ້.

## ປະເພດຂໍ້ຜິດພາດ

- `Error::Full`: ເຖິງຂອບເຂດສູງສຸດຂອງການໄລ່ອອກ ຈຶ່ງບໍ່ສາມາດໃສ່ຕື່ມໄດ້, ໄດ້ຍ້ອນກັບທັງໝົດແລ້ວ.
- `Error::CapacityOverflow`: ການຄຳນວນຂະໜາດເກີນຂອບເຂດຄວາມຈຳທີ່ສາມາດເຂົ້າເຖິງໄດ້.

## ຄຸນສົມບັດ ແລະ ຄວາມຂຶ້ນກັບ

ໂດຍຄັບຄືນຈະເປີດໃຊ້ຄຸນສົມບັດ `std` ເພື່ອເປີດການຈັດສັນຄຳສັ່ງເວັກເຕີ໌ໃນເວລາເຮັດວຽກ; ເມື່ອປິດຄຸນສົມບັດດ້ານຄັບຄືນແລ້ວ ຈະຂຶ້ນກັບ `alloc` ເທົ່ານັ້ນ.

- [ihash](https://crates.io/crates/ihash): ການຄຳນວນ hash ຂອງຄີ່ຕົ້ນຕໍ.
- [fearless_simd](https://crates.io/crates/fearless_simd): ການສຳເລດເວັກເຕີ໌ແບບປອດໄພ ແລະ ພົກພາໄດ້.
