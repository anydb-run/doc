# anydb_frame

Adaptivni kompresijski okviri koji omogućuju LZ4 kodiranje s CRC32 provjerama integriteta za zapise, stranice i datoteke izlijevanja.

Kratki i nekompresibilni podaci pohranjuju se nepromijenjeni; okvir se dodaje tek kada kompresija doista donese korist. Zaglavlje okvira bilježi izvornu duljinu i IEEE CRC-32. Pri rastavljanju provjeravaju se čarobni broj, verzija, duljina i kontrolni zbroj, čime se otkriva skraćivanje i oštećenje. Zadana najveća vrijednost za rastavljenu izlaznu masu podataka iznosi 64 MiB.

## Upotreba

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

Za pozive visoke učestalosti ponovno upotrijebite isti predmemorirani prostor:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Sučelje

- `Frame::pack_adaptive`: Kratki i nekompresibilni podaci vraćaju se nepromijenjeni; sirovi podaci koji počinju čarobnim brojem okvira uvijek se obuhvaćaju okvirom, čime se osigurava da se ta dva oblika mogu razlikovati.
- `Frame::pack_adaptive_into`: Piše u predmemorirani prostor pozivatelja i ponovno upotrebljava predmemorirani prostor za kompresiju putem zasebnog `scratch`; pri ponovljenom komprimiranju podataka iste veličine više ne poništava predmemorirani prostor na nulu.
- `Frame::unpack`: Neokvirani ulaz izravno se posuđuje; okvirani ulaz rastavlja se i vraća kao vlastiti niz bajtova.
