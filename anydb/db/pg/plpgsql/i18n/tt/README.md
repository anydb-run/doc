# anydb_plpgsql

PostgreSQL 19ның PL/pgSQL компиляторы, интерпретаторы һәм exception аңа-транзакция движокы.

Ул `CREATE FUNCTION`, `CREATE PROCEDURE` һәм аноним `DO` блокларын индексланган IR-гә туплый; тупланган IR эя булган `hio` реакторда эшли; үзгәрүчеләр слотлары компиляция вакытында номерлана һәм runtime-та `Vec<OwnedDatum>` аша индексы буенча турыдан-туры укыла, исем эзләүсез.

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

  // Һәр төенгә бер кэш; cache hit булганда, тупланган IR турыдан-туры кабыл алына.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Чын исполнитель prepare/execute-не TiKV транзакцияләренә һәм каталогка бәйли.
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

- Параметрлар һәм кире кайтару: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скалярлар, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Башкару тәртибе: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамик `EXECUTE ... USING`.
- Exception-лар: `EXCEPTION` белән блокка кергәндә имплицит savepoint торгызала; тотканнан соң, ук блоктагы язулар һәм яңа пессимистик килеп тотулар гына кире алына, локаль үзгәрүчеләр саклана, транзакция куллану өчен яраклы кала (`25P02`-га кермичә), һәм `GET STACKED DIAGNOSTICS` тутырыла.
- Транзакция башкаруы: `COMMIT`/`ROLLBACK` рөхсәтен бары тик өске дәрәҗәдәге атомик булмаган `CALL procedure()` гына бирә; ачык транзакцияләр, гади функцияләр, триггерлар һәм `EXCEPTION` блоклары `2D000` кайтара. `COMMIT` ны уртага алган `FOR rec IN SELECT` курсору цикл башланганда материальлашыла.
- `LANGUAGE sql` эчке анализ: `InlineEligibility` тотрыксызлыкны, кабатлап бәяләүне, `STRICT` туры килүне, `SECURITY DEFINER` ны, функция дәрәҗәсендәге `SET` ны һәм рекурсив чакыру циклларын тикшерә.

## Семантика

- `DECLARE ... CONSTANT` ның башлангыч кыйммәте булması кирәк; константага билгеләү компиляция вакытында рәdd ителә; `NOT NULL` үзгәрүчегә `NULL` язу `22004` кидерә.
- `GET CURRENT DIAGNOSTICS` бары тик `ROW_COUNT` ны гына кабул итә; `GET STACKED DIAGNOSTICS` exception кырларын кабул итә һәм актив обработчик булмаганда `0Z002` кидерә.
- `AND` / `OR` SQL өч кыйммәтле логикасы буенча кыска юл белән эшли, шуңа күрә `false AND expr` `expr` ны бәяләми.
- Блокка кергәндә аның бәян иткән слотлары яңадан башлана; цикл эчендәге `DECLARE` блока һәр итерациядә буш үзгәрүчеләр белән башлый.
- `END` бәлгәсе аның блокының яки циклының бәлгәсе белән тулы килергә тиеш; эчке блоклар нөкте-биенү белән тәмамланмалы.
- `OUT` параметрлары булган `RETURNS SETOF record` функциясе катарларны `RETURN NEXT;` аша кайтара; `OUT` параметрлары булган скаляр функция чыгу катарын башкару ахырына җиткәндә кайтара.

## Дизайн

`PlSqlHost` — нуль өстәлмәле `!Send` trait; чакыручылар аны бер ядрода статик юнәлтерү аша тапшыралар. Интерпретатор останга бары тик SQL текстны һәм параметрларны бирә, аңлатмалардагы функция чакырулары һәм тип әверелдерүләре дә останга бара, шуңа бу катлам каталоглардан яки тип I/O дан бәйсез.

`LoweredRoutine` — компиляцияләнгән чыгышны `anydb_sql_vm` ка түбәнгә җибәрүннән соң мөхәррәр керү ноктасы: ул рутина исемен һәм уртак виртуаль машинаның керү блокын саклый, ә `run` PostgreSQL аңлатма семантикасы белән чакыручы ядрода башкарыла. Компиляция тасвирламасы үсешен дәвам итә ала, ә чакыручылар бары тик бу бер сигнатурага гына таяна.

`EXCEPTION` өчен savepoint тирәнлеге `PlSqlHost::savepoint_depth` аша бирелә; тирәнлек нулдән зур булганда, `TableStore` башта сакланган ачкычларны җирендә кайтарып алу мөмкин булмаска ирешмәү өчен оптимистик `kv_flush` ны кичектерә.

Функция кэше OID яки башлангыч текст сумасы буенча индекслана һәм LRU исемлеге керешке бәйле исемлек аша тотыла; эзләү, күтәрү һәм чыгару операцияләренең барысы да `O(1)`.
