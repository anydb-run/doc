# ordkey

Tallennusmoottoreille, indeksikerrokselle ja objektimetadatille suunnattu järjestyksen säilyttävä bijektiivinen tuple-avainkoodauskirjasto, joka tukee `no_std`-ympäristöä ja täysin turvallista Rustia sekä hyödyntää [fearless_simd](https://crates.io/crates/fearless_simd) -kirjastoa nollataivujen skannauksen ja bittikohtaisen negaation kiihdyttämiseksi.

Täyttää injektiivisyyden, etuliitteettomuuden ja tiukan järjestyksen säilyttävän isomorfismin vaatimukset. Kaikki tuple-yhdistelmät voidaan purkaa yksikäsitteisesti ja käänteisesti ilman heuristisia erotinmerkkejä tai leikkausarvausvetoja.

## Ominaisuudet

- Kiinteäleveyksisten lukujen täysjärjestyskuvaus: kattaa epämerkilliset kokonaisluvut, etumerkin käännetyt merkilliset kokonaisluvut, IEEE-754 -täysjärjestyksen liukuluvut sekä totuusarvot. Tukee lisäksi bittikohtaisesti negoitua tiukasti laskevaa varianttia.
- Muuttuvanpituisten tavujen nollakoodaus: nousevassa järjestyksessä `0x00` koodataan muotoon `0x00 0xFF` ja syöte päätetään `0x00 0x00`:lla. Tavallinen nollataivuton syöte lisää vain 2 tavua, ja laskeva järjestyys on täsmällinen bittikohtainen komplementti.
- Täsmällinen etuliitteen yläraja: `prefix_end` ja `bytes_prefix_bounds` laskevat pienimmät keskenään suljetyt ylärajat. Syöte, joka koostuu pelkistä `0xFF`-tavuista, palauttaa eksplisiittisesti `None`-arvon hiljaisen kiertokulun välttämiseksi.
- Tiukka standardoitu purku: `KeyCursor` ja tavunpurkuri hylkäävät pätkityt syötteet, kelvottomat koodaukset, kelvottomat totuusarvot sekä jäljelle jääneet päätteet.
- Toteutuksessa ei ole yhtään `unsafe`-kohtaa. Toimii `no_std`-ympäristössä `alloc`-ominaisuutta käyttäen.

## Käyttöesimerkki

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Koodaa yhdistetyn objektin versiotuple: (alueen tunniste, säiliönumero, objektin avain, laskeva aikaleima).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Laske täsmällinen puoliksi avoin etuliiteväli erotinmerkkien taittamista ja hyppäysskannausta varten.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Käyttöliittymäseloste

- `KeyEncoder`: Ketjutettava tuplekoodauskappale. Tukee perustyyppien nousevia ja laskevia varianteja, päättyvien tavumerkkijonojen sekä päättymättömien etuliitteiden kirjoittamista.
- `KeySink`: Koodauksen tulosteen abstraktio. Oletustoteutus käyttää `Vec<u8>`-tyyppiä.
- `KeyCursor`: Nollakopiointinen sekvenssipurkuri. Metodi `finish` tarkistaa tiukasti, ettei jäljelle jää päätteitä.
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: Itsenäiset tavukenttien koodaus- ja purkufunktiot.
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: Funktiot täsmällisen puoliksi avoimen etuliitteen ylärajan laskuun, paikan päällä tapahtuvaan seuraavaan arvoon siirtymiseen, suoraan seuraajan määrittämiseen ja välin laskemiseen.
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: Kiinteäpituisten pinossa olevien taulukoiden nollaallokointiset koodaus- ja purkufunktiot.
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: Vektoroidut tavuscanauksen ja bittikohtaisen negaation apufunktiot.
- `Error`: Koodaus- ja purkuvirheiden enum, joka toteuttaa `Display`- ja `core::error::Error`-rajapinnat.
