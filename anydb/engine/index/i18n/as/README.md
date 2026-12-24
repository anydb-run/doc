# anydb_index

anydb-ৰ দ্বিতীয়-স্তৰৰ ইনডেক্স, ক্লাষ্টাৰ্ড ভেল্যু, ভেক্টৰ ইনডেক্স আৰু অনলাইন ব্যাকফিল।

কী-ভেল্যু এনক'ডিং TiKV 9 `IndexScanExecutor`-ৰ সৈতে কঠোৰভাৱে সজা: একমাত্ৰ ক্লাষ্টাৰ্ড ইনডেক্সে `IndexValueForClusteredIndexVersion1` লিখে, সাধাৰণ ইনডেক্সে হ'ণ্ডেলক কীৰ শেষত যোগ কৰে, PostgreSQL-ৰ `NULLS DISTINCT` আৰু `NULLS NOT DISTINCT` দুয়োটাৰে অৰ্থ সুনিৰ্দিষ্ট। আংশিক ইনডেক্স আৰু প্ৰকাশন-ইনডেক্স লিখাৰ আগতে স্থানীয়ভাৱে মূল্যায়ন কৰা হয়, `INCLUDE` কাভাৰেজ কলাম স্থানীয় ভেল্যুত সংৰক্ষিত হয়, `KvScan`-ৰ দ্বাৰা ডিক'ড কৰা হয় আৰু TiKV-লৈ পুছ-ডাউন কৰা নহয়।

ভেক্টৰ ইনডেক্সে KV পৰিসংলগ্ন তালিকা আৰু `VectorFloat32` বায়নাৰী বিন্যাস আগবঢ়ায়, Mode A-ৰ `[0x04, scope]` বিভাজন অনুসৰি, L2, কোচাইন আৰু ডট-প্ৰ'ডাক্ট অনুসন্ধান সমৰ্থন কৰে। অনলাইন ইনডেক্সিং `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` অৱস্থা-যন্ত্ৰ ব্যৱহাৰ কৰে, কেৱল `Public`-ই অপ্টিমাইজাৰৰ বাবে দৃশ্যমান।

## ব্যৱহাৰ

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

  // কী-কলাম, `INCLUDE` কলাম আৰু হ'ণ্ডেললৈ ডিক'ড কৰা, বেছ টেবিললৈ উভতি যোৱাৰ প্ৰয়োজন নাই।
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## ইণ্টাফেছ

### কী আৰু ভেল্যু

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`।
- `Handle`: `Int` স্থিৰ আটকটা বাইট; `Common` (সমগ্ৰ Mode A টেবিলসহ) সংস্কৰণকৃত হেডাৰ `tail_len | 125 | 1 | 127 | u16_be(len)` ব্যৱহাৰ কৰে।
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT` অনুসৰি হ'ণ্ডেল যোগ আৰু ভেল্যু মৰ্কাৰৰ সিদ্ধান্ত লোৱা হয়; `IndexSpec::key_of` কেৱল কী এনক'ড কৰে, মুচোৱা আৰু কাভাৰিঙ ইনডেক্স পুনৰ-ব্যৱহাৰৰ বাবে।
- `IndexSpec`-ক প্ৰথমবাৰ ব্যৱহাৰ কৰিলে শেয়াৰ্ড কী-প্ৰেফিক্স ক'ছ কৰা হয়, তাৰ পাচৰ প্ৰৱেশ আৰু ডিক'ডিংত বিন্যাস পুনৰ পৰীক্ষা নকৰা হয়।
- `IndexSpec::decode`: কী-কলাম, `INCLUDE` কলাম আৰু হ'ণ্ডেল পুনৰুদ্ধাৰ কৰা।
- `supports_tikv_index_pushdown`: `INCLUDE` কলাম থাকিলে `false` লুতিয়া।

### আংশিক ইনডেক্স আৰু প্ৰকাশন-ইনডেক্স

