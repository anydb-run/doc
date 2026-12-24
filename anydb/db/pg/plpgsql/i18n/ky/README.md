# anydb_plpgsql

PostgreSQL 19 үчүн PL/pgSQL компиляторы, интерпретатору жана өзгөчө кырдаалдар боюнча субтранзакциялык кыймылдаткычы.

Ал `CREATE FUNCTION`, `CREATE PROCEDURE` жана анонимдүү `DO` блокторун индекстелген орто көрсөтүлүшкө (IR) компиляциялайт; бул IR өзүнө тиешелүү `hio` реакторунда иштейт; өзгөрмөлөрдүн уячалары компиляциялоо учурунда номерленет, ал эми иштөө учурунда аталышты издөөнүн кереги жок, алар `Vec<OwnedDatum>` аркылуу индекси боюнча түздөн-түз окулат.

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

  // Ар бир өзөккө бир кэш; кэштен табылса, компиляцияланган IR түздөн-түз кайра колдонулат.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Чыныгы аткаруучу prepare/execute операцияларын TiKV транзакцияларына жана каталогго туташтырат.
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

## Функционалдуу мүнөздөмөлөр

- Параметрлер жана кайтаруу маанилери: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скалярлар, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Башкаруу агымы: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамдык `EXECUTE ... USING`.
- Өзгөчө кырдаалдарды башкаруу: `EXCEPTION` бар блокко киргенде жашыруун сактоо чекити коюлат; кырдаал кармалгандан кийин ошол блок ичинде аткарылган жазуулар жана жаңы пессимисттик кулпулар гана кайтарылат, жергиликтүү өзгөрмөлөр сакталып калат, транзакция колдонууга жарактуу бойдон калат (ал `25P02` абалына өтпөйт) жана `GET STACKED DIAGNOSTICS` толтурулат.
- Транзакцияларды башкаруу: `COMMIT`/`ROLLBACK` операцияларын жогорку деңгээлдеги атомдук эмес `CALL procedure()` гана колдойт; ачык транзакциялар, кадимки функциялар, триггерлер жана `EXCEPTION` блокторунун баары `2D000` абалын кайтарат. `COMMIT` аркылуу бөлүнгөн `FOR rec IN SELECT` курсору цикл башталганда материалдаштырылат.
- `LANGUAGE sql` ичиндеги ичинки талдоо: `InlineEligibility` өзгөрмөлүүлүктү, кайра эсептөөнү, `STRICT` дал келүүсүн, `SECURITY DEFINER` белгисин, функция деңгээлиндеги `SET` жана рекурсивдүү чакыруулардын айлампаздыгын текшерет.

## Семантика

- `DECLARE ... CONSTANT` сөзсүз баштапкы мааниге ээ болушу керек; константага маани тагуу компиляциялоо учурунда четтетилет; `NOT NULL` өзгөрмөсүнө `NULL` жазуу `22004` катасын жаратат.
- `GET CURRENT DIAGNOSTICS` болгону `ROW_COUNT` маанисин кабыл алат; `GET STACKED DIAGNOSTICS` өзгөчө кырдаалдардын талааларын кабыл алат жана активдүү процесор жок болсо `0Z002` катасын чыгарат.
- `AND` / `OR` SQLдин үч маанилүү логикасына ылайык кыскартылган эсептөөнү колдонот, ошондуктан `false AND expr` учурунда `expr` эсептелбейт.
- Блокко киргенде аныктаган өзгөрмөлөрдүн уячалары кайра нөлгө коюлат; цикл ичиндеги `DECLARE` блокторунун өзгөрмөлөрү ар бир итерациянын башында бош болот.
- `END` белгиси өзү жайгашкан блок же циклдин белгиси менен дал келиши керек; ич ичине жайгашкан блоктор чекит менен аякташы зарыл.
- `OUT` параметрлери бар `RETURNS SETOF record` функциясы `RETURN NEXT;` аркылуу саптарды кайтарат; `OUT` параметрлери бар скалярдык функция аткаруу аяктаганда чыгыш сабын кайтарат.

## Дизайн

`PlSqlHost` — кошумча чыгымсыз `!Send` trait; чакыруучу аны бир өзөктүн ичинде статикалык диспетчерлөө аркылуу өткөрөт. Интерпретатор хостко болгону SQL текстин жана параметрлерин өткөрөт; туюнтмалардагы функция чакыруулары жана типтерди өзгөртүү да хост аркылуу аткарылат, ошондуктан бул катмар каталогго же типтердин I/Oсуна көз каранды эмес.

`LoweredRoutine` — компиляциялоо натыйжасы `anydb_sql_vm` деңгээлине чейин төмөндөтүлгөндөн кийинки тоңдурулган кирүү чекити: ал рутинанын аталышын жана бөлүшүлгөн виртуалдык машина кирүү блогун сактайт, ал эми `run` чакыруу жүргүзүлгөн өзөктө PostgreSQL туюнтмаларынын семантикасы менен аткарылат. Компиляцияланган көрсөтүлүш мындан ары да өнүгүшү мүмкүн, ал эми чакыруучу ушул бир гана колдонуу белгисине таянат.

`EXCEPTION` сактоо чекиттеринин тереңдиги `PlSqlHost::savepoint_depth` аркылуу ачык берилет; тереңдик нөлдөн чоң болсо, `TableStore` оптимисттик `kv_flush` операциясын шилтеп коёт, муну менен мурда туруктуу сакталган ачкычтардын жергиликтүү түрдө алынып салынып калышына жол бербейт.

Функциялардын кэши OID же була тексттин хэши боюнча индекстелет жана intrusive байланышкан тизме аркылуу LRU тизмеси кармалат; издөө, жогорулатуу жана тизмеден чыгаруу операцияларынын баары `O(1)` убакытта аткарылат.
