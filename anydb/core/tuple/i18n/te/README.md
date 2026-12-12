# anydb_tuple

PostgreSQL విలువలు మరియు TiKV 9 నిల్వ ఫార్మాట్ మధ్య ఎన్‌కోడింగ్/డీకోడింగ్ పొర: Row Format v2, పోల్చదగిన Datum, `VectorFloat32` మరియు సాపేక్ష తార్కిక కీలు.

స్థానిక నిర్వహణ ఇంజిన్, TiKV వరుస నిల్వ మరియు Coprocessor DAG ఈ పొరను ఉమ్మడిగా పంచుకుంటాయి, రాయడం మరియు చదవడం బైట్‌లవరకు సమానంగా ఉండేలా నిర్ధారిస్తాయి. కీలు ఎల్లప్పుడూ సాపేక్ష తార్కిక కీలే; `x{keyspace}` ప్రీఫిక్స్‌ను `kv/tikv` మాత్రమే జోడిస్తుంది లేదా తీసివేస్తుంది.

## ఉపయోగం

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // వరుస విలువలు సంక్షిప్త v2 పేలోడ్‌ను ఉపయోగిస్తాయి; NULL నిలువులలో నిలువు ID మాత్రమే నమోదవుతుంది.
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

  // దూర కర్నెల్‌లు TiKVలో వాడే f32తో సంచితం చేయబడతాయి.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // పోల్చదగిన Datum: సైన్ బిట్ తిప్పివేయడం; ఫ్లోటింగ్-పాయింట్ NaNలను నార్మలైజ్ చేసిన తర్వాత వాటిని ధన అనంతం కంటే ఎక్కువ స్థానంలో ఉంచడం.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ఇంటర్‌ఫేస్

### వరుస ఫార్మాట్ v2

- `RowColumn`: ఒక నిలువు నిలువు ID మరియు సంక్షిప్త పేలోడ్; `None` అంటే NULL.
- `encode_row`: చిన్న వరుసులకు `u8`/`u16_le` ఉపయోగిస్తుంది; నిలువు ID 255 దాటినప్పుడు లేదా పేలోడ్ 65535 బైట్లు దాటినప్పుడు స్వయంచాలకంగా పెద్ద వరుసులకు అవసరమైన `u32_le`కు మారుతుంది.
- `encode_row_with_checksum_stream`: నిలువు IDలను ఆరోహణ క్రమంలో నార్మలైజ్ చేసి, వాటి విలువలను స్ట్రీమింగ్ CRC32కు వ్రాస్తుంది; తర్వాత 5 లేదా 9 బైట్ల టెయిల్‌ను జోడిస్తుంది. మొత్తం ప్రక్రియలో మధ్యస్థ బఫర్‌ను కేటాయించదు.
- `RowV2`: పార్స్ చేసిన తర్వాత నిలువు IDల ఆధారంగా బైనరీ సెర్చ్ చేస్తుంది; `get` మరియు `is_null` ఇతర నిలువులను డీసీరియలైజ్ చేయవు. `verify_checksum_stream` స్ట్రీమింగ్‌గా చెక్‌సమ్‌ను మళ్లీ గణించి టెయిల్‌తో పోలుస్తుంది.

### పోల్చదగిన Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: వరుసగా పోల్చదగిన కీ ఎన్‌కోడింగ్ మరియు సంక్షిప్త విలువ ఎన్‌కోడింగ్‌ను రూపొందిస్తాయి; `encode_key_li` అనేక విలువలను వరుసగా ఎన్‌కోడ్ చేస్తుంది.
- పోల్చదగిన కీ ఎన్‌కోడింగ్ ముందుగా `-0.0`ను `+0.0`కు నార్మలైజ్ చేస్తుంది; తర్వాత అన్ని `NaN`లను (ఋణ NaNలతో సహా) ధన ప్రామాణిక `NaN`కు నార్మలైజ్ చేసి, చివరగా సైన్ బిట్‌ను తిప్పివేస్తుంది. అందువల్ల `NaN` ధన అనంతం కంటే పెద్దదిగా ఉంటుంది మరియు తనకు తానే సమానంగా ఉంటుంది. విలువ ఎన్‌కోడింగ్ `-0.0` సైన్‌ను మరియు మూల NaN పేలోడ్‌ను సంరక్షిస్తుంది; ఇది TiKVతో బైట్‌లవరకు సరిగ్గా సమానంగా ఉంటుంది.
- `COMPACT_BYTES` పొడవుకు అన్‌సైన్డ్ varint బదులు TiKVలోని సైన్డ్ zig-zag varintను ఉపయోగిస్తారు.

### వెక్టర్లు

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` డైమెన్షన్‌తో పాటు వరుసగా `f32_le`లు ఉంటాయి; ఖాళీ వెక్టర్ `[0, 0, 0, 0]`గా ఉంటుంది.
- నిర్మాణం మరియు డీకోడింగ్ సమయంలో `NaN`లు, ధన/ఋణ అనంతాలను కఠినంగా తిరస్కరిస్తాయి.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKVలో వాడే `f32`తో సంచితం చేయబడతాయి.
- `l2_norm`: pgvectorలో వాడే `f64`తో సంచితం చేయబడుతుంది.
- `cosine_distance`: శూన్య వెక్టర్‌కు `NaN`ను తిరిగి ఇస్తుంది.

### తార్కిక కీలు

- `encode_i64` / `decode_i64`: అత్యున్నత సైన్ బిట్‌ను తిప్పివేసిన big-endian పూర్ణాంకం.
- వరుస కీ: `b't' || encode_i64(table_id) || b"_r" || handle`.
- ఇండెక్స్ కీ: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || నిలువు విలువలు || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`; `tail_len | 125 | 1 | 127 | u16_be(పొడవు) | handle`. పొడవు 9 బైట్లు దాటకపోతే TiKV దాన్ని పాత ఎన్‌కోడింగ్‌గా తప్పుగా చదివే అవకాశం ఉంది; అందువల్ల చాలా చిన్న handleలను తిరస్కరిస్తుంది.
- `encode_scope_datum`: Mode Aలోని `_scope_id`ను `[0x04, u64_be(scope_id)]`గా ఎన్‌కోడ్ చేస్తుంది; `scope_range` / `scope_index_range` ఆ scopeకు సంబంధించిన సెమీ-ఓపెన్ ఇంటర్వల్‌ను ఇస్తాయి; `u64::MAX` పై హద్దు `[0x05]`గా ఉంటుంది.
- `encode_memcmp` / `decode_memcmp`: TiKV మెమరీలో పోల్చదగిన స్ట్రింగ్‌లు; ప్రతి 8 బైట్లకు ఒక గ్రూప్‌గా, శూన్యాలతో పూరించి `0xFF - పూరణ బైట్ల సంఖ్య` మార్కర్‌ను వ్రాస్తారు.
