# anydb_frame

Fotogramas de compresión adaptativa, que proporcionan codificación LZ4 con verificación de integridade CRC32 para rexistros, páxinas e ficheiros de desbordamento.

As cargas curtas e as non compresibles consérvanse tal cal; só se engade un fotograma cando a compresión ofrece un beneficio real. O cabeceiro do fotograma rexistra a lonxitude orixinal e o CRC-32 de IEEE; durante a desempaquetaxe compróbanse de maneira unificada o número máxico, a versión, a lonxitude e a suma de verificación, o que permite detectar truncamentos e danos. O límite predeterminado do resultado descomprimido é de 64 MiB.

## Uso

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("empaquetado");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("desempaquetado") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("as cargas compresibles engaden un fotograma"),
}
```

Para chamadas de alta frecuencia, pódese reutilizar o mesmo búfer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("empaquetado");
```

## Interfaz

- `Frame::pack_adaptive`: devolve as cargas curtas e as non compresibles tal cal; as cargas orixinais que comezan co número máxico dun fotograma sempre reciben un fotograma, garantindo que ambos os formatos poidan distinguirse.
- `Frame::pack_adaptive_into`: escribe no búfer do chamador e reutiliza o búfer de compresión mediante un `scratch` independente; ao comprimir repetidamente datos do mesmo tamaño, xa non se reinicializa.
- `Frame::unpack`: os datos sen fotograma empréstanse directamente; os datos cun fotograma devolven, tras a descompresión, os seus propios bytes.
