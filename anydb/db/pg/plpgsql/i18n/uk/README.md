# anydb_plpgsql

Компілятор, інтерпретатор і підтранзакційний механізм обробки винятків PL/pgSQL у PostgreSQL 19.

Він компілює `CREATE FUNCTION`, `CREATE PROCEDURE` та анонімні блоки `DO` в індексоване проміжне представлення (IR), яке виконується у відповідному реакторі `hio`; слоти змінних нумеруються під час компіляції й під час виконання безпосередньо читаються за індексом через `Vec<OwnedDatum>`, без потреби пошуку за назвою.

## Застосування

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

  // Один кеш на кожне ядро; у разі влучання безпосередньо повторно використовується вже скомпільоване IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Фактичний виконавець пов'язує prepare/execute з транзакціями та каталогом TiKV.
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

## Функціональні можливості

- Параметри та значення повернення: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скаляри, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Керування потоком: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамічне `EXECUTE ... USING`.
- Обробка винятків: під час входу до блоку з `EXCEPTION` створюється неявна точка збереження; після перехоплення скасовуються лише записи та нові песимістичні блоки, виконані в межах цього блоку, локальні змінні зберігаються, а транзакція залишається доступною (не переходить у стан `25P02`); також заповнюються дані через `GET STACKED DIAGNOSTICS`.
- Керування транзакціями: лише неатомарний `CALL procedure()` на найвищому рівні допускає `COMMIT`/`ROLLBACK`; явні транзакції, звичайні функції, тригери та блоки `EXCEPTION` повертають `2D000`. Курсор `FOR rec IN SELECT`, що перетинає `COMMIT`, матеріалізується на початку циклу.
- Аналіз вбудованого коду `LANGUAGE sql`: `InlineEligibility` перевіряє мінливість, повторне обчислення, відповідність `STRICT`, `SECURITY DEFINER`, установки на рівні функції та цикли рекурсивних викликів.

## Семантика

- `DECLARE ... CONSTANT` обов'язково має мати початкове значення; присвоєння значення константі відхиляється під час компіляції; запис `NULL` у змінну `NOT NULL` спричиняє `22004`.
- `GET CURRENT DIAGNOSTICS` приймає лише `ROW_COUNT`; `GET STACKED DIAGNOSTICS` приймає поля винятку й у разі відсутності активного обробника викидає `0Z002`.
- `AND` / `OR` виконують коротке замикання відповідно до тризначної логіки SQL, тому `false AND expr` не обчислює `expr`.
- Під час входу до блоку слоти змінних, оголошених у ньому, скидаються; у блоках `DECLARE` всередині циклу змінні порожні на початку кожної ітерації.
- Мітка `END` має відповідати мітці блоку або циклу, у якому вона розташована; вкладені блоки мають завершуватися крапкою з комою.
- Функція `RETURNS SETOF record` з параметрами `OUT` повертає рядки за допомогою `RETURN NEXT;`; скалярна функція з параметрами `OUT` повертає вихідний рядок після досягнення кінця виконання.

## Проєкт

`PlSqlHost` — це трейт `!Send` із нульовими накладними витратами; викликавач передає його через статичну диспетчеризацію в межах одного ядра. Інтерпретатор передає хосту лише текст SQL і параметри; виклики функцій і перетворення типів у виразах також виконуються через хост, тому цей рівень не залежить від каталогу чи введення-виведення типів.

`LoweredRoutine` — це заморожена точка входу, отримана шляхом зниження результатів компіляції до `anydb_sql_vm`: вона зберігає назву процедури та вхідний блок спільного віртуального машини, а `run` виконується на ядрі виклику з семантикою виразів PostgreSQL. Компіляційне представлення може й надалі розвиватися, тоді як викликач залежить лише від цієї єдиної сигнатури.

Глибина точок збереження `EXCEPTION` відкривається через `PlSqlHost::savepoint_depth`; коли глибина більша за нуль, `TableStore` відстрочує оптимістичний `kv_flush`, щоб уже збережені ключі можна було локально вилучити.

Кеш функцій індексується за OID або хешем вихідного тексту, а список LRU підтримується за допомогою інвазивного зв'язного списку; пошук, підвищення та витіснення виконуються за `O(1)`.
