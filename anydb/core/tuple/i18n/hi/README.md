# anydb_tuple

PostgreSQL मानों और TiKV 9 स्टोरेज फ़ॉर्मैट के बीच की एन्कोडिंग-डिकोडिंग परत: Row Format v2, तुलनीय Datum, `VectorFloat32` और सापेक्ष लॉजिकल की।

लोकल एग्ज़ीक्यूशन इंजन, TiKV रो स्टोरेज और Coprocessor DAG इस परत को साझा करते हैं, जिससे लिखे और पढ़े डेटा की बाइट-दर-बाइट सर्वसमता सुनिश्चित होती है। सभी कीज़ सापेक्ष लॉजिकल कीज़ होती हैं; `x{keyspace}` प्रीफ़िक्स केवल `kv/tikv` द्वारा ही डाला या हटाया जाता है।

## उपयोग

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // रो मान कॉम्पैक्ट v2 पेलोड का उपयोग करते हैं; NULL कॉलम के लिए केवल कॉलम ID रिकॉर्ड किया जाता है।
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

  // दूरी TiKV के अनुसार f32 से जुड़ी जाती है।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // तुलनीय Datum: चिह्न बिट को पलटा जाता है; फ़्लोटिंग-पॉइंट NaN को नॉर्मलाइज़ करने के बाद उसे पॉज़िटिव इन्फ़िनिटी से ऊपर रखा जाता है।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## इंटरफ़ेस

### रो फ़ॉर्मैट v2

- `RowColumn`: एक कॉलम की कॉलम ID और कॉम्पैक्ट पेलोड; `None` का अर्थ NULL है।
- `encode_row`: छोटे रो के लिए `u8`/`u16_le` उपयोग करता है; जब कॉलम ID 255 से अधिक हो या पेलोड 65535 बाइट से अधिक हो, तो स्वचालित रूप से बड़े रो के लिए `u32_le` पर स्विच करता है।
- `encode_row_with_checksum_stream`: कॉलम ID के आरोही क्रम में नॉर्मलाइज़्ड कॉलम मानों को स्ट्रीमिंग CRC32 में लिखता है, फिर 5 या 9 बाइट का टेलर जोड़ता है; पूरी प्रक्रिया में कोई मध्यवर्ती बफ़र आवंटित नहीं किया जाता।
- `RowV2`: पार्सिंग के बाद कॉलम ID के आधार पर बाइनरी सर्च करता है; `get` और `is_null` अन्य कॉलमों को डीसीरियलाइज़ नहीं करते; `verify_checksum_stream` स्ट्रीमिंग तरीके से चेकसम पुनर्गणना करके टेलर से तुलना करता है।

### तुलनीय Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`：क्रमशः तुलनीय कुंजी एन्कोडिंग और संक्षिप्त मान एन्कोडिंग उत्पन्न करते हैं; `encode_key_li` लगातार कई मानों को एन्कोड करता है।
- तुलनीय कुंजी एन्कोडिंग पहले `-0.0` को `+0.0` में सामान्यीकृत करती है, फिर सभी `NaN` (ऋणात्मक NaN सहित) को सकारात्मक मानक `NaN` में सामान्यीकृत करती है, और अंत में साइन बिट को उलट देती है; अतः `NaN` सकारात्मक अनंत से बड़ा होता है और स्वयं के समान होता है। मान एन्कोडिंग `-0.0` का चिह्न और मूल NaN पेलोड संरक्षित रखती है, जो TiKV से बाइट-दर-बाइट सहमत है।
- `COMPACT_BYTES` की लंबाई TiKV के साइन्ड ज़िग-ज़ैग varint का उपयोग करती है, न कि अनसाइन्ड varint का।

### वेक्टर

- `VectorFloat32` / `VectorFloat32Ref`:`u32_le` आयाम के बाद लगातार `f32_le` आते हैं; खाली वेक्टर `[0, 0, 0, 0]` होता है।
- निर्माण और डिकोडिंग `NaN` तथा सकारात्मक/ऋणात्मक अनंत को कठोरता से अस्वीकार करते हैं।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV के अनुसार `f32` से संचयन किया जाता है।
- `l2_norm`: pgvector के अनुसार `f64` से संचयन किया जाता है।
- `cosine_distance`: शून्य वेक्टर के लिए `NaN` लौटाता है।

### लॉजिकल कुंजी

- `encode_i64` / `decode_i64`: सबसे उच्च साइन बिट उलटा हुआ बिग-एंडियन पूर्णांक।
- रो कुंजी: `b't' || encode_i64(table_id) || b"_r" || handle`।
- इंडेक्स कुंजी: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || कॉलम मान || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(लंबाई) | handle`; लंबाई 9 बाइट से अधिक न होने पर TiKV इसे पुरानी एन्कोडिंग के रूप में गलती से पढ़ सकता है, इसलिए अति-संक्षिप्त handle अस्वीकार कर दिया जाता है।
- `encode_scope_datum`: मोड A में `_scope_id` को `[0x04, u64_be(scope_id)]` के रूप में एन्कोड किया जाता है; `scope_range` / `scope_index_range` उस scope का अर्ध-खुला अंतराल दर्शाते हैं, `u64::MAX` की ऊपरी सीमा `[0x05]` है।
- `encode_memcmp` / `decode_memcmp`: TiKV की मेमोरी-तुलनीय स्ट्रिंग, प्रत्येक 8 बाइट के समूह में, शून्य-पूरक और `0xFF - पूर्णकृत बाइट संख्या` मार्कर सहित।
