# fsst_str

Lyhyiden merkkijonojen pakkauskirjasto, joka perustuu FSST-algoritmiin ja sen staattiseen symbolitaulukkoon. Tukee yksittäisten merkkijonojen itsenäistä purkamista ja toimintaa ympäristössä ilman standardikirjastoa.

Sopii hyvin korkean toistuvuuden lyhyille tekstiletyksille, kuten URL-osoitteille, tiedostopoluille, tenant-avaimille ja lokikentille.

Käyttää [fearless_simd](https://crates.io/crates/fearless_simd) -kirjastoa escapetavujen skannaukseen ja käyttää haarautumattomaa symbolien kopiointipolkua escapetaivuttomissa datalohkoissa.

${ ./bench.md }

## Ominaisuudet

- Yksittäisen lyhyen merkkijonon satunnainen purkaminen ilman koko datalohkon purkamista
- Useiden iteraatiokierrosten koulutus staattiselle symbolitaulukolle ja korkeataajuisien lyhyiden merkkijonojen valinta hyödyn perusteella
- Deterministinen ja kompakti symbolitaulukon serialisointi sekä tiukka muotovalvonta; vioittunut syöte palauttaa virheen eikä aiheuta kaatumista
- Escapetavujen skannauksessa käytetään siirrettävää ja turvallista SIMD-tekniikkaa. Oletusarvoisesti suoritusajan ohjeistokokoonpanon tunnistus on käytössä, ja oletusominaisuudet poistettuaan kirjasto toimii ympäristössä ilman standardikirjastoa
- Ei turvattomia koodia eikä ylimääräisiä suoritusajan riippuvuuksia

## Käyttöesimerkki

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // Kouluta staattinen symbolitaulukko näyteaineistosta
  let compressor = Compressor::train(&sample_li);
  // Serialisoi symbolitaulukko ja varmista deserialisoinnin tiukka muotovalvonta
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Käytä tulostusvälimuistia uudelleen pakkaamisessa ja purkamisessa
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## Käyttöliittymän kuvaus

### Compressor

- `train`: Ottaa vastaan näyteen leikkauksen, suorittaa useiden iteraatiokierrosten koulutuksen ja rakentaa pakkaajan
- `compress`: Tyhjentää tulostusvälimuistin ja kirjoittaa siihen pakatun tavuvirran, mikä mahdollistaa kierrätyksen
- `compress_vec`: Pakkaa ja palauttaa uuden allokoidun tavarivon
- `decompressor`: Luo itsenäisen purkajan, joka jakaa saman symbolitaulukon
- `symbol_count`: Palauttaa nykyisen symbolitaulukon sisältämien symbolien määrän

### Decompressor

- `to_bytes`: Vie symbolitaulukon deterministisenä tavujonona
- `from_bytes`: Lataa symbolitaulukko tarkistettuaan tunnusluvun, version, pituuden ja kuormatietojen rajat
- `decompress`: Tyhjentää tulostusvälimuistin ja purkaa yksittäisen merkkijonon itsenäisesti
- `decompress_vec`: Purkaa ja palauttaa uuden allokoidun tavarivon
- `symbol_count`: Palauttaa nykyisen symbolitaulukon sisältämien symbolien määrän

### Error

- `InvalidFormat`: Tunnusluku, versio tai lopputavujen järjestys on virheellinen
- `Truncated`: Taulukon metatiedot, taulukon kuormatiedot tai escapetavujen virta on katkennut
- `InvalidSymbolCode`: Pakattu virta viittaa koodiin, joka ei kuulu nykyisen symbolitaulukon alueelle
- `InvalidTable`: Serialisoidussa symbolitaulukossa on ilmoitettu epäkelvollinen symbolipituus
