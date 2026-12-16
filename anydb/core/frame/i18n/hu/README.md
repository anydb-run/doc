# anydb_frame

Adaptív tömörítési keretek, amelyek LZ4-kódolást biztosítanak CRC32-egészségellenőrzésekkel rekordokhoz, oldalakhoz és spill-fájlokhoz.

A rövid és tömöríthetetlen terhek változatlanul kerülnek tárolásra; keret csak akkor kerül hozzáadásra, ha a tömörítés tényleges előnyt eredményez. A keretfejléc rögzíti az eredeti hosszúságot és az IEEE CRC-32-t. Kicsomagoláskor a mágikus számot, a verziót, a hosszúságot és az ellenőrzőösszeget is ellenőrzik, így észlelhető a csonkolás és a sérülés. A kicsomagolt kimenet alapértelmezett maximális mérete 64 MiB.

## Használat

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

Nagy frekvenciájú hívások esetén használja újra ugyanazt a puffert:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Felület

- `Frame::pack_adaptive`: A rövid és tömöríthetetlen terhek változatlanul kerülnek visszaadva; a keretmágikus számmal kezdődő nyers terheket mindig keretbe foglalják, így a két forma megkülönböztethető.
- `Frame::pack_adaptive_into`: A hívó puffereibe ír, és külön `scratch` segítségével újrahasználja a tömörítési puffert; az azonos méretű adatok ismételt tömörítésekor már nem nullázza újra a puffert.
- `Frame::unpack`: A keret nélküli bemenetet közvetlenül kölcsönzi; a keretbe foglalt bemenetet kicsomagolja, és tulajdonolt bájtként adja vissza.
