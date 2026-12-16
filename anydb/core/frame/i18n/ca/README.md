# anydb_frame

Frames de compressió adaptativa que proporcionen codificació LZ4 amb comprovacions d'integritat CRC32 per a registres, pàgines i fitxers de desbordament.

Els payloads curts i els payloads incompressibles s'emmagatzemen tal qual; només s'afegeix un frame quan la compressió ofereix realment un benefici. L'encapçalament del frame registra la longitud original i el CRC-32 d'IEEE. En desempaquetar, es verifiquen el número màgic, la versió, la longitud i la suma de comprovació, cosa que permet detectar truncaments i corrupcions. El màxim predeterminat per a la sortida descomprimida és de 64 MiB.

## Ús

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

Per a crides d'alta freqüència, reutilitzeu el mateix búfer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Interfície

- `Frame::pack_adaptive`: Els payloads curts i els payloads incompressibles es retornen tal qual; els payloads bruts que comencen amb el número màgic del frame sempre s'empaqueten en un frame, cosa que garanteix que es puguin distingir les dues formes.
- `Frame::pack_adaptive_into`: Escriu en el búfer del cridador i reutilitza el búfer de compressió mitjançant un `scratch` separat; quan es comprimeix repetidament la mateixa mida, ja no reinicialitza el búfer a zero.
- `Frame::unpack`: La informació no empaquetada en un frame es retorna directament com a préstec; la informació empaquetada en un frame es descomprimeix i es retorna com a bytes propietat.
