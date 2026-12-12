# anydb_frame

Marcadors de compressió adaptativa que proporcionen codificació LZ4 amb verificació d'integritat CRC32 per a registres, pàgines i fitxers de desbordament.

Les càrregues curtes i incompressibles es conserven tal qual; només s'afegeix un marcador quan la compressió ofereix un benefici real. L'encapçalament del marcador enregistra la longitud original i el CRC-32 d'IEEE; durant la desempaquetació es comproven de manera unificada el número màgic, la versió, la longitud i la suma de comprovació, cosa que permet detectar truncaments i danys. El límit predeterminat del resultat descomprès és de 64 MiB.

## Ús

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("empaquetat");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("desempaquetat") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("les càrregues compressibles afegiran un marcador"),
}
```

Per a crides freqüents, es pot reutilitzar el mateix búfer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("empaquetat");
```

## Interfície

- `Frame::pack_adaptive`：retorna les càrregues curtes i incompressibles tal qual; a les càrregues originals que comencen pel número màgic d'un marcador sempre s'hi afegeix un marcador, per garantir que ambdues formes siguin diferenciables.
- `Frame::pack_adaptive_into`：escriu en el búfer de qui fa la crida i reutilitza el búfer de compressió mitjançant un `scratch` independent; quan es comprimeix repetidament una càrrega de la mateixa mida, ja no es reinicialitza.
- `Frame::unpack`：els inputs sense marcador es retornen directament com a préstec; els inputs amb marcador es descomprimeixen i retornen els bytes propis.
