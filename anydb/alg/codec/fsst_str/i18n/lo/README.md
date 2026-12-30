# fsst_str

ຫໍ່ໜ່ວຍກົດດັນຂໍ້ຄວາມສັ້ນອີງໃສ່ອັນກໍຣິທຶມ FSST ຕາຕະລາງສັນຍາລັກສະຖິດ ຮອງຮັບການແກ້ກົດດັນແຕ່ລະບັນທຶກແບບເອກະລາດ ແລະ ສະພາບແວດລ້ອມທີ່ບໍ່ມີຫໍ່ໜ່ວຍມາດຕະຖານ.

ເໝາະສົມກັບຂໍ້ຄວາມສັ້ນທີ່ມີການຊ້ຳສູງ ເຊັ່ນ URL, ເສັ້ນທາງໄຟລ໌, ກະແຈຜູ້ເຂົ້າໃຊ້ ແລະ ເຂດຂໍ້ມູນລາຍງານ.

ໃຊ້ [fearless_simd](https://crates.io/crates/fearless_simd) ກວດສອບໄບຕ໌ທີ່ຖືກຫຼີກລ່ຽງ ແລະ ໄຫຼ່ເສັ້ນທາງການກັອບປີ້ສັນຍາລັກແບບບໍ່ມີແຂວງໃນບລັອກຂໍ້ມູນທີ່ບໍ່ມີການຫຼີກລ່ຽງ.

${ ./bench.md }

## ຄຸນສົມບັດ

- ແກ້ກົດດັນຂໍ້ຄວາມສັ້ນແຕ່ລະບັນທຶກແບ
- ຝຶກ static symbol table ຫຼາຍຮອບ, ເລືອກສະກຸນອັກສອນສັ້ນທີ່ມີພະລັງສູງຕາມປະໂຫຍດ
- ການ serialise static symbol table ແບບແນ່ນອນ ແລະ ເຂັ້ມງານ ແລະ ກວດກາແບບເຂັ້ມງານ, ລະດັບເຂົ້າທີ່ເປັນບໍ່ດີຈະກັບຄືນຄວາມຜິດພາດ ບໍ່ໄປ crash
- ການ scan ເຄື່ອງ escape ໃຊ້ SIMD ທີ່ປ່ຽນໄດ້ ແລະ ບໍ່ມີຄວາມສ່ຽງ, ໂດຍເນີນໃຊ້ກວດສອບ instruction set ໃນເວລາໃຊ້ງານ, ຫັກກະດັບ default feature ກໍ່ສາມາດໃຊ້ໄດ້ໃນສະພາບແວດ໌ທີ່ບໍ່ມີ standard library
- ເຄື່ອງຈັກບໍ່ມີຄວາມສ່ຽງ zero, ບໍ່ມີ dependencies ດວງອື່ນໃນເວລາໃຊ້ງານ

## ບົດວິນິຍາມການໃຊ້

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // ຝຶກ static symbol table ຈາກ sample
  let compressor = Compressor::train(&sample_li);
  // ສ້າງ static symbol table ແບບແນ່ນອນ ແລະ ກວດກາການປີກອຸດຕາອີກຄັ້ງແບບເຂັ້ມງານ
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // ໃຊ້ output buffer ອີກຄັ້ງຣັບເຮັດ compress ແລະ decompress
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## ບົດວິນິຍາມ interface

### Compressor

- `train`：ຮັບ sample slice, ເຮັດຫຼາຍຮອບຝຶກ ແລະ ສ້າງ compressor
- `compress`：ຫຼຸດ output buffer ແລ້ວຂຶ້ນ compress byte stream, ເພື່ອໃຫ້ໃຊ້ໄດ້ໆ
- `compress_vec`：compress ແລ້ວກັບຄືນ byte array ໃໝ່
- `decompressor`：ສ້າງ decompressor ອິດສະຫຼະທີ່ໃຊ້ static symbol table ຮ່ວມ
- `symbol_count`：ກັບຄືນຈຳນວນ symbol ໃນ static symbol table ຫຼັງນີ້

### Decompressor

- `to_bytes`：export static symbol table ເປັນ byte sequence ແບບແນ່ນອນ
- `from_bytes`：ກວດກາ magic number, version, length ແລະ payload boundary ກ່ອນ load static symbol table
- `decompress`：ຫຼຸດ output buffer ແລ້ວເຮັດ decompress ເຈະເລິກດາຍ
- `decompress_vec`：decompress ແລ້ວກັບຄືນ byte array ໃໝ່
- `symbol_count`：ກັບຄືນຈຳນວນ symbol ໃນ static symbol table ຫຼັງນີ້

### Error

- `InvalidFormat`：ເມື່ອ magic number, version ຫຼື byte layout ບໍ່ມີຄວາມຖືກຕ້ອງ
- `Truncated`：ເມື່ອ table metadata, table payload ຫຼື escape byte stream ຖືກຖອດ
- `InvalidSymbolCode`：ເມື່ອ compress stream ຈັບ symbol code ທີ່ອອກນອກ static symbol table
- `InvalidTable`：ເມື່ອ static symbol table ທີ່ serialised ກຳນົດ symbol length ທີ່ບໍ່ມີຄວາມຖືກຕ້ອງ
