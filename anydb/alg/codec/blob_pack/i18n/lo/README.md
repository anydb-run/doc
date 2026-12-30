# blob_pack

ຊຸດຂໍ້ມູນແບບບໍ່ປ່ຽນແປງສຳລັບຄັງຂໍ້ມູນໂອບເຈັກຕ໌ແບບໄຟລ໌ຂະໜາດນ້ອຍຈຳນວນຫຼາຍ ແລະ ລາຍບັນທຶກກີ-ວ່າລູ, ສ້າງດ້ວຍ Rust ທີ່ປອດໂອນທັງໝົດ ແລະ ປະທັບຕົວ `no_std` ເປັນຕົວ. ກະໂອນ [ptr_mph](https://crates.io/crates/ptr_mph) ແລະ [eliasfano](https://crates.io/crates/eliasfano) ເພື່ອສ້າງອິນເດັກສທ້າຍທີ່ໃກ້ແຄມ, ນຳ CRC32C ລັງເຄື່ອນມາທັດເກັບຄວາມຄົບຖ້ວນຂອງການອ່ານຊ່ວງດຽວ ແລະ ປ້ອງກັນຂໍ້ມູນຄວາມຜິດພາດສຽງແດງສູນຊຶ່ງ.

ກະໂອນໄຟລ໌ຂະໜາດນ້ອຍພື້ນສູນໜຶ່ງຄະນັນຄິດຕົກທາງຂົງເຂດໃຫ້ເປັນໂອລຽມບັນທຶກແບບອ່ານພຽງ, ຄ້າຍຄຸນຄ່າຂອງ inode ຈຳນວນຫຼາຍໃນລະບົບໄຟລ໌ພື້ນບາດ ແລະ ໃຫ້ແກ້ແບຣວກກ່ຽວກັບການຖີບພື້ນທີ່ຂອງຕົວປັບແຕ່ງທີ່ບໍ່ມີສະຖານະ.

## ຄຸນສົມບັດ

- ຂຽນເພີ່ມຕາມຂົງເຂດ: `PackBuilder` ປະທັບຕົວການຕັ້ງຂົງເຂດ 64 ບາຍດ໌ ຫາ 64 KiB ແບບກຳລັງຂອງສອງ, ໂລກແຕ່ລະໂຄງສ້າງດ້ວຍເລກລາຍການ, ຂະໜາດ ແລະ ຕົວກວດ CRC32C
- ອິນເດັກສທ້າຍທີ່ໃກ້ແຄມ: ແກ້ໃຊ້ [ptr_mph](https://crates.io/crates/ptr_mph) ເຊິ່ງເປັນ minimal perfect hash ແລະ [eliasfano](https://crates.io/crates/eliasfano) ເຊິ່ງເປັນການເລກລາຍການທີ່ຫຼຸດໄປ, ກະໂອນ 48 ບາຍດ໌ `PackTrailer` ດ້ວຍ CRC32C ລັງເຄື່ອນ slicing-by-8
- ອ່ານຊ່ວງດຽວປ້ອງກັນຂໍ້ມູນຄວາມຜິດພາດສຽງແດງ: `PackIndexRef::locate` ແລະ ເອກະລາບແບບ vectorized `locate_batch` ຕັ້ງໂຄງໂປ່ງການອ່ານຊ່ວງພໍໃຈໃນເວລາຄົງທີ່, `decode_needle_record` ຕົກແຕ້ງເລກລາຍການ, ຂະໜາດ ແລະ CRC32C ຢ່າງຊັດເຈນ, ກີທີ່ບໍ່ມີຈະບໍ່ກັບຄືນສຽງແດງ
- ວິວທັງໂອລຽມທີ່ບໍ່ໃຊ້ຈຸດຢູ່ຄືນ: `PackView` ໃຫ້ອ່ານຕາມເລກລາຍການ ແລະ ຕົວດູງກວດສອບລຳດັບ
- ຄຳລະບຽບການຖີບພື້ນທີ່ແບບແນ່ນອນ: `CompactionPicker` ເລືອກໂອລຽມຕາມອັດຕາການຢູ່ແບບປ່ຽນແປງຕໍ່າ, ຫຼຸດຜ່ອນຂໍ້ມູນທີ່ຖີບໄດ້ຮ້ອຍແມ່, ແລະ ເລກໂອລຽມປ່ຽນແປງຕໍ່າ ໃນເງື່ອນໄຂ IO ທີ່ມີຢູ່
- ສ້າງແບບບໍ່ໃຊ້ `unsafe` ທັງໝົດ, ປະທັບຕົວ `no_std` ເພີ່ມ `alloc`

## ຕົວຢ່າງການໃຊ້

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // ຕັ້ງຂົງເຂດ 64 ບາຍດ໌ ເພື່ອສ້າງໂອລຽມຂອງໂອບເຈັກຕ໌ຂະໜາດນ້ອຍ.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // ວິວທັງໂອລຽມໃນແມ່ມໍທີ່ບໍ່ໃຊ້ຈຸດຢູ່ຄືນ ສຳລັບການຖາມຫາ.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // ຕົກແຕ້ງການອ່ານຊ່ວງດຽວຈາກຫ່າງໄປ ຜ່ານຕົວສິ້ນສຸດ ແລະ ອິນເດັກສ.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // ເລືອກໂອລຽມສຳລັບການຖີບພື້ນທີ່ແບບແນ່ນອນ.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## ຄຳອະທິບາຍ interface

- `PackBuilder`: ຂຽນເພີ່ມໂອບເຈັກຕ໌ຂະໜາດນ້ອຍ ແລະ ສ້າງຮູບແບບ byte ຕົວດຽວທີ່ມີເນື້ອຫາ, ອິນເດັກສທ້າຍ ແລະ ຕົວສິ້ນສຸດ
- `PackTrailer`: ຕົວສິ້ນສຸດແບບ 48 ບາຍດ໌ ທີ່ກຳນົດໄວ້ ສ້າງ ແລະ ຕົກແຕ້ງ, ຕົກແຕ້ງ magic number, ເວີຊັນ, ເວທີປ້ອງກັນ, ການຕັ້ງຂົງເຂດ ແລະ CRC32C
- `PackIndexRef`: ວິວທີ່ບໍ່ໃຊ້ຈຸດຢູ່ຄືນ ແທ້ພໍ່ຕົວສິ້ນສຸດ ແລະ ອິນເດັກສທ້າຍ, ໃຫ້ `locate` ແລະ `span_at_phys`
- `PackView` ແລະ `PackIter`: ວິວທັງໂອລຽມທີ່ບໍ່ໃຊ້ຈຸດຢູ່ຄືນ ແລະ ຕົວດູງກວດສອບລຳດັບ
- `decode_needle_record`: ຕົກແຕ້ງເລກລາຍການ, ຂະໜາດ ແລະ CRC32C ຂອງຂໍ້ມູນຂອງການອ່ານຊ່ວງດຽວຈາກຫ່າງໄປ
- `CompactionPicker`, `CompactionPolicy` ແລະ `PackStat`: ແບຣວກກ່ຽວກັບການຖີບພື້ນທີ່ທີ່ບໍ່ມີສະຖານະ
- `Error`: ຕົວແບບຂໍ້ເຄັດຂອງການສ້າງ, ຕົກແຕ້ງ ແລະ ຕົກແຕ້ງ, ປະທັບຕົວ `Display` ແລະ `core::error::Error`
