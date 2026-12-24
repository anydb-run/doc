# anydb_index

anydb-এর দ্বিতীয়-স্তরের ইন্ডেক্স, ক্লাস্টার্ড ভ্যালু, ভেক্টর ইন্ডেক্স ও অনলাইন ব্যাকফিল।

কি-ভ্যালু এনকোডিং TiKV 9-এর `IndexScanExecutor`-এর সাথে কঠোরভাবে সংরূপ: ইউনিক ক্লাস্টার্ড ইন্ডেক্স `IndexValueForClusteredIndexVersion1`-এ লেখা হয়; সাধারণ ইন্ডেক্স হ্যান্ডলকে কী-এর শেষে যুক্ত করে; PostgreSQL-এর `NULLS DISTINCT` ও `NULLS NOT DISTINCT`—দুটিরই নিশ্চিত অর্থ রয়েছে। আংশিক ইন্ডেক্স ও এক্সপ্রেশন ইন্ডেক্স লেখার আগে স্থানীয়ভাবে মূল্যায়ন করা হয়; `INCLUDE` কভারিং কলাম স্থানীয় ভ্যালুতে সংরক্ষিত, `KvScan` দ্বারা ডিকোড হয় এবং TiKV-তে পুশডাউন করা হয় না।

ভেক্টর ইন্ডেক্স KV অ্যাডজেসেন্সি লিস্ট ও `VectorFloat32` বাইনারি লেআউট প্রদান করে, Mode A-এর `[0x04, scope]` পার্টিশন অনুসারে, L2, কোসাইন ও ডট-প্রোডাক্ট রিট্রিভাল সমর্থন করে। অনলাইন ইন্ডেক্স-নির্মাণে `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` স্টেট মেশিন ব্যবহৃত হয়; শুধুমাত্র `Public` অপ্টিমাইজারের জন্য দৃশ্যমান।

## ব্যবহার

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // কী কলাম, INCLUDE কলাম ও হ্যান্ডলে ডিকোড করা হয়; টেবিল-লুকআপের প্রয়োজন নেই।
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## ইন্টারফেস

### কী ও ভ্যালু

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`।
- `Handle`: `Int` নির্ধারিত আট বাইট; `Common` (সব Mode A টেবিলসহ) ভার্সনাইজড হেড `tail_len | 125 | 1 | 127 | u16_be(len)` ব্যবহার করে।
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT` অনুসারে সিদ্ধান্ত নেওয়া হয় হ্যান্ডল যোগসহ ভ্যালু মার্কার; `IndexSpec::key_of` শুধু কী এনকোড করে, ডিলিট ও কভারিং ইন্ডেক্স পুনর্ব্যবহারের জন্য।
- `IndexSpec` প্রথম ব্যবহৃত শেয়ার্ড কী প্রিফিক্স ক্যাশ করে; পরবর্তী এন্ট্রি ও ডিকোডিং-এ লেআউট পুনরায় যাচাই করা হয় না।
- `IndexSpec::decode`: কী কলাম, `INCLUDE` কলাম ও হ্যান্ডল পুনরুদ্ধার করে।
- `supports_tikv_index_pushdown`: `INCLUDE` কলাম থাকলে `false` ফেরত দেয়।

### আংশিক ইন্ডেক্স ও এক্সপ্রেশন ইন্ডেক্স

- `ExprPlan`: `compile_expr` দ্বারা ডিরেক্টরি থেকে বাইট কম্পাইল করা হয়, `anydb_expr`-এর ফ্ল্যাট IR মূল্যায়ন পুনর্ব্যবহার করে।
- `Maintainer::on_update`: প্রেডিকেট `false/NULL <-> true`-এর মধ্যে পরিবর্তিত হলে শুধু সংশ্লিষ্ট এন্ট্রি যোগ বা বাতিল করা হয়।

### ভেক্টর ইন্ডেক্স

- `KvHnsw`: অ্যাডজেসেন্সি লাইন, ভেক্টর লাইন, টম্বস্টোন লাইন ও পেন্ডিং মার্জ কূ-এর কী-রঞ্জ; Mode A স্কোপ প্রাকৃতিকভাবে বিচ্ছিন্ন।
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: লেখা, মার্জ, টম্বস্টোন ও রিট্রিভাল; রিট্রিভাল বিরল গ্রাফে সীমিত পার্শ্ববর্তী অঞ্চলে পূরণ করে, পূর্ণ ভেক্টর স্ক্যানে অবনত হয় না।
- `KvHnswIndex::with_logical_prefix`: কলারের লজিক্যাল প্রিফিক্স দিয়ে SQL ফিজিক্যাল টেবিল প্রিফিক্স বদলানো হয়, যাতে Valkey Search-এর মতো non-SQL ইঞ্জিন স্বাধীন অর্গানাইজেশন ও রিকলিউশন ডোমেনে একই ইমপ্লিমেন্টেট শেয়ার করতে পারে।
- `KvHnswIndex::with_hnsw_params`: প্রথম কনফিগ লাইন লেখার সময় `M` ও `EF_CONSTRUCTION` নির্ধারণ করে।
- `UpperLayerCache`: `BoundedLru`-ভিত্তিক অ্যাডজেসেন্সি লাইন রিড-অনলি ক্যাশ; হিটে টম্বস্টোন লাইন আলাদা পড়া হয় না, মার্জ শুধু পরিবর্তিত কী-কে ইনভ্যালিড করে।

### অনলাইন ব্যাকফিল

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`।
- `Maintainer::on_insert`, `on_delete`, `backfill`: অবস্থা অনুসারে সিদ্ধান্ত নেওয়া হয় লেখা ও ডিলিট মেইনটেইন হবে কি না।
- `write_reorg_batch`: একটি TiKV ট্রানজ্যাকশনে সীমিত সংখ্যক ইতিহাস-এন্ট্রি লেখা হয়; এক-ফেজ কমিটে `one_pc_commit_ts` ফেরত পেলে সরাসরি শেষ, `Commit` আলাদা পাঠানো হয় না। দ্বি-ফেজ কমিটে `min_commit_ts` ও `tso`-এর মধ্যে বড়টি নেওয়া হয়; কমিট ব্যর্থ হলে লক রোলব্যাকের চেষ্টা করা হয়। `NULLS DISTINCT` ডাউনগ্রেডেড এন্ট্রিতে আর `Assertion::NotExist` যুক্ত করা হয় না, পুনরাবৃত্তি ব্যাকফিলে ইউনিক কনফ্লিক্ট ভুলভাবে ধরা পড়ে না।
