# anydb_partition

anydb-ৰ ঘোষণামূলক পাৰ্টিচন স্তৰ।

`RANGE`, `LIST`, `HASH` আৰু বহুস্তৰীয় উপ-পাৰ্টিচনে এটা পাৰ্টিচন ডাইৰেক্টৰি ভাগ কৰি ব্যৱহাৰ কৰে। প্ৰতিটো পাৰ্টিচনৰ স্বতন্ত্ৰ `phys_table_id` থাকে; `DROP PARTITION`-এ কেৱল এটা ভৌতিক পৰিসৰ ধ্বংস কৰিলেই হয়, সেয়ে সময় পুৰণি ৰেখাৰ সংখ্যাৰ ওপৰত নিৰ্ভৰ নকৰে।

পাৰ্টিচন কাটিংয়ে TiKV-ত এতিয়াও বাস্তৱায়িত নোহোৱা `TypePartitionTableScan`-ৰ ওপৰত নিৰ্ভৰ নকৰে: প্লেনাৰে প্ৰথমে প্ৰেডিকেট অনুসৰি কাটিং কৰে, তাৰ পিছত লক্ষ্য কৰা পাৰ্টিচনসমূহক সীমাবদ্ধ সমকালীনতাৰ `Append` হিচাপে সম্প্ৰসাৰিত কৰে। ৰেঞ্জ ৰাউটিং হৈছে সুচাৰু সীমাৰ ওপৰত দ্বিভাজন অনুসন্ধান, লিষ্ট ৰাউটিং হৈছে এবাৰ নৰ্মেলাইজ কৰা টুপল অনুসন্ধান, আৰু হেছ ৰাউটিং হৈছে এবাৰ মডিউলো অনুসন্ধান।

পাৰ্টিচন-অতিক্ৰমী `UPDATE`-ত উৎস আৰু লক্ষ্য ভৌতিক টেবুল ভিন্ন হ’লে এক-পৰ্যায়ীয় জমা বন্ধ কৰা হয় আৰু সকলোকে এটা Percolator লেনদেনৰ জৰিয়তে সম্পন্ন কৰা হয়। মেটেৰিয়েলাইজড ভিউৰ পুনৰ্নৱীকৰণ আৰু CDC-ৰ বৃদ্ধিশীল ৰক্ষণাবেক্ষণৰ বাবে `anydb_ddl` চাওক।

## ব্যৱহাৰ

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
  // এটা পাৰ্টিচন লক্ষ্য কৰিলে কেৱল এবাৰ স্কেন পঠিয়ায়; দশ হাজাৰতকৈও অধিক পাৰ্টিচন লক্ষ্য কৰিলেও উইণ্ড’ৰ ব্যয় বাজেট অতিক্ৰম নকৰে।
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## ইণ্টাৰফেচ

### পাৰ্টিচন ডাইৰেক্টৰি

- `SchemeCfg`, `PartitionScheme::new`: পাৰ্টিচন কী, নীতি আৰু ৰুট টেবুলৰ পৰিচয় ঘোষণা কৰে; নিৰ্মাণৰ সময়ত সীমাৰ প্ৰস্থ, ধৰণ আৰু অতিৰিক্ত হোৱা অংশ পৰীক্ষা কৰে।
- `PartitionMeta`: পাৰ্টিচনৰ নাম, লজিকেল টেবুল নম্বৰ, ভৌতিক টেবুল নম্বৰ, বৈকল্পিক `TierPolicy` অৱৰোহণ আৰু জীৱনচক্ৰৰ অৱস্থা।
- `PartitionDirectory::route`: প্ৰতিটো স্তৰৰ পাৰ্টিচন কী অনুসৰি লিফ পাৰ্টিচনলৈ ৰাউট কৰে; `INSERT`/`UPDATE`-ত ব্যৱহাৰ কৰা হয়।
- `PartitionDirectory::prune`: `PartPred` অনুসৰি কাটিং কৰি ৰেঞ্জৰ ক্ৰমত সজোৱা লিফ তালিকা ঘূৰাই দিয়ে; `Detached` পাৰ্টিচন স্বয়ংক্ৰিয়ভাৱে বাদ দিয়া হয়।
- `PartitionDirectory::attach`, `create_default`: নতুন পাৰ্টিচন যোগ কৰাৰ আগতে `DEFAULT` পাৰ্টিচনৰ বিদ্যমান ৰেখাসমূহ স্কেন কৰে; নতুন সীমা বা স্পষ্টভাৱে নিৰ্দিষ্ট পাৰ্টিচনত লক্ষ্য কৰিলে প্ৰত্যাখ্যান কৰে।
- `PartitionDirectory::set_tier_policy`: পাৰ্টিচন অনুসৰি টেবুল-স্তৰীয় নীতি অৱৰোহণ কৰে; `Hash` পাৰ্টিচনে ৰেঞ্জ-ভিত্তিক স্বয়ংক্ৰিয় স্তৰীকৰণ প্ৰত্যাখ্যান কৰে।
- `begin_detach`, `poll_detach`, `drop_partition`: দুই-পৰ্যায়ীয় বিচ্ছেদন; প্ৰথমে নতুন লেখা প্ৰত্যাখ্যান কৰি সেই পাৰ্টিচন আৰু তাৰ উপবৃক্ষৰ প্ৰতিটো লিফ ভৌতিক টেবুলৰ পুৰণি লেনদেন শেষ হোৱালৈ অপেক্ষা কৰে, তাৰ পিছত এই ভৌতিক টেবুলসমূহ ধ্বংস কৰে; ব্যৰ্থ হ’লে পুনৰবাৰ কল কৰিব পাৰি।
- `PartitionDirectory::publication_identity`: `publish_via_partition_root` সত্য হ’লে লজিকেল টেবুল নম্বৰৰ বাবে ৰুট টেবুল লোৱা হয়; ভৌতিক টেবুল নম্বৰ সদায় লিফ পাৰ্টিচনলৈই নিৰ্দেশ কৰে।

