# anydb_plpgsql

PostgreSQL 19-এর PL/pgSQL কম্পাইলার, ইন্টারপ্রিটার এবং এক্সসেপশন সাব-ট্রানজ্যাকশন ইঞ্জিন।

এটি `CREATE FUNCTION`, `CREATE PROCEDURE` এবং অ্যানোনিমাস `DO` ব্লককে ইনডেক্সড মধ্যবর্তী প্রকাশ (IR)-এ কম্পাইল করে, যা সংশ্লিষ্ট `hio` রিঅ্যাক্টরে চলে; ভেরিয়েবল স্লটগুলো কম্পাইল-টাইমে নম্বরিত করা হয় এবং রান-টাইমে `Vec<OwnedDatum>`-এর মাধ্যমে সরাসরি ইনডেক্স অনুসারে পড়া হয়, নাম অনুসন্ধানের প্রয়োজন হয় না।

## ব্যবহার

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

  // প্রতিটি কোরে একটি ক্যাশ; হিট হলে সরাসরি কম্পাইল করা IR পুনর্ব্যবহার করা হয়।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// বাস্তব এক্সিকিউটর prepare/execute-কে TiKV ট্রানজ্যাকশন এবং ক্যাটালাগের সাথে সংযুক্ত করে।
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

## ফিচার বৈশিষ্ট্য

- প্যারামিটার ও রিটার্ন ভ্যালু: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, স্কেলার, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`।
- কন্ট্রোল ফ্লো: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ডাইনামিক `EXECUTE ... USING`।
- এক্সসেপশন হ্যান্ডলিং: `EXCEPTION`-সহ ব্লকে প্রবেশকালে ইম্প্লিসিট সেভপয়েন্ট পুশ করা হয়; ক্যাচের পর শুধুমাত্র ওই ব্লকের মধ্যে চলা লেখা অপারেশন এবং নতুন পেসিমিস্টিক লক রোলব্যাক হয়, লোকাল ভেরিয়েবল সংরক্ষিত থাকে, ট্রানজ্যাকশন ব্যবহারযোগ্য থাকে (`25P02` অবস্থায় যায় না), এবং `GET STACKED DIAGNOSTICS` পূরণ করা হয়।
- ট্রানজ্যাকশন নিয়ন্ত্রণ: শু
- `LANGUAGE sql` ইনলাইন বিশ্লেষণ: `InlineEligibility` ভ্যারিয়েবিলিটি, পুনরাবৃত্তি মূল্যায়ন, `STRICT` সমন্বয়, `SECURITY DEFINER`, ফাংশন-স্তরের `SET` এবং পুনরাবৃত্তি কল চক্র পরীক্ষা করে।

## সেমান্টিক্স

- `DECLARE ... CONSTANT`-এর অবশ্যই একটি প্রাথমিক মান থাকতে হবে; ধ্রুবকে মান নির্ধারণ কম্পাইল-সময়ে প্রত্যাখ্যান করা হয়; `NOT NULL` ভেরিয়েবলে `NULL` লেখলে `22004` ট্রিগার হয়।
- `GET CURRENT DIAGNOSTICS` শুধুমাত্র `ROW_COUNT` গ্রহণ করে; `GET STACKED DIAGNOSTICS` এক্সসেপশন ফিল্ড গ্রহণ করে এবং কোনো সক্রিয় হ্যান্ডলার না থাকলে `0Z002` নিক্ষেপ করে।
- `AND` / `OR` SQL ত্রি-মূল্য তারকিক অনুসরণ করে শর্ট-সার্কিট মূল্যায়ন করে, তাই `false AND expr`-এ `expr` মূল্যায়ন করা হয় না।
- ব্লকে প্রবেশের সময় তার ঘোষিত ভেরিয়েবল স্লট রিসেট করা হয়; লুপের ভেতরের `DECLARE` ব্লকে প্রতিটি ইটারেশনের শুরুতে সব ভেরিয়েবল খালি থাকে।
- `END` লেবেল অবশ্যই সংশ্লিষ্ট ব্লক বা লুপের লেবেলের সাথে মিলতে হবে; নেস্টেড ব্লক অবশ্যই সেমিকোলন দিয়ে শেষ হতে হবে।
- `OUT` প্যারামিটারযুক্ত `RETURNS SETOF record` ফাংশন `RETURN NEXT;`-এর মাধ্যমে সারি ফেরত দেয়; `OUT` প্যারামিটারযুক্ত স্কেলার ফাংশন নির্বাহ শেষে আউটপুট সারি ফেরত দেয়।

## ডিজাইন

`PlSqlHost` হলো শূন্য-খরচের `!Send` ট্রেইট; কলার একটি একক কোর-এর ভেতর স্ট্যাটিক ডিসপ্যাচের মাধ্যমে পাস করে। ইন্টারপ্রিটার শুধুমাত্র SQL টেক্সট ও প্যারামিটার হোস্টের কাছে পাঠায়; প্রকাশের মধ্যে ফাংশন কল ও টাইপ কনভার্শনও হোস্টের মাধ্যমে সম্পন্ন হয়, তাই এই স্তরটি ডিরেক্টরি বা টাইপ I/O-এর ওপর নির্ভর করে না।

`LoweredRoutine` হলো কম্পাইলড আউটপুটকে `anydb_sql_vm`-এ নামিয়ে আনার পর ফ্রিজ করা এন্ট্রি পয়েন্ট: এতে রুটিনের নাম ও শেয়ার্ড ভার্চুয়াল মেশিনের এন্ট্রি ব্লক সংরক্ষিত থাকে, `run` কল কোরে PostgreSQL প্রকাশের সেমান্টিক্স অনুসারে নির্বাহ হয়। কম্পাইল্ড প্রতিনিধিত্ব এগিয়ে যেতে পারে, তবে কলার শুধুমাত্র এই একটি সিগনেচারের ওপর নির্ভর করে।

`EXCEPTION`-এর সেভপয়েন্ট গভীরতা `PlSqlHost::savepoint_depth`-এর মাধ্যমে প্রকাশ করা হয়; গভীরতা শূন্যের বেশি হলে `TableStore` অপটিমিস্টিক `kv_flush` অবলম্বন করে, যাতে ইতিমধ্যে স্থায়ীকৃত কি-গুলো লোকালি পপ করা অসম্ভব না হয়।

ফাংশন ক্যাশ OID বা সোর্স টেক্সট হ্যাশ অনুসারে ইনডেক্স করা হয় এবং ইনভেসিভ লিংকড লিস্টের মাধ্যমে LRU লিস্ট রক্ষাকরা হয়; খোঁজা, প্রমোশন ও ইভিকশন—সবই `O(1)`।
