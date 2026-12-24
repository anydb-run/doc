# anydb_plpgsql

Кампіляр, інтэрпрэтатар і рухавік выключных субтранзакцый PL/pgSQL для PostgreSQL 19.

Яна кампілюе `CREATE FUNCTION`, `CREATE PROCEDURE` і анонімныя `DO`-блакі ў індэксаванае прамежкавае прадстаўніцтва (IR), якое выконваецца на ўласным `hio`-рэактары; зменныя слоты нумруюцца ў час кампіляцыі, а ў час выканання чытаюцца непасрэдна па індэксе праз `Vec<OwnedDatum>`, без пошуку па назве.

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

  // Каша на кожнае ядро; пры падабенні зноў выкарыстоўваецца ўжо скомпіляваны IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Фактычны выканаўец прымацуе prepare/execute да транзакцый і каталогаў TiKV.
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

- Параметры і значэнні вяртання: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скалярныя, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Кіраванне патокам: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, дынамічнае `EXECUTE ... USING`.
- Апрацоўка выключных выпадкаў: пры ўваходзе ў блок з `EXCEPTION` ствараецца імпліцытны пункт захаву; пасля захопу адыходжаецца толькі аперацыі запісу і новыя песімістычныя блакіроўкі, выкананыя ў межах гэтага блока; лакальныя зменныя захоўваюцца, транзакцыя застаецца даступнай (не пераходзіць у стан `25P02`), і запалняецца `GET STACKED DIAGNOSTICS`.
- Кіраванне транзакцыяй: толькі верхнія неатамныя `CALL procedure()` дазваляюць `COMMIT`/`ROLLBACK`; яўныя транзакцыі, звычайныя функцыі, трыгеры і `EXCEPTION`-блакі ўсе вяртаюць `2D000`. Курсары `FOR rec IN SELECT`, якія пераходзяць `COMMIT`, матэрыялізуюцца на пачатку цыклу.
- Аналіз убудавання `LANGUAGE sql`: `InlineEligibility` правервае зменлівасць, паўторнае вылічэнне, адпаведнасць `STRICT`, `SECURITY DEFINER`, узровень `SET` функцыі і рэкурсіўныя цыклы выклікаў.

## Семантика

- `DECLARE ... CONSTANT` патрабуе пачатковага значэння; прысваенне да канстанты адхіляецца ў час кампіляцыі; запіс `NULL` у зменную `NOT NULL` выклікае `22004`.
- `GET CURRENT DIAGNOSTICS` прымае толькі `ROW_COUNT`; `GET STACKED DIAGNOSTICS` прымае поля выключных выпадкаў і кідзе `0Z002`, калі не існуе актыўнага апрацоўніка.
- `AND` / `OR` выконваюць кароткае вылічэнне паводле трохзначнай лагікі SQL, таму `false AND expr` не вылічае `expr`.
- Пры ўваходзе ў блок рэтушуюцца яго заяўленыя зменныя слоты; унутры цырку `DECLARE`-блакі на пачатку кожнай ітэрацыі маюць пустыя зменныя.
- Метка `END` павінна супадаць з меткай блока або цырку, у якім яна знаходзіцца; укладзеныя блкі павінны заканчвацца паўкоскай.
- Функцыя `RETURNS SETOF record` з параметрамі `OUT` вяртае радкі праз `RETURN NEXT;`; скалярныя функцыі з параметрамі `OUT` вяртаюць выхадны радок, калі выкананне дасягае канца.

## Дызайн

`PlSqlHost` — гэта трыт `!Send` без разыходаў; выклікаючы бок перадае яго ў межах аднаго ядра праз статычнае дэспэчаўанне. Інтэрпрэтатар перадае гаспаду толькі SQL-тэкст і параметры; выклікі функцый і ператварэнні тыпаў у выразам таксама ажыццяўляюцца праз гаспада, таму гэты слой не залежыць ад каталога ці тыпавага ўваходу-выхаду.

`LoweredRoutine` — гэта замарожаная кропка ўводу пасля зніжэння кампіляцыйнага выніку да `anydb_sql_vm`: яна захоўвае назву рутыны і ўваходны блок агульнай віртуальнай машыны; `run` выконваецца на ядры выклікаючага боку з семантыкай выразуў PostgreSQL. Кампіляцыйная прадстаўна можа працягваць эвалюцыянаваць, а выклікаючы бок залежыць толькі ад гэтага адзінага падпісу.

Глыбіня пунктаў захаву `EXCEPTION` даступная праз `PlSqlHost::savepoint_depth`; калі глыбіня большая за нуль, `TableStore` адрочвае аптымістычны `kv_flush`, каб пазбегнуць сітуацыі, калі ўжо персіялізаваныя ключы немагчыма выштурхнуць лакальна.

Каша функцый індэксіруецца па OID або хэшу тэксту крыніцы і ўтрымлівае спіс LRU праз інтрызіўны звязаны спіс; пошук, уздыменне і выдаленне з'яўляюцца `O(1)`.
