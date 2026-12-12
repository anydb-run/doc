# anydb_tuple

Stéagán códaithe agus díchódaithe idir luachanna PostgreSQL agus formáid stórála TiKV 9: Row Format v2, Datum in-chomparáide, `VectorFloat32` agus eochair loighciúil choibhneasta.

Úsáideann an t-inneall feidhmiúcháin áitiúil, stóráil shraith TiKV agus DAG Coprocessor an stéagán seo in comhroinnt, cinnteach as comhsheasmhacht bhait ar bhait idir scríobh agus léamh. Is eochair loighciúil choibhneasta iad na heochracha go léir; ní chuirtear an réimír `x{keyspace}` leis ná ní bhaintear í ach ag `kv/tikv`.

## Úsáid

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Úsáideann luachanna sraithe lucht dlúth v2; ní thaifeadtar ach ID an cholúin do cholúin NULL.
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

  // Cuirtear na codaireacha faid le chéile in f32 de réir TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum in-chomparáide: invertertar an bit comhartha; tar éis na NaNanna floiteacha a normalú, cuirear iad os cionn an fheabhasa dearfaigh.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Comhéadan

### Formáid sraithe v2

- `RowColumn`: ID colúin agus lucht dlúth do cholún amháin; ciallaíonn `None` NULL.
- `encode_row`: úsáideann sraitheanna beaga `u8`/`u16_le`; nuair a sháraíonn ID an cholúin 255 nó nuair a sháraíonn an lucht 65535 bhait, athraítear go huathoibríoch go sraitheanna móra `u32_le`.
- `encode_row_with_checksum_stream`: scríobhtar luachanna colún normalaithe, de réir ord ardaitheach IDanna colún, chuig CRC32 sruthaithe; cuirtear deireadh 5 nó 9 bhait leis, gan bufréad idirmheánach a leithdháileadh ar chor ar bith.
- `RowV2`: tar éis pharsála, déantar cuardach dhépháirteach de réir ID an cholúin; ní dhéantar díchódú ar cholúin eile le linn `get` ná `is_null`; déanann `verify_checksum_stream` an t-suim sheiceála a ríomh arís go sruthaithe agus í a chur i gcomparáid leis an deireadh.

### Datum in-chomparáide

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: gineann siad, faoi seach, cód eochair in-chomparáide agus cód luacha dlúth; déanann `encode_key_li` códú leanúnach ar iliomad luachanna.
- Sa chódú eochair in-chomparáide, normalaítear `-0.0` ar dtús go `+0.0`, ansin normalaítear gach `NaN` (NaN diúltach san áireamh) go `NaN` caighdeánach dearfach, agus ar deireadh invertertar an bit comhartha; dá bhrí sin, tá `NaN` níos mó ná an fheabhas dearfach agus cothrom leis féin. Coinníonn an códú luachanna comhartha `-0.0` agus lucht bunaidh an NaN, agus tá sé comhsheasmhach le TiKV bait ar bhait.
- Úsáideann fad `COMPACT_BYTES` varint zig-zag comharthaite TiKV, seachas varint gan chomhartha.

### Veicteoirí

- `VectorFloat32` / `VectorFloat32Ref`: toise `u32_le` agus `f32_le` leantúla; is é `[0, 0, 0, 0]` an veicteoir folamh.
- Diúltaítear go docht do `NaN` agus don fheabhas nó don ísleabhar, dearfach nó diúltach, le linn thógála agus díchódaithe.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: cuirtear iad le chéile in `f32` de réir TiKV.
- `l2_norm`: cuirtear le chéile in `f64` de réir pgvector.
- `cosine_distance`: filleann `NaN` nuair is veicteoir nialasach é.

### Eochair loighciúil

- `encode_i64` / `decode_i64`: slánuimhir mhór-endian ar inverteradh a bit comhartha is airde.
- Eochair sraithe: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Eochair innéacs: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || luachanna colún || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(fad) | handle`; má ní sháraíonn an fad 9 bhait, féadfaidh TiKV é a léamh go mícheart mar seanchódú, agus dá bhrí sin diúltaítear do handle róbheag.
- `encode_scope_datum`: i Mode A, códúitear `_scope_id` mar `[0x04, u64_be(scope_id)]`; tugann `scope_range` / `scope_index_range` an leath-avarán dhíoscailte don scope sin, agus is é `[0x05]` an theorainn uachtair do `u64::MAX`.
- `encode_memcmp` / `decode_memcmp`: sreanga in-chomparáide chomhfhreagracha don chomhchumhaimh TiKV; roinntear iad ina ngrúpaí 8 bhait, cuirtear nialais leo, agus scríobhtar an comhartha `0xFF - líon na mbait cothromaithe`.
