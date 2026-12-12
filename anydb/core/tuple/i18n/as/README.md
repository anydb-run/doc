# anydb_tuple

PostgreSQL-ৰ মান আৰু TiKV 9 সংৰক্ষণ ফৰ্মেটৰ মাজৰ এনকোডিং-ডিকোডিং স্তৰ: Row Format v2, তুলনাযোগ্য Datum, `VectorFloat32` আৰু আপেক্ষিক লজিকেল কী।

লোকাল এক্সিকিউচন ইঞ্জিন, TiKV ৰ' সংৰক্ষণ আৰু Coprocessor DAG-এ এই স্তৰটো একেলগে ব্যৱহাৰ কৰে, যাৰ ফলত লিখনি আৰু পঠন বাইট-দৰে-বাইট একে থাকে। সকলো কী আপেক্ষিক লজিকেল কী; `x{keyspace}` উপসৰ্গ কেৱল `kv/tikv`-এই সন্নিৱিষ্ট বা অপসাৰণ কৰে।

## ব্যৱহাৰ

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ৰ' মান সংকুচিত v2 পেল'ড ব্যৱহাৰ কৰে; NULL কলমত কেৱল কলম ID ৰেক'ৰ্ড কৰা হয়।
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

  // দূৰত্ব কেন্দ্ৰ TiKV-ৰ দৰেই f32 ব্যৱহাৰ কৰি যোগ কৰা হয়।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // তুলনাযোগ্য Datum: চিহ্ন বিট উল্টোৱা হয়, ফ্লোট NaN-ক নৰ্মেলাইজ কৰাৰ পিছত ই ধনাত্মক অসীমতকৈও ওপৰত থাকে।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ইণ্টাৰফেচ

### ৰ' ফৰ্মেট v2

- `RowColumn`: এটা কলমৰ কলম ID আৰু সংকুচিত পেল'ড; `None`-এ NULL সূচায়।
- `encode_row`: সৰু ৰ'ত `u8`/`u16_le` ব্যৱহাৰ কৰা হয়; কলম ID 255-তকৈ বেছি বা পেল'ড 65535 বাইটতকৈ বেছি হ'লে স্বয়ংক্ৰিয়ভাৱে ডাঙৰ ৰ'ৰ `u32_le`-লৈ সলনি কৰা হয়।
- `encode_row_with_checksum_stream`: কলম ID-ৰ উৰ্ধ্বক্ৰম অনুসৰি নৰ্মেলাইজ কৰা কলম মানবোৰ ষ্ট্ৰীমিং CRC32-ত লিখে, তাৰ পিছত 5 বা 9 বাইটৰ টেইল যোগ কৰে; সম্পূৰ্ণ প্ৰক্ৰিয়াত কোনো মধ্যৱৰ্তী বাফাৰ বণ্টন নকৰে।
- `RowV2`: পাৰ্স কৰাৰ পিছত কলম ID অনুসৰি বাইনাৰি সন্ধান কৰে; `get` আৰু `is_null`-এ আন কলমবোৰ ডিকোড নকৰে; `verify_checksum_stream`-এ ষ্ট্ৰীমিংভাৱে পুনৰ গণনা কৰি টেইলটোৰ সৈতে তুলনা কৰে।

### তুলনাযোগ্য Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`: ক্ৰমে তুলনাযোগ্য কী এনকোডিং আৰু সংকুচিত মান এনকোডিং তৈয়াৰ কৰে; `encode_key_li`-এ একেৰাহে একাধিক মান এনকোড কৰে।
- তুলনাযোগ্য কী এনকোডিংত প্ৰথমে `-0.0`-ক `+0.0`-লৈ নৰ্মেলাইজ কৰা হয়, তাৰ পিছত সকলো `NaN` (ঋণাত্মক NaN-সহ)-ক ধনাত্মক মানক `NaN`-লৈ নৰ্মেলাইজ কৰা হয়, আৰু শেষত চিহ্ন বিটটো উল্টোৱা হয়; ফলত `NaN` ধনাত্মক অসীমতকৈ ডাঙৰ আৰু নিজৰ সৈতে সমান হয়। মান এনকোডিংত `-0.0`-ৰ চিহ্ন আৰু মূল NaN পেল'ড অক্ষুণ্ণ ৰখা হয়, যি TiKV-ৰ সৈতে বাইট-দৰে-বাইট একে।
- `COMPACT_BYTES`-ৰ দৈৰ্ঘ্যত TiKV-ৰ চাইঙড zig-zag varint ব্যৱহাৰ কৰা হয়, আনলাইঙড varint নহয়।

### ভেক্টৰ

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ডাইমেঞ্চনৰ পিছত একেৰাহে `f32_le` থাকে; খালী ভেক্টৰ হ'লে `[0, 0, 0, 0]`।
- নিৰ্মাণ আৰু ডিক'ডিংত `NaN` আৰু ধনাত্মক/ঋণাত্মক অসীম কঠোৰভাৱে নিষিদ্ধ।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV-ৰ দৰেই `f32` ব্যৱহাৰ কৰি যোগ কৰা হয়।
- `l2_norm`: pgvector-ৰ দৰেই `f64` ব্যৱহাৰ কৰি যোগ কৰা হয়।
- `cosine_distance`: শূন্য ভেক্টৰৰ ক্ষেত্ৰত `NaN` ঘূৰাই দিয়ে।

### লজিকেল কী

- `encode_i64` / `decode_i64`: সৰ্বোচ্চ চিহ্ন বিটটো উল্টোৱা বিগ-এণ্ডিয়ান পূৰ্ণসংখ্যা।
- ৰ' কী: `b't' || encode_i64(table_id) || b"_r" || handle`।
- ইণ্ডেক্স কী: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || কলম মান || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(দৈৰ্ঘ্য) | handle`; দৈৰ্ঘ্য 9 বাইটতকৈ কম হ'লে TiKV-এ ইয়াক পুৰণি এনক'ডিং বুলি ভুলকৈ পঢ়িব পাৰে, সেয়েহে অতি চুটি handle নিষিদ্ধ।
- `encode_scope_datum`: Mode A-ৰ `_scope_id`-ক `[0x04, u64_be(scope_id)]` হিচাপে এনক'ড কৰা হয়; `scope_range` / `scope_index_range`-এ সেই scope-ৰ অৰ্ধ-খোলা অন্তৰাল দিয়ে, আৰু `u64::MAX`-ৰ ঊৰ্ধ্বসীমা হ'লে `[0x05]`।
- `encode_memcmp` / `decode_memcmp`: TiKV-ৰ মেমৰি-তুলনাযোগ্য ষ্ট্ৰিং; প্ৰতি 8 বাইটৰ এটা গোটত শূন্য পূৰণ কৰি `0xFF - পূৰণ কৰা বাইটৰ সংখ্যা` টেগ লিখা হয়।
