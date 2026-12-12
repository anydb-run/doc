# anydb_tuple

PostgreSQL মান ও TiKV 9 স্টোরেজ ফরম্যাটের মধ্যকার এনকোডিং-ডিকোডিং স্তর: Row Format v2, তুলনাযোগ্য Datum, `VectorFloat32` এবং আপেক্ষিক লজিক্যাল কী।

লোকাল এক্সিকিউশন ইঞ্জিন, TiKV রো স্টোরেজ এবং Coprocessor DAG এই স্তরটিই ভাগ করে নেয়, যাতে লেখা ও পড়ার প্রতিটি বাইট একই থাকে। সব কীই আপেক্ষিক লজিক্যাল কী; `x{keyspace}` প্রিফিক্স শুধু `kv/tikv` থেকেই সন্নিবেশিত বা অপসারণ করা হয়।

## ব্যবহার

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // রো মান কম্প্যাক্ট v2 পেলোড ব্যবহার করে; NULL কলামে শুধু কলাম ID রেকর্ড করা হয়।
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

  // দূরত্ব TiKV-এর মতোই f32 ব্যবহার করে যোগ করে গণনা করা হয়।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // তুলনাযোগ্য Datum: চিহ্নবিট উল্টানো হয় এবং ফ্লোট NaN-কে নর্মালাইজ করার পর পজিটিভ ইনফিনিটির ওপরে রাখা হয়।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ইন্টারফেস

### রো ফরম্যাট v2

- `RowColumn`: একটি কলামের কলাম ID ও কম্প্যাক্ট পেলোড; `None` মানে NULL।
- `encode_row`: ছোট রোতে `u8`/`u16_le` ব্যবহার করা হয়; কলাম ID 255-এর বেশি হলে বা পেলোড 65535 বাইটের বেশি হলে স্বয়ংক্রিয়ভাবে বড় রোর `u32_le`-তে সুইচ করে।
- `encode_row_with_checksum_stream`: কলাম ID-এর আরোহী ক্রমে নর্মালাইজড কলাম মানগুলো স্ট্রিমিং CRC32-এ লেখে, তারপর 5 বা 9 বাইটের টেইল যোগ করে; পুরো প্রক্রিয়ায় কোনো মধ্যবর্তী বাফার বরাদ্দ করা হয় না।
- `RowV2`: পার্স করার পর কলাম ID অনুযায়ী বাইনারি সার্চ করে; `get` ও `is_null` অন্য কলামগুলো ডিকোড করে না। `verify_checksum_stream` স্ট্রিমিংভাবে চেকসাম পুনর্গণনা করে টেইলের সঙ্গে তুলনা করে।

### তুলনাযোগ্য Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`: যথাক্রমে তুলনাযোগ্য কী এনকোডিং ও কম্প্যাক্ট মান এনকোডিং তৈরি করে; `encode_key_li` একটানা একাধিক মান এনকোড করে।
- তুলনাযোগ্য কী এনকোডিং প্রথমে `-0.0`-কে `+0.0`-এ নর্মালাইজ করে, তারপর সব `NaN` (নেগেটিভ NaN-সহ)কে পজিটিভ স্ট্যান্ডার্ড `NaN`-এ নর্মালাইজ করে, শেষে চিহ্নবিট উল্টায়; ফলে `NaN` পজিটিভ ইনফিনিটির চেয়ে বড় এবং নিজের সমান। মান এনকোডিং `-0.0`-এর চিহ্ন ও মূল NaN পেলোড বজায় রাখে, যা TiKV-এর সঙ্গে বাইট-সম্মত।
- `COMPACT_BYTES`-এর দৈর্ঘ্যে TiKV-এর সাইনড zig-zag varint ব্যবহার করা হয়, আনসাইনড varint নয়।

### ভেক্টর

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ডাইমেনশনের পরপর `f32_le` মান; শূন্য ভেক্টর হলে `[0, 0, 0, 0]`।
- নির্মাণ ও ডিকোডিংয়ে `NaN` এবং পজিটিভ/নেগেটিভ ইনফিনিটি কঠোরভাবে নিষিদ্ধ।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV-এর মতোই `f32` ব্যবহার করে যোগ করে গণনা করা হয়।
- `l2_norm`: pgvector-এর মতোই `f64` ব্যবহার করে যোগ করে গণনা করা হয়।
- `cosine_distance`: শূন্য ভেক্টরের ক্ষেত্রে `NaN` ফেরত দেয়।

### লজিক্যাল কী

- `encode_i64` / `decode_i64`: সর্বোচ্চ চিহ্নবিট উল্টানো বড়-এন্ডিয়ান পূর্ণসংখ্যা।
- রো কী: `b't' || encode_i64(table_id) || b"_r" || handle`।
- ইনডেক্স কী: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || কলাম মান || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(দৈর্ঘ্য) | handle`; দৈর্ঘ্য 9 বাইটের কম হলে TiKV এটিকে পুরানো এনকোডিং হিসেবে ভুলভাবে পড়তে পারে, তাই অতি সংক্ষিপ্ত handle নিষিদ্ধ।
- `encode_scope_datum`: Mode A-এর `_scope_id` এনকোড করা হয় `[0x04, u64_be(scope_id)]` হিসেবে; `scope_range` / `scope_index_range` ওই scope-এর অর্ধ-খোলা পরিসর নির্দেশ করে, আর `u64::MAX`-এর উপরসীমা হলো `[0x05]`।
- `encode_memcmp` / `decode_memcmp`: TiKV-এর মেমোরিতে তুলনাযোগ্য স্ট্রিং; প্রতি 8 বাইটের একটি গ্রুপে শূন্য পূরণ করে `0xFF - পূরণকৃত বাইটের সংখ্যা` মার্কার লেখা হয়।
