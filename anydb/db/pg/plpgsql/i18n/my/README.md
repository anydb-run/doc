# anydb_plpgsql

PostgreSQL 19 ၏ PL/pgSQL ကိုဒ်ဖွဲ့စည်းသည့်စက်၊ အရှင်ဖွင့်ဆိုသည့်စက်နှင့် အထူးအခြေအနေဆိုင်ရာ အပိုင်းဆတ်လုပ်ငန်းစဉ်အင်ဂျင်။

၎င်းသည် `CREATE FUNCTION`၊ `CREATE PROCEDURE` နှင့် အမည်မဲ့ `DO` ဘလောက်များကို အညွှန်းတပ်ထားသော အလယ်အလတ်ကိုယ်စားပြုမှု (IR) အဖြစ် ကိုဒ်ဖွဲ့စည်းပေးပြီး၊ ထို IR သည် ၎င်းအကြံအရသည့် `hio` တုံ့ပြန်သူပေါ်တွင် လည်ပတ်သည်။ ကိန်းရှင်အကွက်များကို compile time တွင် အမှတ်အသားပေးထားပြီး၊ runtime တွင် `Vec<OwnedDatum>` မှတစ်ဆင့် အညွှန်းအတိုင်း တိုက်ရိုက်ဖတ်ရှုနိုင်သဖြင့် အမည်ရှာဖွေရန် မလိုအပ်။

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

  // core တစ်ခုလျှင် cache တစ်ခုစီ။ hit ဖြစ်ပါက ကိုဒ်ဖွဲ့စည်းပြီးသား IR ကို တိုက်ရိုက် ပြန်လည်အသုံးပြုသည်။
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// လက်တွေ့ executor သည် prepare/execute ကို TiKV transaction နှင့် catalog တို့နှင့် ချိတ်ဆက်ပေးသည်။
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

## လုပ်ဆောင်ချက်အနွာထွက်များ

- ပါရာမီတာများနှင့် ပြန်လည်တန်ဖိုးများ: `IN`၊ `OUT`၊ `INOUT`၊ `VARIADIC`၊ `DEFAULT`၊ စကေလာ၊ `RETURNS TABLE`၊ `RETURNS SETOF`၊ `RETURN NEXT`၊ `RETURN QUERY`။
- စီးဆင်းမှုထိန်းချုပ်မှု - `DECLARE ... BEGIN ... END`၊ `IF/ELSIF/ELSE`၊ `CASE`၊ `LOOP`၊ `WHILE`၊ `FOR i IN ...`၊ `FOR rec IN SELECT ...`၊ `EXIT`/`CONTINUE`၊ `RAISE`၊ dynamic `EXECUTE ... USING`။
- အထူးအခြေအနေစီမံခန့်ခွဲမှု: `EXCEPTION` ပါဝင်သော ဘလောက်တစ်ခုသို့ ဝင်ရောက်သည့်အခါ အလိုအလျောက် savepoint တစ်ခုကို ထည့်သွင်းသည်။ ဖမ်းဆုပ်ပြီးနောက် ဘလောက်အတွင်း လုပ်ဆောင်ခဲ့သည့် ရေးသွင်းမှုများနှင့် အသစ်ရယူထားသော pessimistic lock များကိုသာ ပြန်လည်ဆုတ်ယူပြီး၊ ဒေသဆိုင်ရာ ကိန်းရှင်များကို ထိန်းသိမ်းထားနိုင်သည်။ transaction သည် အသုံးပြုနိုင်ဆဲဖြစ်ပြီး `25P02` အခြေအနေသို့ မရောက်ရှိရန်၊ ထို့အပြင် `GET STACKED DIAGNOSTICS` ကို ဖြည့်စွက်ပေးသည်။
- transaction ထိန်းချုပ်မှု: အမြင့်ဆုံးအဆင့်ရှိ atom မဟုတ်သည့် `CALL procedure()` သာ `COMMIT`/`ROLLBACK` ကို ခွင့်ပြုသည်။ explicit transaction များ၊ ပုံမှန် function များ၊ trigger များနှင့် `EXCEPTION` ဘလောက်များအားလုံးက `2D000` ကို ပြန်လည်ပေးသည်။ `COMMIT` ကို ဖြတ်သန်းသော `FOR rec IN SELECT` cursor သည် loop စတင်ချိန်တွင် materialize ပြုလုပ်သည်။
- `LANGUAGE sql` inline ဆန်းစစ်မှု: `InlineEligibility` သည် volatility၊ ထပ်တလဲလဲ တွက်ချက်မှု၊ `STRICT` ကိုက်ညီမှု၊ `SECURITY DEFINER`၊ function အဆင့် `SET` နှင့် recursive ခေါ်ဆိုမှု loop များကို စစ်ဆေးသည်။

## အဓိပ္ပာယ်ဖိုဝါ

