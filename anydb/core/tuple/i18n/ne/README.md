# anydb_tuple

PostgreSQL मानहरू र TiKV 9 भण्डारण प्रारूप (Row Format v2, Comparable Datum, `VectorFloat32`, सापेक्ष तार्किक कुञ्जीहरू) बीचको एन्कोडिङ/डिकोडिङ तह।

स्थानीय निष्पादन इन्जिन, TiKV पङ्क्ति भण्डारण र Coprocessor DAG सबैले यही तह साझा गर्छन्, जसले लेखन र पठनबीच बाइट-दर-बाइट एकरूपता सुनिश्चित गर्छ। कुञ्जीहरू सधैँ सापेक्ष तार्किक कुञ्जी हुन्छन्; `x{keyspace}` उपसर्ग `kv/tikv` द्वारा मात्र सम्मिलित वा हटाइन्छ।

## प्रयोग

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // पङ्क्ति मानहरूले सङ्कुचित v2 पेलोड प्रयोग गर्छन्; NULL स्तम्भहरूमा स्तम्भ पहिचानकर्ता मात्र दर्ता हुन्छ।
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

  // TiKV मा जस्तै, दूरी कर्नेलहरू f32 मा सञ्चित हुन्छन्।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: चिह्न बिट उल्टाइन्छ; फ्लोटिङ-पोइन्ट NaN लाई धनात्मक अनन्तभन्दा माथि क्रमबद्ध हुने गरी सामान्यीकृत गरिन्छ।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## अन्तरापृष्ठहरू

### Row Format v2

- `RowColumn`: स्तम्भको पहिचानकर्ता र सङ्कुचित पेलोड; `None` ले NULL जनाउँछ।
- `encode_row`: साना पङ्क्तिहरूले `u8`/`u16_le` प्रयोग गर्छन्; स्तम्भ पहिचानकर्ता 255 भन्दा बढी वा पेलोड 65535 बाइटभन्दा लामो हुँदा स्वचालित रूपमा ठूलो-पङ्क्ति `u32_le` मा स्विच हुन्छ।
- `encode_row_with_checksum_stream`: सामान्यीकृत स्तम्भ मानहरूलाई आरोही स्तम्भ-पहिचानकर्ता क्रममा स्ट्रिमिङ CRC32 मा लेख्छ, 5-बाइट वा 9-बाइट ट्रेलर थप्छ, र सम्पूर्ण प्रक्रियामा मध्यवर्ती बफर आवंटन गर्दैन।
- `RowV2`: पार्सिङ पछि स्तम्भ पहिचानकर्ताका आधारमा बाइनरी खोज गर्छ; `get` र `is_null` ले अन्य स्तम्भहरू डिकोड गर्दैनन्। `verify_checksum_stream` ले स्ट्रिमिङ रूपमा चेकसम पुनःगणना गरेर ट्रेलरसँग तुलना गर्छ।

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`: क्रमशः तुलनात्मक कुञ्जी एन्कोडिङ र सङ्कुचित मान एन्कोडिङ उत्पन्न गर्छन्; `encode_key_li` ले धेरै मानहरूलाई लगातार एन्कोड गर्छ।
- तुलनीय कुञ्जी एन्कोडिङले पहिले `-0.0` लाई `+0.0` मा सामान्यीकरण गर्छ, त्यसपछि सबै `NaN` (ऋणात्मक NaN समेत) लाई मानक धनात्मक `NaN` मा सामान्यीकरण गर्छ, र अन्त्यमा चिह्न बिट उल्टाउँछ; त्यसैले `NaN` धनात्मक अनन्तभन्दा ठूलो र आफैँसँग बराबर मानिन्छ। मान एन्कोडिङले `-0.0` को चिह्न र मूल NaN पेलोड कायम राख्छ, जसले TiKV सँग बाइट-दर-बाइट सङ्गति सुनिश्चित गर्छ।
- `COMPACT_BYTES` मा प्रयोग गरिएको लम्बाइ TiKV को चिह्नित जिग-ज्याग भेरिएन्ट हो, अचिह्नित भेरिएन्ट होइन।

### भेक्टरहरू

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` आयामपछि लगातार `f32_le` मानहरू; खाली भेक्टर `[0, 0, 0, 0]` हुन्छ।
- निर्माण र डिकोडिङले `NaN` तथा धनात्मक/ऋणात्मक अनन्तलाई कडाइका साथ अस्वीकार गर्छ।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV मा जस्तै `f32` मा सञ्चित गरिन्छ।
- `l2_norm`: pgvector मा जस्तै `f64` मा सञ्चित गरिन्छ।
- `cosine_distance`: शून्य भेक्टरका लागि `NaN` फिर्ता गर्छ।

### तार्किक कुञ्जीहरू

- `encode_i64` / `decode_i64`: सबैभन्दा महत्त्वपूर्ण चिह्न बिट उल्टाइएका बिग-एन्डियन पूर्णाङ्कहरू।
- पङ्क्ति कुञ्जी: `b't' || encode_i64(table_id) || b"_r" || handle`।
- सूचकी कुञ्जी: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, जसलाई `tail_len | 125 | 1 | 127 | u16_be(length) | handle` का रूपमा एन्कोड गरिन्छ; लम्बाइ 9 बाइट वा त्यसभन्दा कम हुँदा TiKV ले यसलाई पुरानो एन्कोडिङका रूपमा गलत पढ्न सक्छ, त्यसैले अत्यधिक छोटा ह्यान्डलहरू अस्वीकार गरिन्छन्।
- `encode_scope_datum`: मोड A मा, `_scope_id` लाई `[0x04, u64_be(scope_id)]` का रूपमा एन्कोड गरिन्छ; `scope_range` / `scope_index_range` ले त्यो स्कोपका लागि अर्ध-खुला अन्तराल दिन्छ, जसको माथिल्लो सीमा `u64::MAX` लाई `[0x05]` का रूपमा एन्कोड गरिन्छ।
- `encode_memcmp` / `decode_memcmp`: TiKV का इन-मेमोरी तुलनीय स्ट्रिङहरू, 8-बाइट ब्लकहरूमा समूहबद्ध, शून्य-प्याड गरिएका, र पछि `0xFF - pad_bytes` मार्करसहित।
