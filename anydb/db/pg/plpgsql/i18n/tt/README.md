# anydb_plpgsql

PostgreSQL 19 өчен PL/pgSQL компиляторы, интерпретаторы һәм исключениеләр өчен субтранзакцияләр механизмы.

Ул `CREATE FUNCTION`, `CREATE PROCEDURE` һәм исемсез `DO` блокларын индексланган арадаш күрсәтелешкә (IR) компиляцияли; бу IR үзенә караган `hio` реакторында эшли. Үзгәрмәләрнең урыннары компиляция вакытында номерлана, ә эш вакытында исем эзләү таләп ителмичә, `Vec<OwnedDatum>` аша турыдан-туры индекс буенча укыла.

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

  // Һәр үзәк өчен бер кэш; уңышлы табылу очрагында алдан компиляцияләнгән IR турыдан-туры кабат кулланыла.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Чын башкаручы prepare/execute операцияләрен TiKV транзакцияләре һәм каталогы белән бәйләй.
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
- Башкару тәртибе: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамик `EXECUTE ... USING`.
- Исключениеләр белән идарә итү: `EXCEPTION` булган блокка кергәндә яшерен саклау ноктасы куела; исключениене тотканнан соң бу блок эчендә башкарылган язу операцияләре һәм яңа пессимистик бикләр генә кире кайтарыла, ә җирле үзгәрмәләр саклана, транзакция исә кулланылышта кала (ул `25P02` халәтенә күчми), шулай ук `GET STACKED DIAGNOSTICS` тулыландырыла.
- Транзакцияләр белән идарә итү: `COMMIT`/`ROLLBACK` рөхсәт ителүе бары тик иң өске дәрәҗәдәге атомар булмаган `CALL procedure()` өчен мөмкин; ачык транзакцияләр, гадәти функцияләр, триггерлар һәм `EXCEPTION` блоклары `2D000` кайтара. `COMMIT` аша дәвам итүче `FOR rec IN SELECT` курсоры цикл башында матдиләштерелә.
- `LANGUAGE sql` эчке анализлау: `InlineEligibility` үзгәрүчәнлекне, кабат исәпләүне, `STRICT` туры килүен, `SECURITY DEFINER`не, функция дәрәҗәсендәге `SET`не һәм рекурсив чакырулар циклын тикшерә.

## Семантика

- `DECLARE ... CONSTANT` башлангыч кыйммәткә ия булырга тиеш; константага кыйммәт бирү компиляция вакытында кире кагыла; `NOT NULL` үзгәрмәсенә `NULL` язу `22004` исключениесен тудыра.
- `GET CURRENT DIAGNOSTICS` бары тик `ROW_COUNT`ны кабул итә; `GET STACKED DIAGNOSTICS` исключениенең кырларын кабул итә, ә актив эшкәртүче булмаганда `0Z002` исключениесен тудыра.
- `AND` / `OR` SQLның өч кыйммәтле логикасына туры килеп, кыска юллы исәпләүне куллана, шуңа күрә `false AND expr` очрагында `expr` исәпләнми.
- Блокка кергәндә анда игълан ителгән үзгәрмәләрнең урыннары яңадан көйләнә; цикл эчендәге `DECLARE` блокларында һәр итерация башында үзгәрмәләр буш була.
- `END` тамгасы үзе эчендәге блокның яки циклның тамгасы белән туры килергә тиеш; эчке блоклар нокталы өтер белән тәмамланырга тиеш.
- `OUT` параметрлары булган `RETURNS SETOF record` функциясе `RETURN NEXT;` ярдәмендә юллар кайтара; `OUT` параметрлары булган скаляр функция эшләү тәмамланганда чыгу юлын кайтара.

## Дизайн

`PlSqlHost` — нуль чыгымлы `!Send` трейты; чакыручы тараф аны бер үзәк эчендә статик диспетчерлаштыру аша тапшыра. Интерпретатор хостка бары тик SQL текстын һәм параметрларны гына тапшыра; экспрессияләрдәге функция чакырулары һәм типларны үзгәртүләр дә хост аша башкарыла, шуңа күрә бу катлам каталогка яки типларның керү-чыгуына бәйле түгел.

`LoweredRoutine` — компиляция нәтиҗәләрен `anydb_sql_vm` дәрәҗәсенә төшергәннән соң барлыкка килгән катып калган кереш ноктасы: ул рутинаның исемен һәм уртак виртуаль машина өчен кереш блогын саклый, ә `run` аны чакыручы үзәктә PostgreSQL экспрессияләре семантикасы белән башкара. Компиляцияләнгән күрсәтелешне алга таба үзгәртеп буладыр, ә чакыручы тараф бары тик шушы бердәнбер имзага таяна.

`EXCEPTION` саклау нокталарының тирәнлеге `PlSqlHost::savepoint_depth` аша күрсәтелә; тирәнлек нульдән зур булганда, `TableStore` оптимистик `kv_flush`ны тоткарлый, бу инде дискка язылган ачкычларны җирле рәвештә бетереп булмаслык хәлгә китермәскә ярдәм итә.

Функцияләр кэшы OID яки чыганак текст хэшы буенча индекслана һәм инвазив бәйләнгән исемлек ярдәмендә LRU исемлеген саклый; эзләү, исемлектә югары күтәрү һәм исемлектән чыгару операцияләренең барысы да `O(1)` вакытта башкарыла.
