# anydb_tuple

ស្រទាប់បម្លែងកូដ/បកកូដរវាងតម្លៃ PostgreSQL និងទម្រង់ផ្ទុក TiKV 9៖ Row Format v2, Datum ដែលអាចប្រៀបធៀបបាន, `VectorFloat32` និងគន្លឹះឡូជីកាលទាក់ទង។

ម៉ាស៊ីនប្រតិបត្តិកម្មក្នុងស្រុក, ការផ្ទុកខ្សែ TiKV និង Coprocessor DAG សុទ្ធតែចែករំលែកស្រទាប់នេះ ដែលធានាភាពស្របគ្នាត្រង់បៃត្រង់បៃរវាងការសរសេរ និងការអាន។ គន្លឹះសុទ្ធតែជាគន្លឹះឡូជីកាលទាក់ទង; ប្រូហ្វិក `x{keyspace}` ត្រូវបានបញ្ចូល ឬដកចេញតែដ

## ការប្រើប្រាស់

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // តម្លៃតួរ៉ូប្រើផ្ទុកទិន្នន័យ v2 ប្រភេទបង្រួម; ជួរឈរ NULL កត់ត្រាតែអត្តសញ្ញាណជួរឈរប៉ុណ្ណោះ។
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

  // គន្លងចម្ងាយបូកសរុបក្នុងប្រភេទ f32 ដូចក្នុង TiKV។
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum ដែលអាចប្រៀបធៀបបាន៖ ប៊ីតសញ្ញាត្រូវបានបញ្ច្រាស; NaN ទសភាគត្រូវបានធ្វើឱ្យស្តង់ដារដើម្បីចាត់ថ្នាក់លើអនន្តវិជ្ជមាន។
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ចំណុចប្រទាក់

### ទម្រង់តួរ៉ូ v2

- `RowColumn`៖ អត្តសញ្ញាណជួរឈរ និងផ្ទុកទិន្នន័យប្រភេទបង្រួម; `None` តំណាងឱ្យ NULL។
- `encode_row`៖ តួរ៉ូខ្នាតតូចប្រើ `u8`/`u16_le`; នៅពេលអត្តសញ្ញាណជួរឈរលើស 255 ឬផ្ទុកទិន្នន័យលើស 65535 បៃត៍ វាប្ដូរដោយស្វ័យប្រវត្តិទៅ `u32_le` សម្រាប់តួរ៉ូខ្នាតធំ។
- `encode_row_with_checksum_stream`៖ សរសេរតម្លៃជួរឈរដែលបានធ្វើឱ្យស្តង់ដារតាមលំដាប់អត្តសញ្ញាណជួរឈរកើនឡើងទៅក្នុង CRC32 ប្រភេទស្ទ្រីម បន្ថែមផ្នែកបញ្ចប់ 5 ឬ 9 បៃត៍ ហើយមិនកក់ទុកប៊ូហ្វរអន្តរកាលណាមួយ
- `RowV2`: បន្ទាប់ពីវិភាគ ធ្វើការស្វែងរកប៊ីណារីតាមអត្តសញ្ញាណជួរឈរ; `get` និង `is_null` មិនដេសេរីយ៉ាល់ជួរឈរផ្សេងទៀតទេ។ `verify_checksum_stream` គណនា checksum ឡើងវិញតាមរបៀបស្ទ្រីម និងប្រៀបធៀបវាជាមួយ trailer។

### Datum ដែលអាចប្រៀបធៀបបាន

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`។
- `encode_key` / `encode_value`: បង្កើតការអ៊ិនកូដគន្លឹះដែលអាចប្រៀបធៀបបាន និងការអ៊ិនកូដតម្លៃបង្រួម រៀងៗខ្លួន; `encode_key_li` អ៊ិនកូដតម្លៃជាច្រើនជាប់ៗគ្នា។
- ការអ៊ិនកូដគន្លឹះប្រភេទ Comparable ដំបូងធ្វើឱ្យ `-0.0` ទៅជា `+0.0` បន្ទាប់មកធ្វើឱ្យ `NaN` ទាំងអស់ (រួមទាំង NaN អវិជ្ជមាន) ទៅជា `NaN` វិជ្ជមានស្តង់ដារ ហើយចុងក្រោយបញ្ច្រាសប៊ីតសញ្ញា; ដូច្នេះ `NaN` ត្រូវបានប្រៀបធៀបថាធំជាងអនន្តវិជ្ជមាន និងស្មើនឹងខ្លួនវា។ ការអ៊ិនកូដតម្លៃរក្សាទុកសញ្ញារបស់ `-0.0` និងផ្ទុកដើមរបស់ NaN ដើម្បីធានាភាពស្របគ្នាតាមបៃត៍ទាំងមូលជាមួយ TiKV។
- ប្រវែងក្នុង `COMPACT_BYTES` ប្រើ varint zig-zag មានសញ្ញារបស់ TiKV មិនមែន varint គ្មានសញ្ញាទេ។

### វ៉ិចទ័រ

- `VectorFloat32` / `VectorFloat32Ref`: វិមាត្រ `u32_le` តាមដោយតម្លៃ `f32_le` ជាប់គ្នា; វ៉ិចទ័រទទេគឺ `[0, 0, 0, 0]`។
- ការបង្កើត និងការដេកូដបដិសេធយ៉ាងតឹងរឹង `NaN` និងអនន្តវិជ្ជមាន/អវិជ្ជមាន។
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: សន្សំក្នុង `f32` ដូចក្នុង TiKV។
- `l2_norm`: សន្សំក្នុង `f64` ដូចក្នុង pgvector។
- `cosine_distance`: ប្រគល់ `NaN` ចំពោះវ៉ិចទ័រសូន្យ។

### គន្លឹះតក្កវិជ្ជា

- `encode_i64` / `decode_i64`: ចំនួនគត់ប្រព័ន្ធ big-endian ដែលបានបញ្ច្រាសប៊ីតសញ្ញាដែលមានសារៈសំខាន់បំផុត។
- គន្លឹះជួរ: `b't' || encode_i64(table_id) || b"_r" || handle`។
- គន្លឹះសន្ទស្សន៍: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`។
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1` ដែលត្រូវបានអ៊ិនកូដជា `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; នៅពេលប្រវែងមាន 9 បៃត៍ឬតិចជាងនេះ TiKV អាចអានខុសវាជាការអ៊ិនកូដបុរាណ ដូច្នេះ handle ដែលខ្លីពេកត្រូវបានបដិសេធ។
- `encode_scope_datum`: ក្នុង Mode A `_scope_id` ត្រូវបានអ៊ិនកូដជា `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` ផ្តល់ចន្លោះពាក់កណ្តាលបើកសម្រាប់ scope នោះ ដោយមានព្រំដែនខាងលើជា `u64::MAX` ដែលត្រូវបានអ៊ិនកូដជា `[0x05]`។
- `encode_memcmp` / `decode_memcmp`: ខ្សែអក្សរប្រៀបធៀបក្នុងអង្គចងចាំរបស់ TiKV ដែលត្រូវបានចាត់ជាក្រុមក្នុងប្លុក 8 បៃត៍ បំពេញសូន្យ និងតាមដោយសញ្ញាសម្គាល់ `0xFF - pad_bytes`។
