# anydb_plpgsql

PostgreSQL 19-ৰ PL/pgSQL কম্পাইলাৰ, ইণ্টাৰপ্ৰিটাৰ, আৰু এক্সচেপশন ছাব-ট্ৰানছেকচন ইঞ্জিন।

ইয়াই `CREATE FUNCTION`, `CREATE PROCEDURE`, আৰু অ্যাননামাছ `DO` ব্লকবোৰক ইণ্ডেক্সড IR-ত কম্পাইল কৰে, যিটো মালিক `hio` ৰিএক্টাৰত চলি থাকে; ভেৰিয়েবল স্লটবোৰ কম্পাইলৰ সময়ত নম্বৰ পায় আৰু চালাবৰ সময়ত `Vec<OwnedDatum>`-ৰ জৰিয়তে প্ৰত্যক্ষতে ইণ্ডেক্সৰে পঢ়া হয়, কোনো নাম খোঁজা নহয়।

## ব্যৱহাৰ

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

  // প্ৰতি কোৰত এটা কেশ; হিট হ'লে কম্পাইল হোৱা IR প্ৰত্যক্ষতে পুনৰ ব্যৱহাৰ হয়।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// প্ৰকৃত এক্সিকিউটাৰে prepare/execute-ক TiKV ট্ৰানছেকচন আৰু কাটালগ-ৰ সৈতে সংযুক্ত কৰে।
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

## সামৰ্থ্যসমূহ

- পাৰামেটাৰ আৰু প্ৰত্যাপন: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, স্কেলাৰ, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`।
- নালি নিয়ন্ত্ৰণ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, গতিশীল `EXECUTE ... USING`।
- ব্যতিক্ৰম: `EXCEPTION` সমৃদ্ধ এটা ব্লকত প্ৰৱেশ কৰিলে এটা অন্তৰ্মুখ্য সেৱপয়েণ্ট সংৰক্ষণ কৰা হয়; catchৰ পিছত, সেই ব্লকত কৰা লিখা আৰু নতুন পীছিমিষ্টিক লকসমূহহে rollback কৰা হয়, স্থানীয় চলকসমূহ অক্ষত থাকে, transaction ব্যৱহাৰ্য হৈ থাকে (`25P02` ত প্ৰৱেশ নকৰাকৈ), আৰু `GET STACKED DIAGNOSTICS` পূৰণ কৰা হয়।
- ট্ৰান্‌জেকশন নিয়ন্ত্ৰণ: মাত্ৰ top-level non-atomic `CALL procedure()`-ত `COMMIT`/`ROLLBACK` অনুমতি প্ৰদান কৰা হয়; explicit transaction, সাধাৰণ ফাংকশ্যন, trigger, আৰু `EXCEPTION` block-এ `2D000` ঘূৰাই দিয়ে। `COMMIT`-ক পৰা থাকি থাকি `FOR rec IN SELECT` cursor loop আৰম্ভ হোৱাৰ সময়ত materialize হয়।
- `LANGUAGE sql` inline বিশ্লেষণ: `InlineEligibility`-এ volatility, repeated evaluation, `STRICT` alignment, `SECURITY DEFINER`, function-level `SET`, আৰু recursive call cycle পৰীক্ষা কৰে।

## অৰ্থবিজ্ঞান

- `DECLARE ... CONSTANT`-ত প্ৰাৰম্ভিক মান থকা পৰিহেঁজা; constant-লৈ assignment compile-time-ত প্ৰত্যাখ্যান কৰা হয়; `NOT NULL` variable-ত `NULL` লিখিলে `22004` উত্থাপন হয়।
- `GET CURRENT DIAGNOSTICS`-এ মাত্ৰ `ROW_COUNT` গ্ৰহণ কৰে; `GET STACKED DIAGNOSTICS`-এ exception field গ্ৰহণ কৰে আৰু কোনো active handler নাথাকিলে `0Z002` উত্থাপন কৰে।
- `AND` / `OR` SQL three-valued logic অনুসৰি short-circuit কৰে, গতিকে `false AND expr`-ত `expr` পৰীক্ষা নকৰা হয়।
- Block-ত প্ৰৱেশ কৰিলে ইয়ে ঘোষণা কৰা slot-বোৰ reset হয়; loop-ৰ ভিতৰত `DECLARE` block প্ৰতি iteration-ত খালাই variable-ৰে আৰম্ভ হয়।
- `END` label-ই ইয়াৰ block বা loop-ৰ label-ৰ সৈতে মিলাব লাগিব; nested block semicolon-ৰে সমাপ্ত হ'ব লাগিব।
- `OUT` parameter-সহ `RETURNS SETOF record` ফাংকশ্যন `RETURN NEXT;`-ৰ জৰিয়তে row ঘূৰাই দিয়ে; `OUT` parameter-সহ scalar ফাংকশ্যন execution শেষত উপনীত হ'লে output row ঘূৰাই দিয়ে।

## পৰিকল্পনা

`PlSqlHost` হ'ল zero-overhead `!Send` trait; caller-বোৰে একক core-ৰ ভিতৰত static dispatch-ৰ জৰিয়তে ই পায়। Interpreter-এ host-লৈ মাত্ৰ SQL text আৰু parameter পঠিয়ায়, আৰু expression-ত function call আৰু type conversion-ও host-ৰ জৰিয়তে যায়, গতিকে এই layer catalogs বা type I/O-ৰ ওপৰত নিৰ্ভৰশীল নহয়।

`LoweredRoutine` হ'ল compiled output-ক `anydb_sql_vm`-ত lowering কৰাৰ পিছৰ frozen entry point: ই routine-ৰ নাম আৰু shared virtual machine-ৰ entry block সংৰক্ষণ কৰে, আৰু `run`-এ PostgreSQL expression semantics-সহ calling core-ত চলায়। Compilation representation-এ পৰিৱৰ্তন কৰি থাকিব পাৰে, কিন্তু caller-বোৰে মাত্ৰ এই এক signature-ৰ ওপৰত নিৰ্ভৰ কৰে।

`EXCEPTION`-ৰ savepoint depth `PlSqlHost::savepoint_depth`-ৰ জৰিয়তে প্ৰদৰ্শিত হয়; depth শূন্যতকৈ বেছি হ'লে `TableStore`-এ optimistic `kv_flush` স্থগিত ৰাখে, যাতে already-persisted key-বোৰ local-ত pop কৰিব পৰা অসম্ভৱ নহয়।

Function cache OID বা source-text hash-ৰ দ্বাৰা indexed আৰু intrusive linked list-ৰ জৰিয়তে LRU list বৰ্তাই ৰাখে; lookup, promotion, আৰু eviction সকলো `O(1)`।
