# anydb_frame

Tramas de compresión adaptativa que proporcionan codificación LZ4 con verificación de integridad CRC32 para registros, páginas y archivos de desbordamiento.

Las cargas útiles cortas e incompresibles se conservan tal cual; solo se añade una trama cuando la compresión ofrece un beneficio real. El encabezado de la trama registra la longitud original y el CRC-32 de IEEE; al desempaquetar, se verifica de forma unificada el número mágico, la versión, la longitud y la suma de comprobación, lo que permite detectar truncamientos y daños. El límite predeterminado del resultado descomprimido es de 64 MiB.

## Uso

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("empaquetado");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("desempaquetado") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("las cargas útiles compresibles se enmarcan"),
}
```

En llamadas de alta frecuencia, se puede reutilizar el mismo búfer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("empaquetado");
```

## Interfaz

- `Frame::pack_adaptive`: devuelve las cargas útiles cortas e incompresibles tal cual; a las cargas útiles originales que comienzan con el número mágico de trama siempre se les añade una trama, garantizando que ambos formatos sean distinguibles.
- `Frame::pack_adaptive_into`: escribe en el búfer del llamador y reutiliza el búfer de compresión mediante un `scratch` independiente; al volver a comprimir datos del mismo tamaño, ya no se reinicializa.
- `Frame::unpack`: para las entradas sin trama, devuelve una referencia prestada; para las entradas con trama, devuelve bytes propios tras la descompresión.
