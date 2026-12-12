# anydb_plpgsql

PostgreSQL 19 ၏ PL/pgSQL ကောမ္ပါအီးလ်၊ အဓိပ္ပာယ်ဖွင့်ဆိုသူနှင့် အမှားအယွင်း sub-transaction အင်ဂျင်။

၎င်းသည် `CREATE FUNCTION`၊ `CREATE PROCEDURE` နှင့် အမည်မဲ့ `DO` block များကို indexed IR အဖြစ် compile လုပ်ပြီး သက်ဆိုင်ရာ `hio` reactor ပေါ်တွင် execute လုပ်သည်။ variable slot များကို compile-time တွင် index ပေးထားပြီး run-time တွင် `Vec<OwnedDatum>` ဖြင့် index အသုံးပြု၍ တိုက်ရိုက်ဖတ်ရှုကာ name lookup မလုပ်ပေ။

## အသုံးပြုပုံ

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

  // core တစ်ခုအတွက် cache တစ်ခု။ hit ဖြစ်ပါက compile ပြီးသား IR ကို တိုက်ရိုက်ပြန်အသုံးပြုသည်။
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// အမှန်တကယ် executor သည် prepare/execute ကို TiKV transaction နှင့် catalog နှင့် ဆက်သွယ်ပေးသည်။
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

## အစွမ်းများ

- parameter နှင့် return：`IN`၊ `OUT`၊ `INOUT`၊ `VARIADIC`၊ `DEFAULT`၊ scalar၊ `RETURNS TABLE`၊ `RETURNS SETOF`၊ `RETURN NEXT`၊ `RETURN QUERY`။
- ထိန်းချုပ်စီးဆင်းမှု: `DECLARE ... BEGIN ... END`၊ `IF/ELSIF/ELSE`၊ `CASE`၊ `LOOP`၊ `WHILE`၊ `FOR i IN ...`၊ `FOR rec IN SELECT ...`၊ `EXIT`/`CONTINUE`၊ `RAISE`၊ ဒိုင်းနမစ် `EXECUTE ... USING`။
- exception：`EXCEPTION` ပါသော block သို့ဝင်သည့်အခါ implicit savepoint push လုပ်သည်။ catch ပြီးနောက် ယင်း block ၏ write များနှင့် အသစ် pessimistic lock များကိုသာ rollback လုပ်ပြီး local variable များကို ထိန်းသိမ်းထားသည်။ transaction ပြန်အသုံးပြုနိုင်ပြီး `25P02` သို့ မဝင်ရောက်ပေ။ `GET STACKED DIAGNOSTICS` ကိုလည်း ဖြည့်စွက်ပေးသည်။
- transaction ထိန်းချုပ်မှု：top-level non-atomic `CALL procedure()` ကိုသာ `COMMIT`/`ROLLBACK` လုပ်ခွင့်ရှိသည်။ explicit transaction၊ ordinary function၊ trigger နှင့် `EXCEPTION` block အတွင်းမှ `2D000` ပြန်ပေးသည်။ `COMMIT` ကိုကျော်လွှားသော `FOR rec IN SELECT` cursor သည် loop သို့ဝင်ရောက်ချိန်တွင် materialize ပြီးဖြစ်သည်။
- `LANGUAGE sql` inline analysis：`InlineEligibility` သည် volatility၊ repeated evaluation၊ `STRICT` alignment၊ `SECURITY DEFINER`၊ function-level `SET` နှင့် recursive call loop တို့ကို စစ်ဆေးသည်။

## semantics

- `DECLARE ... CONSTANT` သည် initial value မဖြစ်မနေပါရှိရမည်။ constant သို့ assignment သည် compile-time တွင် reject လုပ်သည်။ `NOT NULL` variable သို့ `NULL` ရေးသားလျှင် `22004` ပေးသည်။
- `GET CURRENT DIAGNOSTICS` သည် `ROW_COUNT` ကိုသာ လက်ခံသည်။ `GET STACKED DIAGNOSTICS` သည် exception field များကို လက်ခံပြီး active handler မရှိလျှင် `0Z002` ပေးသည်။
- `AND` / `OR` သည် SQL three-valued logic အတိုင်း short-circuit လုပ်သဖြင့် `false AND expr` တွင် `expr` ကို မလဲကွဲစေပေ။
- block သို့ဝင်သည့်အခါ ယင်း block တွင် ကြေညာထားသော slot များကို reset လုပ်သည်။ loop အတွင်းရှိ `DECLARE` block သည် iteration တစ်ခုစီတွင် variable အလွတ်ဖြင့် စတင်သည်။
- `END` label သည် block သို့မဟုတ် loop label နှင့် ကိုက်ညီရမည်။ nested block များကို semicolon ဖြင့်အဆုံးသတ်ရမည်။
- `OUT` parameter ပါသော `RETURNS SETOF record` function သည် `RETURN NEXT;` ဖြင့် row ပြန်ပေးသည်။ `OUT` parameter ပါသော scalar function သည် အဆုံးသတ်အထိ execute ပြီး output row ပြန်ပေးသည်။

## ဒီဇိုင်း

`PlSqlHost` သည် zero-overhead `!Send` trait ဖြစ်ပြီး caller သည် single-core အတွင်း static dispatch ဖြင့် ဝင်ပေးသည်။ interpreter သည် SQL text နှင့် parameter များကိုသာ host သို့ပေးပြီး expression အတွင်းရှိ function call များနှင့် type conversion များကိုလည်း host မှတစ်ဆင့်လုပ်သည်။ ထို့ကြောင့် ဤနေရာတွင် catalog နှင့် type I/O အပေါ် မမှီခိုပေ။

`LoweredRoutine` သည် compile output ကို `anydb_sql_vm` သို့ lower လုပ်ထားသော frozen entry point ဖြစ်သည်။ ၎င်းသည် routine အမည်နှင့် shared VM ၏ entry block ကိုသိမ်းဆည်းထားပြီး `run` သည် PostgreSQL expression semantics အတိုင်း caller core ပေါ်တွင် execute လုပ်သည်။ compile representation ကို ဆက်လက်တိုးချဲ့နိုင်သော်လည်း caller သည် ဤ signature တစ်ခုတည်းကိုသာ မှီခိုသည်။

`EXCEPTION` ၏ savepoint depth ကို `PlSqlHost::savepoint_depth` ဖြင့် expose လုပ်သည်။ `TableStore` သည် depth သည် သုညထက်ကြီးသည့်အခါ optimistic `kv_flush` ကို နှောင့်နှေးပေးပြီး disk ပေါ်သို့ရေးပြီးသော key များကို local တွင် pop မလုပ်နိုင်ခြင်းမှ ရှောင်ရှားသည်။

function cache ကို OID သို့မဟုတ် source text hash ဖြင့် index လုပ်ထားပြီး intrusive linked list ဖြင့် LRU ကို ထိန်းသိမ်းသည်။ lookup၊ promote နှင့် evict တို့အားလုံးသည် `O(1)` ဖြစ်သည်။
