# anydb_tuple

PostgreSQL मूल्ये आणि TiKV 9 स्टोरेज फॉरमॅट (रो फॉरमॅट v2, Comparable Datum, `VectorFloat32` आणि सापेक्ष लॉजिकल कीज) यांच्यामधील एन्कोडिंग/डिकोडिंग स्तर.

लोकल एक्झिक्युशन इंजिन, TiKV रो स्टोरेज आणि Coprocessor DAG हे सर्व या स्तराचा वापर करतात, ज्यामुळे लेखन आणि वाचनातील बाइट-स्तरीय सुसंगती सुनिश्चित होते. कीज नेहमी सापेक्ष लॉजिकल कीज असतात; `x{keyspace}` प्रिफिक्स केवळ `kv/tikv` द्वारेच समाविष्ट किंवा काढले जाते.

## वापर

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // रो मूल्यांसाठी कॉम्पॅक्ट v2 पेलोड वापरले जाते; NULL कॉलमसाठी केवळ कॉलम ID नोंदवली जाते.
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

  // अंतर न्यूक्लियस f32 वापरून बेरीज करतो, जे TiKV शी सुसंगत आहे.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: चिन्ह बिट उलटवला जातो; फ्लोटिंग-पॉइंट NaN ला पॉझिटिव्ह इन्फिनिटीपेक्षा वर क्रमबद्ध करण्यासाठी नॉर्मलाइझ केले जाते.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## इंटरफेस

### रो फॉर्मॅट v2

- `RowColumn`: कॉलमची ID आणि कॉम्पॅक्ट पेलोड; `None` म्हणजे NULL.
- `encode_row`: छोट्या रोसाठी `u8`/`u16_le` वापरले जाते; कॉलम ID 255 पेक्षा जास्त असल्यास किंवा पेलोड 65535 बाइट्सपेक्षा मोठा असल्यास, आपोआप मोठ्या रो फॉरमॅट `u32_le` मध्ये बदल करतो.
- `encode_row_with_checksum_stream`: नॉर्मलाइझ केलेले कॉलम मूल्ये कॉलम ID च्या आरोही क्रमाने स्ट्रीमिंग CRC32 मध्ये लिहिली जातात आणि 5 किंवा 9 बाइट्सची शेवट जोडली जाते; या प्रक्रियेत कोणतेही मध्यवर्ती बफर अलॉक केले जात नाही.
- `RowV2`: पार्स करून कॉलम ID नुसार बाइनरी सर्च केले जाते; `get` आणि `is_null` इतर कॉलम डीसिरीयलाइझ करत नाहीत. `verify_checksum_stream` स्ट्रीमिंग पद्धतीने चेकसम पुन्हा काढते आणि त्याची शेवटच्या चेकसमशी तुलना करते.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: अनुक्रमे तुलनायोग्य की एन्कोडिंग आणि कॉम्पॅक्ट वॅल्यू एन्कोडिंग तयार करतात; `encode_key_li` ने अनेक मूल्ये सलग एन्कोड केली जाऊ शकतात.
- तुलनायोग्य की एन्कोडिंग प्रथम `-0.0` ला `+0.0` मध्ये नॉर्मलाइझ करते, नंतर सर्व `NaN` (निगेटिव्ह NaN सह) मानक पॉझिटिव्ह `NaN` मध्ये नॉर्मलाइझ करते आणि शेवटी चिन्ह बिट उलटवते; त्यामुळे `NaN` हे पॉझिटिव्ह इन्फिनिटीपेक्षा मोठे आणि स्वतःशी समान ठरते. वॅल्यू एन्कोडिंग मात्र `-0.0` चे चिन्ह आणि मूळ NaN पेलोड जतन करते, ज्यामुळे TiKV शी बाइट-दर-बाइट सुसंगती सुनिश्चित होते.
- `COMPACT_BYTES` मधील लांबीसाठी TiKV चे signed zig-zag व्हेरिएबल-लेंथ इंटीजर वापरले जाते, unsigned व्हेरिएबल-लेंथ इंटीजर नाही.

### वेक्टर्स

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` डायमेन्शननंतर सलग `f32_le` मूल्ये; रिकामा वेक्टर `[0, 0, 0, 0]` असतो.
- कॉन्स्ट्रक्शन आणि डिकोडिंग वेळी `NaN` तसेच पॉझिटिव्ह/निगेटिव्ह इन्फिनिटी कडकपणे नाकारली जातात.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV शी सुसंगत असून `f32` वापरून बेरीज केली जाते.
- `l2_norm`: pgvector शी सुसंगत असून `f64` वापरून बेरीज केली जाते.
- `cosine_distance`: शून्य वेक्टरसाठी `NaN` परतते.

### तार्किक कीज

- `encode_i64` / `decode_i64`: बिग-एंडियन इंटीजर; सर्वाधिक महत्त्वाच्या चिन्ह बिट उलटवली जाते.
- रो की: `b't' || encode_i64(table_id) || b"_r" || handle`.
- इंडेक्स की: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, जे `tail_len | 125 | 1 | 127 | u16_be(length) | handle` म्हणून एन्कोड केले जाते; लांबी 9 बाइट्स किंवा त्यापेक्षा कमी असल्यास TiKV ती चुकून जुन्या आवृत्तीची एन्कोडिंग समजू शकते, म्हणून अतिशय लहान हँडल नाकारले जातात.
- `encode_memcmp` / `decode_memcmp`: TiKV मेमरी-कम्प्युटेबल स्ट्रिंग्स 8-बाइट ब्लॉकमध्ये विभागल्या जातात; अपुरा भाग शून्याने पूर्ण केला जातो आणि त्यानंतर `0xFF - pad_bytes` मार्कर जोडला जातो.
