# anydb_plpgsql

PostgreSQL 19 හි PL/pgSQL සංකේතකරණ යන්ත්‍රය, විග්‍රහකය සහ අපවාද උප-ගනුදෙනු එන්ජිම.

එය `CREATE FUNCTION`, `CREATE PROCEDURE` සහ නිරූපිත `DO` කුටි දර්ශකගත IR බවට සංකේතනය කර, ඒවා අයත් `hio` රිෂය මත ක්‍රියාත්මක කරයි; විචල්‍ය කුහර සංකේතන වේලාවේ අංකනය කරන අතර, ක්‍රියාත්මක වේලාවේ `Vec<OwnedDatum>` දර්ශක මඟින් සෘජුව කියවනු ලැබේ—නම් සෙවීමක් සිදු නොකෙරේ.

## භාවිතය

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

  // කෝර් එකකට කැෂ් එකක්; හිට් වූ විට සංකේතනය කර ඇති IR කෙළින්ම නැවත භාවිත කරයි.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// සැබෑ ක්‍රියාත්මකකයා prepare/execute TiKV ගනුදෙනු සහ නිරුක්තියට සම්බන්ධ කරයි.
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

## හැකියාවන්

- පරාමිති සහ ආපසු ලබාදෙන දේ: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, ස්කේලර්, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- පාලන ප්‍රවාහය: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ගතික `EXECUTE ... USING`.
- අපේක්ෂිත නොවන තත්ත්ව: `EXCEPTION` සහිත කොටසකට ඇතුළු වන විට අභිමත සංරක්ෂණ ලක්ෂ්‍යයක් තට්ටුවට එක් කෙරේ; අල්ලාගැනීමෙන් පසු එම කොටස තුළ ලිවූ දත්ත සහ නව පෘෂ්ටික ඉරි පමණක් පසුබස්වනු ලැබේ, ස්ථානීය විචල්‍ය නොසලහා තබන අතර, ගනුදෙනුව යළි භාවිත කළ හැකි තත්ත්වයට පත්වේ (`25P02` ට නොපත්වේ), සහ `GET STACKED DIAGNOSTICS` පුරවනු ලැබේ.
- ගනුදෙනු පාලනය: ඉහළම මට්ටමේ පරමාණුක නොවන `CALL procedure()` පමණක් `COMMIT`/`ROLLBACK` කිරීමට ඉඩ දෙයි; පැහැදිලි ගනුදෙනු, සාමාන්‍ය ශ්‍රිත, ට්‍රිගර් සහ `EXCEPTION` කොටස් තුළ ආපසු `2D000` ලබාදේ. `COMMIT` පුරා පවතින `FOR rec IN SELECT` කියවුමක් චක්‍රයට ඇතුළු වන විටම භෞතිකකරණය වී ඇත.
- `LANGUAGE sql` අන්තර්ගත විශ්ලේෂණය: `InlineEligibility` විසින් වෙනස්වීමේ හැකියාව, නැවත නැවත අගය කිරීම, `STRICT` පෙළගැස්වීම, `SECURITY DEFINER`, ශ්‍රිත මට්ටමේ `SET` සහ පුනරාවර්තන කැඳවීම් චක්‍ර පරීක්ෂා කරයි.

## අර්ථ විද්‍යාව

