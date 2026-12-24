# anydb_plpgsql

Компилаатор, интерпретатор и механизам за подтранзакции при исклуоци за PL/pgSQL во PostgreSQL 19.

Таа го компајлира `CREATE FUNCTION`, `CREATE PROCEDURE` и анонимни `DO` блокови во индексирана интермедиерна репрезентација (IR), која се извршува на соодветниот `hio` реактор; слотовите за променливи се нумерираат при компајлирање и при извршување се читаат директно по индекс преку `Vec<OwnedDatum>`, без потреба од пребарување по име.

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

  // По еден кеш за секое јадро; при погодок директно се користи веќе компајлираната IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Реалниот извршувач ги поврзува prepare/execute со транзакциите и каталогот на TiKV.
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

## Функционалности

- Параметри и повратни вредности: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скалари, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Контрола на текот: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамички `EXECUTE ... USING`.
- Обработка на исклуоци: при влегување во блок со `EXCEPTION` се турка имплицитна точка за зачувување; по фатувањето се враќаат само запишувањата извршени во тој блок и новите песимистички заклучоци, локалните променливи се зачувани, транзакцијата останува достапна (не влегува во состојба `25P02`), и се пополнува `GET STACKED DIAGNOSTICS`.
- Контрола на транзакции: само неатомскиот `CALL procedure()` на највисоко ниво овозможува `COMMIT`/`ROLLBACK`; експлицитните транзакции, обичните функции, тригерите и `EXCEPTION` блоковите враќаат `2D000`. Курсорот `FOR rec IN SELECT` што се протега преку `COMMIT` се материјализира на почетокот на циклусот.
- Инлајн-анализа на `LANGUAGE sql`: `InlineEligibility` проверува променливост, повторено пресметување, усогласеност со `STRICT`, `SECURITY DEFINER`, поставувања на ниво на функција и рекурзивни повикни прсти.

## Семантика

- `DECLARE ... CONSTANT` мора да има почетна вредност; доделувањето кон константи се одбива при компајлирање; запишувањето `NULL` во `NOT NULL` променлива предизвикува `22004`.
- `GET CURRENT DIAGNOSTICS` прифаќа само `ROW_COUNT`; `GET STACKED DIAGNOSTICS` прифаќа полиња за исклуоци и хврача `0Z002` кога нема активен обработувач.
- `AND` / `OR` следат три-вреднска логика на SQL за скратено пресметување, па затоа `false AND expr` не го пресметува `expr`.
- При влегување во блок се ресетираат слотовите на променливите декларирани во него; `DECLARE` блокови во циклус на почетокот на секоја итерација имаат празни променливи.
- `END` ознаката мора да се совпаѓа со ознаката на блокот или циклусот во кој се наоѓа; вгнезените блокови мора да завршуваат со точка и запирка.
- Функција со `RETURNS SETOF record` и `OUT` параметри враќа редови преку `RETURN NEXT;`; скаларна функција со `OUT` параметри го враќа излезниот ред кога извршувањето стигне до крајот.

## Дизајн

`PlSqlHost` е без-трошок `!Send` trait; повикувачот го пренесува преку статичка диспача во рамки на едно јадро. Интерпретаторот му пренесува на хостот само SQL текст и параметри, повиците на функции и претворањата на типови во изразите исто така се извршуваат преку хостот, па овој слој не зависи од каталог ниту од влез/излез на типови.

`LoweredRoutine` е замрзната влезна точка добиена со спуштање на компајлираниот излез во `anydb_sql_vm`: чува го името на рутината и влезниот блок на заедничкиот виртуелен механизам, `run` се извршува на повикувачкото јадро со семантиката на PostgreSQL изрази. Компајлираната репрезентација може понатаму да еволуира, додека повикувачот зависи само од овој единствен потпис.

Длабочината на точката за зачувување за `EXCEPTION` се објавува преку `PlSqlHost::savepoint_depth`; кога длабочината е поголема од нула, `TableStore` го одложува оптимистичкото `kv_flush` за да спречи трајно зачуваните клучеви да не се локално отстрани.

Кешот на функции е индексиран по OID или хаш на изворниот текст, а LRU листата се одржува со инвазивна поврзана листа; пребарувањето, подигањето и исфрлањето се `O(1)`.
