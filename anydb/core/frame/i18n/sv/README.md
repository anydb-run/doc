# anydb_frame

Adaptiva komprimeringsramar som tillhandahåller LZ4-kodning med CRC32-integritetskontroller för poster, sidor och spillfiler.

Korta och okomprimerbara nyttolaster lagras oförändrade; en ram läggs endast till när komprimering faktiskt ger en fördel. Ramhuvudet registrerar den ursprungliga längden och IEEE CRC-32. Vid uppackning verifieras magiska numret, versionen, längden och kontrollsumman, vilket upptäcker trunkering och skador. Standardvärdet för maximal dekomprimerad utdata är 64 MiB.

## Användning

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

För anrop med hög frekvens, återanvänd samma buffert:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Gränssnitt

- `Frame::pack_adaptive`: Korta och okomprimerbara nyttolaster returneras oförändrade; råa nyttolaster som börjar med ramens magiska nummer ramas alltid in, vilket säkerställer att de två formerna kan skiljas åt.
- `Frame::pack_adaptive_into`: Skriver till anroparens buffert och återanvänder komprimeringsbufferten via en separat `scratch`; vid upprepad komprimering av samma storlek nollställs bufferten inte längre.
- `Frame::unpack`: Oramad indata lånas direkt; ramad indata dekomprimeras och returneras som ägda bytes.
