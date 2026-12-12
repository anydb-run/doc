# anydb_plpgsql

PL/pgSQL компилаер, интерпретатор и под-транзакциски двигател за исклучоци во PostgreSQL 19.

Тој ги компајлира `CREATE FUNCTION`, `CREATE PROCEDURE` и анонимните блокови `DO` во индексирани IR и ги извршува на припадниот `hio` реактор; слотовите за променливи се нумерираат во фаза на компајлирање, а при извршување се читаат директно преку индексот на `Vec<OwnedDatum>`, без пребарување по име.

## Употреба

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

  // По еден кеш по јадро; по погодок, директно се реупотребува веќе компајлираниот IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Вистинскиот извршувач ги поврзува prepare/execute со транзакцијата и директориумот на TiKV.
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

## Можности

- Параметри и враќање: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скалари, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Контрола на текот: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамичен `EXECUTE ... USING`.
- Исклучоци: при влегување во блок со `EXCEPTION` се става имплицитна точка за зачувување; по фаќање се враќаат само записите и новите песимистички заклучоци на тој блок, локалните променливи се задржуваат, а транзакцијата останува употреблива (без да се влезе во `25P02`), и се пополнува `GET STACKED DIAGNOSTICS`.
- Контрола на транзакции: само неатомскиот `CALL procedure()` на највисоко ниво дозволува `COMMIT`/`ROLLBACK`; во експлицитна транзакција, обична функција, тригер или внатре во `EXCEPTION` блок се враќа `2D000`. Курсорот во `FOR rec IN SELECT` што го прекршува `COMMIT` е веќе материјализиран при влегување во циклусот.
- Инлајн-анализа на `LANGUAGE sql`: `InlineEligibility` проверува променливост, повторливо пресметување, усогласеност со `STRICT`, `SECURITY DEFINER`, поставувања на ниво на функција и циклуси на рекурзивни повици.

## Семантика

- `DECLARE ... CONSTANT` мора да има почетна вредност; доделувањето кон константа се одбива во фаза на компајлирање; пишувањето `NULL` во променлива `NOT NULL` дава грешка `22004`.
- `GET CURRENT DIAGNOSTICS` прифаќа само `ROW_COUNT`; `GET STACKED DIAGNOSTICS` прифаќа полиња на исклучоци, а при отсуство на активен обработувач дава грешка `0Z002`.
- `AND` / `OR` ги применуваат краткото исклучување според SQL логиката со три вредности, па затоа `false AND expr` не го пресметува `expr`.
- При влегување во блок се ресетираат слотовите декларирани во тој блок; блокови со `DECLARE` во циклус секоја итерација започнуваат со празни променливи.
- Ознаката `END` мора да се совпаѓа со ознаката на блокот или циклусот, а вгнездените блокови мора да завршуваат со точка-запирка.
- Функција со `RETURNS SETOF record` и параметри `OUT` ги враќа редовите со `RETURN NEXT;`; скаларна функција со параметри `OUT` го враќа излезниот ред кога стигне до крајот на извршувањето.

## Дизајн

`PlSqlHost` е бездотраен `!Send` тријт, а повикувачот го проследува преку статичка дистрибуција во рамките на едно јадро. Интерпретаторот му предава на домаќинот само SQL-текстот и параметрите; повиците на функции и претворањата на типови во изразите исто така минуваат преку домаќинот, па затоа овде не се потпира на директориумот ниту на I/O за типови.

`LoweredRoutine` е замрзната влезна точка со која резултатот од компајлирањето се сведува на `anydb_sql_vm`: ја зачувува името на рутината и влезниот блок на заедничкиот виртуелен машин, а `run` го извршува на повикувачкото јадро според семантиката на PostgreSQL изразите. Компајлираната репрезентација може дополнително да се развива, а повикувачот зависи само од оваа сигнатура.

Длабочината на точките за зачувување на `EXCEPTION` се изложува преку `PlSqlHost::savepoint_depth`; кога длабочината е поголема од нула, `TableStore` ја одложува оптимистичката `kv_flush`, за да не се случи веќе записаните клучеви да не можат локално да се отстрани.

Кешот на функции е индексиран по OID или по хешот на изворниот текст; LRU-редоследот се одржува со инвазивна врзана листа, а пребарувањето, подигнувањето и елиминирањето се изведуваат за `O(1)`.
