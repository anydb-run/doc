# anydb_plpgsql

Кампілятар, інтэрпрэтатар і рухавік выключэнняў і падтранзакцый PL/pgSQL у PostgreSQL 19.

Ён кампілюе `CREATE FUNCTION`, `CREATE PROCEDURE` і ананімныя блокі `DO` ў індэкаваны IR і выконвае яго на належным рэактары `hio`; слоты зменных нумаруюцца на этапе кампіляцыі, а падчас выканання чытаюцца непасрэдна па індэксе `Vec<OwnedDatum>` без пошуку па імені.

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

  // Адзін кэш на ядро; пасля трапляння ў кэш кампіляваны IR выкарыстоўваецца повторно.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Рэальны выканаўца падлучае prepare/execute да транзакцый і каталога TiKV.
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

- Параметры і вяртанне: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скаляры, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Кіраванне патокам: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, дынамічны `EXECUTE ... USING`.
- Выключэнні: пры ўваходзе ў блок з `EXCEPTION` у стэк ставіцца імпліцытная кропка захавання; пасля перахопу скасоўваюцца толькі запісы і новыя песімістычныя замкі гэтага блока, лакальныя змяненныя захоўваюцца, транзакцыя зноў даступная (без пераходу ў `25P02`), і запаўняецца `GET STACKED DIAGNOSTICS`.
- Кіраванне транзакцыямі: толькі неатамныя `CALL procedure()` на найвышэйшым узроўні дазваляюць `COMMIT`/`ROLLBACK`; у яўных транзакцыях, звычайных функцыях, трыгерах і ўнутры блокаў `EXCEPTION` вяртаецца `2D000`. Курсор `FOR rec IN SELECT`, які перасякае `COMMIT`, ужо матэрыялізуецца пры ўваходзе ў цыкл.
- Інлайн-аналіз `LANGUAGE sql`: `InlineEligibility` правярае зменлівасць, паўторнае вылічэнне, адпаведнасць `STRICT`, `SECURITY DEFINER`, `SET` на ўзроўні функцыі і цыклы рэкурсіўных выклікаў.

## Семантыка

- `DECLARE ... CONSTANT` абавязкова павінен мець пачатковае значэнне; прысваенне канстанце адхіляецца на этапе кампіляцыі; запіс `NULL` у зменную `NOT NULL` выклікае `22004`.
- `GET CURRENT DIAGNOSTICS` прымае толькі `ROW_COUNT`; `GET STACKED DIAGNOSTICS` прымае палі выключэння і, калі актыўнага апрацоўшчыка няма, выклікае `0Z002`.
- `AND` / `OR` карыстаюцца кароткім замыканнем паводле трохзначнай лагікі SQL, таму `false AND expr` не вылічвае `expr`.
- Пры ўваходзе ў блок слоты, абвешчаныя ў ім, сцераюцца; блок `DECLARE` унутры цыкла пры кожнай ітэрацыі пачынаецца з пустых зменных.
- Метка `END` павінна супадаць з меткай блока або цыкла, а ўкладзеныя блокі абавязкова завершаныя семкамі.
- Функцыя `RETURNS SETOF record` з параметрамі `OUT` вяртае радкі праз `RETURN NEXT;`; скалярная функцыя з параметрамі `OUT` вяртае выхадныя радкі пасля дасягнення канца выканання.

## Дызайн

`PlSqlHost` — гэта трэйт `!Send` без накладных выдаткаў; выклікальнік перадае яго на адным ядры праз статычную дыспач. Інтэрпрэтатар перадае гаспадару толькі SQL-тэкст і параметры; выклікі функцый і пераўтварэнні тыпаў у выразамі таксама выконваюцца гаспадаром, таму тут не патрабуецца каталог і ўвод-вывад тыпаў.

`LoweredRoutine` — гэта замарожаны пункт уваходу, да якога кампіляваны вынік зводзіцца ў `anydb_sql_vm`: ён захоўвае назву працэдуры і блок уваходу агульнай віртуальнай машыны, а `run` выконвае яго на ядры выкліку ў адпаведнасці з семантыкай выразу PostgreSQL. Кампіляванае прадстаўленне можа далей эвалюцыянаваць, а выклікальнік залежыць толькі ад гэтага адзінага подпісу.

Глыбіня кропак захавання `EXCEPTION` адкрываецца праз `PlSqlHost::savepoint_depth`; калі глыбіня большая за нуль, `TableStore` адкладае аптымістычны `kv_flush`, каб ужо запісаныя на дыск ключы не нельга было лакальна выдаліць.

Кэш функцый індэксуецца па OID або хэшы зыходнага тэксту; для падтрымкі LRU выкарыстоўваецца інвазіўны звязаны спіс, таму пошук, павышэнне і выцясненне маюць складанасць `O(1)`.
