# anydb_plpgsql

ຕົວຄອມໄປ, ຕົວຕີຄວາມ ແລະ ເອັງຈິນສັບພາວະຍ່ອຍຂອງ exception ສຳລັບ PL/pgSQL ໃນ PostgreSQL 19.

ມັນຈະຄອມໄປ `CREATE FUNCTION`, `CREATE PROCEDURE` ແລະ ແຜ່ນ `DO` ທີ່ບໍ່ມີຊື່ ໃຫ້ເປັນຕົວແທນກາງທີ່ຈັດເປັນດັດຊະນີ (IR); IR ດັ່ງກ່າວຈະຖືກດຳເນີນການເທິງ `hio` reactor ທີ່ກ່ຽວຂ້ອງ; ຊ່ອງຕົວປ່ຽນຈະຖືກກຳນົດລະຫັດຕອນຄອມໄປ, ແລະ ໃນເວລາດຳເນີນການຈະອ່ານໂດຍກົງຕາມດັດຊະນີຜ່ານ `Vec<OwnedDatum>`, ບໍ່ຈຳເປັນຕ້ອງຊອກຫາດ້ວຍຊື່.

## ວິທີໃຊ້ງານ

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // ແຕ່ລະ core ມີ cache ຫົວໜຶ່ງ; ເມື່ອຖືກຄາຊຶ່ ຈະນຳ IR ທີ່ຄອມໄປແລ້ວມາໃຊ້ຄືນໂດຍກົງ.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ຕົວດຳເນີນການຈິງຈະເຊື່ອມຕໍ່ prepare/execute ເຂົ້າກັບທຸລະກິດ ແລະ ດັດຊະນີຂອງ TiKV.
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## ຄຸນສົມບັດ

- ພາລາມິເຕີ ແລະ ຄ່າຄືນ: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, ຄ່າສະເພາະຕົວ, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- ການຄວບຄຸມລຳດັບ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ການປະຕິບັດໄຣໄອ໌ `EXECUTE ... USING`.
- ການຈັດການສັບພາວະ: ເມື່ອເຂົ້າສູ່ແຜ່ນທີ່ມີ `EXCEPTION` ຈະສົ່ງຈຸດບັນທຶກແບບເຊື່ອງໄວ; ຫຼັງຈາກຈັບສັບພາວະແລ້ວ ຈະຍ້ອນກັບພຽງການຂຽນ ແລະ ການລັອກແບບ pessimistic ໃໝ່ທີ່ດຳເນີນການພາຍໃນແຜ່ນນັ້ນ, ຕົວປ່ຽນສະເພາະທີ່ຈະຍັງຄົງຖືກເກັບໄວ້, ທຸລະກິດຍັງຄົງໃຊ້ງານໄດ້ (ບໍ່ເຂົ້າສູ່ສະຖານະ `25P02`), ແລະ ຈະເຕີມຂໍ້ມູນໃຫ້ `GET STACKED DIAGNOSTICS`.
- ການຄວບຄຸມທຸລະກິດ: ມີພຽງ `CALL procedure()` ທີ່ບໍ່ແມ່ນແບບອະຕອມຢູ່ຊັ້ນເທິງສຸດເທົ່ານັ້ນທີ່ອະນຸຍາດໃຊ້ `COMMIT`/`ROLLBACK`; ທຸລະກິດແບບເປີດເຜີຍ, ຟັງຊັນທົ່ວໄປ, ໂຕກະຕຸ້ນ ແລະ ແຜ່ນ `EXCEPTION` ລ້ວນແຕ່ຄືນຄ່າ `2D000`. ຄູ່ມື `FOR rec IN SELECT` ທີ່ຂ້າມ `COMMIT` ຈະຖືກສ້າງເປັນອັດຕະວັດໃນຕອນເລີ່ມວົງຈອນ.
- ການວິເຄາະແບບແຊກແຊງພາຍໃນ `LANGUAGE sql`: `InlineEligibility` ຈະກວດສອບຄວາມແປປວນ, ການຄຳນວນຄືນໃໝ່, ການຈັດສອດຄ່ອງ `STRICT`, `SECURITY DEFINER`, `SET` ໃນລະດັບຟັງຊັນ ແລະ ວົງຈອນການເອີ້ນຊ້ຳ.

## ຄວາມໝາຍ

