# anydb_frame

Marcos de compresión adaptativa que ofrecen codificación LZ4 con comprobación de integridade CRC32 para rexistros, páxinas e ficheiros de desbordamento.

As cargas curtas e as incompresibles almacénanse tal cal; só se engade un marco cando a compresión proporciona un beneficio real. O cabeceiro do marco rexistra a lonxitude orixinal e a suma de comprobación CRC-32 de IEEE. Ao desempaquetar, compróbanse o número máxico, a versión, a lonxitude e a suma de comprobación, o que permite detectar truncamentos e corrupción. O máximo predeterminado para a saída descomprimida é de 64 MiB.

## Uso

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

Para chamadas de alta frecuencia, reutilice o mesmo búfer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Interfaz

- `Frame::pack_adaptive`: As cargas curtas e as incompresibles devólvense tal cal; as cargas sen empaquetar que comezan co número máxico do marco sempre se empaquetan nun marco, garantindo que ambos os formatos poidan distinguirse.
- `Frame::pack_adaptive_into`: Escribe no búfer do chamador e reutiliza o búfer de compresión mediante un `scratch` separado; ao comprimir repetidamente datos do mesmo tamaño, xa non reinicializa o búfer a cero.
- `Frame::unpack`: A entrada sen empaquetar empréstase directamente; a entrada empaquetada descompímese e devólvese como bytes propios.
