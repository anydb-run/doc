# anydb_frame

Adaptív tömörített keretek, amelyek CRC32-egészségellenőrzéssel ellátott LZ4-kódolást biztosítanak a napló-, oldal- és túlcsordulási fájlok számára.

A rövid és nem tömöríthető terhelések változatlanul megmaradnak, és csak akkor kerül sor keret hozzáadására, ha a tömörítés valóban előnyt jelent. A keretfej rögzíti az eredeti hosszúságot és az IEEE CRC-32-t; a kicsomagolás során egységesen ellenőrzik a mágikus számot, a verziót, a hosszúságot és az ellenőrzőösszeget, így észlelhető a csonkolás és a sérülés. A dekódolt eredmény alapértelmezés szerinti felső határa 64 MiB.

## Használat

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Csomagolás");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Kicsomagolás") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("A tömöríthető terhelés keretet ad hozzá"),
}
```

Gyakori hívások esetén ugyanaz a puffer újra felhasználható:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Csomagolás");
```

## Interfészek

- `Frame::pack_adaptive`: a rövid és nem tömöríthető terheléseket változatlanul visszaadja; a keretmágikus számmal kezdődő eredeti terhelésekhez mindig keretet ad, így a két forma megkülönböztethető.
- `Frame::pack_adaptive_into`: a hívó fél pufferébe ír, és egy külön `scratch` segítségével újra felhasználja a tömörítési pufferet; ugyanabban a méretben történő ismételt tömörítéskor már nem állítja vissza nullára.
- `Frame::unpack`: a keret nélküli bemenetet közvetlenül kölcsönzi; a keretes bemenetet dekódolás után saját bájtként adja vissza.
