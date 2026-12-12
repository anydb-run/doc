# anydb_plpgsql

PostgreSQL 19-ৰ PL/pgSQL কম্পাইলাৰ, ইণ্টাৰপ্ৰেটৰ আৰু এক্সেপচন ছাবট্ৰেজেনচন ইঞ্জিন।

ই `CREATE FUNCTION`, `CREATE PROCEDURE` আৰু নামবিহীন `DO` ব্লকসমূহক ইণ্ডেক্সযুক্ত IR-লৈ কম্পাইল কৰি সংশ্লিষ্ট `hio` ৰিয়েক্টৰত নিৰ্বাহ কৰে; ভেৰিয়েবল স্লটসমূহ কম্পাইল সময়তে নম্বৰ দিয়া হয় আৰু ৰানটাইমত পোনপটীয়াকৈ `Vec<OwnedDatum>`-ৰ ইণ্ডেক্স ব্যৱহাৰ কৰি পঢ়া হয়, নাম অনুসন্ধান কৰা নহয়।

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

  // প্ৰতিটো কোৰত এটাকৈ কেছ; হিট হ'লে কম্পাইল কৰা IR পোনপটীয়াকৈ পুনৰ ব্যৱহাৰ কৰা হয়।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// প্ৰকৃত এক্সিকিউটৰে prepare/execute-ক TiKV-ৰ ট্ৰেজেনচন আৰু ডাইৰেক্টৰীৰ সৈতে সংযোগ কৰে।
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

## সামৰ্থ্য

