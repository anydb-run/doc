# anydb_tuple

An t-sreath chrioptachaidh/dhì-chrioptachaidh eadar luachan PostgreSQL agus cruth stòrais TiKV 9: Cruth Sreath v2, Datum coimeasach, `VectorFloat32`, agus iuchraichean loidsigeach coimeasach.

Tha an einnsean giùlain ionadail, stòras sreathan TiKV, agus Coprocessor DAG uile a' roinn na sreatha seo, a' dèanamh cinnteach à co-chòrdadh baithe air bhaithe eadar sgrìobhaidhean agus leughaidhean. Is iuchraichean loidsigeach coimeasach a th' anns na h-iuchraichean an-còmhnaidh; chan eil am pìos-tòiseachaidh `x{keyspace}` ach air a chur ris no air a thoirt air falbh le `kv/tikv`.

## Cleachdadh

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Tha luachan sreath a' cleachdadh luchdan v2 teann; chan eil colbhan NULL a' clàradh ach ID na colbh.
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

  // Cruinnicheadh eadar-dhealachaidhean ann an f32, mar a tha e ann an TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum coimeasach: thèid bit a' chomharraidh a thionndadh; thèid NaN deàrnaichte a cho-aonachadh gus an urrainn dha a bhith os cionn neo-chrìochnachd dheimhinneach ann an òrdugh.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Eadar-aghaidhean

### Cruth Sreath v2

- `RowColumn`: ID colbh agus luchd teann; tha `None` a' comharrachadh NULL.
- `encode_row`: cleachdaidh sreathan beaga `u8`/`u16_le`; nuair a bhios ID colbh nas motha na 255 no nuair a bhios luchd nas motha na 65535 bait, tionndaidhidh e gu fèin-obrachail gu `u32_le` airson sreathan mòra.
- `encode_row_with_checksum_stream`: sgrìobhaidh e luachan colbh co-aonaithe ann an òrdugh àrdachaidh ID colbh a-steach do CRC32 sruthach, cuiridh e tràilair 5-bhait no 9-bhait ris, agus cha chleachd e buffer eadar-mheadhanach idir.
- `RowV2`: às dèidh parsachaidh, nì e rannsachadh dàrna le ID colbh; cha dhì-chrioptaich `get` agus `is_null` colbhan eile. Nì `verify_checksum_stream` an checksum a-rithist ann an dòigh sruthach agus coimeasaichidh e ris an tràilair.

### Datum coimeasach

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: gineadh crioptachadh iuchair coimeasach agus crioptachadh luach teann, fa leth; nì `encode_key_li` iuchraichean ioma-luach a chrioptachadh an dèidh a chèile.
- Tha còdachadh iuchair coimeasach an toiseach ag àbhaisteachadh `-0.0` gu `+0.0`, an uair sin ag àbhaisteachadh gach `NaN` (a’ gabhail a-steach NaN àicheil) gu `NaN` dearbhach canonaigeach, agus mu dheireadh ag tionndadh bhìot a’ chomharrain; mar sin tha `NaN` nas motha na neo-chrìochnachd dhearbhach agus co-ionann ris fhèin. Tha còdachadh luachan a’ gleidheadh comharra `-0.0` agus phàidheadair NaN thùsail, a’ dèanamh cinnteach à co-chòrdadh byte air byte le TiKV.
- Tha an fad ann an `COMPACT_BYTES` a’ cleachdadh varint zig-zag comharraichte TiKV, chan e varint gun chomharra.

### Vectaran

- `VectorFloat32` / `VectorFloat32Ref`: tomhas `u32_le` air a leantainn le luachan `f32_le` leantainneach; is e `[0, 0, 0, 0]` vectar falamh.
- Tha togail agus de-chòdachadh a’ diùltadh `NaN` agus neo-chrìochnachd dhearbhach/àicheil gu teann.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: cruinnichidh iad ann an `f32`, mar a tha ann an TiKV.
- `l2_norm`: cruinnichidh e ann an `f64`, mar a tha ann an pgvector.
- `cosine_distance`: bidh e a’ tilleadh `NaN` airson vectaran neoni.

### Iuchraichean Loidhnicheach

- `encode_i64` / `decode_i64`: slàn-àireamhan big-endian le bhìot comharra as cudromaiche air a tionndadh.
- Iuchair sreath: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Iuchair clàr-amais: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, air a chòdachadh mar `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; nuair a tha an fad 9 bhait no nas lugha, dh’fhaodadh TiKV a leughadh ceàrr mar a’ chòdachadh seann-stoidhle, agus mar sin thèid làimhseachaidhean ro ghoirid a dhiùltadh.
- `encode_scope_datum`: ann am Mode A, thèid `_scope_id` a chòdachadh mar `[0x04, u64_be(scope_id)]`; bheir `scope_range` / `scope_index_range` an t-eadar-ama leth-fhosgailte airson an raoin sin, le `u64::MAX` air a chòdachadh mar `[0x05]` mar chrìoch àrd.
- `encode_memcmp` / `decode_memcmp`: sreathan coimeasach TiKV san chuimhne, air am buidheannadh ann am blocaichean 8 bhait, air am pàdadh le neoni, agus air am leantainn le comharrachadh `0xFF - pad_bytes`.
