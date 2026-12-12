# anydb_plpgsql

PostgreSQL 19-এর PL/pgSQL কম্পাইলার, ইন্টারপ্রেটার এবং এক্সেপশন-সাবট্রানজেকশন ইঞ্জিন।

এটি `CREATE FUNCTION`, `CREATE PROCEDURE` এবং অ্যাননিমাস `DO` ব্লকগুলোকে ইনডেক্সযুক্ত IR-এ কম্পাইল করে এবং সংশ্লিষ্ট `hio` রিঅ্যাক্টরে নির্বাহ করে; কম্পাইল সময়েই ভেরিয়েবল স্লটগুলোর নম্বর নির্ধারণ করা হয়, আর রানটাইমে সরাসরি `Vec<OwnedDatum>`-এর ইনডেক্স ব্যবহার করে পড়া হয়—নাম অনুসন্ধান করা হয় না।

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

  // প্রতি কোরে একটি ক্যাশ; হিট হলে ইতিমধ্যে কম্পাইল করা IR সরাসরি পুনঃব্যবহার করা হয়।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// বাস্তব এক্সিকিউটর `prepare/execute`-কে TiKV ট্রানজেকশন ও ডিরেক্টরির সঙ্গে সংযুক্ত করে।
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
- নিয়ন্ত্রণ প্রবাহ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, এবং ডাইনামিক `EXECUTE ... USING`।
- এক্সেপশন: `EXCEPTION`-সহ ব্লকে প্রবেশ করলে একটি ইমপ্লিসিট সেভপয়েন্ট পুশ করা হয়; ক্যাচ করার পর শুধু ওই ব্লকের লেখা ও নতুন পেসিমিস্টিক লকগুলো রোলব্যাক করা হয়, লোকাল ভেরিয়েবলগুলো অক্ষত থাকে এবং ট্রানজেকশন পুনরায় ব্যবহারযোগ্য হয়ে ওঠে (`25P02`-এ পৌঁছায় না), সঙ্গে `GET STACKED DIAGNOSTICS`-এ তথ্য পূরণ করা হয়।
- ট্রানজেকশন নিয়ন্ত্রণ: শুধু টপ-লেভেলের নন-অ্যাটমিক `CALL procedure()`-ই `COMMIT`/`ROLLBACK` অনুমোদন করে; এক্সপ্লিসিট ট্রানজেকশন, সাধারণ ফাংশন, ট্রিগার এবং `EXCEPTION` ব্লকের ভেতরে `2D000` রিটার্ন করা হয়। `COMMIT`-এর সীমা পেরিয়ে থাকা `FOR rec IN SELECT` কার্সর লুপে প্রবেশের সময়ই ম্যাটেরিয়ালাইজ হয়ে যায়।
- `LANGUAGE sql` ইনলাইন বিশ্লেষণ: `InlineEligibility` ভোলাটিলিটি, পুনরাবৃত্তিমূলক ইভ্যালুয়েশন, `STRICT`-এর সঙ্গে সামঞ্জস্য, `SECURITY DEFINER`, ফাংশন-লেভেলের `SET` এবং রিকার্সিভ কল-লুপ পরীক্ষা করে।

## সিমান্টিক্স

- `DECLARE ... CONSTANT`-এ অবশ্যই প্রাথমিক মান থাকতে হবে; কনস্ট্যান্টে মান নির্দিষ্ট করার চেষ্টা কম্পাইল সময়েই প্রত্যাখ্যান হয়; `NOT NULL` ভেরিয়েবলে `NULL` লিখলে `22004` ত্রুটি দেওয়া হয়।
- `GET CURRENT DIAGNOSTICS` শুধু `ROW_COUNT` গ্রহণ করে; `GET STACKED DIAGNOSTICS` এক্সেপশন-সংক্রান্ত ফিল্ড গ্রহণ করে, তবে সক্রিয় প্রসেসর না থাকলে `0Z002` ত্রুটি দেয়।
- `AND` / `OR` SQL-এর তিন-মানযুক্ত লজিক অনুসারে শর্ট-সার্কিট করে; ফলে `false AND expr` হলে `expr` ইভ্যালুয়েট করা হয় না।
- ব্লকে প্রবেশের সময় ওই ব্লকে ঘোষিত স্লটগুলো রিসেট হয়; লুপের ভেতরের `DECLARE` ব্লক প্রতি ইটারেশনেই শূন্য ভেরিয়েবলসহ শুরু হয়।
- `END` ট্যাগ অবশ্যই ব্লক বা লুপের ট্যাগের সঙ্গে মিলতে হবে, আর নেস্টেড ব্লক অবশ্যই সেমিকলন দিয়ে শেষ হতে হবে।
- `OUT` প্যারামিটারসহ `RETURNS SETOF record` ফাংশন `RETURN NEXT;` ব্যবহার করে রো রিটার্ন করে; `OUT` প্যারামিটারসহ স্কেলার ফাংশন নির্বাহ শেষ হলে আউটপুট রো রিটার্ন করে।

## নকশা

`PlSqlHost` হলো শূন্য-ওভারহেডের `!Send` ট্রেইট; কলার পক্ষ থেকে একই কোরের ভেতর স্ট্যাটিক ডিসপ্যাচের মাধ্যমে এটি পাঠানো হয়। ইন্টারপ্রেটার শুধু SQL টেক্সট ও প্যারামিটার হোস্টকে দেয়; এক্সপ্রেশনের ফাংশন কল ও টাইপ কনভার্শনও হোস্টের মাধ্যমেই সম্পন্ন হয়, তাই এখানে ডিরেক্টরি বা টাইপ I/O-এর ওপর নির্ভরতা নেই।

`LoweredRoutine` হলো কম্পাইলের ফলাফলকে `anydb_sql_vm`-এ নেমে আনা একটি ফ্রিজড এন্ট্রি: এতে রুটিনের নাম এবং শেয়ার্ড ভার্চুয়াল মেশিনের এন্ট্রি ব্লক সংরক্ষিত থাকে, আর `run` PostgreSQL-এর এক্সপ্রেশন সিমান্টিক্স অনুসারে কল-কোরে নির্বাহ করে। কম্পাইলড রিপ্রেজেন্টেশন ভবিষ্যতে আরও বিকশিত হতে পারে; কলার পক্ষ শুধু এই একটি সিগনেচারের ওপর নির্ভর করে।

`EXCEPTION`-এর সেভপয়েন্টের গভীরতা `PlSqlHost::savepoint_depth`-এর মাধ্যমে প্রকাশ করা হয়; গভীরতা শূন্যের বেশি হলে `TableStore` অপটিমিস্টিক `kv_flush` স্থগিত রাখে, যাতে ইতিমধ্যে ডিস্কে লেখা কি-গুলো স্থানীয়ভাবে পপ করা যায় না—এমন পরিস্থিতি এড়ানো যায়।

ফাংশন ক্যাশ OID বা সোর্স-টেক্সট হ্যাশ অনুসারে ইনডেক্স করা হয় এবং ইন-প্লেস লিংকড লিস্ট ব্যবহার করে LRU বজায় রাখা হয়; অনুসন্ধান, প্রাধান্য বৃদ্ধি ও ইভিকশন—সবই `O(1)`।
