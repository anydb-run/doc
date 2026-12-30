# anydb_index

ດັດຊະນີລະດັບສອງ, ຄ່າແກ້ວຄລັສເຕີ, ດັດຊະນີເວັກເຕີ ແລະ ການກັບຄືນຂໍ້ມູນແບບອອນລາຍຂອງ anydb.

ການເຂົ້າລະຫັດຄີ-ຄ່າຈະຈັບຄູ່ຢ່າງເຂັ້ມງວດກັບ `IndexScanExecutor` ເວີຊັນ 9 ຂອງ TiKV: ດັດຊະນີແກ້ວຄລັສເຕີແບບບໍ່ຊ້ຳຈະຖືກຂຽນເປັນ `IndexValueForClusteredIndexVersion1`; ສ່ວນດັດຊະນີທົ່ວໄປຈະຕໍ່ handle ເຂົ້າທາງທ້າຍຄີ. ທັງ `NULLS DISTINCT` ແລະ `NULLS NOT DISTINCT` ຂອງ PostgreSQL ມີຄວາມໝາຍທີ່ກຳນົດໄວ້ຢ່າງຊັດເຈນ. ດັດຊະນີບາງສ່ວນ ແລະ ດັດຊະນີນິພົນຈະຖືກຄຳນວນໃນທ້ອງຖິ່ນກ່ອນຂຽນ; ຄໍລຳ `INCLUDE` ທີ່ຖືກຄອບຄຸມຈະຖືກເກັບເປັນຄ່າໃນທ້ອງຖິ່ນ ແລະ ຂະບວນການ `KvScan` ຈະເປັນຜູ້ຖອດລະຫັດ ໂດຍບໍ່ສົ່ງຕໍ່ໄປໃຫ້ TiKV.

