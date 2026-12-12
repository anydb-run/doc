# anydb_tuple

PostgreSQL मूल्यांशी आणि TiKV 9 स्टोरेज फॉरमॅट यांच्यातील एन्कोडिंग-डिकोडिंग स्तर: Row Format v2, तुलनीय Datum, `VectorFloat32` आणि सापेक्ष लॉजिकल कीज.

लोकल एक्झिक्यूशन इंजिन, TiKV रो स्टोरेज आणि Coprocessor DAG हे सर्व हा स्तर सामायिक करतात, ज्यामुळे लिखाण आणि वाचन बाइट-दर-बाइट सुसंगत राहते. सर्व कीज सापेक्ष लॉजिकल कीज असतात; `x{keyspace}` प्रीफिक्स केवळ `kv/tikv` द्वारेच समाविष्ट किंवा काढले जाते.

## वापर

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // रो मूल्यांसाठी कॉम्पॅक्ट v2 पेलोड वापरले जाते; NULL कॉलममध्ये केवळ कॉलम ID नोंदवले जाते.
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

  // अंतराची गणना TiKV प्रमाणे f32 वापरून संचयित केली जाते.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // तुलनीय Datum: चिन्ह-बिट उलटवले जाते; फ्लोटिंग-पॉइंट NaN ला नॉर्मलाइझ केल्यानंतर ते पॉझिटिव्ह इन्फिनिटीपेक्षा वर ठेवले जाते.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## इंटरफेस

### रो फॉरमॅट v2

- `RowColumn`: एका कॉलमची कॉलम ID आणि कॉम्पॅक्ट पेलोड; `None` चा अर्थ NULL.
- `encode_row`: छोट्या रोसाठी `u8`/`u16_le` वापरते; कॉलम ID 255 पेक्षा जास्त किंवा पेलोड 65535 बाइट्सपेक्षा मोठा असल्यास स्वयंचलितपणे मोठ्या रोसाठी `u32_le` मध्ये स्विच करते.
- `encode_row_with_checksum_stream`: कॉलम ID च्या आरोही क्रमाने नॉर्मलाइझ केलेली कॉलम मूल्ये स्ट्रीमिंग CRC32 मध्ये लिहितात, त्यानंतर 5 किंवा 9 बाइट्सचा टेलर जोडतात; या संपूर्ण प्रक्रियेत कोणतेही मध्यवर्ती बफर अलॉकेट केले जात नाही.
- `RowV2`: पार्सिंगनंतर कॉलम ID नुसार बाइनरी सर्च करते; `get` आणि `is_null` यांमध्ये इतर कॉलम डीसीरियलाइझ केले जात नाहीत; `verify_checksum_stream` स्ट्रीमिंग पद्धतीने चेकसम पुन्हा काढून टेलरशी तुलना करते.

### तुलनीय Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: अनुक्रमे तुलनीय की एन्कोडिंग आणि कॉम्पॅक्ट मूल्य एन्कोडिंग तयार करतात; `encode_key_li` सलग अनेक मूल्यांचे एन्कोडिंग करते.
- तुलनीय की एन्कोडिंग प्रथम `-0.0` ला `+0.0` मध्ये नॉर्मलाइझ करते, त्यानंतर सर्व `NaN` (ऋण NaN सह) पॉझिटिव्ह स्टँडर्ड `NaN` मध्ये नॉर्मलाइझ करते आणि शेवटी चिन्ह-बिट उलटवते; त्यामुळे `NaN` पॉझिटिव्ह इन्फिनिटीपेक्षा मोठे आणि स्वतःशी बरोबरीचे असते. मूल्य एन्कोडिंगमध्ये `-0.0` चे चिन्ह आणि मूळ NaN पेलोड जतन केले जाते, जे TiKV च्या बाइट-दर-बाइट फॉरमॅटशी सुसंगत आहे.
- `COMPACT_BYTES` ची लांबी TiKV च्या साइन्ड zig-zag varint वापरून दर्शवली जाते, अनसाइन्ड varint वापरून नाही.

### वेक्टर

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` डायमेंशननंतर सलग `f32_le`; रिकाम्या वेक्टरचे मूल्य `[0, 0, 0, 0]` असते.
- कंस्ट्रक्शन आणि डिकोडिंग प्रक्रिया `NaN` तसेच पॉझिटिव्ह किंवा नेगेटिव्ह इन्फिनिटी नाकारतात.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV प्रमाणे `f32` वापरून संचयित केल्या जातात.
- `l2_norm`: pgvector प्रमाणे `f64` वापरून संचयित केली जाते.
- `cosine_distance`: शून्य वेक्टरसाठी `NaN` परत करते.

### लॉजिकल कीज

- `encode_i64` / `decode_i64`: उच्चतम चिन्ह-बिट उलटवलेले big-endian पूर्णांक.
- रो की: `b't' || encode_i64(table_id) || b"_r" || handle`.
- इंडेक्स की: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || कॉलम मूल्ये || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(लांबी) | handle`; लांबी 9 बाइट्सपेक्षा कमी असल्यास TiKV त्याची चुकीने जुनी एन्कोडिंग म्हणून वाचन करू शकते, म्हणून अतिशय लहान handle नाकारले जातात.
- `encode_scope_datum`: Mode A मधील `_scope_id` ला `[0x04, u64_be(scope_id)]` अशी एन्कोड केले जाते; `scope_range` / `scope_index_range` यांद्वारे त्या scope चे अर्ध-खुले अंतराल दिले जाते, आणि `u64::MAX` ची वरची सीमा `[0x05]` असते.
- `encode_memcmp` / `decode_memcmp`: TiKV मेमरीमध्ये तुलना करता येणारी स्ट्रिंग्स; प्रत्येक 8 बाइट्सचा ग्रुप पूर्ण करण्यासाठी शून्ये भरले जातात आणि `0xFF - भरलेले बाइट्स` चिन्ह लिहिले जाते.
