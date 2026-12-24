# anydb_tuple

PostgreSQL के मानों और TiKV 9 स्टोरेज फ़ॉर्मैट (रो फ़ॉर्मैट v2, Comparable Datum, `VectorFloat32` तथा सापेक्ष लॉजिकल कीज़) के बीच एन्कोडिंग/डिकोडिंग परत।

लोकल एग्ज़ीक्यूशन इंजन, TiKV रो स्टोरेज और Coprocessor DAG तीनों इस परत को साझा करते हैं, जिससे लेखन और पठन की बाइट-स्तरीय संगति सुनिश्चित होती है। कीज़ हमेशा सापेक्ष लॉजिकल कीज़ होती हैं; `x{keyspace}` प्रीफ़िक्स केवल `kv/tikv` द्वारा ही डाला या हटाया जाता है।

## उपयोग

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // रो मानों के लिए कॉम्पैक्ट v2 पेलोड का उपयोग किया जाता है; NULL कॉलम में केवल कॉलम ID दर्ज की जाती है।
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

  // दूरी की गणना f32 से की जाती है, जो TiKV के अनुरूप है।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: चिह्न बिट को उलटा किया जाता है; फ़्लोटिंग-पॉइंट NaN को सामान्यीकृत करके धनात्मक अनंत से ऊपर क्रमबद्ध किया जाता है।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## इंटरफ़ेस

### Row Format v2

- `RowColumn`: कॉलम की ID और कॉम्पैक्ट पेलोड; `None` का अर्थ NULL है।
- `encode_row`: छोटे रो के लिए `u8`/`u16_le` का उपयोग किया जाता है; जब कॉलम ID 255 से अधिक हो या पेलोड 65535 बाइट से अधिक हो, तो स्वचालित रूप से बड़े रो फ़ॉर्मैट `u32_le` पर स्विच किया जाता है।
- `encode_row_with_checksum_stream`: सामान्यीकृत कॉलम मानों को कॉलम ID के आरोही क्रम में स्ट्रीमिंग CRC32 में लिखता है, फिर 5 या 9 बाइट का टेलर जोड़ता है; पूरी प्रक्रिया में कोई मध्यवर्ती बफ़र आवंटित नहीं किया जाता।
- `RowV2`: पार्सिंग के बाद कॉलम ID के आधार पर बाइनरी खोज की जाती है; `get` और `is_null` अन्य कॉलमों को डीसीरियलाइज़ नहीं करते। `verify_checksum_stream` स्ट्रीमिंग तरीके से चेकसम की पुनर्गणना करता है और उसकी तुलना टेलर चेकसम से करता है।

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`: क्रमशः तुलनीय कुंजी एन्कोडिंग और सान्द्र मान एन्कोडिंग उत्पन्न करते हैं; `encode_key_li` एक के बाद कई मान एन्कोड कर सकता है।
- तुलनीय कुंजी एन्कोडिंग सर्वप्रथम `-0.0` को `+0.0` में सामान्यीकृत करती है, फिर सभी `NaN` (ऋणात्मक NaN सहित) को मानक धनात्मक `NaN` में सामान्यीकृत करती है, और अंत में चिह्न बिट को उलट देती है; इसलिए `NaN` धनात्मक अनंत से बड़ा होता है और स्वयं के बराबर होता है। मान एन्कोडिंग `-0.0` का चिह्न और मूल NaN पेलोड कायम रखती है, जिससे TiKV के साथ बाइट-दर-बाइट समानता सुनिश्चित होती है।
- `COMPACT_BYTES` में लंबाई के लिए TiKV के सांकेतिक ज़िग-ज़ैग चर-लंबाई पूर्णांक का उपयोग किया जाता है, न कि असंकेतिक चर-लंबाई पूर्णांक का।

### वेक्टर

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` आयाम के बाद लगातार `f32_le` मानों से संरचित; खाली सदिश `[0, 0, 0, 0]` होता है।
- निर्माण और डिकोडिंग के दौरान `NaN` तथा धनात्मक/ऋणात्मक अनंत को सख़्ती से अस्वीकार किया जाता है।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV के अनुरूप, `f32` द्वारा योग किया जाता है।
- `l2_norm`: pgvector के अनुरूप, `f64` द्वारा योग किया जाता है।
- `cosine_distance`: शून्य सदिश के लिए `NaN` लौटाता है।

### लॉजिकल कीज़

- `encode_i64` / `decode_i64`: बड़ा-अंत पूर्णांक, और सर्वोच्च महत्वपूर्ण चिह्न बिट को उलट दिया जाता है।
- रो की: `b't' || encode_i64(table_id) || b"_r" || handle`।
- इंडेक्स कुंजी: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, एन्कोडिंग `tail_len | 125 | 1 | 127 | u16_be(length) | handle` में; जब लंबाई 9 बाइट या उससे कम हो, तो TiKV इसे पुराने संस्करण की एन्कोडिंग की तरह गलती से पढ़ सकता है, इसलिए अत्यंत छोटे हैंडल को अस्वीकार कर दिया जाता है।
- `encode_memcmp` / `decode_memcmp`：TiKV की मेमोरी-तुलनीय स्ट्रिंग्स, जिन्हें 8-बाइट ब्लॉकों में विभाजित किया जाता है; अपर्याप्त भाग को शून्य से भरा जाता है और उसके बाद `0xFF - pad_bytes` मार्कर जोड़ा जाता है।
