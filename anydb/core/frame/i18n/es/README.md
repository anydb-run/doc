# anydb_frame

Tramas de compresión adaptativa que proporcionan codificación LZ4 con comprobaciones de integridad CRC32 para registros, páginas y archivos de desbordamiento.

Las cargas útiles cortas e incompresibles se almacenan tal cual; solo se añade una trama cuando la compresión realmente ofrece un beneficio. El encabezado de la trama registra la longitud original y el CRC-32 de IEEE. Al desempaquetar, se verifican el número mágico, la versión, la longitud y la suma de comprobación, lo que permite detectar truncamientos y corrupción. El valor máximo predeterminado para la salida descomprimida es de 64 MiB.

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

Para llamadas de alta frecuencia, reutilice el mismo búfer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Interfaz

- `Frame::pack_adaptive`: Las cargas útiles cortas e incompresibles se devuelven tal cual; las cargas útiles sin procesar que comiencen con el número mágico de la trama siempre se envuelven en una trama, lo que garantiza que ambas formas puedan distinguirse.
- `Frame::pack_adaptive_into`: Escribe en el búfer del llamador y reutiliza el búfer de compresión a través de un `scratch` independiente; al comprimir repetidamente datos del mismo tamaño, ya no reinicializa el búfer a ceros.
- `Frame::unpack`: La entrada sin envolver se devuelve directamente como préstamo; la entrada envuelta se descomprime y se devuelve como bytes propietarios.
