# anydb_tuple

PostgreSQL-arvojen ja TiKV 9 -tallennusmuodon välinen koodaus- ja dekoodauskerros: Row Format v2, vertailukelpoiset Datum-arvot, `VectorFloat32` sekä suhteelliset loogiset avaimet.

Paikallinen suoritusmoottori, TiKV:n rivitallennus ja Coprocessor DAG käyttävät tätä kerrosta yhteisesti, mikä takaa kirjoitusten ja lukujen bittitarkan yhteensovitustason. Avaimet ovat aina suhteellisia loogisia avaimia, ja `x{keyspace}`-etuliiteen lisäämisen tai poistamisen hoitaa ainoastaan `kv/tikv`.

## Käyttö

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Riviarvot käyttävät kompaktia v2-haavaa; NULL-sarakkeille kirjataan vain sarakkeen ID.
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

  // Etäisyyslaskenta summaa f32-arvoja TiKV:n mukaisesti.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Vertailukelpoiset Datum-arvot: merkkibit käännetään, ja normalisoidut liukuluku-NaN-arvot sijoitetaan positiivisen äärettömyyden yläpuolelle.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Rajapinnat

### Rivimuoto v2

- `RowColumn`: yhden sarakkeen ID ja kompakti haava; `None` tarkoittaa NULL-arvoa.
- `encode_row`: pienet rivit käyttävät `u8`/`u16_le`-tyyppejä; kun sarakkeen ID ylittää 255 tai haava on yli 65 535 tavua, siirrytään automaattisesti suuriin riveihin `u32_le`-tyypeillä.
- `encode_row_with_checksum_stream`: normalisoidut sarakearvot kirjoitetaan sarakkeen ID:n nousevassa järjestyksessä CRC32-virtaan, johon liitetään 5 tai 9 tavun loppuosa; välitaulukkoa ei varata lainkaan.
- `RowV2`: jäsennetyssä muodossa sarakkeen ID:n perusteella binäärihaulla; `get` ja `is_null` eivät deserialisoi muita sarakkeita. `verify_checksum_stream` laskee summan uudelleen virtana ja vertaa sitä loppuosaan.

### Vertailukelpoiset Datum-arvot

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: tuottavat vastaavasti vertailukelpoisen avainkoodauksen ja kompaktin arvokoodauksen; `encode_key_li` koodaa useita arvoja peräkkäin.
- Vertailukelpoisessa avainkoodauksessa `-0.0` normalisoidaan ensin muotoon `+0.0`, kaikki `NaN`-arvot (myös negatiiviset `NaN`-arvot) normalisoidaan positiiviseksi standardi-`NaN`-arvoksi ja lopuksi merkkibit käännetään. Näin `NaN` on positiivista äärettömyyttä suurempi ja yhtä suuri itsensä kanssa. Arvokoodauksessa säilytetään `-0.0`-arvon merkki ja alkuperäinen `NaN`-haava, jolloin tulos on bittitarkasti yhteensopiva TiKV:n kanssa.
- `COMPACT_BYTES`-arvon pituus koodataan TiKV:n käyttämällä signed zig-zag-varintilla, ei unsigned-varintilla.

### Vektorit

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le`-dimensio ja sitä seuraavat yhtenäiset `f32_le`-arvot; tyhjä vektori on `[0, 0, 0, 0]`.
- Konstruktiot ja dekoodaus hylkäävät ehdottomasti `NaN`-arvot sekä positiivisen ja negatiivisen äärettömyyden.
- `l1_distance`, `l2_distance`, `inner_product` ja `negative_inner_product`: lasketaan TiKV:n tapaan summaamalla `f32`-arvoja.
- `l2_norm`: lasketaan pgvectorin tapaan summaamalla `f64`-arvoja.
- `cosine_distance`: palauttaa `NaN`-arvon, jos vektori on nollavektori.

### Loogiset avaimet

- `encode_i64` / `decode_i64`: big-endian-kokonaisluku, jonka ylimmän merkkibitin etumerkki on käännetty.
- Riviavain: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksiavain: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || sarakkeen arvo || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, jossa `tail_len | 125 | 1 | 127 | u16_be(pituus) | handle`; jos pituus on enintään 9 tavua, TiKV tulkitsee sen virheellisesti vanhaksi koodaukseksi, joten liian lyhyet handle-arvot hylätään.
- `encode_scope_datum`: Mode A:n `_scope_id` koodataan muodossa `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` määrittää kyseisen scope-alueen puoliksi avoimen välin, ja `u64::MAX`-yläraja koodataan muodossa `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV:n muistissa vertailukelpoiset merkkijonot käsitellään 8 tavun ryhminä; loppuun täydennetään nollia ja lisätään merkki `0xFF - täydennystavujen määrä`.
