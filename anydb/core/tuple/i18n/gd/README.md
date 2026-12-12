# anydb_tuple

Seata chòd-chriochan eadar luachan PostgreSQL agus cruth-stòraidh TiKV 9: Row Format v2, Datum so-choimeasach, `VectorFloat32` agus euchlannan lògach coimeasach.

Tha an t-inneal-ruit ionadail, stòradh-rèidh TiKV agus DAG Coprocessor a' cleachdadh na seata seo còmhla, a' dèanamh cinnteach gu bheil sgrìobhadh agus leughadh co-ionann gu baid. Tha gach euchlann na euchlann lògach coimeasach; chan eil roimh-thaghadh `x{keyspace}` air a chur no air a thoirt air falach ach le `kv/tikv`.

## Cleachdadh

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Tha luachan rèidh a' cleachdadh cùl-lluadh v2 teth, chan eil colbhan NULL a' clàradh ach ID an cholbha.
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

  // Tha niùclas astair a' cruinneachadh le f32 a rèir TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum so-choimeasach: tha bit comharra air a thionndadh, tha NaN flota air a nàdarachadh agus air a shuidheachadh os cionn infinity dearbhach.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Eadar-aghaidh

### Cruth-rèidh v2

- `RowColumn`: ID an cholbha agus cùl-lluadh teth aon cholbha, `None` a' ciallachadh NULL.
- `encode_row`: tha rèidean beaga a' cleachdadh `u8`/`u16_le`; nuair a tha ID an cholbha thar 255 no cùl-lluadh thar 65535 byte, tha e a' tionndadh gu fèin-ghluasadach gu rèidh mòr `u32_le`.
- `encode_row_with_checksum_stream`: a' sgrìobhadh luachan colbha nàdarach ann an òrdugh àrdachaidh ID colbha gu CRC32 sruthadach, a' cur crìoch 5 no 9 bytes, gun bhufradh eadar-mheadhanach air a sgeuladh.
- `RowV2`: às dèidh parsach, lorg daitheach a rèir ID colbha; chan eil `get` no `is_null` a' dèanamh deserialiseachd air colbhan eile; tha `verify_checksum_stream` a' ath-rèiteachadh gu sruthadach agus a' coimeas a' chrìche.

### Datum so-choimeasach

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: a' gineadh còd eùchlair so-choimeasach agus còd luach teth fa leth; tha `encode_key_li` a' còdachadh iomadh luach gu leantainneach.
- Tha còd eùchlair so-choimeasach a' nàdarachadh `-0.0` gu `+0.0` an toiseach, an uairsin a' nàdarachadh gach `NaN` (a' gabhail a-steach NaN àicheil) gu `NaN` dearbhach stannardach, agus a' tionndadh bit comharra mu dheireadh; mar sin tha `NaN` nas motha na infinity dearbhach agus co-ionann ris fhèin. Tha còd luach a' cumail comharra `-0.0` agus cùl-lluadh NaN tùsail, co-ionann ri TiKV gu baid.
- Tha fad `COMPACT_BYTES` a' cleachdadh varint zig-zag le comharra TiKV, seach varint gun chomharra.

### Beactar

- `VectorFloat32` / `VectorFloat32Ref`: tomhas-lùb `u32_le` le `f32_le` leantainneach; beactar falamh `[0, 0, 0, 0]`.
- Tha cruthachadh agus criochadh a' dhiùltadh `NaN` agus infinity dearbhach/àicheil gu teann.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: a' cruinneachadh le `f32` a rèir TiKV.
- `l2_norm`: a' cruinneachadh le `f64` a rèir pgvector.
- `cosine_distance`: tha beactar niallas a' tilgeil `NaN`.

### Euchlannan lògach

- `encode_i64` / `decode_i64`: slàn-àireamh big-endian le bit comharra as àirde air a thionndadh.
- Euchlann-rèidh: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Euchlann-innse: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || luach colbha || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(fad) | handle`; nuair a tha fad 9 byte no nas lugha, bidh TiKV ga mheudadh mar chòd seann, mar sin tha handle goirid air a dhiùltadh.
- `encode_scope_datum`: còd `_scope_id` Mode A mar `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` a' toirt eadar-ama leth-fhalamh an scope, tha sgìr as àirde `u64::MAX` `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: farais so-choimeasach cuimhne TiKV, gach 8 byte ann an aonadan, le niallasan agus comharra `0xFF - àireamh bytes a chur ann`.
