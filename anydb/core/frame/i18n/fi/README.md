# anydb_frame

Adaptiivinen pakkauskehys, joka tarjoaa LZ4-koodauksen CRC32-integriteettitarkistuksella rekordien, sivujen ja ylitystiedostojen pakkaamiseksi.

Lyhyet ja pakkaamattomat kuormat tallennetaan ennallaan; kehys lisätään vain, jos pakkaamisesta on todellista hyötyä. Kehyksen otsakkeeseen kirjataan alkuperäinen pituus sekä IEEE CRC-32. Purkamisen aikana tarkistetaan yhtenäisesti magia, versio, pituus ja tarkistussumma, jolloin katkeamiset ja vauriot havaitaan. Purkatun tuloksen oletusarvoinen yläraja on 64 MiB.

## Käyttö

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Pakkaaminen");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Purkaminen") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Pakattaville kuormille lisätään kehys"),
}
```

Useissa peräkkäisissä kutsuissa samaa puskuria voidaan käyttää uudelleen:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Pakkaaminen");
```

## Rajapinnat

- `Frame::pack_adaptive`: Palauttaa lyhyet ja pakkaamattomat kuormat ennallaan; magialla alkavat alkuperäiset kuormat pakataan aina kehykseen, jotta molemmat muodot voidaan erottaa toisistaan.
- `Frame::pack_adaptive_into`: Kirjoittaa kutsujan puskuriin ja käyttää erillistä `scratch`-puskuria pakkauspuskurin uudelleenkäyttöön; samankokoisten tietojen toistuvassa pakkaamisessa puskuria ei enää nollata uudelleen.
- `Frame::unpack`: Käyttää kehyksettömän syötteen suoraan lainattuna, kun taas kehyksellisen syötteen purkamisen jälkeen palautetaan omat tavut.
