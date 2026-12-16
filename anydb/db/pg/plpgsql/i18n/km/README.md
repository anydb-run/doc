# anydb_plpgsql

កម្មវិធីរួម កម្មវិធីអត្ថិកម្ម និងម៉ាស៊ីនសោប្រតិកម្មរងសម្រាប់ករណីបរាជ័យ របស់ PL/pgSQL ក្នុង PostgreSQL 19។

វាប្រែកូដ `CREATE FUNCTION`, `CREATE PROCEDURE`, និងប្លក `DO` ដែលមិនកំណត់ឈ្មោះ ទៅជា IR ដែលមាន index ដើមឈរលើ reactor `hio` ដែលមានទម្ងាយ; ទំព័រអថិរមាត្រត្រូវបានដាក់លេខនៅពេលប្រកួប ហើយត្រូវបានអានដោយផ្ទាល់តាម index តាមរយៈ `Vec<OwnedDatum>` នៅពេលដំណើរការ ដោយគ្មានការស្វែងរកឈ្មោះ។

## របៀបប្រើ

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

  // Cache មួយក្នុងមួយ core; នៅពេល hit, IR ដែលបានប្រកួបត្រូវបានប្រើឡើងវិញដោយផ្ទាល់។
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Executor ពិតប្រាកដភ្ជាប់ prepare/execute ទៅសោប្រតិកម្ម TiKV និង catalog។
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

## សមត្ថភាព

- ប៉ារ៉ាម៉ែត្រ និងតម្លៃមកវិញ៖ `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, ស្គាលា, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`។
- ការគ្រប់គ្រងលំហូរ៖ `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, សកម្ម `EXECUTE ... USING`។
- ករណីផ្ទុយ៖ ការចូលក្នុងប្លុកដែលមាន `EXCEPTION` បង្កើត savepoint ឆ្លាក់; បន្ទាប់ពីចាប់អកុសល ត្រឹមតែការសរសេរ និង pessimistic locks ថ្មីដែលធ្វើឡើងក្នុងប្លុកនោះប៉ុណ្ណោះដែលត្រូវបានកែលុប, អថេរក្នុងកម្មវិធីត្រូវបានរក្សា, ការផ្លាស់ប្តូរទំនាក់ទំនងនៅតែអាចប្រើបាន (ដោយមិនចូល `25P02`), និង `GET STACKED DIAGNOSTICS` ត្រូវបានបំពេញ។
- ការគ្រប់គ្រងប្រតិបត្តិការ: តែ top-level non-atomic `CALL procedure()` ប៉ុណ្ណោះដែលអនុញ្ញាតឱ្យប្រើ `COMMIT`/`ROLLBACK`; ប្រតិបត្តិការដែលបញ្ជាក់, អនុពិឃ័យធម្មតា, បណ្តាប់, និង ប្លុក `EXCEPTION` ត្រឡប់ `2D000`។ Cursor `FOR rec IN SELECT` ដែលឆ្លងកាត់ `COMMIT` នឹងត្រូវបាន materialize នៅពេល loop ចាប់ផ្តើម។
- `LANGUAGE sql` ការវិភាគ inline: `InlineEligibility` ពិនិត្យ volatility, repeated evaluation, `STRICT` alignment, `SECURITY DEFINER`, function-level `SET`, និង វដ្ត recursive call។

## ភាពមានន័យ

- `DECLARE ... CONSTANT` ត្រូវតែមាន initial value; ការផ្ទុកតម្លៃទៅ constant ត្រូវបានបដិសេធនៅពេល compile; ការសរសេរ `NULL` ទៅ variable `NOT NULL` បង្កឱ្យ `22004`។
- `GET CURRENT DIAGNOSTICS` ទទួលតែ `ROW_COUNT` ប៉ុណ្ណោះ; `GET STACKED DIAGNOSTICS` ទទួល exception fields ហើយបង្ក `0Z002` នៅពេលគ្មាន active handler។
- `AND` / `OR` short-circuit តាម SQL three-valued logic, ដូច្នេះ `false AND expr` មិន evaluate `expr` ទេ។
- ការចូល block ជួយ reset slots ដែលវា declare; `DECLARE` block ដែលនៅក្នុង loop នឹងចាប់ផ្តើមជាមួយ variables ទទេក្នុង foreach iteration។
- `END` label ត្រូវតែត្រូវនឹង label នៃ block ឬ loop របស់វា; nested blocks ត្រូវតែបញ្ចប់ដោយ semicolon។
- អនុពិឃ័យ `RETURNS SETOF record` ជាមួយ `OUT` parameters ត្រឡប់ rows តាមរយៈ `RETURN NEXT;`; អនុពិឃ័យ scalar ជាមួយ `OUT` parameters ត្រឡប់ output row នៅពេល execution ទៅដល់ចុង។

## ការរចនា

`PlSqlHost` ជា `!Send` trait ដែលគ្មាន overhead; callers បញ្ជូនវាតាម static dispatch ក្នុង single core។ Interpreter បញ្ជូនតែ SQL text និង parameters ទៅ host, ហើយ function calls ព្រមទាំង type conversions នៅក្នុង expressions ក៏ដើរតាម host ដែរ, ដូច្នេះ layer នេះមិនអាស្រ័យលើ catalogs ឬ type I/O ទេ។

`LoweredRoutine` ជា frozen entry point បន្ទាប់ពី lower ចេញ output ដែលបាន compile ទៅ `anydb_sql_vm`: វាសរសេរ routine name និង entry block នៃ shared virtual machine, ហើយ `run` ដំណើរការនៅ calling core ជាមួយ PostgreSQL expression semantics។ Compilation representation អាចបន្តវិវត្ត, ខណៈដែល callers អាស្រ័យតែ signature តែមួយនេះប៉ុណ្ណោះ។

Savepoint depth សម្រាប់ `EXCEPTION` ត្រូវបានបង្ហាញតាមរយៈ `PlSqlHost::savepoint_depth`; នៅពេល depth ធំជាង zero, `TableStore` បន្ទុយ optimistic `kv_flush` ដើម្បីជៀសវាងការធ្វើឱ្យ keys ដែលបាន persist រួចហើយមិនអាច pop បានដោយ local។

Function cache ត្រូវបាន index តាម OID ឬ source-text hash ហើយរក្សា LRU list តាមរយៈ intrusive linked list; lookups, promotions, និង evictions ទាំងអស់គឺ `O(1)`។
