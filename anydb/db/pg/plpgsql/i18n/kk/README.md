# anydb_plpgsql

PostgreSQL 19-дың PL/pgSQL компиляторы, интерпретаторы және қателер субтранзакциялық қозғалтқышы.

Ол `CREATE FUNCTION`, `CREATE PROCEDURE` және анонимді `DO` блоктарын индекстелген аралық өрнекке (IR) компиляциялайды; бұл IR тиесілі `hio` реакторында орындалады. Айнымалылардың ұяшықтары компиляция кезінде нөмірленеді, ал орындалу кезінде олар `Vec<OwnedDatum>` арқылы индексі бойынша тікелей оқылады, атауын іздеу қажет емес.

## Қолдану тәсілі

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

  // Әр ядро үшін бір кэш; кэштен табылған жағдайда компиляцияланған IR бірден қайта пайдаланылады.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Нақты орындаушы prepare/execute операцияларын TiKV транзакциялары мен каталогына байланыстырады.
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

## Функционалдық ерекшеліктер

- Параметрлер мен қайтарым мәндері: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скалярлар, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Басқару ағыны: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамикалық `EXECUTE ... USING`.
- Қателерді өңдеу: `EXCEPTION` бар блокқа кіргенде жасырын сақтау нүктесі қалдырылады; қателік ұсталғаннан кейін тек сол блок ішінде орындалған жазу операциялары мен жаңа пессимистік құлпылар ғана кері алынады, жергілікті айнымалылар сақталып қалады, транзакция қолжетімді күйінде қалады (`25P02` күйіне өтпейді) және `GET STACKED DIAGNOSTICS` деректері толтырылады.
- Транзакцияларды басқару: тек жоғарғы деңгейдегі атомдық емес `CALL procedure()` операциясына ғана `COMMIT`/`ROLLBACK` рұқсат етіледі; ашық транзакциялар, кәдімгі функциялар, триггерлер және `EXCEPTION` блоктары `2D000` күйін қайтарады. `COMMIT` операциясынан өтетін `FOR rec IN SELECT` курсоры цикл басталған кезде материалдандырылады.
- `LANGUAGE sql` ішке енгізілген талдауы: `InlineEligibility` өзгергіштікті, қайталап есептеуді, `STRICT` сәйкестігін, `SECURITY DEFINER` белгісін, функция деңгейіндегі `SET` параметрлерін және рекурсивті шақырулардың циклдік байланыстарын тексереді.

## Семантика

- `DECLARE ... CONSTANT` міндетті түрде бастапқы мәнге ие болуы керек; тұрақтыларға мән тағайындау компиляция кезінде қабылданбайды; `NOT NULL` айнымалысына `NULL` жазу `22004` қатесін тудырады.
- `GET CURRENT DIAGNOSTICS` тек `ROW_COUNT` параметрін қабылдайды; `GET STACKED DIAGNOSTICS` қателік өрістерін қабылдайды және белсенді өңдеуші болмаған жағдайда `0Z002` қатесін тудырады.
- `AND` / `OR` операторлары SQL-дің үш мәнді логикасына сәйкес қысқартып есептеледі, сондықтан `false AND expr` жағдайында `expr` есептелмейді.
- Блокқа кірген кезде оның жарияланған айнымалыларының ұяшықтары қайта бапталды; цикл ішіндегі `DECLARE` блоктарының айнымалылары әр итерация басталған кезде бос болады.
- `END` белгісі өзі жататын блоктың немесе циклдің белгісімен сәйкес келуі керек; ішке енгізілген блоктар міндетті түрде нүктелі үтірмен аяқталады.
- `OUT` параметрлері бар `RETURNS SETOF record` функциясы `RETURN NEXT;` арқылы жолдарды қайтарады; `OUT` параметрлері бар скалярлық функциялар орындалу соңына жеткен кезде шығыс жолын қайтарады.

## Жобалау

`PlSqlHost` — шығынсыз `!Send` trait; шақырушы оны бір ядро ішінде статикалық диспетчерлеу арқылы жібереді. Интерпретатор хостқа тек SQL мәтіні мен параметрлерді жібереді, ал өрнектердегі функция шақырулары мен типтерді түрлендіру де хост арқылы орындалады, сондықтан бұл қабат каталогқа немесе типтерді кіріс/шығыс операцияларына тәуелді емес.

`LoweredRoutine` — компиляция нәтижесі `anydb_sql_vm` деңгейіне дейін төмендетілгеннен кейінгі тоңдырылған кіру нүктесі: ол рутиннің атауын және ортақ виртуалды машинаның кіру блогын сақтайды, ал `run` функциясы шақыру ядросында PostgreSQL өрнектерінің семантикасымен орындалады. Компиляцияланған өрнектер одан әрі дамытыла беруге болады, ал шақырушы тек осы бір ғана қолтаңбаға сүйенеді.

`EXCEPTION` сақтау нүктелерінің тереңдігі `PlSqlHost::savepoint_depth` арқылы ашылады; тереңдік нөлден үлкен болған кезде `TableStore` оптимистік `kv_flush` операциясын кешіктіреді, бұл алдыңғыда дискіге жазылған кілттердің жергілікті деңгейде алынып тасталып қалуына жол бермейді.

Функциялар кэші OID немесе бастапқы мәтін хэші бойынша индекстеледі және LRU тізімі енгізілген тізбек арқылы басқарылады; іздеу, жоғарылату және тізімнен шығару операцияларының барлығы `O(1)` уақытта орындалады.
