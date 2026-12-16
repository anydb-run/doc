# anydb_tuple

Haen amgodi/dadgodi rhwng gwerthoedd PostgreSQL a ffformat stor TiKV 9: Fformat Rhif v2, Datum cymharadwyddol, `VectorFloat32`, a allweddau logicol cymharol.

Mae'r peirian gweithredu lleol, stor rhifau TiKV, a DAG y Coproseswr yn rhannu'r haen hon, gan sicrhau cysondeb beit-wyb-beit rhwng ysgrifennu a chael. Mae allweddau bob amser yn allweddau logicol cymharol; dim ond gan `kv/tikv` y caiff y rhagddodiad `x{keyspace}` ei gyflwyno neu ei dynnu.

## Defnydd

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Defnyddir rhwyllau v2 cywasgedig ar gyfer gwerthoedd rhif; nid yw colofnau NULL yn cofnodo ond ID y colofn.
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

  // Mae craidd pellter yn cyfynnu mewn f32, fel mewn TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum cymharadwyddol: rhifyd y bit arwydd; normalisir NaN pwynt-llithro i gael ei drefnu uwch na diweddolaeth positif.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Rhyngwynebau

### Fformat Rhif v2

- `RowColumn`: ID colofn a rhwyll cywasgedig; `None` yn golygu NULL.
- `encode_row`: mae rhifau bach yn defnyddio `u8`/`u16_le`; pan fydd ID colofn yn fwy na 255 neu rhwyll yn fwy na 65535 beit, mae'n newid yn awtomatig i fformat `u32_le` ar gyfer rhifau mawr.
- `encode_row_with_checksum_stream`: ysgrifennir gwerthoedd colofn wedi'u normalu mewn trefn ID colofn cynyddol i gryn llif CRC32, atodiad golan 5-beit neu 9-beit, ac nid yw'n adnodi cyfraniad cyfagosol ar hyd y broses cyfan.
- `RowV2`: ar ôl dadgodi, mae'n gwneud chwilio deubadol fesul ID colofn; nid yw `get` a `is_null` yn dadgodi colofnau eraill. Mae `verify_checksum_stream` yn ail-gyfrifo'r chwimsum mewn modd llifol ac yn ei chymharu â'r golan.

### Datum cymharadwyddol

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: mae'n cynhyrchu amgodiad allwedd cymharadwyddol ac amgodiad gwerth cywasgedig yn y drefn; mae `encode_key_li` yn amgodio gwerthoedd lluosog yn dilynol.
- Mae codiad allweddau cyfatebol yn normaleiddio `-0.0` i `+0.0` yn gyntaf, yna yn normaleiddio pob `NaN` (gan gynnwys NaN negatif) i'r `NaN` positif canonigol, ac yn y pen draw yn gwrthdroi'r bit arwydd; felly mae `NaN` yn cael ei gymharo fel yn fwy na phositif anfeidrol ac yn hafal iddo'i hun. Mae codiad gwerthoedd yn cadw arwydd `-0.0` a llwyth NaN gwreiddiol, gan sicrhau cysondeb o ran pob un bythyn gyda ThTiKV.
- Mae hyd mewn `COMPACT_BYTES` yn defnyddio zig-zag varint arwyddog TiKV, nid varint di-arwydd.

### Fectorau

- `VectorFloat32` / `VectorFloat32Ref`: dimensiwn `u32_le` a ddilynir gan werthoedd `f32_le` cyd-ol; mae fector gwag yn `[0, 0, 0, 0]`.
- Mae ffurfio a dad-codi yn gwrthod yn llym `NaN` a phositif/negatif anfeidrol.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: yn cydgynnu yn `f32`, fel yn TiKV.
- `l2_norm`: yn cydgynnu yn `f64`, fel yn pgvector.
- `cosine_distance`: yn dychwelyd `NaN` ar gyfer fectorau sero.

### Allweddau Llithronol

- `encode_i64` / `decode_i64`: cyfanrifau mawr-pen gyda'r bit arwydd mwyaf arwyddocaol wedi'i wrthdroi.
- Allwedd rhes: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Allwedd arddyn: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, wedi'i godylu fel `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; pan fo'r hyd dan 9 bythyn neu llai, gall TiKV ei darllen yn anghywir fel y codiad treislen, felly caiff dilys handle rhy fyr eu gwrthod.
- `encode_scope_datum`: yn Mod A, mae `_scope_id` wedi'i godylu fel `[0x04, u64_be(scope_id)]`; mae `scope_range` / `scope_index_range` yn cynhyrchu'r cyfwng hanner-agored ar gyfer yr ymestyniad yna, gyda chanter uchaf o `u64::MAX` wedi'i godylu fel `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: stringoedd cyfatebol mewn cof TiKV, wedi'u grwpio mewn cyfertebau 8 bythyn, wedi'u llenwi â sero, ac wedi'u dilyn gan arnod `0xFF - pad_bytes`.
