# anydb_plpgsql

PostgreSQL 19-ৰ PL/pgSQL কম্পাইলাৰ, ইণ্টাৰপ্ৰেটৰ আৰু এক্সেপচন ছাবট্ৰেজেকচন ইঞ্জিন।

ই `CREATE FUNCTION`, `CREATE PROCEDURE` আৰু নামবিহীন `DO` ব্লকসমূহক ইণ্ডেক্সযুক্ত মধ্যৱৰ্তী প্ৰতিনিধিত্ব (IR)-লৈ কম্পাইল কৰে; এই IR-টো সংশ্লিষ্ট `hio` ৰিয়েক্টৰত চলে; ভেৰিয়েবল স্লটসমূহ কম্পাইল সময়ত নম্বৰ পায়, ৰানটাইমত `Vec<OwnedDatum>`-ৰ জৰিয়তে পোনপটীয়াকৈ ইণ্ডেক্স অনুসৰি পঢ়া হয়, নাম বিচাৰৰ প্ৰয়োজন নহয়।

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

  // প্ৰতিটো কোৰৰ বাবে এটা কেছ; হিট হ'লে কম্পাইল কৰা IR-টো পোনপটীয়াকৈ পুনৰ ব্যৱহাৰ কৰা হয়।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// প্ৰকৃত এক্সিকিউটৰে prepare/execute-ক TiKV-ৰ ট্ৰানজেকশন আৰু ডাইৰেক্টৰিৰ সৈতে সংযোগ কৰে।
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

## বৈশিষ্ট্যসমূহ

