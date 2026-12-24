# anydb_tuple

An chiseal codaithe/díchodaithe idir luachanna PostgreSQL agus formáid stórála TiKV 9 (formáad sraithe v2, Comparable Datum, `VectorFloat32` agus eochracha loighciúla coibhneasta).

Roinneann innear gníomhaithe áitiúil, stóráil sraithe TiKV agus DAG an Chopróiseach an chiseal seo, chun comhsheasmhacht leibhéil-bite a ráthú idir scríobh agus léamh. Bíonn eochracha i gcónaí mar eochracha loighciúla coibhneasta; níl an réamhfhocail `x{keyspace}` ach insteallte nó bainte ag `kv/tikv`.

## Úsáid

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Úsáidtear tealltháiste dlúth v2 do luachanna sraithe; i gcás colún NULL, cínntítear a ID amháin.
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

  // Sáruitheann na croithíní fad in f32, i gcomhréir le TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: cas an bith comhartha; normalaítear NaN deatach ionas go gcuirtear i gceannlae é os cionn an deataic dhéic.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Comhéadain

### Foirm Ró 2

- `RowColumn`: ID na colúine agus a thealltháiste dlúth; léiríonn `None` NULL.
- `encode_row`: úsáideann sráide beaga `u8`/`u16_le`; nuair a sháraíonn ID colúine 255 nó nuair a sháraíonn an tealltháiste 65535 bhit, déantar athrú uathoibríoch go formáid sráide mhóra `u32_le`.
- `encode_row_with_checksum_stream`: scríobhann luachanna colúin normalaithe, i gclár ascaineach de réir ID colúine, isteach i gCRC32 sruthach, cuireann tairne 5 bhit nó 9 bhit leis, gan aon chúnta lár dháileáilte tríd an bpróiseas ar fad.
- `RowV2`: tar éis parsála, déantar cuardaig déchúinteach de réir ID colúin; ní dhéanann `get` ná `is_null` eascaoláit ar choloine eile. Ath-ríomhann `verify_checksum_stream` an tsuim shaor ar bhealach sruthach agus déanann sí comparáid idir í agus suim shaor an tail.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: gineann an chéad cheann códú eochrach in-chomparáid agus gineann an dara ceann códú luach dlúth; is féidir le `encode_key_li` a gcódú go leanúnach iolraí luachanna.
- Ar dtús, normalaíonn an códú eochrach in-chomparáid `-0.0` mar `+0.0`, ansin normalaíonn sé gach `NaN` (lena n-áirítear `NaN` diúlach) mar `NaN` dearfach caighdeánach, agus ar deireadh casann sé an bith comhartha; dá bhrí sin, bíonn `NaN` níos mó ná an deatach déic agus cothrom leis féin. Coimeádann an códú luach comhartha `-0.0` agus tealltháiste NaN bunaidh, cinnte ag comhsheasmhacht bit ar bhit le TiKV.
- Úsáideann fadanna i `COMPACT_BYTES` slánuimhir zig-zag athfhaid chomharthaithe ó TiKV, seachas slánuimhir athfhaid neamhchomharthaithe.

### Veicteoirí

- `VectorFloat32` / `VectorFloat32Ref`: déanta as toigh `u32_le` len luachanna `f32_le` leanúnacha ina ndiair; is é `[0, 0, 0, 0]` an veicteal folamh.
- Diúltítear go docht `NaN` agus deatach dearfach/diúlach ag cruthú agus ag díchódú.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: i gcomhréir le TiKV, sáruithe in `f32`.
- `l2_norm`: i gcomhréir le pgvector, sáruithe in `f64`.
- `cosine_distance`: filleann `NaN` i gcás veicteil nialasach.

### Eochairí Loighciúla

- `encode_i64` / `decode_i64`: slánuimhreacha ceann-mhóra, agus cas an bith comhartha is tábhachtaí.
- Eochair sraithe: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Eochair innéacs: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, códáilte mar `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; nuair atá an fad 9 bhit nó níos giorra, d'fhéadfadh TiKV mí-léamh a dhéanamh air mar chódú seanaoise, agus mar sin diúltaítear lámhain rómhín.
- `encode_memcmp` / `decode_memcmp`: teanga in-chomparáid i gcuimhne TiKV, eibléadaithe in eibléid 8 bhit, an t-easnamh línithe le nialas, le marcáil `0xFF - pad_bytes` ina ndiair.
