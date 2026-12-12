# anydb_plpgsql

Компилиратор, интерпретатор и двигател на изключения-субтранзакции за PL/pgSQL в PostgreSQL 19.

Компилира `CREATE FUNCTION`, `CREATE PROCEDURE` и анонимни `DO` блокове в индексирани IR и ги изпълнява върху съответния `hio` реактор; променливите слотове се номерират в компилиране, а по време на изпълнение се четат директно по индекс през `Vec<OwnedDatum>` без търсене по име.

## Използване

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

  // По един кеш на ядро; при попадение директно се повтаря използването на компилирания IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Реалният изпълнител свързва prepare/execute с транзакциите на TiKV и каталога.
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

## Възможности

- Параметри и връщане: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скаларни, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Поток на управление: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамичен `EXECUTE ... USING`.
- Изключения: при навлизане в блок с `EXCEPTION` се натиска имплицитна точка за запазване; след улавяне се отменя само записите и новите песимистични заключвания на текущия блок, локалните променливи се запазват, транзакцията остава използваема (не преминава в `25P02`) и се попълва `GET STACKED DIAGNOSTICS`.
- Управление на транзакции: `COMMIT`/`ROLLBACK` са позволени само при горнонивоен неатомарен `CALL procedure()`; в явни транзакции, обикновени функции, тригъри и вътре в `EXCEPTION` блокове се връща `2D000`. Курсорът `FOR rec IN SELECT` през `COMMIT` е материализиран при навлизане в цикъла.
- Инлайнов анализ на `LANGUAGE sql`: `InlineEligibility` проверява изменчивост, повторно изчисляване, съответствие на `STRICT`, `SECURITY DEFINER`, функциено ниво `SET` и рекурсивни обиколки на извиквания.

## Семантика

- `DECLARE ... CONSTANT` изисква първоначална стойност; присъване на константа се отхвърля в компилиране; запис на `NULL` в променлива с `NOT NULL` генерира `22004`.
- `GET CURRENT DIAGNOSTICS` приема само `ROW_COUNT`; `GET STACKED DIAGNOSTICS` приема полета за изключения и при липса на активен обработчик връща `0Z002`.
- `AND` / `OR` късират според SQL логиката на три стойности, следователно `false AND expr` не изчислява `expr`.
- При навлизане в блок се нулират слотовете, декларирани в него; `DECLARE` блокове вътре в цикъл започват с празни променливи при всяка итерация.
- Етикетът `END` трябва да съответства на етикета на блока или цикъла; вложените блокове трябва да завършват с точка-запетайка.
- Функции с `OUT` параметри, които връщат `RETURNS SETOF record`, връщат редове чрез `RETURN NEXT;`; скаларни функции с `OUT` параметри връщат изходния ред при достигане на края на изпълнението.

## Дизайн

`PlSqlHost` е trait с нулев разход, маркиран като `!Send`; извикващият го подава чрез статически деспатч в рамките на едно ядро. Интерпретаторът предава на домакина само SQL текста и параметрите; извиквания на функции и преобразувания на типове в изрази също минават през домакина, така че тук няма зависимост от каталог и тип-I/O.

`LoweredRoutine` е замразеният входен елемент, при който компилираният продукт се проектира в `anydb_sql_vm`: той запазва името на рутината и началния блок на споделения виртуален процесор, а `run` изпълнява със семантика на PostgreSQL изрази върху извикващото ядро. Компилационното представяне може да се развива напред, като извикващите разчитат единствено на този сигнатурен интерфейс.

Дълбочината на точките за запазване при `EXCEPTION` се излага през `PlSqlHost::savepoint_depth`; `TableStore` отлага оптимистичния `kv_flush` при дълбочина, по-голяма от нула, за да избегне ситуация, в която вече записани ключове не могат да се извадят локално.

Кешът на функции се индексира по OID или хаш на изходния текст, използва интразивен списък за поддържане на LRU, като търсене, издигане и изхвърляне са `O(1)`.
