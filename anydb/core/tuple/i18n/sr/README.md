# anydb_tuple

Sloj za kodiranje/dekodiranje između vrednosti PostgreSQL-a i formata skladištenja TiKV 9 (format reda v2, Comparable Datum, `VectorFloat32` i relativni logički ključevi).

Lokalni motor izvođenja, skladištenje redova u TiKV-u i Coprocessor DAG dele ovaj sloj čime se osigurava konzistentnost na nivou bajtova pri upisivanju i čitanju. Ključevi su uvek relativni logički ključevi; prefiks `x{keyspace}` ubacuje ili uklanja isključivo `kv/tikv`.

## Upotreba

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Vrednosti redova koriste kompaktni v2 teret podataka; za NULL kolone beleži se samo ID kolone.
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

  // Udaljenosti se sabiraju pomoću f32, u skladu sa TiKV-om.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: bit znaka se obrće; NaN vrednosti sa pokretnim zarezom normalizuju se tako da se poređaju iznad pozitivne beskonačnosti.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Интерфејси

### Row Format v2

- `RowColumn`: ID kolone i kompaktan teret podataka; `None` označava NULL.
- `encode_row`: mali redovi koriste `u8`/`u16_le`; kada ID kolone pređe 255 ili teret podataka pređe 65535 bajtova, automatski se prelazi na format velikog reda `u32_le`.
- `encode_row_with_checksum_stream`: normalizovane vrednosti kolona upisuju se u strim CRC32 u rastućem poretku po ID-ovima kolona, zatim se dodaje završni deo od 5 ili 9 bajtova, bez dodeljivanja međuspremnika tokom celog postupka.
- `RowV2`: nakon parsiranja vrši se binarna pretraga po ID-ovima kolona; `get` i `is_null` ne deserijsalizuju druge kolone. `verify_checksum_stream` ponovo računa proverni zbir na strim način i poredi ga sa provernim zbrom u završnom delu.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generišu, redom, uporedivo kodiranje ključa i kompaktno kodiranje vrednosti; `encode_key_li` omogućava uzastopno kodiranje više vrednosti.
- Uporedivo kodiranje ključa prvo normalizuje `-0.0` u `+0.0`, zatim sve `NaN` vrednosti (uključujući negativne NaN) normalizuje u kanonski pozitivan `NaN`, a na kraju obrće bit znaka; zato je `NaN` veći od pozitivne beskonačnosti i jednak samom sebi. Kodiranje vrednosti zadržava znak `-0.0` i originalni teret NaN podataka, čime se osigurava konzistentnost bajt-po-bajt sa TiKV-om.
- Dužine u `COMPACT_BYTES` koriste TiKV-ov potpisani zig-zag ceo broj promenljive dužine, a ne bezpotpisni ceo broj promenljive dužine.

### Vektori

- `VectorFloat32` / `VectorFloat32Ref`: sastoje se od dimenzije `u32_le` za kojom slede uzastopne vrednosti `f32_le`; prazan vektor je `[0, 0, 0, 0]`.
- Pri konstruisanju i dekodiranju strogo se odbacuju `NaN` vrednosti, kao i pozitivna/negativna beskonačnost.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: u skladu sa TiKV-om, sabiranje se vrši pomoću `f32`.
- `l2_norm`: u skladu sa pgvector-om, sabiranje se vrši pomoću `f64`.
- `cosine_distance`: za nulti vektor vraća `NaN`.

### Logički ključevi

- `encode_i64` / `decode_i64`: ceo broj u big-endian formatu, pri čemu se najznačajniji bit znaka obrće.
- Ključ reda: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Ključ indeksa: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodirano kao `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; kada je dužina 9 bajtova ili kraća, TiKV bi to mogao pogrešno protumačiti kao stariji format kodiranja, pa se prekratki upravljači odbacuju.
- `encode_memcmp` / `decode_memcmp`: TiKV-ovi uporedivi nizovi znakova u memoriji, podeljeni u blokove od 8 bajtova; nepotpuni blokovi dopunjavaju se nulama, iza kojih sledi oznaka `0xFF - pad_bytes`.
