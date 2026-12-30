# phonetic_code

ດັບເບສອັດໂນມືຢູ່ເງົາເພດດັ້ງເດີມທີ່ບໍ່ຕ້ອງການຂໍ້ຕົກແຍກພາຍນອກເລີຍ (`no_std`), ກົດເກນ ແລະ ລຳດັບຜົນອອກສອດຄ່ອງຢ່າງຄົບຖ້ວນກັບ `contrib/fuzzystrmatch` ຂອງ PostgreSQL, ລວມມີ Soundex, Metaphone ຄື້ນດຽວ, Double Metaphone ແລະ ລະຫັດສຽງຫົກຕົວ Daitch-Mokotoff.

- [ຄຸນສົມບັດ](#ຄຸນສົມບັດ)
- [ຕົວຢ່າງການໃຊ້ງານ](#ຕົວຢ່າງການໃຊ້ງານ)
- [ຄຳອະທິບາຍອິນເຕີເຟດ](#ຄຳອະທິບາຍອິນເຕີເຟດ)

## ຄຸນສົມບັດ

- ບໍ່ຕ້ອງການຂໍ້ຕົກແຍກພາຍນອກ, ບໍ່ມີໂຄດ `unsafe` ເລີຍ, ຕ້ອງການພຽງແຕ່ `core` ແລະ `alloc`
- `soundex` ສົ່ງຄືນລະຫັດສີ່ໄບ; ເມື່ອບໍ່ມີອັກສອນ ASCII ຈະສົ່ງຄືນໄບສູນສີ່ໄບ, ພຶດຕິກຳສອດຄ່ອງກັບ PostgreSQL
- `soundex_difference` ນັບຈຳນວນຕຳແໜ່ງທີ່ຄືກັນໃນຮູບແບບບິດລະຫວ່າງລະຫັດ Soundex ສອງຄ່າ (`0..=4`)
- `metaphone` ກວດສອບຂອບເຂດ 255 ໄບຂອງຄວາມຍາວຂໍ້ຄວາມເຂົ້າ ແລະ ຂໍ້ຄວາມອອກຢ່າງເຂັ້ມງວດ, ສົ່ງຄືນຂໍ້ຜິດພາດຜ່ານ `PhoneticErr`
- `double_metaphone` ດີໂຄດ `Ç`/`ç` ແລະ `Ñ`/`ñ` ໃນຮູບແບບ UTF-8 ແລະ ຂະຈັດການຕຶກຕັ້ງຂອງໄບເລີ່ມຕົ້ນທີ່ບໍ່ແມ່ນລາຕິນ, ສົ່ງຄືນລະຫັດຫຼັກສີ່ໄບ ແລະ ລະຫັດທາງເລືອກທີ່ອາດຈະແຕກຕ່າງ
- `daitch_mokotoff` ແບ່ງຊຶ້ນຕາມກົດເກນການຈັດກຸ່ມໄບເລີ່ມຕົ້ນ ແລະ ສົ່ງຄືນລະຫັດສຽງຫົກຕົວທັງໝົດຕາມລຳດັບການທ່ອງຕາມຕົ້ນໄມ້ຂອງ PostgreSQL

## ຕົວຢ່າງການໃຊ້ງານ

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // ຄຳນວນລະຫັດ Soundex ສີ່ໄບ ແລະ ຄວາມຄ້າຍຄືກັນໃນຮູບແບບບິດ.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // ຄຳນວນ Metaphone ຄື້ນດຽວ, ແລະ ກວດສອບຂໍ້ຈຳກັດ 255 ໄບ ພ້ອມທັງຜົນອອກທີ່ບໍ່ເປັນສູນ.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // ຄຳນວນລະຫັດຫຼັກ, ລະຫັດທາງເລືອກ ແລະ ຜົນການປັບໃຫ້ເປັນມາດຕະຖານ UTF-8 ຂອງ Double Metaphone.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("ສະບາຍດີ"), (String::new(), None));

  // ສົ່ງຄືນລະຫັດສຽງ Daitch-Mokotoff ຫົກຕົວຕາມລຳດັບຂອງ PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## ຄຳອະທິບາຍອິນເຕີເຟດ

- `soundex(input: &str) -> [u8; 4]`: ສ້າງລະຫັດ Soundex ສີ່ໄບ (ເມື່ອບໍ່ມີອັກສອນ ASCII ຈະສົ່ງຄືນ `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: ຄຳນວນຈຳນວນຕຳແໜ່ງທີ່ຄືກັນລະຫວ່າງລະຫັດ Soundex ສອງຄ່າ (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: ສ້າງ Metaphone ຄື້ນດຽວ, ຈຳກັດຂໍ້ຄວາມເຂົ້າ ແລະ ຂໍ້ຄວາມອອກບໍ່ໃຫ້ເກີນ 255 ໄບ
- `double_metaphone(input: &str) -> (String, Option<String>)`: ສ້າງລະຫັດຫຼັກສີ່ໄບ ແລະ ລະຫັດທາງເລືອກທີ່ອາດຈະແຕກຕ່າງ
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: ສ້າງລະຫັດສຽງ Daitch-Mokotoff ຫົກຕົວທັງໝົດຕາມລຳດັບຂອງ PostgreSQL
- `PhoneticErr`: ເອັນູເມີຣັດຂໍ້ຜິດພາດ, ລວມມີ `InputTooLong`, `OutputTooLong` ແລະ `ZeroOutputLen`, ຈັດການ `Display` ແລະ `core::error::Error`
