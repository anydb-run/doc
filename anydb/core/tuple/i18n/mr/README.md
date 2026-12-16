# anydb_tuple

PostgreSQL मूल्ये आणि TiKV 9 स्टोरेज प्रारूप यांच्यातील एन्कोडिंग/डिकोडिंग स्तर: रो फॉर्मॅट v2, तुलनात्मक Datum, `VectorFloat32`, आणि सापेक्ष तार्किक कीज.

स्थानिक अंमलबजावणी इंजिन, TiKV रो स्टोरेज आणि Coprocessor DAG हे सर्व हा स्तर सामायिक करतात, ज्यामुळे लेखन आणि वाचन यांच्यात बाइट-दर-बाइट सुसंगतता सुनिश्चित होते. कीज नेहमी सापेक्ष तार्किक कीज असतात; `x{keyspace}` उपसर्ग केवळ `kv/tikv`द्वारेच समाविष्ट किंवा काढला जातो.

## वापर

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // रो मूल्यांसाठी कॉम्पॅक्ट v2 पेलोड्स वापरले जातात; NULL स्तंभांमध्ये केवळ स्तंभ ओळख नोंदवली जाते.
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

  // अंतर कर्नेल्स TiKV प्रमाणेच f32 मध्ये संचित केले जातात.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // तुलनात्मक Datum: चिन्ह बिट उलटलेला असतो; फ्लोटिंग-पॉइंट NaN ला सकारात्मक अनंतापेक्षा वर क्रमबद्ध करण्यासाठी सामान्यीकृत केले जाते.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## इंटरफेस

### रो फॉर्मॅट v2

- `RowColumn`: स्तंभाची ओळख आणि कॉम्पॅक्ट पेलोड; `None` हे NULL दर्शवते.
- `encode_row`: लहान रोसाठी `u8`/`u16_le` वापरले जातात; स्तंभ ओळख 255 पेक्षा जास्त असली किंवा पेलोड 65535 बायट्सपेक्षा मोठा असल्यास, ते स्वयंचलितपणे मोठ्या-रो `u32_le` प्रारूपात बदलते.
- `encode_row_with_checksum_stream`: प्रमाणित स्तंभ मूल्ये स्तंभ-ओळखीच्या आरोही क्रमाने स्ट्रीमिंग CRC32 मध्ये लिहिते, 5-बायट किंवा 9-बायट ट्रेलर जोडते आणि संपूर्ण प्रक्रियेत कोणताही मध्यवर्ती बफर आवंटित करत नाही.
- `RowV2`: पार्सिंगनंतर स्तंभ ओळखीनुसार बायनरी शोध करते; `get` आणि `is_null` इतर स्तंभ डीसीरियलाइझ करत नाहीत. `verify_checksum_stream` स्ट्रीमिंग पद्धतीने चेकसम पुनर्गणना करते आणि ट्रेलरशी तुलना करते.

### तुलनात्मक Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: अनुक्रमे तुलनात्मक की एन्कोडिंग आणि कॉम्पॅक्ट मूल्य एन्कोडिंग तयार करतात; `encode_key_li` अनेक मूल्ये सलगपणे एन्कोड करते.
- समानता-तुलनीय की एन्कोडिंग प्रथम `-0.0` ला `+0.0` मध्ये सामान्यीकृत करते, त्यानंतर सर्व `NaN` (ऋण NaN सह) ला प्रामाणिक धन `NaN` मध्ये सामान्यीकृत करते आणि शेवटी चिन्ह-बिट उलटवते; त्यामुळे `NaN` धन अनंतापेक्षा मोठे आणि स्वतःच्या समान असल्याचे तुलनेत दिसते. मूल्य-एन्कोडिंग `-0.0` चे चिन्ह आणि मूळ NaN पेलोड जतन करते, ज्यामुळे TiKV शी बाइट-दर-बाइट सुसंगतता सुनिश्चित होते.
- `COMPACT_BYTES` मधील लांबीसाठी TiKV चे चिन्हित zig-zag varint वापरले जाते, अनसाइन्ड varint नव्हे.

### वेक्टर्स

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` मितीनंतर सलग `f32_le` मूल्ये; रिकामा वेक्टर `[0, 0, 0, 0]` असतो.
- रचना आणि डिकोडिंगद्वारे `NaN` तसेच धन/ऋण अनंत कडकपणे नाकारले जातात.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV प्रमाणेच `f32` मध्ये संचित केले जातात.
- `l2_norm`: pgvector प्रमाणेच `f64` मध्ये संचित केले जाते.
- `cosine_distance`: शून्य वेक्टर्ससाठी `NaN` परत करते.

### तार्किक कीज

- `encode_i64` / `decode_i64`: सर्वाधिक महत्त्वाचा चिन्ह-बिट उलटवलेले बिग-एंडियन पूर्णांक.
- रो की: `b't' || encode_i64(table_id) || b"_r" || handle`.
- इंडेक्स की: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(length) | handle` अशी एन्कोड केलेली; लांबी 9 बाइट्स किंवा त्यापेक्षा कमी असल्यास TiKV ती जुन्या एन्कोडिंग म्हणून चुकीने वाचू शकते, म्हणून अतिशय लहान हँडल्स नाकारले जातात.
- `encode_scope_datum`: मोड A मध्ये, `_scope_id` ला `[0x04, u64_be(scope_id)]` अशी एन्कोड केले जाते; `scope_range` / `scope_index_range` त्या स्कोपसाठी अर्ध-खुले अंतराल देते, ज्याची वरची मर्यादा `u64::MAX` असून ती `[0x05]` अशी एन्कोड केलेली असते.
- `encode_memcmp` / `decode_memcmp`: TiKV मेमरीमधील समानता-तुलनीय स्ट्रिंग्स, 8-बाइट ब्लॉक्समध्ये गटबद्ध, शून्य-पॅड केलेल्या आणि त्यांच्यानंतर `0xFF - pad_bytes` मार्कर असलेल्या.
