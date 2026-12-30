# ultra_loglog

`no_std`- ja `alloc`-ympäristöjä tukeva UltraLogLog-kardinaalisuusarviointikirjasto, joka toteuttaa Otmar Ertl'n VLDB 2024 -konferenssissa esittämän 8-bittisen rekisterikoodauksen ja suljetun muodon FGRA-estimaattorin.

Käyttää [fearless_simd](https://crates.io/crates/fearless_simd) -kirjastoa rekisterien yhdistämisen vektorointiin, [libm](https://crates.io/crates/libm) -kirjastoa standardikirjastosta riippumattomia matemaattisia laskutoimituksia varten ja [ihash](https://crates.io/crates/ihash) -kirjastoa oletusarvoista tavuhajautusta varten.

## Suorituskykyarviointi

Seuraavat mittaustulokset on saatu suorittamalla vertailutestejä Apple Silicon -alustalla julkaistulla koontiversiolla.

Yhdistämisen läpäisykyky (vektoroitu ja skalaarinen referenssitoteutus vertailussa):

- `p=10` (1024 tavun rekisterit): vektoroitu `91.5 ns` (`11.19 GB/s`), skalaarinen `941.9 ns`, nopeutus `10.30x`
- `p=12` (4096 tavun rekisterit): vektoroitu `370.9 ns` (`11.04 GB/s`), skalaarinen `4150.9 ns`, nopeutus `11.19x`
- `p=14` (16384 tavun rekisterit): vektoroitu `1488.4 ns` (`11.01 GB/s`), skalaarinen `26190.1 ns`, nopeutus `17.60x`

Yksittäisten ja neljän tien avattuina erinä suoritettavien sisällysten läpäisykyky (1 000 000 satunnaista 64-bittistä hajautusarvoa):

- `p=10`: yksittäinen `1.75 ns/op` (`570.5 M/s`), erä `1.59 ns/op` (`630.5 M/s`)
- `p=12`: yksittäinen `2.32 ns/op` (`431.2 M/s`), erä `2.16 ns/op` (`463.4 M/s`)
- `p=14`: yksittäinen `3.79 ns/op` (`263.6 M/s`), erä `3.44 ns/op` (`290.7 M/s`)

Tarkkuusarviointi (kardinaalisuus `100000`, 256 riippumatonta koetta):

- `p=10` (muistia 1024 tavua): keskimääräinen poikkeama `-0.034%`, mitattu suhteellinen standardivirhe `2.304%`, teoreettinen arvo `2.444%`, saman muistimäärän HyperLogLog-teoreettinen arvo `3.250%`
- `p=12` (muistia 4096 tavua): keskimääräinen poikkeama `-0.162%`, mitattu suhteellinen standardivirhe `1.200%`, teoreettinen arvo `1.222%`, saman muistimäärän HyperLogLog-teoreettinen arvo `1.625%`

## Ominaisuudet

- Tarkkuusparametrin sallittu vaihteluväli on `4..=20`. Arvon ollessa vaihteluvälin ulkopuolella tai tarkkuuden ollessa epäsopiva palautetaan eksplisiittisesti virhe
- Yksitävuiset rekisterit koodataan muodossa `(k << 2) | h`, jossa `0` tarkoittaa tyhjää lokeroa, kuusi ylimpää bittiä tallentavat päärankin ja kaksi alinta bittiä sekundaarisen historiabitti.
- Sisällytys ja yhdistäminen käyttävät samoja rekisterinsiirtosääntöjä, jotka toteuttavat kommutatiivisuuden, associatiivisuuden ja idempotenttisuuden
- Yhdistämisen ydin toteutetaan haarautumattomilla vektoriohjeilla, ja se on tavu tavalla vastaavassa skaalallisessa referenssitoteutuksessa
- Sisäänrakennettu serialisointimuoto, jossa on maaginen numero, versio, varatut kentät sekä rekisterien pätevyystarkistus; tukee nollakopiointia hyödyntävää lainattua näkymää suoraan arviointiin
- Puhdas turvallinen Rust-toteutus, jossa ei ole `unsafe`-koodia

## Käyttöesimerkki

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Kirjoitetaan kahteen riippumattomaan luonnokseen avainjoukot, joilla on päällekkäisyyttä.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Vektoroidun rekisterien yhdistämisen käyttö.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serialisoidaan ja tarkistetaan sekä luetaan nollakopiointia hyödyntävän lainatun näkymän avulla.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Rajapintaseloste

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: tarkkuuden rajat ja serialisointipäytteen pituuden vakiot
- `UltraLogLog`: muuttuvan kardinaalisuuden arviointiluonnos, jossa on käytettävissä `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes` ja `as_ref`
- `UltraLogLogRef`: serialisoituihin tavuihin perustuva nollakopiointia hyödyntävä vain-lukunäkymä, jossa on käytettävissä `from_bytes`, `precision`, `estimate`, `as_bytes` ja `is_empty`
- `merge_bytes`: vektoriohjeisiin perustuva paikan päällä suoritettava rekisteritavujen yhdistäminen
- `merge_bytes_scalar` ja `merge_reg_scalar`: skalaariset referenssiyhdistämisfunktiot, joita käytetään vastaavuustarkistukseen ja vertailuarvioinnissa
- `Error`: virheenumeraatio, joka palautetaan parametritarkistuksen, yhdistämisen tai deserialisoinnin epäonnistuessa; toteuttaa `Display`- ja `core::error::Error`-rajapinnat
