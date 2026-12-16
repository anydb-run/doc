# anydb_plpgsql

PostgreSQL 19-ийн PL/pgSQL компилер, тайлбарлагч болон алдаа дэд-транзакц хөдөлгүүр.

Энэ нь `CREATE FUNCTION`, `CREATE PROCEDURE` болон нэр алдсангүй `DO` блокүүдийг индекслэгдсэн IR-д компайлладаг, мөн эзэлж буй `hio` реакторын дээр ажилладаг; хувьсагчийн слотууд компайллах үед дугаарлагдаж, ажиллах үед `Vec<OwnedDatum>`-ээр шууд индексээр уншигддаг, нэр судлах шаардлагагүй.

## Хэрэглээ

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

  // Цирк бүрт нэг кэш; мөнцөрт компайлсан IR-ийг шууд дахин хэрэглэнэ.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Бодит гүйцэтгэгч prepare/execute-г TiKV транзакцууд болон каталогтой холбодог.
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

## Чадвар

- Параметр ба буцааж өгөх: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скаляр, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Урсгалын удирдлага: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамик `EXECUTE ... USING`.
- Алдаа: `EXCEPTION` агуулалттай блок руу орох үед дүрмэлжгүй savepoint түлхэгдэнэ; сааруулахын дараа тухайн блок дахь бичлэглэлт болон шинэ сөрөг хашаалуудыг л буцааж хэсгүүрлэнэ, локаль хувьсагчууд хадгалагдана, транзакц хэрэглэгдэх байдалтаа хэвээр байна (`25P02` төлөвт орохгүйгээр), мөн `GET STACKED DIAGNOSTICS`-ийг бөглөнө.
- Транзакцийн хяналт: зөвхөн дээд түвшний атом биш `CALL procedure()`-д `COMMIT`/`ROLLBACK` зөвшөөрөгдөнө; шууд транзакчууд, хэвийн функцууд, триггерүүд болон `EXCEPTION` блокууд `2D000` буцааж ирдэг. `COMMIT`-ийг давсан `FOR rec IN SELECT` курсор нь тойрог эхлэхэд материалчигдана.
- `LANGUAGE sql` дотоодын шалгалт: `InlineEligibility` нь хэлбэржүүдэл, давтан үнэлэх, `STRICT` тохиромж, `SECURITY DEFINER`, функц түвшний `SET`, болон рекурсив дуудлагын тойрогийг шалгадаг.

## Семантик

- `DECLARE ... CONSTANT` нь эхлэлийн утгаатай байх ёстой; тогтмолт руу утга тохируулах нь компиляцийн үед хэтрүүлэгддэг; `NOT NULL` хувьсагчад `NULL` бичихэд `22004` алдаа гарна.
- `GET CURRENT DIAGNOSTICS` нь зөвхөн `ROW_COUNT`-ыг зөвшөөрдөг; `GET STACKED DIAGNOSTICS` нь алдааны талбаруудыг зөвшөөрдөг бөгөөд идэвхтэй гарахч байхгүй үед `0Z002` гаргаж ирдэг.
- `AND` / `OR` нь SQL-ийн гурван утгатай логикийн дагуу богино замчилж бичлэгддэг тул `false AND expr` нь `expr`-ийг үнэлэхгүй.
- Блок руу орох үед түүнд тайлбарлагдсан слотууд дахин тохируулдаг; тойргийн доторх `DECLARE` блок нь давталтын бүрт хоосон хувьсагчаар эхэлнэ.
- `END` шошго нь өөрийн блок эсвэл тойргийн шошготой нийцэх ёстой; дундажигдсан блокүүд хавтас тэмдэгтээр (;) эцэслэгдэх ёстой.
- `OUT` параметртэй `RETURNS SETOF record` функц нь `RETURN NEXT;`-ээр мөрүүдийг буцааж ирдэг; `OUT` параметртэй скаляр функц нь гүйцэтгэл эцэст хүрэхэд гаралтын мөрийг буцааж ирдэг.

## Дизайн

`PlSqlHost` нь бодит өртөггүй `!Send` шинж тэмдэг; дуудагчид нь нэг цорон дотор статик диспетчерчлэлийгээр дамжуулдаг. Интерпретатор нь зөвхөн SQL текст болон параметрүүдийг хувиасанд шилжүүлдэг бөгөөд илэрхийллүүд доторх функц дуудлага болон төрлийн хөрвүүлэлтүүд мөн хувиаснаар дамждаг тул энэ давхар нь каталог болон төрлийн I/O-д хамааралгүй.

`LoweredRoutine` нь компиляцийн үр дүн `anydb_sql_vm`-д буулгасны дараах тогтмол оролтын цэг юм: функц нэр болон хуваалцагдсан виртуал машингийн оролтын блогийг хадгалдаг, `run` нь дуудагч цорон дээр PostgreSQL илэрхийллийн семантикаар гүйцэтгэгддэг. Компилецийн хэлбэрчилгээ үргэлж хуучирч байж болох ч дуудагчид зөвхөн энэ нэг гарын утгад хамаардаг.

`EXCEPTION`-ийн сэйвпойнтийн гүн зэрэг нь `PlSqlHost::savepoint_depth`-ээр илүүдлэгддэг; гүн зэрэг нэгээс их байх үед `TableStore` нь оптимистик `kv_flush`-ийг хойшлуулж, аль хэдийн тогтмол болсон түлхүүрүүдийг орон нутгаар хасах боломжгүй болгохоос сэргийлнэ.

Функцийн кэш нь OID эсвэл эх кодын хэшээр индекслэгддэг ба intrusive холбоосон жагсаалтаар LRU жагсаалтыг хадгалдаг; хайлт, дэвшүүлэлт, зайлуулалт нь бүгд `O(1)` байна.
