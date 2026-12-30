# tier_codec

ຫ້ອງສະໝຸດການບີບອັດ ແລະ ຖອດລະຫັດແບບຫຼາຍຊັ້ນ ສຳລັບເຄື່ອງຈັກຈັດເກັບຂໍ້ມູນແກນດຽວ. ອີງຕາມລັກສະນະຂອງຂໍ້ມູນເຂົ້າ ແລະ ຊັ້ນການຈັດເກັບ ເພື່ອເລືອກເກັບແບບຕົ້ນສະບັບ, ບີບອັດດ້ວຍ LZ4 ຫຼື Zstd.

## ຄຸນສົມບັດຫຼັກ

- `LocalTierCodec` ສາມາດນຳໃຊ້ໄດ້ສະເພາະໃນເທຣດທີ່ສ້າງມັນຂຶ້ນເທົ່ານັ້ນ. `with_local_tier_codec` ໃນການຢືມຄັ້ງທຳອິດ ຈະສ້າງ codec ທີ່ຈັດລຽງແລ້ວຢູ່ເທິງ heap, ຈາກນັ້ນນຳມາໃຊ້ຊ້ຳໃນເທຣດດຽວກັນ, ແລະປ່ອຍຄືນເມື່ອເທຣດອອກ. ການຢືມຊ້ອນກັນຈະຄືນຄ່າ `CodecBusy`. ການຖອດລະຫັດເຟຣມດິບບໍ່ຈຳເປັນຕ້ອງເລີ່ມຕົ້ນ codec.
- ການກວດຫາ magic number ແລະ ເອນໂທຣປີສູງ: ຈຳນອງ magic number ຂອງຂໍ້ມູນທີ່ຖືກບີບອັດແລ້ວເຊັ່ນ JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD ໂດຍອັດຕະໂນມັດ ແລະ ຂ້າມໂດຍກົງ, ສຳລັບຂໍ້ມູນອິນພຸດຂະໜາດໃຫຍ່ ຈະສຸ່ມຕົວຢ່າງເພື່ອວິເຄາະ entropy ໂດຍໃຊ້ FearlessSIMD, ຮອງຮັບການສົ່ງຕໍ່ inherited_high_entropy ເພື່ອຫຼີກລ່ຽງການກວດຫາຊ້ຳ.
- ຜົນປະໂຫຍດ ແລະ ການປ້ອງກັນຄວາມປອດໄພ: ວ່າອັດຕາການບີບອັດໜ້ອຍກວ່າປະມານ 3.125% ຫຼື ຂໍ້ມູນອິນພຸດມີຂະໜາດນ້ອຍ ຈະກັບຄືນໃຊ້ Raw ໂດຍອັດຕະໂນມັດ; ກວດສອບຂອບເຂດສູງສຸດຂອງການແກະລະຫັດ ແລະ ໜ້າຕ່າງການແກະລະຫັດຢ່າງເຂັ້ມງວດເພື່ອປ້ອງກັນ decompression bomb.

## ຕົວຢ່າງການໃຊ້ງານ

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
