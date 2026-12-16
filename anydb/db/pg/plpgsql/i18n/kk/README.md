# anydb_plpgsql

PostgreSQL 19-дың PL/pgSQL компиляторы, интерпретаторы және exception суб-транзакциялық қозғалтқышы.

Ол `CREATE FUNCTION`, `CREATE PROCEDURE` және атызсыз `DO` блоктарын индексі бар IR-ға компиляциялайды; ол иеленуші `hio` реакторында іске қосылады; айнымалы орындары компиляция кезінде нөмірленеді және runtime кезінде `Vec<OwnedDatum>` арқылы индекспен тікелей оқилады, атымен іздеу жүргізілмейді.

## Қолданылуы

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

  // Әр ядроға бір кэш; сәттілік болғанда, компиляцияланған IR тікелей қайта пайдаланылады.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Нақты орындаушы prepare/execute-ті TiKV транзакцияларына және каталогқа жалғайды.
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

## Мүмкіндіктер

- Параметрлер мен қайтарылатын мәндер: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скалярлар, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Басқару ағыны: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамикалық `EXECUTE ... USING`.
- Қателер: `EXCEPTION` арқылы блокқа кіргенде жасырын сақтау нүктесі қосылады; ұстау кезеңінде тек сол блокта жасалған жазулар мен жаңа пессимистік тиектер қайтарылады, жергілікті айнымалылар сақталады, транзакция қолданыста қалады (`25P02` қатесіне өтпей), ал `GET STACKED DIAGNOSTICS` толтырылады.
- Транзакция басқару: тек жоғарғы деңгейдегі атомды емес `CALL procedure()` `COMMIT`/`ROLLBACK`-ты рұқсат етеді; нақты көрсетілген транзакциялар, қарапайым функциялар, триггерлер және `EXCEPTION` блоктары `2D000` қайтарады. `COMMIT` арқылы өтетін `FOR rec IN SELECT` бағыттаушысы цикл басталған кезде материалданады.
- `LANGUAGE sql` ішкі талдау: `InlineEligibility` ұшқарылықты, қайталанатын бағалауды, `STRICT` сәйкестігін, `SECURITY DEFINER`-ді, функция деңгейіндегі `SET`-ті және рекурсивті шақыру циклдерін тексереді.

## Семантика

- `DECLARE ... CONSTANT` бастапқы мәні болуы тиіс; тұрақтыға тағайындау жинау кезеңінде қабылданбайды; `NOT NULL` айнымалысына `NULL` жазу `22004` қатесін тудырады.
- `GET CURRENT DIAGNOSTICS` тек `ROW_COUNT` қабылдайды; `GET STACKED DIAGNOSTICS` қате өрістерін қабылдайды және белсенді өңдеуші болмағанда `0Z002` қатесін тудырады.
- `AND` / `OR` SQL үшмәнді логикасы бойынша қысқартылған орындалуды іске асырады, сондықтан `false AND expr` өрнегінде `expr` есептелмейді.
- Блокке кіру оның жариялаған орындарын бастапқы жағдайға қайтарады; цикл ішіндегі `DECLARE` блоғы әр итерацияда бос айнымалылармен басталады.
- `END` белгісі оның блокінің немесе циклінің белгісімен сәйкес келуі тиіс; ішкі блоктар нүкте-үштікпен аяқталуы керек.
- `OUT` параметрлері бар `RETURNS SETOF record` функциясы жолдарды `RETURN NEXT;` арқылы қайтарады; `OUT` параметрлері бар скаляр функция орындалу соңына жеткенде шығыс жолын қайтарады.

## Жобалау

`PlSqlHost` — нөл артық шығынды `!Send` трейт; шақырушылар оны бір ядро ішінде статикалық диспетчерлену арқылы береді. Интерпретатор қожайынға тек SQL мәтіні мен параметрлерді ұсынады, ал өрнектердегі функция шақырулары мен тип тәсілдемелері де қожайын арқылы өтеді, сондықтан бұл қабат каталогтарға немесе тип КД/ШД-ға тәуелді емес.

`LoweredRoutine` — жиналған нәтижені `anydb_sql_vm`-ге түсіргеннен кейінгі тұрақталған кіру нүктесі: ол рутина атын және ортақ виртуалды машинаның кіру блогын сақтайды, ал `run` PostgreSQL өрнек семантикасымен шақыратын ядрода орындалады. Жинау өкілдігі одан әрі дамып өзгеріп отыра алады, ал шақырушылар тек осы бір қолтамаға тәуелді.

`EXCEPTION` үшін сақтау нүктесі тереңдігі `PlSqlHost::savepoint_depth` арқылы ашылады; тереңдік нөлден үлкен болғанда, `TableStore` оңтайлы `kv_flush`-ті кешіктіреді, бұл жерде алдын ала жазылған кілттерді орнынан алу мүмкіндігін жоймау үшін.

Функция кеші OID немесе бастапқы мәтін хэші бойынша индекстеледі және LRU тізімін объектіге біріктірілген тізбекті тізім арқылы ұстайды; іздеу, жоғарылату және айыру әрекеттерінің бәрі `O(1)`.
