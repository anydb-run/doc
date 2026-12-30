# nt_bench

ເມື່ອປະເມີນ parser ແລະ library serialization, ການນັບພຽງແຕ່ເວລາທີ່ໃຊ້ບໍ່ສາມາດສະທ້ອນຄວາມກົດດັນຫນ່ວຍຄວາມຈຳທີ່ເກີດຈາກການຈັດສັນ heap

`nt_bench` ໃຫ້ມາດຕະບົດທຽບສຳລັບ [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) ແລະ [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

ໂດຍໃຊ້ [`nested-text`](https://docs.rs/nested-text) ເປັນ baseline, ວັດແທກພ້ອມກັນທັງເວລາສະເລ່ຍ ແລະ ຈຳນວນການຈັດສັນ heap ຕໍ່ການດຳເນີນການ

ກ່ອນສິ້ນສຸດ benchmark, ກວດສອບໄຂວ້ກັນຜົນຂອງ deserialization ແລະ serialization round-trip, ເພື່ອຮັບປະກັນວ່າທັງສອງຝ່າຍທີ່ປຽບທຽບມີຄວາມໝາຍສອດຄ່ອງກັນ

## ການໃຊ້ງານ

```bash
cargo run --profile bench -p nt_bench
```

ຕົວຢ່າງຖືກສ້າງໃນຫນ່ວຍຄວາມຈຳ: 200 ລາຍການ dictionary ທີ່ຊ້ອນກັນ, ແຕ່ລະລາຍການປະກອບມີ string ສອງອັນ, list ສາມອົງປະກອບ ແລະ sub-dictionary ສອງ key (ໃນນັ້ນ `desc` ເປັນຄ່າ multi-line ສາມແຖວ)

ແຕ່ລະການດຳເນີນການ warm-up 10 ຄັ້ງກ່ອນ, ແລ້ວຈັບເວລາ 200 ຮອບ, ພິມເວລາສະເລ່ຍ ແລະ ຈຳນວນການຈັດສັນຕໍ່ການດຳເນີນການໜຶ່ງຄັ້ງ

## ການປຽບທຽບປະສິດທິພາບ

ວັດແທກຕົວຈິງໃນ `aarch64`, `--profile bench`（`opt-level = 3`、`lto = "fat"`、`codegen-units = 1`）：

| ການປະຕິບັດ                    | ການປະຕິບັດໃນຄັ້ງນີ້            | [`nested-text`](https://docs.rs/nested-text) | ຈຳນວນຄັ້ງການຈັດສິນ |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| ການກວດສອບຄວາມຖືກຕ້ອງຂອງຮູບແບບ | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849        |
| ການວິເຄາະເປັນໄມ້ຄ່າ           | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849      |
| ການຍ່ອຍຮູບ（ມີເຈົ້າ）         | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682    |
| ການຍ່ອຍຮູບ（ໃຊ້ມື້ຢາມ）       | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682      |
| ການເຊີຍຮູບ                    | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415        |

ເວລາທີ່ໃຊ້ແບບສົມບູນແປປ່ຽນຕາມຮາດແວ ແລະ ພາລາມິເຕີການຄອມໄພລ໌, ການປຽບທຽບແບບຄູນໃນແນວນອນມີຄຸນຄ່າອ້າງອີງຫຼາຍກວ່າ

## ຄຳອະທິບາຍ

- baseline ໃຊ້ `loads`, `from_str` ແລະ `to_string` ຂອງ `nested-text`, ແລະ ຢູ່ໃນການຕັ້ງຄ່າການສ້າງແບບ optimize ດຽວກັນກັບ repository ນີ້
- ຈຳນວນການຈັດສັນຖືກນັບຜ່ານ wrapper `GlobalAlloc`, `alloc` ແລະ `realloc` ນັບຢ່າງລະໜຶ່ງຄັ້ງ
- ຕົວຢ່າງຖືກສ້າງໃນຫນ່ວຍຄວາມຈຳ, ບໍ່ອ່ານ/ຂຽນດິສ, ຕັດການລົບກວນຈາກການອ່ານ/ຂຽນໄຟລ໌ອອກ
- ກ່ອນສິ້ນສຸດ, ກວດສອບວ່າຜົນ deserialization ຂອງສອງ implementation ຄືກັນ, ສະບັບ borrowed ແລະ owned ມີຄ່າຕາມ field ດຽວກັນ, ແລະ output ຂອງ serialization ສາມາດ parse ແບບ round-trip ໄດ້