- পেৰামিটাৰ আৰু ৰিটাৰ্ন মান: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, স্কেলাৰ, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`।
- নালি নিয়ন্ত্ৰণ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, গতিশীল `EXECUTE ... USING`।
- এক্সেপচন পৰিচালনা: `EXCEPTION` থকা ব্লকত প্ৰৱেশ কৰিলে এক ইম্প্লিচিট ছেভপইণ্ট পুশ কৰা হয়; কেপচাৰ কৰাৰ পিছত কেৱল সেই ব্লকটোৰ ভিতৰত সম্পন্ন হোৱা লিখা অপাৰেচন আৰু নতুন পেছিমিষ্টিক লকসমূহহে ৰোলবেক কৰা হয়, ল'কেল ভেৰিয়েবলসমূহ অক্ষুণ্ণ থাকে, ট্ৰানজেকশনটো ব্যৱহাৰযোগ্য হৈ থাকে (`25P02` অৱস্থালৈ নাযায়), আৰু `GET STACKED DIAGNOSTICS`-ত তথ্য ভৰোৱা হয়।
- ট্ৰানজেকশন নিয়ন্ত্ৰণ: কেৱল শীৰ্ষ-স্তৰৰ অ-এটমিক `CALL procedure()`-এহে `COMMIT`/`ROLLBACK` অনুমতি দিয়ে; এক্সপ্লিচিট ট্ৰানজেকশন, সাধাৰণ ফাংচন, ট্ৰিগাৰ আৰু `EXCEPTION` ব্লকসমূহে `2D000` ঘূৰাই দিয়ে। `COMMIT`-ৰ সীমা পাৰ হোৱা `FOR rec IN SELECT` কাৰ্ডসমূহ লুপ আৰম্ভ হোৱাৰ সময়ত মেটেৰিয়েলাইজ কৰা হয়।
- `LANGUAGE sql` ইনলাইন বিশ্লেষণ: `InlineEligibility`-এ ভেৰিয়েবিলিটি, পুনৰাবৃত্ত মূল্যায়ন, `STRICT` সংৰেখন, `SECURITY DEFINER`, ফাংচন-স্তৰৰ `SET` আৰু পুনৰাবৃত্ত কলৰ চক্ৰ পৰীক্ষা কৰে।

## অৰ্থবিজ্ঞান

- `DECLARE ... CONSTANT`-ৰ বাবে প্ৰাৰম্ভিক মান থকাটো বাধ্যতামূলক; কনষ্টেণ্টলৈ মান নিৰ্ধাৰণ কৰাটো কম্পাইল সময়ত নাকচ কৰা হয়; `NOT NULL` ভেৰিয়েবললৈ `NULL` লিখিলে `22004` ট্ৰিগাৰ হয়।
- `GET CURRENT DIAGNOSTICS`-এ কেৱল `ROW_COUNT` গ্ৰহণ কৰে; `GET STACKED DIAGNOSTICS`-এ এক্সেপচন ফিল্ড গ্ৰহণ কৰে, আৰু সক্ৰিয় হেণ্ডলাৰ নথকা অৱস্থাত `0Z002` প্ৰকাশ কৰে।
- `AND` / `OR`-এ SQL-ৰ ত্ৰিমূল্য লজিক অনুসৰি শ্বৰ্ট-চাৰ্চ মূল্যায়ন কৰে; সেয়েহে `false AND expr`-এ `expr`-ৰ মূল্যায়ন নকৰে।
- ব্লকত প্ৰৱেশ কৰাৰ সময়ত তাত ঘোষণা কৰা ভেৰিয়েবল স্লটসমূহ ৰিজেট কৰা হয়; লুপৰ ভিতৰৰ `DECLARE` ব্লকৰ ভেৰিয়েবলসমূহ প্ৰতিটো ইটাৰেশ্যনৰ আৰম্ভণিতে খালী হয়।
- `END` টেগটো সংশ্লিষ্ট ব্লক বা লুপৰ টেগৰ সৈতে মিলিবই লাগিব; নেষ্টেড ব্লকসমূহৰ শেষত ছেমিকলন থাকিবই লাগিব।
- `OUT` পেৰামিটাৰযুক্ত `RETURNS SETOF record` ফাংচনে `RETURN NEXT;`-ৰ জৰিয়তে ৰ' ৰিটাৰ্ন কৰে; `OUT` পেৰামিটাৰযুক্ত স্কেলাৰ ফাংচনে এক্সিকিউশ্যন শেষত আউটপুট ৰ' ৰিটাৰ্ন কৰে।

## পৰিকল্পনা

`PlSqlHost` হৈছে শূন্য-খৰচৰ `!Send` ট্ৰেইট; কলাৰে এটা কোৰৰ ভিতৰত ষ্টেটিক ডিছপেচৰ জৰিয়তে ইয়াক পাছ কৰে। ইণ্টাৰপ্ৰেটৰে কেৱল SQL টেক্সট আৰু পেৰামিটাৰসমূহ হ'ষ্টলৈ পাছ কৰে; এক্সপ্ৰেশ্যনৰ ফাংচন কল আৰু টাইপ কনভাৰশ্যনো হ'ষ্টৰ জৰিয়তে সম্পন্ন হয়, সেয়েহে এই স্তৰে ডাইৰেক্টৰি বা টাইপ I/O-ৰ ওপৰত নিৰ্ভৰ নকৰে।

`LoweredRoutine` হৈছে কম্পাইলৰ আউটপুটক `anydb_sql_vm`-লৈ ল'ৱাৰ পিছত প্ৰাপ্ত ফ্ৰিজ কৰা এণ্ট্ৰিপইণ্ট: ই ৰুটিনৰ নাম আৰু শেয়াৰ্ড ভাৰ্টুৱেল মেচিনৰ এণ্ট্ৰি ব্লক সঞ্চয় কৰে, আৰু `run`-এ কল কৰা কোৰত PostgreSQL এক্সপ্ৰেশ্যন ছেমেন্টিক্স অনুসৰি এক্সিকিউট কৰে। কম্পাইলেড ৰিপ্ৰেজেন্টেশ্যন ভৱিষ্যতত বিকশিত হৈ থাকিব পাৰে, কিন্তু কলাৰে কেৱল এই একক ছিগনেচৰ ওপৰত নিৰ্ভৰ কৰে।

`EXCEPTION`-ৰ ছেভপইণ্ট ডেপ্থ `PlSqlHost::savepoint_depth`-ৰ জৰিয়তে উন্মুক্ত কৰা হয়; ডেপ্থ শূন্যতকৈ বেছি হ'লে `TableStore`-এ অপ্টিমিষ্টিক `kv_flush` পলম কৰায়, যাতে ইতিমধ্যে পেৰচিষ্টেণ্ট কৰা কীসমূহ স্থানীয়ভাৱে পপ কৰিব নোৱাৰা অৱস্থা সৃষ্টি নহয়।

ফাংচন কেছক OID বা ছ'ৰ্স টেক্সট হেছ অনুসৰি ইণ্ডেক্স কৰা হয় আৰু ইন'ৰছিভ লিংকেড লিষ্টৰ জৰিয়তে LRU লিষ্ট বজাই ৰখা হয়; খোজ, প্ৰম'ট আৰু ইভিক্ট—সকলো `O(1)`।
