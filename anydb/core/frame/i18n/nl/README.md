# anydb_frame

Adaptieve compressieframes die LZ4-codering met CRC32-integriteitscontroles bieden voor records, pagina's en spill-bestanden.

Korte en niet-comprimeerbare payloads worden ongewijzigd opgeslagen; een frame wordt alleen toegevoegd wanneer compressie daadwerkelijk een voordeel oplevert. De frameheader bevat de oorspronkelijke lengte en IEEE CRC-32. Bij het uitpakken worden het magische getal, de versie, de lengte en de checksum allemaal geverifieerd, waardoor inkorting en corruptie worden gedetecteerd. De standaardmaximumwaarde voor de uitgepakte uitvoer is 64 MiB.

## Gebruik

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

Voor aanroepen met een hoge frequentie, hergebruik dezelfde buffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Interface

- `Frame::pack_adaptive`: Korte en niet-comprimeerbare payloads worden ongewijzigd geretourneerd; ruwe payloads die beginnen met het magische getal van het frame worden altijd omkaderd, zodat de twee vormen van elkaar te onderscheiden zijn.
- `Frame::pack_adaptive_into`: Schrijft in de buffer van de aanroeper en hergebruikt de compressiebuffer via een aparte `scratch`; bij herhaaldelijk comprimeren van dezelfde grootte wordt de buffer niet opnieuw op nul gezet.
- `Frame::unpack`: Niet-omkaderde invoer wordt rechtstreeks geleend; omkaderde invoer wordt uitgepakt en als eigen bytes geretourneerd.
