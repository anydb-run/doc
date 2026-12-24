# anydb_sysview

ໄດເຣັກໂຕຣີລະບົບເຊີງສົມມຸດຂອງ PostgreSQL 19: ສ້າງ `pg_catalog` ແລະ `information_schema` ເປັນເວລາຈິງ, ບໍ່ບັນທຶກລົງດິດ, ບໍ່ເກັບສຳເນົາ, ບໍ່ລໍຖ້າການສິງຄ໌.

ມັນແກ້ໄຂບັນຫາການຂະຫຼາດຂອງແຜງລະບົບໃນສະພາບຫຼາຍອົງກອນ: ແຜງເກັບຂໍ້ມູນໜຶ່ງລ້ານຕົວຈະບໍ່ກໍາເລັດແຖວລາຍການທາງຮ່າງກາຍໜຶ່ງລ້ານແຖວ, ແລະ ອະໄວ້ທີ່ໂປຣແກຣມຄ້າງກວ່າຈະສະເໝີກັບລາຍການປັດຈຸບັນ.

## ການສະແກນ

`VirtualSysTableScan` ສົ່ງອອກແຖວເປັນຊູສຕຣີມຕາມບລັອກ. ໃນຂະນະເຢນູເມຣດ, ປະລິມານແມັມມີຄົງທີ່; ເງື່ອນໄຂ `oid = X`, `attrelid = X` ຫຼື `(relnamespace, relname)` ຈະຖືກວິເຄາະເປັນການສຳຫຼວດ `SYS_META_OID` ໜຶ່ງຄັ້ງ, ບໍ່ມີການທ່ອງທັງໝົດໄນເຊມເຊບ.

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`SessionAuth` ຂອງ `RoleScope` ກຳນົດເຂດການເບິ່ງທາງຮ່າງກາຍ: ຕຳແໜ່ງລະດັບສູນຂໍ້ມູນອ່ານສູນຂໍ້ມູນປັດຈຸບັນເທົ່ານັ້ນ, ຜູ້ຈັດການອົງກອນອ່ານທົ່ວອົງກອນ, ຜູ້ໃຊ້ເຊີຣ໌ລະດັບລະບົບແປ້ນກັດຂ້າມອົງກອນ. ການແຍກອົງກອນບໍ່ເຊື່ອມກັບ `WHERE` ຂອງ SQL.

