# anydb_tuple

An tsraith chódaithe/díchódaithe idir luachanna PostgreSQL agus foirm stórála TiKV 9: Foirm Ró 2, Datum inchoibhneasta, `VectorFloat32`, agus eochracha loighciúla coibhneasta.

Comhroinneann an t-inneall rith áitiúil, stóras ró TiKV agus DAG an chópróiseálaigh an tsraith seo uile, rud a chinntíonn comhsheasmhacht bait ar bhait idir scríobhthacha agus léiteacha. Is eochracha loighciúla coibhneasta iad na heochracha i gcónaí; ní chuirtear an rospuinn `x{keyspace}` isteach ná ní baintar í ach amháin ag `kv/tikv`.

## Úsáid

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Úsáideann luachanna ró barrachainní comhbhailithe v2; ní thaifeadann colúin NULL ach ID an cholúin.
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

  // Cnuasaíonn eithní fad i f32, mar atá in TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum inchoibhneasta: inverterar bit an chomhartha; normalaítear NaN deichilte chun ordú os cionn éigríoch dheimhneach.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Comhéadain

### Foirm Ró 2

- `RowColumn`: ID colúin agus barrachainní comhbhailithe; ciallaíonn `None` NULL.
- `encode_row`: úsáideann róanna beaga `u8`/`u16_le`; nuair a sháraíonn ID colúin 255 nó nuair a sháraíonn barrachainní 65535 bhait, athraíonn sé go huathoibríoch go `u32_le` le haghaidh róanna móra.
- `encode_row_with_checksum_stream`: scríobhann luachanna colúin normalaithe i dtreocht ardaitheach
- `RowV2`: tar éis an pharsála, déanann sé cuardach dhé-éagánach de réir ID colúin; ní dhéanann `get` ná `is_null` na colúin eile a dhíshéanadú. Déanann `verify_checksum_stream` an suim sheiceála a ríomh arís i modh sruthaithe agus í a chur i gcomparáid leis an tráilear.

### Datum In-chomparáide

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: gineann siad códú comhriamhach do eochair agus códú dlúth do luach, faoi seach; déanann `encode_key_li` roinnt luachanna a chódú i ndiaidh a chéile.
- Ar dtús, normalaíonn an códú eochrach comparáideach `-0.0` go `+0.0`, ansin normalaíonn sé gach `NaN` (lena n-áirítear NaN diúltach) go dtí an `NaN` deimhneach canónach, agus sa deireadh a mhalartaíonn sé bit an chomhartha; mar sin, tá `NaN` níos mó ná neamhchríoch dheimhneach agus cothrom leis féin. Coinníonn an códú luachanna comhartha `-0.0` agus an lucht iompair bunaidh NaN, rud a chinntíonn comhsheasmhacht baithe ar bhaithe le TiKV.
- Úsáideann an fad in `COMPACT_BYTES` varint zig-zag comharthaite TiKV, seachas varint gan chomhartha.

### Veicteoirí

- `VectorFloat32` / `VectorFloat32Ref`: toise `u32_le` a leanann luachanna comhleanúnacha `f32_le`; is veicteoir folamh é `[0, 0, 0, 0]`.
- Diúltaíonn tógáil agus díchódú go docht do `NaN` agus do neamhchríoch dheimhneach/dhiúltach.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: carnann siad in `f32`, mar atá in TiKV.
- `l2_norm`: carnann sé in `f64`, mar atá in pgvector.
- `cosine_distance`: tugann sé `NaN` ar ais do veicteoirí nialasacha.

### Eochairí Loighciúla

- `encode_i64` / `decode_i64`: slánuimhreacha mór-deiridh ina bhfuil an bit comhartha is suntasaí malraithe.
- Eochair sraithe: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Eochair innéise: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, códaithe mar `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; nuair atá an fad 9 bhait nó níos lú, d'fhéadfadh TiKV é a léamh go mícheart mar an códú seanbhunaithe, agus mar sin diúltaítear do láimhseálaithe atá róghairid.
- `encode_scope_datum`: i nMód A, códaithear `_scope_id` mar `[0x04, u64_be(scope_id)]`; tugann `scope_range` / `scope_index_range` an t-idirlann leathfoscailte don scóp sin, le uasteorainn `u64::MAX` códaithe mar `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: sreanganna comparáideacha in-chuimhne TiKV, grúpáilte i mbloic 8 bhait, pádaite le nialais, agus le marc `0xFF - pad_bytes` ina ndiaidh.
