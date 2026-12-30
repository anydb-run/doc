# crc32c_simd

ຊັບສະແກນກວດສອບ Castagnoli ທີ່ເພີ່ມປະສິດທິພາບດ້ວຍ hardware, ສະໜັບສະໜູນການຄິດໄລ່ແບບ streaming ທີ່ບໍ່ມີການຈັດວາງ (zero-allocation) ແບບເສີມເຕີມ ແລະ ການກັບຄືນແບບ table-driven ທີ່ປອດໄພໃນແວດວົງທີ່ບໍ່ມີ standard library.

## ຄວາມສາມາດຫຼັກ

- ເສັ້ນທາງໄວຂອງມັນຊີຣ້ອງ hardware: ຢູ່ໃນ aarch64 ໃຊ້ມັນຊີຣ້ອງ CRC 3 ເສັ້ນພ້ອມກັນ ລວມກັບການຫຍໍ້ shift table ໃນ compile-time, ຢູ່ໃນ x86_64 ໃຊ້ມັນຊີຣ້ອງ SSE4.2 3 ເສັ້ນ ລວມກັບການຈັດຕັ້ງອັດຕະໂນມັດຜ່ານການກວດສອບຄວາມສາມາດໃນ runtime.
- ການກັບຄືນທີ່ປອດໄພໃນ compile-time: ຢູ່ໃນ target ທີ່ບໍ່ຮອງຮັບການເພີ່ມປະສິດທິພາບດ້ວຍ hardware ຫຼື ປິດ std feature ຈະກັບຄືນໄປຍັງການອະທິບາຍ slice lookup table 8 ເສັ້ນທີ່ compile-time ສ້າງໄວ້ ອັດຕະໂນມັດ.
- ເນື້ອ (interface) ແບບ streaming ທີ່ບໍ່ມີການຈັດວາງ: ໃຫ້ crc32c ສຳລັບການກວດສອບຄັ້ງດຽວ, crc32c_append ສຳລັບການຄິດໄລ່ເສີມເຕີມ ແລະ Crc32cHasher ເຊິ່ງເປັນ state machine ທີ່ນຳໃຊ້ຄືນໃໝ່ໄດ້.

## ຕົວຢ່າງການນຳໃຊ້

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // ຄິດໄລ່ເວັກເຕີການທົດສອບມາດຕະຖານຄັ້ງດຽວ
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // ຜົນການຄິດໄລ່ຕໍ່ເນື່ອງແບບ segment ກັບ hasher ແບບ streaming ກົງກັນ
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
