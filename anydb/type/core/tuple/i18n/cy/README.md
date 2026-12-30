# anydb_tuple

Haenr cyfieithu/dadgyfieithu rhwng gwerthoedd PostgreSQL a fformat storio TiKV 9 (fformat rhes v2, Comparable Datum, `VectorFloat32` a allweddi rhesymegol cymharol).

Mae'r beirniad gweithredu lleol, storio rhes TiKV a Coprocessor DAG i gyd yn rhannu'r haen hon, gan sicrhau cysondeb lefel feint ar y cyd wrth ysgrifennu a darllen. Mae'r allweddi bob amser yn allweddi rhesymegol cymharol; dim ond gan `kv/tikv` y caiff rhagflaen `x{keyspace}` ei ychwanegu neu ei dynnu.

## Defnydd

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Defnyddir llwyth defnyddiol cryno v2 ar gyfer gwerthoedd rhes; dim ond ID y golofn y cofrir ar gyfer colofnau NULL.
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

  // Cynyddir y pellter â f32, yn unol â TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: mae'r bit arwydd yn cael ei wrthdroi; mae NaN arfflwydd yn cael ei normaleiddio i drefnu uwchlaw anfeidredd positif.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Rhyngwynebau

### Fformat Rhif v2

- `RowColumn`: ID y golofn a llwyth defnyddiol cryno; mae `None` yn dynodi NULL.
- `encode_row`: mae rhesi bach yn defnyddio `u8`/`u16_le`; pan fydd ID y golofn yn fwy na 255 neu pan fydd y llwyth defnyddiol yn fwy na 65535 bait, mae'n newid yn awtomatig i fformat rhes fawr `u32_le`.
- `encode_row_with_checksum_stream`: mae'n ysgrifennu gwerthoedd colofnau normaleiddiedig mewn trefn esgynnol ID y golofn i CRC32 llifol, ac yn ychwanegu 5 neu 9 bait o ddiwedd; nid yw'n neilltuo unrhyw fwffer canolraddol drwy'r broses gyfan.
- `RowV2`: ar ôl dadansoddi, mae'n chwilio deuaidd yn ôl ID y golofn; ni fydd `get` na `is_null` yn dadgyfresu colofnau eraill. Mae `verify_checksum_stream` yn ailgyfrifo'r hysbysiad mewn modd llifol ac yn ei gymharu â'r hysbysiad ar y diwedd.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: mae'n cynhyrchu cyfieithiad allweddi cymharol a chyfieithiad gwerthoedd cryno yn y drefn honno; gall `encode_key_li` gyfieithu sawl gwerth yn olynol.
- Mae cyfieithiad allweddi cymharol yn normaleiddio `-0.0` i `+0.0` yn gyntaf, yna'n normaleiddio pob `NaN` (gan gynnwys NaN negyddol) i `NaN` positif safonol, ac yn olaf yn gwrthdroi'r bit arwydd; felly mae `NaN` yn fwy na hanfeidredd positif ac yn hafal i'w hun. Mae cyfieithiad gwerthoedd yn cadw arwydd `-0.0` a llwyth defnyddiol NaN gwreiddiol, gan sicrhau cysondeb bait am bait â TiKV.
- Mae'r hyd yn `COMPACT_BYTES` yn defnyddio cyfanrifau hyd amrywiol zig-zag â arwydd TiKV, yn hytrach na chyfanrifau hyd amrywiol heb arwydd.

### Fectorau

- `VectorFloat32` / `VectorFloat32Ref`: mae'n cynnwys dimensiwn `u32_le` wedi'i ddilyn gan werthoedd `f32_le` cydlynol; mae fector gwag yn `[0, 0, 0, 0]`.
- Wrth lunio a chyfieithu, mae'n gwrthod yn llym `NaN` a hanfeidredd positif/negyddol.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: yn unol â TiKV, mae'n defnyddio `f32` i gynnyddu.
- `l2_norm`: yn unol â pgvector, mae'n defnyddio `f64` i gynnyddu.
- `cosine_distance`: mae'n dychwelyd `NaN` ar gyfer fector sero.

### Allweddau Llithronol

- `encode_i64` / `decode_i64`: cyfanrifau mawr-ben, gyda'r bit arwydd mwyaf effeithiol wedi'i wrthdroi.
- Allwedd rhes: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Allwedd mynegai: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, wedi'i gyfieithu fel `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; pan fydd yr hyd yn 9 bait neu'n llai, gall TiKV ei ddarllen yn anghywir fel cyfieithiad hen fersiwn, felly gwrthodir handles rhy fyr.
- `encode_memcmp` / `decode_memcmp`: strings cymharadwy cof TiKV, wedi'u rhannu'n flociau o 8 bait, gyda'r rhannau anghyflawn wedi'u llenwi â sero, ac wedi'u dilyn gan farc `0xFF - pad_bytes`.
