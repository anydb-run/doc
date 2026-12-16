# anydb_tuple

PostgreSQL-arvojen ja TiKV 9 -tallennusmuodon välinen koodaus-/dekoodauskerros: Rivimuoto v2, vertailukelpoinen Datum, `VectorFloat32` sekä suhteelliset loogiset avaimet.

Paikallinen suoritusmoottori, TiKV:n rivitallennus ja Coprocessor DAG jakavat kaikki tämän kerroksen, mikä takaa tavutarkasti yhdenmukaisen tuloksen kirjoitusten ja lukemisten välillä. Avaimet ovat aina suhteellisia loogisia avaimia; etuliitteen `x{keyspace}` lisää tai poistaa ainoastaan `kv/tikv`.

## Käyttö

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Rivien arvoissa käytetään kompakteja v2-hytyjä; NULL-sarakkeisiin kirjataan vain sarakkeen tunnus.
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

  // Etäisyysytimet kertyvät f32-muodossa, kuten TiKV:ssä.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Vertailukelpoinen Datum: etumerkkibitti käännetään; liukulukujen NaN-arvot normalisoidaan siten, että ne sijoittuvat positiivisen äärettömyyden yläpuolelle.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Käyttöliittymät

### Rivimuoto v2

- `RowColumn`: sarakkeen tunnus ja kompakti hyötykuorma; `None` tarkoittaa NULL-arvoa.
- `encode_row`: pienissä riveissä käytetään `u8`/`u16_le`-tyyppejä; kun sarakkeen tunnus ylittää 255:n tai hyötykuorma ylittää 65535 tavua, menetelmä siirtyy automaattisesti suuren rivin `u32_le`-muotoon.
- `encode_row_with_checksum_stream`: kirjoittaa normalisoidut sarakearvot nousevaan sarake-ID-järjestykseen suoratoimiseen CRC32-tarkistussummaan, lisää 5 tavun tai 9 tavun loppuosan eikä varaa välimuistia koko prosessin aikana.
- `RowV2`: suorittaa luettuaan binäärihaun sarake-ID:n perusteella; `get` ja `is_null` eivät deserialisoi muita sarakkeita. `verify_checksum_stream` laskee tarkistussumman uudelleen suoratoimisesti ja vertaa sitä loppuosaan.

### Vertailukelpoinen datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: tuottavat vastaavasti vertailukelpoisen avainkoodauksen ja kompaktin arvokoodauksen; `encode_key_li` koodaa useat arvot peräkkäin.
- Vertailukelpoisessa avainkoodauksessa `-0.0` normalisoidaan ensin muotoon `+0.0`, minkä jälkeen kaikki `NaN`-arvot (myös negatiiviset NaN-arvot) normalisoidaan kanoniseksi positiiviseksi `NaN`-arvoksi, ja lopuksi merkkibitti käännetään; näin ollen `NaN` on vertailussa suurempi kuin positiivinen äärettömyys ja yhtä suuri kuin itse itsensä. Arvokoodaus säilyttää `-0.0`:n etumerkin sekä alkuperäisen NaN-arvon hyötykuorman, mikä takaa tavu tavulta vastaavuuden TiKV:n kanssa.
- Pituus `COMPACT_BYTES`-kentässä käyttää TiKV:n merkittyä zig-zag-varintia, ei merkitsemätöntä varintia.

### Vektorit

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le`-ulottuvuus, jota seuraa peräkkäisiä `f32_le`-arvoja; tyhjä vektori on `[0, 0, 0, 0]`.
- Rakentaminen ja dekoodaus hylkäävät ehdottomasti `NaN`-arvot sekä positiivisen ja negatiivisen äärettömyyden.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: summaus tapahtuu `f32`-arvona, kuten TiKV:ssä.
- `l2_norm`: summaus tapahtuu `f64`-arvona, kuten pgvectorissa.
- `cosine_distance`: palauttaa `NaN`-arvon nollavektoreille.

### Logiikka-avaimet

- `encode_i64` / `decode_i64`: isobittiset (big-endian) kokonaisluvut, joiden merkkibitti on käännetty.
- Riviavain: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksiavain: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, koodattu muodossa `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; kun pituus on 9 tavua tai lyhyempi, TiKV saattaa tulkita sen virheellisesti vanhentuneeksi koodaukseksi, joten liian lyhyet käsittelytunnisteet hylätään.
- `encode_scope_datum`: tilassa A `_scope_id` koodataan muodossa `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` tuottaa kyseisen laajuuden puoliavoin välin, jonka yläraja `u64::MAX` on koodattu muodossa `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV:n muistissa käytettävät vertailukelpoiset merkkijonot, jotka on jaettu 8 tavun lohkoiksi, täydennetty nollilla ja joiden perässä on `0xFF - pad_bytes`-merkki.
