# anydb_frame

Adaptieve compressieframes die LZ4-codering met CRC32-integriteitscontrole bieden voor records, pagina's en overflowbestanden.

Korte en niet-comprimeerbare ladingen worden ongewijzigd bewaard; een frame wordt alleen toegevoegd als compressie daadwerkelijk voordeel oplevert. De framekop registreert de oorspronkelijke lengte en de IEEE CRC-32. Bij het uitpakken worden de magic number, versie, lengte en checksum uniform gecontroleerd, waardoor afgeknotte of beschadigde data worden gedetecteerd. De standaardlimiet voor decompressie-uitvoer is 64 MiB.

## Gebruik

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("inpakken");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("uitpakken") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("comprimeerbare ladingen krijgen een frame"),
}
```

Bij veelvuldige aanroepen kan dezelfde buffer hergebruikt worden:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("inpakken");
```

## Interface

- `Frame::pack_adaptive`: korte en niet-comprimeerbare ladingen worden ongewijzigd geretourneerd; oorspronkelijke ladingen die beginnen met de frame-magic number krijgen altijd een frame toegevoegd, zodat beide vormen onderscheidbaar blijven.
- `Frame::pack_adaptive_into`: schrijft naar de buffer van de aanroeper en hergebruikt de compressiebuffer via een aparte `scratch`; bij herhaalde compressie van dezelfde grootte wordt de buffer niet opnieuw op nul gezet.
- `Frame::unpack`: invoer zonder frame wordt direct geleend; invoer met frame wordt na decompressie geretourneerd als een eigen byte-allocatie.
