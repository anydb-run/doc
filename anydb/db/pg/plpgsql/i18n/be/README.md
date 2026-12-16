# anydb_plpgsql

Компілятар, інтэрпрэтатар і рухавік падабтранакцый для апрацоўкі выключэнняў PL/pgSQL для PostgreSQL 19.

Яно кампілюе `CREATE FUNCTION`, `CREATE PROCEDURE` і ананімныя блкі `DO` ў індэксаваную IR, якая выконваецца на ўласным рэактары `hio`; слоты зменных нумруюцца на этапе кампіляцыі і чытаюцца непасрэчна па індексе праз `Vec<OwnedDatum>` у час выканання, без пошуку па назве.

## Выкарыстанне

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

  // Па адным кэшы на ядро; пры трапенні кампіляваная IR выкарыстоўваецца непасрэдна.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Сапраўдны выканаўца звязвае prepare/execute з транзакцыямі TiKV і каталогам.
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

## Магчымасці

- Параметры і вяртальныя значэнні: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скалярныя значэнні, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Кіраванне патокам: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, дынамічнае `EXECUTE ... USING`.
- Выключэнні: паступленне ў блок з `EXCEPTION` ставіць імпліцытны пункт захавання; пасля перахопу адкатваюцца толькі запісы і новыя песімістычныя блакіроўкі, зробленыя ў гэтым блоку, лакальныя пераменныя захоўваюцца, транзакцыя застаецца працоўнай (без пераходу ў `25P02`), і `GET STACKED DIAGNOSTICS` запаўняецца.
- Кантроль транзакцый: толькі верхнеўзроўневыя неатамарныя `CALL procedure()` дазваляюць выконваць `COMMIT`/`ROLLBACK`; яўныя транзакцыі, звычайныя функцыі, спраткі і блікі `EXCEPTION` вяртаюць `2D000`. Курсар `FOR rec IN SELECT`, які пераходзіць праз `COMMIT`, матэрыялізуецца пры пачатку цыкла.
- Убудаваны аналіз `LANGUAGE sql`: `InlineEligibility` прадухоўвае волатільнасць, паўтаральную ацэнку, адпаведнасць `STRICT`, `SECURITY DEFINER`, функцыйны ўзровень `SET` і цыклы рэкурсіўных выклікаў.

## Семантика

- `DECLARE ... CONSTANT` павінен мець пачатковае значэнне; прысвобанне значэння канстанце адхіляецца на этапе кампіляцыі; запіс `NULL` у зменную `NOT NULL` узнікае памылку `22004`.
- `GET CURRENT DIAGNOSTICS` прымае толькі `ROW_COUNT`; `GET STACKED DIAGNOSTICS` прымае палі выключэнняў і ўзнікае памылку `0Z002`, калі актыўны апрацоўшчык адсутнічае.
- `AND` / `OR` каротка замкавацца згодна з трохзначнай лагікай SQL, таму `false AND expr` не ацэньвае `expr`.
- Пераход у блок скідае слоты, якія ён абвясціў; блок `DECLARE` унутры цыкла пачынаеца з пустымі зменнымі пры кожным ітэрацыі.
- Метка `END` павінна супадаць з меткай яе блока або цыкла; угняздзеныя блокі павінны завершацца сродкім.
- Функцыя `RETURNS SETOF record` з параметрамі `OUT` вяртае радкі праз `RETURN NEXT;`; скалярная функцыя з параметрамі `OUT` вяртае выніковы радок пры дасягненні канца выканання.

## Дызайн

`PlSqlHost` — гэта трэйт `!Send` без пераў выкарыстоўвання; выклікальнікі перадаюць яго праз статычную дыспатчызацыю ў межах аднаго ядра. Інтэрпрэтатар перадае хосту толькі тэкст SQL і параметры, а выклікі функцый і канверсіі тэпаў у выразамі таксама ідуць праз хост, таму гэты слай не залежыць ад каталогаў ці ўніс тэпаў.

`LoweredRoutine` — гэта замазаны пункт уваходу пасля паніжэння зкампілаванага выніку ў `anydb_sql_vm`: ён захоўвае назву рутыны і ўваходны блок агульнай віртуальнай машыны, а `run` выконваецца на выклікальным ядры з семантикай выразуў PostgreSQL. Прадстаўленне кампіляцыі можа працягваць эвалюцыяваць, пры тым што выклікальнікі залежаць толькі ад гэтае адное сигнатуры.

Глыбіня savepoint для `EXCEPTION` выдзяляецца праз `PlSqlHost::savepoint_depth`; калі глыбіня больш за нуль, `TableStore` адкладвае аптымістычны `kv_flush`, каб пазбегнуць нязмознасці лакальна выдаліць ужо захаваныя ключы.

Кэш функцый індэксуецца па OID або хэшу тэксту крыніцы і падтрымлівае спіс LRU праз інтраўзіўны звязаны спіс; пошукі, паляпшэнні і выдаленні ўсе `O(1)`.
