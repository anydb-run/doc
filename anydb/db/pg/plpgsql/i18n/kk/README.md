# anydb_plpgsql

PostgreSQL 19 жүйесіндегі PL/pgSQL компиляторы, интерпретаторы және қателіктерге арналған ішкі транзакциялар қозғалтқышы.

Ол `CREATE FUNCTION`, `CREATE PROCEDURE` және анонимді `DO` блоктарын индекстелген IR-ге компиляциялап, тиісті `hio` реакторында орындайды; айнымалы ұяшықтары компиляция кезінде нөмірленеді және орындалу кезінде `Vec<OwnedDatum>` индексі арқылы тікелей оқылады, атау іздеу жүргізілмейді.

## Қолдану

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

// Нақты орындаушы prepare/execute сұрауларын TiKV транзакциялары мен каталогына жөнелтеді.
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

- Параметрлер мен қайтарым мәндері: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скалярлар, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Басқару ағыны: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамикалық `EXECUTE ... USING`.
- Қателіктер: `EXCEPTION` блокіне кіргенде жасырын сақтау нүктесі үстіне қойылады; қателік ұсталғаннан кейін тек осы блок жазған деректер мен жаңа пессимистік құлпылар ғана кері алынады, жергілікті айнымалылар сақталады, транзакция қайтадан пайдалануға дайын болады (`25P02` күйіне өтпейді), сондай-ақ `GET STACKED DIAGNOSTICS` деректері толтырылады.
- Транзакцияларды басқару: тек ең жоғарғы деңгейдегі атомдық емес `CALL procedure()` операциясына ғана `COMMIT`/`ROLLBACK` рұқсат етіледі; ашық транзакцияларда, қарапайым функцияларда, триггерлерде және `EXCEPTION` блоктарында `2D000` қайтарылады. `COMMIT` арқылы бөлінген `FOR rec IN SELECT` курсоры цикл басталған кезде әлдеқашан нақты деректер жиынына айналдырылады.
- `LANGUAGE sql` ішке енгізілген талдауы: `InlineEligibility` өзгергіштікті, қайталап есептеуді, `STRICT` сәйкестігін, `SECURITY DEFINER`, функция деңгейіндегі `SET` және рекурсивті шақырулар циклін тексереді.

## Семантика

- `DECLARE ... CONSTANT` міндетті түрде бастапқы мәнге ие болуы керек; тұрақтыларға мән тағайындау компиляция кезінде қабылданбайды; `NOT NULL` айнымалысына `NULL` жазу кезінде `22004` қатесі шығарылады.
- `GET CURRENT DIAGNOSTICS` тек `ROW_COUNT` параметрін қабылдайды; `GET STACKED DIAGNOSTICS` қателік өрістерін қабылдайды, ал белсенді өңдеуші болмаған жағдайда `0Z002` қатесін шығарады.
- `AND` / `OR` SQL-дің үш мәнді логикасы бойынша қысқаша бағаланады, сондықтан `false AND expr` кезінде `expr` есептелмейді.
- Блокқа кіргенде сол блокта жарияланған ұяшықтар қайта бапталатын болады, ал цикл ішіндегі `DECLARE` блоктары әр итерацияда бос айнымалылар жиынынан басталады.
- `END` белгісі блоктың немесе циклдің белгісімен сәйкес келуі керек, ал ішкі блоктар міндетті түрде нүктелі үтірмен аяқталуы тиіс.
- `OUT` параметрлері бар `RETURNS SETOF record` функциясы жолдарды `RETURN NEXT;` арқылы қайтарады; `OUT` параметрлері бар скалярлық функция орындалу соңына жеткенде шығыс жолын қайтарады.

## Архитектура

`PlSqlHost` — ешқандай қосымша шығын тудырмайтын `!Send` trait, шақырушы оны бір ядро ішінде статикалық тарату арқылы жібереді. Интерпретатор хостқа тек SQL мәтіні мен параметрлерді береді, ал өрнектердегі функция шақырулары мен типтерді түрлендіру де хост арқылы жүзеге асырылады, сондықтан бұл жерде каталогқа және типтерді кіріс/шығыс операцияларына тәуелділік жоқ.

`LoweredRoutine` — компиляция нәтижесін `anydb_sql_vm` деңгейіне дейін ықшамдаған қатып қалған кіру нүктесі: ол рутинаның атауы мен ортақ виртуалды машинаға арналған кіру блогын сақтайды, ал `run` функциясы PostgreSQL өрнектерінің семантикасы бойынша шақыру ядросында орындалады. Компиляцияланған өкілді кейін әрі қарай дамытуға болады, ал шақырушы тек осы бір қолтаңбаға сүйенеді.

`EXCEPTION` сақтау нүктелерінің тереңдігі `PlSqlHost::savepoint_depth` арқылы ашылады; тереңдік нөлден жоғары болғанда `TableStore` оптимистік `kv_flush` операциясын кейінге қалдырып, дискіге жазылған кілттерді жергілікті түрде алып тастау мүмкін болмай қалатын жағдайды болдырмайды.

Функциялар кэші OID немесе бастапқы мәтін хэші бойынша индекстеледі, ал LRU тәртібі енгізілімді тізбек арқылы басқарылады; іздеу, позицияны жоғарылату және кэштен шығару операцияларының барлығы `O(1)` уақытта орындалады.
