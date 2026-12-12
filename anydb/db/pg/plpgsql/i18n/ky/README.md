# anydb_plpgsql

PostgreSQL 19 системасынын PL/pgSQL компиляторы, интерпретатору жана өзгөчө кырдаалдар боюнча ички транзакциялар кыймылдаткычы.

Ал `CREATE FUNCTION`, `CREATE PROCEDURE` жана анонимдүү `DO` блокторун индекстелген IR форматына компиляциялап, алардын тиешелүү `hio` реакторунда аткарат; өзгөрмө уячалары компиляциялоо учурунда номерленет жана аткаруу учурунда ат издөөсүз түздөн-түз `Vec<OwnedDatum>` индекси аркылуу окулат.

## Колдонуу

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

  // Ар бир өзөк үчүн бир кэш; кэштен табылса, компиляцияланган IR түздөн-түз кайра колдонулат.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Чыныгы аткаруучу prepare/execute операцияларын TiKV транзакцияларына жана каталогуна байланыштырат.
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

## Мүмкүнчүлүктөр

- Параметрлер жана кайтаруу маанилери: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скалярлар, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Башкаруу агымы: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамикалык `EXECUTE ... USING`.
- Өзгөчө кырдаалдар: `EXCEPTION` блогуна киргенде жашыруун сактоо чекити кошулат; кырдаал кармалгандан кийин бул блок жазган маалыматтар жана жаңы пессимисттик кулпулар гана кайтарылат, локалдык өзгөрмөлөр сакталат, транзакция кайрадан колдонууга даяр болуп калат (`25P02` кырдаалына өтпөйт) жана `GET STACKED DIAGNOSTICS` толтурулат.
- Транзакцияларды башкаруу: жогорку деңгээлдеги атомдук эмес `CALL procedure()` гана `COMMIT`/`ROLLBACK` операцияларын колдойт; ачык транзакцияларда, кадимки функцияларда, триггерлерде жана `EXCEPTION` блокторунун ичинде `2D000` кайтарылат. `COMMIT` аркылуу созулган `FOR rec IN SELECT` курсору цикл башталганда эле материалдаштырылат.
- `LANGUAGE sql` ичиндеги inline талдоо: `InlineEligibility` өзгөрмөлүүлүктү, кайра эсептөөнү, `STRICT` дал келүүсүн, `SECURITY DEFINER` белгисин, функция деңгээлиндеги `SET` жана рекурсивдүү чакыруулардын айлампасын текшерет.

## Семантика

- `DECLARE ... CONSTANT` сөзсүз баштапкы мааниге ээ болушу керек; константаларга маани тагуу компиляциялоо учурунда четтетилет; `NOT NULL` өзгөрмөсүнө `NULL` жазуу `22004` катасын берет.
- `GET CURRENT DIAGNOSTICS` гана `ROW_COUNT` параметрин кабыл алат; `GET STACKED DIAGNOSTICS` өзгөчө кырдаалдардын талааларын кабыл алат, бирок активдүү обработчик жок болсо `0Z002` катасын берет.
- `AND` / `OR` SQLдин үч маанилүү логикасы боюнча кыскарып иштейт, ошондуктан `false AND expr` болгондо `expr` эсептелбейт.
- Блокко киргенде ошол блок жарыялаган уячалар кайрадан нөлгө келтирилет; цикл ичиндеги `DECLARE` блогу ар бир итерацияда бош өзгөрмөлөр менен башталат.
- `END` белгиси блок же цикл белгиси менен сөзсүз дал келиши керек, ал эми ич ичине жайгашкан блоктор чекит менен аякташы зарыл.
- `OUT` параметрлери бар `RETURNS SETOF record` функциясы `RETURN NEXT;` аркылуу саптарды кайтарат; `OUT` параметрлери бар скалярдык функция аткаруу аяктаганда чыгыш сабын кайтарат.

## Дизайн

`PlSqlHost` — кошумча чыгымсыз `!Send` traitи; чакыруучу тарап аны бир өзөктүн ичинде статикалык дистрибуция аркылуу өткөрөт. Интерпретатор хостко SQL текстин жана параметрлерин гана берет; туюнтмалардагы функция чакыруулары жана типтерди өзгөртүү да хост аркылуу аткарылат, ошондуктан бул жерде каталогго жана типтердин I/Oсуна көз карандылык жок.

`LoweredRoutine` — компиляциялоо натыйжасын `anydb_sql_vm` форматына төмөндөтүлгөн муздатылган кирүү чекити: ал рутинанын атын жана жалпы виртуалдык машинага таандык кирүү блогун сактайт, ал эми `run` PostgreSQL туюнтмаларынын семантикасы боюнча чакыруу өзөгүндө аткарылат. Компиляцияланган көрсөтмө мындан ары да өнүгүшү мүмкүн, бирок чакыруучу тарап дал ушул бир имзого гана таянат.

`EXCEPTION` сактоо чекитинин тереңдиги `PlSqlHost::savepoint_depth` аркылуу ачык берилет; тереңдик нөлдөн чоң болгондо `TableStore` оптимисттик `kv_flush` операциясын кечиктирип, дискке жазылган ачкычтарды жергиликтүү түрдө чыгарып салууга мүмкүн болбой калышын алдын алат.

Функциялардын кэши OID же булак тексттин хэши боюнча индекстелет жана LRU стратегиясын сактоо үчүн инвазивдүү байланышкан тизме колдонулат; издөө, позицияны жогорулатуу жана кэштен чыгаруу операцияларынын баары `O(1)` убакытта аткарылат.
