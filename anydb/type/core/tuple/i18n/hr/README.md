# anydb_tuple

Sloj kodiranja/dekodiranja između vrijednosti PostgreSQL-a i formata pohrane TiKV 9 (format retka v2, Comparable Datum, `VectorFloat32` te relativni logički ključevi).

Lokalni izvršni inžinjer, TiKV pohrana redaka i Coprocessor DAG dijele ovaj sloj, čime se osigurava bajtna konzistentnost između upisa i čitanja. Ključevi su uvijek relativni logički ključevi; prefiks `x{keyspace}` ubacuje ili uklanja isključivo `kv/tikv`.

## Uporaba

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Vrijednosti redaka koriste kompaktan v2 opterećenje; NULL stupci bilježe samo ID stupca.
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

  // Jezgre udaljenosti akumuliraju u f32, u skladu s TiKV-om.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: bit predznaka se inverzira; NaN zbrojnih vrijednosti normalizira se tako da se poreda iznad pozitivne beskonačnosti.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Sučelja

### Redni format v2

- `RowColumn`: ID stupca i kompaktan opterećenje; `None` označava NULL.
- `encode_row`: manji retci koriste `u8`/`u16_le`; kada ID stupca prekorači 255 ili opterećenje prekorači 65535 bajtova, automatski se prebacuje na format velikog retka `u32_le`.
- `encode_row_with_checksum_stream`: normalizirane vrijednosti stupaca zapisuju se u protok CRC32 uzlaznim redom ID-ova stupaca, s dodanim repom od 5 ili 9 bajtova, bez dodjele međuspremnika.
- `RowV2`: nakon parsiranja izvodi se binarna pretraga po ID-u stupca; `get` i `is_null` ne dezinijaliziraju druge stupce. `verify_checksum_stream` ponovno računa kontrolnu sumu na protok i uspoređuje je s kontrolnom sumom u repu.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generiraju kodiranje ključa za usporedbu i kompaktan kodiranje vrijednosti, redom; `encode_key_li` može kodirati više vrijednosti uzastopce.
- Kodiranje ključa za usporedbu prvo normalizira `-0.0` u `+0.0`, zatim sve `NaN` (uključujući negativni NaN) normalizira u kanonički pozitivan `NaN`, a na kraju inverzira bit predznaka; stoga je `NaN` veći od pozitivne beskonačnosti i jednak samom sebi. Kodiranje vrijednosti zadržava predznak `-0.0` i izvorni NaN opterećenje, osiguravajući bajtnu usklađenost s TiKV-om.
- Duljina u `COMPACT_BYTES` koristi potpisani zig-zag varint iz TiKV-a, umjesto nepotpisanog varinta.

### Vektori

- `VectorFloat32` / `VectorFloat32Ref`: sastoji se od dimenzije `u32_le` za kojom slijede uzastopne vrijednosti `f32_le`; prazan vektor je `[0, 0, 0, 0]`.
- Prilikom konstrukcije i dekodiranja strogo se odbacuju `NaN` te pozitivna/negativna beskonačnost.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: u skladu s TiKV-om, koriste akumulaciju u `f32`.
- `l2_norm`: u skladu s pgvectorom, koristi akumulaciju u `f64`.
- `cosine_distance`: za nul-vektor vraća `NaN`.

### Logički ključevi

- `encode_i64` / `decode_i64`: integeri u velikom kraju (big-endian), uz inverziju najznačajnijeg bita predznaka.
- Redni ključ: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Ključ indeksa: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodira se kao `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; kada je duljina 9 bajtova ili kraća, TiKV ga može pogrešno protumačiti kao stariji kod, pa se prekratki handle odbacuju.
- `encode_memcmp` / `decode_memcmp`: TiKV-ovi memorijski usporedivi stringovi, podijeljeni su u blokove od 8 bajtova, a nedostatni dio popunjava se nulama, nakon čega slijedi oznaka `0xFF - pad_bytes`.
