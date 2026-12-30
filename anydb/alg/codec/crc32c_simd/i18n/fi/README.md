# crc32c_simd

Laitetehostettu Castagnoli-tarkistuskirjasto, joka tukee virtauspohjaista allokaatiotonta tilaislaskentaa ja turvaa taulopohjaisen paluun no_std-ympäristössä.

## Keskeiset ominaisuudet

- Laitesyrjan suorapolku: aarch64-alustalla käytetään kolmionauhaista parallia CRC-syrjäkomentoa ja käännösaikaisen siirtoaulun taitelemista, x86_64-alustalla kolmionauhaista SSE4.2-syrjäkomentoa yhdessä ajoaikaisen ominaisuustunnistuksen ja automaattisen jakamisen kanssa.
- Käännösaikainen turvallinen paluu: alustalla, joka ei tue laitetehostetta tai jossa std-ominaisuus on poissa käytöstä, palataan automaattisesti käännösaikana generoituun 8-osaiseen viilauksen taulukatseluun perustuvaan toteutukseen.
- Allokaatioton virtausrajapinta: tarjoaa yksittäisen tarkistuksen crc32c, inkrementaalisen jatkolaskennan crc32c_append ja uudelleenkäytettävän tilakonemekanismin Crc32cHasher.

## Käyttöesimerkki

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Yksittäinen standardin testivektorin laskenta
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Viilauksen jatkolaskennan ja virtausimittimen tulokset ovat yhdenmukaiset
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
