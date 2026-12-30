# anydb_tuple

PostgreSQL విలువలు మరియు TiKV 9 నిల్వ ఫార్మాట్‌లు (రో ఫార్మాట్ v2, Comparable Datum, `VectorFloat32`, మరియు సాపేక్ష లాజికల్ కీలు) మధ్య ఎన్‌కోడింగ్/డీకోడింగ్ పొర.

స్థానిక నిర్వహణ ఇంజిన్, TiKV రో స్టోరేజ్ మరియు Coprocessor DAG అన్నీ ఈ పొరను పంచుకుంటాయి; తద్వారా రాత మరియు చదవరి బైట్-స్థాయిలో సరిపోలుతాయి. కీలు ఎల్లప్పుడూ సాపేక్ష లాజికల్ కీలుగా ఉంటాయి; `x{keyspace}` ప్రీఫిక్స్‌ను `kv/tikv` మాత్రమే చేర్చుతుంది లేదా తొలగిస్తుంది.

## ఉపయోగం

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // రో విలువలు సంకుచిత v2 పేలోడ్‌ను ఉపయోగిస్తాయి; NULL కాలమ్‌ల కోసం కాలమ్ ID మాత్రమే నమోదు చేయబడుతుంది.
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

  // దూరం కర్నెల్ f32తో సంచితం చేయబడుతుంది, ఇది TiKVతో సరిపోలుతుంది.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: సైన్ బిట్ తిరుగుతుంది; ఫ్లోటింగ్-పాయింట్ NaNలను సాధారణీకరించి ధన అనంతం కంటే ఎక్కువగా క్రమబద్ధీకరిస్తుంది.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ఇంటర్‌ఫేస్‌లు

### Row Format v2

- `RowColumn`: కాలమ్ యొక్క ID మరియు సంకుచిత పేలోడ్; `None` అంటే NULL.
- `encode_row`: చిన్న రోలు `u8`/`u16_le`ను ఉపయోగిస్తాయి; కాలమ్ ID 255 దాటినప్పుడు లేదా పేలోడ్ 65535 బైట్లు దాటినప్పుడు, స్వయంచాలకంగా పెద్ద రో ఫార్మాట్ `u32_le`కు మారుతుంది.
- `encode_row_with_checksum_stream`: కాలమ్ IDలు ఆరోహణ క్రమంలో ఉండేలా సాధారణీకరించిన కాలమ్ విలువలను స్ట్రీమింగ్ CRC32కు రాసి, 5 లేదా 9 బైట్ల టెయిల్‌ను జోడిస్తుంది; మధ్యస్థ బఫర్‌ను అసలు కేటాయించదు.
- `RowV2`: పార్స్ చేసిన తర్వాత కాలమ్ IDల ఆధారంగా బైనరీ సెర్చ్ చేస్తుంది; `get` మరియు `is_null` ఇతర కాలమ్‌లను డీసీరియలైజ్ చేయవు. `verify_checksum_stream` స్ట్రీమి

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`：రుసంగా పోల్చదగిన కీ ఎన్‌కోడింగ్ మరియు సంక్షిప్త విలువ ఎన్‌కోడింగ్‌ను ఉత్పత్తి చేస్తాయి; `encode_key_li` బహు విలువలను వరుసగా ఎన్‌కోడ్ చేయగలదు.
- పోల్చదగిన కీ ఎన్‌కోడింగ్ ముందుగా `-0.0`ను `+0.0`గా సమానీయం చేస్తుంది, ఆపై అన్ని `NaN`లను (రుణాత్మక NaNలతో సహా) ప్రామాణిక ధన `NaN`గా సమానీయం చేసి, చివరగా గుర్తు బిట్‌ను తిప్పేస్తుంది; అందువల్ల `NaN` ధన అనంతం కంటే పెద్దది మరియు తనకు తానే సమానం. విలువ ఎన్‌కోడింగ్ `-0.0` యొక్క గుర్తు మరియు మూల NaN పేలోడ్‌ను నిలుపుకొని, TiKVతో బైట్-బైట్ అనుగుణతను నిర్ధారిస్తుంది.
- `COMPACT_BYTES`లో పొడవు, అన్‌సైన్డ్ వేరియబుల్-లెంగ్త్ పూర్ణాంకం కాకుండా TiKV యొక్క సైన్డ్ జిగ్-జాగ్ వేరియబుల్-లెంగ్త్ పూర్ణాంకాన్ని ఉపయోగిస్తుంది.

### వెక్టర్లు

- `VectorFloat32` / `VectorFloat32Ref`：`u32_le` డైమెన్షన్ తర్వాత వరుసగా వచ్చే `f32_le` విలువలతో ఏర్పడుతుంది; ఖాళీ వెక్టర్ `[0, 0, 0, 0]`.
- నిర్మాణం మరియు డీకోడింగ్ సమయంలో `NaN` మరియు ధన/రుణాత్మక అనంతాలను కఠినంగా తిరస్కరిస్తుంది.
- `l1_distance`、`l2_distance`、`inner_product`、`negative_inner_product`：TiKVతో అనుగుణంగా, `f32` సమకలనాన్ని ఉపయోగిస్తాయి.
- `l2_norm`：pgvectorతో అనుగుణంగా, `f64` సమకలనాన్ని ఉపయోగిస్తుంది.
- `cosine_distance`：శూన్య వెక్టర్‌కు `NaN`ను తిరిగి ఇస్తుంది.

### లాజికల్ కీలు

- `encode_i64` / `decode_i64`：బిగ్-ఎండియన్ పూర్ణాంకం, మరియు అత్యధిక తీవ్రత గుర్తు బిట్‌ను తిప్పారు.
- రో కీ: `b't' || encode_i64(table_id) || b"_r" || handle`.
- ఇండెక్స్ కీ：`b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`：`IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(length) | handle`గా ఎన్‌కోడ్ చేస్తారు; పొడవు 9 బైట్లు లేదా అంతకంటే తక్కువగా ఉన్నప్పుడు, TiKV దీనిని పాత వెర్షన్ ఎన్‌కోడింగ్‌గా తప్పుగా అర్థం చేసుకోవచ్చు, అందుకటి చాలా స్వల్ప హ్యాండ్లేలు తిరస్కరించబడతాయి.
- `encode_memcmp` / `decode_memcmp`：TiKV మెమరీ-పోల్చదగిన స్ట్రింగ్‌లు, 8 బైట్ బ్లాక్‌లుగా విభజిస్తాయి, తక్కువ భాగాన్ని సున్నాలతో నింపి, తర్వాత `0xFF - pad_bytes` మార్కర్‌ను జోడిస్తాయి.
