# anydb_plpgsql

PostgreSQL 19 өчен PL/pgSQL компиляторы, интерпретаторы һәм исключениеләр өчен субтранзакцияләр механизмы.

Ул `CREATE FUNCTION`, `CREATE PROCEDURE` һәм исемсез `DO` блокларын индекслы IR форматына компиляцияли һәм аларны тиешле `hio` реакторында башкара; үзгәрмәләр урынчыклары компиляция вакытында номерлана, ә эш вакытында `Vec<OwnedDatum>` аша индексы буенча турыдан-туры укыла, исемнәр эзләү башкарылмый.

## Куллану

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

  // Һәр үзәк өчен бер кэш; уңышлы табылган очракта компиляцияләнгән IR турыдан-туры кабат кулланыла.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Чын башкаручы prepare/execute эшләрен TiKV транзакцияләре һәм каталогына тоташтыра.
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

## Мөмкинлекләр

- Параметрлар һәм кайтару кыйммәтләре: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скалярлар, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Башкару агымы: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамик `EXECUTE ... USING`.
- Исключениеләр: `EXCEPTION` булган блокка кергәндә яшерен саклау ноктасы өстәлә; исключениене тотканнан соң бу блок эчендә ясалган язулар һәм яңа пессимистик бикләүләр генә кире кайтарыла, локаль үзгәрмәләр саклана, транзакцияне куллануны дәвам итәргә мөмкин (`25P02` халәтенә керелми), шулай ук `GET STACKED DIAGNOSTICS` тутырыла.
- Транзакцияләрне идарә итү: бары тик иң өске дәрәҗәдәге атомар булмаган `CALL procedure()` гына `COMMIT`/`ROLLBACK` ясарга мөмкинлек бирә; ачык транзакцияләр, гадәти функцияләр, триггерлар һәм `EXCEPTION` блоклары эчендә `2D000` кайтарыла. `COMMIT` аша сузылган `FOR rec IN SELECT` курсоры цикл башланганда ук матдиләштерелә.
- `LANGUAGE sql` эчендә инлайнь анализлау: `InlineEligibility` үзгәрүчәнлекне, кабат исәпләүне, `STRICT` туры килүен, `SECURITY DEFINER`не, функция дәрәҗәсендәге `SET`не һәм рекурсив чакырулар циклын тикшерә.

## Семантика

- `DECLARE ... CONSTANT` башлангыч кыйммәт белән билгеләнергә тиеш; константага кыйммәт бирү компиляция вакытында кире кагыла; `NOT NULL` үзгәрмәсенә `NULL` язганда `22004` хатасы бирелә.
- `GET CURRENT DIAGNOSTICS` бары тик `ROW_COUNT`ны кабул итә; `GET STACKED DIAGNOSTICS` исключениегә бәйле кырларны кабул итә, ә актив эшкәртүче булмаганда `0Z002` хатасы бирә.
- `AND` / `OR` SQLның өч кыйммәтле логикасы буенча кыска юл белән эшли, шуңа күрә `false AND expr` очрагында `expr` исәпләнми.
- Блокка кергәндә бу блок эчендә игълан ителгән урынчыклар яңадан көйләнә, ә цикл эчендәге `DECLARE` блоклары һәр итерациядә буш үзгәрмәләр җыелмасыннан башлана.
- `END` тамгасы блок яки цикл тамгасына туры килергә тиеш, эчтә эчкә кергән блоклар нокталы өтер белән тәмамланырга тиеш.
- `OUT` параметрлары булган `RETURNS SETOF record` функциясе `RETURN NEXT;` ярдәмендә юллар кайтара; `OUT` параметрлары булган скаляр функцияләр башкару ахырына җиткәч чыгу юлын кайтара.

## Дизайн

`PlSqlHost` — нуль чыгымлы `!Send` trait, чакыручы як аны бер үзәк эчендә статик тарату аша тапшыра. Интерпретатор хостка SQL текстын һәм параметрларны гына бирә; белдерүләрдәге функция чакырулары һәм типларны үзгәртүләр дә хост аша башкарыла, шуңа күрә монда каталогка һәм типларның керү-чыгуына бәйлелек юк.

`LoweredRoutine` — компиляция нәтиҗәсен `anydb_sql_vm` дәрәҗәсенә төшереп, салкынлатылган керү ноктасы: ул рутин исемен һәм уртак виртуаль машина өчен керү блогын саклый, ә `run` PostgreSQL белдерүләре семантикасы буенча чакыру үзәгендә башкарыла. Компиляцияләнгән күрсәтелешне алга таба үстереп була, ә чакыручы як бары тик шушы бер имзага таяна.

`EXCEPTION` саклау нокталарының тирәнлеге `PlSqlHost::savepoint_depth` аша күрсәтелә; `TableStore` тирәнлек нульдән зур булганда оптимистик `kv_flush` эшен соңга калдыра, шул рәвешле дискка язылган ачкычларны җирле рәвештә бетереп булмаслык хәлгә юл куймый.

Функцияләр кэшы OID яки чыганак текст хэшы буенча индекслана, LRU исәпкә алу өчен инвазив бәйләнгән исемлек кулланыла; эзләү, урынын күтәрү һәм кэштан чыгару операцияләренең барысы да `O(1)` вакытта башкарыла.
