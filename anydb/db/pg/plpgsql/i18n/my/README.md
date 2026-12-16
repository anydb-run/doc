# anydb_plpgsql

PostgreSQL 19 ၏ PL/pgSQL ကော်ပိုင်လါ၊ အဓိပ္ပာယ်ရင်းရှင်းစက်နှင့် exception အပို transaction engine။

`CREATE FUNCTION`၊ `CREATE PROCEDURE` နှင့် အမည်မပေးထားသော `DO` block များကို indexed IR အဖြစ် ကော်ပိုင်လ်လုပ်ပြီး၊ မိမိကိုင်တွယ်သော `hio` reactor ၌ အလုပ်လုပ်သည်။ ကြားစီ slot များကို compile-time တွင် နံပါတ်အပ်ထားပြီး runtime တွင် `Vec<OwnedDatum>` ဖြင့် index တိုက်ရိုက်ဖတ်ရှုသည်၊ အမည်ရှာဖွေမှုမရှိ။

## အသုံးပြုနည်း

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

  // core တစ်ခုလျှင် cache တစ်ခု; hit ဖြစ်ပါက compiled IR ကို တိုက်ရိုက် ပြန်သုံးသည်။
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// တကယ့် executor က prepare/execute ကို TiKV transaction များနှင့် catalog နှင့် ဆက်တက်ပေးသည်။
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

## စွမ်းဆောင်ရည်များ

- အာရုံခံများနှင့် ပြန်လည်ပေးများ - `IN`၊ `OUT`၊ `INOUT`၊ `VARIADIC`၊ `DEFAULT`၊ scalar များ၊ `RETURNS TABLE`၊ `RETURNS SETOF`၊ `RETURN NEXT`၊ `RETURN QUERY`။
- စီးဆင်းမှုထိန်းချုပ်မှု - `DECLARE ... BEGIN ... END`၊ `IF/ELSIF/ELSE`၊ `CASE`၊ `LOOP`၊ `WHILE`၊ `FOR i IN ...`၊ `FOR rec IN SELECT ...`၊ `EXIT`/`CONTINUE`၊ `RAISE`၊ dynamic `EXECUTE ... USING`။
- Exception များ - `EXCEPTION` ပါဝင်သော block သို့ ဝင်ရောက်ချိန်တွင် implicit savepoint တစ်ခု push လုပ်သည်။ catch ဖြစ်ပြီးနောက်တွင် ထို block အတွင်း ပြုလုပ်ထားသော writes နှင့် သစ်သော pessimistic lock များကိုသာ rollback လုပ်ပြီး၊ local ကြားစီများကို ထိန်းသိမ်းထားသည်၊ transaction သည် အသုံးပြုနိုင်သောအခြေအနေတွင်ပင် ရှိနေသည် (`25P02` သို့ မဝင်ရောက်ဘဲ)၊ `GET STACKED DIAGNOSTICS` ကို ဖြည့်စွက်ထားသည်။
- Transaction control: top-level မှာ non-atomic `CALL procedure()` နှင့်သာ `COMMIT`/`ROLLBACK` ကို ခွင့်ပြုသည်။ explicit transactions, ordinary functions, triggers, `EXCEPTION` block များသည် `2D000` ပြန်လည်ပေးသည်။ `COMMIT` ကို ကျော်လွှားသော `FOR rec IN SELECT` cursor သည် loop စတင်ချိန်တွင် materialize ခံရမည်။
- `LANGUAGE sql` inline analysis: `InlineEligibility` သည် volatility, repeated evaluation, `STRICT` alignment, `SECURITY DEFINER`, function-level `SET`, နှင့် recursive call cycles များကို စစ်ဆေးသည်။

## အဓိပ္ပာယ်ဖိုဝါ

- `DECLARE ... CONSTANT` သည် initial value ပါဝင်ရမည်။ constant သို့ assign လုပ်လျှင် compile time တွင် reject လုပ်သည်။ `NOT NULL` variable သို့ `NULL` ရိုက်နှင်လျှင် `22004` error မျက်နှာသာပေါ်သည်။
- `GET CURRENT DIAGNOSTICS` သည် `ROW_COUNT` ကိုသာ ခြင်းလက်ခံသည်။ `GET STACKED DIAGNOSTICS` သည် exception fields များကို ခြင်းလက်ခံပြီး active handler မရှိပါက `0Z002` error မျက်နှာသာပေါ်သည်။
- `AND` / `OR` သည် SQL three-valued logic အရ short-circuit လုပ်သည်။ ထို့ကြောင့် `false AND expr` တွင် `expr` ကို evaluate မလုပ်တော့ပါ။
- block တစ်ခုကို ဝင်ရောက်လိုက်သည့်အခါ ထို block သည် declare လိုက်သော slots များကို reset လုပ်သည်။ loop အတွင်းရှိ `DECLARE` block သည် iteration တစ်ခုလျှင် empty variables ဖြင့် စတင်သည်။
- `END` label သည် ထို block သို့မဟုတ် loop ၏ label နှင့် ကိုက်ညီရမည်။ nested blocks များသည် semicolon ဖြင့် ပိတ်ရမည်။
- `OUT` parameters ပါသော `RETURNS SETOF record` function သည် `RETURN NEXT;` မှတစ်ဆင့် rows များ ပြန်လည်ပေးသည်။ `OUT` parameters ပါသော scalar function သည် execution အဆုံးသတ်သည့်အခါ output row ကို ပြန်လည်ပေးသည်။

## ဒီဇိုင်း

`PlSqlHost` သည် zero-overhead `!Send` trait ဖြစ်သည်။ callers သည် single core အတွင်း static dispatch မှတစ်ဆင့် pass လုပ်သည်။ interpreter သည် host သို့ SQL text နှင့် parameters များကိုသာ ပေးပို့ပြီး၊ expressions တွင် function calls နှင့် type conversions များသည်လည်း host မှတစ်ဆင့် ဖြတ်သန်းသည်။ ထို့ကြောင့် ဤ layer သည် catalogs သို့မဟုတ် type I/O သို့ မမှီခိုပါ။

`LoweredRoutine` သည် compiled output ကို `anydb_sql_vm` သို့ lower လုပ်ပြီးနောက် frozen entry point ဖြစ်သည်။ ထိုမှတစ်ဆင့် routine name နှင့် shared virtual machine ၏ entry block ကို store လုပ်ပြီး၊ `run` သည် PostgreSQL expression semantics အရ calling core ပေါ်တွင် execute လုပ်သည်။ compilation representation သည် ဆက်လက် ဖွံ့ဖြိုးသွားနိုင်သော်လည်း callers သည် ဤ signature တစ်ခုတည်းအပေါ်သာ မှီခိုသည်။

`EXCEPTION` အတွက် savepoint depth သည် `PlSqlHost::savepoint_depth` မှတစ်ဆင့် expose လုပ်ထားသည်။ depth သည် zero ထက်ကြီးသောအခါ `TableStore` သည် optimistic `kv_flush` ကို မြှုန်းပေးပြီး၊ persist လုပ်ပြီးသော keys များကို locally pop မလုပ်နိုင်တော့မှုကို ကင်းလွှဲရန် လုပ်သည်။

Function cache သည် OID သို့မဟုတ် source-text hash ဖြင့် index လုပ်ထားပြီး intrusive linked list မှတစ်ဆင့် LRU list ကို ထိန်းသိမ်းထားသည်။ lookups, promotions, evictions များအားလုံး `O(1)` ဖြစ်သည်။
