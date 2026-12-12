# anydb_frame

Cadre de compresie adaptivă, care oferă codificare LZ4 cu verificare a integrității CRC32 pentru înregistrări, pagini și fișiere de overflow.

Încărcăturile scurte și cele necompresibile sunt păstrate intacte; cadrele sunt adăugate doar când compresia aduce un beneficiu real. Antetul cadrului înregistrează lungimea originală și IEEE CRC-32; la deîmpachetare se verifică în mod unitar semnătura magică, versiunea, lungimea și suma de control, permițând detectarea trunchierilor și a coruperilor. Limita implicită pentru rezultatul decompresiei este de 64 MiB.

## Utilizare

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("împachetare");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("deîmpachetare") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("încărcăturile compresibile primesc un cadru"),
}
```

Pentru apeluri frecvente, se poate reutiliza același bloc de buffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("împachetare");
```

## Interfețe

- `Frame::pack_adaptive`: încărcăturile scurte și cele necompresibile sunt returnate intacte; încărcăturile originale care încep cu semnătura magică a cadrului primesc întotdeauna un cadru, asigurând distincția între cele două forme.
- `Frame::pack_adaptive_into`: scrie în buffer-ul furnizat de apelant și reutilizează buffer-ul de compresie printr-o zonă `scratch` independentă; la compresia repetată a datelor de aceeași dimensiune, buffer-ul nu mai este resetează.
- `Frame::unpack`: intrările fără cadru sunt returnate prin referință directă; intrările cu cadru, după decompresie, returnează octeți proprii.
