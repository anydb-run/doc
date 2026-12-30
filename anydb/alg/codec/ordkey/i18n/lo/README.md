# ordkey

ຄັງການເຂົ້າລະຫັດກຸນແບບ tuple ທີ່ເປັນ bijection ແລະຮັກສາລຳດັບ ສຳລັບ storage engine, ຊັ້ນ index ແລະ object metadata, ຮອງຮັບ `no_std` ແລະ Rust ທີ່ປອດໄພທັງໝົດ, ໃຊ້ [fearless_simd](https://crates.io/crates/fearless_simd) ເພື່ອເລັ່ງການສະແກນໄບຕ໌ສູນ ແລະການປ່ຽນບິດແບບ NOT.

ຕອບສະໜອງ injectivity, ຄຸນສົມບັດບໍ່ມີ prefix ແລະ strict order-preserving isomorphism, ການຕໍ່ tuple ໃດໆສາມາດ decode ແບບ reversible ໄດ້ຢ່າງເປັນເອກະລັກ, ບໍ່ມີ heuristic delimiter ຫຼືການເດົາການຕັດທອນ.

## ຄຸນລັກສະນະ

- ການແຜນທີ່ແບບລໍາດັບທັງໝົດສໍາລັບຕົວເລກຄວາມກວ້າງຄົງທີ່: ຄອບຄຸມເລກຖ້ວນບໍ່ມີເຄື່ອງໝາຍ, ເລກຖ້ວນມີເຄື່ອງໝາຍທີ່ສະຫຼັບບິດເຄື່ອງໝາຍ, ເລກຈຸດລອຍ IEEE-754 ແບບລໍາດັບທັງໝົດ ແລະ ຄ່າບູນ, ພ້ອມທັງຮອງຮັບຮູບແບບລໍາດັບຫຼຸດລົງຢ່າງເຂັ້ມງວດທີ່ເປັນການປີ້ນບິດ
- ການເຂົ້າລະຫັດແບບຫຼີກລ່ຽງສູນຂອງໄບຕ໌ແບບຄວາມຍາວປ່ຽນ: ລໍາດັບຂຶ້ນຈະແປງ `0x00` ເປັນ `0x00 0xFF` ແລະ ສິ້ນສຸດດ້ວຍ `0x00 0x00`, ການປ້ອນໄບຕ໌ປົກກະຕິທີ່ບໍ່ມີສູນພຽງແຕ່ເພີ່ມຄ່າໃຊ້ຈ່າຍ 2 ໄບຕ໌, ສ່ວນລໍາດັບລົງແມ່ນຄອມພລິເມນຕ໌ບິດທີ່ແນ່ນອນຂອງມັນ
- ຂອບເຂດເທິງຂອງຄຳນຳໜ້າທີ່ແນ່ນອນ: `prefix_end` ແລະ `bytes_prefix_bounds` ຄິດໄລ່ຂອບເຂດເທິງແບບບໍ່ລວມທີ່ນ້ອຍທີ່ສຸດ, ການປ້ອນ `0xFF` ທັງໝົດຈະສົ່ງຄືນ `None` ຢ່າງຊັດເຈນ, ຫຼີກລ່ຽງການວົນກັບຄືນຢ່າງງຽບໆ
- ແປງລະບຽບແບບຄືບຄ່ອງ: `KeyCursor` ແລະ ເຄື່ອງແປງ byte ບໍ່ຮັບການຕັດທຳນຽມ, ການແປງຕົວຄືນບໍ່ຖືກຕ້ອງ, ຄ່າ boolean ບໍ່ຊ້ຳ, ແລະ byte ທີ່ເຫຼືອຢູ່ທ້າຍ
- ເປີມຳຮູ້ນທີ່ບໍ່ມີ `unsafe`, ສາມາດລະບຳກຳນົດໄດ້ໃນແວດແວ້ນ `no_std` ພ້ອມ `alloc`

## ຕົວຢ່າງການໃຊ້

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // ແປງລະບຽບ tuple ເວີຊັນຂອງວັດຖຸປະສົມ: (ຕົວເລືອກ domain, ຈຳເລກ bucket, ຄຳສັບວັດຖຸ, ຕົວເລືອກເວລາແບບຫຼຸດ).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // ຄິດໄລ່ຊ່ວງ prefix ຍາກເປີດເຄິ່ງແບບແມ່ນຢູ່, ກະຕຶກສຳລັບການປະຫານ scan ໂດຍການຫັນ separator.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## ຄຳອະທິບາຍ interface

- `KeyEncoder`: ເຄື່ອງແປງລະບຽບ tuple ແບບເຕັມຮ່າງ, ຮອງຮັບແບບລຳດັບຂຶ້ນ ແລະ ລຳດັບລົງຂອງເຄື່ອງມືພື້ນຖານ, ຂຽນ byte string ທີ່ມີຕົວຈົບ ແລະ prefix ທີ່ບໍ່ມີຕົວຈົບ
- `KeySink`: ແບບປະກອບອອກຂອງເຄື່ອງແປງ, ຈັບເຈາະ default ແມ່ນ `Vec<u8>`
- `KeyCursor`: ເຄື່ອງແປງຕົວຄືນແບບລຳດັບທີ່ບໍ່ຕ້ອງຕື່ນ byte, `finish` ກວດກາບໍ່ມີ byte ທີ່ເຫຼືອຢູ່ທ້າຍແບບຄືບຄ່ອງ
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: ຟັງຊັນແປງລະບຽບ ແລະ ແປງຕົວຄືນ byte field ແບບເອກະລາດ
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: ຟັງຊັນຄິດໄລ່ຂີດເທິງຂອງ prefix ຍາກເປີດເຄິ່ງແບບແມ່ນຢູ່, ສັງເກດເພີ່ມໃບໃດ, ຄຳສັບຫຼັງຕໍ່ ແລະ ຄິດໄລ່ຊ່ວງ
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: ຟັງຊັນແປງລະບຽບ ແລະ ແປງຕົວຄືນ stack array ຈຳນວນ byte ຕັ້ງຄ່າ ທີ່ບໍ່ຕ້ອງຕື່ນ byte
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: ຟັງຊັນເສິມປະຫານ byte ແບບ vectorized ແລະ ຄຸມບວກ bit ແຕ່ລະ bit
- `Error`: ຕົວຕັ້ງຄ່າຂອງການຜິດພາດໃນການແປງລະບຽບ ແລະ ແປງຕົວຄືນ, ຈັບເຈາະ `Display` ແລະ `core::error::Error`
