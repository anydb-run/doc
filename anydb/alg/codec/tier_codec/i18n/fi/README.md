# tier_codec

Ydinsäikeelle kohdennetun tallennusmoottorin kerroksellinen pakkaus- ja purkauskirjasto. Syöteominaisuuksien ja tallennuskerroksen perusteella valitaan joko alkuperäisen datan säilytys, LZ4- tai Zstd-pakkaus.

## Ydinominaisuudet

- `LocalTierCodec`-objektia saa käyttää vain sen luoneessa säikeessä. Kun `with_local_tier_codec` lainaa sen ensimmäistä kertaa, se luo kekoon kohdistetun pakkaus- ja purkausobjektin, jota sama säie käyttää myöhemmin uudelleen ja joka vapautetaan säikeen päättyessä. Sisäkkäinen lainaus palauttaa virheen `CodecBusy`. Alkuperäisten ruutujen purkaminen ei edellytä pakkaus- ja purkausobjektin alustamista.
- Magic-numeroiden ja korkean entropian pikasirklaus: tunnistaa automaattisesti JPEG-, PNG-, WebP-, MP4-, HEIC-, GZIP- ja ZSTD-tyyppiset jo painatut magic-numerot ja ohittaa ne suoraan; näytteistää suuret syötteet FearlessSIMD:n tilastollisen jakauman avulla ja tukee inherited_high_entropy-liputteen läpäisyä toistuvien tarkistusten välttämiseksi.
- Hyödyt ja turvallisuusraide: jos painantatehokkuus on alle n. 3,125 % tai syöte on liian pieni, palautetaan automaattisesti Raw-muotoon; purkutukiraja ja dekoodausikkuna validoidaan tiukasti purkubombin ehkäisemiseksi.

## Käyttöesimerkki

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