- পেৰামিটাৰ আৰু ৰিটাৰ্ন: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, স্কেলাৰ, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`।
- নিয়ন্ত্ৰণ প্ৰবাহ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, আৰু ডাইনামিক `EXECUTE ... USING`।
- এক্সেপচন: `EXCEPTION` থকা ব্লকত প্ৰৱেশ কৰাৰ সময়ত এটা ইম্প্লিচিট ছেভপইণ্ট ষ্টেকত পুশ কৰা হয়; কেপচাৰ কৰাৰ পিছত কেৱল সেই ব্লকত কৰা লিখা আৰু নতুন পেছিমিষ্টিক লকসমূহ ৰোলবেক কৰা হয়, লোকেল ভেৰিয়েবলসমূহ অক্ষুণ্ণ থাকে, ট্ৰেজেনচন পুনৰ ব্যৱহাৰযোগ্য হয় (`25P02`-লৈ নাযায়), আৰু `GET STACKED DIAGNOSTICS`-ত তথ্য ভৰোৱা হয়।
- ট্ৰেজেনচন নিয়ন্ত্ৰণ: কেৱল শীৰ্ষ স্তৰৰ অ-এটমিক `CALL procedure()`-তে `COMMIT`/`ROLLBACK` অনুমোদিত; এক্সপ্লিচিট ট্ৰেজেনচন, সাধাৰণ ফাংচন, ট্ৰিগাৰ আৰু `EXCEPTION` ব্লকৰ ভিতৰত ৰিটাৰ্ন কৰিলে `2D000` ঘোষণা কৰা হয়। `COMMIT`-ৰ সীমা পাৰ হোৱা `FOR rec IN SELECT` কাৰ্সৰটো লুপত প্ৰৱেশ কৰাৰ সময়তেই মেটেৰিয়েলাইজ হৈ থাকে।
- `LANGUAGE sql` ইনলাইন বিশ্লেষণ: `InlineEligibility`-এ পৰিৱৰ্তনশীলতা, পুনৰাবৃত্ত মূল্যায়ন, `STRICT` সামঞ্জস্য, `SECURITY DEFINER`, ফাংচন-স্তৰৰ `SET` আৰু ৰিকৰ্চিভ কল চক্ৰ পৰীক্ষা কৰে।

## অৰ্থবিজ্ঞান

- `DECLARE ... CONSTANT`-ত প্ৰাৰম্ভিক মান থাকিবই লাগিব; কনষ্টেণ্টলৈ মান নিৰ্ধাৰণ কম্পাইল সময়তে নাকচ কৰা হয়; `NOT NULL` ভেৰিয়েবললৈ `NULL` লিখিলে `22004` ত্ৰুটি দিয়া হয়।
- `GET CURRENT DIAGNOSTICS`-এ কেৱল `ROW_COUNT` গ্ৰহণ কৰে; `GET STACKED DIAGNOSTICS`-এ এক্সেপচন ফিল্ড গ্ৰহণ কৰে, আৰু সক্ৰিয় প্ৰচেছৰ নথকাৰ ক্ষেত্ৰত `0Z002` ত্ৰুটি দিয়ে।
- `AND` / `OR`-এ SQL-ৰ ত্ৰিমূল্যযুক্ত লজিক অনুসৰি শ্বৰ্ট-চাৰ্চিট কৰে, সেয়েহে `false AND expr`-এ `expr` মূল্যায়ন নকৰে।
- ব্লকত প্ৰৱেশ কৰাৰ সময়ত সেই ব্লকত ঘোষণা কৰা স্লটসমূহ ৰিজেট কৰা হয়; লুপৰ ভিতৰৰ `DECLARE` ব্লক প্ৰতিটো ইটাৰেচনতে খালী ভেৰিয়েবলৰ পৰা আৰম্ভ হয়।
- `END` টেগ ব্লক বা লুপৰ টেগৰ সৈতে মিলিবই লাগিব, আৰু নেষ্ট কৰা ব্লকসমূহৰ শেষত ছেমিকলন থাকিবই লাগিব।
- `OUT` পেৰামিটাৰযুক্ত `RETURNS SETOF record` ফাংচনে `RETURN NEXT;` ব্যৱহাৰ কৰি ৰ' অনুসৰি ৰিটাৰ্ন কৰে; `OUT` পেৰামিটাৰযুক্ত স্কেলাৰ ফাংচনে নিৰ্বাহ শেষ হোৱাৰ সময়ত আউটপুট ৰ' ৰিটাৰ্ন কৰে।

## নক্সা

`PlSqlHost` হৈছে শূন্য-ওভাৰহেডৰ `!Send` ট্ৰেইট; কলাৰে একেটা কোৰৰ ভিতৰত ষ্টেটিক ডিছ্পেচৰ জৰিয়তে ইয়াক পাঠায়। ইণ্টাৰপ্ৰেটৰে কেৱল SQL টেক্সট আৰু পেৰামিটাৰ হোষ্টলৈ পাঠায়; এক্সপ্ৰেচনৰ ফাংচন কল আৰু টাইপ কনভাৰ্জনো হোষ্টৰ জৰিয়তেই সম্পন্ন হয়, সেয়েহে ইয়াত ডাইৰেক্টৰী বা টাইপ I/O-ৰ ওপৰত নিৰ্ভৰশীলতা নাই।

`LoweredRoutine` হৈছে কম্পাইলৰ ফলাফলক `anydb_sql_vm`-লৈ ডিমেঞ্চন হ্ৰাস কৰি ফ্ৰিজ কৰা এণ্ট্ৰিপইণ্ট: ই ৰুটিনৰ নাম আৰু শ্বেয়াৰ্ড ভাৰ্চুৱেল মেচিনৰ এণ্ট্ৰি ব্লক সংৰক্ষণ কৰে, আৰু `run`-এ PostgreSQL এক্সপ্ৰেচনৰ অৰ্থবিজ্ঞান অনুসৰি কল কৰা কোৰত নিৰ্বাহ কৰে। কম্পাইল প্ৰতিনিধিত্বটো ভৱিষ্যতে বিকশিত কৰিব পৰা যায়; কলাৰে কেৱল এই একেটা ছিগনেচাৰৰ ওপৰত নিৰ্ভৰ কৰে।

`EXCEPTION`-ৰ ছেভপইণ্ট ডেপ্থ `PlSqlHost::savepoint_depth`-ৰ জৰিয়তে উপলব্ধ কৰোৱা হয়; ডেপ্থ শূন্যতকৈ বেছি হ'লে `TableStore`-এ অপ্টিমিষ্টিক `kv_flush` পিছুৱাই ৰাখে, যাতে ইতিমধ্যে ডিস্কত লিখা কীসমূহ স্থানীয়ভাৱে পপ কৰিব নোৱাৰা অৱস্থা সৃষ্টি নহয়।

ফাংচন কেছক OID বা ছ'ৰ্স টেক্সট হেছৰ ভিত্তিত ইণ্ডেক্স কৰা হয় আৰু ইনটেৰিৱ লিংকড লিষ্ট ব্যৱহাৰ কৰি LRU বজাই ৰখা হয়; অনুসন্ধান, প্ৰাইওৰিটি বৃদ্ধি আৰু ইভিকশ্যন সকলো `O(1)`।
