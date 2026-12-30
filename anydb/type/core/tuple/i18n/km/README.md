# anydb_tuple

ក្រាស់កូដ/ដកកូដរវាងតម្លៃ PostgreSQL និងទម្រង់ផ្ទុក TiKV 9 (ទម្រង់ត្រង់ v2, Comparable Datum, `VectorFloat32` និងគន្លឹះឡូជិកធៀប)។

ម៉ាស៊ីនប្រតិបត្តិកម្មក្នុងស្រុក, ការផ្ទុកត្រង់ TiKV និង Coprocessor DAG សុទ្ធតែចែករំលែកក្រាស់នេះ ដើម្បីធានាភាពស្របគ្នានៅកម្រិតបៃតងរវាងការសរសេរនិងការអាន។ គន្លឹះតែងតែជាគន្លឹះឡូជិកធៀប; ផ្នែកដើម `x{keyspace}` ត្រូវបានបញ្ចូលឬដកចេញតែដោយ `kv/tikv` ប៉ុណ្ណោះ។

## របៀបប្រើ

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // តម្លៃត្រង់ប្រើផ្ទុក v2 ប្រភេទបង្រួម; ជួរ NULL ត្រូវបានកត់ត្រាតែ ID ជួរប៉ុណ្ណោះ។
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

  // ចម្ងាយត្រូវបានបូកបន្ថែមដោយ f32 ស្របតាម TiKV។
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum៖ បញ្ច្រាសប៊ីតសញ្ញា; NaN ជាចំនួនទសភាគត្រូវបានធ្វើឱ្យស្តង់ដារឱ្យស្ថិតនៅលើសពីអនន្តវិជ្ជមាន។
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ចំណុចប្រទាក់

### ទម្រង់តួរ៉ូ v2

- `RowColumn`៖ ID ជួរ និងផ្ទុកបង្រួម; `None` តំណាងឱ្យ NULL។
- `encode_row`៖ ត្រង់ខ្លីប្រើ `u8`/`u16_le`; ពេល ID ជួរលើស 255 ឬផ្ទុកលើស 65535 បៃ វានឹងប្ដូរដោយស្វ័យប្រវត្តិទៅទម្រង់ត្រង់វែង `u32_le`។
- `encode_row_with_checksum_stream`៖ សរសេរតម្លៃជួរដែលបានធ្វើស្តង់ដារតាមលំដាប់ ID ជួរឡើងទៅក្នុង CRC32 ប្រភេទហូរ រួចបន្ថែមផ្នែកបញ្ចប់ 5 ឬ 9 បៃ ដោយមិនបង្កើត buffer ក្លែងទាំងស្រុង។
- `RowV2`៖ ក្រោយពេលវិភាគ វាធ្វើការស្វែងរកពាក់កណ្ដាលតាម ID ជួរ; `get` និង `is_null` មិនដកស្រង់ជួរផ្សេងទៀតទេ។ `verify_checksum_stream` គណនាតម្លៃផ្ទៀងផ្ទាត់ឡើងវិញតាមបែបហូរ ហើយប្រៀបធៀបវាជាមួយតម្លៃផ្ទៀងផ្ទាត់នៅផ្នែកបញ្ចប់។

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`។
- `encode_key` / `encode_value`៖ បង្កើតកូដគន្លឹះដែលអាចប្រៀបធៀបបាន និងកូដតម្លៃបង្រួមរៀងៗខ្លួន; `encode_key_li` អាចកូដតម្លៃជាច្រើនជាប់ៗគ្នា។
- កូដគន្លឹះដែលអាចប្រៀបធៀបបានធ្វើស្តង់ដារ `-0.0` ទៅជា `+0.0` ជាមុន បន្ទាប់មកធ្វើស្តង់ដារ `NaN` ទាំងអស់ (រួមទាំង NaN អវិជ្ជមាន) ទៅជា `NaN` វិជ្ជមានស្តង់ដារ ហើយចុងក្រោយបញ្ច្រាសប៊ីតសញ្ញា; ដូច្នេះ `NaN` ធំជាងអនន្តវិជ្ជមាន និងស្មើនឹងខ្លួនវា។ ចំណែកកូដតម្លៃវិញរក្សាទាំងសញ្ញារបស់ `-0.0` និងផ្ទុកដើមរបស់ NaN ដើម្បីធានាភាពស្របគ្នានៅកម្រិតបៃជាមួយ TiKV។
- `COMPACT_BYTES` ប្រើចំនួនប្រែប្រួលមានសញ្ញាបែប zig-zag របស់ TiKV ជំនួសឱ្យចំនួនប្រែប្រួលគ្មានសញ្ញា។

### វ៉ិចទ័រ

- `VectorFloat32` / `VectorFloat32Ref`៖ មានដោយ `u32_le` ដែលបង្ហាញវិមាត្រ តាមដោយតម្លៃ `f32_le` ជាប់ៗគ្នា; វ៉ិចទ័រទទេគឺ `[0, 0, 0, 0]`។
- ការបដិសេធយ៉ាងតឹងរ៉ឹងចំពោះ `NaN` និងអនន្តវិជ្ជមាន/អវិជ្ជមាន ទាំងនៅពេលបង្កើត និងដកកូដ។
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`៖ ស្របតាម TiKV ដោយប្រើ `f32` បូកបន្ថែម។
- `l2_norm`៖ ស្របតាម pgvector ដោយប្រើ `f64` បូកបន្ថែម។
- `cosine_distance`៖ ប្រគល់ `NaN` វិញសម្រាប់វ៉ិចទ័រសូន្យ។

### គន្លឹះតក្កវិជ្ជា

- `encode_i64` / `decode_i64`៖ ចំនួន Big-endian ដែលប៊ីតសញ្ញាមានសារៈសំខាន់បំផុតត្រូវបានបញ្ច្រាស។
- គន្លឹះជួរ: `b't' || encode_i64(table_id) || b"_r" || handle`។
- គន្លឹះសន្ទស្សន៍៖ `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`។
- `encode_common_handle_index_value`៖ `IndexValueForClusteredIndexVersion1` ត្រូវបានកូដជា `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; ពេលប្រវែង 9 បៃ ឬខ្លីជាងនេះ TiKV អាចអានវាខុសជាកូដកំណែចាស់ ដូច្នេះ handle ដែលខ្លីពេកនឹងត្រូវបានបដិសេធ។
- `encode_memcmp` / `decode_memcmp`៖ ខ្សែអក្សរដែលអាចប្រៀបធៀបបានក្នុងអង្គចងចាំ TiKV ត្រូវបានបែងចែកជាប្លុក 8 បៃ; ផ្នែកដែលមិនគ្រប់ត្រូវបានបំពេញដោយសូន្យ ហើយតាមដោយសញ្ញាសម្គាល់ `0xFF - pad_bytes`។
