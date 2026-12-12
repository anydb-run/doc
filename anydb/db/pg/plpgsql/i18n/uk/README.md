# anydb_plpgsql

Компілятор PL/pgSQL, інтерпретатор і підтранзакційний механізм обробки винятків у PostgreSQL 19.

Він компілює `CREATE FUNCTION`, `CREATE PROCEDURE` та анонімні блоки `DO` у індексований IR, який виконується у відповідному стеку `hio`; слоти змінних нумеруються на етапі компіляції, а під час виконання читаються безпосередньо за індексом через `Vec<OwnedDatum>`, без пошуку за іменем.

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

  // Один кеш на ядро; після влучання безпосередньо повторно використовується вже скомпільований IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Реальний виконавець під'єднує prepare/execute до транзакцій і каталогу TiKV.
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
- Керування потоком: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамічний `EXECUTE ... USING`.
- Винятки: під час входу до блоку з `EXCEPTION` у стек додається неявна точка збереження; після перехоплення скасовуються лише записи та нові песимістичні блоки цього блоку, локальні змінні зберігаються, транзакція залишається придатною для відновлення (без переходу у стан `25P02`), а також заповнюються дані через `GET STACKED DIAGNOSTICS`.
- Керування транзакціями: лише неатомний `CALL procedure()` на найвищому рівні допускає `COMMIT`/`ROLLBACK`; у межах явної транзакції, звичайної функції, тригера та блоку `EXCEPTION` повертається `2D000`. Курсор у `FOR rec IN SELECT`, що перетинає `COMMIT`, матеріалізується на момент входу в цикл.
- Вбудований аналіз `LANGUAGE sql`: `InlineEligibility` перевіряє мінливість, повторне обчислення, відповідність `STRICT`, `SECURITY DEFINER`, налаштування на рівні функції та цикли рекурсивних викликів.

## Семантика

- `DECLARE ... CONSTANT` обов'язково має мати початкове значення; присвоєння значення константі відхиляється на етапі компіляції; запис `NULL` у змінну `NOT NULL` спричиняє помилку `22004`.
- `GET CURRENT DIAGNOSTICS` приймає лише `ROW_COUNT`; `GET STACKED DIAGNOSTICS` приймає поля винятку, а за відсутності активного обробника повертає `0Z002`.
- `AND` / `OR` виконують коротке замикання відповідно до тризначної логіки SQL, тому `false AND expr` не обчислює `expr`.
- Під час входу до блоку скидаються слоти, оголошені в ньому; блок `DECLARE` у межах циклу на кожній ітерації починається з порожнього набору змінних.
- Мітка `END` має збігатися з міткою блоку або циклу, а вкладені блоки мають завершуватися крапкою з комою.
- Функція `RETURNS SETOF record` з параметрами `OUT` повертає рядки за допомогою `RETURN NEXT;`; скалярна функція з параметрами `OUT` повертає вихідний рядок після досягнення кінця виконання.

## Проєктування

`PlSqlHost` — це безвитратний trait `!Send`, який викликач передає усередині одного ядра за допомогою статичної диспетчеризації. Інтерпретатор передає хосту лише текст SQL і параметри; виклики функцій і приведення типів у виразах також обробляються хостом, тому тут не потрібні каталог та ввід-вивід типів.

`LoweredRoutine` — це заморожена точка входу, до якої результат компіляції зводиться для `anydb_sql_vm`: вона зберігає ім'я процедури та вхідний блок спільної віртуальної машини, а `run` виконує його на ядрі виклику відповідно до семантики виразів PostgreSQL. Представлення компіляції може й надалі розвиватися, а викликач залежить лише від цієї підписи.

Глибина точок збереження `EXCEPTION` відкривається через `PlSqlHost::savepoint_depth`; коли глибина більша за нуль, `TableStore` відкладає оптимістичний `kv_flush`, щоб уже записані на диск ключі можна було локально вилучити.

Кеш функцій індексується за OID або хешем вихідного тексту, а для підтримки LRU використовується інвазивний зв'язаний список; пошук, підвищення елемента в списку та вилучення мають складність `O(1)`.
