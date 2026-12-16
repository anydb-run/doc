# anydb_plpgsql

Компајлер, интерпретер и суб-транзакциски мотор за исклучоци на PL/pgSQL во PostgreSQL 19.

Компајлира `CREATE FUNCTION`, `CREATE PROCEDURE` и анонимни `DO` блокови во индексирани IR, кои се извршуваат на сопствениот `hio` реактор; слотовите за променливи се нумерирани при компајлирање и се читаат директно по индекс преку `Vec<OwnedDatum>` при извршување, без пребарување по име.

## Користење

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

  // Една кешира по јадро; при погодирање, компилираниот IR се повторува директно.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Реалниот извршител ги поврзува prepare/execute со TiKV транзакции и каталогот.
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

## Могумности

- Параметри и повратни вредности: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скаларни типови, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Контрола на текот: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамички `EXECUTE ... USING`.
- Исклучоци: влегувањето во блок со `EXCEPTION` втурнува имплицитна зачувана точка; по фатирањето, се враќаат само записите и новите песимистички заклучоци направени во тој блок, локалните променливи се зачувани, транзакцијата останува употреблива (без влегување во `25P02`), а `GET STACKED DIAGNOSTICS` е пополнет.
- Контрола на трансакции: само не-атомското `CALL procedure()` на врвното ниво дозволува `COMMIT`/`ROLLBACK`; експлицитните трансакции, обичните функции, тригерите и `EXCEPTION` блоковите враќаат `2D000`. Курсорот `FOR rec IN SELECT` што опфаќа `COMMIT` се материјализира кога циклата почнува.
- Инлајн анализа за `LANGUAGE sql`: `InlineEligibility` проверува волатилност, повторена евалуација, усогласеност со `STRICT`, `SECURITY DEFINER`, `SET` на функцијско ниво и рекурзивни циклуси на повикувања.

## Семантика

- `DECLARE ... CONSTANT` мора да има почетна вредност; доделувањето константа се отфрла во време на компајлирање; пишувањето `NULL` во `NOT NULL` променлива предизвикува `22004`.
- `GET CURRENT DIAGNOSTICS` прифаќа само `ROW_COUNT`; `GET STACKED DIAGNOSTICS` прифаќа полиња за исклучоци и предизвикува `0Z002` кога не постои активен handler.
- `AND` / `OR` се скратуваат според три-вредноста логика на SQL, така што `false AND expr` не го евалуира `expr`.
- Влегувањето во блокот ги ресетира слотоите што ги прогласил; `DECLARE` блокот во циклата почнува со празни променливи на секоја итерација.
- Етикетата `END` мора да се совпадне со етикетата на нејзиниот блок или циклус; вгнездените блокови мора да завршуваат со точка-заред.
- Функцијата `RETURNS SETOF record` со `OUT` параметри враќа редови преку `RETURN NEXT;`; скаларна функција со `OUT` параметри го враќа излезниот ред кога извршувањето стигне до крајот.

## Дизајн

`PlSqlHost` е zero-overhead `!Send` trait; повикувачите го поминаваат преку статична диспача во единствено јдро. Интерпретерот му предава само SQL текст и параметри на хостот, а повикувањата на функции и конверзиите на типови во изразите исто така одат преку хостот, па овој слој не зависи од каталози или I/O на типови.

`LoweredRoutine` е замрзнатата влезна точка по понижувањето на компајлираниот излез во `anydb_sql_vm`: таа го чува името на рутина и влезниот блок на заедничката виртуелна машина, а `run` се извршува на јадото на повикувачот со семантиката на изразите на PostgreSQL. Компилаторската претстава може да продолжи да еволуира, додека повикувачите зависат само од оваа една сигнатура.

Длабочината на savepoint за `EXCEPTION` се изложува преку `PlSqlHost::savepoint_depth`; кога длабочината е поголема од нула, `TableStore` го одложува оптимистичкиот `kv_flush` за да не ги направи немогливи локалното отстранување на веќе перзистрираните кључеви.

Кешот на функции е индексран со OID или hash на изворниот текст и одржува LRU листа преку интрузивна поврзана листа; пребарувања, промоции и евикции се сите `O(1)`.
