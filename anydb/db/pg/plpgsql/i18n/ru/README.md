# anydb_plpgsql

Компилятор, интерпретатор и подтранзакционная система обработки исключений PL/pgSQL в PostgreSQL 19.

Он компилирует `CREATE FUNCTION`, `CREATE PROCEDURE` и анонимные блоки `DO` в индексированное промежуточное представление (IR), которое выполняется в соответствующем реакторе `hio`; слоты переменных нумеруются на этапе компиляции и во время выполнения считываются напрямую по индексу через `Vec<OwnedDatum>`, без необходимости поиска по имени.

## Применение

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

  // Один кэш на каждое ядро; при попадании в кэш повторно используется уже скомпилированное IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Фактический исполнитель связывает prepare/execute с транзакциями и каталогом TiKV.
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
- Обработка исключений: при входе в блок с `EXCEPTION` создаётся неявная точка сохранения; после перехвата откатываются только записи и новые пессимистические блокировки, выполненные внутри этого блока, локальные переменные сохраняются, транзакция остаётся доступной (не переходит в состояние `25P02`), и заполняется `GET STACKED DIAGNOSTICS`.
- Управление транзакциями: только вызов процедуры на верхнем уровне без атомарности `CALL procedure()` допускает `COMMIT`/`ROLLBACK`; явные транзакции, обычные функции, триггеры и блоки `EXCEPTION` возвращают `2D000`. Курсор `FOR rec IN SELECT`, пересекающий `COMMIT`, материализуется в начале цикла.
- Анализ встроенного кода `LANGUAGE sql`: `InlineEligibility` проверяет изменчивость, повторное вычисление, соответствие `STRICT`, `SECURITY DEFINER`, установки на уровне функции и циклы рекурсивных вызовов.

## Семантика

- Объявления `DECLARE ... CONSTANT` должны иметь начальное значение; присваивание константе отклоняется на этапе компиляции; запись `NULL` в переменную `NOT NULL` вызывает `22004`.
- `GET CURRENT DIAGNOSTICS` принимает только `ROW_COUNT`; `GET STACKED DIAGNOSTICS` принимает поля исключений и при отсутствии активного обработчика выбрасывает `0Z002`.
- `AND` / `OR` выполняют короткое замыкание в соответствии с трёхзначной логикой SQL, поэтому `false AND expr` не вычисляет `expr`.
- При входе в блок слоты объявленных в нём переменных сбрасываются; в блоках `DECLARE` внутри цикла на каждой итерации переменные изначально пусты.
- Тег `END` должен совпадать с тегом блока или цикла, в котором он находится; вложенные блоки должны завершаться точкой с запятой.
- Функция `RETURNS SETOF record` с параметрами `OUT` возвращает строки через `RETURN NEXT;`; скалярная функция с параметрами `OUT` возвращает выходные строки по завершении выполнения.

## Архитектура

`PlSqlHost` — это трейт `!Send` с нулевыми накладными расходами; вызывающая сторона передаёт его внутри одного ядра через статическую диспетчеризацию. Интерпретатор передаёт хосту только текст SQL и параметры; вызовы функций и преобразования типов в выражениях также выполняются через хост, поэтому этот уровень не зависит от каталога или ввода-вывода типов.

`LoweredRoutine` — это замороженная точка входа, полученная после понижения результатов компиляции до уровня `anydb_sql_vm`: она хранит имя процедуры и входной блок общей виртуальной машины; `run` выполняется на вызывающем ядре с семантикой выражений PostgreSQL. Компилируемое представление может продолжать развиваться, а вызывающая сторона зависит только от этой единственной сигнатуры.

Глубина точек сохранения для `EXCEPTION` доступна через `PlSqlHost::savepoint_depth`; при глубине больше нуля `TableStore` откладывает оптимистичный `kv_flush`, чтобы уже сохранённые ключи можно было локально откатить.

Кэш функций индексируется по OID или хэшу исходного текста и поддерживает список LRU с помощью инвазивной связной списки; поиск, повышение и вытеснение выполняются за `O(1)`.
