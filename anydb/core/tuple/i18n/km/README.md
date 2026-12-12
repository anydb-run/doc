# anydb_tuple

ជាន់កូដ និងដេកូដរវាងតម្លៃ PostgreSQL និងទម្រង់ស្តុកទិន្នន័យ TiKV 9៖ Row Format v2, Datum ដែលអាចប្រៀបធៀបបាន, `VectorFloat32` និងគន្លឹះលក្ខណៈសម្បូរបែប។

ម៉ាស៊ីនប្រតិបត្តិការក្នុងមួយ ស្តុកទិន្នន័យជួរ TiKV និង DAG Coprocessor ប្រើជាន់នេះរួមគ្នា ដើម្បីធានាថាការសរសេរ និងការអានស្មើគ្នាតាមបាយត។ គន្លឹះទាំងអស់ជាគន្លឹះលក្ខណៈសម្បូរបែប ហើយខ្នាត `x{keyspace}` ត្រូវបានដាក់ចូល ឬដកចេញដោយ `kv/tikv` តែម្យ៉ាង។

## ការប្រើប្រាស់

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // តម្លៃជួរប្រើទិន្នន័យ v2 រឹតតៗ ជួរ NULL ត្រឹមតែកត់ត្រា ID ជួរប៉ុណ្ណោះ។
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

  // បណ្តុបគណនាចម្ងាយសង់បូកដោយប្រើ f32 តាម TiKV។
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum ដែលអាចប្រៀបធៀបបាន៖ បញ្ច្រាស់ bit រង្វាង ធ្វើឱ្យស្តង់ដារ NaN ចំណុចក្រោមទឹក រួចដាក់ឱ្យនៅលើ +∞។
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## អ៊ីនទ្រេហ្វេ

### ទម្រង់ជួរ v2

- `RowColumn`៖ ID ជួរ និងទិន្នន័យរឹតតៗសម្រាប់ជួរមួយ `None` សំដៅគំរាម NULL។
- `encode_row`៖ ជួរតូចប្រើ `u8`/`u16_le` ពេល ID ជួរលើស 255 ឬទិន្នន័យលើស 65535 បាយត នឹងប្តូរដោយស្វ័យប្រវត្តិទៅជួរធំ `u32_le`។
- `encode_row_with_checksum_stream`៖ សរសេរតម្លៃជួរដែលបានធ្វើឱ្យស្តង់ដារ តាមលំដាប់ ID ជួរកើនឡើង ទៅក្នុង CRC32 រលោង បន្ថែមទំព័រ 5 បាយត ឬ 9 បាយត ពេញម៉ាសមិនចែកចាយ buffer មធ្យម។
- `RowV2`៖ ក្រោយពីរំលែក ស្វែងរកដោយ binary search តាម ID ជួរ `get` និង `is_null` មិន unserialise ជួរផ្សេងទៀត `verify_checksum_stream` គណនាឡើងវិញជាផ្នែករលោង និងប្រៀបធៀបទំព័រ។

### Datum ដែលអាចប្រៀបធៀបបាន

- `KeyDatum`៖ `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`។
- `encode_key` / `encode_value`៖ បង្កើតកូដគន្លឹះដែលអាចប្រៀបធៀបបាន និងកូដតម្លៃរឹតតៗរៀងរាល់បន្ទាត់ `encode_key_li` កូដតម្លៃច្រើនជាបន្តបន្ទាប់គ្នា។
- កូដគន្លឹះដែលអាចប្រៀបធៀបបាន ដាក់ `-0.0` ឱ្យស្តង់ដារទៅ `+0.0` មុន រួចដាក់ NaN ទាំងអស់ (រួមបញ្ចូល NaN អវិជ្ជមាន) ឱ្យស្តង់ដារទៅ NaN វិជ្ជមានស្តង់ដារ រួចបញ្ច្រាស់ bit រង្វាង ដូច្នេះ `NaN` ធ្ងន់ជាង +∞ ហើយស្មើនឹងខ្លួនវា។ កូដតម្លៃរក្សាសញ្ញា `-0.0` និងទិន្នន័យ NaN ដើម ស្មើ TiKV តាមបាយត។
- ប្រវែង `COMPACT_BYTES` ប្រើ zig-zag varint មានសញ្ញា របស់ TiKV មិនមែន varint មិនមានសញ្ញាទេ។

### វ៉ិចទ័រ

- `VectorFloat32` / `VectorFloat32Ref`៖ `u32_le` សម្រាប់វិមាត្រ បន្ថែម `f32_le` ជាបន្តបន្ទាប់គ្នា វ៉ិចទ័រទទេជា `[0, 0, 0, 0]`។
- ការបង្កើត និងរំលែក បដិសេធនឹងគិតលើ `NaN` និង ±∞។
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`៖ សង់បូកដោយប្រើ `f32` តាម TiKV។
- `l2_norm`៖ សង់បូកដោយប្រើ `f64` តាម pgvector។
- `cosine_distance`៖ វ៉ិចទ័រសូន្យ ត្រឡប់មក `NaN`។

### គន្លឹះលក្ខណៈសម្បូរបែប

- `encode_i64` / `decode_i64`៖ ចំនួនគត់ large-endian ដែលបញ្ច្រាស់ bit រង្វាងខ្ពស់បំផុត។
- គន្លឹះជួរ៖ `b't' || encode_i64(table_id) || b"_r" || handle`។
- គន្លឹះ index៖ `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || តម្លៃជួរ || [handle]`។
- `encode_common_handle_index_value`៖ `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(ប្រវែង) | handle`៖ ប្រវែងមិនលើស 9 បាយត នឹងត្រូវ TiKV អានមុខជា code ចាស់ ដូច្នេះបដិសេធកើត handle ខ្លីពេក។
- `encode_scope_datum`៖ Mode A `_scope_id` ត្រូវបាន code ជា `[0x04, u64_be(scope_id)]`៖ `scope_range` / `scope_index_range` ផ្តល់អ៊ិនទ្រ៉ាលពាក់កណ្តាលបើកសម្រាប់ scope នោះ ដែនកំណត់ខ្ពស់បំផុតសម្រាប់ `u64::MAX` ជា `[0x05]`។
- `encode_memcmp` / `decode_memcmp`៖ ខ្សែអក្សរដែលអាចប្រៀបធៀបបានក្នុង memory របស់ TiKV រាល់ 8 បាយតជាស៊ុមមួយ បំពេញសូន្យ និងសរសេរ `0xFF - ចំនួនបាយតបំពេញ` ជាមកតា។
