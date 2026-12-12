# anydb_tuple

Haen de-cyfro a chyfro rhwng gwerthoedd PostgreSQL a fformat storio TiKV 9: Row Format v2, Datum Cymharadwy, `VectorFloat32` ac allweddi rhesymegol gymharol.

Mae'r peiriant gweithredu lleol, storio rhesau TiKV a DAG Coprocessor yn rhannu'r haen hon, gan sicrhau bod ysgrifennu a darllen yn gyson byte am byte. Mae pob allwedd yn allwedd rhesymegol gymharol; dim ond `kv/tikv` sy'n mewnosod neu dynnu'r rhagflaen `x{keyspace}`.

## Defnydd

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Mae gwerthoedd rhesau'n defnyddio llwyth v2 cydwasgedig; dim ond ID y golofn sy'n cael ei gofnodi ar gyfer colofnau NULL.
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

  // Cyfrifir craidd pellteroedd drwy adio f32 fel y gwneir yn TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum Cymharadwy: gwrthdroir y bit arwydd, ac ar ôl normalio NaN ar gyfer yr cyferiadau hynny, eu gosod y tu hwnt i anfeidredd positif.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Rhyngwyneb

### Fformat rhes v2

- `RowColumn`: ID y golofn a'r llwyth cydwasgedig ar gyfer un golofn; mae `None` yn dynodi NULL.
- `encode_row`: ar gyfer rhesau bach defnyddir `u8`/`u16_le`; pan fydd ID y golofn yn fwy na 255 neu'r llwyth yn fwy na 65535 bait, newid yn awtomatig i rhes fawr `u32_le`.
- `encode_row_with_checksum_stream`: yn ysgrifennu gwerthoedd colofnau wedi'u normalio i CRC32 llifol yn ôl trefn esgynnol ID y golofn, gan ychwanegu benod o 5 neu 9 bait; heb neilltuo byffer canolradd o gwbl.
- `RowV2`: ar ôl dadansoddi, chwilio deuaidd yn ôl ID y golofn; nid yw `get` na `is_null` yn dadseiniol colofnau eraill; mae `verify_checksum_stream` yn ailgyfrifo a chymharu'r benodol yn llifol.

### Datum Cymharadwy

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: yn cynhyrchu, yn y drefn honno, codiad allwedd gymharadwy a chodiad gwerth cydwasgedig; mae `encode_key_li` yn codio gwerthoedd lluosog yn olynol.
- Mae codiad allweddi cymharadwy yn normalio `-0.0` i `+0.0` yn gyntaf, yna'n normalio pob `NaN` (gan gynnwys NaN negyddol) i'r `NaN` safonol positif, ac yn olaf yn gwrthdroi'r bit arwydd; felly mae `NaN` yn fwy na'r anfeidredd positif ac yn hafal i'w hun. Mae codiad gwerthoedd yn cadw arwydd `-0.0` a llwyth NaN gwreiddiol, gan fod yn gyson byte am byte â TiKV.
- Mae hyd `COMPACT_BYTES` yn defnyddio varint zig-zag arwyddedig TiKV, nid varint di-arwydd.

### Fectorau

- `VectorFloat32` / `VectorFloat32Ref`: dimensiwn `u32_le` yn dilyn `f32_le` cydlynol; fector gwag yw `[0, 0, 0, 0]`.
- Mae'r adeiladu a'r dadseiniol yn gwrthod yn llym `NaN` ac anfeidredd positif neu negyddol.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: yn cael eu cyfrifo drwy adio `f32` fel y gwneir yn TiKV.
- `l2_norm`: yn cael ei gyfrifo drwy adio `f64` fel y gwneir yn pgvector.
- `cosine_distance`: mae fector sero yn dychwelyd `NaN`.

### Allweddi rhesymegol

- `encode_i64` / `decode_i64`: rhif cyfan mawr-derfynol lle mae'r bit arwydd uchaf wedi'i wrthdroi.
- Allwedd rhes: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Allwedd mynegai: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || gwerthoedd colofnau || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(hyd) | handle`; os yw'r hyd yn llai na 9 bait, bydd TiKV yn ei ddarllen yn anghywir fel codiad hen fersiwn, felly gwrthodir handle sy'n rhy fyr.
- `encode_scope_datum`: mae `_scope_id` yn Modd A yn cael ei godio fel `[0x04, u64_be(scope_id)]`; mae `scope_range` / `scope_index_range` yn nodi cyfwng hanner-agored y scope hwnnw, ac mae terfyn uchaf `u64::MAX` yn `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: strings cymharadwy yn y cof TiKV, mewn grwpiau o 8 bait; ychwanegir sero ac ysgrifennir marc `0xFF - nifer y bytau atodol`.
