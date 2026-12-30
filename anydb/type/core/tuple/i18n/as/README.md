# anydb_tuple

PostgreSQL মান আৰু TiKV 9 সঞ্চয় ফৰ্মেট (ৰ' ফৰ্মেট v2, Comparable Datum, `VectorFloat32` আৰু আপেক্ষিক লজিকেল কী)ৰ মাজৰ এনকোডিং/ডিকোডিং স্তৰ।

ল'কেল এক্সিকিউচন ইঞ্জিন, TiKV ৰ' সঞ্চয় আৰু Coprocessor DAG—সকলোৱে এই স্তৰটো ভাগ কৰি লয়, যাৰ ফলত লিখন আৰু পঢ়নৰ বাইট-স্তৰৰ সামঞ্জস্য নিশ্চিত হয়। কী সদায় আপেক্ষিক লজিকেল কী হয়; `x{keyspace}` উপসৰ্গ কেৱল `kv/tikv`-এই সন্নিৱিষ্ট বা অপসাৰণ কৰে।

## ব্যৱহাৰ

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ৰ' মানসমূহে সংকুচিত v2 পেল'ড ব্যৱহাৰ কৰে; NULL কলমবোৰত কেৱল কলম ID ৰেকৰ্ড কৰা হয়।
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

  // দূৰত্ব নিউক্লিয়াছত f32-ৰে সঞ্চিত কৰা হয়, TiKV-ৰ সৈতে সামঞ্জস্যপূৰ্ণ।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: চিহ্ন বিট উল্টোৱা হয়; ফ্লোটিং-পইণ্ট NaN-সমূহক ধনাত্মক অসীমৰ ওপৰত সজিবলৈ নৰ্মেলাইজ কৰা হয়।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ইণ্টাৰফেচসমূহ

### ৰ' ফৰ্মেট v2

- `RowColumn`: কলমৰ ID আৰু সংকুচিত পেল'ড; `None`-এ NULL বুজায়।
- `encode_row`：সৰু ৰ'ত `u8`/`u16_le` ব্যৱহাৰ কৰা হয়; কলাম ID 255-তকৈ বেছি হ'লে বা পেল'ড 65535 বাইটতকৈ অধিক হ'লে, স্বয়ংক্ৰিয়ভাৱে ডাঙৰ ৰ' ফৰ্মেট `u32_le`-লৈ সলনি হয়।
- `encode_row_with_checksum_stream`：কলাম ID-ৰ আৰোহী ক্ৰমে স্বাভাৱিকীকৃত কলাম মানসমূহ ষ্ট্ৰীমিং CRC32-ত লিখা হয়, তাৰ পিছত 5 বা 9 বাইটৰ টেইল যোগ কৰা হয়; সম্পূৰ্ণ প্ৰক্ৰিয়াত কোনো মধ্যৱৰ্তী বাফাৰ বণ্টন নকৰা হয়।
- `RowV2`：পাৰ্স কৰাৰ পিছত কলাম ID অনুসৰি বাইনাৰি সন্ধান কৰা হয়; `get` আৰু `is_null`-এ আন কলাম ডিজিৰিয়ালাইজ নকৰে। `verify_checksum_stream`-এ ষ্ট্ৰীমিং পদ্ধতিত চেকছাম পুনৰ গণনা কৰি সেয়াক টেইল চেকছামৰ সৈতে তুলনা কৰে।

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`：ক্ৰমে তুলনাযোগ্য কী এনকোডিং আৰু কম্পেক্ট ভেলু এনকোডিং তৈয়াৰ কৰে; `encode_key_li`-এ একাধিক মান একেৰাহে এনকোড কৰিব পাৰে।
- তুলনাযোগ্য কী এনকোডিং-এ প্ৰথমে `-0.0`-ক `+0.0`-লৈ স্বাভাৱিকীকৰণ কৰে, তাৰ পিছত সকলো `NaN`-ক (ঋণাত্মক NaN-সহ) মানক ধনাত্মক `NaN`-লৈ স্বাভাৱিকীকৰণ কৰে, আৰু শেষত চাইন বিটটো উল্টায়; ফলত `NaN` ধনাত্মক অসীমতকৈ ডাঙৰ আৰু নিজৰ সমান হয়। ভেলু এনকোডিং-এ কিন্তু `-0.0`-ৰ চাইন আৰু মূল NaN পেল'ড সংৰক্ষণ কৰে, যাতে TiKV-ৰ সৈতে বাইট-দৰে-বাইট সামঞ্জস্য বজাই ৰাখিব পাৰি।
- `COMPACT_BYTES`-ত দৈৰ্ঘ্যৰ বাবে অচিহ্নিত ভেৰিয়েবল-লেংথ পূৰ্ণাংকৰ পৰিৱৰ্তে TiKV-ৰ চিহ্নযুক্ত zig-zag ভেৰিয়েবল-লেংথ পূৰ্ণাংক ব্যৱহাৰ কৰা হয়।

### ভেক্টৰসমূহ

- `VectorFloat32` / `VectorFloat32Ref`：এইবোৰ `u32_le` ডাইমেঞ্ছনৰ পিছত একেৰাহে থকা `f32_le` মানসমূহৰে গঠিত; খালী ভেক্টৰটো হ'ল `[0, 0, 0, 0]`।
- নিৰ্মাণ আৰু ডিকোড কৰাৰ সময়ত `NaN` তথা ধনাত্মক/ঋণাত্মক অসীমক কঠোৰভাৱে নাকচ কৰা হয়।
- `l1_distance`、`l2_distance`、`inner_product`、`negative_inner_product`：TiKV-ৰ সৈতে সামঞ্জস্য ৰাখি `f32` ব্যৱহাৰ কৰি সমষ্টি কৰা হয়।
- `l2_norm`：pgvector-ৰ সৈতে সামঞ্জস্য ৰাখি `f64` ব্যৱহাৰ কৰি সমষ্টি কৰা হয়।
- `cosine_distance`：শূন্য ভেক্টৰৰ ক্ষেত্ৰত `NaN` ঘূৰাই দিয়ে।

### তাৰ্কিক কীসমূহ

- `encode_i64` / `decode_i64`：বে-এণ্ডিয়ান পূৰ্ণাংক, আৰু সৰ্বোচ্চ কাৰ্যকৰী চাইন বিটটো উল্টোৱা হৈছে
- ৰ’ কী: `b't' || encode_i64(table_id) || b"_r" || handle`।
- সূচক কী: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, এনকোডিং হ'ল `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; দৈৰ্ঘ্য 9 বাইট বা তাতকৈ কম হ'লে, TiKV-এ ইয়াক পুৰণি সংস্কৰণৰ এনকোডিং বুলি ভুলকৈ ধৰিব পাৰে, সেয়েহে অতি চুটি হেণ্ডলসমূহ প্ৰত্যাখ্যান কৰা হয়।
- `encode_memcmp` / `decode_memcmp`: TiKV-ৰ মেম'ৰি-তুলনীয় ষ্ট্ৰিংসমূহ 8 বাইটৰ খণ্ডত বিভক্ত কৰা হয়; অপৰ্যাপ্ত অংশ শূন্যৰে পূৰ্ণ কৰা হয়, তাৰ পিছত `0xFF - pad_bytes` মাৰ্কাৰ দিয়া হয়।
