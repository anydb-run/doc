# anydb_plpgsql

PostgreSQL 19 හි PL/pgSQL සම්පාදකය, අර්ථනිරූපකය සහ විරෝධාභාස උප-ගනුදෙනු එන්ජින්ය.

එය `CREATE FUNCTION`, `CREATE PROCEDURE`, සහ නාමරහිත `DO` කොටස් ඉදක්ම-සහිත IR බවට සම්පාදනය කරයි; එය පවතින `hio` ප්‍රතික්‍රියකයේ ද්‍රව්‍යමාන වේ; විචල්‍ය ස්ථාන සම්පාදන කාලයේ අංකනය කර ඇති අතර, ක්‍රියාකාරක කාලයේ `Vec<OwnedDatum>` මගින් ඉදක්මයෙන් පෘතු, නාම සොයාගැනීමකින් තොරව.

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

  // පූරණයකට එක කැෂ්; ඉරුතල්ව, සම්පාදිත IR නැවත භාවිතා කරනු ලැබේ.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// සැබෑ ක්‍රියාත්මකකරු prepare/execute TiKV ගනුදෙනු සහ අනුපේක්ෂකයට සම්බන්ධ කරයි.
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

## හැකියා

- පරාමිති සහ ප්‍රතිසහස: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, ස්කේලර්, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- පාලන ප්‍රවාහය: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ගතික `EXECUTE ... USING`.
- විරෝධාභාස: `EXCEPTION` සහිත කොටසක් වෙත ඇතුල් වන විට අභිනහ්‍ය savepoint එකක් push වේ; catch එකකින් පසු, එම කොටසේ සිදු කරන ලද ලිවීම් සහ නව පේසිමිස්ටික් අගුළු පමණක් rollback වන අතර, ප්‍රාදේශීය විචල්‍ය සංරක්ෂණය කරන ලද අතර, ගනුදෙනුව භාවිතා කළ හැකි වේ (`25P02` වෙත ඇතුල් නොවී), සහ `GET STACKED DIAGNOSTICS` පිරවේ.
- කර්මාන්විධාන පාලනය: ඉහළතට්ටමේ පරමාණුක නොවන `CALL procedure()` විලාසයට පමණක් `COMMIT`/`ROLLBACK` අවශ්‍ය කරයි; විශේෂ ලෙස පෙන්වන කර්මාන්විධාන, සාමාන්‍ය ශ්‍රිත, ත්‍රීක්ෂ සහ `EXCEPTION` කොටස් `2D000` පිවිසුම් කරයි. `COMMIT` හි දිගහැරුණු `FOR rec IN SELECT` කර්සරයක්, පුනරාවර්තනය ආරම්භ වන විට දෘශ්‍යමාන කරනු ලැබේ.
- `LANGUAGE sql` අභ්‍යන්තර විශ්ලේෂණය: `InlineEligibility` උද්වලතාව, නැවත නැවත ප්‍රමිතිය, `STRICT` සමායුක්තතාව, `SECURITY DEFINER`, ශ්‍රිත-තට්ටම් `SET`, සහ පුනරාවර්තිත කූල්ලම් ව්‍යුහ පරීක්ෂා කරයි.

## අර්ථමය

- `DECLARE ... CONSTANT` හට ආරම්භක අගයක් තිබිය යුතුය; නියතයකට වෙන් කිරීම සංයෝජන කාලයේ ප්‍රතික්ෂේපණය කරයි; `NOT NULL` විචල්‍යයකට `NULL` ලියන විට `22004` පිවිසුම් කරයි.
- `GET CURRENT DIAGNOSTICS` `ROW_COUNT` පමණක් පිළිගනී; `GET STACKED DIAGNOSTICS` අපවාද ක්ෂේත්‍ර පිළිගනී සහ සක්‍රීය හැසිරීමක් නොමැති විට `0Z002` පිවිසුම් කරයි.
- `AND` / `OR` SQL ත්‍රි-අගයන් තර්කයට අනුව කෙටි පෙළ භාවිතා කරන අතර, එබැවින් `false AND expr` විග්‍රහය `expr` ප්‍රමිතිය නොකරයි.
- කොටසකට ඇතුළු වන විට එය නිව්දා කළ තැන් නැවත සකසනු ලැබේ; පුනරාවර්තනයක් තුළ ඇති `DECLARE` කොටස සෑම පුනරාවර්තනයකම හිස් විචල්‍යයන් සමඟ ආරම්භ වේ.
- `END` ලේබලය එහි කොටසේ හෝ පුනරාවර්තනයේ ලේබලය හා සමභාූත විය යුතුය; ඒකාබද්ධ කොටස් විරාමයකින් අවසන් විය යුතුය.
- `OUT` පරාමිති සහිත `RETURNS SETOF record` ශ්‍රිතයක් `RETURN NEXT;` හරහා පේළි මුල්පිරිසුම් කරයි; `OUT` පරාමිති සහිත අදියර ශ්‍රිතයක් ක්‍රියාත්මක කිරීම අවසානයට ළඟා වන විට ප්‍රතිඵල පේළිය මුල්පිරිසුම් කරයි.

## සැලසුම

`PlSqlHost` යනු ශුන්‍ය ආවරණයක් සහිත `!Send` භාණ්ඩියකි; ඇදගන්නා පාර්ශ්වයන් එය තනි කෝරයක් තුළ ස්ථිතික විවර්තනය හරහා ගෙන යයි. විභාගකරු හෝස්ට් ට SQL උතපාඨය සහ පරාමිති පමණක් ගෙන යන අතර, විචල්‍ය විරූවල ශ්‍රිත කූල්ලම් සහ පරිවර්තන ද හෝස්ට් හරහා යන බැවින්, මෙම ස්ථරය කැටාලෝගු හෝ වර්ග I/O වලින් වෙනස් නොවේ.

`LoweredRoutine` යනු සංයෝජිත ප්‍රතිඵල `anydb_sql_vm` තුළට පහළ දැමූ පසු තුලිත ඇතුල්වීම් ස්ථානයයි: එය ශ්‍රිත නාමය සහ පොදු ව්‍යුහ්‍ය යන්ත්‍රයේ ඇතුල්වීම් කොටස අඩංගු කරන අතර, `run` PostgreSQL විචල්‍ය අර්ථමය සමඟ ඇදගන්නා කෝරයේ ක්‍රියාත්මක වේ. සංයෝජන නිරූපණය ඉදිරියට පරිවර්තනය විය හැකි අතර, ඇදගන්නා පාර්ශ්වයන් මෙම එකම අත්සන මත පමණක් යැපේ.

`EXCEPTION` සඳහා සෙව්පොයින්ට් ගැඹුර `PlSqlHost::savepoint_depth` හරහා ප්‍රදර්ශනය කරයි; ගැඹුර ශුන්‍යයට වඩා වැඩි විට, `TableStore` දැනටමත් ස්ථාවර කළ ප්‍රබන්ධ ආදිම අවස්ථාවට ආපසු හැරවීමට නොහැකි වීම වැළැක්වීම සඳහා ආශවාදී `kv_flush` පසුව තබායි.

ශ්‍රිත කැෂ් OID හෝ මූලාශ්‍ර-පාඨ හැෂ් මගින් ස්ථානගත කරන අතර, අතුරුදැහැ සහිත සම්බන්ධිත ලැයිස්තුවක් හරහා LRU ලැයිස්තුවක් පවත්වා ගනී; සොයාගැනීම්, ඉහළ ගෙනැවිනීම්, සහ ඉවත් කිරීම් සියල්ල `O(1)` වේ.
