# anydb_frame

Adaptiv komprimeringsram som tillhandahåller LZ4-kodning med CRC32-integritetskontroll för poster, sidor och spillfiler.

Korta och okomprimerbara payload sparas oförändrade; en ram läggs endast till om komprimeringen faktiskt ger en vinst. Ramhuvudet registrerar den ursprungliga längden samt IEEE CRC-32. Vid uppackning kontrolleras enhetligt magiskt nummer, version, längd och kontrollsumma, vilket gör att avkortning och skador kan upptäckas. Standardgränsen för uppkomprimerat resultat är 64 MiB.

## Användning

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("packning");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("uppackning") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("komprimerbar payload får en ram"),
}
```

Vid frekventa anrop kan samma buffert återanvändas:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("packning");
```

## Gränssnitt

- `Frame::pack_adaptive`: Korta och okomprimerbara payload returneras oförändrade; en rå payload som börjar med ett ram-magiskt nummer får alltid en ram, vilket säkerställer att de två formerna kan skiljas åt.
- `Frame::pack_adaptive_into`: Skriver till anroparens buffert och återanvänder komprimeringsbufferten via en separat `scratch`; vid upprepad komprimering av samma storlek nollställs bufferten inte längre.
- `Frame::unpack`: Rå indata utan ram lånas direkt; indata med ram uppkomprimeras och returnerar sedan ägda byte.