- `DECLARE ... CONSTANT` သည် အစပြုတန်ဖိုးရှိရမည်။ constant ကို တန်ဖိုးပေးခြင်းကို compile time တွင် ပယ်ချသည်။ `NOT NULL` ကိန်းရှင်တစ်ခုသို့ `NULL` ရေးသွင်းခြင်းသည် `22004` ကို ဖြစ်ပေါ်စေသည်။
- `GET CURRENT DIAGNOSTICS` သည် `ROW_COUNT` ကိုသာ လက်ခံသည်။ `GET STACKED DIAGNOSTICS` သည် exception ဖီးလ်များကို လက်ခံပြီး၊ လှုပ်ရှားနေသော handler မရှိပါက `0Z002` ကို ဖောက်ချသည်။
- `AND` / `OR` တို့သည် SQL သုံးတန်ဖိုး logic ကို လိုက်နာ၍ short-circuit တွက်ချက်မှု ပြုလုပ်သဖြင့် `false AND expr` သည် `expr` ကို တွက်ချက်မည်မဟုတ်ပေ။
- ဘလောက်တစ်ခုသို့ ဝင်ရောက်သည့်အခါ ၎င်းကြေညာထားသော ကိန်းရှင်အကွက်များကို ပြန်လည် reset ပေးသည်။ loop အတွင်းရှိ `DECLARE` ဘလောက်များတွင် iteration တစ်ခုစီ စတင်ချိန်၌ ကိန်းရှင်များသည် ဖောင်းလွတ်နေသည်။
- `END` label သည် ၎င်းပါဝင်သော ဘလောက် သို့မဟုတ် loop ၏ label နှင့် ကိုက်ညီရမည်။ nested ဘလောက်များသည် semicolon ဖြင့် ပြီးဆုံးရမည်။
- `OUT` ပါရာမီတာပါသော `RETURNS SETOF record` function သည် `RETURN NEXT;` မှတစ်ဆင့် row များကို ပြန်လည်ပေးသည်။ `OUT` ပါရာမီတာပါသော စကေလာ function သည် လုပ်ဆောင်မှု၏ အဆုံးသို့ ရောက်ရှိသည့်အခါ output row ကို ပြန်လည်ပေးသည်။

## ဒီဇိုင်း

`PlSqlHost` သည် zero-overhead `!Send` trait တစ်ခုဖြစ်ပြီး၊ ခေါ်ဆိုသူက core တစ်ခုအတွင်း static dispatch မှတစ်ဆင့် ပို့ဆောင်သည်။ interpreter သည် SQL စာသားနှင့် ပါရာမီတာများကိုသာ host သို့ ပို့ဆောင်ပြီး၊ expression များရှိ function ခေါ်ဆိုမှုများနှင့် type conversion များကိုလည်း host မှတစ်ဆင့် ပြုလုပ်သဖြင့် ဤအလွှာသည် catalog သို့မဟုတ် type I/O ကို မှီခိုမည်မဟုတ်ပေ။

`LoweredRoutine` သည် ကိုဒ်ဖွဲ့စည်းထားသော output ကို `anydb_sql_vm` သို့ လျှော့ချပြီးနောက် ရရှိသည့် frozen entry point ဖြစ်သည်။ ၎င်းသည် routine ၏ အမည်နှင့် shared virtual machine ၏ entry block ကို သိမ်းဆည်းထားပြီး၊ `run` သည် ခေါ်ဆိုသော core ပေါ်တွင် PostgreSQL expression semantics ဖြင့် လုပ်ဆောင်သည်။ ကိုဒ်ဖွဲ့စည်းမှုကိုယ်စားပြုမှုကို ဆက်လက်တိုးတက်အသစ်ပြုလုပ်နိုင်ပြီး၊ ခေါ်ဆိုသူသည် ဤတစ်ခုတည်းသော signature ကိုသာ မှီခိုနေသည်။

`EXCEPTION` ၏ savepoint depth ကို `PlSqlHost::savepoint_depth` မှ ဖော်ထုတ်ပေးသည်။ depth သည် သုညထက်ကြီးပါက `TableStore` သည် optimistic `kv_flush` ကို နှောင့်နှေးထားပြီး၊ အပြီးသတ်သိမ်းဆည်းထားသော key များကို ဒေသတွင်းတွင် ပြန်လည် pop လုပ်၍ မရတော့သည့်အခြေအနေမျိုးမဖြစ်စေရန် ကာကွယ်သည်။

function cache ကို OID သို့မဟုတ် source text hash ဖြင့် index တပ်ထားပြီး၊ intrusive linked list မှတစ်ဆင့် LRU list ကို ထိန်းသိမ်းသည်။ ရှာဖွေခြင်း၊ အဆင့်မြှင့်ခြင်းနှင့် အဆင့်ချခြင်းတို့အားလုံးသည် `O(1)` ဖြစ်သည်။