### ফেনআউট আৰু ক্ৰমবদ্ধ প্ৰাৰম্ভিক বিৰতি

- `FanoutBudget`: `kv/flow`-ৰ আত্মসময়োজিত উইণ্ড’ক পৰিৱেষ্টন কৰে; `max_in_flight`-এ এটা উইণ্ড’ৰ সমকালীন কাৰ্যৰ সৰ্বোচ্চ সীমা নিৰ্ধাৰণ কৰে।
- `AppendPlan::execute`: উইণ্ড’ অনুসৰি স্কেন জমা দিয়ে; হোষ্টে উইণ্ড’ৰ ভিতৰত সমকালীনভাৱে নিৰ্বাহ কৰে। পাৰ্টিচনৰ সংখ্যাৰ সৈতে উইণ্ড’ৰ সংখ্যা ৰৈখিকভাৱে বৃদ্ধি পায়, কিন্তু একে সময়তে চলি থকা স্কেনৰ সংখ্যা সীমাবদ্ধ থাকে।
- `AppendPlan::execute_stream`: প্ৰতিটো পৃষ্ঠা সম্পূৰ্ণ হোৱাৰ লগে লগে তাৰে কলাৰক প্ৰেৰণ কৰে আৰু পুৰণি পাৰ্টিচন ৰেখা সংৰক্ষণ নকৰে; কলবেকে `ControlFlow::Break` ঘূৰাই দিলে তৎক্ষণাৎ বন্ধ হয়, পৰৱৰ্তী পাৰ্টিচন স্কেন নকৰে, আৰু প্ৰতিটো উইণ্ড’ আৰম্ভ হোৱাৰ সময়ত বাক্যৰ বাজেট পৰীক্ষা কৰে।
- `OrderedAppendPlan`: যদি `ORDER BY`-এ সম্পূৰ্ণ ৰেঞ্জ পাৰ্টিচন কীৰেৰে আৰম্ভ হয় আৰু কোনো অৱশিষ্ট ফিল্টাৰ প্ৰেডিকেট নাথাকে, তেন্তে পাৰ্টিচনৰ ক্ৰম অনুসৰি স্কেন কৰি আগতেই সমাপ্ত কৰে; ডিফল্ট পাৰ্টিচন, ৰেঞ্জ-বহিৰ্ভূত নীতি বা অসংৰেখিত সৰ্টিং থাকিলে স্বয়ংক্ৰিয়ভাৱে সাধাৰণ `Append`-লৈ উভতি যায়। চুটি পৃষ্ঠাৰ ব্যৱহাৰ সম্পূৰ্ণ নোহোৱাকৈ থাকিলে ইয়াক হোষ্টৰ চুক্তিভংগ বুলি গণ্য কৰা হয়।

### পাৰ্টিচন-অতিক্ৰমী ৰেখা স্থানান্তৰ

- `MovePlan`: উৎস/লক্ষ্য পথ, দুই স্তৰৰ পাৰ্টিচন কী, পুৰণি ৰেখা আৰু নতুন ৰেখা তথা তাৰ সূচকীয় আইটেম, আৰু পুনৰ পৰীক্ষা কৰিবলগীয়া অনন্যতা-সীমাবদ্ধতা।
- `move_row`: পুৰণি ৰেখাটো লক কৰি তাৰ মান প্লেনত থকা পুৰণি ৰেখাৰ সৈতে একে বুলি পৰীক্ষা কৰে; পুৰণি ৰেখা আৰু সূচকীয় আইটেম আঁতৰায়; লক্ষ্যৰ সীমা আৰু অনন্যতা-সীমাবদ্ধতা পৰীক্ষা কৰে; নতুন ৰেখা আৰু সূচকীয় আইটেম সন্নিৱিষ্ট কৰে; PostgreSQL-ৰ ক্ৰম অনুসৰি `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` আৰু `RETURNING` ট্ৰিগাৰ সক্ৰিয় কৰে; `BEFORE UPDATE` ইভেণ্টত OLD আৰু NEW—দুয়োটা মান একেলগে প্ৰেৰণ কৰা হয়। লক কৰা মান অমিল হ’লে `40001` ঘূৰাই দিয়ে, যাতে সমকালীনভাৱে সংশোধন কৰা ৰেখা স্থানান্তৰ নকৰা হয়।
- উৎস আৰু লক্ষ্য ভৌতিক টেবুল ভিন্ন হ’লে `MoveTxnReq::forbid_one_pc` সদায় সত্য থাকে; বেকএণ্ডে তথাপিও এক-পৰ্যায়ীয় জমাৰ সময়ত ত্ৰুটি ঘূৰাই দিয়ে।
- `MoveHost`: লেনদেনৰ ভিতৰত লক কৰা, ৰেখা আৰু সূচকীয় আইটেম পঢ়া-লিখা, অনন্যতা অনুসন্ধান আৰু ট্ৰিগাৰ নিৰ্বাহ কৰা `!Send` হোষ্ট।
