# anydb_tuple

PostgreSQL-এর মান এবং TiKV 9-এর স্টোরেজ ফরম্যাটের (রো ফরম্যাট v2, Comparable Datum, `VectorFloat32` এবং আপেক্ষিক লজিক্যাল কী) মধ্যে এনকোডিং/ডিকোডিং স্তর।

লোকাল এক্সিকিউশন ইঞ্জিন, TiKV রো স্টোরেজ এবং Coprocessor DAG—তিনটিই এই স্তরটি শেয়ার করে, ফলে লেখা ও পড়ার বাইট-স্তরের সামঞ্জস্য নিশ্চিত হয়। কী সর্বদা আপেক্ষিক লজিক্যাল কী; `x{keyspace}` প্রিফিক্স কেবল `kv/tikv` দ্বারাই সন্নিবেশিত বা অপসারণ করা হয়।

## ব্যবহার

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // রো মানে সংকুচিত v2 পেলোড ব্যবহার করা হয়; NULL কলামে শুধুমাত্র কলাম ID রেকর্ড করা হয়।
  let id = 7_i64.to_le_bytes();
  let text = b"hello";
  let row = encode_row(&[
    RowColumn::new(1, Some(&id)),
    RowColumn::new(2, Some(text)),
    RowColumn::new(3, None),
  ])?;
  let parsed = RowV2::parse(&row)?;
  assert_eq!(parsed.get(2)?, Some(text.as_slice()));
  assert_eq!(parsed.get(3)?, None);
  assert!(parsed.is_null(3));
  assert!(!parsed.is_null(4));

  // দূরত্ব নিউক্লিয়াস f32-এ যোগ করে, TiKV-এর সঙ্গে সামঞ্জস্য রেখে।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: চিহ্ন বিটটি বিপরীত করা হয়; ফ্লোট NaN-গুলোকে স্বাভাবিক করে ধনাত্মক অসীমের ঊর্ধ্বে সাজানো হয়।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ইন্টারফেস

### রো ফরম্যাট v2

- `RowColumn`: কলামের ID এবং সংকুচিত পেলোড; `None` মানে NULL।
- `encode_row`: ছোট রোতে `u8`/`u16_le` ব্যবহার করা হয়; কলাম ID 255 ছাড়ালে বা পেলোড 65535 বাইট ছাড়ালে স্বয়ংক্রিয়ভাবে বড় রো ফরম্যাট `u32_le`-তে সুইচ করা হয়।
- `encode_row_with_checksum_stream`: কলাম ID-এর আরোহী ক্রমে স্বাভাবিকীকৃত কলাম মানগুলো স্ট্রিমিং CRC32-এ লেখা হয়, তারপর 5 বা 9 বাইটের টেইল যোগ করা হয়; পুরো প্রক্রিয়ায় কোনো মধ্যবর্তী বাফার বরাদ্দ হয় না।
- `RowV2`: পার্স করার পর কলাম ID অনুযায়ী বাইনারি সার্চ করা হয়; `get` এবং `is_null` অন্য কলামগুলো ডিসিওরিয়েলাইজ করে না। `verify_checksum_stream` স্ট্রিমিং পদ্ধতিতে চেকসাম পুনর্গণনা করে এবং সেটিকে টেইলের চেকসামের সঙ্গে তুলনা করে।

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`: যথাক্রমে তুলনাযোগ্য কী এনকোডিং এবং সংকুচিত মান এনকোডিং তৈরি করে; `encode_key_li` একটানা একাধিক মান এনকোড করতে পারে।
- তুলনাযোগ্য কী এনকোডিং প্রথমে `-0.0`-কে `+0.0`-এ স্বাভাবিক করে, তারপর সব `NaN` (ঋণাত্মক NaN-সহ) কে স্ট্যান্ডার্ড ধনাত্মক `NaN`-এ স্বাভাবিক করে, শেষে চিহ্ন বিটটি বিপরীত করে; ফলে `NaN` ধনাত্মক অসীমের চেয়ে বড় এবং নিজের সমান। মান এনকোডিং `-0.0`-এর চিহ্ন এবং মূল NaN পেলোড বজায় রাখে, যাতে TiKV-এর সঙ্গে বাইট-দর-বাইট সামঞ্জস্য নিশ্চিত হয়।
- `COMPACT_BYTES`-এর দৈর্ঘ্যে TiKV-এর সাইনড জিগ-জ্যাগ ভ্যারিয়েন্ট-লেন্থ ইন্টিজার ব্যবহার করা হয়, আনসাইনড ভ্যারিয়েন্ট-লেন্থ ইন্টিজার নয়।

### ভেক্টর

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ডাইমেনশনের পরপর একটানা `f32_le` মান নিয়ে গঠিত; শূন্য ভেক্টর হলো `[0, 0, 0, 0]`।
- নির্মাণ ও ডিকোডিংয়ের সময় `NaN` এবং ধনাত্মক/ঋণাত্মক অসীম কঠোরভাবে প্রত্যাখ্যান করা হয়।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV-এর সঙ্গে সামঞ্জস্য রেখে `f32`-এ যোগ করা হয়।
- `l2_norm`: pgvector-এর সঙ্গে সামঞ্জস্য রেখে `f64`-এ যোগ করা হয়।
- `cosine_distance`: শূন্য ভেক্টরের ক্ষেত্রে `NaN` ফেরত দেয়।

### লজিক্যাল কী

- `encode_i64` / `decode_i64`: বিগ-এন্ডিয়ান পূর্ণসংখ্যা, যেখানে MSB চিহ্ন বিটটি বিপরীত করা হয়।
- রো কী: `b't' || encode_i64(table_id) || b"_r" || handle`।
- ইনডেক্স কী: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, এনকোড করা হয় `tail_len | 125 | 1 | 127 | u16_be(length) | handle`-এর মতো; দৈর্ঘ্য 9 বাইট বা তার কম হলে TiKV এটিকে পুরোনো সংস্করণের এনকোডিং হিসেবে ভুলভাবে পড়তে পারে, তাই অতিরিক্ত ছোট হ্যান্ডল প্রত্যাখ্যান করা হয়।
- `encode_memcmp` / `decode_memcmp`: TiKV-এর মেমোরি-তুলনাযোগ্য স্ট্রিং; 8 বাইটের ব্লকে ভাগ করা হয়, অপর্যাপ্ত অংশ শূন্য দিয়ে পূরণ করা হয়, তারপর `0xFF - pad_bytes` ট্যাগ যোগ করা হয়।
