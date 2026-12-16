# anydb_plpgsql

PostgreSQL 19дун PL/pgSQL компайлери, интерпретатору жана exception sub-transaction механизми.

Ал `CREATE FUNCTION`, `CREATE PROCEDURE` жана анонимдүү `DO` блоктарын индекстелген IRга компайлдайт, ал ээ болгон `hio` реакторунда иштейт; өзгөрмөлөрдүн слоттору компайлдөө учурунда номерленет, runtime учурунда `Vec<OwnedDatum>` аркылуу индексти түз окулуп, ат издөөсү жок болот.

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

  // Ар бир ядро үчүн бир cache; tabish болгондо, компайлданган IR түз кайра колдонулат.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Чыныгы executor prepare/execute операцияларын TiKV транзакцияларына жана каталогго туташтырат.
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

- Параметрлер жана кайтаруулар: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скалярлар, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Башкаруу агымы: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамдык `EXECUTE ... USING`.
- Exception'дер: `EXCEPTION` менен блокка киргенде implicit savepoint түшүрүлөт; catch'тан кийин ошол блокта жасалган жазуулар жана жаңы pessimistic lock'тер гана rollback кылынат, локалдык өзгөрмөлөр сакталат, транзакция колдонууга жарактуу калат (`25P02` кирбейт), жана `GET STACKED DIAGNOSTICS` толтурулат.
- Транзакция башкаруу: башкы деңгээлдеги атомдук эмес `CALL procedure()` гана `COMMIT`/`ROLLBACK` уруксаат; анык көрсүтүлгөн транзакциялар, жөнөкөй функциялар, триггерлер жана `EXCEPTION` блоктору `2D000` кайтарат. `COMMIT` аркылуу өткөн `FOR rec IN SELECT` курсору цикл башталганда материалдаштырылат.
- `LANGUAGE sql` инлайн анализи: `InlineEligibility` көпкүлдүрүүлүктү, кайталануучу эсептөөнү, `STRICT` ынтымагын, `SECURITY DEFINER`'ди, функция деңгээлиндеги `SET`ти жана рекурсивдик чакыруу цикллерин текшерет.

## Семантика

- `DECLARE ... CONSTANT` баштапкы мааниси болушу керек; туруктуу мааниге ыкма кылуу компиляция учурунда четке какылат; `NOT NULL` өзгөрмөгө `NULL` жазуу `22004` катасын келтирип чыгарат.
- `GET CURRENT DIAGNOSTICS` гана `ROW_COUNT` кабыл алат; `GET STACKED DIAGNOSTICS` эксепшн талааларын кабыл алат жана белсендүү өңдөөчү жок болгондо `0Z002` катасын келтирип чыгарат.
- `AND` / `OR` SQL үч мааналуу логика боюнча кыскача эсептелет, ошондуктан `false AND expr` `expr`ти эсептешпейт.
- Блокко кирүү аны жарыялаган слотторду кайра баштайт; цикл ичиндеги `DECLARE` блогу ар бир кайталоодо бош өзгөрмөлөр менен башталат.
- `END` этикеткасы өз блокинин же циклинин этикеткасына дал келиши керек; ички блоктор нок менен аякташы керек.
- `OUT` параметрлери бар `RETURNS SETOF record` функциясы жолдорду `RETURN NEXT;` аркылуу кайтарат; `OUT` параметрлери бар скаляр функциясы аткаруу аягына жеткенде чыгуу жолун кайтарат.

## Дизайн

`PlSqlHost` — чыгымсыз `!Send` trait; чакыруучулар аны бир чекитте статикалык диспетчерлөө аркылуу өткөрүшөт. Интерпретатор өңдөөчүгө жөн гана SQL текстин жана параметрлерди берет, туюнтмалардагы функция чакыруулары жана тип конверсиялары да өңдөөчү аркылуу өтөт, демек бул кат каталогдорго же тип киргизүү/чыгарууга көз каранды эмес.

`LoweredRoutine` — компилделген чыгууну `anydb_sql_vm` ичине төмөндөргөндөн кийинки тоңдурмалуу кирүү чекити: ал рутинанын атын жана жалпы виртуалдык машинанын кирүү блогун сактайт, ал эми `run` чакыруучу чекитте PostgreSQL туюнтма семантикасы боюнча аткарылат. Компиляция өкүмү узакка өнүгүп бере алат, бирок чакыруучулар гана ушул бир имзасына көз каранды.

`EXCEPTION` үчүн сейвпоинт тереңдиги `PlSqlHost::savepoint_depth` аркылуу ачылат; тереңдик нөлдөн чоң болгондо, `TableStore` оптимисттик `kv_flush`ту кечирет, мурун сакталган ачкычтар жергиликтүү деңгээлде алынуу мүмкүн болбошуна жол бербөө үчүн.

Функция кэши OID же булман тексттин хэши боюнча индекстелет жана интрузивдүү байланышкан тизмек аркылуу LRU тизмесин сактайт; издөө, жогорулоо жана чыгаруулар бардыгы `O(1)`.
