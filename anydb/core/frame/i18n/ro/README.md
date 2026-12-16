# anydb_frame

Cadre de compresie adaptivă, care oferă codificare LZ4 cu verificări de integritate CRC32 pentru înregistrări, pagini și fișiere de spill.

Pachetele scurte și cele necompresibile sunt stocate așa cum sunt; un cadru este adăugat doar atunci când compresia aduce efectiv un beneficiu. Antetul cadrului înregistrează lungimea originală și CRC-32 IEEE. La decompresie, numărul magic, versiunea, lungimea și checksum-ul sunt toate verificate, detectând trunchierea și coruperea. Valoarea implicită maximă pentru ieșirea decompresată este de 64 MiB.

## Utilizare

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("sarcinile utile compresibile sunt încadrate"),
}
```

Pentru apeluri de înaltă frecvență, reutilizați același buffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Interfață

- `Frame::pack_adaptive`: Pachetele scurte și cele necompresibile sunt returnate așa cum sunt; pachetele brute care încep cu numărul magic al cadrului sunt întotdeauna încadrate, asigurând că cele două forme pot fi distinse.
- `Frame::pack_adaptive_into`: Scrie în buffer-ul apelantului și reutilizează buffer-ul de compresie printr-un `scratch` separat; atunci când se comprimă în mod repetat date de aceeași dimensiune, nu mai resetează buffer-ul la zero.
- `Frame::unpack`: Intrarea neîncadrată este împrumutată direct; intrarea încadrată este decompresată și returnată ca octeți deținuți.
