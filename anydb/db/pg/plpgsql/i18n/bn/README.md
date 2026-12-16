# anydb_plpgsql

PostgreSQL 19-এর PL/pgSQL কম্পাইলার, ইন্টারপ্রিটার এবং এক্সসেপশন সাব-ট্রানজ্যাকশন ইঞ্জিন।

এটি `CREATE FUNCTION`, `CREATE PROCEDURE` এবং অ্যানোনিমাস `DO` ব্লকগুলোকে ইনডেক্সড IR-এ কম্পাইল করে, যা মালিক `hio` রিয়্যাক্টরে চলে; ভ্যারিয়েবল স্লটগুলো কম্পাইল টাইমে নম্বরিত হয় এবং রানটাইমে `Vec<OwnedDatum>`-এর মাধ্যমে সরাসরি ইনডেক্স দ্বারা পড়া হয়, নাম লুকআপ ছাড়াই।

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

  // প্রতিটি কোর অনুযায়ী একটি ক্যাশ; হিট হলে কম্পাইল করা IR-টি সরাসরি পুনঃব্যবহার করা হয়।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// প্রকৃত এক্সিকিউটর prepare/execute-কে TiKV ট্রানজ্যাক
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

## সক্ষমতা

- প্যারামিটার ও রিটার্ন: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, স্কেলার, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`।
- কন্ট্রোল ফ্লো: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ডাইনামিক `EXECUTE ... USING`।
- এক্সসেপশন: `EXCEPTION` সহ একটি ব্লকে প্রবেশ করলে একটি ইমপ্লিসিট সেভপয়েন্ট পুশ হয়; ক্যাচের পরে, শুধুমাত্র সেই ব্লকে করা রাইট ও নতুন পেশিমিস্টিক লক রোলব্যাক হয়, লোকাল ভ্যারিয়েবল সংরক্ষিত থাকে, ট্রানজ্যাকশনটি ব্যবহারযোগ্য থাকে (`25P02`-এ প্রবেশ না করে), এবং `GET STACKED DIAGNOSTICS` পূর্ণ হয়।
- লেনদেন নিয়ন্ত্রণ: কেবলমাত্র টপ-লেভেল নন-এটমিক `CALL procedure()`-এ `COMMIT`/`ROLLBACK` অনুমোদিত; এক্সপ্লিসিট ট্রানজেকশন, সাধারণ ফাংশন, ট্রিগার এবং `EXCEPTION` ব্লক `2D000` ফেরত দেয়। একটি `FOR rec IN SELECT` কার্সর যা একটি `COMMIT`-এর মধ্য দিয়ে যায়, তা লুপ শুরু হওয়ার সময় ম্যাটেরিয়ালেজড হয়।
- `LANGUAGE sql` ইনলাইন বিশ্লেষণ: `InlineEligibility` ভল্যাটাইলিটি, পুনরাবৃত্তিক মূল্যায়ন, `STRICT` অ্যালাইনমেন্ট, `SECURITY DEFINER`, ফাংশন-লেভেল `SET` এবং রিকার্সিভ কল সাইকেল যাচাই করে।

## সেমান্টিক্স

- `DECLARE ... CONSTANT`-এর একটি প্রাথমিক মান থাকা আবশ্যক; কনস্ট্যান্টে অ্যাসাইনমেন্ট কম্পাইল টাইমে বাতিল করা হয়; একটি `NOT NULL` ভেরিয়েবলে `NULL` লিখলে `22004` ত্রুটি দেখা দেয়।
- `GET CURRENT DIAGNOSTICS` শুধুমাত্র `ROW_COUNT` গ্রহণ করে; `GET STACKED DIAGNOSTICS` এক্সসেপশন ফিল্ড গ্রহণ করে এবং কোনো সক্রিয় হ্যান্ডলার না থাকলে `0Z002` ত্রুটি দেখায়।
- SQL ত্রিমুখী লজিক অনুযায়ী `AND` / `OR` শর্ট-সার্কিট করে, তাই `false AND expr`-এ `expr` মূল্যায়িত হয় না।
- একটি ব্লকে প্রবেশ করলে তা ঘোষণা করা স্লটগুলো রিসেট হয়ে যায়; একটি লুপের ভিতরের `DECLARE` ব্লক প্রতিটি ইটারেশনে খালি ভেরিয়েবল দিয়ে শুরু হয়।
- একটি `END` লেবেল তার ব্লক বা লুপের লেবেলের সাথে মিলতে হবে; নেস্টেড ব্লকগুলো সেমিকোলন দিয়ে শেষ করতে হবে।
- `OUT` প্যারামিটারসহ একটি `RETURNS SETOF record` ফাংশন `RETURN NEXT;`-এর মাধ্যমে সারি ফেরত দেয়; `OUT` প্যারামিটারসহ একটি স্কেলার ফাংশন নির্বাহ শেষে পৌঁছালে আউটপুট সারি ফেরত দেয়।

## ডিজাইন

`PlSqlHost` একটি জিরো-ওভারহেড `!Send` ট্রেট; কলাররা একটি সিঙ্গেল কোরের মধ্যে স্ট্যাটিক ডিসপ্যাচের মাধ্যমে এটি পাস করে। ইন্টারপ্রিটার শুধুমাত্র SQL টেক্সট ও প্যারামিটার হোস্টের কাছে পৌঁছায়, এবং এক্সপ্রেশনে ফাংশন কল ও টাইপ কনভার্সনও হোস্টের মাধ্যমেই যায়, তাই এই লেয়ার ক্যাটালগ বা টাইপ I/O-এর ওপর নির্ভর করে না।

`LoweredRoutine` হলো কম্পাইল্ড আউটপুটকে `anydb_sql_vm`-এ লোয়ারিংয়ের পর ফ্রোজেন এন্ট্রি পয়েন্ট: এটি রাউটিনের নাম ও শেয়ার্ড ভার্চুয়াল মেশিনের এন্ট্রি ব্লক সংরক্ষণ করে, এবং `run` কলিং কোরে PostgreSQL এক্সপ্রেশন সেমান্টিক্সে নির্বাহ হয়। কম্পিলামেশন রিপ্রেজেন্টেশন এভলিউট হতে পারে, বাকি কলাররা শুধুমাত্র এই একটি সিগনেচারের ওপর নির্ভর করে।

`EXCEPTION`-এর সেভপয়েন্ট গভীরতা `PlSqlHost::savepoint_depth`-এর মাধ্যমে এক্সপোজ করা হয়; গভীরতা শূন্যের বেশি হলে `TableStore` অপটিমিস্টিক `kv_flush` বিলম্ব করে, যাতে ইতিমধ্যে persist করা কীগুলো লোকালি pop করা অসম্ভব না হয়ে যায়।

ফাংশন ক্যাশ OID বা সোর্স-টেক্সট হ্যাশ দ্বারা ইনডেক্স করা এবং ইনট্রুসিভ লিঙ্কড লিস্টের মাধ্যমে একটি LRU লিস্ট বজায় রাখে; লুকআপ, প্রমোশন এবং ইভিকশন সবই `O(1)`।