ດັດຊະນີເວັກເຕີຈະສະໜອງຕາຕະລາງເພື່ອນບ້ານ KV ແລະ ຮູບແບບໄບນາຣີ `VectorFloat32`, ແບ່ງພາກຕາມ `[0x04, scope]` ຂອງ Mode A ແລະ ຮອງຮັບການຄົ້ນຫາແບບ L2, ຄອສໄນ ແລະ ເກົາຫຼີຜະລິດ. ການສ້າງດັດຊະນີແບບອອນລາຍໃຊ້ເຄື່ອງຈັກສະຖານະ `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; ມີພຽງສະຖານະ `Public` ເທົ່ານັ້ນທີ່ຕົວປັບແຕ່ງຄຳຖາມຈະເບິ່ງເຫັນ.

## ການນຳໃຊ້

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // ຖອດລະຫັດຄີຄໍລຳ, ຄໍລຳ `INCLUDE` ແລະ handle ກັບຄືນ ໂດຍບໍ່ຈຳເປັນຕ້ອງກັບໄປຄົ້ນຕາຕະລາງ.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## ໄອນເຕີເຟສ

### ຄີ ແລະ ຄ່າ

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` ມີຂະໜາດແນ່ນອນແປດໄບ; `Common` (ລວມທຸກຕາຕະລາງ Mode A) ໃຊ້ຫົວຂໍ້ແບບມີເວີຊັນ `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: ຕັດສິນວ່າຈະຕໍ່ handle ແລະ ຕົວບົ່ງຊີ້ຄ່າເຂົ້າໄປຫຼືບໍ່ ອີງຕາມ `UNIQUE NULLS [NOT] DISTINCT`; `IndexSpec::key_of` ເຂົ້າລະຫັດພຽງຄີເທົ່ານັ້ນ ເພື່ອໃຫ້ດັດຊະນີທີ່ຖືກລຶບ ແລະ ດັດຊະນີຄອບຄຸມນຳໃຊ້ຊ້ຳໄດ້.
- ເມື່ອ `IndexSpec` ຖືກໃຊ້ເທື່ອທຳອິດ, ມັນຈະເກັບຄາຊ໌ບໍລິເວນນຳໜ້າຂອງຄີທີ່ແບ່ງປັນກັນ; ຂໍ້ມູນຊຸດຕໍ່ໄປ ແລະ ການຖອດລະຫັດຈະບໍ່ກວດສອບໂຄງສ້າງຊ້ຳອີກ.
- `IndexSpec::decode`: ຟື້ນຟູຄີຄໍລຳ, ຄໍລຳ `INCLUDE` ແລະ handle.
- `supports_tikv_index_pushdown`: ຖ້າມີຄໍລຳ `INCLUDE` ຈະສົ່ງຄືນ `false`.

### ດັດຊະນີບາງສ່ວນ ແລະ ດັດຊະນີນິພົນ

- `ExprPlan`: ຖືກຄອມໄພລ໌ຈາກໄບຕ໌ໃນໄດເຣັກທໍີໂດຍ `compile_expr` ແລະ ນຳໃຊ້ການຄຳນວນ IR ແບບແຜ່ນຂອງ `anydb_expr` ຊ້ຳ.
- `Maintainer::on_update`: ເມື່ອຄ່າຂອງເງື່ອນໄຂປ່ຽນຈາກ `false/NULL` ເປັນ `true` ຫຼືກົງກັນຂ້າມ, ຈະເພີ່ມ ຫຼື ລຶບພຽງຂໍ້ມູນທີ່ກ່ຽວຂ້ອງເທົ່ານັ້ນ.

### ດັດຊະນີເວັກເຕີ

- `KvHnsw`: ຊ່ວງຄີຂອງແຖວເພື່ອນບ້ານ, ແຖວເວັກເຕີ, ແຖວຫຼັງຄາ ແລະ ຄิวທີ່ລໍຖ້າລວມກັນ; ຂອບເຂດຂອງ Mode A ຈະແຍກສ່ວນກັນໂດຍທຳມະຊາດ.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: ການຂຽນ, ການລວມ, ການໝາຍຫຼັງຄາ ແລະ ການຄົ້ນຫາ; ການຄົ້ນຫາຈະໃຊ້ເຂດເພື່ອນບ້ານທີ່ມີຂອບເຂດຈຳກັດເພື່ອເຕີມເຕັມກຣາຟແບບບາງ ແລະ ຈະບໍ່ຖອຍຫຼັງໄປເປັນການສະແກນເວັກເຕີທັງໝົດ.
- `KvHnswIndex::with_logical_prefix`: ໃຊ້ບໍລິເວນນຳໜ້າທາງໂລຈິກຂອງຜູ້ເອີ້ນເພື່ອແທນບໍລິເວນນຳໜ້າຕາຕະລາງທາງກາຍະພາບຂອງ SQL, ເພື່ອໃຫ້ເອັນຈິນທີ່ບໍ່ແມ່ນ SQL ເຊັ່ນ Valkey Search ສາມາດໃຊ້ການຈັດສ້າງ ແລະ ການກູ້ຄືນທີ່ແຍກຕ່າງຫາກຮ່ວມກັບການຈັດການດຽວກັນໄດ້.
- `KvHnswIndex::with_hnsw_params`: ກຳນົດ `M` ແລະ `EF_CONSTRUCTION` ທີ່ຈະໃຊ້ເມື່ອຂຽນແຖວການກຳນົດຄ່າເທື່ອທຳອິດ.
- `UpperLayerCache`: ຄາຊ໌ອ່ານແຕ່ຢ່າງດຽວສຳລັບແຖວເພື່ອນບ້ານທີ່ອີງໃສ່ `BoundedLru`; ເມື່ອພົບຂໍ້ມູນໃນຄາຊ໌ຈະບໍ່ມີການອ່ານແຖວຫຼັງຄາເພີ່ມ, ແລະ ການລວມຈະເຮັດໃຫ້ຄີທີ່ຖືກຂຽນທັບພຽງແຕ່ບໍ່ເປັນໄວ້ໃນຄາຊ໌.

### ການກັບຄືນຂໍ້ມູນແບບອອນລາຍ

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: ຕັດສິນວ່າຈະດູແລການຂຽນ ແລະ ການລຶບຫຼືບໍ່ ອີງຕາມສະຖານະ.
- `write_reorg_batch`: ຂຽນຂໍ້ມູນໃນອະດີດຈຳນວນຈຳກັດພາຍໃນໜຶ່ງທຸລະກຳ TiKV; ຖ້າການສົ່ງຢືນຢັນຂັ້ນຕອນທຳອິດສົ່ງຄືນ `one_pc_commit_ts` ກໍຈະສິ້ນສຸດໂດຍກົງ ໂດຍບໍ່ສົ່ງ `Commit` ເພີ່ມ. ສຳລັບການສົ່ງຢືນຢັນສອງຂັ້ນຕອນ ຈະເອົາຄ່າທີ່ໃຫຍ່ກວ່າລະຫວ່າງ `min_commit_ts` ແລະ `tso`; ຖ້າການສົ່ງຢືນຢັນລົ້ມເຫຼວ ຈະພະຍາຍາມຢຸດການລັອກກັບຄືນ. ຂໍ້ມູນທີ່ຖືກຫຼຸດລະດັບຈາກ `NULLS DISTINCT` ຈະບໍ່ຕິດ `Assertion::NotExist` ອີກ, ແລະ ການກັບຄືນຂໍ້ມູນຊ້ຳຈະບໍ່ຕັດສິນຜິດວ່າເກີດການຂັດແຍ່ງດ້ານຄວາມບໍ່ຊ້ຳ.
