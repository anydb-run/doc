# anydb_plpgsql

Компілятор, інтерпретатор та рушій підтранзакцій обробки винятків PL/pgSQL для PostgreSQL 19.

Компілює блоки `CREATE FUNCTION`, `CREATE PROCEDURE` та безіменні блоки `DO` в індексовану IR, яка виконується на власному реакторі `hio`; слоти змінних нумеруються на етапі компіляції та безпосередньо читаються за індексом через `Vec<OwnedDatum>` у часі виконання, без пошуку за назвою.

## Використання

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

  // Один кеш на ядро; при влучанні зберіганий компільований IR повторно використовується напряму.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Справжній виконавець прив'язує prepare/execute до транзакцій TiKV та каталогу.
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

## Можливості

- Параметри та повернення: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скаляри, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Керування потоком: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамічне `EXECUTE ... USING`.
- Винятки: вхід у блок з `EXCEPTION` додає неявну точку збереження; після перехоплення відмикаються лише записи та нові песимістичні блоки, створені в цьому блоці, локальні змінні зберігаються, транзакція лишається придатною (без переходу в `25P02`), а `GET STACKED DIAGNOSTICS` заповнюється.
- Керування транзакціями: лише неатомарні виклики `CALL procedure()` на верхньому рівні дозволяють `COMMIT`/`ROLLBACK`; явні транзакції, звичайні функції, тригери та блоки `EXCEPTION` повертають `2D000`. Курсор `FOR rec IN SELECT`, що охоплює `COMMIT`, матеріалізується на початку циклу.
- Вбудований аналіз `LANGUAGE sql`: `InlineEligibility` перевіряє волатильність, повторне обчислення, відповідність `STRICT`, `SECURITY DEFINER`, `SET` на рівні функції та цикли рекурсивних викликів.

## Семантика

- `DECLARE ... CONSTANT` має мати початкове значення; призначення значення константі відхиляється на етапі компіляції; запис `NULL` у змінну `NOT NULL` викликає `22004`.
- `GET CURRENT DIAGNOSTICS` приймає лише `ROW_COUNT`; `GET STACKED DIAGNOSTICS` приймає поля винятків і викликає `0Z002`, якщо не існує активного обробника.
- `AND` / `OR` використовують коротке замикання згідно з тризначною логікою SQL, тому `false AND expr` не обчислює `expr`.
- Увхід у блок скидає слоти, які він оголосив; блок `DECLARE` всередині циклу розпочинається з порожніх змінних на кожній ітерації.
- Мітка `END` має збігатися з міткою відповідного блоку або циклу; вкладені блоки мають завершуватися крапкою з комою.
- Функція `RETURNS SETOF record` з параметрами `OUT` повертає рядки через `RETURN NEXT;`; скалярна функція з параметрами `OUT` повертає вихідний рядок, коли виконання досягає кінця.

## Проєкт

`PlSqlHost` — це трейт `!Send` без додаткових витрат; виклики передають його через статичну диспетчеризацію в межах одного ядра. Інтерпретатор передає хосту лише SQL-текст і параметри, а виклики функцій та перетворення типів у виразах також проходять через хост, тому цей шар не залежить від каталогів чи ввід-вивід даних типів.

`LoweredRoutine` — це заморожена точка входу після зниження зкомпільованого виводу в `anydb_sql_vm`: він зберігає назву рутини та вхідний блок спільної віртуальної машини, а `run` виконується на ядрі, що викликає, з семантикою виразів PostgreSQL. Представлення компіляції може й надалі еволюціонувати, тоді як виклики залежать лише від цієї сигнатури.

Глибина savepoint для `EXCEPTION` доступна через `PlSqlHost::savepoint_depth`; коли глибина більша за нуль, `TableStore` відкладає оптимістичний `kv_flush`, щоб уникнути неможливості локально вилучити вже збережені ключі.

Кеш функцій індексується за OID або хешем початкового коду та підтримує список LRU через вбудований зв'язний список; пошуки, просування та видалення є `O(1)`.
