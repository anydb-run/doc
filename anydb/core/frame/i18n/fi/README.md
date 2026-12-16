# anydb_frame

Adaptiiviset pakkauskehykset, jotka tarjoavat LZ4-koodauksen CRC32-integriteettitarkistuksilla tietueille, sivuille ja spill-tiedostoille.

Lyhyt ja puristumattomat hyötykuormat tallennetaan sellaisinaan; kehys lisätään vain, kun pakkaaminen todella tuottaa hyötyä. Kehyksen otsikkoon tallennetaan alkuperäinen pituus ja IEEE CRC-32. Purettaessa tarkistetaan taikamäärä, versio, pituus ja tarkistussumma, mikä havaitsee katkeamisen ja korruptoitumisen. Puretun tulosteen oletusarvoinen enimmäiskoko on 64 MiB.

## Käyttö

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

Tiheästi toistuvissa kutsuissa käytä samaa puskuria uudelleen:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Käyttöliittymä

- `Frame::pack_adaptive`: Lyhyet ja puristumattomat hyötykuormat palautetaan sellaisinaan; kehyksen taikamäärällä alkavat raakahyötykuormat kehystetään aina, jotta kaksi muotoa voidaan erottaa toisistaan.
- `Frame::pack_adaptive_into`: Kirjoittaa kutsujan puskuriin ja käyttää pakkauspuskuria uudelleen erillisen `scratch`-puskurin kautta; kun samankokoista dataa pakataan toistuvasti, puskuria ei enää nollata uudelleen.
- `Frame::unpack`: Kehystämätön syöte lainataan suoraan; kehystetty syöte puretaan ja palautetaan omistettuina tavuina.
