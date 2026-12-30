# anydb_tuple

Sreath chòdachaidh/dì-chòdachaidh eadar luachan PostgreSQL agus foirm-stòraidh TiKV 9 (foirm-lìn v2, Comparable Datum, `VectorFloat32` agus iuchraichean loidsigeach coimeasach).

Tha an einnsean giùlain ionadail, stòradh-lìn TiKV agus Coprocessor DAG uile a' co-roinn an t-sreath seo, agus mar sin thathar a' dèanamh cinnteach à co-sheirm aig ìre baithean ann an sgrìobhadh is leughadh. Tha na h-iuchraichean an-còmhnaidh nan iuchraichean loidsigeach coimeasach; chan eil ro-ràdh `x{keyspace}` ach air a chur ris no air a thoirt air falbh le `kv/tikv`.

## Cleachdadh

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Tha luachan lìn a' cleachdadh luchd-fregrachaidh v2 teann; chan eil ach ID na colbh air a chlàradh airson colbhan NULL.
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

  // Tha an t-astar air a chruinneachadh le f32, a rèir TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: thèid a' chomharra a mhalairt; thèid NaNan deàimh a chur ann an òrdugh mar gum biodh iad os cionn neo-chrìochnachd dhearbhach.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Eadar-aghaidhean

### Cruth Sreath v2

- `RowColumn`: ID na colbh agus an luchd-fregrachaidh teann; tha `None` a' ciallachadh NULL.
- `encode_row`: airson lìn bheaga, cleachdar `u8`/`u16_le`; nuair a bhios ID na colbh nas motha na 255 no an luchd-fregrachaidh nas motha na 65535 bait, thèid tionndadh gu fèin-obrachail gu foirm-lìn mhòr `u32_le`.
- `encode_row_with_checksum_stream`: sgrìobhar luachan nan colbhan, an dèidh an cur ann an òrdugh àrdachaidh a rèir ID colbh, gu CRC32 sruthach; thèid 5 no 9 bait de thùs a chur ris, gun bhùfair eadar-mheadhanach air a sònrachadh idir.
- `RowV2`: an dèidh mìneachadh, thèid lorg dàrna leth a dhèanamh a rèir ID nan colbh; cha mhìneachadh `get` agus `is_null` colbhan eile. Thèid an dearbh-aithne a-rithist a chunntadh ann an dòigh sruthach le `verify_checksum_stream`, agus thèid a choimeas ri dearbh-aithne an tùs.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: gineas iad, fa leth, còd iuchair coimeasach agus còd luach teann; faodaidh `encode_key_li` grunn luachan a chòdachadh an dèidh a chèile.
- Tha còdachadh iuchair coimeasach an toiseach a' cur `-0.0` ann an òrdugh mar `+0.0`, an uair sin a' cur a h-uile `NaN` (a' gabhail a-steach NaN àicheil) ann an òrdugh mar `NaN` dearbhach àbhaisteach, agus mu dheireadh a' malairt comharra; mar sin, tha `NaN` nas motha na neo-chrìochnachd dhearbhach agus co-ionann ris fhèin. Tha còdachadh luach, air an làimh eile, a' gleidheadh comharra `-0.0` agus luchd-fregrachaidh thùsail NaN, gus co-sheirm bait-ri-bait le TiKV a dhèanamh cinnteach.
- Tha an fhad ann an `COMPACT_BYTES` a' cleachdadh shlànu-àireamhan fad-atharraichte comharraichte TiKV, seach shlànu-àireamhan fad-atharraichte gun chomharra.

### Vectaran

- `VectorFloat32` / `VectorFloat32Ref`: air an dèanamh suas de mheud `u32_le` air a leantainn le luachan `f32_le` leantainneach; is e `[0, 0, 0, 0]` an vectar falamh.
- Tha `NaN` agus neo-chrìochnachd dhearbhach/àicheil air an diùltadh gu teann nuair a thèid an cruthachadh no an dì-chòdachadh.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: a rèir TiKV, agus iad a' cruinneachadh le `f32`.
- `l2_norm`: a rèir pgvector, agus e a' cruinneachadh le `f64`.
- `cosine_distance`: tilleadh `NaN` airson vectar neoni.

### Iuchraichean Loidhnicheach

- `encode_i64` / `decode_i64`: shlànu-àireamhan mòr-endian, agus an comharra as cudromaiche air a mhalairt.
- Iuchair sreath: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Iuchair clàr-innse: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, air a chòdachadh mar `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; nuair a tha an fhad 9 bait no nas giorra, dh'fhaodadh TiKV e a leughadh mar chòdachadh seann-sgoile, agus mar sin thèid làimhseachaidhean ro ghoirid a dhiùltadh.
- `encode_memcmp` / `decode_memcmp`: sreathan coimeasach ann an cuimhne TiKV, air an roinn ann am blocaichean 8 bait, le neoni air a chur ris airson am bloca mu dheireadh; an uair sin thèid comharra `0xFF - pad_bytes` a chur ris.