- `ExprPlan`: `compile_expr`-ৰ দ্বাৰা কেটাগলগৰ বাইট পৰা কম্পাইল কৰা, `anydb_expr`-ৰ ফ্ল্যাট IR মূল্যায়ন পুনৰ-ব্যৱহাৰ কৰা।
- `Maintainer::on_update`: প্ৰেডিকেট `false/NULL <-> true`-ৰ মাজত সলনি হ'লে, কেৱল সম্পৰ্কীয় প্ৰৱেশ যোগ বা মুচোৱা হয়।

### ভেক্টৰ ইনডেক্স

- `KvHnsw`: পৰিসংলগ্ন শাৰী, ভেক্টৰ শাৰী, টমেব'ষ্ট'ন শাৰী আৰু মেৰ্জ-ৰ বাটত ৰৈ থকা তালিকাৰ কী-অন্তৰাল, Mode A স্কোপ প্ৰাকৃতিকভাৱে পৃথক।
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: লিখা, মেৰ্জ, টমেব'ষ্ট'ন আৰু অনুসন্ধান; অনুসন্ধানত স্বেজ গ্ৰাফত পৰিসীমাযুক্ত পৰিসংলগ্ন পূৰণ কৰা, সম্পূৰ্ণ ভেক্টৰ স্কেনলৈ নুপৰা।
- `KvHnswIndex::with_logical_prefix`: কলকাৰকাৰীৰ যৌক্তিক প্ৰেফিক্সে SQL ভৌত টেবিল প্ৰেফিক্সৰ ঠাই লে, Valkey Search আদি নন-SQL ইঞ্জিনসকলে স্বাধীন সংগঠন আৰু ৰিক'জৰেছন ডমেইনত একেটা ইমপ্লিমেণ্টেছন শেয়াৰ কৰিবলৈ।
- `KvHnswIndex::with_hnsw_params`: প্ৰথমবাৰ কনফিগৰেচন শাৰী লিখোঁত ব্যৱহাৰ হোৱা `M` আৰু `EF_CONSTRUCTION` নিৰ্দিষ্ট কৰা।
- `UpperLayerCache`: `BoundedLru`-ৰ ওপৰত ভিত্তি কৰা পৰিসংলগ্ন শাৰীৰ ৰিড-অ'নলী কেষ্ট; হিট হ'লে টমেব'ষ্ট'ন শাৰী অতিৰিক্তকৈ পঢ়া নহয়, মেৰ্জে কেৱল সলনি হোৱা কী অ-প্ৰেচ কৰে।

### অনলাইন ব্যাকফিল

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`।
- `Maintainer::on_insert`, `on_delete`, `backfill`: অৱস্থা অনুসৰি লিখা আৰু মুচোৱা ৰক্ষণাবেক্ষণৰ সিদ্ধান্ত লোৱা হয়।
- `write_reorg_batch`: এখন TiKV ট্ৰেন্জেছনত পৰিসীমাযুক্ত পৰিমাণৰ পূৰ্বৱৰ্তী প্ৰৱেশ লিখা; এক-পৰ্যায় কমিটে `one_pc_commit_ts` লুতিয়লে পোনপটীয়াকৈ শেষ কৰা, `Commit` পুনৰ প্ৰেৱৰ্তন নকৰা। দু-পৰ্যায় কমিটে `min_commit_ts` আৰু `tso`-ৰ ভিতৰত বেছি মান লে, কমিট ব্যৰ্থ হ'লে সম্ভৱপৰমায়ীয়ে লা'ক ৰ'লব্যাক কৰা। `NULLS DISTINCT` ডাউনগ্ৰেড প্ৰৱেশলৈ `Assertion::NotExist` যোগ নকৰা, পুনৰাবৰ্তী ব্যাকফিলত একমাত্ৰতা সংঘাত ভুলভাৱে চিনাকি কৰা নহয়।
