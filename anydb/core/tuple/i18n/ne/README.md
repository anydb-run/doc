# anydb_tuple

PostgreSQL मान र TiKV 9 स्टोरेज प्रारूपबीचको एन्कोड/डिकोड तह: Row Format v2, तुलना योग्य Datum, `VectorFloat32` र सापेक्ष तार्किक कुञ्जी।

स्थानीय निष्पादन इन्जिन, TiKV पङ्क्ति भण्डारण र Coprocessor DAG ले यो तह साझा गर्छन्, लेखन र पठनलाई बाइट-दर-बाइट एकरूप राख्छन्। कुञ्जी सधैँ सापेक्ष तार्किक कुञ्जी हुन्, `x{keyspace}` उपसर्ग केवल `kv/tikv` द्वारा सम्मिलित वा हटाइन्छ।

## प्रयोग

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // पङ्क्ति मानहरूले सङ्कुचित v2 पेलोड प्रयोग गर्छन्; NULL स्तम्भमा केवल स्तम्भ ID रेकर्ड गरिन्छ।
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

  // दूरी कोर TiKV अनुसार f32 मा जोडिन्छ।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // तुलना योग्य Datum: चिह्न बिट उल्टिन्छ, फ्लोटिङ-पोइन्ट NaN लाई नियमित बनाएपछि धनात्मक अनन्तभन्दा माथि राखिन्छ।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## इन्टरफेस

### पङ्क्ति प्रारूप v2

- `RowColumn`: एउटा स्तम्भको ID र सङ्कुचित पेलोड; `None` ले NULL जनाउँछ।
- `encode_row`: साना पङ्क्तिहरूमा `u8`/`u16_le` प्रयोग गरिन्छ; स्तम्भ ID 255 भन्दा बढी वा पेलोड 65535 बाइटभन्दा लामो भएमा स्वतः ठूला पङ्क्तिका `u32_le` मा स्विच गरिन्छ।
- `encode_row_with_checksum_stream`: स्तम्भ ID को आरोही क्रममा नियमित स्तम्भ मानहरूलाई स्ट्रिमिङ CRC32 मा लेख्छ, 5 वा 9 बाइटको अन्त्य भाग थप्छ, र सम्पूर्ण प्रक्रियामा मध्यवर्ती बफर आवंटन गर्दैन।
- `RowV2`: विश्लेषणपछि स्तम्भ ID अनुसार द्विआधारी खोज गरिन्छ; `get` र `is_null` ले अन्य स्तम्भहरू डिकोड गर्दैनन्; `verify_checksum_stream` ले स्ट्रिमिङमा पुनःगणना गरेर अन्त्य भागसँग तुलना गर्छ।

### तुलना योग्य Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`: क्रमशः तुलना योग्य कुञ्जी एन्कोडिङ र सङ्कुचित मान एन्कोडिङ उत्पन्न गर्छन्; `encode_key_li` ले धेरै मानहरूलाई लगातार एन्कोड गर्छ।
- तुलना योग्य कुञ्जी एन्कोडिङले पहिले `-0.0` लाई `+0.0` मा नियमित बनाउँछ, त्यसपछि सबै `NaN` (ऋणात्मक NaN समेत) लाई धनात्मक मानक `NaN` मा नियमित बनाउँछ, अन्त्यमा चिह्न बिट उल्टाउँछ; त्यसैले `NaN` धनात्मक अनन्तभन्दा ठूलो र आफैँसँग बराबर हुन्छ। मान एन्कोडिङले `-0.0` को चिह्न र मूल NaN पेलोड कायम राख्छ, TiKV सँग बाइट-दर-बाइट एकरूप छ।
- `COMPACT_BYTES` को लम्बाइमा TiKV को चिह्नयुक्त zig-zag varint प्रयोग गरिन्छ, अचिह्नयुक्त varint होइन।

### भेक्टर

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` आयाम पछि लगातार `f32_le`; खाली भेक्टर `[0, 0, 0, 0]` हुन्छ।
- निर्माण र डिकोडिङले `NaN` र धनात्मक/ऋणात्मक अनन्तलाई कडाइका साथ अस्वीकार गर्छ।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV अनुसार `f32` मा जोडिन्छन्।
- `l2_norm`: pgvector अनुसार `f64` मा जोडिन्छ।
- `cosine_distance`: शून्य भेक्टरले `NaN` फर्काउँछ।

### तार्किक कुञ्जी

- `encode_i64` / `decode_i64`: उच्चतम चिह्न बिट उल्टाइएको big-endian पूर्णाङ्क।
- पङ्क्ति कुञ्जी: `b't' || encode_i64(table_id) || b"_r" || handle`।
- सूचकी कुञ्जी: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || स्तम्भ मान || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(लम्बाइ) | handle`; लम्बाइ 9 बाइटभन्दा बढी नहुँदा TiKV ले यसलाई पुरानो एन्कोडिङका रूपमा गलत पढ्न सक्छ, त्यसैले अत्यन्त छोटा handle अस्वीकार गरिन्छ।
- `encode_scope_datum`: Mode A को `_scope_id` लाई `[0x04, u64_be(scope_id)]` को रूपमा एन्कोड गरिन्छ; `scope_range` / `scope_index_range` ले त्यो scope को अर्ध-खुला अन्तराल दिन्छ, `u64::MAX` को माथिल्लो सीमा `[0x05]` हो।
- `encode_memcmp` / `decode_memcmp`: TiKV मेमोरी-तुलना योग्य स्ट्रिङ, प्रत्येक 8 बाइटको समूहमा शून्य पूरक गरी `0xFF - पूरक बाइट सङ्ख्या` चिह्न लेखिन्छ।
