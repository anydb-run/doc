# anydb_plpgsql

Компиляторът, интерпретаторът и подмеханизмът за изключения на PL/pgSQL в PostgreSQL 19.

Той компилира `CREATE FUNCTION`, `CREATE PROCEDURE` и анонимните блокове `DO` в индексиран междинен представ (IR), който се изпълнява върху съответния реактор `hio`; слотовете за променливи се номерират по време на компилирането и при изпълнение се четат директно по индекс чрез `Vec<OwnedDatum>`, без да е необходимо търсене по име.

## Начин на употреба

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

  // По един кеш за всяко ядро; при попадение компилираният IR се използва директно.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Реалният изпълнител свързва prepare/execute с транзакциите и каталога на TiKV.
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

## Функционални характеристики

- Параметри и връщани стойности: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скаларни стойности, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Контрол на потока: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамичен `EXECUTE ... USING`.
- Обработка на изключения: при влизане в блок с `EXCEPTION` се добавя невидима точка за запазване; след заснемане се отменят само записите и новите песимистични брави, извършени в този блок, като локалните променливи се запазват, а транзакцията остава налична (без да навлиза в състояние `25P02`) и се попълва `GET STACKED DIAGNOSTICS`.
- Контрол на транзакциите: само неатомарният `CALL procedure()` на най-високо ниво позволява `COMMIT`/`ROLLBACK`; явните транзакции, обикновените функции, тригерите и блоковете `EXCEPTION` връщат `2D000`. Курсорът `FOR rec IN SELECT`, простиращ се през `COMMIT`, се материализира в началото на цикъла.
- Анализ на инлайна в `LANGUAGE sql`: `InlineEligibility` проверява променливостта, многократното изчисляване, съответствието на `STRICT`, `SECURITY DEFINER`, задаванията на ниво функция и циклите на рекурсивни извиквания.

## Семантика

- `DECLARE ... CONSTANT` трябва да има начална стойност; присвояването на стойност на константа се отхвърля при компилиране; записването на `NULL` в променлива с `NOT NULL` задейства `22004`.
- `GET CURRENT DIAGNOSTICS` приема само `ROW_COUNT`; `GET STACKED DIAGNOSTICS` приема полета на изключенията и при липса на активен обработчик изхвърля `0Z002`.
- `AND` / `OR` спазват тризначната логика на SQL при късо съединение, поради което `false AND expr` не изчислява `expr`.
- При влизане в блок слотовете на променливите, декларирани в него, се нулират; променливите в блок `DECLARE` вътре в цикъл са празни в началото на всяка итерация.
- Етикетът `END` трябва да съответства на етикета на съответния блок или цикъл; вложените блокове трябва да завършват с точка и запетая.
- Функция с `RETURNS SETOF record` и параметри `OUT` връща редове чрез `RETURN NEXT;`; скаларна функция с параметри `OUT` връща изходния ред, когато изпълнението достигне края.

## Проектиране

`PlSqlHost` е trait с нулеви разходи и `!Send`; извикващият код го предава чрез статично разпределяне в рамките на едно ядро. Интерпретаторът предава на хоста само SQL текста и параметрите, а извикванията на функции и преобразуванията на типове в изразите също се извършват чрез хоста, поради което този слой не зависи от каталога или от въвеждането/извеждането на типове.

`LoweredRoutine` е замразена входна точка, получена след свеждане на компилирания резултат до `anydb_sql_vm`: тя съхранява името на процедурата и входния блок на споделения виртуален механизъм, а `run` се изпълнява на извикващото ядро със семантиката на изразите в PostgreSQL. Компилационното представ може да продължи да се развива, докато извикващият код разчита единствено на този единствен подпис.

Дълбочината на точките за запазване на `EXCEPTION` се предоставя чрез `PlSqlHost::savepoint_depth`; когато дълбочината е по-голяма от нула, `TableStore` отлага оптимистичното `kv_flush`, за да не прави невъзможно местното отхвърляне на вече персистираните ключове.

Кешът на функциите е индексиран по OID или по хеша на изходния текст и поддържа LRU списък чрез инвазивна свързана листа; намирането, издигането и изтласкването са с `O(1)`.
