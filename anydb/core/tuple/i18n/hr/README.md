# anydb_tuple

Sloj za kodiranje/dekodiranje između PostgreSQLovih vrijednosti i formata pohrane TiKV-a 9: Row Format v2, usporedivi Datum, `VectorFloat32` i relativni logički ključevi.

Lokalni izvršni mehanizam, pohrana redaka u TiKV-u i Coprocessor DAG dijele ovaj sloj i osiguravaju bajt-po-bajt konzistentnost pri zapisivanju i čitanju. Svi ključevi relativni su logički ključevi, a prefiks `x{keyspace}` ubacuje ili uklanja isključivo `kv/tikv`.

## Korištenje

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Vrijednosti redaka koriste kompaktan v2 payload, a za NULL stupce bilježi se samo ID stupca.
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

  // Udaljenost se računa sumiranjem pomoću f32, kao u TiKV-u.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Usporedivi Datum: znak se prevrće, a NaN s pomičnim zarezom normalizira se tako da slijedi nakon pozitivne beskonačnosti.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Sučelja

### Format redaka v2

- `RowColumn`: ID stupca i kompaktan payload za jedan stupac; `None` označava NULL.
- `encode_row`: za male retke koristi `u8`/`u16_le`, a kada ID stupca premašuje 255 ili payload 65535 bajtova, automatski prelazi na velike retke s `u32_le`.
- `encode_row_with_checksum_stream`: normalizirane vrijednosti stupaca redom po rastućem ID-u zapisuje u CRC32 u strujnom načinu, a zatim dodaje završni dio od 5 ili 9 bajtova, bez ikakvog privremenog bufera tijekom cijelog postupka.
- `RowV2`: nakon parsiranja provodi binarno pretraživanje po ID-ovima stupaca; `get` i `is_null` ne deserializiraju druge stupce; `verify_checksum_stream` iznova računa kontrolni zbroj u strujnom načinu i uspoređuje ga sa završnim dijelom.

### Usporedivi Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: redom generiraju usporedivo kodiranje ključa i kompaktan kod vrijednosti; `encode_key_li` uzastopno kodira više vrijednosti.
- Usporedivo kodiranje ključa najprije normalizira `-0.0` na `+0.0`, zatim sve `NaN` (uključujući negativne `NaN`) normalizira na standardni pozitivni `NaN`, a na kraju prevrće znak; stoga je `NaN` veći od pozitivne beskonačnosti i jednak samome sebi. Kodiranje vrijednosti zadržava predznak `-0.0` i izvorni payload `NaN`-a, što je bajt-po-bajt konzistentno s TiKV-om.
- Duljina `COMPACT_BYTES` koristi TiKV-ov predznakovani zig-zag varint, a ne bezpredznakovani varint.

### Vektori

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` dimenzija slijedeća za kontinuiranim nizom `f32_le`; prazan vektor je `[0, 0, 0, 0]`.
- Izrada i dekodiranje strogo odbijaju `NaN` te pozitivnu i negativnu beskonačnost.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: izračunavaju se sumiranjem pomoću `f32`, kao u TiKV-u.
- `l2_norm`: izračunava se sumiranjem pomoću `f64`, kao u pgvectoru.
- `cosine_distance`: za nulti vektor vraća `NaN`.

### Logički ključevi

- `encode_i64` / `decode_i64`: big-endian cijeli broj čiji se najviši bit znaka prevrće.
- Ključ retka: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Ključ indeksa: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || vrijednosti stupaca || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(duljina) | handle`; ako duljina ne prelazi 9 bajtova, TiKV bi je pogrešno protumačio kao stari kod, pa se prekratki handle odbija.
- `encode_scope_datum`: u načinu A `_scope_id` kodira se kao `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` navode poluotvoreni interval za taj scope, a gornja granica `u64::MAX` predstavlja se kao `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV-ove bajt-po-bajt usporedive nizove u memoriji grupiraju po 8 bajtova, dopunjuju nultim i dodaju oznaku `0xFF - broj dopunskih bajtova`.
