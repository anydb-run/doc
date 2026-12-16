# anydb_tuple

PostgreSQL मानों और TiKV 9 स्टोरेज प्रारूप: Row Format v2, तुलनीय Datum, `VectorFloat32`, और सापेक्ष तार्किक कुंजियों के बीच एन्कोडिंग/डिकोडिंग परत।

स्थानीय निष्पादन इंजन, TiKV रो स्टोरेज, और Coprocessor DAG सभी इस परत को साझा करते हैं, जो लेखन और पठन के बीच बाइट-दर-बाइट संगति सुनिश्चित करता है। कुंजियाँ हमेशा सापेक्ष तार्किक कुंजियाँ होती हैं; `x{keyspace}` उपसर्ग केवल `kv/tikv` द्वारा ही सम्मिलित या हटाया जाता है।

## उपयोग

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // रो मान कॉम्पैक्ट v2 पेलोड का उपयोग करते हैं; NULL कॉलम केवल कॉलम आईडी दर्ज करते हैं।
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

  // दूरी कर्नेल TiKV की तरह f32 में संचित होते हैं।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // तुलनीय Datum: चिह्न बिट को उलट दिया जाता है; फ्लोटिंग-पॉइंट NaN को सकारात्मक अनंत से ऊपर क्रमबद्ध करने हेतु सामान्यीकृत किया जाता है।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## इंटरफ़ेस

### Row Format v2

- `RowColumn`: कॉलम की आईडी और कॉम्पैक्ट पेलोड; `None` NULL को दर्शाता है।
- `encode_row`: छोटे रो `u8`/`u16_le` का उपयोग करते हैं; जब कोई कॉलम आईडी 255 से अधिक हो या कोई पेलोड 65535 बाइट से अधिक हो, तो यह स्वतः बड़े-रो `u32_le` पर स्विच कर जाता है।
- `encode_row_with_checksum_stream`: सामान्यीकृत कॉलम मानों को आरोही कॉलम-आईडी क्रम में स्ट्रीमिंग CRC32 में लिखता है, 5-बाइट या 9-बाइट ट्रेलर जोड़ता है, और पूरी प्रक्रिया में कोई मध्यवर्ती बफ़र आवंटित नहीं करता।
- `RowV2`: पार्सिंग के बाद, कॉलम आईडी द्वारा बाइनरी खोज करता है; `get` और `is_null` अन्य कॉलमों को डीसीरियलाइज़ नहीं करते। `verify_checksum_stream` स्ट्रीमिंग तरीके से चेकसम की पुनर्गणना करता है और उसे ट्रेलर से तुलना करता है।

### तुलनीय Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`: क्रमशः तुलनीय कुंजी एन्कोडिंग और कॉम्पैक्ट मान एन्कोडिंग उत्पन्न करते हैं; `encode_key_li` कई मानों को लगातार एन्कोड करता है।
- Comparable की एन्कोडिंग सबसे पहले `-0.0` को `+0.0` में सामान्यीकृत करती है, फिर सभी `NaN` (ऋणात्मक NaN सहित) को कैनोनिकल धनात्मक `NaN` में सामान्यीकृत करती है, और अंत में साइन बिट को पलट देती है; अतः `NaN` धनात्मक अनंत से बड़ा और स्वयं के बराबर तुलना करता है। वैल्यू एन्कोडिंग `-0.0` का साइन और मूल NaN पेलोड संरक्षित रखती है, जिससे TiKV के साथ बाइट-दर-बाइट संगतता सुनिश्चित होती है।
- `COMPACT_BYTES` में लंबाई TiKV के साइन्ड ज़िग-ज़ैग वैरिएंट का उपयोग करती है, अनसाइन्ड वैरिएंट का नहीं।

### वेक्टर

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` आयाम के बाद सतत `f32_le` मान; खाली वेक्टर `[0, 0, 0, 0]` होता है।
- निर्माण और डिकोडिंग `NaN` तथा धनात्मक/ऋणात्मक अनंत को सख्ती से अस्वीकार करते हैं।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: `f32` में संचित करते हैं, TiKV की भाँति।
- `l2_norm`: `f64` में संचित करता है, pgvector की भाँति।
- `cosine_distance`: शून्य वेक्टरों के लिए `NaN` लौटाता है।

### लॉजिकल कीज़

- `encode_i64` / `decode_i64`: बिग-एंडियन पूर्णांक, जिनमें सबसे महत्वपूर्ण साइन बिट को पलट दिया गया है।
- रो की: `b't' || encode_i64(table_id) || b"_r" || handle`।
- इंडेक्स की: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, जिसे `tail_len | 125 | 1 | 127 | u16_be(length) | handle` के रूप में एन्कोड किया जाता है; जब लंबाई 9 बाइट्स या उससे कम होती है, तो TiKV इसे पुरानी एन्कोडिंग के रूप में गलत पढ़ सकता है, इसलिए अत्यंत छोटे हैंडल को अस्वीकार कर दिया जाता है।
- `encode_scope_datum`: मोड A में, `_scope_id` को `[0x04, u64_be(scope_id)]` के रूप में एन्कोड किया जाता है; `scope_range` / `scope_index_range` उस स्कोप के लिए हाफ़-ओपन अंतराल देता है, जिसका ऊपरी सीमा `u64::MAX` को `[0x05]` के रूप में एन्कोड किया जाता है।
- `encode_memcmp` / `decode_memcmp`: TiKV के इन-मेमोरी तुलनीय स्ट्रिंग्स, जिन्हें 8-बाइट ब्लॉकों में समूहीकृत किया जाता है, शून्य-पैड किया जाता है, और जिनके बाद `0xFF - pad_bytes` मार्कर आता है।