ດິຕະໂກຣີແປກແຖວເດັດຖືກສ້າງຂຶ້ນໃນຂັ້ນຕອນແກ້ໄຂ: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` ແລະ ອື່ນໆ, ການສຳຫຼວດບໍ່ຈັດສັນແມັມມີ heap.

## ການທັບຊ້ອນດິຕະໂກຣີ

- ດິຕະໂກຣີຫຼັກລວມການພັດທະນາແຖວຂອງ PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` ສະທ້ອນສະວິດຄວາມປອດໄພແຖວຂອງເທເບິລ, `pg_attribute.attgenerated`, ພ້ອມທັງ `tableoid`, `xmin` ແບບເຊື່ອງ.
- OID ຂອງຊີກວນເຊີ, ຂໍ້ຈຳກັດ, ຄ່າເລີ່ມຕົ້ນ, ນະໂຍບາຍ ແລະ ຕີເກີເຣຣ ຖືກສ້າງຈາກເທເບິລຈັດສັນລະດັບສະແນັບຊອດດຽວກັນຕາມລຳດັບຄົງທີ່: FNV-1a ຊີດ໌ ກັບການຄົ້ນຫາແບບເຊີງເສັ້ນ, ກ່ອນອື່ນຮັກສາ OID ທີ່ເຄີຍບັນທຶກໄວ້, ເອກະລັກຫຼາຍສະເໝີບໍ່ຊ້ຳກັນ.
- `pg_roles`, `pg_user`, `pg_authid` ແລະ `pg_db_role_setting` ຖືກສ້າງຂຶ້ນຈາກມີໂຕເດ໋າຂອງຕຳແໜ່ງອົງກອນ: ຊູບຮີມການເຊື່ອມຕໍ່, ໄລຍະເວລາມີຜົນ ແລະ ຕົວໝາຍສິດ ໄດ້ຈາກມີໂຕເດ໋າຂອງຕຳແໜ່ງ, ຊູບຮີມຕາຍເວລາຂອງສູນຂໍ້ມູນ ແລະ ຕຳແໜ່ງ ຖືກສະແດງອອກເປັນແຖວຕັ້ງຄ່າແຍກກັນ; ເມື່ອຕົ້ນຂໍ້ມູນບໍ່ໃຫ້ມີໂຕເດ໋າຂອງຕຳແໜ່ງ, ຈະກັບຄືນສູ່ຕຳແໜ່ງຂອງເພື່ອນເອງ.
- `pg_database.datconnlimit` ສະທ້ອນຂີດຈຳກັດການເຊື່ອມຕໍ່ຂອງຖານຂໍ້ມູນ, `0` (ສືບທອດ/ບໍ່ຈຳກັດ) ສັງເກດເປັນ `-1`.
- ມຸມມອງຕິດຕາມທັບຊ້ອນແດັດບອດ ແລະ ເຣື້ອເອກະລັກຂອງ pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` ແລະ ອື່ນໆ. `rolbypassrls` ສະທ້ອນຄຸນສົມບັດ `BYPASSRLS` ທີ່ແທ້ຈິງຂອງບົດບາດ, ຜູ້ໃຊ້ສູງສຸດກັບຄືນເປັນຄ່າແທ້.
- ເຕັມຊຸດ `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` ແລະ ອື່ນໆ.
- `pg_trigger` ສ້າງແຖວຕີເກີເຣຣພາຍໃນຈາກ foreign key, `pg_policy`/`pg_policies` ສະທ້ອນຄຳສັ່ງນະໂຍບາຍ, ໂໝດຜ່ອນຜັນ ຫຼື ເຂັ້ມງວດ ແລະ ລາຍຊື່ບົດບາດ, `pg_policies.schemaname` ຖືກວິເຄາະຈາກສະເຄມາທີ່ເທເບິລນັ້ນເປັນຂອງ; `information_schema.triggers` ແລະ `information_schema.sequences` ຖືກສ້າງເປັນເວລາຈິງຈາກດິຕະໂກຣີຂອງເທເບິລ ແລະ ຊີກວນເຊີ.

## ມຸມມອງຄ່າບໍລິການ

`pg_stat_org_usage` (9001) ຫາ `pg_billing_current` (9005) ແມ່ນຊິ່ງເບິ່ງໄດ້ສະເພາະ, ບໍ່ມີການເກັບສຳຮອງຂໍ້ມູນຕໍ່ອົງກອນ.

`storage_byte_sec` ໃຊ້ `u128` ແລະ ການຍ້າຍລື້ອຊ້າໆ: ສູນຂໍ້ມູນທີ່ຫວ່ານບໍ່ຂຽນບໍລິຈາກສູນ, ເວລາອ່ານ ໃຊ້ຂະໜາດໂປຣໂຕໂຄໂລປັດຈຸບັນຄູນຈຳນວນວິນາທີທີ່ຜ່ານມາ. `pg_stat_org_usage` ກະກຸບສູນຂໍ້ມູນທີ່ເບິ່ງໄດ້ທັງໝົດຂອງອົງກອນດຽວກັນເປັນແຖວດຽວ; `storage_gb_month`, `storage_gib_month` ຂອງ `pg_billing_current` ກໍ່ຄິດໄລ່ແນວນດຽວກັນຈາກວິນາທີເຫຼືອຫາຍ້າງ.

## ຟັງຊັນລະບົບ

`SysFuncEval` ຕີຄ່າ `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, ຟັງຊັນສິດ ແລະ ກ່າວເຖິງ ແລະ ອື່ນໆ. ໂຕຣິກເກີ, ກຣິ່ງ ແລະ ຕົວກ່າວເຖິງການແບ່ງສ່ວນ ຖືກຊອກຫາຜ່ານເສື່ອງຫຼືບໍ່ເຊີຣ໌ຂອງ `MetaSource` ຕາມ OID, ການຊອກຫາອັດຕະໂນມັດ ແລະ ຂໍ້ຈຳກັດ ປົກກຸ້ມເຂດການເບິ່ງຂອງເພື່ອນ (ຜູ້ຈັດການອົງກອນ ແລະ ຜູ້ໃຊ້ເຊີຣ໌ລະດັບລະບົບແປ້ນກັດ ສາມາດຂ້າມສູນຂໍ້ມູນ), ເມື່ອບໍ່ມີ ຈະກັບຄືນຂໍ້ຜິດພາດບໍ່ພົບ. `pg_get_viewdef` ຄູນຮັບ OID ຂອງຄາດໃສ່ດ້ວຍ; `pg_database_size` ຊອກຫາໃນສູນຂໍ້ມູນທີ່ເບິ່ງໄດ້ປັດຈຸບັນ, ແລະ ຄິດໄລ່ປະລິມານຂໍ້ມູນຂອງອັດຕະໂນມັດ. ການແກ້ໄຂຂອງ `set_config` ເບິ່ງໄດ້ໃນເພື່ອນດຽວກັນ.
