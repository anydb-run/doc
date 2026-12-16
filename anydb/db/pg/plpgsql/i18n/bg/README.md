# anydb_plpgsql

Компиляторът, интерпретаторът и подмеханизмът за изключения на PL/pgSQL в PostgreSQL 19.

Комилира блоковете `CREATE FUNCTION`, `CREATE PROCEDURE` и анонимните `DO` блокове в индексиран IR, който се изпълнява върху притежаващия `hio` реактор; слотовете за променливи се номерират по време на компилация и по време на изпълнение се четат директно по индекс чрез `Vec<OwnedDatum>`, без търсене по име.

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

  // Един кеш за всяко ядро; при попадение компилираният IR се използва директно.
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

- Параметри и връщани стойности: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скалари, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Контрол на потока: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамичен `EXECUTE ... USING`.
- Изключения: навлизането в блок с `EXCEPTION` добавя имплицитна запазена точка; след заснемане на изключение се връщат само записванията и новите песимистични брави, направени в този блок, локалните променливи се запазват, транзакцията остава годна за употреба (без да се влиза в `25P02`), а `GET STACKED DIAGNOSTICS` се попълва.
- Контрол на транзакциите: само неатомично `CALL procedure()` на най-високо ниво разрешава `COMMIT`/`ROLLBACK`; изричните транзакции, обикновените функции, триглърите и блоковете `EXCEPTION` връщат `2D000`. Курсорът `FOR rec IN SELECT`, който пресича `COMMIT`, се материализира при началото на цикъла.
- `LANGUAGE sql` инлайн анализ: `InlineEligibility` проверява волатилността, повтарящата се оценка, съответствието на `STRICT`, `SECURITY DEFINER`, `SET` на ниво функция и циклите на рекурсивни извиквания.

## Семантика

- `DECLARE ... CONSTANT` изисква начална стойност; присъждането към константа се отхвърля при компилиране; записването на `NULL` в променлива `NOT NULL` поражда `22004`.
- `GET CURRENT DIAGNOSTICS` приема само `ROW_COUNT`; `GET STACKED DIAGNOSTICS` приема полета за изключения и поражда `0Z002`, когато не съществува активен обработчик.
- `AND` / `OR` осъществяват късококулиране според логиката с три стойности в SQL, така че `false AND expr` не оценява `expr`.
- Влизането в блок нулира слотовете, които е декларираł; блок `DECLARE` вътре в цикъл започва с празни променливи при всяка итерация.
- Етикетът `END` трябва да съответства на етикета на съответния блок или цикъл; вложените блокове трябва да завършват с точка със запета.
- Функция `RETURNS SETOF record` с параметри `OUT` връща редове чрез `RETURN NEXT;`; скаларна функция с параметри `OUT` връща изходния ред, когато изпълнението стигне края.

## Проектиране

`PlSqlHost` е трейт `!Send` с нулев разход; извикващите го предават чрез статично диспечване в рамките на един процесорен ядро. Интерпретаторът предава на хоста само SQL текст и параметри, а извикванията на функции и преобразуванията на типове в изразите също минават през хоста, така че този слой не зависи от каталоzi или I/O на типовете.

`LoweredRoutine` е замразена входна точка след поничаване на компилирания изход в `anydb_sql_vm`: тя запазва името на рутина и входния блок на споделяната виртуална машина, а `run` се изпълнява на извикващото ядро с семантика на PostgreSQL изрази. Представянето на компилацията може да продължи да се развива, докато извикващите зависят само от тази една сигнатура.

Глобината на savepoint за `EXCEPTION` се излага чрез `PlSqlHost::savepoint_depth`; когато глобината е по-голяма от нула, `TableStore` отлага оптимистичния `kv_flush`, за да избегне да направи вече запазените ключове невъзможни за локално махане.

Кешът на функциите се индексира по OID или хаш на изходния текст и поддържа LRU списък чрез инрузивен свързан списък; търсенията, промоциите и изхвърлянията са всички `O(1)`.
