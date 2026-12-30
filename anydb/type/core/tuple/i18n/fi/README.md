# anydb_tuple

PostgreSQL-arvojen ja TiKV 9:n tallennusmuotojen (rivimuoto v2, Comparable Datum, `VectorFloat32` sekä suhteelliset loogiset avaimet) välinen koodaus- ja dekoodauskerros.

Paikallinen suoritusmoottori, TiKV:n rivitallennus ja Coprocessor DAG jakavat tämän kerroksen, mikä takaa tavutason yhdenmukaisuuden kirjoitusten ja lukujen välillä. Avaimet ovat aina suhteellisia loogisia avaimia; `x{keyspace}`-etuliitteen lisää tai poistaa ainoastaan `kv/tikv`.

## Käyttö

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Riviarvot käyttävät kompaktia v2-hytyä; NULL-sarakkeille tallennetaan vain sarakkeen tunnus.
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

  // Etäisyyden ydinlasku käyttää f32-tasolla kumulatiivista summaa, samoin kuin TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: etumerkin bitti käännetään; liukuluvun NaN-arvo normalisoidaan siten, että se sijoittuu positiivisen äärettömyyden yläpuolelle.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Käyttöliittymät

### Rivimuoto v2

- `RowColumn`: sarakkeen tunnus ja kompakti hyötykuorma; `None` tarkoittaa NULL-arvoa.
- `encode_row`: pienet rivit käyttävät `u8`/`u16_le`-esitystä; kun sarakkeen tunnus ylittää 255:n tai hyötykuorma ylittää 65 535 tavua, siirrytään automaattisesti suuren rivin muotoon `u32_le`.
- `encode_row_with_checksum_stream`: normalisoidut sarakearvot kirjoitetaan suoratoistoon CRC32-tarkistussummaan sarakkeiden tunnuksen kasvavassa järjestyksessä, minkä jälkeen liitetään 5:n tai 9:n tavun loppuosa. Välimuistia ei varata koko prosessin aikana.
- `RowV2`: jäsennetyn datan hakeminen sarakkeiden tunnuksen perusteella tapahtuu binäärihaulla; `get` ja `is_null` eivät deserialisoi muita sarakkeita. `verify_checksum_stream` laskee tarkistussumman uudelleen suoratoistotavalla ja vertaa sitä loppuosion tarkistussummaan.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: tuottavat vastaavasti vertailukelpoisen avainkoodauksen ja kompaktin arvokoodauksen; `encode_key_li` voi koodata useita arvoja peräkkäin.
- Vertailukelpoisessa avainkoodauksessa `-0.0` normalisoidaan ensin muotoon `+0.0`, kaikki NaN-arvot (myös negatiivinen NaN) normalisoidaan standardiksi positiiviseksi NaN-arvoksi ja lopuksi etumerkin bitti käännetään. Tämän ansiosta NaN on suurempi kuin positiivinen äärettömyys ja yhtä suuri kuin itsensä. Arvokoodauksessa puolestaan säilytetään `-0.0`:n etumerkki ja alkuperäinen NaN-hyötykuorma, mikä tailee bittitason vastaavuuden TiKV:n kanssa.
- `COMPACT_BYTES`-muodossa pituudet koodataan TiKV:n signeeratulla zig-zag-muotoisella muuttuvapituisella kokonaisluvulla, ei signeerattomalla muuttuvapituisella kokonaisluvulla.

### Vektorit

- `VectorFloat32` / `VectorFloat32Ref`: koostuvat `u32_le`-ulotteisuudesta, jota seuraa peräkkäisiä `f32_le`-arvoja; tyhjä vektori on `[0, 0, 0, 0]`.
- NaN-arvot sekä positiivinen ja negatiivinen äärettömyys hylätään ehdottomasti sekä rakentamisen että dekoodauksen aikana.
- `l1_distance`, `l2_distance`, `inner_product` ja `negative_inner_product`: lasketaan TiKV:n tapaan `f32`-arvo
- `l2_norm`: Sama kuin pgvectorissä: summaus suoritetaan `f64`-arvoin.
- `cosine_distance`: Palauttaa nollavektorille `NaN`.

### Logiikka-avaimet

- `encode_i64` / `decode_i64`: Suurpääteinen kokonaisluku, jonka merkkiä edustava korkein bitti on käännetty.
- Riviavain: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksin avain: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, koodattu muodossa `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; kun pituus on 9 tavua tai lyhyempi, TiKV saattaa tulkita sen virheellisesti vanhaksi koodaukseksi, joten liian lyhyet kahvat hylätään.
- `encode_memcmp` / `decode_memcmp`: TiKV:n muistissa vertailukelpoiset merkkijonot jaetaan 8 tavun lohkoiksi, vajaat täytetään nollilla ja perään lisätään `0xFF - pad_bytes`-merkki.
