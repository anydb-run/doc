# burr_map

Bumped Ribbon Retrieval (BuRR) -toteutus staattiseen vain-lukuiseen avain–arvo-mappaukseen; tukee mielivaltaisen bittileveyden (1–64 bittiä) arvojen tallennusta, tilankäyttöä lähellä informaatioteoreettista alarajaa, kohdistusvaatimuksetonta nollakopiointinäkymää sekä `fearless_simd`-pohjaista kaistallista GF(2) -vektoroitua pistetulokyselyä.

${ ./bench.md }

## Ominaisuudet

- Puhtaasti `no_std` + `alloc` -pohjainen toteutus ilman `unsafe`-koodia
- Monikerroksinen kaistallinen lineaarinen järjestelmä ja lohkojen ylivuokoraja-arvo (bump threshold); loput alkiot sijoittuvat järjestyksessä olevaan täsmälliseen takautumisalueeseen, mikä varmistaa ainutlaistujen avainten joukon onnistuneen rakentamisen
- Kirjoitettavat arvot trunkeerataan automaattisesti bittileveyden maskin mukaisesti; kyselyssä ei tallennettua avainta palautetaan mielivaltainen saman bittileveyden arvo
- Tiukasti versioitu serialisointimuoto, joka dekoodauksessa tarkistaa tunnisteet, version, bittileveyden, layoutin, täytteen bitit ja loppuosan redundanssin; tukee nollakopiointilainaa bittijonoista ilman kohdistusvaatimuksia
- Tavallisille bittikohtaisille bittileveyksille (8, 16, 32 ja 64 bittiä) tarjoaa haarautumattomia SIMD-pistetuloksia ja neljän haaran lomitetut eräkyselyt; `no_std`-ympäristössä siirtyy käännösajassa määritettyyn perusvektoritasoon

## Käyttöesimerkki

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Rakennetaan staattinen vain-lukuinen mappaus 8-bittisellä arvoleveydellä
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Serialisoinnin jälkeen mappaus lainataan suoraan nollakopiointinäkymänä kyselyitä varten
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Rajapintaselostus

### BurrMap

- `from_pairs`: Rakentaa mappauksen ennalta hashatuista `(hash, val)` -pareista; hylkää toistuvat hashtaukset ja sallittuja rajoja ylittävät bittileveydet
- `from_key_vals`: Rakentaa mappauksen `ihash::hash64`-funktiolla haashaetuista bittijonoavaimista
- `get_hash` / `get_key`: Yhden avaimen kysely
- `get_batch`: Eräkysely haashetuilla; kirjoittaa syöte- ja tulostejakojen yhteisen etuliitteen
- `len` / `is_empty` / `bits`: Palauttaa avainten määrän, onko mappaus tyhjä sekä arvojen bittileveyden
- `bytes` / `overhead_ratio`: Palauttaa koko serialisoidun tavumäärän ja ihanteelliseen alarajaan nähden ylimääräisen tilan suhteen
- `to_bytes` / `from_bytes`: Koodaa ja dekoodaa tiukasti tarkistettua binäärimuotoa
- `as_ref`: Lainaa mappauksen nollakopiointinäkymäksi `BurrMapRef`

### BurrMapRef

- `from_bytes`: Tarkistaa ja lainaa bittijonon ilman dynaamista muistinvarausta; kohdistusvaatimuksia ei ole
- `get_hash` / `get_key` / `get_batch`: Samat kyselyrajapinnat kuin `BurrMap`-rakenteessa
- `len` / `is_empty` / `bits`: Palauttaa avainten määrän, onko mappaus tyhjä sekä arvojen bittileveyden

### Error

- `DuplicateKey`: Syötteessä esiintyy toistuva avainhashtaus
- `InvalidBits`: Arvon bittileveys ei ole välillä `1..=64`
- `InvalidFormat`: Tunniste, versio, varatut liput, täytteen bitit tai lopputavut ovat virheellisiä
- `Truncated`: Syötepuskuri päättyy ennenaikaisesti
- `InvalidLayout`: Pää, kerroksen parametrit tai takautumisalueen rajoitteet ovat rikkoutuneet

## Liittyvät riippuvuudet

- [ihash](https://crates.io/crates/ihash): Deterministinen, nopea 64-bittinen ei-salattu hashtaus
- [fearless_simd](https://crates.io/crates/fearless_simd): `unsafe`-kooditon, alustariippumaton SIMD-abstractio
