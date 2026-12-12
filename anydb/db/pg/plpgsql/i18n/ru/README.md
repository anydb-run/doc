# anydb_plpgsql

Компилятор, интерпретатор и подтранзакционный движок обработки исключений PL/pgSQL в PostgreSQL 19.

Он компилирует `CREATE FUNCTION`, `CREATE PROCEDURE` и анонимные блоки `DO` в индексированный IR, который выполняется в соответствующем реакторе `hio`; слоты переменных нумеруются на этапе компиляции и во время выполнения считываются напрямую по индексу через `Vec<OwnedDatum>`, без поиска по имени.

## Использование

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

  // По одному кэшу на ядро; при попадании в кэш повторно используется уже скомпилированный IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Реальный исполнитель связывает prepare/execute с транзакциями и каталогом TiKV.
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

## Возможности

- Параметры и возвращаемые значения: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скаляры, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Управление потоком: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамический `EXECUTE ... USING`.
- Исключения: при входе в блок с `EXCEPTION` в стек помещается неявная точка сохранения; после перехвата откатываются только записи и новые пессимистические блокировки этого блока, локальные переменные сохраняются, транзакция остаётся доступной (без перехода в `25P02`), а также заполняются данные через `GET STACKED DIAGNOSTICS`.
- Управление транзакциями: только вызовы на верхнем уровне в виде неатомарных `CALL procedure()` допускают `COMMIT`/`ROLLBACK`; в явных транзакциях, обычных функциях, триггерах и блоках `EXCEPTION` возвращается код `2D000`. Курсоры `FOR rec IN SELECT`, пересекающие `COMMIT`, материализуются при входе в цикл.
- Анализ встроенного кода `LANGUAGE sql`: `InlineEligibility` проверяет изменчивость, возможность повторного вычисления, соответствие `STRICT`, `SECURITY DEFINER`, установки на уровне функции и циклы рекурсивных вызовов.

## Семантика

- Объявления `DECLARE ... CONSTANT` должны иметь начальное значение; присваивание константам отклоняется на этапе компиляции; запись `NULL` в переменную `NOT NULL` приводит к ошибке `22004`.
- `GET CURRENT DIAGNOSTICS` принимает только `ROW_COUNT`; `GET STACKED DIAGNOSTICS` принимает поля исключений и при отсутствии активного обработчика возвращает ошибку `0Z002`.
- `AND` / `OR` выполняют короткое замыкание в соответствии с трёхзначной логикой SQL, поэтому `false AND expr` не вычисляет `expr`.
- При входе в блок слоты, объявленные в этом блоке, сбрасываются; блоки `DECLARE` внутри цикла на каждой итерации начинаются с пустого набора переменных.
- Тег `END` должен совпадать с тегом блока или цикла, а вложенные блоки должны завершаться точкой с запятой.
- Функция `RETURNS SETOF record` с параметрами `OUT` возвращает строки с помощью `RETURN NEXT;`; скалярная функция с параметрами `OUT` возвращает выходные значения по завершении выполнения.

## Проектирование

`PlSqlHost` — это трейт `!Send` с нулевыми накладными расходами; вызывающая сторона передаёт его на одно ядро через статическую диспетчеризацию. Интерпретатор передаёт хосту только текст SQL и параметры; вызовы функций и преобразования типов в выражениях также выполняются через хост, поэтому здесь не требуется ни каталог, ни ввод-вывод типов.

`LoweredRoutine` — это замороженная точка входа, полученная в результате сведения результата компиляции к формату `anydb_sql_vm`: она сохраняет имя процедуры и начальный блок для общей виртуальной машины, а `run` выполняет его на ядре вызова в соответствии с семантикой выражений PostgreSQL. Представление компиляции может и дальше развиваться, а вызывающая сторона зависит только от этой сигнатуры.

Глубина точек сохранения `EXCEPTION` доступна через `PlSqlHost::savepoint_depth`; при глубине больше нуля `TableStore` откладывает оптимистичный `kv_flush`, чтобы избежать невозможности локального отката уже записанных на диск ключей.

Кэш функций индексируется по OID или хэшу исходного текста; для поддержания LRU используется инвазивный связанный список, поэтому поиск, повышение приоритета и вытеснение выполняются за `O(1)`.
