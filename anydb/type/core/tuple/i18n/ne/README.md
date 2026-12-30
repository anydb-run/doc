# anydb_tuple

PostgreSQL मानहरू र TiKV 9 स्टोरेज प्रारूपहरू (रो फर्म्याट v2, Comparable Datum, `VectorFloat32` तथा सापेक्ष लोजिकल कुञ्जीहरू) बीचको एन्कोडिङ/डिकोडिङ तह।

स्थानीय निष्पादन इन्जिन, TiKV रो स्टोरेज र Coprocessor DAG सबैले यस तहलाई साझा गर्छन्, जसले लेखन र पढाइको बाइट-स्तरीय सङ्गति सुनिश्चित गर्छ। कुञ्जीहरू सधैँ सापेक्ष लोजिकल कुञ्जी हुन्छन्; `x{keyspace}` उपसर्ग केवल `kv/tikv` द्वारा सम्मिलित वा हटाइन्छ।

## प्रयोग

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // रो मानहरूले सङ्कुचित v2 पेलोड प्रयोग गर्छन्; NULL स्तम्भहरूमा केवल स्तम्भ ID दर्ज गरिन्छ।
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

  // दूरी f32 मा जोडिन्छ, जुन TiKV सँग सङ्गत छ।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: चिह्न बिट उल्टाइन्छ; फ्लोटिङ-पोइन्ट NaN हरूलाई धनात्मक अनन्तभन्दा माथि क्रमबद्ध हुने गरी मानकीकृत गरिन्छ।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## अन्तरापृष्ठहरू

### Row Format v2

- `RowColumn`: स्तम्भको ID र सङ्कुचित पेलोड; `None` ले NULL जनाउँछ।
- `encode_row`: साना रोहरूमा `u8`/`u16_le` प्रयोग गरिन्छ; स्तम्भ ID 255 भन्दा बढी वा पेलोड 65535 बाइटभन्दा बढी भएमा स्वतः ठूला रो फर्म्याट `u32_le` मा स्विच गरिन्छ।
- `encode_row_with_checksum_stream`: मानकीकृत स्तम्भ मानहरूलाई स्तम्भ ID को आरोही क्रममा स्ट्रिमिङ CRC32 मा लेख्छ, अनि 5 वा 9 बाइटको टेलर जोड्छ; यस पूरै प्रक्रियामा कुनै मध्यवर्ती बफर आवंटित गरिँदैन।
- `RowV2`: पार्स गरेपछि स्तम्भ ID अनुसार द्विआधारी खोज गरिन्छ; `get` र `is_null` ले अन्य स्तम्भहरूलाई डिकोड गर्दैनन्। `verify_checksum_stream` ले स्ट्रिमिङ रूपमा चेकसम पुनर्गणना गरेर त्यसलाई टेलर चेकसमसँग तुलना गर्छ।

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`: क्रमशः तुलना योग्य कुञ्जी एन्कोडिङ र सङ्कुचित मान एन्कोडिङ तयार गर्छन्; `encode_key_li` ले लगातार धेरै मानहरू एन्कोड गर्न सक्छ।
- तुलनायोग्य कुञ्जी एन्कोडिङले पहिले `-0.0` लाई `+0.0` मा सामान्यीकरण गर्छ, त्यसपछि सबै `NaN` (ऋणात्मक NaN समेत) लाई मानकीकृत धनात्मक `NaN` मा सामान्यीकरण गर्छ, अन्त्यमा चिह्न बिट उल्टाउँछ; त्यसैले `NaN` धनात्मक अनन्तभन्दा ठूलो हुन्छ र आफैँसँग बराबर हुन्छ। मान एन्कोडिङले भने `-0.0` को चिह्न र मूल NaN पेलोड कायम राख्छ, जसले TiKV सँग बाइट-दर-बाइट सङ्गति सुनिश्चित गर्छ।
- `COMPACT_BYTES` मा लम्बाइका लागि TiKV को चिह्नयुक्त zig-zag परिवर्तनीय-लम्बाइ पूर्णाङ्क प्रयोग गरिन्छ, अचिह्न परिवर्तनीय-लम्बाइ पूर्णाङ्क होइन।

### भेक्टरहरू

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` आयामपछि लगातार `f32_le` मानहरू हुन्छन्; खाली भेक्टर `[0, 0, 0, 0]` हुन्छ।
- निर्माण र डिकोडिङ गर्दा `NaN` तथा धनात्मक/ऋणात्मक अनन्तलाई कडाइका साथ अस्वीकार गरिन्छ।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV सँग सङ्गत हुने गरी `f32` प्रयोग गरी जोड गरिन्छ।
- `l2_norm`: pgvector सँग सङ्गत हुने गरी `f64` प्रयोग गरी जोड गरिन्छ।
- `cosine_distance`: शून्य भेक्टरका लागि `NaN` फर्काउँछ।

### तार्किक कुञ्जीहरू

- `encode_i64` / `decode_i64`: बिग-एन्डियन पूर्णाङ्क हुन्, र उच्चतम कार्यशील चिह्न बिट उल्टाइएको हुन्छ।
- पङ्क्ति कुञ्जी: `b't' || encode_i64(table_id) || b"_r" || handle`।
- सूचकी कुञ्जी: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1` हो, जसलाई `tail_len | 125 | 1 | 127 | u16_be(length) | handle` का रूपमा एन्कोड गरिन्छ; लम्बाइ 9 बाइट वा त्यसभन्दा छोटो हुँदा TiKV ले यसलाई पुरानो संस्करणको एन्कोडिङ भनेर गलत पढ्न सक्ने भएकाले अत्यन्त छोटा ह्यान्डलहरू अस्वीकार गरिन्छन्।
- `encode_memcmp` / `decode_memcmp`: TiKV का मेमोरी-तुलनायोग्य स्ट्रिङ, 8 बाइटका खण्डमा विभाजन गरिन्छ, कमी भएको भागलाई शून्यले पूर्ण गरी त्यसपछि `0xFF - pad_bytes` ट्याग राखिन्छ।
