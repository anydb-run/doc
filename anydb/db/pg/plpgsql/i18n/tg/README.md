# anydb_plpgsql

Компилятор, интерпретатор ва муҳаррики зертранзаксияҳои истисно дар PL/pgSQL-и PostgreSQL 19.

Он `CREATE FUNCTION`, `CREATE PROCEDURE` ва блокҳои номаълуми `DO`-ро ба IR-и индексӣ компил мекунад, ки дар реактори соҳибки `hio` иҷро мешавад; слотҳои тағйирёбандаҳо дар вақти компилшавӣ рақамгузорӣ шудаанд ва дар вақти иҷро тавассути индекси бевосита аз рӯи `Vec<OwnedDatum>` хонда мешаванд, бе ҷустуҷӯии ном.

## Истифода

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

  // Як кэш барои ҳар ядро; дар ҳолати мувофиқат, IR-и компилшуда бевосита дубора истифода мешавад.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Иҷрокунаи воқеӣ тайёркунӣ/иҷроро ба транзаксияҳо ва каталоги TiKV пайваст мекунад.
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

## Имкониятҳо

- Параметрҳо ва бозгаштҳо: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скалярҳо, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Идоракунии ҷараён: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамикии `EXECUTE ... USING`.
- Истисноҳо: даромадан ба блоки бо `EXCEPTION` савопойи имплицитӣ мезанад; пас аз гирифтани хато, танҳо навиштанҳо ва қулфҳои ҷадиди пессимистикӣ дар он блок баргардонида мешаванд, тағйирёбандаҳои маҳаллӣ нигоҳ дошта мешаванд, транзаксия истифодашаванда боқӣ мемонад (бе даромадан ба `25P02`), ва `GET STACKED DIAGNOSTICS` пур мешавад.
- Идоракунии транзаксия: танҳо `CALL procedure()`-и сатҳи болотарини ноатомӣ `COMMIT`/`ROLLBACK`-ро имкон медиҳад; транзаксияҳои ошкор, функсияҳои оддӣ, триггерҳо ва блокҳои `EXCEPTION` қимати `2D000`-ро бармегардонанд. Курсори `FOR rec IN SELECT`, ки аз `COMMIT` мегузарад, ҳангоми оғози ҳалқа материалӣ мешавад.
- Таҳлили дохилии `LANGUAGE sql`: `InlineEligibility` ноустуворӣ, таҳлили такрорӣ, мувофиқати `STRICT`, `SECURITY DEFINER`, `SET`-и сатҳи функсия ва ҳалқаҳои зарби рекурсивиро санҷиш мекунад.

## Маъношиносӣ

- `DECLARE ... CONSTANT` бояд қимати ибтидоӣ дошта бошад; таъйин ба константа ҳангоми компилатсия рад карда мешавад; дохиликунани `NULL` ба тағйирноки `NOT NULL` хатои `22004`-ро ба вуҷуд меорад.
- `GET CURRENT DIAGNOSTICS` танҳо `ROW_COUNT`-ро қабул мекунад; `GET STACKED DIAGNOSTICS` майдонҳои истисноиро қабул мекунад ва агар дастгирикунандаи фаъол вуҷуд надошта бошад, `0Z002`-ро ба вуҷуд меорад.
- `AND` / `OR` тибқи мантиқи сегонаи SQL таҳлили сарпачарб доранд, бинобар ин `false AND expr` ифодаи `expr`-ро ҳисоб намекунад.
- Даромадан ба блок слотҳое, ки он эълон кардааст,-ро сифр мекунад; блоки `DECLARE` дар дохили ҳалқа ҳар итратсияро бо тағ
- Нишонаи `END` бояд бо нишонаи блок ё ҳарисаи худ мувофиқ бошад; блокҳои дараҷаҳои дохилӣ бояд бо аломати нуқта-комма иком карда шаванд.
- Функсияи `RETURNS SETOF record` бо параметрҳои `OUT` қаторҳоро тавассути `RETURN NEXT;` бармегардонад; функсияи скалярӣ бо параметрҳои `OUT` қатори хуруҷиро дар сурати расидани иҷро ба охир бармегардонад.

## Лойиа

`PlSqlHost` хосияти `!Send` бо бортари сифрӣ аст; даъакунандагон онро тавассути паҳншавии статикӣ дар дохили яки ядро мегузаронанд. Тафсиргар танҳо матни SQL ва параметрҳоро ба меҳмонкунанда медиҳад ва даъоҳои функсияҳо ва табдилоти намудҳо дар ибораҳо низ тавассути меҳмонкунанда мегузаранд, бинобар ин ин қабат ба каталогҳо ё I/O-и намудҳо вобанест.

`LoweredRoutine` нуқтаи дохили фростониста пас аз пасткунии хуруҷи компилишуда ба `anydb_sql_vm` аст: он номи routine ва блоки дохилии мошини мутақобилро нигоҳ медорад ва `run` дар ядрои даъакунанда бо маънои ибораҳои PostgreSQL иҷро мешавад. Тақсимоти компилатсия метавонад идомаи таҳаввулро гирад, дар ҳоле ки даъакунандагон танҳо ба ин як имзо вобанист.

Дараҷаи savepoint барои `EXCEPTION` тавассути `PlSqlHost::savepoint_depth` дастрас аст; вақте ки дараҷа аз сифр калон бошад, `TableStore` `kv_flush`-и оптимистикиро тахир менамояд, то аз ғайриимконии пошондан-и калидаҳои аллакай нигоҳдошташуда дар маҳал пешгирӣ кунад.

Кэши функсияҳо бо OID ё хэши матни сарчашма индекс карда шудааст ва рӯйхати LRU-ро тавассути рӯйхати пайвастаи ғарбӣ нигоҳ медорад; ҷустуҷӯҳо, тақоммолотҳо ва хориҷкунӣҳо ҳама `O(1)` мебошанд.
