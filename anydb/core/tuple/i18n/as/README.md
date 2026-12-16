# anydb_tuple

PostgreSQL মান আৰু TiKV 9 ষ্ট'ৰেজ ফৰ্মেটৰ মাজৰ এনক'ডিং/ডিক'ডিং স্তৰ: ৰ' ফৰ্মেট v2, তুলনীয় Datum, `VectorFloat32`, আৰু আপেক্ষিক লজিকেল কী।

ল'কেল এক্সিকিউচন ইঞ্জিন, TiKV ৰ' ষ্ট'ৰেজ আৰু Coprocessor DAG—সকলোৱে এই স্তৰটো ভাগ কৰি লয়, যাৰ ফলত লিখন আৰু পঢ়নিৰ মাজত বাইট-দৰ-বাইট সামঞ্জস্য নিশ্চিত হয়। কীসমূহ সদায় আপেক্ষিক লজিকেল কী; `x{keyspace}` প্ৰিফিক্স কেৱল `kv/tikv`-এই সংযোজন বা অপসারণ কৰে।

## ব্যৱহাৰ

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ৰ' মানসমূহে কম্পেক্ট v2 পেল'ড ব্যৱহাৰ কৰে; NULL কলামসমূহত কেৱল কলাম ID-হে ৰেকৰ্ড কৰা হয়।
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

  // TiKV-ৰ দৰেই ডিষ্টেন্স কাৰ্নেলসমূহ f32-ত সঞ্চিত হয়।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // তুলনীয় Datum: চাইন বিট উল্টোৱা হয়; ফ্ল'টিং-পইণ্ট NaN-ক ধনাত্মক অসীমতকৈ ওপৰত ক্ৰমিবলৈ নৰ্মেলাইজ কৰা হয়।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ইণ্টাৰফেচসমূহ

### ৰ' ফৰ্মেট v2

- `RowColumn`: এটা কলামৰ ID আৰু কম্পেক্ট পেল'ড; `None`-এ NULL সূচায়।
- `encode_row`: সৰু ৰ'সমূহে `u8`/`u16_le` ব্যৱহাৰ কৰে; কোনো কলাম ID 255-তকৈ বেছি হ'লে বা পেল'ড 65535 বাইটতকৈ বেছি হ'লে, ই স্বয়ংক্ৰিয়ভাৱে বৃহৎ-ৰ'ৰ `u32_le`-লৈ সলনি হয়।
- `encode_row_with_checksum_stream`: নৰ্মেলাইজ কৰা কলাম মানসমূহ উৰ্ধ্বগামী কলাম-ID ক্ৰমত এটা ষ্ট্ৰীমিং CRC32-লৈ লিখে, 5 বা 9 বাইটৰ ট্ৰেইলাৰ সংযোজন কৰে আৰু সমগ্ৰ প্ৰক্ৰিয়াত কোনো মধ্যৱৰ্তী বাফাৰ বৰাদ্দ নকৰে।
- `RowV2`: পাৰ্স কৰাৰ পিছত কলাম-ID অনুসৰি বাইনাৰি সন্ধান কৰে; `get` আৰু `is_null`-এ আন কলাম ডিজিৰিয়ালাইজ নকৰে। `verify_checksum_stream`-এ ষ্ট্ৰীমিং পদ্ধতিত চেকছাম পুনৰ গণনা কৰি ট্ৰেইলাৰৰ সৈতে তুলনা কৰে।

### তুলনীয় Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`: ক্ৰমে তুলনীয় কী এনক'ডিং আৰু কম্পেক্ট মান এনক'ডিং তৈয়াৰ কৰে; `encode_key_li`-এ একাধিক মান ক্ৰমান্বয়ে এনক'ড কৰে।
- তুলনীয় কী এনকোডিংয়ে প্ৰথমে `-0.0`-ক `+0.0`-লৈ স্বাভাৱিকীকৰণ কৰে, তাৰ পিছত সকলো `NaN`-ক (ঋণাত্মক NaN-সহ) মানক ধনাত্মক `NaN`-লৈ স্বাভাৱিকীকৰণ কৰে, আৰু শেষত চিহ্ন বিটটো উল্টায়; ফলত `NaN` ধনাত্মক অসীমতকৈ ডাঙৰ আৰু নিজৰ সৈতে সমান বুলি তুলনা হয়। মান এনকোডিংয়ে `-0.0`-ৰ চিহ্ন আৰু মূল NaN পেলোড সংৰক্ষণ কৰে, যাৰ ফলত TiKV-ৰ সৈতে বাইট-দৰে-বাইট সামঞ্জস্য নিশ্চিত হয়।
- `COMPACT_BYTES`-ত দৈৰ্ঘ্যৰ বাবে TiKV-ৰ চিহ্নযুক্ত জিগ-জেগ ভাৰিয়েণ্ট ব্যৱহাৰ কৰা হয়, অচিহ্নযুক্ত ভাৰিয়েণ্ট নহয়।

### ভেক্টৰসমূহ

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` মাত্ৰাৰ পিছত একেৰাহে থকা `f32_le` মানসমূহ; এটা খালী ভেক্টৰ হৈছে `[0, 0, 0, 0]`।
- নিৰ্মাণ আৰু ডিকোডিংয়ে `NaN` আৰু ধনাত্মক/ঋণাত্মক অসীমক কঠোৰভাৱে প্ৰত্যাখ্যান কৰে।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV-ৰ দৰেই `f32`-ত সঞ্চয় কৰে।
- `l2_norm`: pgvector-ৰ দৰেই `f64`-ত সঞ্চয় কৰে।
- `cosine_distance`: শূন্য ভেক্টৰৰ বাবে `NaN` ঘূৰাই দিয়ে।

### তাৰ্কিক কীসমূহ

- `encode_i64` / `decode_i64`: অধিকতম তাৎপৰ্যপূৰ্ণ চিহ্ন বিটটো উল্টোৱা বিগ-এণ্ডিয়েন পূৰ্ণসংখ্যা।
- ৰ’ কী: `b't' || encode_i64(table_id) || b"_r" || handle`।
- সূচক কী: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, যাক এনকোড কৰা হৈছে `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; দৈৰ্ঘ্য 9 বাইট বা তাতকৈ কম হ’লে TiKV-এ ইয়াক পুৰণি এনকোডিং হিচাপে ভুলকৈ পঢ়িব পাৰে, সেয়েহে অত্যধিক চুটি হেণ্ডলসমূহ প্ৰত্যাখ্যান কৰা হয়।
- `encode_scope_datum`: মোড A-ত, `_scope_id`-ক `[0x04, u64_be(scope_id)]` হিচাপে এনকোড কৰা হয়; `scope_range` / `scope_index_range`-এ সেই স্কোপৰ বাবে অৰ্ধ-খোলা অন্তৰাল প্ৰদান কৰে, য’ৰ ঊৰ্ধ্ব সীমা `u64::MAX`-ক `[0x05]` হিচাপে এনকোড কৰা হয়।
- `encode_memcmp` / `decode_memcmp`: TiKV-ৰ মেমৰি-ভিতৰিক তুলনীয় ষ্ট্ৰিংসমূহ, 8-বাইট ব্লকত গোটোৱা, শূন্য-পেড কৰা, আৰু পিছত `0xFF - pad_bytes` মাৰ্কাৰ থকা।
