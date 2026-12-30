# myers_dist

`no_std`-tukeva Myersin bittirinnakkainen editointietäisyys- ja Ukkonenin nauhamainen painotettu Levenshtein-etäisyyskirjasto, jossa on sisäänrakennettu [fearless_simd](https://crates.io/crates/fearless_simd) -pohjainen yhteisten etuliitteiden ja pääliitteiden poisto.

Yksikkökustannustilanteissa käytetään Myersin bittirinnakkaispolkua, ei-negatiivisilla mukautetuilla painoilla ja kynnysarvolla katkaistuissa tilanteissa Ukkonenin epäsymmetristä nauhamaista dynaamista ohjelmointia; semantiikka vastaa PostgreSQL:n `levenshtein`- ja `levenshtein_less_equal`-toimintoja.

## Suorituskykyarvio

Arviointiympäristönä oli Apple M2 Max, ja tulokset mitattiin `bench`-määritystiedostolla (optimoitu täydellisellä linkkauksella). Kaikkien polkujen varmistustunnukset olivat identtiset.

- ASCII-pituus 16: Myers 63.12 ns, skalaarinen dynaaminen ohjelmointi 250.68 ns (3.97-kertainen nopeutus)
- ASCII-pituus 64: Myers 277.41 ns, skalaarinen dynaaminen ohjelmointi 3581.13 ns (12.91-kertainen nopeutus)
- ASCII-pituus 128: Myers 857.79 ns, skalaarinen dynaaminen ohjelmointi 18604.90 ns (21.69-kertainen nopeutus)
- ASCII-pituus 255: Myers 2176.60 ns, skalaarinen dynaaminen ohjelmointi 69448.55 ns (31.91-kertainen nopeutus)
- Unicode-pituus 16: merkkisiivutus 80.02 ns, merkkijono 122.71 ns, skalaarinen dynaaminen ohjelmointi 337.07 ns (4.21-kertainen nopeutus)
- Unicode-pituus 64: merkkisiivutus 369.12 ns, merkkijono 650.58 ns, skalaarinen dynaaminen ohjelmointi 4393.22 ns (11.90-kertainen nopeutus)
- Unicode-pituus 128: merkkisiivutus 1620.96 ns, merkkijono 1163.87 ns, skalaarinen dynaaminen ohjelmointi 18795.30 ns (11.60-kertainen nopeutus)
- Unicode-pituus 255: merkkisiivutus 3309.11 ns, merkkijono 4949.59 ns, skalaarinen dynaaminen ohjelmointi 72872.69 ns (22.02-kertainen nopeutus)
- Yhteinen etuliite 256 tavua (epäsovinto kohdassa 240): vektoripolku 6.69 ns, skalaaripolku 95.93 ns (14.33-kertainen nopeutus)

## Ominaisuudet

- Yhteiset etuliitteet ja pääliitteet poistetaan ensin SIMD:llä, ja UTF-8-merkkijonot supistetaan merkkirajojen mukaan, mikä lyhentää ydinlaskennan pituutta
- Yksikkökustannuksissa käytetään Myersin bittirinnakkaisalgoritmia: lyhyet syötteet käsitellään yhden sanan polulla, keskisuuret syötteet pinossa olevilla monisanaisilla lohkoilla ja erittäin pitkät syötteet palauttavat heap-allokoinnin, kun `alloc` on käytössä
- Tukee mielivaltaisia ei-negatiivisia sisä-, poisto- ja korvauspainoja sekä kynnysarvolla katkaisua. Nauhan leveys rajataan todellisen diagonaalipikenteen mukaan, ja nollakustannukset sekä epäsymmetriset painot käsitellään oikein
- Puhdas ja turvallinen Rust-toteutus, jossa ei ole `unsafe`-koodeja. Kun `alloc` on poistettu käytöstä, ohjelma toimii pinon kapasiteetin rajoissa ilman allokointia

## Käyttöesimerkki

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Yksikkökustannuksella laskettu tavun editointietäisyys (Myersin bittirinnakkaistettu versio).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD:llä poistettujen yhteisten etuliitteiden ja pääliitteiden pituus.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8-merkkijonon Unicode-editointietäisyys.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQLin semantiikkaa vastaava painotettu Levenshtein-etäisyys.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Ei-negatiivisia painoja hylätään.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Käyttöliittymäseloste

- `Cost`: ei-negatiivisten operaatioiden painorakenne, johon kuuluvat `ins`, `del` ja `sub` -kentät sekä `UNIT`, `new`, `try_new` ja `is_unit`
- `Error`: virheluettelo, joka sisältää `NegativeCost`, `InputTooLong` ja `Overflow`. Toteuttaa `Display` ja `core::error::Error`
- `edit_bytes`: yksikkökustannuksella laskettu tavusiivun editointietäisyys (vaatii `alloc`-ominaisuuden käytön)
- `try_edit_bytes`, `try_edit_chars` ja `try_edit_str`: virheen palauttavat yksikkökustannuksella lasketut editointietäisyydet, jotka tukevat allokointia välttävää `no_std`-käyttöä
- `try_distance_bytes`, `try_distance_chars` ja `try_distance_str`: tarkat painotetut editointietäisyydet mielivaltaisilla ei-negatiivisilla painoilla
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal` ja `try_distance_str_less_equal`: kynnysarvolla katkaistut painotetut editointietäisyydet, jotka palauttavat `min(distance, max_d + 1)`
- `common_prefix_len` ja `common_suffix_len`: vektoriohjeisiin perustuvat funktiot, jotka laskevat pisimmän yhteisen tavuetuliitteen ja -pääliitteen pituuden
