# anydb_frame

Adaptivno komprimirani okviri pružaju LZ4 kodiranje s CRC32 provjerom integriteta za zapise, stranice i datoteke za ispis izvan prostora.

Kratka i nekompresibilna opterećenja pohranjuju se nepromijenjena; okvir se dodaje samo ako kompresija doista donosi korist. Zaglavlje okvira bilježi izvornu duljinu i IEEE CRC-32; pri raspakiravanju provjeravaju se identifikator, verzija, duljina i kontrolni zbroj, čime se otkrivaju prekidi i oštećenja. Zadani gornji prag dekomprimiranog rezultata iznosi 64 MiB.

## Upotreba

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("spakiranje");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("raspakiranje") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("kompresibilno opterećenje dobiva okvir"),
}
```

Pozivi visoke frekvencije mogu ponovno upotrebljavati isti bufer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("spakiranje");
```

## Sučelja

- `Frame::pack_adaptive`: kratka i nekompresibilna opterećenja vraćaju se nepromijenjena; izvorno opterećenje koje počinje identifikatorom okvira uvijek dobiva okvir, čime se jamči da se oba oblika mogu razlikovati.
- `Frame::pack_adaptive_into`: zapisuje u bufer pozivatelja te zasebnim `scratch` prostorom ponovno upotrebljava kompresijski bufer; pri ponovnoj kompresiji podataka iste veličine više se ne poništava.
- `Frame::unpack`: ulaz bez okvira izravno se posudjuje, a ulaz s okvirom nakon dekompresije vraća vlastite bajtove.
