# anydb_partition

anydb-এর ঘোষণামূলক পার্টিশন স্তর।

`RANGE`, `LIST`, `HASH` এবং মাল্টি-লেয়ার সাব-পার্টিশন একই পার্টিশন ডিরেক্টরি ভাগ করে। প্রতিটি পার্টিশনের স্বতন্ত্র `phys_table_id` থাকে; `DROP PARTITION`-এ একটি ফিজিক্যাল ইন্টারভাল ধ্বংস করাই যথেষ্ট, সময়ের খরচ ইতিহাসের সারি সংখ্যার সাথে সম্পর্কিত নয়।

পার্টিশন প্রুনিং TiKV-এ এখনো বাস্তবায়িত নয় এমন `TypePartitionTableScan`-এর উপর নির্ভর করে না: প্ল্যানার আগে পূর্বাবলোকন অনুযায়ী প্রুন করে, তারপর হিট করা পার্টিশনগুলোকে সীমিত সমান্তরাল `Append`-এ বিস্তৃত করে। রেঞ্জ রাউটিং হল ক্রমাঙ্কিত সীমানার দ্বিখণ্ডন অনুসন্ধান, লিস্ট রাউটিং হল একটি নরমাইজড টুপল

ক্রস-পার্টিশন `UPDATE`-এ সোর্স ও টার্গেট ফিজিক্যাল টেবিল ভিন্ন হলে এক-ফেজ কমিট নিষিদ্ধ; সবসময় একটি Percolator লেন্স্যাকশনের মাধ্যমে পরিচালিত হয়। ম্যাটেরিয়ালিজড ভিউ রিফ্রেশন ও CDC ইনক্রিমেন্টাল মেইনটেন্যান্সের জন্য `anydb_ddl` দেখুন।

## ব্যবহার

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // একটি পার্টিশন ম্যাচ করলে একটিমাত্র স্ক্যান পাঠানো হয়; দশ হাজার পার্টিশন ম্যাচ করলেও উইন্ডো বাজেট ছাড়ায় না।
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## ইন্টারফেস

### পার্টিশন ডিরেক্টরি

- `SchemeCfg`, `PartitionScheme::new`: পার্টিশন কী, স্ট্র্যাটেজি এবং রুট টেবিল পরিচয় ঘোষণা করে; তৈরির সময় বাউন্ডারি প্রস্থ, টাইপ ও ওভারল্যাপ যাচাই করা হয়।
- `PartitionMeta`: পার্টিশন নাম, লজিক্যাল টেবিল নম্বর, ফিজিক্যাল টেবিল নম্বর, বিকল্প `TierPolicy` ওভাররাইড এবং লাইফসাইকেল অবস্থা।
- `PartitionDirectory::route`: প্রতিটি স্তরের পার্টিশন কী অনুসারে লিফ পার্টিশনে রাউটিং করে, `INSERT`/`UPDATE`-এর ব্যবহারের জন্য।
- `PartitionDirectory::prune`: `PartPred` অনুসারে প্রুন করে, রেঞ্জ-ক্রম অনুসারে সাজানো লিফ তালিকা ফেরত দেয়; `Detached` পার্টিশন স্বয়ংক্রিয়ভাবে বাদ যায়।
- `PartitionDirectory::attach`, `create_default`: নতুন পার্টিশন যোগ করার আগে `DEFAULT` পার্টিশনের বিদ্যমান সারি স্ক্যান করে, নতুন বাউন্ডারি বা এক্সপ্লিসিট পার্টিশনে মিললে প্রত্যাখ্যান করে।
- `PartitionDirectory::set_tier_policy`: পার্টিশন-ভিত্তিকভাবে টেবিল-স্তরের স্ট্র্যাটেজি ওভাররাইড করে; `Hash` পার্টিশন রেঞ্জ-ভিত্তিক স্বয়ংক্রিয় টায়ারিং প্রত্যাখ্যান করে।
- `begin_detach`, `poll_detach`, `drop_partition`: দ্বি-ধাপের আনডেটাচ; প্রথমে নতুন রাইটিং প্রত্যাখ্যান করে এবং ওই পার্টিশন ও তার সাবট্রি-এর প্রতিটি লিফ ফিজিক্যাল টেবিলের পুরনো লেন্স্যাকশন ড্রেন হওয়া পর্যন্ত অপেক্ষা করে, তারপর এসব ফিজিক্যাল টেবিল ধ্বংস করে; ব্যর্থ হলে পুনরায় কল করা যায়।
- `PartitionDirectory::publication_identity`: `publish_via_partition_root` সত্য হলে লজিক্যাল টেবিল নম্বর রুট টেবিল থেকে নেওয়া হয়, ফিজিক্যাল টেবিল নম্বর সর্বদা লিফ পার্টিশনের দিকে নির্দেশ করে।

