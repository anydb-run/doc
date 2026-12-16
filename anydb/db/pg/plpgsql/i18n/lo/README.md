# anydb_plpgsql

ລັງແກ້, ລັງຕີບັນຫາ, ແລະ ເຄື່ອງຈັກປະຕິບັດການລະດັບຍ່ອຍ ຂອງ PL/pgSQL ໃນ PostgreSQL 19.

ມັນແກ້ `CREATE FUNCTION`, `CREATE PROCEDURE`, ແລະ ບໍລັກ `DO` ບໍ່ມີຊື່ ເປັນ IR ທີ່ມີ index, ເຊິ່ງແລ່ນເທິງ reactor `hio` ທີ່ເປັນເຈົ້າຂອງ; ຕຸກທີ່ວາງຕົວປ່ຽນຖືກຈັດເລກໃນຂັ້ນຕອນແກ້ ແລະ ຖືກອ່ານໂດຍກົງຜ່ານ index ຜ່ານ `Vec<OwnedDatum>` ໃນຂັ້ນຕອນແລ່ນ, ໂດຍບໍ່ມີການຄົ້ນຫາຊື່.

## ວິທີໃຊ້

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

  // ບົກຮູ້ຈັກໜຶ່ງຕໍ່ແຕ່ລະ core; ເມື່ອສະແກນກຳ ເຊື່ອມກັນໄວ້, ຈະໃຊ້ IR ທີ່ແກ້ແລ້ວໂດຍກົງ.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ລັງປະຕິບັດຈິງຈິງ ຈະເຊື່ອມ prepare/execute ເຂົ້າກັບປະຕິບັດການ TiKV ແລະ ຫົວຂໍ້ catalog.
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

## ຄວາມສາມາດ

- ປະໂຄມຄຳ ແລະ ຄ່າກັບຄືນ: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, ຄ່າ scalar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- ການຄວບຄຸມລຳດັບ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ການປະຕິບັດໄຣໄອ໌ `EXECUTE ... USING`.
- ອັດຕະລາຍ: ເມື່ອເຂົ້າສູ່ບໍລັກທີ່ມີ `EXCEPTION`, ຈະດຶງ implicit savepoint ໄວ້; ຫຼັງຈາກຄັບກຳ, ມີແຕ່ການຂຽນ ແລະ ຄຳໂຫຼດ pessimistic ໃໝ່ ທີ່ເກີດໃນບໍລັກນັ້ນ ທີ່ຖືກ rollback, ຕົວປ່ຽນ local ຖືກຮັກສາໄວ້, ປະຕິບັດການຍັງໃຊ້ງານໄດ້ (ບໍ່ເຂົ້າສູ່ສະຖານະ `25P02`), ແລະ `GET STACKED DIAGNOSTICS` ຖືກຕື່ມຂໍ້ມູນ.
- ການຄວບຄຸມ transaction: ບໍລິຫານ `COMMIT`/`ROLLBACK` ໄດ້ແຕ່ໃນ `CALL procedure()` ທີ່ຢູ່ຊັ້ນສູງສຸດ ແລະ ບໍ່ແມ່ນ atomic; ທຸລະກຳແບບແນ່ນອນ, ຟັງຊັນປົກກະຕິ, triggers, ແລະ ບລອກ `EXCEPTION` ຈະກັ່ນຄືນ `2D000`. ຄູຣເຊີ `FOR rec IN SELECT` ທີ່ຂ້າມ `COMMIT` ຈະຖືກ materialize ໃນເວລາທີ່ loop ເລີ່ມ.
- `LANGUAGE sql` ການວິເຄາະແບບ inline: `InlineEligibility` ກວດສ

## ຄວາມໝາຍ

