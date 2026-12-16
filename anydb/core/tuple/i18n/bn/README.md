# anydb_tuple

পোস্টগ্রেসকিউল মান এবং TiKV 9 স্টোরেজ ফরম্যাটের মধ্যে এনকোডিং/ডিকোডিং স্তর: রো ফরম্যাট v2, তুলনীয় Datum, `VectorFloat32` এবং আপেক্ষিক লজিক্যাল কী।

স্থানীয় এক্সিকিউশন ইঞ্জিন, TiKV রো স্টোরেজ এবং কোপ্রোসেসর DAG—সবই এই স্তরটি ভাগ করে নেয়, যা লেখা ও পড়ার মধ্যে বাইট-দর-বাইট সামঞ্জস্য নিশ্চিত করে। কীগুলো সব সময় আপেক্ষিক লজিক্যাল কী; `x{keyspace}` প্রিফিক্স কেবল `kv/tikv` দ্বারাই সংযোজিত বা অপসারণ করা হয়।

## ব্যবহার

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // রো মানগুলো কম্প্যাক্ট v2 পেলোড ব্যবহার করে; NULL কলামে শুধু কলাম ID রেকর্ড করা হয়।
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

  // TiKV-এর মতোই ডিসট্যান্স কর্নেলগুলো f32-এ সঞ্চিত হয়।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // তুলনীয় Datum: সাইন বিটটি উল্টানো হয়; ফ্লোটিং-পয়েন্ট NaN-কে পজেটিভ ইনফিনিটির ঊর্ধ্বে সর্ট করার জন্য নর্মালাইজ করা হয়।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ইন্টারফেস

### রো ফরম্যাট v2

- `RowColumn`: একটি কলামের ID এবং কম্প্যাক্ট পেলোড; `None` অর্থাৎ NULL।
- `encode_row`: ছোট রোগুলো `u8`/`u16_le` ব্যবহার করে; কোনো কলাম ID 255-এর বেশি হলে বা পেলোড 65535 বাইট অতিক্রম করলে এটি স্বয়ংক্রিয়ভাবে বড়-রোর `u32_le`-তে সুইচ করে।
- `encode_row_with_checksum_stream`: নর্মালাইজড কলাম মানগুলো আরোহী কলাম-ID ক্রমে একটি স্ট্রিমিং CRC32-এ লেখে, 5 বা 9 বাইটের ট্রেইলার সংযোজন করে এবং পুরো প্রক্রিয়ায় কোনো মধ্যবর্তী বাফার বরাদ্দ করে না।
- `RowV2`: পার্স করার পর কলাম ID অনুযায়ী বাইনারি সার্চ করে; `get` এবং `is_null` অন্য কলামগুলো ডিজিরিয়ালাইজ করে না। `verify_checksum_stream` স্ট্রিমিং পদ্ধতিতে চেকসাম পুনর্গণনা করে এবং সেটিকে ট্রেইলারের সঙ্গে তুলনা করে।

### তুলনীয় Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`: যথাক্রমে তুলনীয় কী এনকোডিং এবং কম্প্যাক্ট ভ্যালু এনকোডিং তৈরি করে; `encode_key_li` একাধিক মান পরপর এনকোড করে।
- তুলনাযোগ্য কী এনকোডিং প্রথমে `-0.0`-কে `+0.0`-তে মানক করে, তারপর সব `NaN` (ঋণাত্মক NaN সহ) ক্যানেনিক্যাল পজিটিভ `NaN`-এ রূপান্তর করে, এবং সর্বশেষে সাইন বিট উল্টে দেয়; ফলস্বরূপ `NaN` ধনাত্মক অসীমের চেয়ে বড় এবং নিজেদের সমান হিসেবে তুলনা করে। ভ্যালু এনকোডিং `-0.0`-এর সাইন এবং মূল NaN পেইলোড সংরক্ষণ করে, যা TiKV-এর সাথে বাইট-সম-বাইট সামঞ্জস্য নিশ্চিত করে।
- `COMPACT_BYTES`-এর দৈর্ঘ্য TiKV-এর সাইনযুক্ত জিগ-জ্যাগ ভ্যারিইন্ট ব্যবহার করে, অনাসাইনযুক্ত ভ্যারিইন্ট নয়।

### ভেক্টর

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` মাত্রা, তারপর একটানা `f32_le` মান; একটি খালি ভেক্টর হলো `[0, 0, 0, 0]`।
- নির্মাণ এবং ডিকোডিং কঠোরভাবে `NaN` এবং ধনাত্মক/ঋণাত্মক অসীমকে প্রত্যাখ্যান করে।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV-এর মতোই `f32`-এ সঞ্চিত হয়।
- `l2_norm`: pgvector-এর মতোই `f64`-এ সঞ্চিত হয়।
- `cosine_distance`: শূন্য ভেক্টরের ক্ষেত্রে `NaN` ফেরত দেয়।

### লজিক্যাল কী

- `encode_i64` / `decode_i64`: বিগ-এন্ডিয়ান পূর্ণসংখ্যা, যেখানে সর্বাধিক তাৎপর্যপূর্ণ সাইন বিটটি উল্টানো হয়েছে।
- রো কী: `b't' || encode_i64(table_id) || b"_r" || handle`।
- ইনডেক্স কী: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, এনকোড করা হয়েছে `tail_len | 125 | 1 | 127 | u16_be(length) | handle` হিসেবে; দৈর্ঘ্য 9 বাইট বা তার কম হলে TiKV এটিকে পুরনো এনকোডিং হিসেবে ভুলভাবে পড়তে পারে, তাই অতিরিক্ত সংক্ষিপ্ত হ্যান্ডল প্রত্যাখ্যান করা হয়।
- `encode_scope_datum`: মোড A-তে, `_scope_id` এনকোড করা হয় `[0x04, u64_be(scope_id)]` হিসেবে; `scope_range` / `scope_index_range` সেই স্কোপের জন্য অর্ধ-খোলা ব্যবধান দেয়, যার উপরি সীমা `u64::MAX` হিসেবে `[0x05]` এনকোড করা হয়।
- `encode_memcmp` / `decode_memcmp`: TiKV-এর ইন-মেমোরি তুলনাযোগ্য স্ট্রিং, 8-বাইট ব্লকে গ্রুপ করা, শূন্য দিয়ে প্যাড করা, এবং শেষে `0xFF - pad_bytes` মার্কার।