- `DECLARE ... CONSTANT` ຕ້ອງມີຄ່າເລີ່ມຕົ້ນ; ການກຳນົດຄ່າໃຫ້ຄ່າຄົງທີ່ຈະຖືກປະຕິເສດຕອນຄອມໄປ; ການຂຽນ `NULL` ເຂົ້າໄປໃນຕົວປ່ຽນ `NOT NULL` ຈະກະຕຸ້ນ `22004`.
- `GET CURRENT DIAGNOSTICS` ຮັບໄດ້ພຽງ `ROW_COUNT`; `GET STACKED DIAGNOSTICS` ຮັບຟີລດສັບພາວະ, ແລະ ຈະເປີດເຜີຍ `0Z002` ເມື່ອບໍ່ມີຕົວຈັດການທີ່ກຳລັງເຮັດວຽກ.
- `AND` / `OR` ປະຕິບັດຕາມເຫດຜົນສາມຄ່າຂອງ SQL ເພື່ອຕັດການຄຳນວນ, ດັ່ງນັ້ນ `false AND expr` ຈະບໍ່ຄຳນວນ `expr`.
- ເມື່ອເຂົ້າສູ່ແຜ່ນ ຊ່ອງຕົວປ່ຽນທີ່ປະກາດໄວ້ຈະຖືກລີເຊັດ; ແຜ່ນ `DECLARE` ທີ່ຢູ່ພາຍໃນວົງຈອນຈະມີຕົວປ່ຽນເປັນຄ່າວ່າງໃນຕອນເລີ່ມການເຮັດຊ້ຳແຕ່ລະຄັ້ງ.
- ເຄິ່ງລັກ `END` ຕ້ອງກົງກັບເຄິ່ງລັກຂອງແຜ່ນ ຫຼື ວົງຈອນທີ່ມັນຢູ່; ແຜ່ນທີ່ເຊື່ອມກັນຕ້ອງຈົບດ້ວຍຈຸດສັກ.
- ຟັງຊັນ `RETURNS SETOF record` ທີ່ມີພາລາມິເຕີ `OUT` ຈະຄືນຄ່າແຕ່ລະແຖວຜ່ານ `RETURN NEXT;`; ຟັງຊັນຄ່າສະເພາະຕົວທີ່ມີພາລາມິເຕີ `OUT` ຈະຄືນຄ່າແຖວຜົນລັບເມື່ອການດຳເນີນການໄປຮອດຈຸດສຸດທ້າຍ.

## ການອອກແບບ

`PlSqlHost` ເປັນ trait `!Send` ທີ່ບໍ່ມີຕົ້ນທຶນເພີ່ມເຕີມ; ຝ່າຍເອີ້ນຈະສົ່ງຜ່ານການຈັດສົ່ງແບບສະຖານທີ່ພາຍໃນ core ດຽວ. ຕົວຕີຄວາມຈະສົ່ງພຽງຂໍ້ຄວາມ SQL ແລະ ພາລາມິເຕີໃຫ້ແກ່ໂຮສ, ການເອີ້ນຟັງຊັນ ແລະ ການປ່ຽນປະເພດໃນນິພົດກໍຈະຖືກດຳເນີນຜ່ານໂຮສເຊັ່ນກັນ, ດັ່ງນັ້ນຊັ້ນນີ້ຈຶ່ງບໍ່ຂຶ້ນກັບດັດຊະນີ ຫຼື I/O ຂອງປະເພດ.

`LoweredRoutine` ເປັນຈຸດເຂົ້າທີ່ຖືກຝັງໄວ້ຫຼັງຈາກຫຼຸດຮູບຜົນການຄອມໄປເປັນ `anydb_sql_vm`: ມັນຈະເກັບຊື່ຂອງຂະບວນການ ແລະ ແຜ່ນເຂົ້າຂອງ virtual machine ທີ່ແບ່ງປັນກັນ, ແລະ `run` ຈະດຳເນີນການຕາມເຫດຜົນນິພົດຂອງ PostgreSQL ເທິງ core ທີ່ຖືກເອີ້ນ. ຕົວແທນການຄອມໄປສາມາດພັດທະນາຕໍ່ໄປໄດ້, ໃນຂະນະທີ່ຝ່າຍເອີ້ນພຽງແຕ່ເພິ່ງພາເຊັນເນີນດຽວນີ້.

ຄວາມເລິກຂອງຈຸດບັນທຶກ `EXCEPTION` ຖືກເປີດເຜີຍຜ່ານ `PlSqlHost::savepoint_depth`; ເມື່ອຄວາມເລິກຫຼາຍກວ່າສູນ, `TableStore` ຈະຊັກຊ້າ `kv_flush` ແບບ optimistic ເພື່ອຫຼີກລ່ຽງບໍ່ໃຫ້ key ທີ່ໄດ້ບັນທຶກລົງແລ້ວຖືກລຶບອອກຈາກທ້ອງຖິ່ນ.

cache ຟັງຊັນຖືກຈັດເປັນດັດຊະນີດ້ວຍ OID ຫຼື hash ຂອງຂໍ້ຄວາມແຫຼ່ງ, ແລະ ຮັກສາລາຍການ LRU ດ້ວຍ linked list ແບບ invasive; ການຊອກຫາ, ການຍົກລະດັບ ແລະ ການຖອດອອກລົງລຳດັບລຸ່ມລ້ວນແຕ່ໃຊ້ເວລາ `O(1)`.