- `DECLARE ... CONSTANT` ຕ້ອງມີຄ່າເລີ່ມຕົ້ນ; ການຕັ້ງຄ່າໃສ່ຄ່າຄົງທີ່ຈະຖືກຕຳລາອອກໃນເວລາ compile; ການຂຽນ `NULL` ເຂົ້າຕົວປ່ຽນ `NOT NULL` ຈະສ້າງຂໍ້ຜິດ `22004`.
- `GET CURRENT DIAGNOSTICS` ຮັບສະເພາະ `ROW_COUNT`; `GET STACKED DIAGNOSTICS` ຮັບຟີລ໌ຂອງ exception ແລະ ສ້າງຂໍ້ຜິດ `0Z002` ເມື່ອບໍ່ມີ handler ທີ່ກຳລັງເຮັດວຽກ.
- `AND` / `OR` ຈະ short-circuit ຕາມຫຼັກການລົງໄຫວນມູນຄ່າສາມພູດຂອງ SQL, ດັ່ງນັ້ນ `false AND expr` ຈະບໍ່ຄາດຄະເນ `expr`.
- ການເ
- ລາຍະຊື່ `END` ຕ້ອງກົງກັນກັບລາຍະຊື່ຂອງບລັອກ ຫຼື ລູບຂອງມັນ; ບລັອກແບບຫອຍຕ້ອງສິ້ນສຸດດ້ວຍເຄື່ອງໝາຍໄຂ່.
- ຟັງຊັນ `RETURNS SETOF record` ທີ່ມີພາຣາມີເຕີ `OUT` ຈ

## ການອອກແບບ

`PlSqlHost` ແມ່ນ trait `!Send` ທີ່ບໍ່ມີ overhead; ຜູ້ເອີ້ນສົ່ງມັນຜ່ານ static dispatch ພາຍໃນ core ດຽວ. ຕົວແປຄວາມໝາຍ (interpreter) ສົ່ງພຽງແຕ່ຂໍ້ຄວາມ SQL ແລະພາຣາມິເຕີໃຫ້ host, ແລະການເອີ້ນຟັງຊັນ ແລະການແປງປະເພດໃນ expression ກໍຜ່ານ host ເຊັ່ນກັນ, ດັ່ງນັ້ນ layer ນີ້ຈຶ່ງບໍ່ຂຶ້ນກັບ catalog ຫຼື type I/O.

`LoweredRoutine` ແມ່ນຈຸດເຂົ້າທີ່ຄົງທີ່ (frozen entry point) ຫຼັງຈາກ lowering ຜົນລັບການຄອມໄພລ໌ເຂົ້າໃນ `anydb_sql_vm`: ມັນເກັບຊື່ routine ແລະ entry block ຂອງ shared virtual machine, ແລະ `run` ຈະເຮັດວຽກຢູ່ core ທີ່ເອີ້ນດ້ວຍ semantics ຂອງ expression ແບບ PostgreSQL. ການເປັນຕົວແທນການຄອມໄພລ໌ສາມາດພັດທະນາຕໍ່ໄປໄດ້, ໃນຂະນະທີ່ຜູ້ເອີ້ນຂຶ້ນກັບພຽງແຕ່ signature ດຽວນີ້.

ຄວາມເລິກຂອງ savepoint ສຳລັບ `EXCEPTION` ຖືກເປີດເຜີຍຜ່ານ `PlSqlHost::savepoint_depth`; ເມື່ອຄວາມເລິກຫຼາຍກວ່າສູນ, `TableStore` ຈະເລື່ອນເວລາ `kv_flush` ແບບ optimistic ເພື່ອຫຼີກລ່ຽງການເຮັດໃຫ້ key ທີ່ persisted ແລ້ວບໍ່ສາມາດຖືກ pop ໄດ້ໃນທ້ອງຖິ່ນ.

ແຄຊຟັງຊັນຖືກ index ດ້ວຍ OID ຫຼື hash ຂອງ source text ແລະຮັກສາລາຍການ LRU ຜ່ານ intrusive linked list; ການຄົ້ນຫາ, ການ promote, ແລະການ evict ລ້ວນແຕ່ເປັນ `O(1)`.
