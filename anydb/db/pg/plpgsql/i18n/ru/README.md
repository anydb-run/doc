# anydb_plpgsql

Компилятор, интерпретатор и подсистема субтранзакций исключений PL/pgSQL для PostgreSQL 19.

Скомпилированные `CREATE FUNCTION`, `CREATE PROCEDURE` и анонимные блоки `DO` представляются в виде проиндексированного IR, который выполняется на реакторе `hio`-обладателя; слоты переменных нумеруются на этапе компиляции и в рантайме читаются напрямую по индексу через `Vec<OwnedDatum>`, без поиска по имени.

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

  // По одному кэшу на ядро; при попадании скомпилированный IR переиспользуется напрямую.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Фактический исполнитель связывает prepare/execute с транзакциями TiKV и каталогом.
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

- Параметры и возвращаемые значения: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скалярные типы, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Управление потоком: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамический `EXECUTE ... USING`.
- Исключения: при входе в блок с `EXCEPTION` создаётся неявный savepoint; после перехвата откатываются только записи и новые пессимистичные замки, сделанные в этом блоке; локальные переменные сохраняются, транзакция остаётся пригодной для использования (без перехода в состояние `25P02`), и данные `GET STACKED DIAGNOSTICS` заполняются.
- Управление транзакциями: только верхнеуровневый неатомарный `CALL procedure()` допускает `COMMIT`/`ROLLBACK`; явные транзакции, обычные функции, триггеры и блоки `EXCEPTION` возвращают код `2D000`. Курсор `FOR rec IN SELECT`, охватывающий `COMMIT`, материализуется в момент начала цикла.
- Встроенный анализ для `LANGUAGE sql`: `InlineEligibility` проверяет волатильность, многократную оценку, соответствие `STRICT`, `SECURITY DEFINER`, `SET` на уровне функции и циклы рекурсивных вызовов.

## Семантика

- Декларация `DECLARE ... CONSTANT` требует начального значения; присваивание константе отклоняется на этапе компиляции; запись `NULL` в переменную `NOT NULL` вызывает ошибку `22004`.
- `GET CURRENT DIAGNOSTICS` принимает только `ROW_COUNT`; `GET STACKED DIAGNOSTICS` принимает поля исключений и вызывает ошибку `0Z002`, если не существует активного обработчика.
- Операторы `AND` / `OR` используют короткое замыкание согласно трёхзначной логике SQL, поэтому `false AND expr` не вычисляет `expr`.
- При входе в блок сбрасываются объявленные в нём слоты; блок `DECLARE` внутри цикла начинает каждую итерацию с пустых переменных.
- Метка `END` должна совпадать с меткой соответствующего блока или цикла; вложенные блоки должны завершаться точкой с запятой.
- Функция `RETURNS SETOF record` с параметрами `OUT` возвращает строки через `RETURN NEXT;`; скалярная функция с параметрами `OUT` возвращает выходную строку при достижении конца выполнения.

## Архитектура

`PlSqlHost` — это трейт `!Send` с нулевыми накладными расходами; вызывающая сторона передаёт его через статическую диспетчеризацию в рамках одного ядра. Интерпретатор передаёт хосту только SQL-текст и параметры, а вызовы функций и преобразования типов в выражениях также выполняются через хост, поэтому этот уровень не зависит от каталогов или операций ввода-вывода типов.

`LoweredRoutine` — это зафиксированная точка входа после опускания скомпилированного кода в `anydb_sql_vm`: она хранит имя процедуры и входной блок общей виртуальной машины, а `run` выполняется на вызывающем ядре с семантикой выражений PostgreSQL. Представление скомпилированного кода может продолжать эволюционировать, при этом вызывающие стороны зависят только от этой сигнатуры.

Глубина savepoint для `EXCEPTION` доступна через `PlSqlHost::savepoint_depth`; когда глубина больше нуля, `TableStore` откладывает оптимистичный `kv_flush`, чтобы не заблокировать локальное удаление уже зафиксированных ключей.

Кеш функций индексируется по OID или хешу исходного текста и поддерживает список LRU через вторженный связный список; поиск, продвижение и извлечение выполняются за `O(1)`.