- `DECLARE ... CONSTANT` සඳහා ආරම්භක අගයක් අනිවාර්යයෙන්ම සඳහන් කළ යුතුය; නියතයකට අගයක් පැවරීම කේතනය කිරීමේ වේලාවේ ප්‍රතික්ෂේප වේ; `NOT NULL` විචල්‍යයකට `NULL` ලිවීමේදී `22004` දෝෂයක් ලැබේ.
- `GET CURRENT DIAGNOSTICS` විසින් `ROW_COUNT` පමණක් පිළිගනී; `GET STACKED DIAGNOSTICS` විසින් අපේක්ෂිත නොවන තත්ත්ව ක්ෂේත්‍ර පිළිගන්නා අතර, ක්‍රියාකාරී ප්‍රොසෙසරයක් නොමැති විට `0Z002` දෝෂයක් ලබාදේ.
- `AND` / `OR` SQL ත්‍රිමූල්‍ය තර්කය අනුව කෙටි-පාරිභෝගිකව සකසන බැවින්, `false AND expr` විට `expr` අගය කිරීම සිදු නොවේ.
- කොටසකට ඇතුළු වන විට එම කොටස තුළ නිවේශනය කර ඇති ස්ලොට් ප්‍රතිස්ථාපනය වේ; චක්‍රයක් තුළ ඇති `DECLARE` කොටසක් සෑම චක්‍රයකදීම හිස් විචල්‍ය සමඟ ආරම්භ වේ.
- `END` ලේබලය කොටසේ හෝ චක්‍රයේ ලේබලයට ගැළපෙන්නේ යැයි සහතික කළ යුතු අතර, අභ්‍යන්තර කොටස් සීමා ලකුණකින් අවසන් කළ යුතුය.
- `OUT` පරාමිති සහිත `RETURNS SETOF record` ශ්‍රිතයක් `RETURN NEXT;` භාවිතයෙන් පේළි ආපසු ලබාදෙයි; `OUT` පරාමිති සහිත ස්කේලර් ශ්‍රිතයක් ක්‍රියාත්මක වීම අවසන් වන විට ආපසු ප්‍රතිදාන පේළිය ලබාදෙයි.

## සැලසුම

`PlSqlHost` යනු ශූන්‍ය වියදමක් සහිත `!Send` trait එකකි; කැඳවන පාර්ශ්වය එකම කෝරයක් තුළ ස්ථිතික ව්‍යාප්තියක් මඟින් කැඳවීම යවයි. විග්‍රහකය SQL පෙළ සහ පරාමිති පමණක් පෝෂකයට භාර දෙයි; ප්‍රකාශන තුළ ඇති ශ්‍රිත කැඳවීම් සහ වර්ග පරිවර්තන ද පෝෂකය හරහා සිදු වන බැවින්, මෙහි කැටලොග් සහ වර්ග I/O මත රඳා නොපවතී.

`LoweredRoutine` යනු කේතනය කළ ප්‍රතිඵලය `anydb_sql_vm` වෙත පහත් කර ස්ථිර කළ ප්‍රවේශ ලක්ෂ්‍යයකි: එය ක්‍රියාවලියේ නාමය සහ පොදු වර්ථුල යන්ත්‍රයේ ප්‍රවේශ කොටස සංරක්ෂණය කරයි; `run` විසින් PostgreSQL ප්‍රකාශන තර්කය අනුව කැඳවීමේ කෝරය මත එය ක්‍රියාත්මක කරයි. කේතනය කළ නිරූපණය තවදුරටත් වර්ධනය කළ හැකි අතර, කැඳවන පාර්ශ්වය මෙම අත්සනය මත පමණක් රඳා පවතී.

`EXCEPTION` සංරක්ෂණ ලක්ෂ්‍යයේ ගැඹුර `PlSqlHost::savepoint_depth` මඟින් හෙළි කරයි; `TableStore` ගැඹුර ශුන්‍යයට වඩා වැඩි වන විට උදාසීන `kv_flush` ක්‍රියාව ප්‍රමාද කරයි, එමඟින් දැනටමත් ඩිස්ක් මත ලිවූ යතුරු ප්‍රාදේශීයව ඉවත් කළ නොහැකි වීම වළක්වයි.

ශ්‍රිත කැෂ් එක OID හෝ මූල පෙළ හැෂ් අනුව දර්ශකගත කරන අතර, LRU පරිපාලනය සඳහා ආක්‍රමණික සංයුක්ත ලැයිස්තුවක් භාවිත කරයි; සෙවීම, ඉහළ නැංවීම සහ ඉවත් කිරීම සියල්ලම `O(1)` වේ.
