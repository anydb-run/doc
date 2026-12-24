# anydb_pg_err

ຂໍ້ມູນການກວດສອບ PostgreSQL 19, ຕາລາງ SQLSTATE, ແລະ ຂໍ້ມູນຂຶ້ນສະໜາມຂອງລັກສະນະຮ່ວມ ແລະ ຕຳລັບການປະສວບກະທຳພາຍໃນ ຕາມ `db/pg/*`.

## ໂຄງສ້າງໂມດູນ

- `pg_err`：`PgDiag` ແມ່ນ ໂປຣແດກຂໍ້ມູນການກວດສອບຂອງການເຊື່ອມຕໍ່ PostgreSQL, ຄຳເອີ້ນສັ້ນຂອງ `anydb_base::SqlDiag` ທີ່ຮ່ວມກັນ.
- `pg_err_gen`：ຄ່າຄົງທີ່ SQLSTATE ທີ່ຜະລິດຂຶ້ນ, ຊື່ຂອງເງື່ອນໄຂ ແລະ ຮູບແບບຂໍ້ຄວາມ; ສະໜອງ `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ແລະ `lookup_errmsg_sqlstate`.
- `oid`：`OidMap` ລະບຽບ OID ແລະ OID ຂອງອາຍແດ້ ທີ່ມາຈາກ `pg_type`, ເປັນແຫຼ່ງດຽວຂອງເລກທີລັກສະນະ PostgreSQL ທົ່ວເວີກສະເປີ.
- `pg_type`：`PgTypeMeta` ໃຫ້ຂໍ້ມູນຂຶ້ນສະໜາມຂອງແຕ່ລະລັກສະນະ ເຊິ່ງປະກອບມີ `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ແລະ `typelem` ຢ່າງເປັນເອກະພາບ, ບວດໃຫ້ການແຍກຄຳສັບຂອງລັກສະນະແບບຂະຫຍາຍ ແລະ ການແກ້ຄຳສັບລັກສະນະ.
- `builtin`：ຕາລາງບັນທຶກຄົບຖ້ວນຂອງຊື່ຕຳລັບການປະສວບກະທຳພາຍໃນ, ໃຫ້ binder, deparser ແລະ ຕາລາງ `pg_proc` ແບ່ງປັນຮ່ວມກັນ.

## ເອກະສີ

ໂດຍບໍ່ມີເອກະສີໃດຖືກເປີດໃຊ້ເມື່ອເລີ່ມຕົ້ນ. `errmsg-lookup` ໄດ້ຖືກເປີດໃຊ້ສະເພາະເມື່ອຕຳລັບການປະສວບກະທຳ ຫຼື ການທົດສອບ ຕ້ອງການຄົ້ນຫາຮູບແບບຂໍ້ຄວາມ PostgreSQL ໂດຍໃຊ້ SQLSTATE ໂດຍຍ້ອນ; ຮູບແບບການກໍ່ສ້າງແບບຜະລິດໂດຍສະເກີດບໍ່ລວມຕາລາງນີ້:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## ຂໍ້ມູນພຸມປະເພດ

`OidMap` ແລະ `PgTypeMeta` ຖືກແບ່ງປັນຮ່ວມກັນໂດຍ `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ແລະ `db/pg/sysview`. ຄ່າ `typlen` ໃນແຖວຂອງຕາລາງ `pg_type` ແລະ ແຖວຂໍ້ມູນ, ບວດໃຫ້ການປະກາດລັກສະນະແບບຂະຫຍາຍຂອງການຄືນຊ້ຳທາງ logic, ທັງໝົດມາຈາກບ່ອນນີ້, ເພື່ອຫຼີກລ່ຽງແຕ່ລະຊັ້ນມີຕາລາງຄ່າຂອງຕົນເອງ.

ລັກສະນະແບບຂະຫຍາຍລວມ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ແລະ `clob`. OID ຂອງຄ່າດຽວ ແລະ ອາຍແດ້ມິຕິດຽວ ທັງໝົດຢູ່ໃນເຂດທີ່ຖອດຫວັງຕໍ່ຈາກ `OidMap::EXT_BASE`.