### ফ্যানআউট ও ক্রমবিন্দুগত প্রারম্ভিক স্টপ

- `FanoutBudget`: `kv/flow`-এর অ্যাডাপ্টিভ উইন্ডোকে এনক্যাপসুলেট করে, `max_in_flight` একটি উইন্ডোর প্যারালালিজম সর্বোচ্চ নির্ধারণ করে।
- `AppendPlan::execute`: উইন্ডো-ভিত্তিক স্ক্যান সাবমিট করে, হোস্ট উইন্ডোর মধ্যে সমান্তরালভাবে এক্সিকিউট করে, উইন্ডোর সংখ্যা পার্টিশন সংখ্যার সাথে রৈখিকভাবে বাড়ে, একই সময়ে ইন-ফ্লাইট স্ক্যান সংখ্যা সীমিত থাকে।
- `AppendPlan::execute_stream`: প্রতিটি পেজ সম্পন্ন হতেই তা কলারকে কনজিউম করার জন্য হস্তান্তর করে, পুরনো পার্টিশন সারি সংরক্ষণ করে না; কলব্যাক `ControlFlow::Break` ফেরত দিলে তৎক্ষণাৎ বন্ধ হয়, পরবর্তী পার্টিশন আর স্ক্যান করা হয় না, এবং প্রতিটি উইন্ডো শুরুতে স্টেটমেন্ট বাজেট চেক করা হয়।
- `OrderedAppendPlan`: যখন `ORDER BY` পূর্ণ রেঞ্জ পার্টিশন কী দিয়ে শুরু এবং কোনো অবশিষ্ট ফিল্টার প্রেডিকেট নেই, তখন পার্টিশন ক্রম অনুসারে স্ক্যান করে আগাম সমাপ্তি করে; ডিফল্ট পার্টিশন, নন-রেঞ্জ স্ট্র্যাটেজি বা অ-অলাইন্ড সর্টিং স্বয়ংক্রিয়ভাবে সাধারণ `Append`-এ ফেরে। সংক্ষিপ্ত পেজ সম্পূর্ণ কনজিউম না হলে তা হোস্টের চুক্তি লঙ্ঘন হিসেবে গণ্য হয়।

### ক্রস-পার্টিশন রো মুভ

- `MovePlan`: সোর্স/টার্গেট পাস, দুই স্তরের পার্টিশন কী, পুরনো ও নতুন রো এবং তাদের ইনডেক্স আইটেম, পুনরায় যাচাইয়ের প্রয়োজনীয় ইউনিক কনস্ট্রেইনট।
- `move_row`: পুরনো রো লক করে এবং পরীক্ষা করে যে এর মান প্ল্যানের পুরনো রোর সাথে মেলে, পুরনো রো ও ইনডেক্স মুছে দেয়, টার্গেট বাউন্ডারি ও ইউনিক কনস্ট্রেইনট যাচাই করে, নতুন রো ও ইনডেক্স ইনসার্ট করে, PostgreSQL-এর ক্রম অনুসারে `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` এবং `RETURNING` ট্রিগার করে; `BEFORE UPDATE` ইভেন্ট একই সাথে OLD ও NEW মান বহন করে। লকড মান অসংগতি হলে `40001` ফেরত দেয়, যাতে কনকারেন্ট মডিফায়েড রো মুভ না হয়।
- সোর্স ও টার্গেট ফিজিক্যাল টেবিল ভিন্ন হলে `MoveTxnReq::forbid_one_pc` সবসময় সত্য; ব্যাকএন্ড এক-ফেজ কমিটে তবুও এরর ফেরত দেয়।
- `MoveHost`: লেন্স্যাকশনের ভিতরে লকিং, রো ও ইনডেক্স রিড/রাইট, ইউনিকনেস প্রোব, ট্রিগারের `!Send` হোস্ট রোল।
